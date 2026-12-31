A new release installs over the old one, keeps `config.env` and the data, and brings the database up to date itself when it starts.

## Before you upgrade

- **Back up.** On SQLite, copy the database file (`/var/lib/dmart/dmart.db` for the packages) while the service is stopped; on PostgreSQL, take a `pg_dump`. [`dmart export`](/cli#5-export) also writes each space out as files.
- **Several nodes** sharing one PostgreSQL database are upgraded together; see [Running several nodes](/technical#running-several-nodes).
- **New settings go in after the upgrade.** dmart refuses to start when `config.env` holds a key it does not know. So a setting a release adds goes into the file only once that release is installed, and comes out again before a rollback to an older one. A key a release retires is only warned about at start, unless that release's notes below say it stops the start.

## Upgrading

A package upgrade does not restart the service, so restart it yourself:

```bash
sudo dnf upgrade dmart && sudo systemctl restart dmart
sudo apt update && sudo apt install --only-upgrade dmart && sudo systemctl restart dmart
sudo apk upgrade dmart && sudo rc-service dmart restart
```

- **What the package keeps:** `/etc/dmart/config.env` is written on the first install only, so your edits stay; the unit file is replaced, so keep your changes in a drop-in (see [The packaged service](/installation#the-packaged-service)).
- **The container:** pull `ghcr.io/edraj/csdmart:latest` again and start a new container on the same volume, mounted where it was.
- **A tarball:** replace the binary and restart the server.
- **At its first start,** the new version runs schema initialization, the search-text fill and any one-time `query_policies` rewrite the release brings, and builds any index it adds, which on a large `entries` table takes a while. On PostgreSQL several nodes take turns at these; see [Running several nodes](/technical#running-several-nodes), which also covers rolling back.
- **The repositories** carry the five most recent releases.

## Before restarting on 1.9.7

This release lets a catalog be published on the web and adds blogs, maps, page-wide filters, dataset blocks, a theme and templates to the catalog app. It queries CSV and JSON Lines datasets with SQL, names a workflow step and the state it left in the step's events, and lets a folder require the revision on updates. On PostgreSQL, a delete or a move finds what is at a record's path through three new indexes. Its new settings are off by default. From 1.9.6, these change what a deployment does:

- **Point dnf at `rpm/fc45`.** The Fedora package is built for Fedora 45 and published at `https://packages.imx.sh/rpm/fc45/x86_64`; `rpm/fc44` gets no new versions. Set the `baseurl` in `/etc/yum.repos.d/dmart.repo` to it (see [Package repositories](/installation#package-repositories)). The package carries the static binary, so it runs on Fedora 44 too. The EL9 repository is unchanged.
- **On PostgreSQL, three indexes are built after the first start begins serving:** `idx_entries_space_subpath_c`, `idx_attachments_space_subpath_c` and `idx_histories_space_subpath_c`, which a delete or a move uses to find what is at a record's path. The start does not wait for them. They are built `CONCURRENTLY`, so reads and writes go on meanwhile, and until each is built, deletes and moves read more of the tables than they need. On a large database a build takes a while and needs disk the size of its index, and a long transaction delays it. The log says `concurrent index … built in …` for each. A restart during a build leaves that index invalid; the next start drops it and builds it again, while serving. Servers sharing one database build them one at a time, on one server. To have them ready before the upgrade, run these with `psql` while the current version serves, each on its own and outside a transaction; the upgraded server then skips them. If one is interrupted, `DROP INDEX CONCURRENTLY` it and run it again.

  ```sql
  CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_entries_space_subpath_c
      ON entries (space_name, subpath COLLATE "C");
  CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_attachments_space_subpath_c
      ON attachments (space_name, subpath COLLATE "C");
  CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_histories_space_subpath_c
      ON histories (space_name, subpath COLLATE "C");
  ```

- **New settings, off by default:** `PUBLIC_QUERY_SNAPSHOT_SECONDS` (0) keeps a visitor's `/public/query` answer for the next visitor asking the same, and `CATALOG_MAP_TILES_URL` (empty) names the base map under catalog maps (see [Settings](/settings)).
- **`folder_rendering` takes `require_revision`.** A stock, unedited `folder_rendering` schema gets the field at the first start; an edited one needs it added by hand before a folder can set it. A folder whose body says `"require_revision": true` refuses an update, a workflow step included, that does not send the revision it read; a ticket's lock, a saved alteration and an integration record's secret change carry the revision they read.
- **A saved alteration writes each record over the revision its query read:** a record changed in between is listed in `failed` with `CONFLICT`, and the others go through (see [Alterations](/api-docs#alterations)).
- **A workflow step's update events carry `workflow_action` and `previous_state`** beside `state`, so a plugin acts on the step from the event alone.
- **Run `dmart check`** after the first start: it lists a schema whose body is not a JSON object as `schema_body_not_object`. The schema-reference job leaves such a schema without a version and goes on linking records.
- **`SEARCH_TEXT_INDEX_PAUSE_MS` paces a sweep's reads as well,** after each step that found nothing to fill, so a pause set for the writes makes a whole-table sweep take longer. A pass that loses its database lock stops with a warning, and the next pass takes it again.
- **Rolling back to 1.9.6** needs `PUBLIC_QUERY_SNAPSHOT_SECONDS` and `CATALOG_MAP_TILES_URL` taken out of `config.env` first, if they were added. The three indexes can stay; 1.9.6 neither uses nor removes them. 1.9.6 ignores `require_revision`, so those folders take updates without a revision again. A catalog published on the web stays readable to visitors through `/public` after the rollback, while its `/cat/p/<space>` pages are gone: unpublish it first, or take `catalog_<space>_public` off the `world` role.

### Upgrading a large database from 1.9.4 or earlier

From 1.9.4 or earlier, 1.7.x included, the first start does more:

- **It serves only once four index builds and two constraint checks finish,** whatever `ENABLE_SCHEMA_REFERENCE_BACKFILL` says: the indexes `idx_entries_schema_uuid`, `idx_entries_schema_ref_pending`, `idx_entries_search_names_pending` and `idx_users_acl_gin`, then the constraints `entries_schema_body_object` and `entries_schema_uuid_fkey`, each check a full read of `entries`. On a large table that is a long first start. All of them can be made beforehand, under the same names, while the old version serves; the upgraded server then builds and checks nothing. Run each statement on its own, outside a transaction, off-peak, together with the three indexes above. A statement the current version has already run changes nothing, and an `ADD CONSTRAINT` that already ran answers that the constraint exists, which is fine:

  ```sql
  SET lock_timeout = '3s';  -- run an ALTER that times out again
  ALTER TABLE entries ADD COLUMN IF NOT EXISTS version INTEGER;
  ALTER TABLE entries ADD COLUMN IF NOT EXISTS schema_uuid UUID;
  ALTER TABLE entries ADD COLUMN IF NOT EXISTS schema_version INTEGER;
  ALTER TABLE entries ADD COLUMN IF NOT EXISTS search_names TEXT;
  RESET lock_timeout;
  CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_entries_schema_uuid
      ON entries (schema_uuid) WHERE schema_uuid IS NOT NULL;
  CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_entries_schema_ref_pending
      ON entries (uuid) WHERE schema_uuid IS NULL AND resource_type <> 'schema'
      AND (payload->>'schema_shortname') <> '';
  CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_entries_search_names_pending
      ON entries (space_name) WHERE search_names IS NULL;
  CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_users_acl_gin
      ON users USING GIN (acl jsonb_path_ops) WHERE acl IS NOT NULL AND acl <> '[]'::jsonb;
  SET lock_timeout = '3s';
  ALTER TABLE entries ADD CONSTRAINT entries_schema_body_object
      CHECK (resource_type <> 'schema' OR COALESCE(jsonb_typeof(payload->'body'), '') = 'object') NOT VALID;
  ALTER TABLE entries ADD CONSTRAINT entries_schema_uuid_fkey
      FOREIGN KEY (schema_uuid) REFERENCES entries (uuid) NOT VALID;
  RESET lock_timeout;
  ALTER TABLE entries VALIDATE CONSTRAINT entries_schema_body_object;
  ALTER TABLE entries VALIDATE CONSTRAINT entries_schema_uuid_fkey;
  ```

  The first `VALIDATE` fails while a schema record's body is not a JSON object, so this count must be 0 first: `SELECT count(*) FROM entries WHERE resource_type = 'schema' AND COALESCE(jsonb_typeof(payload->'body'), '') <> 'object'`. The two `VALIDATE`s block neither reads nor writes. An interrupted index build leaves the index invalid: `DROP INDEX CONCURRENTLY` it and run it again.
- **From before 1.8.8, every row of `entries` is written once** after the start, to fill `search_names`: a sweep of the whole table, in the background. `SEARCH_TEXT_INDEX_PAUSE_MS`, set before the first start, spreads it out; `ENABLE_SMART_SEARCH=false` stops it, and plain-word search then matches by substring.
- **From before 1.8.7, query policies are rewritten once,** in the background after the start, only the rows whose policies change; no setting turns it off. Rows a server of the old version writes to the same database meanwhile keep the old form, so keep an overlap of versions short, and once every server runs the new version, run [`dmart update_query_policies --all-tables`](/cli#12-update_query_policies).
- **From 1.7.x, or a 1.8.x configuration that still signs with HS256,** take `JWT_SECRET`, `JWT_ACCEPT_HS256` and `JWT_SIGNING_ALG=HS256` out of `config.env` first: a 1.9.x start refuses them and names the line. Tokens signed with HS256 are not accepted, so people signed in on the old version sign in again.

From 1.9.5, 1.9.6's changes apply as well. It lets MCP clients of the 2026-07-28 revision work without a session, gives agents tools to share and lock an entry, adds a `roles` sign-in scope and a [`__current_user_groups__`](/access-control#naming-the-caller-in-a-filter) row-filter word, reads HTML as text in plain-word search, and on PostgreSQL pages quickly through a user's own records in a large folder. It changes no table, and its new settings all default to what 1.9.5 does. These change what a deployment does:

- **Run [`dmart reindex-search`](/cli#29-reindex-search) once after the upgrade,** for every space or one at a time with `--space <name>`. Plain-word search reads HTML as text in any field and decodes entities (see [Plain-text search](/query-search#plain-text-search)), but an entry keeps the search text it was saved with until it is saved again. The command reads every entry and rewrites in place only those whose text changes, in practice those holding `<` or `&`, and every entry stays searchable meanwhile. On a large database, running it only for the spaces that hold such entries makes it much shorter. `--batch-size` and `--pause-ms` pace it; on a large or replicated database, a pause spreads its writes over longer.
- **From 1.9.4 or earlier on a large database, decide on the schema-reference backfill before the first start.** That start links every record that names a schema to it, one write per record: on tens of millions of records, about a rewrite of the table, replicated in full. Pace it with `SCHEMA_REFERENCE_BACKFILL_BATCH_SIZE` and `SCHEMA_REFERENCE_BACKFILL_PAUSE_MS`, or set `ENABLE_SCHEMA_REFERENCE_BACKFILL=false`: a record is still linked whenever it is written, and a schema records still name stays protected from deletion either way (see [Settings](/settings#general-configuration)). Servers sharing one database each run it, so keep it on in one of them at most. Go from 1.9.4 or earlier straight to 1.9.6 or later, since 1.9.5 has none of these settings.
- **A schema that records name cannot be moved to another folder of its space** either: any move of it is refused (`CANNT_DELETE`), as a rename or a move to another space is.
- **MCP clients of the 2026-07-28 revision work without a session.** Each request names its version, any node answers it, and a restart or an upgrade loses only a call in flight. A proxy in front of `/mcp` passes the `MCP-Protocol-Version`, `Mcp-Method` and `Mcp-Name` headers, and buffers no `subscriptions/listen` stream, as it buffers no session stream (see [Model Context Protocol](/api-docs#model-context-protocol-mcp)). Clients of the three older revisions keep their sessions.
- **A delete, a share or a `human_only` step over 2026-07-28 asks the person through the call's own answer,** under a state signed with a key the first start makes in the database and every node shares. Nothing is set (see [Keys](/settings#keys)).
- **A POST to `/mcp` naming a version DMART does not speak** answers `400` with a JSON-RPC error, `-32022`, whose `data` lists the versions it speaks, in place of a plain-text `400`. `GET` and `DELETE /mcp` still answer it in plain text.
- **New settings, each defaulting to what 1.9.5 does** (see [Settings](/settings#general-configuration)): `SEARCH_TEXT_MAX_LENGTH` (100000) sets how much of an entry plain-word search reads, and wants a `dmart reindex-search` after a change; `ENABLE_SCHEMA_REFERENCE_BACKFILL` (true), `SCHEMA_REFERENCE_BACKFILL_BATCH_SIZE` (500) and `SCHEMA_REFERENCE_BACKFILL_PAUSE_MS` (0) turn off or pace the background job that links records to their schemas, best kept on in one of several servers sharing a database; and on PostgreSQL, [`SCHEMA_INIT_LOCK_TIMEOUT_MS`](/settings#postgresql-connection) (0, no limit) bounds how long a start's schema update waits for a table's lock before trying again.
- **`dmart check` judges a folder that names a schema of its own by that schema,** as a save does, so its `folder_body_schema_violations` count can change, and [`dmart fix-folder-rendering`](/cli#11-fix-folder-rendering) leaves such a folder's fields alone.
- **Run `dmart check` after the upgraded server's first start.** On PostgreSQL, a check before it meets columns the database does not have yet: it stops at the first error, says to start the server once or run `dmart migrate`, and exits 1.
- **In the two apps,** an HTML editor names the markup it cannot keep, such as inline styles, tables and `<font>`, above the text of an entry whose stored HTML has it. Saving writes the entry without that markup, and leaving without saving keeps the stored version.
- **PostgreSQL needs `pgcrypto` and `pg_trgm`,** as with 1.9.5 (see [PostgreSQL Connection](/settings#postgresql-connection)).
- **Rolling back to 1.9.5** needs `SEARCH_TEXT_MAX_LENGTH`, `ENABLE_SCHEMA_REFERENCE_BACKFILL`, `SCHEMA_REFERENCE_BACKFILL_BATCH_SIZE`, `SCHEMA_REFERENCE_BACKFILL_PAUSE_MS` and `SCHEMA_INIT_LOCK_TIMEOUT_MS` taken out of `config.env` first, if they were added. The search text 1.9.6 wrote stays until an entry is saved again, and the key row it added is left unread.

From 1.9.4, 1.9.5's changes apply as well. It puts the static binary in every package and Linux tarball, checks that the schema a record names exists, gives schemas versions, lets a service ask whether a person may view entries, records more of a sign-in's headers, follows no redirect and calls no link-local address, takes a request for its public `https://` host as HTTPS, and gives catalog a `config.json` of its own. These change what a deployment does:

- **No glibc tarballs.** A release carries no `dmart-<v>-linux-x64.tar.gz` or `dmart-<v>-linux-arm64.tar.gz`. Unpack `dmart-<v>-linux-musl-x64.tar.gz` (or `-arm64`) instead: one static `dmart`, with no libraries to place beside it. Each architecture's binary is compiled once and signed, and is the file every package carries.
- **Every package carries the static binary.** The RPMs, the deb, the apk and the container image install the musl build, with OpenSSL, SQLite and Argon2 linked in. The upgrade removes the SQLite library the packages installed beside it, and the RHEL 9 RPM's own Argon2 copy; the packages depend on the system's CA certificates instead of an Argon2 package. Fixes to those three libraries arrive as dmart releases, not as distro updates. Nothing changes in configuration. There is no source RPM (see [Release files](/installation#release-files)).
- **Records must name a schema that exists, and a schema's body must be an object.** A create, or an update that changes `payload.schema_shortname`, naming a schema missing from the record's space (from management, for a core schema) is refused with `INVALID_DATA`; a record already stored that way can still be edited while it keeps the name. A schema whose body is not a JSON object is refused, by the API and by the database. `dmart import` skips such schemas, as `schema-body-not-object`, and, importing a folder, records naming a schema that is not there, as `unknown-schema` (see [import](/cli#4-import)). Before upgrading, run `dmart check <space> hard` on each space: `missing_schema_reference` lists the records, and `schema_body_not_object` the schemas (see [Payload schemas](/data-model#payload-schemas)). A `USER_PAYLOAD_SCHEMA` naming a schema that is not in management refuses sign-ups that send a payload.
- **Saved queries, reports, metrics and ticket workflows are checked against management's schemas, in every space.** The core schemas, `folder_rendering`, `workflow`, `query`, `report`, `api`, `sql_query` and `metric`, are read from `management:/schema` only, and a space's own copy of one is not read. Every start creates `query`, `report`, `api`, `sql_query` and `metric` there when missing, and the first widens `workflow`, when it is the copy dmart shipped, to take a string `initial_state`, `roles` and `resolution_required` on a transition and `resolutions` on a state. A `workflow` schema an operator edited stays as it is: add those keys to it before upgrading if the workflows use them.
- **A schema that records name stays.** It cannot be deleted, renamed or moved to another space, nor can a folder that holds it be deleted (`CANNT_DELETE`). A hard delete of an account keeps the schemas it owns and hands them to `dmart` (see [Deleting a user](/entity-lifecycle#deleting-a-user)). A space's own payload is not checked against a schema.
- **The first start adds three columns to `entries`** (`version`, `schema_uuid`, `schema_version`), a trigger, two constraints and two indexes. On PostgreSQL the columns rewrite no table, the indexes build concurrently, and the constraints are validated without blocking reads or writes. A background job then links existing records to their schemas, 500 at a time. Records written before the upgrade carry no `schema_version`.
- **A sign-in keeps its request's headers,** in `users.last_login` and on its history row, all but those whose name says they carry a credential and those that carry a URL (see [Managed Content](/api-docs#managed-content-managed)). A header that carries a credential under another name is kept: check what your apps and proxies send with a sign-in.
- **The first start cleans stored sign-in headers.** In the background, it takes out of `users.last_login` and the sign-in history rows the headers a sign-in does not keep, leaves every other header, and logs how many rows it changed. Backups and exports taken before then still hold them, so treat them as sensitive. After restoring an older database, delete the `stored_headers_scrub_v1` row from `maintenance_runs` to run it again.
- **A user's read answers `last_login` as an object,** `{"timestamp": …, "headers": {…}}`, and adds `last_failed_login`. A client that read `last_login` there as a number or a string reads `last_login.timestamp`. Listings, CSV export and search leave both out.
- **A new setting and a new route.** `ACCESS_CHECK_RATE_LIMIT_PER_MINUTE` (600 by default) limits `POST /oidc/access-check`, which nothing calls until an admin gives a service client `access_check` in its integration record (see [OpenID Connect](/api-docs#openid-connect)). The `integration` schema, when it is the copy dmart shipped, is replaced at start with one that takes `access_check`, and dmart logs it; an edited one stays, and refuses `access_check` until it is added there.
- **`dmart check` exits 1 when a space cannot be checked,** once every space is done, and takes `--timeout <minutes>` (see [check](/cli#9-check)). A pre-flight script that runs it now stops where a check failed; findings alone still exit 0.
- **An SMS gateway that redirects stops delivering.** No redirect is followed: where `SEND_SMS_OTP_API` or `SEND_SMS_API` answers 307 or 308, for example from `http://` to `https://`, the message is dropped with an error naming the address the gateway pointed at. Before upgrading, check each with `curl -s -o /dev/null -X POST -w '%{http_code} %{redirect_url}\n' "$SEND_SMS_OTP_API"`, and set the endpoint to the final address if it prints a 3xx.
- **The addresses DMART calls are checked at start.** `EMBEDDING_API_URL` (unless `mock://`), `OTLP_ENDPOINT` and, with SMS on and not mocked, `SEND_SMS_OTP_API` and `SEND_SMS_API` must be absolute `http://` or `https://` URLs without a fragment, or DMART refuses to start and names the setting; a malformed `OTLP_ENDPOINT` stops the start too.
- **No link-local or cloud-metadata address is called.** Such an address in one of those settings or in `DIRECTORY_REPLICA_OF` stops the start, and a name that resolves only to one fails when it is called. Under rootless Podman 5.3 or later with pasta, `host.containers.internal` is such a name, so an Ollama or SMS gateway on the container's host needs the host's own address. Loopback and private addresses are called as before (see [What DMART connects to](/settings#what-dmart-connects-to)).
- **HSTS goes out, and the cookies are `Secure`, behind a proxy that is not in `TRUSTED_PROXIES`.** A plain-HTTP request for the host that `APP_URL`, `OIDC_ISSUER` or `JWT_ISSUER` names as `https://` counts as HTTPS. Browsers then insist on HTTPS for that host and every subdomain for a year, so check first that all of them serve it. Plain HTTP straight to port 80 of that host cannot sign in; another host, an IP address or an explicit port works as before (see [HTTPS behind a proxy](/settings#https-behind-a-proxy)).
- **Catalog reads `~/.dmart/cat-config.json` first,** when the host has one, before the file `--cxb-config` names. `DMART_CAT_CONFIG` goes in the server's environment, or on the command line as `--catalog-config`; in `config.env` it stops the start (see [Loading Order](/settings#loading-order)).
- **An import may skip rows it used to take.** `dmart import` compiles schemas as the server does, so one that uses draft-07's `definitions`, a DMART keyword such as `x-dmart-lookup`, or a `$id` another schema also has is enforced. A row that breaks its schema is skipped and listed as a `schema-violation` in the issues file. Nothing already imported changes, and `--no-validate` takes the rows as before.
- **Stored HTML shows, and saves, with less** in cxb and catalog: forms, inline SVG, iframes, `id` and `name` attributes and most inline styles go. Opening such an entry in an HTML editor and saving it removes them from the stored content too (see [Payload](/data-model#5-payload--type-specific-fields)).
- **In the two apps,** a session check at page load that gets no answer keeps the session: catalog loads the page, and cxb shows "Could not load your profile" with a retry. Catalog pages may use the microphone again, for voice messages.
- **PostgreSQL needs `pgcrypto` and `pg_trgm`,** as with 1.9.4 (see [PostgreSQL Connection](/settings#postgresql-connection)).
- **Rolling back to 1.9.4** needs `ACCESS_CHECK_RATE_LIMIT_PER_MINUTE` taken out of `config.env` first, if it was added. The new columns, trigger and constraints stay, and 1.9.4 needs nothing for them, but there a delete of a schema in use, or a schema whose body is not an object, fails with a database error. 1.9.4's packages are the dynamic ones, which need the distro's Argon2 and OpenSSL packages installed. Stored sign-in headers stay cleaned.

From 1.9.3, 1.9.4's changes apply as well. It checks `move` when an entry moves, gives MCP clients more tools, a map of each space and a log of their calls, adds [metrics](/api-docs#metrics) and sorting by a field inside an array, and fences plugins with EL9's bubblewrap. On PostgreSQL, its first start builds one index. These change what a deployment does:

- **Moving or renaming an entry takes `move`** where the entry is, as well as `update` there and `create` where it goes, and moving a folder takes `move` on every entry in it. A grant that holds `update` but not `move` is refused a move (`NOT_ALLOWED`, "no move access"), where 1.9.3 let it through. Before upgrading, list the permissions that hold `update` but not `move`, on PostgreSQL with `SELECT shortname, actions FROM permissions WHERE actions ? 'update' AND NOT actions ? 'move';`, and add `move` to those whose holders should keep moving or renaming entries. `super_manager` gets `move` at the first start. The seeded `access_personal`, `own_personal_folders`, `manage_spaces` and `view_logs`, the servicedesk pack's `servicedesk_supervisor_case`, and the kb and catalogue packs' `kb_author_write` and `catalogue_editor_write` (each pack 1.0.1) carry `move` on a new install or a pack update; an instance that already has them keeps its stored copies until someone adds it. A user's rename is unchanged. `Dmart.SqlAdapter` under RBAC (`WithRbac`) asks `move` where the entry is too.
- **`/mcp` speaks MCP 2025-11-25,** as well as 2025-06-18 and 2025-03-26: `initialize` answers the version a client asks for when DMART speaks it, else 2025-11-25, where 1.9.3 answered 2025-03-26 to every client. A request whose `MCP-Protocol-Version` header names a version DMART does not speak answers `400`. A client that takes only URL-mode elicitation is not sent the delete confirmation form. Older clients work as before.
- **Every MCP tool call is logged** on the caller's user record, reads included (see [The call log](/api-docs#available-tools-24)), with `MCP_CALL_LOG` on, its default. Set `MCP_CALL_LOG=false` to log none, or prune the rows with [`dmart prune-mcp-calls`](/cli#28-prune-mcp-calls).
- **`sort_by` reaches into an array** with one `[]` (`payload.body.prices[].price`), where 1.9.3 dropped such a key and sorted by `updated_at`. Such a sort is refused (`INVALID_DATA`, 400) when more than `QUERY_ARRAY_SORT_CAP` rows match, 1000 by default, so a client that sends one over a larger folder gets a 400 where it got rows (see [Sorting, paging and totals](/query-search#sorting-paging-and-totals)).
- **The RPM requires `bubblewrap`,** so `dnf upgrade` brings it from any repository, including one whose index leaves out weak dependencies. The deb recommends it, and on Alpine, `apk add bubblewrap`.
- **Plugins are fenced with EL9's bubblewrap** (0.6.3), with which 1.9.3 never started the fence: there `auto` ran plugins unfenced, logging `PLUGIN_SANDBOX_UNAVAILABLE`, and `required` loaded none. With a bubblewrap older than 0.8.0, a plugin may create user namespaces of its own, and DMART logs `PLUGIN_SANDBOX_USERNS_ALLOWED` at start (see [The fence](/plugins#the-fence-plugin_sandbox)).
- **The fence hides the key files set outside `KEYS_DIR`:** `OIDC_SIGNING_KEY_FILE`, `OIDC_SIGNING_KEY_PREVIOUS_FILE` and `LDAP_TLS_KEY_FILE`.
- **DMART keeps ASP.NET Core's data-protection keys in memory,** so it writes no key file under `~/.aspnet/DataProtection-Keys` (`/var/lib/dmart/.aspnet` for the packages) and logs no "No XML encryptor configured" warning at start. DMART protects nothing with them, so the files earlier releases left can be deleted.
- **On PostgreSQL, the first start builds `idx_users_acl_gin`** concurrently, without blocking writes, which on a large `users` table takes a minute or so. A sign-up or a user create then checks the ACLs through it and `idx_entries_acl_gin`, where 1.9.3 read `entries` and `users` whole.
- **Rolling back to 1.9.3** needs `QUERY_ARRAY_SORT_CAP`, `USER_CREATE_DEFAULT_SERVICES` and `MCP_CALL_LOG` taken out of `config.env` first, since 1.9.3 refuses to start on a key it does not know. Rolling back to 1.9.2 or 1.9.1 needs `PUBLIC_SHOWS_OWNER`, `PLUGIN_SANDBOX` and `ACCESS_TESTS` taken out as well.

From 1.9.2, 1.9.3's changes apply as well. It fences subprocess plugins off from DMART's secrets, keeps account names out of `/public` answers, and adds access tests (see [Testing Access](/access-control#testing-access)). These change what a deployment does:

- **`/public` answers leave out `owner_shortname`,** at every depth outside a payload, and a public aggregation that names it is refused (`INVALID_DATA`): an account's shortname is what it signs in with. Set `PUBLIC_SHOWS_OWNER=true` where a public page shows a record's author by account name.
- **Install `bubblewrap`,** so that each subprocess plugin runs where it cannot read `config.env`, the key files, the SQLite files or `OIDC_CLIENTS_FILE`, reach PostgreSQL's local socket or see DMART's processes (see [The fence](/plugins#the-fence-plugin_sandbox)). The RPM requires it, so `dnf` brings it. The deb recommends it, so a new install brings it by default, but an upgrade may not: run `sudo apt install bubblewrap`, or on Alpine `sudo apk add bubblewrap`. Without it, plugins run as they did, and DMART logs `PLUGIN_SANDBOX_UNAVAILABLE` at start. The container image holds none.
- **The packaged unit changed.** It allows the user, mount, PID, IPC and UTS namespaces bubblewrap needs (`RestrictNamespaces=user mnt pid ipc uts`), and no longer sets `ProtectKernelTunables=` or `ProtectKernelLogs=`, under which the kernel refuses a plugin its own `/proc`. A drop-in that sets any of the three again leaves plugins unfenced. A server that runs no plugins may set all three in a drop-in, with `PLUGIN_SANDBOX=off`.
- **Two listings widen to match reads by name.** A grant in a folder's global form, such as `people/__all_subpaths__/protected`, lists each folder it covers and what is below it, where it read them by name but listed nothing. And in a folder the caller may list, a record whose ACL lets the caller `query` it lists past the grants' row filters, as it opened by name. Neither shows a record its reader could not already open. [`dmart access explain`](/access-control#testing-access) shows what a grant reaches.
- **Update and patch answer with records.** `/managed/request`'s `update` and `patch` answer each record by its address and `uuid`, an entry's or attachment's with the `attributes.revision` the write produced, where they answered none. The request's other attributes are not echoed back.
- **A `create` over an attachment, and an upload that replaces one, write only over the attachment as they read it.** One changed or deleted in between answers `CONFLICT` (409), where it was written over, or written back.
- **`dmart check` counts `stale_query_policies` in every space:** rows whose stored `query_policies` differ from what DMART writes for them, after a change made in SQL. Its first run may find rows such a change left behind. [`dmart update_query_policies --all-tables`](/cli#12-update_query_policies) rewrites them; run it after any repair in SQL.
- **For .NET apps on `Dmart.SqlAdapter`:** its `DmartPermission` and `DmartRole` types are gone. No public member took or returned them.

From 1.9.0 or 1.9.1, 1.9.2's changes apply as well. It runs on .NET 11 (runtime 11.0.1); the binary is self-contained as before, so a host installs nothing new. Building from source needs the .NET 11 SDK. The NuGet libraries keep their targets (.NET Standard 2.1, .NET 8 and .NET 10), so an app that uses them needs no .NET 11. These change what a deployment does:

- **A `displayname` or `description` key that is not a language code is refused wherever a write adds it,** such as `en-US`, `en_GB`, or `kd` for Kurdish, which DMART spells `ku`. MCP's `dmart_update`, `resource_with_payload` (managed and public), the public `attach` and a plugin's sign-in that creates an account answer `INVALID_DATA`, naming the key, where they dropped it. A plugin's `save_entry` and `update_user` answer code 2, where they stored it as sent. A record that already holds such a key stays writable: an update may leave the key, send it back or remove it with `null`, and a plugin may save back what it loaded. The query below finds such records.
- **Import keeps such keys as they are,** and its answer counts the records that hold one in `unknown_language_records`, which `dmart import` prints.
- **Every update merges `displayname` and `description` language by language,** as an entry's did: an attachment's, a re-create of one and an upload over one included, and a user's, role's, group's, permission's and space's, `/user/profile` included. A client that sent one language to replace the whole translation now keeps the others. It removes a language by sending it as `null` or `""`, or replaces the whole translation by sending a plain string, which is stored as the English text.
- **A user's `language` or a space's `languages` naming a language DMART does not know is refused** (`INVALID_DATA`), such as `klingon` or `en-US`, where it was read as `english`. An empty one is still `english`.
- **`Dmart.Client` writes an entry it read only over the revision it read.** `UpdateAsync`, and `SaveAsync` when it updates, send the entry's revision, so updating an entry that another writer changed since it was read throws a `DmartException` whose failed record has `error_code` 409 (`CONFLICT`), where it overwrote that change (see [Drivers](/drivers)).

On PostgreSQL, this query counts the records whose `displayname` or `description` holds a key that is not a language code, by table and key. It only reads:

```sql
WITH codes(c) AS (VALUES ('ar'),('en'),('ku'),('fr'),('tr'),('de'),('es'),('it'),('pt'),('nl'),('ru'),('uk'),('pl'),('el'),('sv'),('zh'),('ja'),('ko'),('hi'),('ur'),('bn'),('id'),('ms'),('fa'),('he'),('hy'),('az'),('syr')),
t AS (SELECT 'entries' AS tbl, displayname AS d, description AS s FROM entries
  UNION ALL SELECT 'attachments', displayname, description FROM attachments
  UNION ALL SELECT 'users', displayname, description FROM users
  UNION ALL SELECT 'roles', displayname, description FROM roles
  UNION ALL SELECT 'permissions', displayname, description FROM permissions
  UNION ALL SELECT 'groups', displayname, description FROM "groups"
  UNION ALL SELECT 'spaces', displayname, description FROM spaces)
SELECT tbl, k AS key, count(*) AS records
FROM t, LATERAL jsonb_object_keys(CASE WHEN jsonb_typeof(d) = 'object' THEN d ELSE '{}'::jsonb END
                               || CASE WHEN jsonb_typeof(s) = 'object' THEN s ELSE '{}'::jsonb END) AS k
WHERE k NOT IN (SELECT c FROM codes) GROUP BY tbl, k ORDER BY tbl, k;
```

From 1.8.x, 1.9.0's changes apply as well: it signs and takes session tokens as RS256 only, holds every subprocess plugin to its `capabilities` list, keeps displaynames and descriptions in 28 languages, and lets a write name the revision it read. These change what an existing deployment does:

- **Delete `JWT_SECRET`, `JWT_ACCEPT_HS256` and `JWT_SIGNING_ALG` first.** Each stops every `dmart` command, the server's start included, with the advice to delete it: `JWT_SECRET` and `JWT_ACCEPT_HS256` whatever their value, and `JWT_SIGNING_ALG` unless it is `RS256`, which is only warned about. A `config.env` written before 1.8.2 still holds `JWT_SECRET`, used or not. Look in `config.env`, in the container's volume, and in the service's drop-ins, where `Dmart__JwtSecret`, `Dmart__JwtAcceptHs256` and `Dmart__JwtSigningAlg` stop it too. 1.8.2 and later run without these lines, so delete them before upgrading.
- **No HS256 token counts,** with or without its session row. A session begun before 1.8.2 or under `JWT_SIGNING_ALG=HS256` ends, and its holder signs in again, as does a bot or a service holding such a token. A one-time code issued under `JWT_SIGNING_ALG=HS256` no longer matches.
- **A service that holds a copy of `JWT_SECRET` moves off it while DMART still runs 1.8.x,** since 1.9.0 neither signs with the secret nor takes a token signed with it. See [Services that hold the secret](#services-that-hold-the-secret) below.
- **A subprocess plugin makes only the callbacks its `capabilities` list names, and one without the list makes none of them:** `load_entry`, `load_user`, `save_entry`, `update_user`, `send_email`, `ws_broadcast`, `get_media_attachment`, `get_session_firebase_tokens` and `invalidate_firebase_tokens` answer it `ok: false`. On 1.8.x, `SUBPROCESS_PLUGIN_NO_CAPABILITIES` at start names each plugin without a list, and a warning at each callback's first use names the callback. Add the list before upgrading: 1.8.x already holds a plugin to one. A plugin that makes only `query`, `delete`, `log`, `get_token` or `sign_in_user` needs none (see [Plugins](/plugins)).
- **A `displayname` or `description` keeps all 28 languages,** where 1.8.x dropped every key but `en`, `ar` and `ku` (see [Enums](/api-docs#enums--possible-values)). Any other key is refused, as above: a client sending `cn` or `en-US` sends `zh` or `en`.
- **The database takes the new languages at the first start.** On PostgreSQL the `language` type gains their values. On SQLite the `users` table is rebuilt once, which takes a while on a large table.
- **Entries and attachments show their `revision`,** in entry reads, query records and history rows, and a write may name it as `attributes.revision` (see [Writing over what was read](/entity-lifecycle#writing-over-what-was-read-revision)). Attachments and history rows gain a `revision` column, without a table rewrite: every attachment starts at 0, and history rows written before the upgrade have none. Of two updates of one attachment at once, the second answers `CONFLICT`.
- **`last_checksum_history` is gone** from records, history rows and exports; a database 1.8.x made keeps the column, unused.
- **Rolling back to 1.8.x** works on a database 1.8.x made, with the same `config.env`, which from 1.8.2 on needs none of the three lines. Before it, take out what 1.8.x cannot read: a user whose `language` is one of the new languages fails to load there, and a space whose `languages` names one fails to read. 1.8.x drops translation keys other than `en`, `ar` and `ku` when it next writes a record. A database 1.9.0 or a later release made cannot go back, since it has no `last_checksum_history` column for 1.8.x to read, and a 1.8.x Dmart.SqlAdapter fails on it too.

### Services that hold the secret

Under `JWT_SIGNING_ALG=HS256` on 1.8.x, DMART signs session tokens with `JWT_SECRET`, and a service that checks them keeps a copy, which can also sign a token DMART takes for any bot. 1.9.0 takes no such token. Move the services off the secret on 1.8.x, one at a time:

1. Each service accepts RS256 tokens, checked with DMART's public key from `/oidc/jwks`, as well as HS256 (see [Verifying DMART's tokens in another service](/api-docs#verifying-dmarts-tokens-in-another-service)).
2. A service that signs its own tokens with the secret moves to a token of its own ([`client_credentials`](/api-docs#a-services-own-token-client_credentials)).
3. Once every service has moved, remove `JWT_SIGNING_ALG=HS256` and restart, still on 1.8.x. New tokens are RS256.
4. Each service deletes its copy of the secret, and `JWT_SECRET` comes out of `config.env`. Then upgrade.

**An app, and a service it calls.** Nothing changes for the app. The service checks the user's token with DMART's public key instead of a copy of the secret.

Before, with the shared secret:

```mermaid
flowchart TB
    App["Your app<br/>web, mobile or SDK"]
    Svc["Your service<br/>checks the user's token<br/>with a copy of JWT_SECRET"]
    D["DMART<br/>signs with JWT_SECRET"]
    App <-->|"signs in,<br/>gets a token"| D
    App -->|"the user's token"| Svc
    Svc ~~~ D
```

After, with the public key and OAuth 2; the thick lines are what changes:

```mermaid
flowchart TB
    App["Your app<br/>web, mobile or SDK"]
    Svc["Your service<br/>checks the user's token<br/>with DMART's public key"]:::changed
    D["DMART<br/>signs with a key<br/>only it holds"]:::changed
    App <-->|"signs in,<br/>gets a token"| D
    App -->|"the user's token"| Svc
    Svc ==>|"gets the public key"| D
    classDef changed stroke-width:3px
```

**Service to service.** A billing service calls DMART as its own bot, and calls a ledger service. It gets both tokens from DMART with a client secret, instead of the bot's password or a token it signs itself, and the ledger's token works nowhere else.

Before:

```mermaid
flowchart TB
    A["Billing service<br/>keeps its bot's password<br/>or a copy of JWT_SECRET"]
    B["Ledger service<br/>checks tokens with<br/>a copy of JWT_SECRET"]
    D["DMART<br/>signs with JWT_SECRET"]
    A -->|"calls as its bot, with a token<br/>from the bot's password<br/>or signed with the secret"| D
    A -->|"the same token,<br/>which DMART takes too"| B
    B ~~~ D
```

After:

```mermaid
flowchart TB
    A["Billing service<br/>keeps a client secret"]:::changed
    B["Ledger service<br/>checks tokens with<br/>DMART's public key"]:::changed
    D["DMART<br/>signs with a key<br/>only it holds"]:::changed
    A ==>|"gets its bot's token,<br/>and one for the ledger,<br/>with its client secret"| D
    A ==>|"the ledger's token,<br/>which DMART refuses"| B
    B ==>|"gets the public key"| D
    classDef changed stroke-width:3px
```

[Apps and services](/api-docs#apps-and-services-tokens-from-oauth-2) has what each one does with DMART's tokens.

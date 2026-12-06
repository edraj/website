A new release installs over the old one, keeps `config.env` and the data, and brings the database up to date itself when it starts.

## Before you upgrade

- **Back up.** On SQLite, copy the database file (`/var/lib/dmart/dmart.db` for the packages) while the service is stopped; on PostgreSQL, take a `pg_dump`. [`dmart export`](/cli#5-export) also writes each space out as files.
- **Several nodes** sharing one PostgreSQL database are upgraded together; see [Running several nodes](/technical#running-several-nodes).
- **New settings go in after the upgrade.** dmart refuses to start when `config.env` holds a key it does not know. So a setting a release adds goes into the file only once that release is installed, and comes out again before a rollback to an older one. A key a release retires is only warned about at start.

## Upgrading

A package upgrade does not restart the service, so restart it yourself:

```bash
sudo dnf upgrade dmart && sudo systemctl restart dmart
sudo apt update && sudo apt install --only-upgrade dmart && sudo systemctl restart dmart
sudo apk upgrade dmart && sudo rc-service dmart restart
```

- **What the package keeps:** `/etc/dmart/config.env` is written on the first install only, so your edits stay; the unit file is replaced, so keep your changes in a drop-in (see [The packaged service](/installation#the-packaged-service)).
- **The container:** pull `ghcr.io/edraj/csdmart:latest` again and start a new container on the same volume, mounted where it was.
- **A tarball:** replace the binary (and, on the glibc builds, the libraries beside it) and restart the server.
- **At its first start,** the new version runs schema initialization, the search-text fill and any one-time `query_policies` rewrite the release brings, and builds any index it adds, which on a large `entries` table takes a while. On PostgreSQL several nodes take turns at these; see [Running several nodes](/technical#running-several-nodes), which also covers rolling back.
- **The repositories** carry the five most recent releases.

## Before restarting on 1.8.7

This release tightens defaults across the server, the packages, the container and the frontends. Most of it needs nothing, but these change what an existing deployment does:

- **A directory replica that reads its primary over plain http must say so.** On the replica, `DIRECTORY_REPLICA_ALLOW_PLAINTEXT_HTTP=true`, or it refuses to start on an `http://` address that is not loopback. On the primary, `DIRECTORY_FEED_ALLOW_HTTP=true` and `DIRECTORY_FEED_IP_ALLOWLIST` naming the replicas, or it answers them 403. Use them only over a private link such as WireGuard; otherwise serve the feed over https. The feed no longer carries admin accounts' password hashes.
- **PostgreSQL on another host is reached over TLS** (`DATABASE_SSL_MODE`, `Require` by default for any host but localhost or a socket). A database server without TLS needs `DATABASE_SSL_MODE=Prefer`, or `Disable`. `Require` does not check the server's certificate; `VerifyFull` does.
- **LDAP refuses more accounts:** one that holds a global-admin grant, as it already refused an admin account, and one that must change its password or is locked to a device. They sign in to Gitea and the like through DMART's OpenID Connect.
- **A ticket must be allowed a first state.** A workflow whose `initial_state` maps states to roles, none of them `default`, refuses a ticket from anyone holding none of those roles, where it started in the first state before. An anonymous `/public/submit` counts the anonymous account's roles (`world`). To let anyone start, list the role `default` in one state's `roles`. Workflows are read from `/workflows` only, and only when active.
- **A browser app on a sibling subdomain that signs in with DMART's cookie** can read but no longer write (`Sec-Fetch-Site: same-site`). cxb and the catalog are served by DMART itself, and an app that sends a bearer token is unaffected.
- **External plugins can name the callbacks they use,** under `capabilities` in the plugin's `config.json`: `load_entry`, `load_user`, `save_entry`, `update_user`, `send_email`, `ws_broadcast`, `get_media_attachment`, `get_session_firebase_tokens` and `invalidate_firebase_tokens`. A plugin with the list is held to it. One without keeps them all, with a warning at start and at each one's first use; 1.9.0 refuses the ones it does not list, so add the list before then. `update_user` creates an account with an email and a phone number, unverified, and may switch an ordinary account on or off and mark its email or phone verified. It no longer changes admin or bot accounts, nor an existing account's roles, groups, contact details, password or keys.
- **The container runs as the `dmart` account.** A new container keeps its data in `/var/lib/dmart/.dmart`; one that has `/root/.dmart` (an existing volume) keeps using it, handed to `dmart` at its first start.
- **Packages:** a new install listens on 127.0.0.1, and an existing `config.env` is kept as it is. The data directories are 0700, and the unit runs with no capabilities: an LDAP port below 1024 needs a drop-in with `AmbientCapabilities=CAP_NET_BIND_SERVICE`.
- **`/docs` is a lighter, read-only viewer, and is off** unless `ENABLE_API_DOCS=true`, or `ASPNETCORE_ENVIRONMENT` names an environment other than `Production`, such as `Development`. Unset counts as `Production`, so on most servers it is off.
- **`ENABLE_MCP` on a `LISTENING_HOST` that is not loopback needs an `https://` `APP_URL`, `OIDC_ISSUER` or `JWT_ISSUER`,** or the server refuses to start.
- **A `BACKEND_ENV` that names a file DMART may not use** (another user may write it, or it cannot be read) stops the start instead of falling back to the defaults. The CLI no longer reads `cli.ini` from the current directory.
- **Password hashing settings are bounded:** `PASSWORD_HASH_MEMORY_KB` 7168 to 262144, `PASSWORD_HASH_ITERATIONS` 1 to 16. A stored hash made beyond them no longer verifies; the defaults are well inside.
- **Schema and workflow diagrams draw in the browser with Mermaid.** PlantUML is off unless `plantuml_server` names one, which has to be on DMART's own origin: the page's policy loads images from there only.
- **A `plugins` folder in the working directory that group or others may write is passed over,** with a warning. Plugin configs are still read from there first (`/var/lib/dmart/plugins` for the packaged service), then beside the binary, `/usr/lib/dmart/plugins` and `~/.dmart/plugins`.
- **Stored query policies are rewritten once, in the background, at the first start:** their subtree (`__all_subpaths__`) token takes the permission check's form. Until it finishes, a grant on a subtree may list older rows differently. `dmart update_query_policies --all-tables` runs the same rewrite by hand.
- **MCP:** `/oauth/token`'s tokens work only on `/mcp`, `GET /user/profile` and `POST /user/logout`, and a client signs in again 30 days after its first sign-in (`SESSION_MAX_LIFETIME_SECONDS`, 0 for no limit). `/mcp` takes a bearer token only, checks `Origin`, accepts JSON of at most 2 MB, and answers 120 calls a minute per account (`MCP_RATE_LIMIT_PER_MINUTE`).
- **Settings that now stop the start:** `ALLOWED_CORS_ORIGINS` with `*`, `null`, a path, a query or user info; a `TRUSTED_PROXIES` entry that does not parse, or a `/0`; a `WEBAUTHN_RP_ID` that is not `APP_URL`'s host or a parent of it; `ADMIN_PASSKEY_REQUIRED` without an https `APP_URL` on a domain name; `ENABLE_CHANNEL_AUTH` with a channels file that is missing, does not parse or lists none; `CXB_URL` or `CAT_URL` holding `..`, `//`, a space, a quote, `<`, `>`, `?`, `#` or `\`; a negative `MCP_RATE_LIMIT_PER_MINUTE` or `DIRECTORY_REPLICA_MAX_STALENESS_HOURS`.
- **Settings no longer read:** DMART's keys and `AllowedHosts` in an `appsettings.json` (dropped with a warning), and a `config.json` in the working directory for cxb and the catalog. `AUTHZ_CACHE_TTL=0` turns the permission cache off, where it meant no expiry.
- **Permissions:** an ACL entry that denies an action wins over one that allows it, whatever their order; a global admin's grant must hold `view`, `create`, `update` and `delete`; `world` needs an active anonymous role; a `history` grant's conditions narrow it; moving or deleting a folder checks every entry and attachment below it, for anyone but a global admin; making an account a bot takes a global admin.
- **Writes:** a ticket is also refused when its workflow has no `initial_state`, or when an update or move puts it on a workflow that offers the writer no state. A folder's `content_policy` refuses the write when the writer cannot read the parent folder. `x-dmart-lookup` is judged as the writer: an entry it cannot read counts as absent, and another space takes a global admin. A caller-supplied uuid is kept only for a global admin.
- **A directory replica serves LDAP, `/` and `/health/*` only:** no API, `/mcp`, `/docs`, OpenID Connect, `/ws` or plugin routes. `/qr`, a stub that answered 501, is gone.
- **Subprocess plugins** see a fixed set of environment variables plus their `env`; their folder, config and executable are refused when one is a symbolic link or group or others may write it (`~/.dmart/plugins` itself may be a link, which is followed, and the folder it reaches must not be writable by group or others); an exchange lasts 2 minutes at most, an answer line 8 MB; a route with a method other than `GET`, `POST`, `PUT`, `DELETE` or `PATCH` is not mounted.
- **Rolling back to 1.8.6** needs nothing in the database. Take the new settings out of `config.env` first, since 1.8.6 refuses a setting it does not know: `DATABASE_SSL_MODE`, `ENABLE_API_DOCS`, `DIRECTORY_FEED_ALLOW_HTTP`, `DIRECTORY_FEED_IP_ALLOWLIST`, `DIRECTORY_REPLICA_ALLOW_PLAINTEXT_HTTP`, `MCP_RATE_LIMIT_PER_MINUTE`, `EVENT_OUTBOX_PARKED_RETENTION_DAYS`, `MASK_OTP_LOG_DESTINATIONS`, `REQUIRE_STEP_UP_FOR_SELF_DELETE`, `REQUIRE_STEP_UP_FOR_PASSKEY_RESET`, `ALLOW_ANONYMOUS_CHECK_EXISTING` and `WEBAUTHN_ANDROID_HANDLE_ALL_URLS`. 1.8.6 also has no session cap unless `SESSION_MAX_LIFETIME_SECONDS` is set. Query policies the upgrade rewrote stay as they are.

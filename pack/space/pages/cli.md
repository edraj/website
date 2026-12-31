`dmart` is a single self-contained Native-AOT binary that is both the server and the CLI client. The same executable starts the ASP.NET Core / Kestrel HTTP server and exposes subcommands for managing data, applying schema migrations, seeding sample spaces, running health checks, and more.

## Usage

```
dmart [subcommand] [options]
```

With no subcommand, `dmart` prints its help; an unknown subcommand exits with status 1. Configuration is resolved once at startup from `$BACKEND_ENV` (or `$DMART_ENV`) → `~/.dmart/config.env` → `/etc/dmart/config.env`, then overlaid with environment variables. A `./config.env` in the current directory is never read. A `$BACKEND_ENV` that names a file DMART may not use (another user may write it, or it cannot be read) stops every subcommand with status 1. A command run after an upgrade, before the upgraded server has started, can fail on a column the release adds; it then says to start the server once or run `dmart migrate`, and to run the command again. On PostgreSQL it changes no schema itself; on SQLite most commands bring the file's tables up to date as they open it.

**Global options** (any subcommand): `--no-color`, or `--color=always|never|auto` (default `auto`: color only on a terminal, and only when `NO_COLOR` is unset).

## Available Commands

### 1. serve

Starts the DMART HTTP server (ASP.NET Core Minimal APIs on Kestrel). `serve` also runs when the first argument is an option rather than a subcommand (other than `-h`/`--help` and `-v`/`--version`).

**Options:**

- `--cxb-config <path>`: Path to the CXB admin UI `config.json` file. Catalog is served it too, unless it has a file of its own.
- `--catalog-config <path>`: Path to a `config.json` for Catalog alone.

```
dmart serve --cxb-config my_cxb_config.json
dmart serve --cxb-config my_cxb_config.json --catalog-config my_catalog_config.json
```

Each option is taken at its first use, with the path after it, wherever it stands among the arguments. See [Loading Order](/settings#loading-order) for where each app looks when neither is given.

### 2. migrate

Creates or updates the database schema, on PostgreSQL or SQLite, without starting the server. It creates what the server creates at every start, where missing: the `dmart` admin, the `management` space with its `users`, `roles`, `groups`, `permissions` and `schema` folders, and the built-in roles and permissions. It also moves every schema kept outside a space's `/schema` folder into it (one whose name `/schema` already holds is left in place and reported), and adds the schemas management keeps (`meta_schema`, the core schemas `folder_rendering`, `workflow`, `query`, `report`, `api`, `sql_query` and `metric`, and `integration`) if they are missing. Idempotent — safe to run repeatedly. `-q` / `--quiet` prints only the summary.

```
dmart migrate
dmart migrate -q
dmart migrate --drop-legacy --dry-run
dmart migrate --drop-legacy
```

`--drop-legacy` converts or drops, once, what a database made by an earlier release still holds: on PostgreSQL, VARCHAR columns in dmart's tables (converted to TEXT, without rewriting them), Python dmart's `otp` table, its materialized views `mv_user_roles` and `mv_role_permissions` (nothing reads them, and they block converting the columns they read) and the `hstore` extension; on SQLite, an old `otp` table. `users.type` and `users.language` keep their ENUM types. Startup warns with `LEGACY_SCHEMA` while any of it is left. Run it after every node runs this release (an earlier one creates `hstore` again as it starts), and after a backup. Stop dmart on every node while it runs, and start them again after: on a running node, each prepared statement that reads a converted column fails once ("cached plan must not change result type"). Each step takes well under a second, since nothing is rewritten. Where a PostgreSQL superuser created `hstore`, dmart's role can't drop it: that step fails and prints the `DROP EXTENSION hstore;` to run as a superuser on that database. A table another session holds is waited for ten seconds, then that step fails and the rest still run; run it again later. `--dry-run` lists the steps and changes nothing: it runs no migration, and opens a SQLite file read-only, never creating one. A database it cannot read ends it with exit status 1. `--dry-run` without `--drop-legacy` is refused, also with exit status 1.

### 3. seed

Seeds the bundled sample spaces and/or populates the database. The sample spaces are embedded in the binary, so seeding works standalone.

**Modes:**

- no argument: copy bundled spaces to the spaces folder _and_ import them into the database.

- `files-only`: copy bundled spaces to the spaces folder (fallback `~/.dmart/spaces`).

- `db-only`: import the spaces folder into the database.

- `--force`: overwrite existing files / upsert existing rows (default: skip both).

The seed creates no accounts: the database half refuses any user in the spaces folder that carries a password, roles or groups, and exits with status 2. Move real accounts with `dmart import`.

```
dmart seed
dmart seed files-only
dmart seed db-only --force
```

### 4. import

Loads a zip or folder export into the database. By default, existing rows are skipped (idempotent).

**Options:**

- `-r` / `--replace`: overwrite existing rows.

- `--fast`, `--fast-parallelism=N`, `--batch-size=N`: tune throughput. `--fast` and `--fast-parallelism` are PostgreSQL-only. `--fast` skips the database's triggers and foreign keys, the link from each record to its schema among them; the server makes those links in the background (see [Payload schemas](/data-model#payload-schemas)).

- `--resume`: resume a crashed filesystem import from a sidecar checkpoint (`<source>/.dmart-import-checkpoint.json`, or `--checkpoint-file=PATH`).

- `--type=zip|fs`: say what the source is instead of letting DMART infer it.

- `--space=NAME --subpath=PATH`: drop a folder of content into an existing space at that subpath. A user, role, group, permission or space record in the folder stops the import.

- `--spaces=a,b`: import only these spaces from a folder of spaces. Each must be in the folder (its `.dm/meta.space.json`) or already on the instance, so a folder can carry a space's records, such as management's roles and permissions, without the space itself. A name found in neither place is refused before anything is written.

- `--since=ISO-DATE`: skip entries whose files are older than the date.

- `--skip-history`, `--no-validate`, `--issues-file=PATH`: leave out history, turn off the import-time checks, or move their report.

- `--tag=VALUE`: tag every imported entry (repeatable), e.g. to find a migration batch later.

- `--from-list=FILE`, `--save-list=FILE`: import from a saved work-list instead of walking the folder, or save the list elsewhere. Each line of a work-list must be a path inside the folder: one that climbs out of it (`..`, an absolute path) stops the import, and one through a symbolic link is skipped, as the walk skips links.

- `--drop-indexes`: drop the GIN indexes on entries and attachments for the load and rebuild them after (PostgreSQL only). Much faster on very large loads, but queries are slow until it finishes; use it in a maintenance window, together with `--resume`.

- `--parquet`: load a Parquet export. `-r` and `--drop-indexes` apply; afterwards the database is checked against the archive, which `--no-verify` skips.

**Checks.** Unless `--no-validate` is given, each JSON body is checked against the schema it names, compiled as the server compiles it. A row that breaks its schema is skipped, counted as failed, and listed as a `schema-violation` in the issues file. A schema that does not compile checks nothing, with a warning in the log. A schema itself is not checked against `meta_schema`. A row naming a schema that neither the folder nor the instance has is skipped the same way, as `unknown-schema`. These checks run on a folder; a zip is loaded without them. A schema whose body is not a JSON object is skipped from either, `--no-validate` or not, and counted as failed with the kind `schema-body-not-object`.

`--fast-parallelism` needs `--fast`. `--resume`, the work-lists, `--spaces`, `--space`/`--subpath` and `--drop-indexes` need a folder source.

Entries of a space the instance does not have are refused, so create the space before loading one folder's archive. A record of a zip or folder whose `displayname` or `description` holds a key that is not a language code is imported as it is, and the command prints how many there were. When rows of a zip or folder fail, the command exits with status 2 and writes the first 1,000 of their details to a `<source>.import-failures-<time>.jsonl` file beside the source; a Parquet load that loses rows, or fails its check, exits with status 1.

```
dmart import school.zip
dmart import ./spaces --fast --replace
dmart import ./spaces --spaces=management,school
```

### 5. export

Exports a space to a zip archive in the DMART on-disk layout (`spaces/` + `.dm/meta.*.json`). This layout is a transfer/backup format — the database remains the source of truth.

**Output resolution:**

- `--output` unset → `./<space>.zip`

- `--output .` → `./<space>.zip`

- `--output some/dir/` → `some/dir/<space>.zip`

- `--output snap.zip` → `snap.zip`

**Other options:**

- `--subpath <path>`: export one folder, its own record included, and everything under it. Such an archive carries no record of the space itself, so the space must exist where it is imported.

- `--parquet`: write the columnar Parquet layout, a directory (`./<space>-parquet` unless `--output` names one), instead of a zip. One space's export holds its content without the space's own record, so it restores only where the space exists (exporting `management` adds the spaces, users, groups, roles and permissions); `--all --parquet` exports every space as a full backup, into `./dmart-backup` by default.

- `--since <previous-export-dir>`: with `--parquet`, export only what changed since that earlier export.

- `--gc-blobs [--dry-run]`: with `--parquet`, remove attachment files in the output directory that the new export no longer references.

- `--no-verify`: with `--all --parquet`, skip re-reading every file and rehashing every attachment after the export.

A zip holds a media attachment's bytes only when its `payload.body` names the attachment's own file, `<shortname>.<ext>`, the name DMART gives an upload. For any other attachment with bytes, the zip carries the metadata alone and the export logs a warning; `--parquet` keeps the bytes whatever the name.

The files an export writes are readable by their owner only. An export that misses entries says so and exits with status 1.

```
dmart export school
dmart export school --output .
dmart export school --subpath /reports --output snapshots/reports.zip
dmart export --all --parquet --output backups/
```

### 6. preflight

Checks a legacy filesystem export (a folder of spaces) before `dmart import`, and by default rewrites the files in place to fix what it can. It needs no database and no server.

- **Duplicate UUIDs:** fixed. The first meta file in sorted path order keeps its UUID; the others get new ones.
- **Unknown owners:** fixed. An `owner_shortname` that names no user in the export becomes `dmart`.
- **Schema violations:** reported, not fixed. Each payload that breaks the schema it names (as found in the export) is listed in `schema-violations.jsonl`.

**Options:**

- `--dry-run`: report only, change nothing.
- `--output-dir <dir>`: where the reports go (`summary.json`, and `schema-violations.jsonl` when there are any); default `./preflight-<timestamp>`.
- `--workers <N>`: files parsed in parallel; default one per CPU.
- `--sample <N>`: sample paths per issue in the summary; default 20.
- `-v`: more logging.

It exits with status 0 when the export is clean or every issue was fixed, 1 when issues remain (anything found under `--dry-run`, or schema violations), and 2 on a tool error such as an unreadable path.

```
dmart preflight ./spaces --dry-run
dmart preflight --workers 4 --output-dir /tmp/pf ./spaces
```

### 7. settings

Prints the effective settings as JSON (secrets redacted). Shares its projection with `GET /info/settings` so CLI and API output stay in sync.

```
dmart settings
```

### 8. passwd

Sets the password for a user (Argon2-hashed), held to the same password rule as every other way of setting one (`regex.json`). The shortname may be passed positionally; the password is read from standard input, never the command line, so a script can pipe it in. At a terminal it is typed twice and not shown; a mismatch exits with status 1. It also reactivates and unlocks the account (`is_active` true, `attempt_count` 0), clears `force_password_change` as a reset by code does, and ends all of its sessions. No request sets a password, so this is how a bot account gets one, or any account on a server that cannot send a reset code. With the flag cleared, the MCP sign-in accepts the account, and so does the OpenID Connect one unless it is a bot; an admin signs in through the OpenID Connect form only with a security key or an authenticator app, and never through the MCP one (see [Account Types](/access-control#account-types)).

It sets the password of an account that exists, and exits with status 1 when there is none:

- **Before the server's first start**, which creates the database and the `dmart` admin, it says to start the server once and run it again. It creates no database file and applies no schema.
- **On a server that has started**, an unknown name is `User <name> not found`.
- **Where no `config.env` could be read** (a packaged `/etc/dmart/config.env` is readable by root and the `dmart` group only), it has looked at the built-in defaults rather than the server's database, and its refusal says so: run it with `sudo`, or point `BACKEND_ENV` at the server's `config.env`.

```
dmart passwd
sudo dmart passwd dmart
printf '%s\n' "$BOT_PASSWORD" | sudo dmart passwd sync_bot
```

### 9. check

Runs the health checks on one space, or on every space when none is named (alias: `health-check`), and prints the number of findings of each check as JSON. They are the checks `GET /managed/health` runs: `orphan_attachments`, `dangling_owner`, `stale_locks`, `missing_payload_body`, `missing_schema_reference`, `misplaced_schema`, `unknown_resource_type`, `folder_content_violations`, `folder_body_schema_violations`, `payload_schema_violations`, `invalid_content_type`, `content_type_body_mismatch`, `media_bytes_mismatch`, `missing_folder`, `schema_body_not_object` and `stale_query_policies`. `hard` and `all` add up to 10 sample paths for each finding. `missing_schema_reference` counts the records that name a schema not where it is read from (management's `/schema` for a core schema, the space's own otherwise), and `schema_body_not_object` the schemas whose body is not a JSON object, which, stored without a `version`, get none until it is fixed (see [Payload schemas](/data-model#payload-schemas)). `folder_body_schema_violations` counts the folders whose body breaks the schema their payload names, as a save checks it, or `folder_rendering` when they name none. `stale_query_policies` counts the rows whose stored `query_policies` differ from what DMART writes for them, after a change made in SQL: the space's entries and its own row, and on `management` every user, role, permission and group. Listings still treat such a row as it was; [`update_query_policies --all-tables`](#12-update_query_policies) rewrites them.

On the `management` space it also checks the access rows, as `dmart access report` does: `public_broad_grant`, `role_missing_permission`, `permission_missing_space`, `grant_at_space_root`, `empty_subpaths_grant`, `everyone_grant_in_management`, `management_admin_only` and `broad_user_read` (see [Checking What an Instance Grants](/access-control#checking-what-an-instance-grants)), and, with `ACCESS_TESTS` set, `access_test_failed` (see [Testing Access](/access-control#testing-access)). `management_admin_only` names a role only when an account it limits holds it: one not of type `admin`, not exempt and not the built-in `dmart`. With `hard`, it says how many hold each, by account type, deactivated accounts apart: counts, no names. The exemptions it leaves out are the ones `dmart` itself reads, from its environment and `config.env`, and it prints them on stderr before the JSON. Exemptions set only in the server's unit, such as an `Environment=` line in a systemd drop-in, are not among them, so run the check with the unit's environment there, or keep the exemptions in `config.env`. The `management` check also counts, once for the whole instance, records no space's own checks see: `records_in_missing_space` (entries, attachments, histories and locks of a space that no longer exists) and `access_records_outside_management` (users, roles, permissions and groups outside management), which [`prune-stray-records`](#27-prune-stray-records) removes. It reads only columns older releases have, so `dmart` can check an older release's database before the upgrade. On PostgreSQL that changes nothing; on SQLite, opening the file brings its tables up to date, so check a copy.

A space's checks stop after five minutes, and a statement of the schema, content-type, media or folder checks after two. `--timeout <minutes>`, a whole number from 1 to 28800, sets that statement limit instead, and a space's whole run then stops after five minutes or after that many, whichever is longer: `--timeout 30` gives each statement 30 minutes and all of them 30 minutes together. A space cut off, or whose checks fail, prints an `error` in place of its counts; the other spaces are still checked, and the command then exits with status 1. Findings alone leave it at 0. A check that meets a column the database does not have yet, on PostgreSQL after an upgrade and before the upgraded server's first start, stops there instead: it prints, on stderr and as an `error` in the JSON, to start the upgraded server once or run `dmart migrate`, checks no further space, and exits with status 1. With no space named, the list of spaces can meet it first: the JSON is then that `error` alone. Rows are checked as they are read, so memory use follows the largest row rather than the size of the space. On a large space the check is still a long read, which on PostgreSQL holds back vacuum, so run it off-peak. `GET /managed/health` runs the same checks within `REQUEST_TIMEOUT`, with the default limits.

```
dmart check
dmart check school hard
dmart check school hard --timeout 30
dmart check management hard
```

### 10. selfcheck

Smoke-tests a running server over HTTP. It asks `/health/ready` first, and stops there with the server's reason (`database unreachable`, a directory replica not synced yet) when the server is not ready. Then it signs in, reads `/info/manifest` and prints the server's version, lists spaces, creates, queries, updates and deletes a test entry, and signs out. It signs in as `--admin` (default `ADMIN_SHORTNAME`, else `dmart`), which must be a global admin.

Given no password (`--password`, `--password-stdin` or `DMART_PWD`), it signs in without one, as `dmart cli` does: a token signed as the server signs its own, with the node's key in `KEYS_DIR`, with a session row it removes when it exits. That needs read access to config.env, the database, PostgreSQL or SQLite, and the key: run it as the account DMART runs as (`sudo -u dmart` for the packages), or set `KEYS_DIR` to the server's. It never creates a key. The token goes only to this host's own dmart: a `--url` (or `DMART_URL`) not on the configuration's `LISTENING_PORT`, at a loopback address (`localhost`, `127.0.0.0/8`, `::1`) or `LISTENING_HOST`, is refused, with status 1, before any token is minted. Check another server with a password.

- `--ready-only`: only the readiness check — no sign-in, and no database access from this host.

- `--wait <seconds>`: ask `/health/ready` again every 2 seconds until the server is ready or the time is up.

- `--url <url>`: the server (default `DMART_URL`, else `http://<LISTENING_HOST>:<LISTENING_PORT>`, with 127.0.0.1 for a wildcard host such as `0.0.0.0`).

- `--space`, `--subpath`: where to create the test entry; `--keep` leaves it there; `-v` shows more detail.

It exits with status 0 when every check passes, 1 when one fails or the server is not ready, and 2 on an unknown or malformed argument. After restarting a node, `dmart selfcheck --ready-only --wait 600` is the check to pass before moving on to the next. Through a reverse proxy, the proxy must pass `/health/ready` too.

```
dmart selfcheck
dmart selfcheck --ready-only --wait 600
dmart selfcheck --url http://localhost:8282 --admin dmart --password-stdin
```

### 11. fix-folder-rendering

Repairs legacy folder payload bodies to match the canonical `folder_rendering` schema (strips unknown fields, adds required-but-missing ones, widens policy arrays). A folder whose payload names a schema of its own is held to that schema instead, so its fields are left alone: only its policy arrays are widened, and invalid `content_resource_types` reported. Content is never touched. Dry-run by default; pass `--apply` to write.

```
dmart fix-folder-rendering school
dmart fix-folder-rendering school --apply
```

### 12. update_query_policies

Recomputes `query_policies` and updates rows whose stored value drifted (e.g. owner / is_active changed outside the write path). Entries only, unless `--all-tables` is given. Listings match these values, not the columns they were made from, so a row changed in SQL lists as it did before the change until this runs: run it with `--all-tables` after any repair in SQL. [`dmart check`](#9-check) counts such rows as `stale_query_policies`. With `--all-tables` it also marks as done the rewrite the server otherwise runs in the background after an upgrade that changes these values, so a large instance can do that work in a maintenance window instead.

That record is a `query_policies_v3` row in the `maintenance_runs` table. After rolling back and upgrading again, or restoring a database taken before the upgrade, it no longer holds: delete that row so the next start redoes the rewrite, or run `dmart update_query_policies --all-tables`.

```
dmart update_query_policies
dmart update_query_policies --batch-size 500
```

### 13. fix_query_policies

Backfills `query_policies` for rows written before write-time population landed, across all six tables that carry the column. It fills empty arrays only; `update_query_policies` repairs stale ones. Idempotent.

```
dmart fix_query_policies
dmart fix_query_policies school --dry-run
```

### 14. create-users-folders

Backfills each user's personal folders under `personal/people/<shortname>` (`notifications`, `private`, `protected`, `public`, `inbox`), which users loaded by an import arrive without. Idempotent — existing folders are left untouched.

```
dmart create-users-folders
```

### 15. import-ldif

Moves an LDAP directory (`slapcat` output) into DMART's users. A dry run by default: it prints what it would do, with a note on each entry it changes or leaves out.

- **Passwords:** `{SSHA}`, `{SHA}`, `{SSHA256}`, `{SHA256}`, `{SSHA512}`, `{SHA512}`, `{ARGON2}` and bcrypt `{CRYPT}$2a$`, `$2b$` or `$2y$` hashes (as Casdoor stores them, cost 14 at most) are kept, so each account signs in with the password it had. The first successful sign-in or LDAP bind replaces the hash with Argon2id. A clear-text password is hashed on import, and reported. Any other scheme (`{MD5}`, `{CRYPT}$6$`, bcrypt above cost 14) brings the account in without a password, for its owner to reset.

- **uuid:** an entry's `entryUUID` becomes the account's uuid, which is the `sub` DMART's OpenID Connect provider sends, so a client that linked accounts by the old directory's subject still finds them. One that is not a UUID, or that another account already has, gets a new uuid and a note.

- **Names:** a person's `uid` (a service's `cn`) must be a valid shortname and meet the `username` rule of `regex.json` when one is set. An entry whose name fails is skipped, with a note.

- **SSH keys:** a person's `sshPublicKey` and `gitSshPublicKey` values become [keys](/api-docs#ssh-keys) for git alone; their owner turns servers on from their profile. A value that is not a key DMART accepts, a key an earlier entry has, and any past 20 are left out, with a note; a key left out past an account's 20 stays free for a later entry that has it. An account whose keys include one another account holds gets none of them, and with `--update` a deleted account gets none either. The run reports each and exits with code 2.

- **Left out, with exit code 2:** `dmart` and names in `DIRECTORY_FEED_READERS`, when the run would create the account or `--update` names it; and when it would create one, a name of the reserved `__name__` form, other reserved names, and a service not listed in `LDAP_SERVICE_ACCOUNTS` or `LDAP_SSH_READERS`, unless `--allow-service-bots`. An account that exists is left alone without `--update`, whatever its name, so a run can be repeated.

- **Contact email** is stored unverified unless `--trust-contact-emails`. An invalid mail, alias or mobile number is dropped with a note.

- **Existing groups** that are inactive, own records, carry an ACL or `grantable_by`, or are named in one, get no imported accounts unless `--allow-existing-groups=g1,g2` names them.

- `--apply`: write.

- `--update`: also update accounts that already exist: their directory fields and password, and their SSH keys when the entry has any, where a key the account had keeps its name and uses. An existing account keeps its uuid, and its `is_active` when the entry has no `isActive`; a changed password ends its sessions. An account of type `admin`, one holding a global admin's role, or a deleted one is not updated, and the run exits with code 2.

```
dmart import-ldif directory.ldif
dmart import-ldif directory.ldif --apply
```

### 16. prune-empty-histories

Deletes history rows that record no change (an empty or NULL `diff`), written by older releases. `--space <name>` limits it to one space. Each deleted row gets a tombstone, so incremental Parquet exports learn of the deletion; a large prune therefore adds as many rows to the deletions table as it removes.

Nothing runs it for you. Run it once after upgrading, and again after importing an old archive.

```
dmart prune-empty-histories --dry-run
dmart prune-empty-histories --space school
```

### 17. prune-tombstones

Deletes the records of deletions (tombstones) older than `--older-than <days>`, so that table stops growing. The window has no default. Nothing runs the command for you.

It also raises the retention floor to the same cutoff. An incremental Parquet export (`--since`) whose previous export is older than the floor then warns `DELETIONS MAY HAVE BEEN LOST`; take a full export to resynchronize. Pick a window longer than your incremental export interval.

When you prune histories (`prune-empty-histories`, `prune-login-histories`) and tombstones, prune the histories first, let your incremental exports carry the tombstones that writes, then prune the tombstones.

```
dmart prune-tombstones --older-than 90 --dry-run
```

### 18. init

Initializes `~/.dmart`: a `config.env` copied from the `config.env.sample` beside the binary, the `config.json` the web UIs read, and a `cli.ini` pointing at the configured port. `config.env` and `cli.ini` are readable by their owner only; a file that is already there is left as it is.

- **`config.env`** is a copy of `config.env.sample` when that file sits beside the binary, as in the tarballs. Otherwise (the packages keep the sample in `/usr/share/dmart/`) it is a short file of PostgreSQL connection settings. Either way it selects PostgreSQL. The sample's values are not all the built-in defaults: among others it sets `JWT_ACCESS_EXPIRES=3600` (built in: 30 days), `DATABASE_DRIVER="postgresql"` (built in: inferred) and `ADMIN_EMAIL="admin@example.com"` (built in: none).
- **`cli.ini`** holds no password: a commented `# password=` line says where one goes. Without one (or `DMART_PASSWORD`), `dmart cli` signs in from the server's configuration, which works on the server's own host.

```
dmart init
```

### 19. cli

Interactive CLI client for talking to a running DMART server: a REPL, a single command, or a script.

It reads `cli.ini` (`$DMART_CLI_CONFIG`, else `~/.dmart/cli.ini`, never the current directory's; refused when it is a symbolic link or anyone but its owner has access, as with mode 0600), overridden by `DMART_URL`, `DMART_SHORTNAME` and `DMART_PASSWORD`. With no password from either, it signs in where the server runs: it signs a token as the server does, with the node's key in `KEYS_DIR`, with a session row in the database that it removes when it exits, and, given no URL, talks to that configuration's own server (`LISTENING_HOST`:`LISTENING_PORT`, a wildcard host read as 127.0.0.1). That needs read access to config.env, the database and the key, so run it as the account DMART runs as (`sudo -u dmart` for the packages); the key is never created here. A URL it is given (`URL` in `cli.ini`, or `DMART_URL`) must be that server too: on `LISTENING_PORT`, at a loopback address (`localhost`, `127.0.0.0/8`, `::1`) or `LISTENING_HOST`. Any other is refused, with why and status 1, before a token is minted; sign in there with a password. A token it signs lasts 15 minutes at most.

`dmart cli c <space> [/subpath] <command>` runs the command in that folder, as if you had switched and `cd`'d there. A space is named exactly, or by a prefix only one space has; an unknown or ambiguous name exits with status 1 and runs nothing. `switch`, `cd @space` and `ls @space` likewise refuse such a name rather than carry on in the current space. `ls` lists the folder's own entries (up to `QUERY_LIMIT` from `cli.ini`, 100 by default), not those of the folders below, and `cd`, `cat`, `print` and `rm` look names up in that listing. `--json` prints data only.

```
dmart cli
dmart cli c myspace /folder ls
dmart cli c management create space website
dmart cli s ./script.txt
```

**`cli.ini` keys** (`key=value`, one per line):

| Key | Meaning | Default |
|---|---|---|
| `URL` | the server | `http://localhost:8282` |
| `SHORTNAME` | the user to sign in as | `dmart` |
| `PASSWORD` | that user's password; empty or absent, the CLI signs in from the server's configuration, as above | none |
| `DEFAULT_SPACE` | the space a session starts in | `management` |
| `QUERY_LIMIT` | entries `ls` loads, and results `find` returns | `100` |
| `PAGINATION` | rows per page of `ls` output | `50` |
| `RETRIEVE_JSON_PAYLOAD` | whether `ls` and `find` load each entry's body, which `cat` prints. `true` or `1` loads it; any other value lists meta only, and `cat` then prints no body | `true` |

Keys are matched whatever their case, and a line starting with `#` is a comment.

**Commands:**

| Command | What it does |
|---|---|
| `ls [path] [page]` | list the folder's own entries, `page` rows at a time |
| `cd <folder>`, `cd ..`, `cd @space/sub` | move to a folder, up one, or to another space |
| `switch <space>` (`s`), `pwd` | change space; print the current space and folder |
| `whoami`, `version` | user, server and location; the CLI build and the server's version |
| `print <name>` (`p`) | an entry's metadata |
| `cat <name>`, `cat path/name`, `cat *` (`c`) | an entry as listed, one in another folder, or the whole listing |
| `find <pattern> [--type <rt>] [--limit N]` | search the current space from the current folder down |
| `mkdir <name>` | create a folder here |
| `create <name> <type>` | create an entry of that resource type here |
| `create space <name>` | create a space (run it in `management`) |
| `move <type> <src> <dst>` (`mv`) | move or rename; a path without a leading `/` is in the current folder |
| `rm [--dry-run] [-f] <name>`, `rm *`, `rm space <name>` | delete an entry, every listed entry, or a space |
| `attach <sn> <entry> <type> <file>` | upload a file as attachment `<sn>` of `<entry>`, of resource type `<type>` (`media`, `json`, …); `--name-en`, `--name-ar`, `--name-ku` set its display name and `--desc-en`, `--desc-ar`, `--desc-ku` its description |
| `attach --batch <entry> <type> <glob>` | upload every matching file, each named after its file |
| `upload schema <name> <file>` | add a JSON schema to the space's `/schema` folder |
| `upload csv <type> <subpath> <schema> <file> [--update] [--start-row N]` | create entries from a CSV, or update them with `--update` |
| `request <json_file>` | send the file to `/managed/request` as it is |
| `progress <subpath> <shortname> <action>` | apply a workflow action to a ticket |
| `import <zip>` | load a zip through `/managed/import` |
| `export [csv] <query.json>` | export what the query in a JSON file matches, to a zip or with `csv` to a CSV |
| `export [csv] --space S [--subpath P] [--type T] [--limit N] [--from D] [--to D] [--search Q] [--all] [--include-self] [--out P]` | the same, with the query built from flags |
| `help [command]` | the command list, or one command's usage |

- **Deleting:** `rm` asks before it deletes a folder, every listed entry (`rm *`) or a space, and deletes any other entry without asking; `-f` skips the question, and `--dry-run` (`-n`) prints what would go. Where there is no one to ask (a script, redirected input or `--json`), those deletions are refused without `-f`.
- **CSV uploads:** when `REQUEST_TIMEOUT` stops an upload part-way, the CLI sends the rest from the row the server names, until the whole file is in, and prints one summary. A failed run names the row to resume from with `--start-row`.
- **Tickets:** `progress` sends no body, so it cannot take a transition marked `resolution_required`, which needs a `resolution_reason`; send that one to `PUT /managed/progress-ticket` directly (see [Tickets & Workflows](/tickets)).
- **Exports:** a flag-built export covers the current space from `/` (up to 10,000 entries unless `--limit` or `--all` says otherwise). `--include-self` adds the `--subpath` folder's own record to a zip. Without `--out`, the file goes to `~/Downloads/<space>.zip` (or `.csv`).
- **Exit status:** a single command (`dmart cli c …`) exits with status 1 when it fails: the server answers `failed` (as `/managed/request` does when any record fails, though the others are written), an HTTP error comes back that is not JSON, or an export writes no file.
- **Scripts:** `VAR <name> <value>` declares a variable and `${name}` uses it; `#` and `//` lines and `/* … */` blocks are comments. A script runs every line and exits 0 even when commands fail, unless `--strict` (`dmart cli --strict s <file>`) stops it at the first failure with status 1.
- **Session:** a 401 in the middle of a session signs in again and retries once, without a word. The REPL keeps 1,000 lines of history in `~/.dmart/cli_history`.
- **Without a terminal:** with its input redirected (a pipe, a file, a service), the REPL reads plain lines from it and exits at the end of input.

### 20. version

Prints version and build info as JSON (version, branch, build date, and .NET runtime). Also `-v` / `--version`.

```
dmart version
```

### 21. help

Prints the list of available subcommands. Also `-h` / `--help`.

```
dmart help
```

### 22. access report, explain and test

Prints what this instance grants, as JSON with sorted keys and sorted lists: the settings that decide who may sign up or sign in and what the public reaches (no secret shown), the permissions anonymous callers and every signed-in account reach, each role, permission and group with a checksum of its access fields, each space, and the warnings of the access checks `dmart check management` runs, where `management_admin_only` lists every role it covers, held or not. It reads the access rows and the spaces, and no user but `anonymous`. [Checking What an Instance Grants](/access-control#checking-what-an-instance-grants) describes each part.

`--compare <saved.json>` checks the instance against a report you saved and reviewed. It lists each setting that changed and each role, permission, group or space added, removed or changed (naming the fields), and exits with status 1 when anything changed, 0 with `No changes.` otherwise, and 2 when it cannot read the saved report. A saved report reformatted by `jq` still compares. `GET /info/access` (global admins) returns the same report from a running server.

```
dmart access report > access-baseline.json
dmart access report --compare access-baseline.json
```

`dmart access explain <actor> <action> <space> <subpath> [<shortname>] [--type <resource_type>]` answers whether the account may do that, with the check the API makes, and shows why: the record's ACL entry, the conditions it meets, and each grant with its role. `dmart access test <file or folder>...` runs access tests, JSON files of who may and may not do what, and exits 1 when one misses. Both only read. See [Testing Access](/access-control#testing-access).

```
dmart access explain alice update shop /orders order_17
dmart access test packs/shop/access-tests/
```

### 23. prune-login-histories

Deletes sign-in records from the history of accounts: history rows of the management space's `/users` older than `--older-than <days>` that record only a sign-in, its `last_login` and `login_method`. A row that records any other change to an account is kept, such as a device the sign-in trusted or an address its code verified (see [An Account's History](/access-control#an-accounts-history)), and no account's `last_login` changes. Each deleted row gets a tombstone in the same transaction, so incremental Parquet exports learn of the deletion. The window has no default; `--dry-run` counts what would go.

Nothing runs it for you. Archive the history first if it must stay available.

```
dmart prune-login-histories --older-than 365 --dry-run
dmart prune-login-histories --older-than 365
```

### 24. mark-verified

Marks an account's email (`--email`) or phone (`--msisdn`) verified, for a server that cannot send the code that would prove it, such as one with no mail or SMS channel. No request can: `/managed/request` ignores the verified flags (see [Managing User Accounts](/access-control#managing-user-accounts)). Like `import-ldif`, it reads the server's `config.env` and database, so only whoever runs the server can use it, and it records a history row by `dmart`. An unknown account, or one without that address, exits with status 1; an address already verified is left as it is.

```
sudo dmart mark-verified jdoe --email
sudo dmart mark-verified jdoe --msisdn
```

### 25. second-factor reset

Removes an account's security keys, authenticator app, key-only sign-in and recovery codes, takes the `servers` use off its SSH keys (removing a key kept for servers alone), and ends its sessions, for an account that has lost every key and has no recovery code left, where no global admin can reset it (see [Security Keys and Passkeys](/api-docs#security-keys-and-passkeys)). Like `mark-verified`, it reads the server's `config.env` and database, so only whoever runs the server can use it, and it records a history row by `dmart`. An unknown account exits with status 1. The account then signs in with its password, as before it added a key.

```
sudo dmart second-factor reset jdoe
```

### 26. index

Adds, drops or lists an index for range searches on one payload field, `@payload.body.x:[low high]`, which otherwise read every row of the space. The index is on the space and the value the range compares, spelled as the server compiles the range, so one index serves that field in every space and folder. Numeric by default: rows where the field holds a JSON number. `--text` indexes its text instead, for ranges of strings such as ISO dates. The field is named as a search names it, with no array or wildcard step: `payload.` and 1 to 16 keys, each starting with a letter or `_`, holding only letters, digits, `_` and `-`, at most 64 characters. On PostgreSQL it holds only the rows that have the field, and is built `CONCURRENTLY`: writes go on while it builds, which takes minutes on millions of rows. Every write of an entry then also updates it. It serves ranges only: write a one-sided limit as a range with a far bound (`[1700000000000 9999999999999]`), because `>` and `<` compile to a form no index serves. The indexes are named `dmart_ix_*`; `list` shows them, and one an interrupted build left invalid, which `add` drops and builds again.

```
dmart index add payload.body.created_at_epoch
dmart index add payload.body.due_date --text
dmart index list
dmart index drop payload.body.created_at_epoch
```

### 27. prune-stray-records

Deletes records no request reaches: the entries, attachments, histories and locks of a space that no longer exists, and roles, permissions and groups outside the `management` space. [`check management`](#9-check) counts them as `records_in_missing_space` and `access_records_outside_management`. They come from older installs or from edits in the database; deleting a space removes its own records. Roles and permissions are looked up by name whatever their space, so a stray permission a role names still grants.

It keeps, and names, what removing would change someone's access through: a stray role an account holds, a stray group with members, and a stray permission a role that stays names. It also keeps users outside `management`, which are accounts. Take those off by hand, then prune again. The rest goes in one transaction: a tombstone for each deleted row, locks aside, so incremental Parquet exports learn of the deletion, then the rows; when a role, permission or group goes, the cached permissions are cleared and every node reloads them. `--space <name>` limits it to the records naming that space; `--dry-run` prints what it would delete, by table and space, and changes nothing.

```
dmart prune-stray-records --dry-run
dmart prune-stray-records --space old_space
```

### 28. prune-mcp-calls

Deletes the history rows that record only an MCP tool call (see [The call log](/api-docs#available-tools-24)), on the management space's `/users`, older than `--older-than <days>`. Every other history row is kept. Each deleted row gets a tombstone in the same transaction, so incremental Parquet exports learn of the deletion. The window has no default; `--dry-run` counts what would go.

Nothing runs it for you. Archive the history first if it must stay available.

```
dmart prune-mcp-calls --older-than 90 --dry-run
dmart prune-mcp-calls --older-than 90
```

### 29. reindex-search

Builds the plain-word search text (see [Plain-text search](/query-search#plain-text-search)) of every entry again with the current rules, in every space, or in one with `--space <name>`. An entry keeps the search text it was saved with, so after an upgrade that changes what the text holds, or a change to `SEARCH_TEXT_MAX_LENGTH`, entries saved before it keep their old text until they are saved again; this command rebuilds them all at once. It reads every entry and rewrites, in place, only those whose text comes out different. Every entry stays searchable throughout, by its old text until its new one is written. It touches no revision and writes no history.

- **Paced:** it walks the entries `--batch-size` at a time (1–10000, default `SEARCH_TEXT_INDEX_BATCH_SIZE`, 500), with `--pause-ms` between batches (0–60000, default `SEARCH_TEXT_INDEX_PAUSE_MS`, 0). On a large or replicated database, a pause spreads the writes over longer. On SQLite, each batch holds the database's one writer until it commits.
- **Out of the way:** an entry saved while it runs is skipped, since its save writes the new text; so is one still waiting for the background job, and, on PostgreSQL, one another transaction holds.
- **Output:** about every 30 seconds `... <n> read, <m> rewritten`, and at the end `Read <n> entries; rewrote the search text of <m> whose text changed.`
- **Stopping:** each batch is written on its own, so one stopped partway keeps what it wrote. Run again, it reads every entry again and rewrites only those still different.

It works on the database directly, with the server running or not. `--help`, or an option it does not know, prints the usage and changes nothing.

```
dmart reindex-search --space catalog
dmart reindex-search --batch-size 200 --pause-ms 500
```

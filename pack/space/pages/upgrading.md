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

## Before restarting on 1.8.10

This release carries the .NET runtime 10.0.16, which fixes four denial-of-service vulnerabilities in the runtime 10.0.15 that 1.8.9 carries: CVE-2026-133298 and CVE-2026-136568 (ASP.NET Core), CVE-2026-128145 and CVE-2026-133285 (.NET). From 1.8.9 nothing else changes, and rolling back to it needs nothing.

From 1.8.8, 1.8.9's changes apply: it keeps admins' tokens off `/mcp` and adds a command that removes records no request reaches. These change what an existing deployment does:

- **`/mcp` answers `403` to an account of type `admin` or one holding a global admin's grant,** whatever token it brings: a session token from `/user/login` pasted into a client is refused like the rest, on every request, and an open event stream ends within about half a minute of its account becoming one. MCP's sign-in already gave such an account no token. Connect AI clients with an account that is not an admin (see [Model Context Protocol](/api-docs#model-context-protocol-mcp)).
- **The `MANAGEMENT_ADMIN_ONLY` start line and the `management_admin_only` check name only the roles an account the rule limits holds,** with how many hold each, by type, deactivated accounts apart. A role only admins, `dmart` or exempt accounts hold, such as `super_admin` on most instances, is not named; `dmart access report` still lists every such role.
- **`dmart check management` counts stray records,** once for the instance: `records_in_missing_space` and `access_records_outside_management`. They come from older installs or edits in the database, and [`dmart prune-stray-records`](/cli#27-prune-stray-records) removes them; run it with `--dry-run` first. The check reads only columns older releases have, so this release's `dmart` can check a database before its upgrade (see [check](/cli#9-check)).
- **PostgreSQL connections leave GSS (Kerberos) encryption off.** A deployment that encrypts its database connections that way sets `GSS Encryption Mode` in `POSTGRES_CONNECTION` (see [Settings](/settings#postgresql-connection)).
- **Rolling back to 1.8.8** needs nothing taken out of `config.env`, since this release adds no setting, and nothing in the database. What `prune-stray-records` deleted stays deleted.

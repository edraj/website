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
- **A ticket must be allowed a first state.** A workflow whose `initial_state` maps states to roles, with none marked `default`, refuses a ticket from anyone holding none of those roles, an anonymous `/public/submit` included, where it started in the first state before. Mark one state `default`. Workflows are read from `/workflows` only, and only when active.
- **A browser app on a sibling subdomain that signs in with DMART's cookie** can read but no longer write (`Sec-Fetch-Site: same-site`). cxb and the catalog are served by DMART itself, and an app that sends a bearer token is unaffected.
- **External plugins name the callbacks they use.** `load_entry`, `load_user`, `save_entry`, `update_user`, `send_email`, `ws_broadcast`, `get_media_attachment`, `get_session_firebase_tokens` and `invalidate_firebase_tokens` must be listed under `capabilities` in the plugin's `config.json`. `update_user` still creates an account with an email and a phone number, unverified, but no longer changes admin or bot accounts, nor an existing account's roles, groups, contact details, verification, password or keys.
- **The container runs as the `dmart` account.** A new container keeps its data in `/var/lib/dmart/.dmart`; one that has `/root/.dmart` (an existing volume) keeps using it, handed to `dmart` at its first start.
- **Packages:** a new install listens on 127.0.0.1, and an existing `config.env` is kept as it is. The data directories are 0700, and the unit runs with no capabilities: an LDAP port below 1024 needs a drop-in with `AmbientCapabilities=CAP_NET_BIND_SERVICE`.
- **`/docs` is a lighter, read-only viewer, and is off in production** unless `ENABLE_API_DOCS=true`.
- **`ENABLE_MCP` on a `LISTENING_HOST` that is not loopback needs an `https://` `APP_URL`, `OIDC_ISSUER` or `JWT_ISSUER`,** or the server refuses to start.
- **A `BACKEND_ENV` that names a file DMART may not use** (another user may write it, or it cannot be read) stops the start instead of falling back to the defaults. The CLI no longer reads `cli.ini` from the current directory.
- **Password hashing settings are bounded:** `PASSWORD_HASH_MEMORY_KB` 7168 to 262144, `PASSWORD_HASH_ITERATIONS` 1 to 16. A stored hash made beyond them no longer verifies; the defaults are well inside.
- **Schema and workflow diagrams draw in the browser with Mermaid.** PlantUML is off unless `plantuml_server` names one, which has to be on DMART's own origin: the page's policy loads images from there only.

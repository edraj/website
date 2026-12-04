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
- **The container:** pull `ghcr.io/edraj/csdmart:latest` again and start a new container on the same `/root/.dmart` volume.
- **A tarball:** replace the binary (and, on the glibc builds, the libraries beside it) and restart the server.
- **At its first start,** the new version runs schema initialization, the search-text fill and any one-time `query_policies` rewrite the release brings, and builds any index it adds, which on a large `entries` table takes a while. On PostgreSQL several nodes take turns at these; see [Running several nodes](/technical#running-several-nodes), which also covers rolling back.
- **The repositories** carry the five most recent releases.

## Before restarting on 1.8.6

- **A column and a table are added at the first start,** or by `dmart migrate`: `users.ssh_public_keys` and `user_ssh_keys`, for users' [SSH keys](/api-docs#ssh-keys). No setting has to change.
- **Run `dmart migrate`, or start the server on 1.8.6, before any CLI command against the database.** 1.8.6 reads `users.ssh_public_keys` wherever it reads an account, so until the column is there, `dmart import-ldif`, `dmart mark-verified`, `dmart second-factor` and other commands that read accounts fail; `dmart passwd` doesn't. `migrate` is safe beside a running 1.8.5, and a command that failed for this works once either has run.
- **Upgrade every directory replica before Gitea or a server reads SSH keys from it:** an older one serves none, and Gitea removes the keys its source stops naming (see [SSH keys for git and servers](/settings#ssh-keys-for-git-and-servers)).
- **Rolling back to 1.8.5:** take `LDAP_SSH_READERS` out of `config.env` first, since 1.8.5 refuses a setting it does not know. The column and the table stay, and 1.8.5 leaves them alone. An account renamed under 1.8.5 takes its keys along. One deleted under it keeps its keys reserved, opening nothing, until 1.8.6 starts again and frees them for other accounts.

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

## Before restarting on 1.8.4

- **No new settings and no schema change.**
- **Catalog pages leave the request log,** as cxb's already did. They were logged as 404 though served with 200, so a 404 count or alert that took in `/cat/...` pages drops. A file missing under `/cat` or `/cxb`, a stale script say, is now logged with its 404 (see [Logging](/settings#logging)).
- **Catalog calls items by their displayname in folders it did not build.** In a folder whose schema has no `x-dmart-field-order`, one written before or outside catalog's Fields page, it called each item by its first short text field, which could be any of them, and saving an item there wrote that value over its displayname. It now shows the displayname, and saving leaves it as it is. A displayname that an earlier save overwrote stays as it is; set it again where it matters (see [Catalog folder pages](/folders#catalog-folder-pages)).
- **On PostgreSQL, `dmart migrate --drop-legacy` now finishes on a database carried over from Python dmart.** It failed there to convert the columns Python dmart's materialized views `mv_user_roles` and `mv_role_permissions` read, and `LEGACY_SCHEMA` kept warning; it now drops the views first. Where it has not finished, run it once every node runs 1.8.4: back up, stop dmart on every node, run it (`--dry-run` lists the steps first), and start the nodes again (see [migrate](/cli#2-migrate)).
- **Look for `ALLOWED_SUBMIT_MODELS:` warnings after the restart.** Each names a pair that allows nothing, such as one kept after its space was renamed, under which every form was refused with a 400, or one whose schema the space does not hold (see [Registration, OTP & Profiles](/settings#registration-otp--profiles)).
- **Rolling back to 1.8.3** needs nothing.

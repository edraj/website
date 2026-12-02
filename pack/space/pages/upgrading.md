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

## Before restarting on 1.8.5

- **No new settings and no schema change.**
- **Catalog's table shows the folder's own columns in folders it did not build.** In a folder whose schema has no `x-dmart-field-order`, the columns are the folder's `index_attributes` in their order, tags and values inside a field included, where they were the schema's fields; the name is a display-name column. New item and Edit there have a display name, optional, in each of the site's languages, and an item with none is shown by its shortname, no longer by its first short text field. Check how such folders look after the upgrade (see [Catalog folder pages](/folders#catalog-folder-pages)).
- **An edit keeps an item's display name** in a folder whose items are named by a field, unless that field changed or the item has none. Editing any other field used to overwrite it.
- **`dmart migrate --dry-run` without `--drop-legacy` is refused,** with exit status 1; it used to be ignored, and the migration ran. A script that calls it that way now fails.
- **`dmart migrate --drop-legacy --dry-run` only lists the steps.** Up to 1.8.4 it first ran the whole migration and the lockout repair, as `dmart migrate` does, so don't run an older release's dry run against a database that release has not opened yet (see [migrate](/cli#2-migrate)).
- **Rolling back to 1.8.4** needs nothing.

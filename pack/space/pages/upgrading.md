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

## Before restarting on 1.8.8

This release closes the whole management space to accounts that are not admins or exempt, and a failed query now answers an HTTP error. These change what an existing deployment does:

- **The management space is for admins and exemptions alone.** A grant there reaches anything only for an account of type `admin`, the built-in `dmart`, an account in `MANAGEMENT_EXEMPT_ACCOUNTS`, or through a role in `MANAGEMENT_EXEMPT_ROLES`. That held for users, roles, permissions and groups; it now holds for every record there, and for a grant on one's own user record (`@shortname:__current_user__`, `users/__current_user__`), which kept that record. Every other account reads only the core schemas there, and its listings in management return nothing else. This release's `dmart check management hard`, and the `MANAGEMENT_ADMIN_ONLY` line it logs at start, name each role that loses its reach, and the check counts the accounts that hold it: where non-admin accounts work in management, run it on a staging copy first. Exempt a role or account that must keep its access, move data every user reads to a space of its own, and use `/user/profile` for one's own record (see [The Management Space](/access-control#the-management-space)).
- **An ACL allow in management counts only for an account of type `admin`, the built-in `dmart` or one in `MANAGEMENT_EXEMPT_ACCOUNTS`,** in listings as on reads by name; a role exemption does not reach it. An ACL entry that let another account in there, `anonymous` included, no longer does. A deny still binds.
- **A non-admin's grant on `__all_spaces__` is listed per space** in the permissions `/user/profile`, `/user/permissions` and MCP return, every space but management, as a `logged_in` grant already was.
- **A failed query answers an HTTP error, not 200.** `POST /managed/query`, `POST /public/query` and a saved query run through `execute` answer the status any other endpoint gives the same error (`400` for a malformed query, `401`, `404` and so on), with the same `failed` body. A client whose HTTP library rejects a non-2xx answer, as axios does for tsdmart, cxb and the catalog, now gets that rejection; one that reads `status` from the body still finds it there.
- **The search indexer fills `entries.search_names` for every entry once,** in the background. It writes only that column, and search works throughout; an entry it has not reached yet is ranked by its words alone. On PostgreSQL, the first start builds the index `idx_entries_search_names_pending` concurrently, without blocking writes, which takes a while on a large table. The fill rewrites each entry row once, so a `VACUUM ANALYZE entries` afterwards is worthwhile on a large database.
- **Rolling back to 1.8.7** needs nothing taken out: this release adds no setting, and `entries.search_names` and its index stay, unused. On PostgreSQL, 1.8.7 puts back its own version of the trigger that clears a renamed entry's stored names, so an entry renamed while 1.8.7 runs keeps its old name for exact-name ranking after upgrading again, until it is next saved. `UPDATE entries SET search_names = NULL WHERE updated_at >= '<when 1.8.7 started>'` hands those entries back to the indexer. A 1.8.7 node started beside 1.8.8 nodes on one database does the same, so upgrade every node together.

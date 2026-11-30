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

## Before restarting on 1.8.3

- **Saved-query routes and a partial failure's key are spelled right, and the old spellings are gone.** The routes are `/managed/execute/{task_type}/{space}` and `/public/execute/{task_type}/{space}`; `/managed/excute/...` and `/public/excute/...` now answer `INVALID_ROUTE` like any unknown route. A `/managed/request` that partly fails lists the records that succeeded under `error.info[0].successful`, no longer `successfull`. Update any client that calls the old routes or reads the old key; this release's C# client (`dmart.Client`) and catalog already have.
- **An unknown route answers HTTP 404, not 422.** The body is unchanged: status `failed`, `INVALID_ROUTE` (230) and "Route not found: GET /x". A missing record is told apart by its own code, `OBJECT_NOT_FOUND` (220), also a 404. The SDKs, cxb and catalog match the code; a client of your own that checks for 422 checks the code instead.
- **`/user/profile` no longer carries the avatar.** A client that read it from the profile reads it from the personal space, as cxb, catalog and the SDKs do: a `media` attachment named `avatar` under `personal/people/<shortname>/protected`.
- **An attachment of a user, role, permission or group is written only by a caller who can read that record,** as it was already read. A role that is not exempt, holding a grant on `json`, `media` or another attachment type across `management`, could write every account's attachments though it could read none of them; now a change or delete answers as if the attachment were missing, and a create is refused. A role that keeps data on accounts this way needs the exemption a read of those accounts needs, `MANAGEMENT_EXEMPT_ROLES` (see [The Management Space](/access-control#the-management-space)). An account still writes its own record's attachments through a grant on that record.
- **A long array's history is kept by element.** A body array of 50 or more elements that changed in no more than half of its places is recorded as its changed elements, `payload.body.events[60]`, in its history row and in a plugin's `history_diff`. A plugin that reads such an array's diff by its own key reads the element keys too (see [`history`](/query-search#history)).
- **On PostgreSQL, run `dmart migrate --drop-legacy` once every node runs 1.8.3.** New databases get no `hstore`. One made by an earlier release logs `LEGACY_SCHEMA` at each start while it still holds Python dmart's `otp` table, `hstore` or VARCHAR columns in dmart's tables; nothing fails meanwhile. Back up, then run it once (`--dry-run` lists the steps first). It drops the `otp` table and `hstore` and converts the VARCHAR columns to TEXT, which rewrites no table; `users.type` and `users.language` keep their ENUM types (see [migrate](/cli#2-migrate)). An earlier release creates `hstore` again as it starts, so wait until no node runs one. On SQLite it drops only an old `otp` table, where one is left.
- **On Alpine, the keys move to `/var/lib/dmart/keys`.** Under OpenRC, 1.8.2 made the signing key and the authenticator apps' `totp-key` in the dmart account's home (`~/.dmart/keys`). The service now moves both there (0700, the dmart account's) before it starts, so every authenticator app keeps working. With `KEYS_DIR` set in `config.env`, nothing is moved. Back up the new directory.
- **Catalog opens every folder as a table.** Its folder pages now show a folder as a table, cards, a board, a calendar, a gallery, a graph or the old feed, and open it as a table unless someone who can edit the folder makes another view its default; a reader can switch for themselves. A folder with no fields lists each item's name, owner and last change. Nothing needs migrating, but a public reading site changes on upgrade: set its folders back to the feed where that suits it better (see [Catalog folder pages](/folders#catalog-folder-pages)).
- **New setting, optional:** `USER_PROFILE_PAYLOAD_EDITABLE_FIELDS`, the only payload fields users may set on their own account (see [Registration, OTP & Profiles](/settings#registration-otp--profiles)). Like any new setting, it goes into `config.env` only after the upgrade.
- **Rolling back to 1.8.2:**
  - Remove `USER_PROFILE_PAYLOAD_EDITABLE_FIELDS` from `config.env` first, or 1.8.2 refuses to start.
  - 1.8.2 answers the public saved-query route only as `/public/excute/...`, an unknown route with HTTP 422, and a partial failure under `successfull`, so clients moved to the new spellings break until they are moved back.
  - It creates `hstore` again as it starts.

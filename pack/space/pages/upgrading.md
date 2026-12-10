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
- **A tarball:** replace the binary (and, on the glibc builds, the libraries beside it) and restart the server.
- **At its first start,** the new version runs schema initialization, the search-text fill and any one-time `query_policies` rewrite the release brings, and builds any index it adds, which on a large `entries` table takes a while. On PostgreSQL several nodes take turns at these; see [Running several nodes](/technical#running-several-nodes), which also covers rolling back.
- **The repositories** carry the five most recent releases.

## Before restarting on 1.9.1

This release carries the .NET runtime 10.0.16, which fixes four denial-of-service vulnerabilities in the runtime 10.0.15 that 1.9.0 and 1.8.9 carry: CVE-2026-133298 and CVE-2026-136568 (ASP.NET Core), CVE-2026-128145 and CVE-2026-133285 (.NET). From 1.9.0 nothing else changes, and rolling back to it needs nothing.

From 1.8.x, 1.9.0's changes apply: it signs and takes session tokens as RS256 only, holds every subprocess plugin to its `capabilities` list, keeps displaynames and descriptions in 28 languages, and lets a write name the revision it read. These change what an existing deployment does:

- **Delete `JWT_SECRET`, `JWT_ACCEPT_HS256` and `JWT_SIGNING_ALG` first.** Each stops every `dmart` command, the server's start included, with the advice to delete it: `JWT_SECRET` and `JWT_ACCEPT_HS256` whatever their value, and `JWT_SIGNING_ALG` unless it is `RS256`, which is only warned about. A `config.env` written before 1.8.2 still holds `JWT_SECRET`, used or not. Look in `config.env`, in the container's volume, and in the service's drop-ins, where `Dmart__JwtSecret`, `Dmart__JwtAcceptHs256` and `Dmart__JwtSigningAlg` stop it too. 1.8.2 and later run without these lines, so delete them before upgrading.
- **No HS256 token counts,** with or without its session row. A session begun before 1.8.2 or under `JWT_SIGNING_ALG=HS256` ends, and its holder signs in again, as does a bot or a service holding such a token. A one-time code issued under `JWT_SIGNING_ALG=HS256` no longer matches.
- **A service that holds a copy of `JWT_SECRET` moves off it while DMART still runs 1.8.x,** since 1.9.0 neither signs with the secret nor takes a token signed with it. See [Services that hold the secret](#services-that-hold-the-secret) below.
- **A subprocess plugin makes only the callbacks its `capabilities` list names, and one without the list makes none of them:** `load_entry`, `load_user`, `save_entry`, `update_user`, `send_email`, `ws_broadcast`, `get_media_attachment`, `get_session_firebase_tokens` and `invalidate_firebase_tokens` answer it `ok: false`. On 1.8.x, `SUBPROCESS_PLUGIN_NO_CAPABILITIES` at start names each plugin without a list, and a warning at each callback's first use names the callback. Add the list before upgrading: 1.8.x already holds a plugin to one. A plugin that makes only `query`, `delete`, `log`, `get_token` or `sign_in_user` needs none (see [Plugins](/plugins)).
- **A `displayname` or `description` key that is not a language code is refused** by `/managed/request`, `/user/create` and `/user/profile` (`INVALID_DATA`, naming the key), where 1.8.x dropped every key but `en`, `ar` and `ku`. A client sending `cn` or `en-US` sends `zh` or `en`. The other 25 languages' keys are kept (see [Enums](/api-docs#enums--possible-values)).
- **The database takes the new languages at the first start.** On PostgreSQL the `language` type gains their values. On SQLite the `users` table is rebuilt once, which takes a while on a large table.
- **Entries and attachments show their `revision`,** in entry reads, query records and history rows, and a write may name it as `attributes.revision` (see [Writing over what was read](/entity-lifecycle#writing-over-what-was-read-revision)). Attachments and history rows gain a `revision` column, without a table rewrite: every attachment starts at 0, and history rows written before the upgrade have none. Of two updates of one attachment at once, the second answers `CONFLICT`.
- **`last_checksum_history` is gone** from records, history rows and exports; a database 1.8.x made keeps the column, unused.
- **Rolling back to 1.8.x** works on a database 1.8.x made, with the same `config.env`, which from 1.8.2 on needs none of the three lines. Before it, take out what 1.8.x cannot read: a user whose `language` is one of the new languages fails to load there, and a space whose `languages` names one fails to read. 1.8.x drops translation keys other than `en`, `ar` and `ku` when it next writes a record. A database 1.9.0 or 1.9.1 made cannot go back, since it has no `last_checksum_history` column for 1.8.x to read, and a 1.8.x Dmart.SqlAdapter fails on it too.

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

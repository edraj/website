All configurable settings for DMART. Bound to the strongly-typed `DmartSettings` record and loaded from a `config.env` dotenv file and/or environment variables. Values are read **once at boot** and validated before the server starts — there is no hot reload and no file watcher.

## Loading Order

Sources are layered with a strict precedence (later wins): `config.env` < environment variables (`Dmart__Xxx`). DMART settings in an `appsettings.json` are ignored, with a warning at start.

The `config.env` file is located with a first-match-wins lookup:

1. The path in the `BACKEND_ENV` (or `DMART_ENV`) environment variable — used for dev/CI, e.g. a repo-local file

2. `~/.dmart/config.env` — per-user install

3. `/etc/dmart/config.env` — system-wide RPM/DEB install

A cwd-relative `./config.env` is _not_ looked up implicitly. Because the file may carry secrets such as `DATABASE_PASSWORD`, DMART refuses to read it when it is world-writable, and warns at every start when it is world-readable. A file that `BACKEND_ENV` names and DMART may not use (others may write it, or it cannot be read) stops the start; a path with no file there is passed over.

**Where the first file comes from.** `dmart init` writes `~/.dmart/config.env` from the `config.env.sample` shipped beside the binary, and leaves an existing file alone. The sample's values are not all the defaults in the tables below: it sets `JWT_ACCESS_EXPIRES=3600`, `DATABASE_DRIVER="postgresql"` with `DATABASE_PASSWORD="somepassword"`, and `ADMIN_EMAIL="admin@example.com"`, among others. The RPM, DEB and APK packages instead seed `/etc/dmart/config.env` from `config.env.packaged`: SQLite at `/var/lib/dmart/dmart.db`, `SPACES_FOLDER="/var/lib/dmart/spaces"`, JSON logs, and `LISTENING_HOST="127.0.0.1"`, so a new package install answers only on the host itself; put a reverse proxy in front. DMART makes its signing key itself (see [Keys](#keys)).

**Strict validation.** Configuration is bound and validated at startup (`ValidateOnStart`). Any **unknown key in `config.env` is rejected**: every `dmart` command, the server's start included, stops and lists the keys it does not take — there is no silent fallthrough for typos. (Environment variables are not checked this way, but for the three below.) Keys of settings that no longer exist — `REDIS_HOST`/`PORT`/`PASSWORD`/`CONNECTION`, `ACTIVE_DATA_DB`, `WEBSITE_URL` and `WEBSITE_DIR` — are unknown keys and stop the boot. Session tokens are always RS256, so `JWT_SECRET` and `JWT_ACCEPT_HS256`, whatever their value, and `JWT_SIGNING_ALG` with any value but `RS256` stop it too, each with the advice to delete the line; `JWT_SIGNING_ALG=RS256` is only warned about. So do the environment variables `Dmart__JwtSecret` and `Dmart__JwtAcceptHs256`, and `Dmart__JwtSigningAlg` other than `RS256`, when set. `ALLOW_PASSWORD_RESET_RESEND_AFTER` is ignored with a warning. `MANAGEMENT_SPACE` is retired: the management space is always `management`. `MANAGEMENT_SPACE="management"` still starts, with a warning to remove the line; any other value refuses to start.

**Frontends read the server's values.** The `config.json` DMART serves cxb and catalog carries `OTP_LENGTH`, `ALLOW_OTP_RESEND_AFTER`, `OTP_TOKEN_TTL`, `MAX_UPLOAD_SIZE_MB`, `DEFAULT_QUERY_LIMIT`, `MAX_QUERY_LIMIT`, `UI_LIST_LIMIT`, and whether the password and username rules are custom (`password_rule_custom`, `username_rule_custom`), with their hints (`password_hint`, `username_hint`), and `sign_up_open`, true with `IS_REGISTRABLE` and a channel in `REGISTRATION_ENABLED_CHANNELS`: catalog offers sign-up only then. It carries `map_tiles_url` when `CATALOG_MAP_TILES_URL` is set. A frontend DMART does not serve can read the same from `GET /public/client-config`. The `backend_timeout` in that `config.json` is at least `REQUEST_TIMEOUT` + 5 seconds, so the server's own timeout answer arrives before the frontend gives up.

**The frontends' own `config.json`.** DMART serves cxb and catalog the first it finds of: the file named by `--cxb-config` (or `DMART_CXB_CONFIG`), `~/.dmart/config.json`, and the copy built into each app. Catalog looks in two places of its own before those: the file named by `--catalog-config` (or `DMART_CAT_CONFIG`), then `~/.dmart/cat-config.json`. Either gives catalog a different file from cxb's, and wins over the shared file even when `--cxb-config` named it; cxb reads neither. Like `DMART_CXB_CONFIG`, `DMART_CAT_CONFIG` is a variable of the server's environment, not a `config.env` key, where it would stop the start as an unknown one. The file's keys are `title`, `footer`, `short_name`, `display_name`, `description`, `default_language`, `languages` and `backend`, plus catalog's switches `enable_websocket`, `enable_messaging`, `enable_surveys`, `enable_poll`, `enable_reaction_and_comment`, `enable_public_view` and `enable_notifications`. A catalog DMART does not serve offers sign-up only when its own file says `"sign_up_open": true`. A blank `backend` means the page's own origin. Any other value must be a path under the page's own origin: both apps authenticate by a `SameSite=Lax` cookie, and on a sibling subdomain they read with it but cannot write (see [Base URL & Authentication](/api-docs#base-url--authentication)). cxb draws schema and workflow diagrams in the browser with Mermaid. With `plantuml_server` set, it shows that PlantUML server's drawing instead; that server must be reached under DMART's own origin (an absolute URL such as `https://dmart.example.com/plantuml`), since the page loads images from its own origin only.

## General Configuration

| Setting | Description | Default |
|---|---|---|
| `APP_URL` | Public base URL of the server, put in front of the short links `/managed/shortening/…` hands out. Empty makes them host-relative. An `https://` one also tells DMART which requests a TLS proxy passed on (see [HTTPS behind a proxy](#https-behind-a-proxy)). | `""` |
| `MAX_QUERY_LIMIT` | Hard cap on the number of records returned by a query. A `limit` of `-1` asks for it. | `10000` |
| `DEFAULT_QUERY_LIMIT` | Page size of a query that omits `limit`: the managed and public query routes, CSV, export, Parquet export and the MCP tools (which stop at 50). Above `MAX_QUERY_LIMIT` it is cut to the cap, with a startup warning. | `10` |
| `UI_LIST_LIMIT` | How many items cxb and catalog ask for when they load a whole list rather than a page: spaces, a space's folders, the schema, workflow, role, group and permission pickers, notifications and comments. Never above `MAX_QUERY_LIMIT`. | `1000` |
| `QUERY_TOTAL_CAP` | Largest exact `total` a query computes. Above it, `total` is the cap and `total_is_lower_bound` is `true`. 0 = unlimited. | `100000` |
| `QUERY_ARRAY_SORT_CAP` | Most rows a query sorted by a field inside an array (`payload.body.prices[].price`) may match; past it the query is refused with a 400, for every caller (see [Sorting, paging and totals](/query-search#sorting-paging-and-totals)). At least 1: there is no unlimited. | `1000` |
| `RETRIEVE_TOTAL_DEFAULT` | Whether a query that omits `retrieve_total` is counted. A skipped count reports `total` as `-1`. `/public/query` counts only when asked. | `true` |
| `ENABLE_SMART_SEARCH` | Plain words in a search match whole and partial words in entry values, with spelling correction, best match first. False keeps the plain substring match. | `true` |
| `SEARCH_TEXT_INDEX_BATCH_SIZE` / `SEARCH_TEXT_INDEX_PAUSE_MS` | Pace of the background job that fills the search text of rows that have none, such as rows written outside DMART's own saves (see [Plain-text search](/query-search#plain-text-search)): the most rows a batch takes (1–10000), and a pause in milliseconds (0–60000) after each batch, and after each step of a whole-table sweep that found nothing to fill. A batch that takes over a second halves the next one, down to 10 rows, and quick ones double it back up to this size. Each row filled is rewritten in every index on `entries`; a pause spreads that write load over longer. They are also [`dmart reindex-search`](/cli#29-reindex-search)'s default pace. | `500` / `0` |
| `SEARCH_TEXT_MAX_LENGTH` | Most characters of one entry's values its plain-word search text holds, 1000–500000; a word past it is not found. Above the default the text also stops before its distinct words outgrow what PostgreSQL can index, so a save is never refused for it. A larger value makes saving a very large entry slower. Entries saved before a change keep their text until saved again or [`dmart reindex-search`](/cli#29-reindex-search). A value outside the range stops the server from starting; a CLI command warns and uses the default. | `100000` |
| `ENABLE_SCHEMA_REFERENCE_BACKFILL` | Runs the background job that links records to the schema they name (see [Payload schemas](/data-model#payload-schemas)), at start and then hourly. False turns it off; a record is still linked whenever it is written. Servers sharing one database each run it over the same rows, so keep it on in one of them. | `true` |
| `SCHEMA_REFERENCE_BACKFILL_BATCH_SIZE` / `SCHEMA_REFERENCE_BACKFILL_PAUSE_MS` | Pace of that job: rows per batch (1–10000), and a pause between batches in milliseconds (0–60000). A pause spreads its writes over longer on a large or replicated database. | `500` / `0` |
| `UNIQUENESS_MAX_PROBES` | Most searches one uniqueness rule may run for a single write; past it the write is refused | `1000` |
| `EVENTS_LOG_MAX_BYTES` | Size at which a space's `events.jsonl` rolls over (one previous file is kept). 0 = never. | `52428800` (50 MiB) |
| `URL_SHORTER_EXPIRES` | Short-link expiration (seconds) | `3600` |
| `REQUEST_TIMEOUT` | Seconds a request may run before DMART stops it and answers 504. WebSockets, `/mcp`, and zip import and export (`/managed/import`, `/managed/export`) run without it. | `35` |
| `MAX_UPLOAD_SIZE_MB` | Largest file, in MB (1–500), accepted by the routes that take one: `resource_with_payload` (managed and public), `resources_from_csv`, `import` and public `attach`. The file is held in memory while it is stored, and must arrive within `REQUEST_TIMEOUT`. Every other request stays capped at 50 MB, or at this limit when it is lower. Keep the reverse proxy's body limit at least this high. | `50` |
| `JQ_TIMEOUT` | Timeout (seconds) for the `jq` subprocess used by join sub-queries carrying a `jq_filter` | `2` |
| `JQ_MAX_CONCURRENCY` | How many `jq` subprocesses may run at once, process-wide; `/public/query` and `/public/execute` draw from a pool of their own, at most 2 (see [jq](/query-search)) | `4` |
| `JQ_QUEUE_TIMEOUT_SECONDS` | Seconds a request waits for a free `jq` slot before it fails | `5` |

**Outbound calls** (see also [What DMART connects to](#what-dmart-connects-to)) have timeouts of their own, each 1–3600 seconds: `SMTP_TIMEOUT`, `SMS_TIMEOUT`, `OAUTH_TIMEOUT` and `EMBEDDING_TIMEOUT`, listed with their services below. Startup warns when one of them, times the calls a request makes in a row (up to three for a social sign-in), is not shorter than `REQUEST_TIMEOUT`: the request's own deadline would cut it off first, and the client would get a bare timeout instead of the call's error.

## Server & Network

| Setting | Description | Default |
|---|---|---|
| `LISTENING_HOST` | Hostname/IP the Kestrel server binds to | `"0.0.0.0"` |
| `LISTENING_PORT` | Port the server listens on (HTTP + WebSocket share this port) | `8282` |
| `CXB_URL` | URL path prefix for the embedded CXB admin SPA. Set to `/` to serve it at the root. A prefix holding `..`, `//`, a space, a quote, `<`, `>`, `?`, `#` or `\` stops startup. | `"/cxb"` |
| `CAT_URL` | URL path prefix for the embedded Catalog SPA, under the same rule as `CXB_URL` | `"/cat"` |
| `CATALOG_MAP_TILES_URL` | The base map under catalog's map blocks: one PMTiles file in the Protomaps basemap schema, read with HTTP range requests. A path on this origin (`/maps/world.pmtiles`, served by the reverse proxy), or an `https://` URL such as a CDN's, whose origin alone is added to catalog's `connect-src`; that origin then sees which areas readers look at. Anything else, or a URL with credentials, a query or a fragment, stops startup. Empty draws the points on a plain background. | `""` |
| `ALLOWED_CORS_ORIGINS` | Comma-separated origins allowed to make cross-site requests, each `scheme://host[:port]`. Empty allows only the same-host origin. `*`, `null`, or an entry with a path, query or user name stops startup. | `""` |
| `TRUSTED_PROXIES` | Comma-separated IPs/CIDRs whose `X-Forwarded-For` and `X-Forwarded-Proto` are trusted (for the real client IP, and whether the client came over HTTPS, behind nginx/an LB). Loopback is always trusted. An entry that does not parse, or a `/0` range, stops startup. A CIDR entry must name the network address: `10.0.0.0/24`, not `10.0.0.5/24`. | `""` |
| `FORWARDED_FOR_HOP_COUNT` | Number of proxy hops in front of DMART. At least 1: 0 counts as 1. | `1` |
| `OTLP_ENDPOINT` | OpenTelemetry collector endpoint for metrics/traces, an absolute `http://` or `https://` URL; anything else stops startup (see [What DMART connects to](#what-dmart-connects-to)). Empty disables observability entirely. | `""` |

With `ASPNETCORE_URLS` set in the environment, that names the listen address instead of `LISTENING_HOST` and `LISTENING_PORT`. `dmart selfcheck`, and `dmart cli` given no URL, reach the server at `LISTENING_HOST`:`LISTENING_PORT` from the same `config.env`, reading a wildcard host such as `0.0.0.0` as `127.0.0.1`. Signing in without a password, with a token minted from this `config.env`, they send that token only to that address or a loopback one (`localhost`, `127.0.0.0/8`, `::1`), and refuse any other URL before a token is minted (see [CLI](/cli#19-cli)).

### HTTPS behind a proxy

Behind a reverse proxy that terminates TLS, requests reach DMART as plain HTTP. It takes such a request as HTTPS when either holds:

- **The proxy says so:** the request comes through an address in `TRUSTED_PROXIES`, or a loopback one, with `X-Forwarded-Proto: https`.
- **The host says so:** the request is for the host that `APP_URL`, `OIDC_ISSUER` or `JWT_ISSUER` names as an `https://` URL, with that URL's port or with none.

On such a request the session and device cookies are `Secure`, the `backend` in the frontends' `config.json` is an `https://` address, and the response carries `Strict-Transport-Security: max-age=31536000; includeSubDomains`. A browser that sees that header insists on HTTPS for the host and all its subdomains for a year, so with `APP_URL="https://example.com"` it covers every `*.example.com` site, DMART's or not.

Any other host, an IP address or an explicit port, such as `http://dmart.example:8282`, stays plain HTTP, so an internal address keeps working beside the public one. Plain HTTP straight to port 80 of the public host does not: the browser drops the `Secure` cookie, and nobody can sign in there.

### What DMART connects to

Over HTTP, DMART calls the SMS gateway, the embeddings endpoint, the OpenTelemetry collector, a replica's primary, and Google, Facebook and Apple. Each address is a setting or a constant: no API caller can name one, and a JSON Schema `$ref` is never fetched.

- **Checked at start.** `EMBEDDING_API_URL`, `OTLP_ENDPOINT` and, with SMS on and not mocked, `SEND_SMS_OTP_API` and `SEND_SMS_API` must each be an absolute `http://` or `https://` URL without a fragment. Otherwise DMART refuses to start and names the setting. `EMBEDDING_API_URL` also takes `mock://`, for tests.
- **No redirects.** A redirect is not followed, so set each address to its final URL. An SMS gateway at `http://` that redirects to `https://` delivers nothing, and each message is logged as an error naming where the gateway pointed, until the setting says `https://`.
- **No link-local or cloud-metadata address:** `169.254.0.0/16`, `fe80::/10`, `fd00:ec2::254`, `fd20:ce::254` and `100.100.100.200`, in IPv4-mapped form too. `EMBEDDING_API_URL`, `OTLP_ENDPOINT`, `DIRECTORY_REPLICA_OF`, or an SMS endpoint checked at start, that names one as its host stops startup. A host name is resolved once per connection, and its link-local and metadata addresses are left out: one that resolves only to such addresses fails when it is called, and one with another address beside them is called at that one. Loopback, `0.0.0.0` and private addresses are called as usual. Under rootless Podman 5.3 or later with pasta, `host.containers.internal` is `169.254.1.2`, so reach a service on the container's host by the host's own address.
- **Through a proxy** (`HTTPS_PROXY` and the like), the proxy's address is the one checked; where the proxy connects is the proxy's to allow.
- **The collector** is called by OpenTelemetry's own client: its URL is checked at start, but the redirect rule and the check on what a name resolves to do not cover it.

Set each gateway's endpoint to its final address. To check one, this prints a 3xx, and the address it points to, when it redirects:

```bash
curl -s -o /dev/null -X POST -w '%{http_code} %{redirect_url}\n' "$SEND_SMS_OTP_API"
```

When an SMS gateway answers an error, DMART reads at most 16 KB of the answer, within `SMS_TIMEOUT`, and logs its first 1,000 characters, with the message, as sent or as JSON escapes it, and every run of four or more of its digits cut out, each shown as `[message]`. Its log lines name the gateway's address without its query string, where a key often rides.

## Database & Storage

**DMART keeps all runtime data in one SQL database: PostgreSQL (via Npgsql) or SQLite.** PostgreSQL is the full tier. SQLite is a reduced tier for a single node, the edge, development and CI, and the default for the RPM, DEB and APK packages and the container. There is no Redis and no filesystem runtime store; all caches are in-process.

| Setting | Description | Default |
|---|---|---|
| `DATABASE_DRIVER` | `postgresql` (or `postgres`) or `sqlite`; any other value stops startup. Unset, DMART picks PostgreSQL when `POSTGRES_CONNECTION` or `DATABASE_PASSWORD` is set or another `DATABASE_*` connection setting differs from its default, and SQLite otherwise; the startup log says which and why. | `""` (inferred) |
| `SQLITE_PATH` | The SQLite database file, used only on SQLite. Relative paths resolve against the working directory; the packages use `/var/lib/dmart/dmart.db`. Keep it on a local disk, not NFS. | `"dmart.db"` |
| `AUTH_CACHE_TTL` | Seconds the per-request user and session lookups are cached. 0 = check the database on every request. The node that ends a session or deactivates a user evicts at once; on other replicas the session or user keeps working for up to this long. | `5` |
| `AUTHZ_CACHE_TTL` | Seconds a user's resolved permissions are cached. The node that changes them evicts at once; this bounds how stale other replicas can be. 0 turns the cache off: every request resolves permissions afresh. | `60` |

**What SQLite costs.** Payload filters (`@payload.body.x:v`) scan every row, with no index, so their cost grows with the corpus. One writer runs at a time. `ILIKE` folds case for ASCII letters only. A number stored as a JSON string sorts as text. `sum` and `avg` are floating point. Semantic search and four aggregation reducers ([Query & Search](/query-search)) are PostgreSQL only. The database runs in WAL mode, which keeps `-wal` and `-shm` files beside it, so a file backup copies all three together (or use `dmart export`). It serves one node: the locks that let several DMART processes share a database are PostgreSQL's. Use PostgreSQL when a payload-filtered query over the whole corpus must stay under about 50 ms, or when write latency under concurrent writers must stay bounded.

**Storage that does not survive a reboot.** On Linux, startup warns with `NON_DURABLE_STORAGE` when `SPACES_FOLDER` or the SQLite file sits on a tmpfs or ramfs. The usual cause is a volume that failed to mount, leaving the empty directory beneath it in use.

On PostgreSQL, provide a full connection string with `POSTGRES_CONNECTION`, or leave it unset and let DMART assemble one from the individual `DATABASE_*` components below.

### PostgreSQL Connection

| Setting | Description | Default |
|---|---|---|
| `POSTGRES_CONNECTION` | Full Npgsql connection string. When set, the component settings below are ignored. | `""` (unset) |
| `DATABASE_HOST` | Database hostname | `"localhost"` |
| `DATABASE_PORT` | Database port | `5432` |
| `DATABASE_USERNAME` | Database username | `"dmart"` |
| `DATABASE_PASSWORD` | Database password | `""` |
| `DATABASE_NAME` | Database name | `"dmart"` |
| `DATABASE_SSL_MODE` | TLS to PostgreSQL: `Disable`, `Allow`, `Prefer`, `Require`, `VerifyCA` or `VerifyFull`. Unset, `Require` for any host but `localhost`, a loopback address or a socket directory. `Require` encrypts but does not check the certificate; `VerifyFull` does. A server without TLS needs `Prefer` or `Disable`. Any other value stops startup. | `""` (by host) |
| `DATABASE_POOL_SIZE` | Connection pool size. The pool opens at most this plus `DATABASE_MAX_OVERFLOW` connections. | `10` |
| `DATABASE_MAX_OVERFLOW` | Connections allowed beyond `DATABASE_POOL_SIZE` | `10` |
| `DATABASE_POOL_TIMEOUT` | Seconds to wait for a connection (Npgsql `Timeout`) | `30` |
| `DATABASE_POOL_RECYCLE` | Seconds an idle pooled connection is kept before it is closed (Npgsql `Connection Idle Lifetime`) | `1800` |
| `DATABASE_KEEPALIVE` | Seconds of socket inactivity before a keepalive probe is sent. 0 disables. | `30` |
| `DATABASE_MAX_AUTO_PREPARE` | How many of the most-reused statements Npgsql prepares per connection. 0 disables. Ignored with `POSTGRES_CONNECTION`. | `200` |
| `SCHEMA_INIT_LOCK_TIMEOUT_MS` | Milliseconds a start's schema update waits for a table's lock, 0–600000. While it waits, every query on that table queues behind it. Past the limit the start gives up the lock, so nothing waits behind it, and tries again 5 seconds later, then up to a minute apart, logging each try; it serves nothing until the update is done. Statements still run as long as they take, and `dmart migrate` waits as long as it takes. 0 waits as long as it takes. | `0` |

**Time zone.** DMART stores timestamps as the app host's local wall-clock time, with no time zone (see [Data Model](/data-model)). It pins each PostgreSQL session's time zone to the app host's, so the database's own clock agrees, unless the connection string sets `Timezone=` itself.

**Session name.** DMART names its PostgreSQL sessions `dmart@<host>`, after the app host's name. It shows as `application_name` in `pg_stat_activity` and as `%a` in the database's log, so two DMART nodes, or DMART and another service signing in as the same role, can be told apart. A `POSTGRES_CONNECTION` that sets `Application Name` keeps its own.

**Extensions.** At start DMART runs `CREATE EXTENSION IF NOT EXISTS` for `pgcrypto` and `pg_trgm`, so the PostgreSQL server must have them installed: on Fedora, RHEL and their kin they come with `postgresql-contrib`, on Debian and Ubuntu with the server itself. Both are trusted extensions, so a role that owns the database creates them; for any other role, a superuser runs the two statements on that database first.

**No Kerberos.** DMART turns off the PostgreSQL client's GSS (Kerberos) encryption, so a connection loads no Kerberos library, which the Alpine package does not install. A `POSTGRES_CONNECTION` that sets `GSS Encryption Mode` keeps its own.

### Spaces Folder (import/export only)

The on-disk `spaces/` + `.dm/meta.*.json` layout is a transfer/backup format used only by `import`, `export` and `seed` — never as a live store. `SPACES_FOLDER` defaults empty. When set, it is where `dmart seed` copies the bundled sample spaces, and the root of an optional append-only audit trail: each space's events go to `<SPACES_FOLDER>/<space>/.dm/events.jsonl` (rolled over at `EVENTS_LOG_MAX_BYTES`), which `events` queries read. Empty, no audit trail is written.

### SQL over SQLite datasets (opt-in)

With `DATA_ASSET_SQL=true`, a SQLite database, CSV file or JSON Lines file stored as a `data_asset` attachment can be queried with one read-only `SELECT` by anyone who may download it: through `POST /managed/data-asset/query`, the `dmart_sql` MCP tool, or a saved `sql_query` entry (see [SQL over SQLite datasets](/api-docs#sql-over-sqlite-datasets)). While it is on, an upload of a SQLite dataset that is not a sound database is refused. A value out of range stops the server from starting.

| Setting | Description | Default |
|---|---|---|
| `DATA_ASSET_SQL` | Turns SQL over datasets on. Off, its routes answer `INVALID_ROUTE` and its MCP tools an error. | `false` |
| `DATA_ASSET_SQL_TIMEOUT_MS` | Milliseconds a query may run before it is stopped (`SQL_TIMEOUT`), 100–60000 | `2000` |
| `DATA_ASSET_SQL_MAX_ROWS` | Most rows a query returns, and the `limit` of one that names none, 1–100000 | `1000` |
| `DATA_ASSET_SQL_MAX_CONCURRENT` / `DATA_ASSET_SQL_MAX_CONCURRENT_PER_USER` | Queries running at once on the server, and for one caller; past either, `SQL_BUSY` (HTTP 503). At least 1. | `4` / `2` |
| `DATA_ASSET_SQL_CACHE_DIR` | Where datasets are copied out of the database to be opened, and the tables built from CSV and JSON Lines datasets are kept. Empty: a new private directory under the system temp directory, removed at shutdown. | `""` |
| `DATA_ASSET_SQL_CACHE_MB` | Megabytes of copies kept there; the least recently used go first. At least 1. | `1024` |

## Security & Authentication

Authentication is JWT Bearer with Argon2id password hashing. Session tokens are signed RS256 with a key DMART makes itself, which lets other services verify them from `/oidc/jwks` without being able to sign one (see [Keys](#keys)). No other signature counts. With `ENABLE_MCP=true` DMART also runs an OAuth 2.1 authorization server for MCP clients, and with `OIDC_ISSUER` set, an OpenID Connect provider that signs its tokens with its own RSA key and issues services their own tokens.

### JWT & Sessions

| Setting | Description | Default |
|---|---|---|
| `JWT_ISSUER` | Expected `iss` claim. The public base of the MCP OAuth discovery URLs is the first of `JWT_ISSUER`, `OIDC_ISSUER` and `APP_URL` that is an absolute `http(s)` URL, else the request's host; behind a path prefix set `JWT_ISSUER` to the public URL (`https://host.example/dmart`). Changing it invalidates every token already issued. | `"dmart"` |
| `JWT_AUDIENCE` | Expected `aud` claim | `"dmart"` |
| `JWT_ACCESS_EXPIRES` | Access-token lifetime (seconds) | `2592000` (30d) |
| `JWT_REFRESH_DAYS` | Refresh-token lifetime (days). Only `/oauth/token` issues refresh tokens; `/user/login` gives one long-lived access token. | `30` |
| `JWT_REQUIRE_TOKEN_USE` | Has no effect: every token DMART accepts carries a `token_use` claim matching its type. | `false` |
| `KEYS_DIR` | Where DMART keeps the keys it makes (see [Keys](#keys)), as an absolute path. Empty: `keys` in systemd's state directory (`/var/lib/dmart/keys` for the RPM and DEB packages), else `/var/lib/dmart/keys` when it exists and the account may enter it (the APK package's service makes it), else `keys` beside the `config.env` that `BACKEND_ENV` names when that directory may be written, else `~/.dmart/keys`. | `""` |
| `MAX_SESSIONS_PER_USER` | Max concurrent sessions per user; past it the oldest sessions end | `5` |
| `SESSION_INACTIVITY_TTL` | Idle seconds before a JWT is rejected and its session deleted (0 = disabled) | `0` |
| `SESSION_MAX_LIFETIME_SECONDS` | Hard cap on the `/oauth/token` refresh-token chain from original login (0 = disabled) | `2592000` (30d) |
| `LOGOUT_ON_PWD_CHANGE` | Invalidate all sessions on password change | `true` |
| `CSRF_PROTECT_COOKIE_AUTH` | Gate cookie-borne auth against cross-site requests (bearer-header callers unaffected) | `true` |

#### Keys

DMART makes the keys it needs itself at its first start, in `KEYS_DIR`: the directory `0700` and each file `0600`, owned by the account DMART runs as. A key or directory others may read is closed to them when DMART owns it, and refused when it does not.

- **The signing key, one per node:** an RSA key in `KEYS_DIR/signing-key.pem`, or in `OIDC_SIGNING_KEY_FILE` when a deployment names one it already has. It signs session tokens, and the OpenID Connect provider's tokens when that is on.
- **Every node's public key, in the database:** each node registers its own at start and every five minutes, every node accepts a token any registered key signed, and `/oidc/jwks` lists them all. Nodes behind one load balancer share nothing but the database: a new node registers and is trusted, and no secret is copied between them. A key no node has registered again for longer than any token it signed can live, plus a day, drops out.
- **The authenticator apps' key,** `KEYS_DIR/totp-key`, which every node needs the same copy of: see [Security Keys and Authenticator Apps](#security-keys-and-authenticator-apps).
- **The one-time codes' hashing key,** in the database, made by the first node and shared by all; or `KEYS_DIR/otp-hash-key`, when an operator puts one there (32 or more random bytes, in base64). Every node then needs the same copy, and the database's key still checks codes issued under it. DMART never creates the file, and logs the key's id and source at start. Session tokens are stored as a SHA-256 and need no key.
- **The MCP request-state key,** in the database, made by the first node and shared by all. It signs the state an MCP 2026-07-28 request carries while it asks the person to confirm something, so the answer may reach any node (see [Model Context Protocol](/api-docs#model-context-protocol-mcp)). No file stands in for it.

Keep `KEYS_DIR` with the backups: a node that loses its signing key makes a new one at its next start, and the tokens it signed end.

- **Changing a node's key.** Move `signing-key.pem` aside and restart. The node makes a new key and registers it, and the old one, no longer registered again, keeps verifying what it signed until those tokens have expired. `OIDC_SIGNING_KEY_PREVIOUS_FILE` can name it as well: published and verifying, never signing.
- **On the host.** `dmart cli` and `dmart selfcheck`, given no password, sign their token with the node's key, so run them as the account DMART runs as (`sudo -u dmart` for the packages), with the same `KEYS_DIR`. They never create a key.

### Brute-force & Rate Limiting

| Setting | Description | Default |
|---|---|---|
| `MAX_FAILED_LOGIN_ATTEMPTS` | Wrong passwords and codes before an account is auto-locked (0 = never lock) | `5` |
| `LOCKOUT_COOLDOWN_SECONDS` | Seconds with no sign-in attempt before a locked account unlocks (0 = locked until an admin unlocks) | `900` |
| `AUTH_RATE_LIMIT_PER_MINUTE` | Per-address cap per 60s (HTTP 429 beyond it) on every route that takes a credential or sends a code — sign-in, codes, password reset, registration, social sign-in, `/oauth/*`, the OIDC sign-in form and `/oidc/token` — plus `/public/submit`, anonymous uploads, the routes that change an account's keys, app or SSH keys, profile updates and self-deletion, WebSocket handshakes and `/ws/ticket`, and short links. The LDAP face allows as many failed binds per address. At least 1. | `10` |
| `PUBLIC_RATE_LIMIT_PER_MINUTE` | Per-address cap on all `/public` calls per 60s. Behind a proxy it needs `TRUSTED_PROXIES`, or every visitor shares one bucket. 0 disables. | `600` |
| `INTROSPECT_RATE_LIMIT_PER_MINUTE` | Per-address cap on `POST /oidc/introspect` and on the directory feed (`/managed/directory-feed`) per 60s, apart from the sign-in cap, since a service may introspect on every request it serves. Each call still authenticates its client. Behind a proxy it needs `TRUSTED_PROXIES`. 0 disables. | `600` |
| `ACCESS_CHECK_RATE_LIMIT_PER_MINUTE` | Cap on `POST /oidc/access-check` per 60s for each calling client, on each node: a service asking whether the person using it may view entries (see [Asking whether a person may view entries](/api-docs#asking-whether-a-person-may-view-entries)). Counted by client, not address, so services behind one proxy keep their own. 0 disables; below 0 stops startup. | `600` |
| `MCP_RATE_LIMIT_PER_MINUTE` | Cap on `/mcp` requests per 60s for each signed-in account (each address when none), apart from `PUBLIC_RATE_LIMIT_PER_MINUTE`. Past it, HTTP 429 with `Retry-After`. 0 disables; below 0 stops startup. | `120` |
| `MAX_OTP_VERIFY_ATTEMPTS` | Guesses allowed against one OTP code, live or expired. Past them, every guess at it, the right code included, answers as a wrong code. 0 means 5: no code takes unlimited guesses. | `5` |
| `LOCK_PERIOD` | Seconds a `PUT /managed/lock` stays held before another user can take it | `300` |
| `REPAIR_LEGACY_LOCKOUTS_ON_START` | At startup, release the account locks an older release wrote as `is_active=false`. A no-op once repaired. | `true` |

These limits are server-wide. They apply the same way to web, mobile and admin accounts; bot accounts are never locked by `MAX_FAILED_LOGIN_ATTEMPTS`, though their failures are still counted.

#### One sign-in attempt

```mermaid
flowchart TD
    start(["Sign-in attempt"]) --> atmax{"Locked?"}
    atmax -- yes --> quiet{"Cool-down<br/>over?"}
    quiet -- no --> touch["Restart the cool-down"]
    touch --> locked(["USER_ACCOUNT_LOCKED"])
    quiet -- yes --> clear["Unlock:<br/>attempt_count = 0"]
    clear --> cred
    atmax -- no --> cred{"Password<br/>or code right?"}
    cred -- yes --> ok(["Signed in,<br/>attempt_count = 0"])
    cred -- no --> inc["attempt_count + 1"]
    inc --> reached{"Limit<br/>reached?"}
    reached -- yes --> locked
    reached -- no --> wrong(["Wrong password<br/>or code"])
```

*Locked* means `attempt_count` has reached `MAX_FAILED_LOGIN_ATTEMPTS`. *Cool-down over* means no attempt for more than `LOCKOUT_COOLDOWN_SECONDS`. A wrong code, or the right one sent after it expired, also uses up one of that code's own `MAX_OTP_VERIFY_ATTEMPTS`. Wrong passwords at the login, OIDC and MCP sign-in forms, wrong or expired codes at login and password reset, a wrong current password on a profile change or at `/user/validate_password`, a wrong current password when an account changes its own email or phone, and failed LDAP binds all add to the same counter.

#### The account over time

```mermaid
stateDiagram-v2
    state "No failures" as Clean
    state "Some failures" as Counting
    state "Locked" as Locked
    [*] --> Clean
    Clean --> Counting : wrong
    Counting --> Counting : wrong
    Counting --> Clean : right
    Counting --> Locked : wrong, limit reached
    Locked --> Locked : any attempt restarts the cool-down
    Locked --> Clean : cool-down passes, or admin unlocks
```

The cool-down counts from the **last** attempt, not from when the lock started, so every attempt while locked starts it again, even one with the correct password. With the defaults:

| Time | What happens | Result |
|---|---|---|
| 10:00–10:02 | 5 wrong passwords | The 5th locks the account |
| 10:10 | The correct password | Refused: still locked, and the 15 minutes now run to 10:25 |
| 10:26 | The correct password | Unlocked and signed in |

A lock does not sign the user out: access tokens already issued keep working until they expire, but refreshing them at `/oauth/token` is refused. An admin unlocks an account early with a user update carrying `unlock: true`, which is what the "clear on save" box in CXB and the catalog sends. An `attempt_count` sent in an update is ignored, so a client that posts a user record back can neither clear a lock nor lower the counter. Nobody unlocks their own account this way, and unlocking an admin account takes a global admin or the admin that owns it.

### Registration, OTP & Profiles

| Setting | Description | Default |
|---|---|---|
| `WEB_DEVICE_OTP` | A trusted browser for accounts of type `web`, for tightly secured instances. On, a web account signs in with its password, or through Google, Facebook or Apple, only from the browser it last signed in to with a one-time code, and only once its email or phone is verified. See [Trusted Browser](/access-control#trusted-browser-web_device_otp). | `false` |
| `IS_REGISTRABLE` | Allow self-registration via `POST /user/create`, and the accounts `ENABLE_OTP_IMPLICIT_REGISTRATION` creates. Catalog links to its sign-up page only while it is on and `REGISTRATION_ENABLED_CHANNELS` names a channel. | `false` |
| `IS_OTP_FOR_CREATE_REQUIRED` | Require a verified OTP for account creation, so each address a registrant gives is proved by a code. The server refuses to start with it off while `IS_REGISTRABLE=true`: anyone could then claim someone else's address before its owner registers. | `true` |
| `ALLOW_ANONYMOUS_CHECK_EXISTING` | Whether `GET /user/check-existing` answers a caller with no session. False answers it `NOT_AUTHENTICATED`. | `true` |
| `REQUIRE_STEP_UP_FOR_SELF_DELETE` | `POST /user/delete` needs the account's current `password` in its body, for an account that has one. Off, a body without one is accepted; a password that is sent is checked either way. | `false` |
| `OTP_TOKEN_TTL` | One-time-password time-to-live (seconds). An expired code is never redeemed: sent after it, the code that was issued answers `OTP_EXPIRED` (308), and any other code answers as a wrong one. | `300` |
| `OTP_LENGTH` | Digits in a one-time code, 4–9. Each digit fewer makes a code ten times easier to guess, so startup warns below 6. | `6` |
| `ALLOW_OTP_RESEND_AFTER` | Minimum seconds between codes sent to one destination, counted separately for password reset and for every other purpose. A request inside it answers success and sends nothing. Replaces the retired `ALLOW_PASSWORD_RESET_RESEND_AFTER`. | `60` |
| `MAX_OTP_REQUESTS_PER_DAY` | Cap on codes sent to one destination in a rolling 24 hours, counted the same two ways (0 = no cap) | `10` |
| `OTP_HISTORY_RETENTION_DAYS` | Days used and expired codes are kept before they are purged. 0 = never purged. | `2` |
| `REGISTRATION_ENABLED_CHANNELS` | Channels self-registration accepts: `email` and/or `msisdn`. Empty closes self-registration. | `"email,msisdn"` |
| `REGISTRATION_EMAIL_DOMAINS` | Comma-separated email domains a user may give their own account: when registering (`/user/create`, and the account `ENABLE_OTP_IMPLICIT_REGISTRATION` creates) and when changing their own email (`/user/verify-contact`). `a.com,b.org` allows `x@a.com` and `x@b.org`, not `x@mail.a.com`: list each subdomain. A registration, or a code for a new address, outside them is refused with the list of allowed domains, and no code is sent; a code sign-in's implicit registration is refused silently, as the rest of its gate is. Admins creating or editing users are not limited, and an email an account already has keeps working, for confirming it and for sign-in codes. Empty allows any domain. | `""` |
| `OTP_SHORTNAME_CHANNELS` | Whether `/user/otp-request`, the sign-in by code and `/user/password-reset-confirm` take a shortname, and where its code goes: `msisdn` and/or `email`, in order of preference. The account's first verified contact among them gets the code, else its first contact among them. `none` refuses a shortname on all three, so callers name the phone or email: shortnames are public, and resolving one lets anyone who knows a username have codes sent to that person and use up that address's resend cooldown and daily cap. An admin's sign-in (password, then password and code) is not affected, and its code keeps the default order. A reset by hosted mailbox follows the setting, and the default order under `none`. An unknown or repeated channel, or an empty value, stops the server from starting. | `msisdn,email` |
| `EMAIL_CONTACT_ONLY_ROLES` | Comma-separated roles whose accounts sign in by phone alone. On an account that holds one, has a phone and no password, and is not of type `admin`, the email is for contact only: no sign-in or reset code goes to it, and no social sign-in reaches the account through it. Adding or changing that email then takes only a code sent to the new address. Changing the phone still takes a code to the current phone, and a code to the email does not count for it. Someone who loses the phone cannot recover the account through the email, so check that nothing signs these accounts in by email first. Empty changes nothing. | `""` |
| `ENABLE_OTP_IMPLICIT_REGISTRATION` | Let a code sign-in with an unknown email or phone create the account instead of failing, under the same gates as `/user/create` (`IS_REGISTRABLE` and the channel) | `false` |
| `REGEX_CONFIG_PATH` | JSON file overriding the `email` and `msisdn` patterns, the password rule (`password`, with the `password_hint` a refused password is told) and the username rule (`username`, with its `username_hint`); see the rules file below. Empty = `~/.dmart/regex.json`. The built-in password rule is 8–64 characters with a digit and an uppercase letter. | `""` |
| `USER_CREATE_DEFAULT_ROLE` | Single role assigned to every self-created user (self-service create ignores roles in the body) | `""` (none) |
| `USER_CREATE_DEFAULT_GROUP` | Single group assigned to every self-created user | `""` (none) |
| `USER_CREATE_DEFAULT_SERVICES` | Services every self-created user starts with, comma-separated (e.g. `matrix`): at sign-up, a code sign-in that creates the account, and a sign-in plugin's create. The `services` a sign-up sends are ignored. Each must be a valid service name, and in `USER_SERVICES` when that is set, or the server does not start. An admin's create keeps the services it sends. | `""` (none) |
| `USER_PROFILE_PAYLOAD_PROTECTED_FIELDS` | CSV of payload fields users cannot set on their own account: at sign-up, through `POST /user/profile`, or through `/managed/request` with a grant on their own record. One sent back with the value it holds is accepted. A global admin is not held. | `""` |
| `USER_PROFILE_PAYLOAD_EDITABLE_FIELDS` | CSV of the only payload fields users may set on their own account, in the same three places. Any other field is protected, including one added to the user schema later. Empty: every field the protected list does not name. Both apply when both are set. | `""` |
| `USER_PAYLOAD_SCHEMA` | The payload schema (in `management/schema`) a self-registered account gets, at `/user/create` and when a code sign-in creates the account (`ENABLE_OTP_IMPLICIT_REGISTRATION`). It is the only schema a user's own request may name: at sign-up, and on the profile while the record has none. Empty: users name no schema, and only an admin gives a user one. A value that is not a valid shortname stops the server from starting. See [User Profile Protection](/access-control#6-user-profile-protection). | `""` |
| `ALLOWED_SUBMIT_MODELS` | CSV of `space.schema` pairs allowed for `/public/submit` and anonymous uploads, matched exactly, case included (empty = none). At start, dmart logs an `ALLOWED_SUBMIT_MODELS:` warning for each pair that is not `space.schema` or names a space that does not exist, which allows nothing, and each that names a schema the space does not hold, under which what is submitted is stored unvalidated. | `""` |
| `USER_DELETION_MODE` | `soft` keeps a deleted user's row, marked deleted and stripped of contacts, password, mailbox, aliases, services, SSH keys, security keys, authenticator app, recovery codes, Google, Facebook and Apple links, and the `payload.body` fields the users folder's `unique_fields` names: the account leaves user listings and their totals, and stays in exports. `hard` deletes it with the entries and attachments the user owns (an entry with every attachment beneath it, whoever owns that), their history and the account's own, its sessions and locks; the history the user wrote on records that stay is kept, and the spaces, roles, groups, permissions and users it owned pass to `dmart`, as does a folder of its that holds another owner's entry. An admin's hard delete of a user who has created records needs `force: true`. `POST /user/delete`, a user deleting themself, takes only the records the user may delete, each judged as their own delete request would be; if any they own are left, the account is soft-deleted instead, and the answer says how many (`records_kept`). See [Deleting a user](/entity-lifecycle#deleting-a-user). | `"soft"` |

**The rules file.** The JSON file at `REGEX_CONFIG_PATH` may hold `email`, `msisdn`, `password`, `password_hint`, `username` and `username_hint`:

```json
{
  "email": "^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\\.[A-Za-z]{2,}\\z",
  "password": "^.{12,64}\\z",
  "password_hint": "Use at least 12 characters.",
  "username": "^[a-z][a-z0-9_]{2,31}\\z",
  "username_hint": "3-32 lowercase letters, digits and _, starting with a letter."
}
```

- **A missing file, key or empty value** keeps the built-in rule. A rule that does not compile is logged, and the built-in one applies.
- **`password`** applies to every new password (registration, profile, reset, an admin's create), never to stored ones.
- **`username`** applies to a username a person chooses for a new user: a registrant's `shortname` at `/user/create`, an admin's create, and `dmart import-ldif`. It can only narrow DMART's own shortname rule (letters, digits and `_`, up to 64 characters), since a name must match both. A name the server makes is not held to it. Where DMART's usernames become Matrix IDs, use a Matrix-safe rule such as the one above.
- **The hints** are what a refused password or username is told, and sign-up forms show them, so set each one whenever you change its rule.

### Admin Accounts

Accounts of type `admin` sign in with their password and a one-time code, both checked: once the password checks out, the server sends the code. An admin with a security key or an authenticator app is sent no code; the key or app takes its place (see [Security Keys and Authenticator Apps](#security-keys-and-authenticator-apps)). An admin resets its password by code only while `force_password_change` is set on the account, which only a global admin, or the active admin that created the account, may set, and only from inside `ADMIN_IP_ALLOWLIST`.

Management's users, roles, permissions and groups are for accounts of type `admin` and the built-in `dmart`. Another account's grants on them count only through the two exemptions below (see [The Management Space](/access-control#the-management-space)). At every start the log names, as `MANAGEMENT_ADMIN_ONLY`, each role whose grants there the rule limits for an account that holds it, with how many hold each; `dmart check management hard` names the same.

| Setting | Description | Default |
|---|---|---|
| `ADMIN_IP_ALLOWLIST` | IPs and CIDR ranges admin accounts may sign in and work from, checked at sign-in and on every request. Empty = no address limit. Behind a proxy it needs `TRUSTED_PROXIES`. An entry that does not parse stops startup. | `""` |
| `ADMIN_USER_TYPE` | Type the built-in `dmart` account is held to at every start: `web` or `admin`. As `admin` it signs in with its password and a code, so it needs an email or phone the server can send to; becoming one ends its sessions. Setting `web` again and restarting is the way back in when codes stop arriving. As `web` it is held to `WEB_DEVICE_OTP`, so it needs a verified email or phone before that is turned on. | `"web"` |
| `MANAGEMENT_EXEMPT_ACCOUNTS` | Comma-separated accounts, such as a bot, whose grants in the management space count although they are not of type `admin`. Naming `anonymous` stops startup. | `""` |
| `MANAGEMENT_EXEMPT_ROLES` | Comma-separated roles whose grants in the management space count for every account that holds them. Naming `world`, `logged_in` or the `USER_CREATE_DEFAULT_ROLE` role stops startup: what every caller holds never reaches the management space. | `""` |

### Security Keys and Authenticator Apps

A security key, a passkey or an authenticator app is an account's second factor, with its password. Each is opt-in: nothing changes for an account until it adds one (see [Security Keys and Passkeys](/api-docs#security-keys-and-passkeys) and [Authenticator Apps](/api-docs#authenticator-apps)). Keys work only on a domain name over HTTPS, or `http://localhost`. A value the server cannot read stops startup.

| Setting | Description | Default |
|---|---|---|
| `PASSKEYS_FOR` | Who may add a security key or passkey: `all`, or `admins` for a deployment whose users sign in through a mobile app that cannot use keys yet. Narrowing it takes no key away. A bot never adds one. | `all` |
| `TOTP_FOR` | Who may add an authenticator app: `all`, `admins` or `none`. Narrowing it takes no app away. | `all` |
| `ADMIN_PASSKEY_REQUIRED` | An admin without a key adds one to finish signing in, and gets no session until it does; while it is on, an admin keeps its last key. Needs `APP_URL` on `https` with a domain name, not an IP address, or the server does not start. Turn it on once the admins have keys, or when each can add one at its next sign-in. | `false` |
| `WEBAUTHN_RP_ID` | The domain keys belong to. Empty, it is the host of `APP_URL`, and on the OpenID Connect and MCP sign-in pages the host of `OIDC_ISSUER`. Set it to a parent domain the two share when one key should serve both; a domain that is not the host or a parent of it turns keys off there. With `APP_URL` set, a domain that is neither its host nor a parent of it stops startup. Changing it later means every account adds its keys again. | `""` |
| `WEBAUTHN_ANDROID_APPS` | Android apps that sign in with the account's keys, comma-separated, each the package and the SHA-256 fingerprint of its signing certificate as `keytool -list -v` prints it (`com.example.app:AB:CD:…`). DMART serves `/.well-known/assetlinks.json` for them. | `""` |
| `WEBAUTHN_IOS_APPS` | iOS apps that sign in with the account's keys, comma-separated, each `TEAMID.bundle.id`. DMART serves `/.well-known/apple-app-site-association` for them. | `""` |
| `WEBAUTHN_ANDROID_HANDLE_ALL_URLS` | Also grant the listed Android apps `delegate_permission/common.handle_all_urls` (App Links) in `/.well-known/assetlinks.json`. Off, they get `delegate_permission/common.get_login_creds` only. | `false` |
| `REQUIRE_STEP_UP_FOR_PASSKEY_RESET` | A global admin resetting another account's keys (`POST /user/passkeys/reset`) proves who it is with its password, a key or an app code, even when it has no key or app of its own. One with a key or app always does. | `false` |

The phone reads the two `/.well-known/` files from `https://<the key's domain>/.well-known/`, so a proxy in front of DMART must pass that path through (see [Keys in Mobile Apps](/api-docs#keys-in-mobile-apps)).

**The authenticator apps' key.** Each app's secret is stored sealed (AES-GCM) under a key kept outside the database, in `totp-key` in the keys directory ([`KEYS_DIR`](#jwt--sessions)): 32 random bytes in base64, mode 0600. DMART creates the file at first start when it is missing, and logs its id at every start (`keys: authenticator-app key <id> in <file>`).

- **Every server of a deployment needs the same file.** Copy the first server's to the others, or write the same one to each, before they serve sign-ins with an app, and compare the ids they log. A server whose key differs answers an app's code with a server error (HTTP `500`) and does not count it as a wrong one. Key-only sign-in's decoys are made with the same key, so they match from server to server only when the file does.
- **Back it up apart from the database.** Without it no app's secret opens, and every account adds its app again; a copy of the database alone opens none.

### Password Hashing

These set how new hashes are made. A stored hash keeps its own parameters, so changing them never invalidates a password; but a stored or imported Argon2id hash whose parameters are outside the ranges below does not verify.

| Setting | Description | Default |
|---|---|---|
| `PASSWORD_HASH_MEMORY_KB` / `PASSWORD_HASH_ITERATIONS` / `PASSWORD_HASH_PARALLELISM` | Argon2id cost (OWASP's recommended settings): memory 7168–262144 KiB, iterations 1–16, parallelism 1–64. A value outside them stops startup. | `19456` / `2` / `1` |
| `PASSWORD_HASH_MEMORY_BUDGET_MB` | Ceiling on the hashing memory in use at once; hashes past it wait. 0 = half the memory available to the process. | `0` |
| `PASSWORD_HASH_QUEUE_TIMEOUT_SECONDS` | How long a hash waits for budget before the request gets a 503 with `Retry-After` | `30` |
| `PASSWORD_REHASH_ON_LOGIN` | After a successful login, rehash a password stored with other parameters | `true` |
| `MAX_PASSWORD_RECORDS_PER_REQUEST` | Most records carrying a password in one `/managed/request`. 0 disables. | `50` |

### Admin Bootstrap

| Setting | Description | Default |
|---|---|---|
| `ADMIN_EMAIL` | Email seeded for the `dmart` admin on first boot only | `""` |
| `ADMIN_PASSWORD` | First-boot admin password. Intentionally omitted from `config.env`; the recommended flow is `dmart passwd dmart` once the server has first started, which prompts for the password. Honoured via `Dmart__AdminPassword` if provided. | `""` (unset) |

### Plugins, Public Answers and Access Tests

| Setting | Description | Default |
|---|---|---|
| `PLUGIN_SANDBOX` | The fence each subprocess plugin starts in (see [The fence](/plugins#the-fence-plugin_sandbox)). `auto`: where bubblewrap works, a plugin cannot read `config.env`, `KEYS_DIR` or the key files set outside it, the SQLite files or `OIDC_CLIENTS_FILE`, reach PostgreSQL's local socket or see DMART's processes; where it does not, plugins run unfenced, and `PLUGIN_SANDBOX_UNAVAILABLE` is logged at start. `required`: a plugin that cannot be fenced does not load. `off`: plugins run as DMART's account with nothing hidden. Any other value is read as `required`, with a warning. | `auto` |
| `PUBLIC_QUERY_SNAPSHOT_SECONDS` | Seconds a successful `POST /public/query` answer is kept and served to the next caller sending the same query, so a [published catalog](/folders#publishing-a-catalog)'s blocks do not query the database for every visitor; at most 2,000 answers are kept (see [`/public/query`](/api-docs#public-access-public)). A change, unpublishing included, reaches visitors within this many seconds. 0 keeps none; outside 0–300 stops startup. | `0` |
| `PUBLIC_SHOWS_OWNER` | Keep each record's `owner_shortname` in `/public` answers. Off, they leave it out at every depth outside a payload, and a public aggregation that names it is refused (`INVALID_DATA`): an account's shortname is what it signs in with. | `false` |
| `ACCESS_TESTS` | Comma-separated access test files, or folders of `*.json` files, that the `management` space's health check runs; each miss, and each file it cannot read, is an `access_test_failed` finding (see [Testing Access](/access-control#testing-access)). | `""` |

## Email & Notifications

Email and SMS each have an on/off switch, `IS_SMTP_ENABLED` and `IS_SMPP_ENABLED`. Left unset, a channel is on exactly when it has a real gateway. A channel that is off sends nothing, mocked or not, and logs no code, while the request still succeeds, so a code sent over it reaches nobody. Startup names a gateway or a mock that an off channel ignores.

**The message text.** A code goes out as `otp_message`, by SMS and as an email's body, with `{code}` replaced by the code and `{otp_ttl}` by `OTP_TOKEN_TTL` in minutes. An email's subject is `otp_email_subject`, which never carries the code. Both come from the built-in language files (english, arabic and kurdish), in the account's language, falling back to English. To change them, or to give another language its own, put the keys in `~/.dmart/languages/<language>.json`, named by the language's full name (`german.json`): each key there overrides the built-in one, and the rest stay. The files are read at start.

### SMTP

| Setting | Description | Default |
|---|---|---|
| `IS_SMTP_ENABLED` | Email on (`true`) or off (`false`). Unset, email is on exactly when `MAIL_HOST` is set. | `""` (follows `MAIL_HOST`) |
| `MAIL_HOST` | SMTP server host. With email switched on and no host, nothing is sent and a code is logged only at `debug` level. | `""` |
| `MAIL_PORT` | SMTP port | `587` |
| `MAIL_USERNAME` | SMTP username | `""` |
| `MAIL_PASSWORD` | SMTP password | `""` |
| `MAIL_USE_TLS` | Use TLS for the SMTP connection | `true` |
| `MAIL_FROM_ADDRESS` | From email address. Required, and must be a valid address, while email is really sent (on, not mocked, with a `MAIL_HOST`): the server refuses to start without it. | `""` |
| `MAIL_FROM_NAME` | From name | `""` |
| `SMTP_TIMEOUT` | Seconds one email send (connect, TLS, sign-in, transfer) may take | `15` |
| `MOCK_SMTP_API` | Send no email (dev/test) while email is on. Each code is still random, and is written to the server log at `warning` level. A mock is not a mail server, so without a `MAIL_HOST` it needs `IS_SMTP_ENABLED=true`. | `false` |

### SMS Gateway

| Setting | Description | Default |
|---|---|---|
| `IS_SMPP_ENABLED` | SMS on (`true`) or off (`false`). Unset, SMS is on exactly when `SEND_SMS_OTP_API` or `SEND_SMS_API` is set. | `""` (follows the endpoints) |
| `SEND_SMS_OTP_API` | POST endpoint for OTP SMS delivery, the gateway's final address: a redirect is not followed, and the message is dropped with an error in the log (see [What DMART connects to](#what-dmart-connects-to)). With SMS switched on and no endpoint, nothing is sent and a code is logged only at `debug` level. | `""` |
| `SEND_SMS_API` | POST endpoint for general SMS delivery, under the same rules | `""` |
| `SMS_SENDER` | Optional sender ID / from-name inlined into the SMS request body | `""` |
| `SMPP_AUTH_KEY` | Value of the `auth-key` header sent to the SMS gateway. Blank, no SMS is sent. | `""` |
| `SMS_TIMEOUT` | Seconds a call to either SMS endpoint may take before the send counts as failed | `15` |
| `MOCK_SMPP_API` | Send no SMS (dev/test) while SMS is on. Each code is still random. The server log gets a `warning` line naming the number, which carries the message, code included, only with `MOCK_SMPP_LOG_OTP`. A mock is not a gateway, so without an SMS endpoint it needs `IS_SMPP_ENABLED=true`. | `false` |
| `MOCK_SMPP_LOG_OTP` | Write each mocked SMS's text, and so its code, into that log line instead of `[redacted]`. Whoever reads the log then has the codes. | `false` |
| `MOCK_OTP_FIXED` | Make every code sent over a mocked channel the fixed `MOCK_OTP_CODE`. Test servers only: anyone who knows an account's email or phone can then sign in as it. The server refuses to start with it on and no code, and warns at every start while it is in force. | `false` |
| `MOCK_OTP_CODE` | The fixed code, `OTP_LENGTH` digits long; used only with `MOCK_OTP_FIXED=true` | `""` |

## Logging

| Setting | Description | Default |
|---|---|---|
| `LOG_FORMAT` | `"text"` (human-readable) or `"json"` (structured JSON lines). Unset, it is `json` under systemd. With `LOG_FILE` set, output is always JSON. | `"text"` |
| `LOG_LEVEL` | `trace`, `debug`, `information`, `warning`, `error`, `critical`, `none` | `"information"` |
| `LOG_FILE` | Log file path. Empty = stdout only (container/journald friendly). Set, the file gets every log line, and each request's access line carries its request and response bodies (JSON, up to 32 KB each, as `LOG_BODIES` says) with secrets masked. DMART creates it readable by its owner only, and refuses one that is a symbolic link. | `""` |
| `MASK_OTP_LOG_DESTINATIONS` | Mask the phone or email in `/user/otp-request`'s log line when it answers success without sending a code: an email keeps its first letter and domain, a phone its last four digits. | `false` |
| `LOG_BODIES` | Which bodies `LOG_FILE`'s access lines keep: `all`, `requests` (request bodies only) or `none`. A body left out reads `{"_omitted": "LOG_BODIES"}`; the headers, status, duration and user stay. For a log shipped to a log store, `none` keeps query answers and records out of it. Any other value stops the server from starting. | `"all"` |
| `LOG_MAX_BYTES` | Max file size before rotation. 0 disables rotation. | `1073741824` (1 GB) |
| `LOG_BACKUP_COUNT` | Rotated archive retention (< 0 unlimited, 0 truncate, > 0 keep N) | `-1` |

**The access line.** Each request logs one line carrying its `X-Correlation-ID`, the header the response returns. A preflight `OPTIONS` request gets none, nor does a page of cxb or catalog: a path under `CXB_URL` or `CAT_URL` with no file extension, unless the app is served at `/`. The apps' own files get none either; a file missing there, a stale script say, is logged with its 404, and `config.json` with its 200. In JSON, `props.duration` is in milliseconds. Secrets are masked in bodies, headers and query strings: a body field is masked when its name is a known secret (`code`, `reset_code` and `verification_code` among them, though not the number in a response's `error` object, which is dmart's error code and stays readable), ends in `password`, `secret`, `_hash`, `_token`, `_otp` or `_key`, or is one a history diff masks (see [`history`](/query-search#history)), such as `passwordConfirm`, `pwd`, `pin`, `otpCode` or `apiKey`, unless it ends like a name that only talks about a secret: `password_hint`, `token_type` and `otp_length` stay readable, as do others ending in `_hint`, `_type`, `_length`, `_rules` and the like. A header is masked when it is `authorization`, `cookie`, `location` or another listed one, or its name contains `key`, `auth`, `token`, `secret`, `password`, `passwd`, `cookie`, `session`, `signature` or `credential` anywhere (`x-keyauth` included). A string in a body that is a URL (`https://…?token=…`) keeps its address, and each of its query and fragment parameters is masked by the query string's rule, and also when it is `sig`, `signature`, `key`, `auth` or `session`, so a payment or signed link is logged without its token. A masked value reads `******`. The response bodies of `GET /user/profile` and of the directory feed are never captured.

**Personal data.** `/user/otp-request` logs the full phone number or email whenever it answers success without sending a code: an unknown or unusable account, a request inside the resend wait, the daily cap. It needs no sign-in, so anyone can make it write contacts to the log, unless `MASK_OTP_LOG_DESTINATIONS=true`, which keeps only an email's first letter and domain, and a phone's last four digits. DMART creates a `LOG_FILE` readable by its owner only, and refuses one that is a symbolic link; a file already there keeps its permissions. Treat the log as personal data: restrict who reads it, and keep it for a short time.

## Third-Party Integrations

### OAuth / Social Login

Leaving a provider’s `CLIENT_ID` blank disables it cleanly — its endpoints return a "provider not configured" error instead of attempting an outbound call. Social sign-in never creates an account: it reaches an existing one — by its `<provider>_<id>` shortname, by a provider id linked at an earlier sign-in, or the first time by a verified email — and is refused when none matches. An account that has a password is found by email only once its own email is verified.

| Setting | Description | Default |
|---|---|---|
| `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET` / `GOOGLE_OAUTH_CALLBACK` | Google OAuth credentials + redirect URI. The callback is the absolute URL of `/user/google/callback`, registered with Google as an authorized redirect URI; without it the web sign-in answers "not configured". | `""` |
| `FACEBOOK_CLIENT_ID` / `FACEBOOK_CLIENT_SECRET` / `FACEBOOK_OAUTH_CALLBACK` | Facebook OAuth credentials + redirect URI. The callback is the absolute URL of `/user/facebook/callback`, registered with Facebook as a valid OAuth redirect URI; without it the web sign-in answers "not configured". | `""` |
| `FACEBOOK_GRAPH_VERSION` | Graph API version every Facebook call and the login dialog use. Meta retires each version two years after its release. | `"v26.0"` |
| `FACEBOOK_LINKS_BY_EMAIL` | Let the email Facebook returns link the DMART account that carries it. Off by default, since Facebook marks no address as verified the way Google and Apple do: Facebook then reaches only an account already linked to it, or its `facebook_<id>` shortname. | `false` |
| `APPLE_CLIENT_ID` / `APPLE_TEAM_ID` / `APPLE_KEY_ID` / `APPLE_P8_PRIVATE_KEY` / `APPLE_OAUTH_CALLBACK` | Apple Sign In. The mobile id-token flow needs only `APPLE_CLIENT_ID`; the web callback needs all five. The client secret is a short-lived ES256 JWT that DMART mints on the fly from the .p8 key. | `""` |
| `OAUTH_TIMEOUT` | Seconds each outbound call to a provider may take. A sign-in makes up to three. | `10` |

### Embeddings (semantic search, opt-in)

When the `pgvector` extension is installed _and_ `EMBEDDING_API_URL` is set, DMART embeds every entry on create/update and exposes `POST /managed/semantic-search` plus the `dmart_semantic_search` MCP tool. The endpoint is OpenAI-compatible.

| Setting | Description | Default |
|---|---|---|
| `EMBEDDING_API_URL` | Embeddings endpoint, under the rules of [What DMART connects to](#what-dmart-connects-to). Empty keeps semantic search off. | `""` |
| `EMBEDDING_API_KEY` | Bearer token for the embeddings endpoint | `""` |
| `EMBEDDING_MODEL` | Model name sent in the request body | `"text-embedding-3-small"` |
| `EMBEDDING_TIMEOUT` | Seconds one embedding call may take. A semantic search that runs out fails; a write still succeeds, leaving the entry unembedded. | `10` |

### Directory: LDAP, Replicas and OpenID Connect

DMART can serve its users as a read-only LDAP directory, keep a replica of another instance's users, and act as an OpenID Connect provider. All three are off by default.

| Setting | Description | Default |
|---|---|---|
| `LDAP_PORT` / `LDAPS_PORT` | Plain LDAP (with StartTLS once a certificate is set) and implicit-TLS ports. 0 = off. Under the packaged systemd unit, a port below 1024 needs a drop-in with `AmbientCapabilities=CAP_NET_BIND_SERVICE`. | `0` / `0` |
| `LDAP_HOST` | Address the LDAP listeners bind to | `"127.0.0.1"` |
| `LDAP_TLS_CERT_FILE` / `LDAP_TLS_KEY_FILE` | PEM certificate chain and key; re-read when they change on disk. TLS 1.2 or 1.3. A key file others may write is refused; one they may read is warned about. | `""` |
| `LDAP_TRUSTED_PEERS` | Addresses of the deployment's own directory clients: exempt from the failed-bind limit, and may bind over cleartext | `"127.0.0.0/8,::1"` |
| `LDAP_BASE_DN` | Base of the tree: users under `ou=people`, groups under `ou=groups` | `"dc=dmart"` |
| `LDAP_SERVICE_ACCOUNTS` | Bot users that may bind as `cn=<name>,ou=services` and read the whole directory | `""` |
| `LDAP_SSH_READERS` | Bot users that servers read people's SSH keys as, comma-separated `name:service:addresses`, the addresses or CIDR ranges joined by `\|`. Each sees only the active users its service is granted (see [SSH keys for git and servers](#ssh-keys-for-git-and-servers)). An entry that does not read, a name also in `LDAP_SERVICE_ACCOUNTS`, or a service `USER_SERVICES` does not list stops startup. | `""` |
| `LDAP_EXTRA_USER_OBJECT_CLASSES` | `objectClass` values added to every user entry | `""` |
| `LDAP_SIZE_LIMIT` / `LDAP_MAX_SCAN` | Most entries an unpaged search returns / most rows a search on an unindexed attribute examines | `500` / `100000` |
| `USER_SERVICES` | Services a user can be granted (e.g. `mail,matrix`). Empty accepts any lowercase name. | `""` |
| `USER_MAIL_DOMAINS` | Mail domains a user's mailbox and aliases must be in. Empty accepts any. | `""` |
| `USER_SERVICE_GRANTERS` | `service:role` pairs naming who may grant each service. A service with no pair is global-admin only. | `""` |
| `DIRECTORY_FEED_READERS` | On a primary: bot users that may read `/managed/directory-feed`. Empty turns the feed off. It carries password hashes, except those of admin accounts, accounts holding a global admin's grant, and bots that read the feed or hold roles without being an LDAP service account or SSH reader. | `""` |
| `DIRECTORY_FEED_IP_ALLOWLIST` | On a primary: the addresses and CIDR ranges the feed answers, comma-separated. Empty: any address. An entry that does not parse stops startup. | `""` |
| `DIRECTORY_FEED_ALLOW_HTTP` | On a primary: serve the feed over plain `http` to a peer that is not on loopback, only together with `DIRECTORY_FEED_IP_ALLOWLIST`; without both, such a peer is answered 403. Only over a private link such as WireGuard. | `false` |
| `DIRECTORY_REPLICA_OF` | On a replica: the primary's base URL, `https` unless it is a loopback address. Redirects are not followed, and a link-local or cloud-metadata address stops startup. Empty = not a replica. | `""` |
| `DIRECTORY_REPLICA_ALLOW_PLAINTEXT_HTTP` | On a replica: accept an `http://` `DIRECTORY_REPLICA_OF` that is not loopback, which otherwise stops startup. Only over a private link such as WireGuard. | `false` |
| `DIRECTORY_REPLICA_SHORTNAME` / `DIRECTORY_REPLICA_PASSWORD` | The bot account the replica signs in to the primary as | `""` |
| `DIRECTORY_REPLICA_INTERVAL_SECONDS` | Seconds between polls of the primary | `30` |
| `DIRECTORY_REPLICA_MAX_STALENESS_HOURS` | Hours a replica keeps answering binds after its last good sync. 0 = no limit; below 0 stops startup. | `24` |
| `OIDC_ISSUER` | Public base URL of the OpenID Connect provider, `https` unless it is a loopback address. Empty = off. | `""` |
| `OIDC_SIGNING_KEY_FILE` | A PEM RSA key to sign with instead of `KEYS_DIR/signing-key.pem`, for a deployment that already has one: session tokens, and the provider's ID and access tokens. Created on first start when missing. Each node has its own (see [Keys](#keys)). | `""` |
| `OIDC_SIGNING_KEY_PREVIOUS_FILE` | A key this node signed with before: published in `/oidc/jwks` and accepted on what it signed, never used to sign. Must name an existing file, of 2048 bits at least. | `""` |
| `OIDC_CLIENTS_FILE` | JSON file of relying parties (see [below](#openid-connect-clients)); re-read when it changes. Optional: a relying party may be an [integration record](/api-docs#integration-records) instead. | `""` |
| `OIDC_TOKEN_SECONDS` | Lifetime of ID and access tokens, 60–86400 | `3600` |

A user's `mailbox`, `mail_aliases` and `services` are described under [Mailbox, Aliases and Services](/access-control#mailbox-aliases-and-services).

#### The LDAP face

- **Read-only.** Every write, and the Password Modify operation, is refused with `unwillingToPerform`; users change through DMART. Only LDAPv3 simple binds are accepted, not SASL.
- **The tree.** Users are `uid=<shortname>,ou=people,<base>`, matched whatever the case. Groups are `cn=<group>,ou=groups,<base>` (`groupOfNames`). Service accounts bind as `cn=<name>,ou=services,<base>`. A user entry carries `cn`, `sn`, `givenName`, `displayName`, `mail`, `mailAlias`, `mobile`, `authorizedService`, `isActive`, `entryUUID`, `memberOf` and the SSH keys, among others. A deactivated account's entry is still there, with `isActive: FALSE` and no keys; only a deleted account's is gone, so a client that must not see it filters on `(isActive=TRUE)`.
- **Who reads what.** An anonymous bind reads only the root DSE and the schema. A user bound with their password reads their own entry. Only the `LDAP_SERVICE_ACCOUNTS`, which must be bots binding from `LDAP_TRUSTED_PEERS`, read the whole directory. An `LDAP_SSH_READERS` bot reads the people its service is granted, and no more ([below](#ssh-keys-for-git-and-servers)). An account of type `admin` or holding a global admin's grant, one that must change its password, and one locked to a device cannot bind (`invalidCredentials`), nor can a service account or SSH reader holding a global admin's grant; a bound connection drops to anonymous when one of these comes to hold. A user entry carries `changePasswordRequired`.
- **TLS.** Once a certificate is set, a password bind over a connection still in cleartext gets `confidentialityRequired` (13), except from the trusted peers.
- **Connections.** At most 32 are open from one address outside the trusted peers, and 512 in all. One that has not bound idles out after 30 seconds, and a bound one after 15 minutes. A connection bound with a password is checked again every 5 minutes, and drops to anonymous after a password change or reset, the end of the account's sessions, or its deactivation, so a long-lived client must be ready to bind again.
- **Failed binds.** An address outside the trusted peers gets `AUTH_RATE_LIMIT_PER_MINUTE` failed binds a minute. While binds still being checked hold all of those that remain, a new bind waits up to 10 seconds. Once the minute's failures are spent, every bind gets `busy` (51) until the minute ends. A failed bind counts toward the account's [lockout](/access-control#lockout), except one that repeats one of the account's last two wrong passwords within the hour, which is how a device with a stale saved password looks.
- **Configuration.** `LDAP_HOST` must be an IP address. List the deployment's own directory clients, such as Postfix, Dovecot, webmail, Gitea and Dex, in `LDAP_TRUSTED_PEERS`: they bind for every user from one address.

#### Directory replicas

- **Before the first sync**, a replica answers every LDAP lookup and bind with `unavailable` (52), so a mail server defers mail rather than bouncing it. `/health/ready` answers 503 until then, and once ready reports `directory_replica_synced_at` to a caller on the replica's own host.
- **Once its copy is older than `DIRECTORY_REPLICA_MAX_STALENESS_HOURS`**, binds answer `unavailable`, lookups keep working without SSH keys, an SSH reader's searches answer `unavailable`, connections bound as a user or SSH reader are dropped, and `/health/ready` answers 503.
- **Lockout counters stay local** to the replica, and a bind there does not upgrade an imported `{SSHA}` hash. The primary upgrades it at the owner's next sign-in on the primary, and the replica picks that up.
- **A replica serves LDAP, `/` and `/health/*` only:** its HTTP API, `/mcp`, `/docs`, OpenID Connect, WebSocket and plugin routes are off. Users change on the primary.

#### SSH keys for git and servers

Users keep their SSH public keys in DMART (see [SSH Keys](/api-docs#ssh-keys)), and git and servers read them here, so an account switched off has none anywhere.

| Attribute | Holds |
|---|---|
| `gitSshPublicKey` | The keys for git |
| `sshPublicKey` | The keys for servers, with the `ldapPublicKey` class (OpenSSH-LPK), on an entry that has one |

- **Servers read `sshPublicKey`** unless told otherwise, so it holds only the keys meant for them. A Gitea pointed at it would lack keys; a server pointed at `gitSshPublicKey` would let people in on keys they never meant for it.
- **An inactive account's entry has neither, nor does a bot's or one with `force_password_change` set,** and an account named as a server's own (`root`, `postgres`, `dmart`, `ubuntu` and others) never has `sshPublicKey`, since sshd asks for the keys of whatever name signs in.
- **Gitea** binds as an `LDAP_SERVICE_ACCOUNTS` account, with the user filter `(&(objectClass=dmartUser)(isActive=TRUE)(authorizedService=gitea)(uid=%s))` and "Public SSH Key Attribute" `gitSshPublicKey`.
- **A replica** carries the keys, a poll behind its primary. Upgrade every replica before a client reads keys from it: an older one serves none, and Gitea removes the keys its source stops naming.

**Servers.** Who may sign in where is a service, granted like any other (`USER_SERVICE_GRANTERS`): one for a group of servers, or for one server. Each has a bot in `LDAP_SSH_READERS` that its servers bind as:

```bash
LDAP_SSH_READERS="ssh_web:ssh-web:10.20.1.0/24|10.20.2.0/24, ssh_db1:ssh-db1:10.20.1.15"
```

- **It binds** as `cn=<name>,ou=services,<base>`, only from its addresses, and over StartTLS or LDAPS unless it is one of `LDAP_TRUSTED_PEERS`. It must be a bot, and is not listed under `ou=people`.
- **It sees only the active people its service is granted,** each as `uid`, `isActive`, the service and their keys for servers: no email or phone, nobody else and no group. A filter is judged against that entry alone, so one on any other attribute finds nobody.
- **DMART sees the address a connection comes from,** so servers behind one gateway share it, and only their passwords tell them apart. Don't put an `LDAP_SERVICE_ACCOUNTS` account on a server for this: it reads the whole directory.

On each server, sshd asks a program for the keys of the name signing in. The Linux account must exist already; DMART says only which keys open it.

```
AuthorizedKeysCommand /usr/local/bin/dmart-ssh-keys %u
AuthorizedKeysCommandUser dmart_keys
AuthorizedKeysFile /etc/ssh/authorized_keys/%u
```

```bash
#!/bin/sh
# /usr/local/bin/dmart-ssh-keys, owned by root, mode 755
name=$1
case $name in '' | *[!a-z0-9_]*) exit 0 ;; esac
[ "$(id -u "$name" 2>/dev/null || echo 0)" -ge 1000 ] || exit 0
ldapsearch -x -LLL -o ldif-wrap=no -o nettimeout=5 -H ldaps://ldap.example.org \
  -D "cn=ssh_web,ou=services,dc=example" -y /etc/dmart-ssh-keys.secret -b "ou=people,dc=example" \
  "(&(uid=$name)(isActive=TRUE)(authorizedService=ssh-web))" sshPublicKey |
  sed -n 's/^sshPublicKey: //p'
```

- **The script** passes on only a name no filter can misread, and never a system account's (a uid under 1000).
- **The password file** belongs to `dmart_keys`, mode 600, with no newline at its end (`printf %s`).
- **`AuthorizedKeysFile` moves out of home folders,** to files root keeps. sshd takes a key from either place, so one left in `~/.ssh/authorized_keys` would go on working after DMART takes the account's keys away. Keep one key there for emergencies, for when no directory answers.
- Taking a key away ends no session that is already open.

#### OpenID Connect clients

`OIDC_CLIENTS_FILE` holds an object with a `clients` list:

```json
{"clients": [
  {"client_id": "gitea", "client_secret": "<32 or more random characters>", "name": "Gitea",
   "redirect_uris": ["https://git.example.com/user/oauth2/dmart/callback"], "services": ["gitea"]},
  {"client_id": "cli", "name": "A native app",
   "redirect_uris": ["http://127.0.0.1:8765/callback"]}
]}
```

- **Keys** are `client_id`, `client_secret`, `name`, `redirect_uris` and `services`. Any other key fails the load.
- **A secret** has at least 16 characters. A client without one is public, and must use PKCE with `S256`.
- **Redirect URIs** match exactly, and must be https, or http on a loopback address, with no fragment.
- **`services`** gates who may sign in: a user must hold one of them. Empty admits any active user.
- **A bad file.** A reload that fails keeps the previous list and logs why; at startup, a bad file stops the server.

With `OIDC_ISSUER` set, an `OIDC_SIGNING_KEY_FILE`, when named, must be in a directory that exists (the key is created on first start), and an `OIDC_CLIENTS_FILE`, when named, must exist.

**Relying parties as integration records.** A relying party may instead be a record in `management/integrations` allowed `authorization_code`, with its `redirect_uris` and `services` under the file's rules, its secret made by `POST /oidc/clients/{client_id}/secrets` and kept as a hash, or `"public_client": true` (see [Integration records](/api-docs#integration-records)). A `client_id` in both the file and the records signs nobody in, and the server logs it, until one of them goes. To move a client from the file, create its record under the same `client_id`, make it a secret, give the relying party the new secret and remove the client from the file, all at once: in between, the `client_id` is in both. A deployment whose relying parties have all moved leaves `OIDC_CLIENTS_FILE` unset.

### Channel Authentication

| Setting | Description | Default |
|---|---|---|
| `ENABLE_CHANNEL_AUTH` | Gate requests on the `x-channel-key` header | `false` |
| `CHANNELS_CONFIG_PATH` | Path to the channels JSON file (empty = `~/.dmart/channels.json`) | `""` |

The channels file is a JSON array:

```json
[
  {"name": "mobile_app", "keys": ["<random key>"], "allowed_api_patterns": ["^/user/", "^/public/"]}
]
```

- **Patterns** are regular expressions, matched anywhere in the path and ignoring case. Each is tried on the path as sent and without its trailing slash; for a request with no key, also with doubled slashes collapsed. A match cut off after 100 ms refuses the request (403). A pattern that does not compile is logged and dropped.
- **With `ENABLE_CHANNEL_AUTH=true`:**
  - a request with no `x-channel-key` is refused with 403 when any channel's pattern matches its path, and passes otherwise;
  - a key that no channel lists is refused with 403;
  - a known key passes only on a path one of its channel's patterns matches.
- **`/health`** is never gated.
- **With `ENABLE_CHANNEL_AUTH=true`, a channels file that is missing, does not parse or lists no channels** stops startup.

## Miscellaneous

| Setting | Description | Default |
|---|---|---|
| `ENFORCE_FOLDER_CONTENT_POLICY` | Enforce a folder’s content-policy arrays on create/update/move. False = dry-run (violations warn-logged but allowed). | `true` |
| `ENABLE_INNER_JOIN_PUSHDOWN` | Push eligible inner joins into SQL as correlated EXISTS semi-joins. False forces the in-memory fallback. | `true` |
| `ENABLE_MCP` | Expose the Model Context Protocol surface: `/mcp`, the OAuth 2.1 authorization server (`/oauth/*`) and its `/.well-known/oauth-*` discovery documents. False leaves all of them unmapped (`INVALID_ROUTE`, HTTP 404). With a `LISTENING_HOST` that is not loopback, one of `JWT_ISSUER`, `OIDC_ISSUER` and `APP_URL` must be an absolute `https` URL (or `http` on a loopback host), or the server refuses to start. | `false` |
| `MCP_CALL_LOG` | Write a history row on the caller's user record for every MCP tool call, reads included: the tool, its arguments, the outcome and how long it took (see [MCP](/api-docs#available-tools-24)). [`dmart prune-mcp-calls`](/cli#28-prune-mcp-calls) removes old rows. | `true` |
| `ENABLE_API_DOCS` | Serve the OpenAPI document at `/docs/openapi.json` and a read-only viewer at `/docs`. Unset, they are served only when `ASPNETCORE_ENVIRONMENT` names an environment other than `Production`, such as `Development`. | `""` (off) |
| `EVENT_OUTBOX_PARKED_RETENTION_DAYS` | Days a parked after-hook delivery stays in `event_outbox` before it is deleted (see [Plugins](/plugins)). 0 keeps them. | `30` |
| `IMPORT_MAX_ENTRIES` | Reject zip imports declaring more than this many entries (decompression-bomb guard). 0 disables. | `500000` |
| `IMPORT_MAX_UNCOMPRESSED_BYTES` | Reject zip imports whose uncompressed size exceeds this, declared or as actually unpacked. 0 disables. | `2147483648` (2 GiB) |
| `PARQUET_ROW_GROUP_ROWS` | Rows per row group in a Parquet export | `50000` |
| `PARQUET_ATTACHMENT_PAGE_SIZE` / `PARQUET_HISTORY_PAGE_SIZE` | Attachments / history rows fetched per page during a Parquet export | `500` / `10000` |
| `PARQUET_BULK_BATCH_SIZE` | Rows per bulk batch when restoring a Parquet export | `10000` |

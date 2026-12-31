## 1. Introduction

DMART (Data Mart) is a Data-as-a-Service (DaaS) platform designed to act as a streamlined, low-code information inventory system. It treats data assets as commodities, allowing for structured, unstructured, and binary data management. Optimized for small to medium data footprints (<=300 million primary entries), it uses a SQL database for data longevity and ACID compliance.

## 2. Architecture

DMART follows a microservices-friendly architecture with clear separation between the API layer, data processing, and storage.

```mermaid
graph TD
    User["User / Client"] -->|"HTTP/REST"| LB["Load Balancer / Reverse Proxy"]
    LB -->|HTTP| API["ASP.NET Core (Kestrel)"]

    subgraph "Backend (AOT binary)"
        API -->|RW| SQL["PostgreSQL or SQLite"]
        API -->|"MCP /mcp"| MCP["MCP Server"]
        API -->|"/oidc"| OIDC["OpenID Connect Provider"]
        LDAP["LDAP Directory (read-only)"] -->|R| SQL
    end

    subgraph "Embedded Frontend"
        CXB["CXB (/cxb)"] -->|"API Calls"| API
        CAT["Catalog (/cat)"] -->|"API Calls"| API
    end

    LdapClient["Mail server / LDAP client"] -->|"LDAP / LDAPS"| LDAP
    SQL -->|"Export (zip, Parquet)"| Backup["Backup / Import-Export"]
```

### Backend Stack

- **Language & Runtime:** C# on .NET 11, compiled ahead of time with **Native AOT** into a single self-contained binary (about 90 MB, fully static on Linux) — no runtime install required. JSON is source-generated (System.Text.Json), and the same binary bundles both the server and the CLI client.

- **Web Framework:** ASP.NET Core Minimal APIs on the **Kestrel** HTTP server, built with the slim/AOT host (`WebApplication.CreateSlimBuilder`). Endpoints are route groups (`MapGroup`), not MVC controllers. With `ENABLE_API_DOCS=true`, the OpenAPI document is served at `/docs/openapi.json`, with a read-only viewer at `/docs`.

- **Data Persistence:** one SQL database is the single source of truth for all runtime data: **PostgreSQL** (via Npgsql) for the full tier, or **SQLite** for a single node, the edge and development — ACID compliant with relational integrity. There is no Redis and no filesystem runtime store; caches are in-process only.

- **Authentication:** JWT Bearer (RS256, with keys DMART makes itself and other services verify from `/oidc/jwks`; Argon2id-hashed passwords), sign-in with a password or a one-time code by email or SMS, and Google, Facebook and Apple sign-in. Any account may add a security key, a passkey or an authenticator app, and from then on signs in with its password and that. Administrator accounts sign in with a password **and** a one-time code, or a key or app in the code's place, and can be limited to listed addresses (`ADMIN_IP_ALLOWLIST`). Self-registration is off unless an instance enables it (`IS_REGISTRABLE=true`), and then proves each email or phone with a code. No admin's request sets a user's password or marks an address verified: the user's own codes do, or the server's operator on the host.

- **Identity for other systems:** DMART can also be an OAuth 2.1 authorization server for MCP clients (`ENABLE_MCP=true`), an OpenID Connect provider with single sign-on (`OIDC_ISSUER`) that also gives services their own tokens (`client_credentials`, token exchange, introspection, `private_key_jwt`), each service a record in `management/integrations`, and a read-only LDAPv3 directory of its users and groups (`LDAP_PORT`, with StartTLS or LDAPS). A **directory replica** on another host keeps a read-only copy of the users and groups, password hashes included, and answers LDAP binds on its own while the primary is down. `dmart import-ldif` moves an existing LDAP directory into DMART's users. Users keep their SSH public keys in DMART, which serves them over LDAP to git and to servers.

- **Interoperability:** Built-in MCP server at `/mcp` (Streamable HTTP; off by default, enable with `ENABLE_MCP=true`) and WebSocket endpoints for realtime updates.

### Frontend Stack

DMART ships two **Svelte 5 + Vite** single-page apps that are **embedded directly into the .NET binary** and served by ASP.NET middleware — no separate frontend deployment:

- **CXB (`/cxb`):** the Customer eXperience Builder — the primary administrative interface.

- **Catalog (`/cat`):** a user-facing app for browsing and publishing entries, with threaded comments and reactions, messaging, polls, surveys and notifications, and catalogs: folders shown as tables, boards, calendars, galleries or graphs, linked items, pages of live data, and meetings with their action items.

- **Configuration:** the two apps share one `config.json` for titles, languages and switches, and Catalog can have one of its own (`--catalog-config`; see [Settings](/settings#loading-order)).

- **Under the hood:** Svelte 5, @roxi/routify v3, Vite, Tailwind CSS with Flowbite, and Svelte stores for state.

## 3. Data Model

DMART uses an **Entry-oriented** data model rather than a document-oriented one. Every entity shares a common set of Meta fields and is told apart by its `resource_type`.

### Resource Hierarchy

- **Space:** Top-level container defining configuration like languages, indexing, and visibility.

- **Subpath:** Logical folder structure within a space (e.g., `/content/posts`).

- **Entry:** Atomic unit of information with UUID, Shortname, Meta, Payload, and Attachments.

### Key Data Structures

The C# models are sealed records (`Entry`, `Attachment`, `User`, `Space`, `Role`, `Permission`, `Group`, …), not a class hierarchy.

- **Meta:** the fields every entry shares (uuid, shortname, slug, acl, owner, timestamps, …).

- **Record:** Flat representation for API I/O.

- **Payload:** Content type, schema reference, and body.

- **Attachment:** a resource bound to a parent entry, stored in its own table: media, comment, reaction, relationship, and more.

- **DataAsset:** an attachment (`data_asset`) holding a data file, with content type **CSV**, **JSONL**, **SQLite** or **Parquet**. DMART stores and serves the file's bytes and does not read them. Here `sqlite` is a content type, not to be confused with the SQLite database backend.

- **Ticket:** an entry with workflow state, a reporter, and collaborators.

## 4. Key Features

### 4.1 Storage & Data Longevity

Data is stored in normalized SQL tables, on PostgreSQL or SQLite, ensuring ACID compliance and standard relational integrity. The database is the sole runtime store; the on-disk `spaces/` + `.dm/` layout is used only as a portable import/export, seed, and migration format (zip round-trips), never as a live data store.

### 4.2 Advanced Search & Querying

The `/query` endpoint supports a rich query language that is compiled to SQL. On PostgreSQL, search uses trigram indexes (`pg_trgm` + GIN on jsonb) and full-text indexes, with optional **pgvector** semantic search for cosine-similarity matching (given an embedding API); on SQLite, FTS5 indexes. See [Query & Search](/query-search). On SQLite, triggers on `entries` keep its FTS5 indexes in step, and each update trigger fires only when the column its index reads changes. A start that finds one of them out of date replaces it; when that is the plain-word index's trigger, it also checks `entries_search` against every entry, and rebuilds the index if they differ.

- **Filtering:** By space, subpath, resource type, schema, and specific shortnames.

- **Full-text Search:** plain words match whole and partial words in entry values, in any of their forms, with spelling correction, best match first. Arabic is handled natively: diacritics and letter variants are ignored, and Arabic typed on an English keyboard layout is still found.

- **Aggregation:** Grouping and reducing data (counts, sums).

- **Sorting & Pagination:** `limit`, `offset`, `sort_by`.

- **Specialized Queries:** `history`, `events`, `tags`, `counters`, `random`.

### 4.3 Access Control (RBAC + ACL)

Security enforced via a comprehensive `AccessControl` module (see [Access Control](/access-control)):

- **Permission Scope:** Action type, subpath, resource type, conditions, field-level restrictions, and row filters that narrow a grant to matching records — applied to listings, reads by name and writes alike. A write through a filtered grant reaches only the records its filter covers, and may not leave a record outside it.

- **ACLs:** Per-instance access overrides on individual entries. A deny hides the record from listings, counts and exports, not only from a direct read.

- **Realtime & Events:** WebSocket notifications and the events feed reach only callers who may read the changed record.

### 4.4 Workflows & Tickets

Ticketing system with state management and a `/progress-ticket` API for workflow transitions. See [Tickets & Workflows](/tickets).

### 4.5 Data Import/Export

- **ZIP:** Export a whole space, or one folder of it, preserving folder structure, and import it into PostgreSQL or SQLite.

- **Parquet:** `dmart export --parquet` writes a columnar archive of a space or folder, of every space as a full backup (`--all`), or of only what changed since an earlier export (`--since`); `dmart import --parquet` restores it.

- **CSV Export:** Stream query results as CSV (`/csv` endpoint).

- **CSV Import:** Batch-create resources from CSV uploads (`/resources_from_csv`).

### 4.6 Plugin System

Event-driven plugin architecture built around two C# interfaces: `IApiPlugin` (new endpoints mounted at `/{shortname}`) and `IHookPlugin` (before/after action interceptors). Beyond managed C# plugins, DMART also loads **subprocess plugins** from `~/.dmart/plugins` — crash-safe executables speaking JSON-lines over stdin/stdout — enabling extensions written in any language. A subprocess plugin can call back into DMART mid-request to read and write entries, run queries, send email or broadcast on a channel; the callbacks that read or write directly, send email or broadcast are held to the `capabilities` list in its `config.json`, and refused to a plugin without one. Where bubblewrap is installed, each runs fenced off from `config.env`, the signing keys, the database files and DMART's processes (`PLUGIN_SANDBOX`). See [Plugins](/plugins).

## Request Flow

```mermaid
sequenceDiagram
    participant Client
    participant Middleware
    participant Router
    participant AccessControl
    participant PluginManager
    participant SqlAdapter

    Client->>Middleware: HTTP Request (Kestrel)
    Middleware->>Middleware: JWT Auth & Logging
    Middleware->>Router: Route Request (Minimal API)
    Router->>AccessControl: Check Permissions (RBAC/ACL)
    alt Access Denied
        AccessControl-->>Client: 401 Not Allowed
    else Access Granted
        Router->>Router: Validate Payload (JSON Schema)
        Router->>PluginManager: Trigger Before Hooks
        PluginManager->>PluginManager: Run IHookPlugin handlers (may veto)

        Router->>SqlAdapter: Perform Action (CRUD)
        SqlAdapter->>SqlAdapter: Check the revision, persist & index, queue after-hook deliveries (one transaction)

        Router->>PluginManager: Trigger After Hooks
        PluginManager->>PluginManager: Deliver after hooks (concurrent ones in the background), retry failures from the outbox

        Router-->>Client: HTTP Response
    end
```

**Entry writes** follow that flow with two guarantees. Each entry and attachment carries a `revision` the database keeps, and an entry's update, move, assign, ACL change or delete, or an attachment's update, delete, re-create or upload over it, commits only against the revision the request read and authorized, or the one the client names, so a change made meanwhile answers `CONFLICT` (409) instead of being written over; of two competing ticket transitions, one wins. Unique-field checks and folder rules run inside the same transaction. The write also queues one delivery per matching after-hook in the `event_outbox` table, so a committed write never loses its hooks and a rolled-back one never fires them. The request delivers them once the write commits, and a background worker retries any that fail or that a restart cut off, so entry after-hooks run at least once. Writes of users, roles, groups, permissions and spaces call their hooks directly, and attachment writes call none. See [Hook Plugins](/plugins#hook-plugins).

## 5. API Structure

REST-like and resource-oriented. Key routers:

**`/managed`**: Core content management (CRUD, Query, Import/Export).

- `/request`: Unified endpoint for batch operations.

- `/query`: Main search endpoint.

- `/entry`: Single entry metadata and payload.

- `/payload`: Raw content/media retrieval.

- `/import` / `/export`: Bulk data operations.

- `/health/{type}/{space}`: the data health checks `dmart check` runs.

- **`/user`**: Authentication and profile management.

- **`/public`**: Anonymous access: public reads, plus form submissions and uploads into the spaces and schemas an instance allows (`ALLOWED_SUBMIT_MODELS`). Anything created anonymously starts inactive.


- **`/info`**: System information, manifest, metrics and the access report (`/info/access`, see [Checking What an Instance Grants](/access-control#checking-what-an-instance-grants)), for global admins (except `/info/me`).

- **`/health/live`**, **`/health/ready`**: Liveness and readiness probes. Readiness checks the database and, on a directory replica, that its copy is synced.

- **`/ws`**: WebSocket channel subscriptions for realtime updates.

- **`/mcp`**: Model Context Protocol server (Streamable HTTP) exposing DMART tools to AI clients, paired with the OAuth 2.1 Authorization Server for client onboarding. Requires `ENABLE_MCP=true`; off by default.

- **`/oidc`**: OpenID Connect provider and OAuth 2 server for services, with discovery at `/.well-known/openid-configuration`, token introspection at `/oidc/introspect`, and an integration client's secrets at `/oidc/clients/{client_id}/secrets`. Requires `OIDC_ISSUER`; off by default.

- **`/docs`**: a read-only viewer of the OpenAPI document (`/docs/openapi.json`), off unless `ENABLE_API_DOCS=true` or outside production.

## 6. Data Asset Management

DMART stores data files, and moves its own data in and out in tabular formats. It does not read or convert the contents of a stored file, save that a SQLite one can be queried with SQL.

- **Data-asset attachments:** a `data_asset` attachment, uploaded through `/managed/resource_with_payload`, holds a CSV, JSONL, SQLite or Parquet file. Its content type comes from the upload's MIME type or file extension (`csv`; `jsonl` or `ndjson`; `sqlite` or `db`; `parquet`). DMART stores the bytes as they are and serves them back. `sqlite` here is a content type, not the SQLite database backend.

- **SQL over datasets:** with `DATA_ASSET_SQL=true`, a `sqlite`, `csv` or `jsonl` data asset can be queried with one read-only `SELECT`, alone or joined with others and with a folder's live entries, by anyone who may download it: through `POST /managed/data-asset/query`, the `dmart_sql` MCP tool, or a saved `sql_query` entry that callers, anonymous ones included, run by filling in its values (see [SQL over SQLite datasets](/api-docs#sql-over-sqlite-datasets)).

- **The `csv`, `jsonl`, `sqlite` and `parquet` resource types** cannot hold such a file: an upload for any of them must be JSON, and anything else is refused with `INVALID_DATA`. Use a `data_asset` attachment.

- **Entries as data:** entries go out as CSV (`/managed/csv`, `dmart cli export csv`) and come back from CSV (`/managed/resources_from_csv`), and whole spaces go out and back as Parquet archives (`dmart export --parquet`, `dmart import --parquet`). See [4.5 Data Import/Export](#45-data-importexport).

## 7. Deployment

- **Single Binary:** Native-AOT publish produces one self-contained `dmart` executable (about 90 MB). On Linux it is a static musl build, compiled once per architecture and carried by every package, with no runtime dependency at all — copy and run. The embedded admin UIs and sample seed data ship inside it, and the same binary doubles as the [CLI](/cli) (`seed`, `import`, `export`, `migrate`, `check`, `selfcheck`, and an interactive client).

- **Packages:** RPM (Fedora and RHEL 9), DEB and APK (Alpine) packages from signed package repositories, all with the fully static musl binary, plus tarballs of that binary for Linux on x86-64 and arm64. The tarballs are on the repository's releases page, which is not public for now; see [Installation](/installation). Every release file is checksummed, signed and carries build provenance; see [Verifying a release](/installation#verifying-a-release).

- **Containerized:** a single-process Alpine image (`ghcr.io/edraj/csdmart`) that listens on port 8000, on SQLite by default; point it at an external PostgreSQL for the full tier. See [The container](/installation#the-container).

- **Config:** Environment variables / `config.env`, bound and validated once at startup (strict unknown-key rejection, no hot reload).

- **Licenses:** the server is AGPL-3.0. The .NET SDKs (`Dmart.Client`, `Dmart.Models`, `Dmart.QueryGrammar`, `Dmart.SqlAdapter`; see [Drivers](/drivers)) and the plugin SDK (the guide and sample plugins in `custom_plugins_sdk/`) are LGPL-3.0-or-later, so an application built on the SDKs, or a plugin, may be under any license; the LGPL covers changes to the SDKs themselves. The plugin SDK adds a permission under section 7 of the GPL: code from its sample plugins may be copied into a plugin and distributed under any terms, so a proprietary plugin can start from a sample.

- **External dependency:** none on SQLite (the default for the RPM, DEB and APK packages and the container); a PostgreSQL instance for the full tier — no Redis, no separate search cluster required.

- **Health & Operations:** `/health/live` and `/health/ready` for load balancers and orchestrators. `dmart selfcheck` smoke-tests a running server (readiness, sign-in, CRUD, query), and `dmart selfcheck --ready-only --wait <seconds>` waits for a restarted node before you move on to the next. `dmart check` finds stored content the server cannot read or serve: orphaned attachments, unknown content types, media whose bytes do not match their type, missing folders, payloads that break their schema. On the server's own host, `dmart cli` signs in without a password, from the server's configuration, and sends the token it mints only to that host's own server.

### Installing and upgrading

How to install dmart from the package repositories, the container image, a release file or source, and how to verify a release, is on [Installation](/installation). What to do for a new release, including the notes for each one, is on [Upgrading](/upgrading).

### Running several nodes

Several dmart processes may share one PostgreSQL database, for example behind a load balancer. SQLite is single-node.

- **Taking turns:** PostgreSQL advisory locks let one process at a time run schema initialization, the search-text fill, the path index builds below and the `query_policies` rewrite after an upgrade. A node that starts while another is initializing waits, and logs `waiting for another dmart to finish schema initialization` once a minute; `dmart migrate` waits the same way.
- **Upgrades:** upgrade every node that shares the database together. A node of an earlier release does not take its turn, and runs the search-text fill alongside the others.
- **Startup:** a database that cannot be reached yet is retried for about a minute (after 1, 2, 4 and 8 seconds, then every 10). If schema initialization still fails, dmart stops. The packaged unit restarts it; a unit or supervisor of your own needs `Restart=on-failure` too.
- **Schema steps that block no one:** on PostgreSQL, schema initialization builds a missing index `CONCURRENTLY`, and adds a missing `query_policies` check constraint without scanning the table, then validates it, so neither blocks reads or writes. Adding the constraint takes a brief lock that gives up after 2 seconds and leaves the constraint to the next start. A start with nothing to add takes no table lock, so restarting one node does not hold up another's requests. Both run before the node starts serving, and on a large `entries` table they take a while; the path indexes below are the exception. An index build that fails leaves the node working without that index, and the next start builds it again. A start whose update must lock a table waits for the lock, and queries on that table queue behind it; [`SCHEMA_INIT_LOCK_TIMEOUT_MS`](/settings#postgresql-connection) bounds that wait, and the start tries again after it.
- **Path indexes, built while serving:** on PostgreSQL, a delete or a move finds the records, attachments and history at a record's path, and beneath a folder's, through three indexes: `idx_entries_space_subpath_c`, `idx_attachments_space_subpath_c` and `idx_histories_space_subpath_c`. A node builds any that are missing after it starts serving, `CONCURRENTLY`, so reads and writes go on meanwhile. Until they are built, deletes and moves work, but can read far more than the rows at the path, up to whole tables, most of all on a database whose collation is not `C`, and writes in the same folder can wait behind them. Each build needs disk the size of its index, and a long transaction delays a build, not the other way round. The log says `concurrent index idx_histories_space_subpath_c built in 00:12:04.5170000` for each one built. One node builds at a time: another waits, logging `waiting for another dmart to finish building deferred indexes (<n> s so far)` once a minute, then finds them built. A restart during a build leaves that index invalid; the next start logs `concurrent index <name> was left INVALID by an interrupted build; dropped it to build it again`, and builds it again, while serving. A build that fails is logged as `concurrent index build failed: …` and tried again at the next start. To have them built before upgrading, see [Upgrading](/upgrading).
- **Telling nodes apart:** each node names its database sessions `dmart@<host>`, the `application_name` in `pg_stat_activity` (see [Session name](/settings#postgresql-connection)).
- **Signing keys:** each node makes its own and registers its public half in the database, so the nodes verify each other's tokens with nothing copied between them (see [Keys](/settings#keys)). The authenticator apps' key, `KEYS_DIR/totp-key`, is the exception: every node needs the same file.
- **After a rollback:** after rolling back and upgrading again, or restoring a database taken before the upgrade, delete the `query_policies_v3` row from `maintenance_runs`, or run [`dmart update_query_policies --all-tables`](/cli#12-update_query_policies).

Each process keeps some state to itself:

| State | What it means behind a load balancer |
|---|---|
| WebSocket connections | a notification reaches only the clients connected to the node that handled the write |
| MCP sessions, and MCP OAuth client registrations and codes | keep each MCP client on one node: sticky sessions for `/mcp` and `/oauth/*` |
| OIDC authorization codes (60 seconds) | route `/oidc/*` to one node |
| `private_key_jwt` assertions taken (5 minutes) | another node could take one assertion once more within its five minutes |
| rate limiters | each node counts only its own requests |
| sign-in and permission caches | a change made through another node applies here within `AUTH_CACHE_TTL` (5 s) and `AUTHZ_CACHE_TTL` (60 s); see [Settings](/settings) |

### Small devices and diagnostics

On a small board, set two .NET runtime variables in the process's environment (for the packaged service, `Environment=` lines in a `systemctl edit dmart` drop-in), not in `config.env`:

```bash
DOTNET_gcServer=0                # workstation GC: server GC sizes its heaps per core
DOTNET_GCHeapHardLimit=8000000   # 128 MiB, in bare hex
```

- **Bare hex:** a `0x`-prefixed `DOTNET_GCHeapHardLimit` is ignored without a word. Check `gc_heap_hard_limit_bytes` in `GET /info/metrics`, where 0 means no limit.
- **What the limit bounds:** the managed heap only. Argon2 password hashing allocates native memory, which `PASSWORD_HASH_MEMORY_BUDGET_MB` bounds instead (see [Settings](/settings)).
- **Where memory goes:** `GET /info/metrics` (admin only; `?format=prometheus` for a scraper) reports both `gc_heap_bytes` and `process_working_set_bytes`. A working set that grows while the heap stays flat is native memory; a heap that grows with it is managed.
- **OpenTelemetry:** with `OTLP_ENDPOINT` set, dmart exports the ASP.NET Core, Kestrel, HTTP client and Npgsql meters, and its own `Dmart.Consistency` meter: revision and uniqueness conflicts (`dmart.mutation.conflicts`, `dmart.uniqueness.conflicts`), after-hook retries and parked deliveries (`dmart.outbox.retries`, `dmart.outbox.parked`), schema compilations (`dmart.schema.compilations`), semantic-search candidates the caller could not see and searches that ran out of reads (`dmart.semantic.rejected`, `dmart.semantic.truncated`), and open and replaced MCP event streams (`dmart.mcp.readers`, `dmart.mcp.readers_replaced`). No label names a record, an actor or a value.
- **Startup log:** the first lines name the dmart version and the database driver, and say whether the driver was set or inferred, e.g. `database driver: sqlite (inferred — no PostgreSQL connection configured)`.
- **Port in use:** dmart prints `Error: Port <port> is already in use.` and exits with status 1.
- **Permissions after an import:** a `dmart import` or a direct SQL edit of users, roles or permissions does not clear the running server's permission cache, which then serves the old grants for up to `AUTHZ_CACHE_TTL` seconds. `GET /managed/reload-security-data` (global admin) clears it at once.

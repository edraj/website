DMART is a versatile Data-as-a-Service (DaaS) platform designed to simplify data management for modern applications. It acts as a central repository for structured data, documents, and media, providing a unified interface for storage, retrieval, and collaboration.

## 1. Unified Data Management

DMART treats data as a first-class citizen, moving beyond traditional database constraints.

**Flexible "Entries"** The core unit of data — can represent anything from a simple record to a complex document.

**Structured & Unstructured** Seamlessly handle JSON data alongside text, markdown, and binary files (images, PDFs, videos).

**Diagrams in Markdown** A fenced code block marked `mermaid` in Markdown content is drawn as a diagram in CXB and the catalog.

**Attachments** Associate any number of files (documents, media) directly with an entry, keeping related information together.

**Hierarchical** Organize data into intuitive Spaces and Subpaths, similar to a file system.

**Catalogs** In the catalog app, a folder opens as a table, cards, a board, a calendar, a gallery or a graph, with fields its editors choose on a Fields page and readers filter and sort by. New catalog sets up a space in four steps, from a template, a blog or blank, with sample rows or a CSV file, or copies a catalog offered as a template. Items link to one another and open beside their folder, and its meetings keep their action items. A catalog's Markdown pages nest under one another as a knowledge base and show live tiles, tables, charts of its folders, [metrics](/api-docs#metrics) and SQL over its datasets, and maps of its places, and may carry one filter row for the whole page (see [Catalog folder pages](/folders#catalog-folder-pages) and [Catalog pages](/folders#catalog-pages)). A blog's posts read newest first, with drafts and scheduled posts shown only to their writers. A catalog can be [published](/folders#publishing-a-catalog) for readers who are not signed in, and an admin gives catalog a colour preset, the site's name and a logo on its Theme page.

**Multilingual** Display names and descriptions are kept side by side in any of 28 languages, from Arabic, English and Kurdish to Chinese and Syriac.

```mermaid
graph TD
    Space["Space: Project/Business"] --> Folder["Folder: Category"]
    Folder --> Entry["Entry: Core Data Unit"]
    Entry -->|Has| Meta["Metadata: ID, Tags, Owner"]
    Entry -->|Has| Payload["Payload: JSON, Text, Binary"]
    Entry -->|Has| Attachments["Attachments: Files, Media"]
    Attachments --> Doc["Document.pdf"]
    Attachments --> Img["Image.png"]
```

## 2. Powerful Search & Discovery

Finding information is effortless with DMART's robust search engine.

- **Full-Text Search:** Search across all data, including structured fields and text content. Plain words find whole and partial words in any of their forms, correct misspellings, and come back best match first — in Arabic too, even when typed on an English keyboard layout.

- **Advanced Filtering:** Filter results by tags, creation dates, authors, and specific data attributes.

- **Native SQL Search:** Search runs inside the database — full-text and trigram indexes on PostgreSQL, FTS5 on SQLite — with no separate search cluster. Semantic search is available on PostgreSQL with pgvector and an embedding API.

- **Saved Queries:** Keep a query as an entry, with parameters for callers to fill in, and run it by name from an app, a CSV export or an AI agent. It always runs with the caller's own permissions, and can be published for visitors who are not signed in (see [Saved queries](/query-search#saved-queries)).

- **SQL over datasets:** A SQLite, CSV or JSON Lines file stored as a data asset can be queried with one read-only `SELECT` (a CSV or JSON Lines file as one table, `data`), alone or joined with others and with a folder's live entries, by anyone who may download it, and a saved SQL query can be published for callers to fill in. Off unless `DATA_ASSET_SQL=true` (see [SQL over SQLite datasets](/api-docs#sql-over-sqlite-datasets)).

## 3. Collaboration & Workflow Automation

Built-in tools to manage processes and teamwork.

```mermaid
stateDiagram-v2
    [*] --> Open
    Open --> InProgress: start
    InProgress --> Review: submit
    Review --> Resolved: approve
    Review --> InProgress: request_changes
    Resolved --> [*]
```

- **Ticketing System:** Track work as tickets that move through states (e.g., "Open," "In Progress," "Resolved"). Each arrow above is a workflow action, and a ticket changes state when one is applied with `progress-ticket` (see [Tickets & Workflows](/tickets)).

- **Custom Workflows:** Define custom state transitions and rules to match your specific business processes. Each transition can be limited to roles or require a resolution, and a state can be closed yet keep a reopen transition, so a delivered ticket reads closed until someone with the right role reopens it.

- **Assignments:** Hand an entry or ticket over to another user, who becomes its owner, or to another group, whose members then own it. Assigning changes only the owner and the owner group, and leaves a ticket's state as it is.

- **Collaborators & Locks:** Name the people working on an entry in its collaborators, and lock a ticket while you work it, which records you as its `processed_by` and holds off other editors.

- **Comments & Reactions:** Collaborate directly on data entries with threaded comments and emoji reactions.

## 4. Comprehensive Access Control

Security is granular and configurable to match organizational needs.

- **Spaces:** Distinct workspaces to isolate data and projects.

- **Safe Content Display:** cxb and catalog clean an entry's HTML and Markdown before drawing it, so stored content cannot run a script, show a form or cover the page (see [Payload](/data-model#5-payload--type-specific-fields)).

- **Role-Based Access Control (RBAC):** Define roles (e.g., Admin, Editor, Viewer) with specific permissions.

- **Granular Permissions:** Control access at the folder or even individual entry level (Create, Read, Update, Delete), down to individual fields, and limit what a role reads and writes to the records that match a filter.

- **Protected Administrator Sign-In:** Administrator accounts sign in with a password and a one-time code, or a security key or authenticator app in the code's place, and an instance can require each admin to have a key. Self-registration stays off until an instance turns it on.

- **Security Keys, Passkeys and Authenticator Apps:** Any account can add a YubiKey, a passkey or an authenticator app as its second factor, and from then on nothing weaker signs it in. A look-alike site gets nothing it can use from a key. The single sign-on page, cxb and catalog ask for the key, mobile apps can use the account's keys through the phone's own passkey API, and an account can choose to sign in with its key and PIN alone.

## 5. Integration & Extensibility

Designed to integrate seamlessly with your existing ecosystem.

```mermaid
sequenceDiagram
    participant App as External App
    participant API as DMART API
    participant Plugin as Plugin System
    participant Store as Data Store

    App->>API: Create New Entry (POST)
    API->>Plugin: Execute Pre-Save Hook
    Plugin-->>API: Allow, or Veto the Write
    API->>Store: Persist Data
    Store-->>API: Success
    API->>Plugin: Execute Post-Save Hook (Notification, in the Background)
    API->>App: 200 OK
```

- **RESTful API:** A comprehensive, documented API for interacting with every aspect of the platform.

- **Public Forms:** A contact form, survey or comment box can write to DMART with no account and no server code. Each submission is checked against a schema and waits, inactive, for review (see [Public forms](/api-docs#public-forms)).

- **Bulk Edits:** Keep an edit as an entry, a query plus a patch, and apply it to every record it matches with one call (see [Alterations](/api-docs#alterations)). CSV files load and update entries in bulk too, and report the rows that failed.

- **Plugin Architecture:** Extend functionality with custom plugins for logic, validation, or external integrations.

- **Solution Packs:** csdmart's source repository carries ready-made applications defined as data, in `packs/`: `org`, `catalogue`, `assets`, `servicedesk`, `approvals`, `kb`, `datamart` and the optional `comms`. Each is a space with its folders and schemas, plus the roles and permissions that make it usable. `packs/install.sh` installs every pack but `comms`, or `--packs a,b` with their dependencies; `--public` opens a pack's public roles to anonymous users, `--plugins` deploys its plugins, `--dry-run` prints the plan, and `--force` allows a downgrade. `packs/reset.sh` removes a pack.

- **Pack Updates Keep Your Edits:** Each install leaves a receipt at `management/packs/<name>`, with a checksum of the grants, state and names of each space, role and permission it ships. A later update never overwrites or deletes an entry, space, role or permission you changed: one the pack changed too is skipped and named, and one the new version drops is kept if you changed it. A space or a user the new version drops is always kept, and named in the plan for you to delete if anyone should. Installing over rows already there keeps those that differ from the pack.

- **Comparing Packs With an Instance:** `packs/diff.sh` compares packs with a live instance and changes nothing. It reports each row a pack ships as the same, differing (the fields are named, not their values), changed on the instance, or missing, counts the records beyond the pack in each folder, and exits 1 on any difference. It reads by folder and shortname, never walks a space and never reads a user, so it is safe against production. It signs in as `dmart` unless `--admin` names another account, which must be of type `admin` or exempt to see management's roles and permissions (see [The Management Space](/access-control#the-management-space)).

- **AI Agents (MCP):** An optional MCP server lets AI agents query, read and write entries, take workflow steps, attach comments and files, share an entry with a user, lock an entry while editing it, run saved queries and metrics, and map a space in one call, as a signed-in DMART user, within that user's permissions. A delete or a share asks the person in their own client where the client can, a workflow step marked `human_only` waits for the person to confirm it, and every call can be logged on the user's record. It speaks MCP 2026-07-28 beside the older revisions; a 2026-07-28 request needs no session, so any node answers it.

- **MCP Clients Learn DMART From the Server:** The MCP server's `initialize` answer (`server/discover`, on 2026-07-28) carries short instructions for the model, and DMART's agent skill is served as resources, `dmart://skill/SKILL.md` and `dmart://skill/references/<page>.md`, and through the Skills extension as `skill://dmart/SKILL.md`. The skill is embedded in the binary, built for the release that serves it, so it needs no network.

- **Single Sign-On & Directory:** DMART can be the OpenID Connect provider for your other applications, and serve its users and groups over LDAP to mail servers and other directory clients, and its users' SSH keys to git and to servers. A directory replica on another host keeps answering LDAP sign-ins while the primary is down.

- **Service Accounts Without Passwords:** A service that calls DMART is a record in `management/integrations` and gets a short-lived token for its bot from the OpenID Connect provider (`client_credentials`), with a secret DMART keeps only as a hash, or with a key pair (`private_key_jwt`). It can ask for a token addressed to one other service, act for one of its users (token exchange), and check whether a token still counts (introspection). Session tokens are signed RS256, so services verify DMART's tokens with its public key and hold nothing that signs one.

- **Realtime Notifications:** The live notification path today is realtime WebSocket broadcast. The `realtime_updates_notifier` plugin runs on data changes and workflow events and pushes update messages to connected WebSocket clients subscribed to the relevant space/subpath channels — no polling required. Each listener hears only of records it may read.

- **Email/SMS Delivery:** One-time codes are sent over SMTP (`MAIL_HOST`) and an SMS gateway (`SEND_SMS_OTP_API`), each with its own on/off switch. General notification delivery is not built yet: the notification plugins (`system_notification_sender`, `admin_notification_sender`, `local_notification`) are registered _no-op stubs_ pending a push/SMS/SMTP gateway pipeline. A subprocess plugin can already send email through DMART's mail settings, with the `send_email` callback, which a `capabilities` list in its `config.json` must name.

## 6. Deployment & Operations

Built for flexibility and reliability in various environments.

- **Container-Ready:** Ships as a single self-contained, Native-AOT binary (no runtime to install), also packaged into a single-process Docker/Podman image for consistent environments.

- **Signed Packages:** Install and upgrade through signed RPM (Fedora, RHEL 9), DEB and APK (Alpine) package repositories.

- **Air-Gapped Friendly:** The self-contained binary bundles the server, CLI, and admin UIs with no external service dependencies — on SQLite, not even a database server — ideal for on-premises and isolated networks.

- **SQL-Backed:** A single PostgreSQL or SQLite database is the source of truth for all entries, users, and attachments — providing transactional integrity and reliability.

- **Health Checks:** Liveness and readiness endpoints for load balancers, a `dmart selfcheck` smoke test for a running server, and `dmart check` to find stored content the server cannot read or serve.

- **Portable Import/Export:** Round-trip any Space to and from a human-readable `spaces/` + `.dm` file layout (packaged as a zip) for seeding, migration, and backup — ideal for longevity and moving data between deployments.

---
name: dmart
description: Work with a dmart instance (the dmart data platform) through its REST API, its MCP tools or the `dmart` CLI. Covers signing in, spaces, folders, JSON schemas, entries, attachments, tickets and workflows, users/roles/permissions, and dmart's `@field:value` search syntax, aggregation and sorting. Use it whenever the user mentions dmart, a dmart server or URL, cxb or catalog, dmart spaces, subpaths, shortnames, entries or tickets, or wants to create, query, import, export or secure data in dmart, even if they never say "API".
---

# dmart

dmart is a headless data platform: one self-contained binary that is both the server and its CLI, storing everything in PostgreSQL or SQLite. Every record is an **entry** addressed by `space_name` + `subpath` (its folder) + `shortname` + `resource_type`. An entry's data is its `payload`, usually JSON checked against a JSON Schema kept in the same space. Who may do what is decided by roles and permissions, and every way in (REST, MCP, CLI) runs under the caller's own permissions.

This file has the rules and recipes that get most tasks done. The `references/` folder holds the full documentation; open the page that matches the task when you need more than what is here (see the end of this file).

{{build_note}}

## Pick a way in

| Way | Use it when | Notes |
|---|---|---|
| **REST API** | Default. Anything scripted or repeatable. | Base URL is the server, e.g. `http://localhost:8282`; behind a proxy it is often `https://<host>/dmart`. JSON over HTTP with a bearer token. |
| **MCP tools** (`dmart_ontology`, `dmart_query`, `dmart_read`, `dmart_create`, `dmart_update`, `dmart_delete`, `dmart_share`, `dmart_lock`, `dmart_progress`, `dmart_execute`, …) | The dmart MCP server is already connected to your client. | Only when the server runs with `ENABLE_MCP=true`. In a space you don't know, call `dmart_ontology` first: its schemas and their links, folders, workflows, saved queries and metrics. Answer "how many" with a metric (`dmart_execute`, with `by` and `where` in `params`) and name it; use a saved query over a count of your own, and say so when nothing defines what you were asked. A workflow step marked `human_only` is for a person: propose it, don't take it. `dmart_delete` and `dmart_share` have the client ask the user where it can; where it cannot, ask the user yourself, then pass `confirm: true`. A query returns at most 50 records per call: page with `offset` and a `sort_by`, and add `retrieve_json_payload: true` for the bodies; for counts and sums by a field, `type: "aggregation"` with `aggregation_data`. It refuses `admin` accounts, and any account holding a global admin's grant, whatever token they bring; integrations use a `bot` account, which reaches users, roles, permissions and groups only if the instance exempts it (rule 3). |
| **`dmart cli`** | You have a shell on the server host. | `dmart cli c <space> /<subpath> <command>` (e.g. `ls`, `cat <name>`). On the server host it signs in without a password. Operator commands (`dmart export`, `import`, `check`, `selfcheck`, `access report`) also need that shell. |

## Sign in

```bash
DMART=${DMART:-http://localhost:8282}
TOKEN=$(curl -s -X POST "$DMART/user/login" -H 'content-type: application/json' \
  -d "{\"shortname\":\"${DMART_USER:-dmart}\",\"password\":\"$DMART_PASSWORD\"}" \
  | jq -r '.records[0].attributes.access_token')
dm() { curl -s -H "authorization: Bearer $TOKEN" -H 'content-type: application/json' "$@"; }
dm "$DMART/user/profile" | jq -c '{status, shortname: .records[0].shortname}'
```

- Ask the user for credentials; never guess passwords. Failed sign-ins count toward an account lockout, and sign-in routes are rate-limited (10 a minute per address by default), so don't retry in a loop.
- An account of type `admin` signs in with its password **and** a one-time code: the password alone answers error code `115` (`OTP_NEEDED`) and sends the code; ask the user for it, then send `password` and `otp` together.
- An account with a security key or an authenticator app (an admin's included, which is then sent no code) answers its right password with `115` and `error.info[0].factors`: `passkey`, `totp`, `recovery`. A script cannot use a key: ask the user for the app's code and send it as `totp` with the password, or a recovery code as `recovery_code`. Such an account's code sign-in answers `116` (`SECOND_FACTOR_REQUIRED`). For scripts, use a `bot` account.
- A `mobile` account must send `device_id` on every sign-in. With `WEB_DEVICE_OTP` on, a `web` account signs in by password only from its trusted browser (a cookie), so a script gets `OTP_NEEDED` (115): use a `bot` account for scripts.
- Keep the token out of files, commits and logs; it is a credential.

## Five rules that prevent most mistakes

1. **Names.** Shortnames and space names are letters, digits and `_` only (Arabic letters and digits too): **no dashes, dots or spaces**, at most 64 characters (32 for a space). A dash is refused with `invalid shortname`. Send `"shortname": "auto"` to let the server pick one.
2. **Folders and schemas first.** Create a space, then its folders (`resource_type: folder`), then schemas (`resource_type: schema` under subpath `schema`), then entries. An entry names its schema with `payload.schema_shortname`, which must exist in the entry's space (`INVALID_DATA` otherwise); without one, its body is stored unchecked. The core schemas (`folder_rendering`, `workflow`, `query`, `report`, `api`, `sql_query`, `metric`) are read from `management` whatever the space, and a schema that records name cannot be deleted, renamed or moved. A folder's own settings are its JSON `payload.body`, checked against management's `folder_rendering` schema when the payload names it: the columns cxb and catalog list it with (`index_attributes`, the one required field), their CSV buttons (`allow_csv`, `allow_upload_csv`), their watch for changes (`stream`), and what the server lets into the folder (`content_resource_types`, `content_schema_shortnames`, `workflow_shortnames`, `unique_fields`). Read `references/folders.md` before writing one; that schema refuses an unknown field.
3. **Users, roles, permissions and groups live in the `management` space**, under `users`, `roles`, `permissions` and `groups`. Only an account of type `admin`, the built-in `dmart`, or one the instance exempts (`MANAGEMENT_EXEMPT_ACCOUNTS`, `MANAGEMENT_EXEMPT_ROLES`) reaches anything in `management`. Any other account reads only the core schemas there, not even its own user record (`/user/profile` serves that), and grants that anonymous or every signed-in user holds reach nothing in `management`. Adding grants won't change that, so say so instead.
4. **Check every write's answer.** `/managed/request` takes several records at once. If any fails, the others are still written, and the answer is `status: failed` with code `430`. `error.info[0].failed` lists each failed record with its reason. HTTP `401` also means "not allowed", not only "not signed in".
5. **Tickets move through their workflow.** A ticket (`resource_type: ticket`) names a `workflow_shortname`. Change its state with `PUT /managed/progress-ticket/...`, never by writing `state` in an update.

## Writing: `POST /managed/request`

```json
{ "space_name": "library", "request_type": "create",
  "records": [ { "resource_type": "content", "subpath": "books", "shortname": "dune",
                 "attributes": { "is_active": true, "tags": ["fiction"],
                                 "payload": { "content_type": "json", "schema_shortname": "book",
                                              "body": { "title": "Dune", "year": 1965 } } } } ] }
```

- `request_type`: `create`, `update`, `patch` (the same as `update`), `delete`, `move`, `assign`, `update_acl`, `append` (lines added to a jsonl attachment, rows to a csv one).
- **Update merges.** Fields you send replace those fields. `payload.body` merges key by key, like a JSON merge patch: a key set to `null` is removed, keys you leave out stay. Lists such as `tags` are replaced whole.
- A create answers with the records it wrote. An update or patch answers each record by its address and `uuid` alone, an entry's or attachment's with `attributes.revision`; read the entry back if you need its fields.
- **Write over what you read.** An entry read and each query record carry `revision`. Send it back as `attributes.revision` on an `update`, `patch`, `delete`, `move`, `assign`, `update_acl` or `append`, or as `revision` in a progress-ticket body: if the record changed since, that record fails with `CONFLICT` (409) inside a `SOMETHING_WRONG` (430) answer. Read it again and retry. Each write answers the revision it produced, so you can write again without reading.
- `move` renames or moves: `attributes: {src_subpath, src_shortname, dest_subpath, dest_shortname}`. It needs `move` and `update` where the entry is and `create` where it goes.
- `assign` hands an entry over: `attributes: {owner_shortname}`, `{owner_group_shortname}` or both. It needs `assign` on the entry. Changing the group also needs the caller in both the old and the new group, or `assign` through a grant with no row filter or condition. An empty or `null` group takes the entry out of its group.
- `delete` of a non-empty folder needs `"force": true` at the top level. Add `"dry_run": true` first to see what would go.

## Reading

- One entry: `GET /managed/entry/{resource_type}/{space}/{subpath}/{shortname}?retrieve_json_payload=true` returns the record's own JSON, not the `{status, records}` envelope. Add `&retrieve_attachments=true` for its attachments. A missing or unreadable entry is HTTP `404`.
- Many entries: `POST /managed/query`.

```json
{ "type": "search", "space_name": "library", "subpath": "/books",
  "search": "@payload.body.year:>2000", "filter_types": ["content"],
  "sort_by": "payload.body.year", "sort_type": "descending",
  "retrieve_json_payload": true, "limit": 20, "offset": 0 }
```

- `type`: `search` (most things), `subpath` (list a folder; add `"exact_subpath": true` for its own entries only), `aggregation`, `history`, `events`, `tags`, `spaces`, `attachments`.
- `subpath` covers the folder **and every folder below it** unless `exact_subpath` is true.
- `limit` defaults to **10**. `-1` asks for the server maximum (10,000 by default). Page with `offset`. `attributes.total` is the full count (`-1` when `retrieve_total` is false).
- `retrieve_json_payload: true` is needed to get `payload.body` back.
- REST answers leave out fields that are null or empty (`""`, `[]`, `{}`), inside `payload.body` too. A query that matches nothing has no `records` key at all, so read it as `(.records // [])` in jq, and a body field saved as `""` reads back absent.
- `sort_by` takes a column (`shortname`, `created_at`, `updated_at`, `owner_shortname`, …) or a payload path (`payload.body.year`). An unknown name silently falls back to `updated_at`. One `[]` sorts by a field inside an array (`payload.body.prices[].price`): each row by its lowest element ascending, its highest descending. That sort is refused (400) when more rows match than `QUERY_ARRAY_SORT_CAP` (1000 by default); narrow the search first.
- A `history` query (and MCP `dmart_history`) needs `history` in the `resource_types` of a grant at that folder. Without it the answer is an empty success, not an error. Secret-named fields in a diff read `********`.
- `jq_filter` runs a jq program on each record on the server (`"jq_filter": "{shortname, year: .attributes.payload.body.year}"`). One that fails answers HTTP `400` (`503` when jq is busy or missing) with `status: failed`.
- SQL over a dataset file: where the server runs with `DATA_ASSET_SQL=true`, a `data_asset` attachment of content type `sqlite`, `csv` or `jsonl` takes one read-only `SELECT` through `POST /managed/data-asset/query` or MCP `dmart_sql`, as `{"space_name": "acme", "assets": {"s": {"subpath": "/reports", "shortname": "sales"}}, "sql": "SELECT region, sum(amount) FROM s.orders WHERE year = :year GROUP BY 1", "params": {"year": 2026}}`. A dataset's `subpath` is its entry's subpath plus the entry's shortname. The answer is `attributes.columns` and `attributes.rows` (no `rows` key when none match). A CSV or JSON Lines file is one table, `data` (`FROM s.data`), its column types taken from its values. List a SQLite file's tables first with `GET /managed/data-asset/schema/{space}/{subpath}/{shortname}` or `dmart_dataset_schema`. A key of `assets` can instead name a folder, `{"folder": "/support/tickets", "search": "@status:open", "fields": ["shortname", "payload.body.sku"]}`, whose entries, as the caller may query them, the SQL reads as the table of that key.

- A metric is a space's agreed definition of a number: a `content` entry with payload schema `metric` naming a `folder`, a `measure` and the `dimensions` it may be cut by. Run it with `POST /managed/execute/query/{space}` and `{"resource_type": "content", "subpath": "/metrics", "shortname": "open_tickets", "attributes": {"by": ["created:month", "priority"], "where": {"priority": "high"}}}`, or MCP `dmart_execute`. Each record's attributes hold the dimensions by name and `value`. See `references/api-docs.md`, Metrics.

### Search syntax (`search`)

| You want | Write |
|---|---|
| Words anywhere in the entry (partial words, spelling slips, Arabic) | `dune herbert` |
| A field equals | `@shortname:dune`, `@payload.body.author:"Frank Herbert"` |
| Any of several values | `@payload.body.genre:scifi\|fantasy` |
| Prefix / glob | `@shortname:dune*` |
| Range, inclusive | `@payload.body.year:[1960 1999]` |
| Comparison | `@payload.body.year:>=2000`, `@created_at:>2026-01-01` |
| Field present | `@payload.body.isbn:*` |
| Not | `-@shortname:dune` (prefix any selector with `-`) |
| OR between selectors | `@shortname:dune or @shortname:piranesi` (whitespace is AND, which binds tighter) |
| Inside an array of objects | `@payload.body.authors[].name:Herbert` |
| Tags | `@tags:fiction`, or the query field `"filter_tags": ["fiction"]` |

Negation, booleans, `[]` paths and engine differences have sharp edges. Before relying on a negated search or a search over arrays, read `references/query-search.md`.

### Aggregation

```json
{ "type": "aggregation", "space_name": "library", "subpath": "/books", "filter_types": ["content"],
  "aggregation_data": {
    "group_by": ["@payload.body.author"],
    "reducers": [ { "reducer_name": "count", "alias": "n", "args": [] },
                  { "reducer_name": "max", "alias": "latest", "args": ["@payload.body.year"] } ] } }
```

Each group comes back as a record whose `attributes` hold the group keys and the aliases. A group key's name is its path with the dots turned to `_`, e.g. `payload_body_author`. Group a date by period with `@created_at|month` (or `|day`, `|week`, `|year`): the key is `created_at_month`, holding the period's first day as `YYYY-MM-DD`. Reducers: `count`, `count_distinct`, `sum`, `avg`, `min`, `max`, and others in the reference.

## Recipes

These run as written against a fresh dmart, after the sign-in block above. dmart.cc's build runs them on every change.

### A space with a folder and a schema

```bash
dm -X POST "$DMART/managed/request" -d '{"space_name":"library","request_type":"create","records":[
  {"resource_type":"space","subpath":"/","shortname":"library","attributes":{"is_active":true}}]}' | jq -c '{status, error: .error.message}'
dm -X POST "$DMART/managed/request" -d '{"space_name":"library","request_type":"create","records":[
  {"resource_type":"folder","subpath":"/","shortname":"books","attributes":{"is_active":true}},
  {"resource_type":"schema","subpath":"schema","shortname":"book","attributes":{"is_active":true,
    "payload":{"content_type":"json","body":{"type":"object","required":["title","author","year"],
      "properties":{"title":{"type":"string"},"author":{"type":"string"},"year":{"type":"integer"}}}}}}]}' | jq -c '{status, error: .error.message}'
```

### Entries, then a query

```bash
dm -X POST "$DMART/managed/request" -d '{"space_name":"library","request_type":"create","records":[
  {"resource_type":"content","subpath":"books","shortname":"dune","attributes":{"is_active":true,"tags":["fiction"],
    "payload":{"content_type":"json","schema_shortname":"book","body":{"title":"Dune","author":"Frank Herbert","year":1965}}}},
  {"resource_type":"content","subpath":"books","shortname":"piranesi","attributes":{"is_active":true,"tags":["fiction"],
    "payload":{"content_type":"json","schema_shortname":"book","body":{"title":"Piranesi","author":"Susanna Clarke","year":2020}}}}]}' \
  | jq -c '{status, error: .error.message}'
dm -X POST "$DMART/managed/query" -d '{"type":"search","space_name":"library","subpath":"/books",
  "search":"@payload.body.year:>2000","sort_by":"payload.body.year","sort_type":"descending","retrieve_json_payload":true}' \
  | jq -c '{status, total: .attributes.total, books: [.records[] | {shortname, year: .attributes.payload.body.year}]}'
```

A body that breaks its schema is refused per record:

```bash
# expect: failed
dm -X POST "$DMART/managed/request" -d '{"space_name":"library","request_type":"create","records":[
  {"resource_type":"content","subpath":"books","shortname":"bad_year","attributes":{
    "payload":{"content_type":"json","schema_shortname":"book","body":{"title":"X","author":"Y","year":"1999"}}}}]}' \
  | jq -c '{status, code: .error.code, failed: .error.info[0].failed}'
```

### Update one field

```bash
dm -X POST "$DMART/managed/request" -d '{"space_name":"library","request_type":"update","records":[
  {"resource_type":"content","subpath":"books","shortname":"dune","attributes":{"payload":{"content_type":"json","body":{"year":1966}}}}]}' \
  | jq -c '{status, error: .error.message}'
dm "$DMART/managed/entry/content/library/books/dune?retrieve_json_payload=true" | jq -c '{shortname, body: .payload.body}'
```

### A workflow and a ticket

A workflow is a `content` entry in the ticket's own space, under `/workflows`. Its body is the state machine. Leave `next` out of a final state: only a state without a `next` key closes the ticket, while `"next": []` leaves it open.

```bash
dm -X POST "$DMART/managed/request" -d '{"space_name":"library","request_type":"create","records":[
  {"resource_type":"folder","subpath":"/","shortname":"workflows","attributes":{"is_active":true}},
  {"resource_type":"folder","subpath":"/","shortname":"loans","attributes":{"is_active":true}}]}' | jq -c '{status, error: .error.message}'
dm -X POST "$DMART/managed/request" -d '{"space_name":"library","request_type":"create","records":[
  {"resource_type":"content","subpath":"workflows","shortname":"loan","attributes":{"is_active":true,"payload":{"content_type":"json","body":{
    "initial_state":"requested",
    "states":[
      {"state":"requested","next":[{"action":"approve","state":"lent"},{"action":"reject","state":"rejected","resolution_required":true}]},
      {"state":"lent","next":[{"action":"return","state":"returned"}]},
      {"state":"rejected"},{"state":"returned"}]}}}}]}' | jq -c '{status, error: .error.message}'
dm -X POST "$DMART/managed/request" -d '{"space_name":"library","request_type":"create","records":[
  {"resource_type":"ticket","subpath":"loans","shortname":"loan_1","attributes":{"is_active":true,"workflow_shortname":"loan",
    "payload":{"content_type":"json","body":{"book":"dune","member":"alice"}}}}]}' | jq -c '{status, error: .error.message}'
dm -X PUT "$DMART/managed/progress-ticket/library/loans/loan_1/approve" -d '{}' | jq -c '{status, error: .error.message}'
dm "$DMART/managed/entry/ticket/library/loans/loan_1" | jq -c '{state, is_open}'
```

A transition the workflow doesn't allow from the current state, or for the caller's roles, answers code `300`. One marked `resolution_required` needs `{"resolution": "..."}` in the body.

### Attachments

A comment, and a file attached to `books/dune`. An attachment's subpath is its parent's `subpath/shortname`.

```bash
dm -X POST "$DMART/managed/request" -d '{"space_name":"library","request_type":"create","records":[
  {"resource_type":"comment","subpath":"books/dune","shortname":"auto","attributes":{"is_active":true,
    "payload":{"content_type":"json","body":{"body":"A classic","state":"commented"}}}}]}' | jq -c '{status, error: .error.message}'
printf 'cover image bytes' > /tmp/cover.png
printf '{"resource_type":"media","subpath":"books/dune","shortname":"cover","attributes":{"is_active":true}}' > /tmp/cover.json
curl -s -H "authorization: Bearer $TOKEN" -X POST "$DMART/managed/resource_with_payload" \
  -F space_name=library -F "request_record=@/tmp/cover.json;type=application/json" \
  -F "payload_file=@/tmp/cover.png;type=image/png" | jq -c '{status, error: .error.message}'
```

The file comes back from `GET /managed/payload/media/library/books/dune/cover.png`. Fetching an attachment takes `view` on its type (`media`, `comment`, …) **and** on the record it hangs off; without both, the answer is `404`, even where the attachment is listed.

### A read-only user

A permission grants actions on resource types under subpaths; a role bundles permissions; a user holds roles. All three live in `management`, so creating them takes an admin such as `dmart` (rule 3).

```bash
dm -X POST "$DMART/managed/request" -d '{"space_name":"management","request_type":"create","records":[
  {"resource_type":"permission","subpath":"permissions","shortname":"library_read","attributes":{"is_active":true,
    "subpaths":{"library":["books"]},"resource_types":["content","folder"],"actions":["query","view"],"conditions":[]}},
  {"resource_type":"role","subpath":"roles","shortname":"library_reader","attributes":{"is_active":true,"permissions":["library_read"]}},
  {"resource_type":"user","subpath":"users","shortname":"reader1","attributes":{"is_active":true,
    "type":"bot","roles":["library_reader"]}}]}' | jq -c '{status, error: .error.message}'
```

No request sets a password: a `password` in a user's attributes is refused with `INVALID_DATA`, and the user is not created. A person signs in with a code sent to their email or phone, and sets a password with a reset code (`/user/otp-request` with `purpose: reset`, then `/user/password-reset-confirm`). A bot gets no code, so its password is set on the dmart host, read from standard input (as root, `sudo dmart passwd`, where the packages installed dmart). Without a shell there, ask the user to run it:

```bash
printf '%s\n' 'Reader-pass-42' | dmart passwd reader1
```

A permission on a folder covers everything below it. For the reader to fetch attachments or read history, add their types (`media`, …, `history`) to `resource_types`. A password must meet the server's rule (by default 8 to 64 characters with a digit and a capital letter). No request marks an email or phone verified either: a code does, or `dmart mark-verified` on the host. `conditions` take `is_active`, and `own` (the caller owns the record by name) or `own_group` (one of the caller's groups owns it), never both; any other is refused. For conditions, field limits and row filters, read `references/access-control.md`.

### Deleting safely

```bash
dm -X POST "$DMART/managed/request" -d '{"space_name":"library","request_type":"delete","dry_run":true,"force":true,"records":[
  {"resource_type":"folder","subpath":"/","shortname":"loans","attributes":{}}]}' | jq -c '{status, report: [.records[]?.attributes.report]}'
```

The report counts what would go, per table (`entries` includes the folder itself). Drop `dry_run` to delete for real. Without `force`, a non-empty folder is refused.

## Before you answer

- Report what dmart actually answered, including failures listed in `error.info`. Don't assume a write succeeded.
- Prefer one request with several records over many requests; dmart writes each record on its own and lists the failures.
- If you were asked to change data and the instance looks like production (real users, many entries), say what you will change before you change it, and use `dry_run` for deletes.

## Reference pages

Open the page that matches the task; each is the dmart.cc documentation page of the same name.

| Page | Read it for |
|---|---|
| `references/api-docs.md` | Every route, request and response; sign-in and OTP flows; public forms; bulk edits (alterations); error codes; WebSocket; MCP tools |
| `references/query-search.md` | The full search syntax, negation, arrays, sorting, paging, totals, CSV export, aggregation, joins, saved queries |
| `references/data-model.md` | Entries, resource types, payloads, schemas, attachments, history |
| `references/folders.md` | A folder's `folder_rendering` settings, what cxb and catalog do with each, the content rules and uniqueness the server enforces |
| `references/entity-lifecycle.md` | Create, update, move and delete in detail; dry runs; import and export |
| `references/tickets.md` | Workflows, transitions, roles, resolutions, assignment, locks |
| `references/access-control.md` | Permissions, roles, groups, ACLs, conditions, row filters, account rules |
| `references/settings.md` | Server configuration keys and their defaults |
| `references/cli.md` | Every `dmart` subcommand, including `cli`, `export`, `import`, `check`, `selfcheck` |
| `references/plugins.md` | Hook and API plugins, the subprocess protocol |
| `references/drivers.md` | Client libraries (Python, TypeScript, Dart, C#) |
| `references/technical.md` | Architecture overview |
| `references/installation.md` | Installing dmart: package repositories, container, release files, source; first start and the admin password |
| `references/upgrading.md` | Upgrading to a new release: backing up, upgrading, restarting, what the first start does |

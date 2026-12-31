Comprehensive reference for the DMART API. All endpoints, data structures, and usage examples.

## Base URL & Authentication

The API is served by the self-contained DMART binary (.NET 11 Native AOT) on ASP.NET Core / Kestrel. The base URL for all API requests is typically: `http://localhost:8282` (or as configured via `LISTENING_HOST` / `LISTENING_PORT`). `GET /` answers `{"status":"success","message":"DMART-CS API"}`.

Most endpoints require authentication with a JWT bearer token, supplied either as a header or a cookie. DMART signs it RS256 with a key of its own, so that other services can [verify it with the public key](#verifying-dmarts-tokens-in-another-service):

**Header** `Authorization: Bearer <your_token>`

**Cookie** `auth_token=<your_token>` — set by every sign-in as `HttpOnly; SameSite=Lax; Path=/` (plus `Secure` over HTTPS, as [Settings](/settings#https-behind-a-proxy) decides it), with a `Max-Age` of `JWT_ACCESS_EXPIRES`. With `WEB_DEVICE_OTP` on, a sign-in by code to a web account also sets `dmart_device`, the browser's trusted-device token, the same way for 400 days (see [Trusted Browser](/access-control#trusted-browser-web_device_otp)). The auth cookie is accepted from the page's own origin (`Sec-Fetch-Site` `same-origin` or `none`), from another subdomain of the same site only on `GET`, `HEAD` and `OPTIONS`, never cross-site, and from a client that sends no `Sec-Fetch-Site` only with an `X-Requested-With` header, unless `CSRF_PROTECT_COOKIE_AUTH=false`. `/mcp` never takes it.

**A browser front end must be on its backend's site**, the same registrable domain (`cat.example.com` and `api.example.com` are one site; `example.com` and `example.org` are two), because a browser sends a `SameSite=Lax` cookie only there. cxb and catalog authenticate by the cookie alone, so the `backend` in their `config.json` (see [Settings](/settings#loading-order)) must be blank (the page's own origin) or a path such as `/dmart` (the API under the page's own origin). On a sibling subdomain, with the page's origin listed in `ALLOWED_CORS_ORIGINS`, they read but cannot write. A catalog on another site signs in, then is anonymous on every later call. A client on another site, or one on a sibling subdomain that writes, sends a bearer token instead.

Tokens are obtained via `/user/login` (password or OTP), `/user/create` (self-registration signs the new user in), or through OAuth social login (Google, Facebook, Apple). A service gets one from the OpenID Connect provider as an [integration client](#a-services-own-token-client_credentials). With `ENABLE_MCP=true`, DMART also runs an **OAuth 2.1 Authorization Server** for automatic onboarding of MCP clients: discovery at `/.well-known/oauth-authorization-server` and `/.well-known/oauth-protected-resource`, Dynamic Client Registration at `/oauth/register`, and `/oauth/authorize` and `/oauth/token`.

With `ENABLE_API_DOCS=true` (see [Settings](/settings)), a read-only viewer at `/docs` lists the routes, with the OpenAPI document at `/docs/openapi.json`. Unset, they are served only outside production.

**Limits.** Every request runs under `REQUEST_TIMEOUT` (35 s by default) and is answered `504` when it runs out; WebSockets, `/mcp`, `/managed/import` and `/managed/export` have no such deadline. The sign-in, code and token routes, the routes that prove or change an account's security keys, authenticator app and SSH keys, profile updates and self-deletion, WebSocket connections and tickets, short links, and the anonymous write routes are limited per client address by `AUTH_RATE_LIMIT_PER_MINUTE` (10 a minute). Every `/public` route and `/user/permissions` are limited by `PUBLIC_RATE_LIMIT_PER_MINUTE` (600 a minute), token introspection and the directory feed by `INTROSPECT_RATE_LIMIT_PER_MINUTE` (600 a minute), and `/mcp`, per signed-in user, by `MCP_RATE_LIMIT_PER_MINUTE` (120 a minute). Past any of them the answer is HTTP `429`, with `Retry-After`. The routes that take a file accept up to `MAX_UPLOAD_SIZE_MB` (50 MB by default).

In the `curl` examples on this page, `$DMART` is the base URL and `$TOKEN` an access token.

## Common Data Structures

### Record

Represents a resource in the system. This is the primary object for creating or updating entities.

```json
{
  "resource_type": "content",
  "shortname": "my_article",
  "subpath": "/blog",
  "uuid": "550e8400-e29b-41d4-a716-446655440000",
  "attributes": {
    "is_active": true,
    "slug": "my-article-slug",
    "displayname": { "en": "My Article" },
    "description": { "en": "A description" },
    "tags": ["news", "tech"],
    "owner_shortname": "jdoe",
    "owner_group_shortname": "editors",
    "created_at": "2023-10-01T12:00:00",
    "updated_at": "2023-10-01T12:00:00",
    "payload": {
      "content_type": "json",
      "schema_shortname": "article",
      "body": { "title": "Hello World", "content": "..." }
    },
    "acl": [
      {
        "user_shortname": "jane",
        "allowed_actions": ["view", "update"]
      },
      {
        "user_shortname": "bob",
        "denied": ["view", "query"]
      }
    ],
    "relationships": [
      {
        "related_to": {
          "space_name": "data",
          "type": "user",
          "subpath": "users",
          "shortname": "jane"
        },
        "attributes": { "role": "editor" }
      }
    ]
  }
}
```

The server sets `owner_shortname`, `created_at` and `updated_at`; a write ignores them. A create makes the caller the owner, an update keeps the owner, and only an `assign` request changes it. `owner_group_shortname` is stored as sent, but a create may name only a group its creator belongs to: any other group needs `assign` at the record's address, through a grant without a row filter, or the create is refused with `NOT_ALLOWED` (see [Access Control](/access-control#3-contextual-conditions)). An update keeps it as stored, and an `assign` request moves the record to another group or out of one, under the same rule for the group it leaves and the one it names.

### Request

Used for batch operations (create, update, delete, etc.).

```json
{
  "space_name": "data",
  "request_type": "create",
  "records": [ ... list of Record objects ... ]
}
```

### Query

Used for searching and filtering resources. Supports full-text search, aggregation, joins, and JQ filters.

```json
{
  "type": "search",
  "space_name": "data",
  "subpath": "/blog",
  "exact_subpath": false,
  "filter_types": ["content"],
  "filter_schema_names": ["article"],
  "filter_shortnames": [],
  "filter_tags": ["tech"],
  "search": "@payload.body.title:Hello*",
  "from_date": "2023-01-01T00:00:00",
  "to_date": "2023-12-31T23:59:59",
  "sort_by": "created_at",
  "sort_type": "descending",
  "retrieve_json_payload": true,
  "retrieve_attachments": false,
  "retrieve_total": true,
  "retrieve_lock_status": false,
  "jq_filter": ". | select(.attributes.is_active == true)",
  "limit": 10,
  "offset": 0,
  "aggregation_data": {
    "group_by": ["@tags"],
    "reducers": [
      { "reducer_name": "count_distinct", "alias": "count", "args": ["@shortname"] }
    ]
  },
  "join": [
    {
      "join_on": "owner_shortname:shortname",
      "alias": "author_details",
      "query": { "...nested Query..." }
    }
  ]
}
```

A query that leaves out `limit` gets `DEFAULT_QUERY_LIMIT` rows (10 by default). `-1` asks for `MAX_QUERY_LIMIT` (10,000 by default), and no query returns more than that.

- **`search`** is an expression in DMART's search syntax (see [Query & Search](/query-search)). To list everything, leave it out: `"*"` is a plain word, and matches only records that contain a literal asterisk.
- **`retrieve_json_payload`** is `false` by default, so entries come back with their `payload` (`content_type`, `schema_shortname`, `checksum`) but without its `body`. Users, roles, groups, permissions, spaces and attachments always carry their body.
- **`retrieve_attachments: true`** adds the attachments the caller may read to each record, as `attachments: {<resource_type>: [records]}`. An attachment whose `resource_type` DMART does not know is left out, with a warning in the log that names it; `dmart check` lists it as `unknown_resource_type`.
- **`retrieve_lock_status: true`** adds `attributes.locked: {"owner_shortname": …}` to each record someone holds a lock on.
- **`include_fields`, `exclude_fields` and `highlight_fields`** are accepted and ignored.
- **`type: history`** returns rows only to a caller with `view` or `query` on the `history` resource type at the query's subpath, through a grant there or on a folder above it. Without one the answer is empty, with no error. The `events` feed still lists a change without that grant, but leaves out its old and new values, and only a global admin sees an event's request headers. See [Query & Search](/query-search#history--events-queries).
- **Secrets in a diff** read `********` on both sides, at any depth, inside arrays and sub-objects, in `history` rows and `events` alike. That covers any field whose name contains `password`, `passcode`, `passphrase`, `secret`, `credential`, `api_key` or `private_key`, however it is written (`smtpPassword`, `apiKey`), and any with `token`, `otp`, `pin`, `jwt`, `pwd` or `authorization` as a word of its name (`access_token`, `otpCode`, `pins`, `token2`). A change whose two sides are only booleans, such as `force_password_change`, keeps its values.

## Enums & Possible Values

| Enum | Values |
|---|---|
| **ResourceType** (31) | `user`, `group`, `folder`, `schema`, `content`, `log`, `acl`, `comment`, `media`, `data_asset`, `locator`, `relationship`, `alteration`, `history`, `space`, `permission`, `role`, `ticket`, `json`, `lock`, `post`, `reaction`, `reply`, `share`, `plugin_wrapper`, `notification`, `csv`, `jsonl`, `sqlite`, `parquet`, `integration` |
| **RequestType** (8) | `create`, `update`, `patch`, `update_acl`, `assign`, `delete`, `move`, `append` |
| **ContentType** (22) | `text`, `comment`, `reaction`, `markdown`, `html`, `json`, `image`, `image_jpeg`, `image_png`, `image_svg`, `image_gif`, `image_webp`, `python`, `pdf`, `audio`, `video`, `csv`, `parquet`, `jsonl`, `apk`, `sqlite`, `binary` |
| **ActionType** (11) | `query`, `view`, `update`, `create`, `delete`, `attach`, `assign`, `move`, `progress_ticket`, `lock`, `unlock` |
| **QueryType** (12) | `search`, `subpath`, `events`, `history`, `tags`, `random`, `spaces`, `counters`, `reports`, `aggregation`, `attachments`, `attachments_aggregation` |
| **Language** (28) | `arabic`, `english`, `kurdish`, `french`, `turkish`, `german`, `spanish`, `italian`, `portuguese`, `dutch`, `russian`, `ukrainian`, `polish`, `greek`, `swedish`, `chinese`, `japanese`, `korean`, `hindi`, `urdu`, `bengali`, `indonesian`, `malay`, `persian`, `hebrew`, `armenian`, `azerbaijani`, `syriac`. These full spellings are the wire values of a user's `language` and a space's `languages`, which also take each language's code, in any case; another value is refused (`INVALID_DATA`), and an empty one reads as `english`. The `displayname` / `description` translation maps are keyed by the codes, exactly as written: `ar`, `en`, `ku`, `fr`, `tr`, `de`, `es`, `it`, `pt`, `nl`, `ru`, `uk`, `pl`, `el`, `sv`, `zh`, `ja`, `ko`, `hi`, `ur`, `bn`, `id`, `ms`, `fa`, `he`, `hy`, `az`, `syr`. A write that adds another key, such as `en-US`, `en_GB` or `kd` (Kurdish is `ku`), is refused with `INVALID_DATA`, naming it, on every route and MCP tool but an import, which keeps it; a plugin's `save_entry` or `update_user` answers code 2. A key the record already holds may be sent back, and `null` removes it. A plain string is stored as `en`. |
| **SortType** (2) | `ascending`, `descending` |
| **UserType** (4) | `web`, `mobile`, `bot`, `admin` |
| **PluginType** (2) | `hook`, `api` |
| **EventListenTime** (2) | `before`, `after` |
| **JoinType** (4) | `left`, `right`, `inner`, `outer` |
| **PublicSubmitResourceType** (2) | `content`, `ticket` The only two resource types accepted by `/public/submit`. |
| **Status** (2) | `success`, `failed` The response-envelope `status` field (see below). |
| **TaskType** (1) | `query` |

### String conventions (NOT typed enums)

The following values are string **conventions** — they are validated/handled as plain strings and have _no_ backing C# enum. Only the three permission condition constants (`own`, `own_group`, `is_active`) are real string constants; reaction kinds, the lock action string, and notification type/priority are inherited Python-era conventions.

| Convention | Values |
|---|---|
| **Permission conditions** (real string constants) | `own`, `own_group`, `is_active`; a permission naming any other, or both `own` and `own_group`, is refused with `INVALID_DATA` |
| **Reaction kinds** (convention) | `like`, `dislike`, `love`, `care`, `laughing`, `sad` |
| **Lock action** (convention) | `lock`, `unlock` (acquire/release via the `/managed/lock` routes) |
| **Notification type** (convention) | `admin`, `system` |
| **Notification priority** (convention) | `high`, `medium`, `low` |

### Response envelope

The `/managed`, `/public`, and `/user` endpoints return the same envelope, except where they hand back a record or a file itself: a read of one record (`/entry`, `byuuid`, `byslug`) returns that record's own JSON, and the payload, CSV and export routes return the file. A success carries `records` and an `attributes` block (with `total` / `returned` counts on queries); a failure carries a single `error` object, sometimes with an `info` list of details. `error.code` is DMART's own error code, not the HTTP status (see [Error codes](#error-codes)).

**Empty values are left out.** In a JSON response of 1 MB or less, every object property whose value is `null`, `""`, `[]` or `{}` is removed, at any depth: in a payload's body, its relationships and a history row's `diff` as in the metadata. A `payload` or `relationships` key itself stays even when empty. What a `failed` field holds is left as it is, and elements of a list are never removed. A larger response is sent as built and can carry empty values. On the payload routes, an entry's body loses its empty values the same way, while an attachment's file is sent as it was uploaded. A client treats an absent field and an empty one as the same.

**Headers.** Every response carries `x-server-time`, the server's local time in ISO 8601, which a browser client on another origin may read. `X-Correlation-ID` echoes the request's own, or is a new id when the request sent none; the access log records it, and a `500` names it in its message as `Reference: <id>`.

On queries, `total` is `-1` when the count was skipped (`retrieve_total: false`; `/public/query` skips it unless asked). Above `QUERY_TOTAL_CAP`, `total` is the cap and `total_is_lower_bound` is `true`.

```
// success
{
  "status": "success",
  "records": [ /* ...Record objects... */ ],
  "attributes": { "total": 128, "returned": 10 }
}

// failure
{
  "status": "failed",
  "error": {
    "type": "jwtauth",
    "code": 49,
    "message": "Not authenticated [1]"
  }
}
```

As a rule the HTTP status follows `error.code`: `401` for authentication and permission refusals, `404` for a record that is not there, `409` for a name or unique value already taken or a record that changed under the request, `403` for a refused password change, `423` for an entry someone else has locked, `503` while the password-hashing budget is full, too many SQL queries over datasets are running, or `jq` is busy or missing, and `400` for anything else. The tables below give each code's status. `/user/login` and the social sign-in routes answer every refusal with HTTP `401`, whatever its code. `POST /managed/query`, `POST /public/query` and a saved query run through `execute` follow the same rule, with the same `failed` body. A failed `jq_filter` on them answers `400`, or `503` when jq is busy or missing.

**A refused write answers as a missing record would, to a caller that cannot read the record.** Update, patch, assign, update_acl, move, delete, lock and unlock are judged first on the address, as if nothing were stored there. A caller the address refuses gets `NOT_ALLOWED`, whether or not the record exists. A caller the address admits, but refused for what is stored (the record's ACL denies it the action, an entry is stored as another type than the request names, or a [row filter](/access-control#row-filters) of its grants leaves the record out), gets what a missing record at that address gets (`OBJECT_NOT_FOUND`, `SHORTNAME_DOES_NOT_EXIST`, or a success that removes nothing) when it cannot read the record, and `NOT_ALLOWED` when it can; nothing is written either way. A user, role, group or permission is judged in its folder of the management space (`management:/users`, `/roles`, `/groups`, `/permissions`), its create included, and a space at its own root, whatever coordinates the request names. A refusal by a condition (`own`, `own_group`, `is_active`) or a field limit stays `NOT_ALLOWED`, as it is for a missing record. Reads by name work the same way: a record the caller may not read answers `404`.

### Error codes

Some codes look like HTTP statuses and are not: `400` is a name already taken (HTTP `409`), `404` a missing shortname, and `401` a refused permission.

| `code` | Name | HTTP | When |
|---|---|---|---|
| 402 | `INVALID_DATA` | 400 | A body, field, file or route value fails validation: a schema, a shortname or subpath pattern, a search the parser refuses. Also a create, or an update that changes `schema_shortname`, naming a schema the space does not have (management's, for a core schema): "schema '<name>' does not exist in space '<space>'". Also a relationship target that is missing or that the caller may not read ("relationship target not found"), and a user's mailbox or alias that another account holds, or email or phone that an account in another folder holds ("already in use"). |
| 202 | `MISSING_DATA` | 400 | A required field or file is missing, such as the `revision` a folder with `require_revision` asks of an update. |
| 220 | `OBJECT_NOT_FOUND` | 404 | The record, schema or folder named is not there, or is hidden from the caller (see above). |
| 400 | `SHORTNAME_ALREADY_EXIST` | 409 | A record already holds the name, or another unique column (the message names the column). |
| 404 | `SHORTNAME_DOES_NOT_EXIST` | 404 | The ticket, attachment, user, role, group, permission, space or saved query named is not there, or is hidden from the caller. |
| 415 | `DATA_SHOULD_BE_UNIQUE` | 409 | A folder's `unique_fields` is taken, or a user's email (in any case) or phone is another account's in the same folder. The message names the field, as `@email:<value>`. |
| 401 | `NOT_ALLOWED` | 401 | The caller's permissions refuse the action, whether or not the record exists. Also an admin signing in from outside `ADMIN_IP_ALLOWLIST`. |
| 204 | `CANNT_DELETE` | 400 | A non-empty folder without `force`, a record other records relate to, the management space, or a user who owns it. Also the delete, rename or move to another space of a schema that records name (the message names one of them to a caller who may read it), and the delete of a folder holding a schema that records outside it name. |
| 31 | `LOCKED_ENTRY` | 423 | Another user holds the entry's lock. |
| 30 | `LOCK_UNAVAILABLE` | 423 | The embeddings re-index worker is busy. |
| 217 | `NOT_SUPPORTED_TYPE` | 400 | A resource or query type the route does not take (a space, user, role, group or permission sent to a route that writes entries, say), or semantic search that is not configured. |
| 206 | `NOT_ALLOWED_LOCATION` | 400 | An anonymous write to a `space.schema` pair `ALLOWED_SUBMIT_MODELS` does not list. |
| 203 | `INVALID_SPACE_NAME` | 400 | A missing or malformed space name. |
| 205 | `ALREADY_EXIST_SPACE_NAME` | 409 | Creating a space that exists. |
| 213 | `MISSING_DESTINATION_OR_SHORTNAME` | 400 | A `move` without `dest_subpath` and `dest_shortname`. |
| 300 | `INVALID_TICKET_STATUS` | 400 | A transition the ticket's workflow does not allow from its current state or for the caller's roles, or a workflow that is missing or inactive (see [Tickets & Workflows](/tickets#failure-responses)). |
| 218 | `WORKFLOW_BODY_NOT_FOUND` | 400 | A transition on a ticket that names no workflow. |
| 210 | `PROTECTED_FIELD` | 400 | A sign-up or a profile update that sets a field its user may not set, the payload's schema included. |
| 409 | `CONFLICT` | 409 | An update, move or delete found the entry changed since it was read and authorized, an update or delete found the attachment changed, or the record is not at the `attributes.revision` the request names; or the folder whose rules a write is checked against changed; or a user account changed while the request ran. Nothing is written: read the record again and resend. In `/managed/request` it is the failed record's `error_code`. |
| 51 | `OBJECT_NOT_SAVED` | 400 | The database could not store an uploaded attachment. The server's log has the cause. |
| 430 | `SOMETHING_WRONG` | 400 / 500 | `400`: a `/managed/request` batch in which some records failed, or a check the server could not complete (uniqueness, the embedding provider). `500`: a server or database fault. |
| 120 | `JQ_TIMEOUT` | 400 / 503 | `400`: a `jq_filter` ran too long. `503`: every jq slot was busy. |
| 121 | `JQ_ERROR` | 400 / 503 | `400`: a `jq_filter` that is invalid or fails. `503`: no `jq` on the server. |
| 122 | `SQL_TIMEOUT` | 400 | A [SQL query over datasets](#sql-over-sqlite-datasets) ran past `DATA_ASSET_SQL_TIMEOUT_MS`, or was cancelled. |
| 123 | `SQL_BUSY` | 503 | `DATA_ASSET_SQL_MAX_CONCURRENT` SQL queries over datasets are running, or `DATA_ASSET_SQL_MAX_CONCURRENT_PER_USER` of the caller's. |
| 230 | `INVALID_ROUTE` | 404 / 405 / 400 | No such route, or a method the route does not take. `400`: SQL over datasets while `DATA_ASSET_SQL` is off. |
| 504 | `REQUEST_TIMEOUT` | 504 | The request ran past `REQUEST_TIMEOUT`. |

Sign-in and tokens:

| `code` | Name | HTTP | When |
|---|---|---|---|
| 10 | `INVALID_USERNAME_AND_PASS` | 401 | Unknown user, wrong password, or a soft-deleted account. Also a wrong code at a code sign-in that would register the address (`ENABLE_OTP_IMPLICIT_REGISTRATION`). |
| 11 | `USER_ISNT_VERIFIED` | 401 | A password sign-in by an email or phone that is not verified (a code sign-in verifies it instead). With `WEB_DEVICE_OTP` on, a password or provider sign-in to a web account with neither email nor phone verified. |
| 13 | `PASSWORD_NOT_VALIDATED` | 401 | A code sign-in with a wrong password, or an admin's code without the right one (the code is then not checked, so not spent). |
| 100 | `OTP_ISSUE` | 401 | A code sign-in naming no identifier or more than one, or a shortname while `OTP_SHORTNAME_CHANNELS=none`; an admin with no phone or email to send a code to. |
| 110 | `USER_ACCOUNT_LOCKED` | 401 | The account is deactivated, locked by failed attempts, or locked to another device (`locked_to_device`). |
| 207 | `EMAIL_OR_MSISDN_REQUIRED` | 400 | `/user/otp-request` or `/user/verify-contact` naming no address, or `/user/otp-request` naming a shortname while `OTP_SHORTNAME_CHANNELS=none`. |
| 107 | `INVALID_STANDALONE_DATA` | 400 | The same two routes naming more than one identifier. |
| 115 | `OTP_NEEDED` | 401 | The sign-in needs a second step: an admin's right password (the code is sent), a `mobile` account on a device it does not trust yet (its first included), a web account outside its trusted browser under `WEB_DEVICE_OTP`, or an admin through a social provider. For an account with a security key or an authenticator app, its right password, and `error.info` carries the step (see [Security Keys and Passkeys](#security-keys-and-passkeys)). |
| 116 | `SECOND_FACTOR_REQUIRED` | 401 | An account with a security key or an authenticator app came in a way that cannot carry it: a right code at a code sign-in, or Google, Facebook or Apple. Also an admin without a key under `ADMIN_PASSKEY_REQUIRED`, once its password and code check out; `error.info` then carries the challenge for a new key. |
| 117 | `SECOND_FACTOR_INVALID` | 401 / 400 | A key's answer, an authenticator app's code or a recovery code that is refused, or a challenge that has expired or was used. `400` when it is the proof a change to the account's keys or app carries. |
| 307 | `OTP_INVALID` | 401 / 400 | A wrong or spent code, one a newer code has replaced, or one out of guesses. `400` outside `/user/login`. |
| 308 | `OTP_EXPIRED` | 401 / 400 | The code issued, sent after it expired. `400` outside `/user/login`. |
| 50 | `SESSION` | 401 | `/user/create` refused: registration is off, a field is missing or invalid, or the code is wrong. |
| 47 | `INVALID_TOKEN` | 401 | A token that fails to verify, or whose session has ended, whose account is inactive, or (an admin's) used from outside `ADMIN_IP_ALLOWLIST`. |
| 48 | `EXPIRED_TOKEN` | 401 | A token past its `exp`. |
| 49 | `NOT_AUTHENTICATED` | 401 | No token on a route that needs one. |
| 17 | `INVALID_PASSWORD_RULES` | 400 | A new password that fails the password rule. |
| 102 | `PASSWORD_RESET_ERROR` | 403 | A `/user/profile` password change without `old_password`, or a first password set there. |
| 19 | `UNMATCHED_DATA` | 401 | A wrong current password at `/user/profile` or `/user/verify-contact`. |
| 503 | `PASSWORD_HASHING_BUSY` | 503 | The password-hashing budget stayed full past `PASSWORD_HASH_QUEUE_TIMEOUT_SECONDS`; retry after `Retry-After`. |

`OTP_EXPIRED` (308) answers only the code that was issued, sent after it expired: at a code sign-in on `/user/login` (one that registers under `ENABLE_OTP_IMPLICIT_REGISTRATION` included), at `/user/password-reset-confirm` and `/user/create`, and at `/user/verify-contact` for its `code` and its `current_code`. Every other failed code keeps its own answer, so the reply tells nothing to someone who does not hold the code: `OTP_INVALID`, or `INVALID_USERNAME_AND_PASS` at a sign-in that would register, `SESSION` at `/user/create`, and `USER_ACCOUNT_LOCKED` at a sign-in on an account that failed attempts have locked. A wrong code sent while an expired one is outstanding is a wrong code. An expired code is never redeemed, and counts as a failed attempt wherever a wrong code does. Each code takes `MAX_OTP_VERIFY_ATTEMPTS` guesses (5), whether or not it has expired; past them it answers as a wrong code, the right one included.

`error.type` is one of `auth` (sign-in and accounts), `jwtauth` (tokens), `request` (bad input, the most common), `db` (storage conflicts and missing rows), `create` (registration), `exception` (an unhandled error), `server` (the request deadline or the hashing budget), `restriction` (a protected profile field), `internal`, `media`, `attachment`, `qr`, `channel_auth` (`ENABLE_CHANNEL_AUTH` refused the request), and `OTP` (a code request that names no address, or more than one).

## User Management `/user`

GET `/user/check-existing`

Checks if a user with specific fields already exists. Open without a session, unless `ALLOW_ANONYMOUS_CHECK_EXISTING=false` asks for one (`NOT_AUTHENTICATED`), and rate-limited per address. Answers `attributes.unique`, and when something is taken, `attributes.field` names the first one found. A `shortname` that the username rule refuses (see `/user/create`) answers `unique: false` with `field: "shortname"` and a `message`, the rule's `username_hint` when one is set, so a sign-up form can say so before a code is sent. So does a name of the reserved `__name__` form, which `/user/create` refuses.

**Query Params:** `shortname`, `msisdn`, `email` (all optional)

```
GET /user/check-existing?shortname=jane&email=new@example.com
// -> attributes: { "unique": false, "field": "shortname" }

GET /user/check-existing?shortname=new_name
// -> attributes: { "unique": true }
```

POST `/user/create`

Registers a new user and signs them in: the answer carries an `access_token` and sets the `auth_token` cookie. Self-registration is off unless `IS_REGISTRABLE=true`, and takes only the channels in `REGISTRATION_ENABLED_CHANNELS`. The server ignores roles, groups and tags in the body (`USER_CREATE_DEFAULT_ROLE` / `USER_CREATE_DEFAULT_GROUP` apply instead, and only an admin tags an account); the sign-up still succeeds. The account's payload gets `USER_PAYLOAD_SCHEMA` when it is set, and a payload that names any other schema is refused with `PROTECTED_FIELD` (see [User Profile Protection](/access-control#6-user-profile-protection)). Each address is proved by a code (`IS_OTP_FOR_CREATE_REQUIRED`, which the server does not start without while registration is open): first request one with `/user/otp-request` and `purpose: "register"`, and send it as `email_otp` (or `msisdn_otp`); a wrong code answers `SESSION` (50), and the issued one sent after it expired `OTP_EXPIRED` (308). A password must meet the password rule (see [Access Control](/access-control)).

- **Username.** A top-level `shortname` is the username the registrant chooses. Without one, or with `"auto"`, the server makes an 8-character one. A chosen name must be free and meet the shortname rule (letters, digits and `_`, up to 64 characters) and, when the regex file (`REGEX_CONFIG_PATH`) sets one, its `username` rule, which can only narrow it. A name the rule refuses answers `SESSION`, with the file's `username_hint` as the message when it sets one, a name of the reserved `__name__` form `SESSION` too, and a taken one `SHORTNAME_ALREADY_EXIST` (HTTP `409`, "This username is taken"), both before the code is spent. An admin's create through `/managed/request` is held to the same rule (`INVALID_DATA`); a name the server makes is not.
- **Email domain.** With `REGISTRATION_EMAIL_DOMAINS` set, the email must be at one of those domains, subdomains not included; any other answers `SESSION` with the list (see [Email Domains and Contact-Only Emails](#email-domains-and-contact-only-emails)).

```json
{
  "shortname": "jdoe",
  "attributes": {
    "email": "jdoe@example.com",
    "email_otp": "482913",
    "password": "StrongPassword123!",
    "displayname": { "en": "John Doe" }
  }
}
```

POST `/user/login`

Authenticates a user and returns a token. The identifier is one of `shortname`, `email` or `msisdn`. A password sign-in by email or phone needs that address verified; a code sign-in does not, and marks the address its code went to verified. With a password, `email` may also be the account's hosted `mailbox`, which needs no verification; a one-time code never signs in by mailbox. The answer's record carries `access_token`, `type`, `roles` and `groups`, `displayname` when the account has one, and `"created": true` when this sign-in created the account (`ENABLE_OTP_IMPLICIT_REGISTRATION`, while registration is open for the channel and, under `REGISTRATION_EMAIL_DOMAINS`, for the email's domain). The server also sets the `auth_token` cookie. A refused sign-in answers HTTP `401`.

```json
{
  "shortname": "jdoe",
  "password": "StrongPassword123!"
}
```

The answer:

```json
{
  "status": "success",
  "records": [
    {
      "resource_type": "user",
      "shortname": "jdoe",
      "subpath": "users",
      "attributes": {
        "access_token": "<token>",
        "type": "web",
        "roles": ["editor"],
        "groups": ["sales"],
        "displayname": { "en": "John Doe" }
      }
    }
  ]
}
```

Or via OTP (requested with `purpose: "login"`):

```json
{
  "msisdn": "1234567890",
  "otp": "482913"
}
```

A `mobile` account sends its device's `device_id` on every sign-in, by password, code or provider. On any account, a body without `device_id` may carry it in an `X-DeviceId` header instead; the body's wins when both are sent. One that sends none is refused with `INVALID_DATA` (402): after the password checks out, and on a sign-in by code before the code is checked, so the code is not spent. A password or provider sign-in from a device other than the trusted one, or while none is trusted (the account's very first sign-in included), answers `OTP_NEEDED` (115); the sign-in by code with the same `device_id` then trusts that device. With `WEB_DEVICE_OTP` on, a `web` account's trusted device is its browser, named by the `dmart_device` cookie rather than a `device_id` (see [Trusted Browser](/access-control#trusted-browser-web_device_otp)). An account with `locked_to_device` set signs in, by password or code, only from its stored device, and is refused elsewhere with `USER_ACCOUNT_LOCKED` (110); see [Access Control](/access-control#account-types). Mobile clients may also send a `firebase_token` for the session. It is cleared from the user's other sessions, and with a `device_id` so are that device's older tokens, so a device gets each push once.

Accounts of type `admin` sign in with their password **and** a one-time code. The password alone, once it checks out, sends the code and answers `OTP_NEEDED` (115); the sign-in then completes with `password` and `otp` sent together. The password is checked first: without the right one the answer is `PASSWORD_NOT_VALIDATED` (13) and the code is not checked, so whoever knows only the username cannot spend it on guesses. For a shortname the code goes to the account's verified phone, else its verified email, else its phone, else its email, whatever `OTP_SHORTNAME_CHANNELS` says. `/user/otp-request` sends an admin no login code. Wrong passwords and codes count toward the account lockout (see [Access Control](/access-control#lockout)). An account that failed attempts have locked still signs in with a right code; a wrong one answers `USER_ACCOUNT_LOCKED` (110), and the issued code sent after it expired `OTP_EXPIRED` (308).

An account with a security key or an authenticator app signs in with its password and that. The right password answers `OTP_NEEDED` (115) with the step in `error.info`, and the sign-in completes with the password and the key's answer (`webauthn`), the app's code (`totp`) or a recovery code (`recovery_code`). It takes the place of an admin's code, which is then not sent, and of the code a `mobile` account's new device or a web account's new browser would be asked for. See [Security Keys and Passkeys](#security-keys-and-passkeys) and [Authenticator Apps](#authenticator-apps).

The access token's header is `{"alg":"RS256","typ":"at+jwt","kid":…}`, naming the node's key. Its claims are `sub` (the shortname), `iss` (`JWT_ISSUER`), `aud` (`JWT_AUDIENCE`), `iat`, `exp`, `token_use` (`access`), `jti`, `roles`, `data` (`shortname`, `type`) and `expires`. `/user/login` issues no refresh token.

GET `/user/profile`

Retrieves the profile of the currently logged-in user: contact details, `type`, `roles`, `groups` and `payload`. It carries no attachments: an account's avatar is a `media` attachment under `personal/people/<shortname>/protected/avatar`, which clients read with an `attachments` query there. The profile's `attributes.permissions` is deprecated; read the map from `/user/permissions`, whose keys it shares.

Shortened: `attributes` also carries `permissions`, as `/user/permissions` answers them.

```json
{
  "status": "success",
  "records": [
    {
      "resource_type": "user",
      "shortname": "jane",
      "subpath": "users",
      "attributes": {
        "type": "web",
        "email": "jane@example.com",
        "is_email_verified": false,
        "is_msisdn_verified": false,
        "force_password_change": false,
        "displayname": { "en": "Jane" },
        "language": "english",
        "roles": ["clerk"]
      }
    }
  ]
}
```

GET `/user/permissions`

Returns the caller's permission map as `attributes.permissions`, keyed `space:subpath:resource_type`, with `allowed_actions`, `conditions`, `restricted_fields`, `allowed_fields_values` and `filter_fields_values` for each key. A grant that names no resource types covers them all, and is keyed with `*` as its resource type (`data:news:*`). It includes the grants of the implicit `logged_in` role. It follows the limits of [the management space](/access-control#the-management-space), as every check does: a key there is what the server allows the account, a grant on its own record and the core schemas it reads included. A row filter comes back with the caller's own names in place of `__current_user__` and `__current_user__owner__`. A grant whose filter names one that does not resolve for the caller (`__current_user__owner__` for an account no one created, say) is left out, and so is a space whose subpaths list is empty. The answer carries an `ETag` and `Cache-Control: private, no-cache`, so a client that sends `If-None-Match` gets `304` with no body while the map is unchanged.

```json
{
  "status": "success",
  "attributes": {
    "permissions": {
      "shop:orders:content": {
        "allowed_actions": ["view", "query", "create", "update"],
        "conditions": ["is_active"]
      }
    }
  }
}
```

POST `/user/profile`

Updates the profile of the currently logged-in user: `displayname`, `description`, `language` and `payload`. `displayname` and `description` merge language by language, and `null` leaves them as they are. A `language` DMART does not know is refused (`INVALID_DATA`). A new `password` needs the current one in `old_password`, also under `force_password_change`: without it the answer is `PASSWORD_RESET_ERROR` (HTTP `403`), and a wrong one answers `UNMATCHED_DATA` (HTTP `401`) and counts toward the lockout. An account with no password cannot set one here (`PASSWORD_RESET_ERROR` too); it gets its first one through a password reset. Email and phone change only through `/user/verify-contact`, the device only by signing in from it, and payload fields listed in `USER_PROFILE_PAYLOAD_PROTECTED_FIELDS`, or left out of `USER_PROFILE_PAYLOAD_EDITABLE_FIELDS` when that is set, not at all. The payload keeps the record's `schema_shortname` and `content_type`: a request that changes or clears either is refused with `PROTECTED_FIELD`, and a record with none may take only `USER_PAYLOAD_SCHEMA`. The `payload` is checked against its schema only when the update changes it, so a request that sends none, or sends the stored one back, is not refused because the schema has since tightened; a user update through `/managed/request` is checked the same way.

```
// change a name and the language
{ "resource_type": "user", "subpath": "/users", "shortname": "jane",
  "attributes": { "displayname": { "en": "Jane D." }, "language": "english" } }

// change the password
{ "resource_type": "user", "subpath": "/users", "shortname": "jane",
  "attributes": { "old_password": "<current>", "password": "<new>" } }

// -> attributes: { "shortname": "jane" }
```

POST `/user/logout`

Ends the session of the token the request carries (the header's and the cookie's) and clears the `auth_token` cookie.

POST `/user/delete`

Deletes the current user's account as `USER_DELETION_MODE` says (`soft` by default; see [Settings](/settings)). Under `hard` it deletes only the entries and attachments the account owns that a delete request from it could delete, and removes the account when nothing it owns is left. When records stay, the account is soft-deleted instead, and the answer carries `attributes.soft_deleted: true`, `attributes.records_kept` (how many stayed) and a `message`. A user who owns the management space cannot be hard-deleted (`CANNT_DELETE`). The body may carry the current `password`: a wrong one answers `INVALID_USERNAME_AND_PASS` (10) and counts toward the lockout, and a locked account is refused (`USER_ACCOUNT_LOCKED`). With `REQUIRE_STEP_UP_FOR_SELF_DELETE=true`, an account that has a password must send it (`MISSING_DATA`). The delete clears the `auth_token` cookie. See [Deleting a user](/entity-lifecycle#deleting-a-user).

```
{ "password": "<current>" }
// -> { "status": "success" }
```

POST `/user/otp-request`

Sends a one-time code. Body: one of `email`, `msisdn` or `shortname`, and a `purpose`: `login`, `reset`, `register` (for `/user/create`) or `verify-contact` (signed in only). A code works only for the purpose it was issued for. A code asked for by shortname goes to the account's first verified contact among the channels `OTP_SHORTNAME_CHANNELS` lists, else its first contact among them: by default its verified phone, else its verified email, else its phone, else its email. With `OTP_SHORTNAME_CHANNELS=none` a shortname is refused with `EMAIL_OR_MSISDN_REQUIRED` (207), and the caller names the phone or email. A `reset` may also name the account by its hosted mailbox in `email`; that code goes where a shortname's goes (in the default order under `none`), never to the mailbox, and `/user/password-reset-confirm` takes the same mailbox. Every well-formed request answers `200`, whether or not a code went out, so the answer says nothing about which addresses have accounts; a resend within `ALLOW_OTP_RESEND_AFTER`, or past `MAX_OTP_REQUESTS_PER_DAY`, sends nothing. The one exception turns on the address alone: a `register` code, or a `verify-contact` code for a new address, to an email outside `REGISTRATION_EMAIL_DOMAINS` answers `INVALID_DATA` with the allowed domains. An admin gets a `reset` code only while a global admin, or the admin that created the account, has set `force_password_change` on it; otherwise its own phone or email gets a notice saying so, and to ask one of them. It gets one only from inside `ADMIN_IP_ALLOWLIST`, too: from elsewhere the request sends nothing, and `/user/password-reset-confirm` answers `OTP_INVALID`.

POST `/user/password-reset-confirm`

Sets a new password with a `reset` code. Body: the same identifier, `otp` and `password`, which must meet the password rule. A shortname while `OTP_SHORTNAME_CHANNELS=none` answers `MISSING_DATA`. The reset marks the address the code went to verified. A right code works on an account that failed attempts have locked, and clears its count. A wrong code answers `OTP_INVALID` and counts toward the lockout; the issued code sent after it expired answers `OTP_EXPIRED`, and counts too. With `LOGOUT_ON_PWD_CHANGE` (on by default) the reset ends the account's sessions.

Both steps of a forgotten password:

```
POST /user/otp-request
{ "email": "jane@example.com", "purpose": "reset" }
// -> { "status": "success" }, whether or not a code went out

POST /user/password-reset-confirm
{ "email": "jane@example.com", "otp": "<code>", "password": "<new>" }
// -> { "status": "success" }
// a wrong code -> HTTP 400, error: { "type": "auth", "code": 307, "message": "code mismatch or expired" }
```

POST `/user/verify-contact`

Signed in: proves the caller controls an email or phone with a `verify-contact` code, and makes it theirs, verified. Body: `code` and `email` or `msisdn`. Confirming the address already on the account needs nothing more. Changing to a new one also needs the current `password` (a wrong one counts toward the lockout), or, on an account without a password, `current_code`: a `verify-contact` code sent to the phone or email the account already has. A wrong `code` or `current_code` answers `OTP_INVALID`, and the issued one sent after it expired `OTP_EXPIRED`. A new email outside `REGISTRATION_EMAIL_DOMAINS` is refused with `INVALID_DATA` before any code is spent.

```
{ "email": "jane@example.com", "code": "<code>" }
```

POST `/user/validate_password`

Checks if the provided password is correct for the current user, answering `attributes.valid`. A wrong one counts toward the lockout.

```
{ "password": "<current>" }
// -> attributes: { "valid": true }
```

### Email Domains and Contact-Only Emails

Two settings narrow what an email does on a user's own account (see [Settings](/settings#registration-otp--profiles)).

- **`REGISTRATION_EMAIL_DOMAINS`** (`a.com,b.org`) takes a user's own email only at those domains, subdomains not included: at `/user/create` (`SESSION`, naming the domains), at a sign-in by code that would create the account (refused as an unknown account is, and `/user/otp-request` sends no `login` code for it), and when `/user/verify-contact` changes it (`INVALID_DATA`). An email an account already has keeps working everywhere, and an admin creating or editing users is not limited. Empty allows any domain.
- **`EMAIL_CONTACT_ONLY_ROLES`** makes the email only for contact on an account that is not an admin, holds a listed role, has a phone and has no password. No sign-in or reset code goes to that email: a request naming it answers `200` and sends nothing, and one by shortname goes to the phone. No social sign-in links through it. `/user/verify-contact` adds or changes it with the new address's code alone, and a code sent to it never proves a change of the phone.

### Social Login

GET `/user/google/login`, GET `/user/facebook/login`

Start a web sign-in with the provider: they set an `oauth_state` cookie (10 minutes) and redirect to the provider with a matching `state`. `GOOGLE_OAUTH_CALLBACK` / `FACEBOOK_OAUTH_CALLBACK` must be the absolute URL of `/user/google/callback` / `/user/facebook/callback`, registered with the provider as a redirect URI; without it, `/login` answers with an error that names the missing setting.

GET `/user/google/callback`, GET `/user/facebook/callback`

Google and Facebook OAuth callbacks. A web sign-in must start at `/login`: a callback with a missing or mismatched `state` is refused. A sign-in sets the `auth_token` cookie and answers with the sign-in record (`access_token`, `type`, `roles`).

GET `/user/apple/login`

Starts a web sign-in with Apple: it sets an `apple_oauth_state` cookie (10 minutes) and redirects to Apple, which posts back to `APP_URL`'s `/user/apple/callback`. It needs `APPLE_OAUTH_CALLBACK` set.

POST `/user/apple/callback`

Apple OAuth callback (Apple posts the form, and only Apple's origin is accepted). Takes a `code`, which DMART exchanges with Apple, or an `id_token`, each used once. A `state` that does not match the cookie is refused, so a web sign-in starts at `/user/apple/login`. A sign-in sets the `auth_token` cookie and redirects to `APPLE_OAUTH_CALLBACK`, with no token in the URL.

POST `/user/google/mobile-login`, `/user/facebook/mobile-login`, `/user/apple/mobile-login`

Sign in from a mobile app with a token the app got from the provider. Body: `token` (the ID token for Google and Apple, the access token for Facebook) and `device_id`, which a `mobile` account must send, in the body or an `X-DeviceId` header, as on `/user/login`.

```json
{ "token": "<token from the provider>", "device_id": "<device id>" }
```

The answer is the sign-in record, as on `/user/login`. An ID token must be three base64url segments of at most 8,192 characters in all, and a Facebook token at most 8,192 characters with no space or control character. Anything else is refused, without a call to the provider, as any invalid token is, with `401`:

```json
{
  "status": "failed",
  "error": { "type": "auth", "code": 402, "message": "invalid google id token" }
}
```

A provider sign-in only finds an existing account, by the provider's id or a verified email. An account that has a password is found by email only once its own email is verified, and a provider's new email replaces the stored one only inside `REGISTRATION_EMAIL_DOMAINS` when that is set. It never creates one, and answers `401` when none matches. Accounts of type `admin` cannot sign in this way, nor can an account with a security key or an authenticator app (`SECOND_FACTOR_REQUIRED`, 116).

### Security Keys and Passkeys

A security key (a YubiKey, say) or a passkey (kept on a phone or a laptop) is an account's second factor, with its password. The browser signs for the site it shows, so a look-alike site's page gets nothing it can use. Nothing changes for an account until it adds one, on cxb's or catalog's profile page or through the routes below.

- **Who may add one.** Any account but a bot; with `PASSKEYS_FOR=admins`, only accounts of type `admin` (see [Settings](/settings#security-keys-and-authenticator-apps)).
- **Where.** Only on a domain name over HTTPS, or `http://localhost`. A key belongs to the host of `APP_URL`, and on the OpenID Connect and MCP sign-in pages to the host of `OIDC_ISSUER`, unless `WEBAUTHN_RP_ID` names a parent domain the two share. Without such an address, adding a key answers `NOT_ALLOWED`.
- **Kinds.** ES256 keys (YubiKeys and most passkeys) and RS256 keys (Windows Hello). Every use asks for the key's PIN or a fingerprint.
- **How many.** At most 20 keys to an account, all domains together. Past that, `register-options` answers `NOT_ALLOWED` and `register` answers `SECOND_FACTOR_INVALID`.

**Signing in** takes two requests to `/user/login`:

1. **The password.** Once it checks out, an account with a key answers `OTP_NEEDED` (115) with `{"factors": ["passkey", "recovery"], "webauthn": {"challenge_id", "options"}}` in `error.info[0]`. `options` are for the browser's `navigator.credentials.get`. They list each of the account's keys with the transports it reported when it was added, and their `hints` name the kinds of key the account has, the most recently used one's kind first: `security-key` (USB, NFC, Bluetooth or a smart card), `client-device` (kept on the device) or `hybrid` (a phone, over a QR code). Without them Chrome offers only its password manager's passkey, and a USB key cannot be picked. An account whose keys all belong to another domain gets `"factors": ["recovery"]` alone.
2. **The password and the key's answer.** The password again, with `webauthn: {"challenge_id", "credential"}`, where `credential` is the browser's `PublicKeyCredential` as JSON with base64url fields; or with `recovery_code`.

A sign-in or proof challenge lasts two minutes and is spent once, answered or not, whichever server takes it. A refused answer, or an expired or spent challenge, is `SECOND_FACTOR_INVALID` (117), and the sign-in starts again from the password. The key takes the place of an admin's one-time code, which is then not sent, and of the code a `mobile` account's new device or a web account's new browser would be asked for.

Once an account has a key or an authenticator app, nothing weaker signs it in:

| Way in | For an account with a key or app |
|---|---|
| `/user/login` with a code | `SECOND_FACTOR_REQUIRED` (116), told only when the code was right |
| Google, Facebook, Apple | `SECOND_FACTOR_REQUIRED` (116) |
| The OpenID Connect and MCP sign-in pages | A second page after the password, asking for the key, the app's code or a recovery code |
| A password reset by code | Works: it changes the password, and signing in still needs the key or app |
| An LDAP bind | Works with the password, as before. Refused for an admin, an account holding a global admin's grant, one with `force_password_change` set, and one locked to a device |

On the sign-in pages, the second page carries the username and a challenge the password step issued once the password checked out, never the password itself. It runs one script that DMART serves, with no inline code.

**Managing keys.** Every change carries proof, so a stolen session alone cannot add a factor of its own:

- the account's `password`, which counts toward the [lockout](/access-control#lockout) as a sign-in's does;
- once it has a key here, that key's answer to a `proof` challenge, as `webauthn`;
- with an authenticator app and no key here, a code from the app, as `totp`; a wrong one counts as a failed sign-in.

An account that signs in with its [key alone](#key-only-sign-in) proves a change with the key's answer alone. A key of another domain is never asked for, so an account whose keys are all of another domain proves a change with its password, and its app's code when it has one; `proof_key` says which.

**A second key** takes two prompts on the profile pages: the key the account has confirms, then the page waits for Continue, so the keys can be swapped before the new one is made. A prompt that is cancelled or times out opens again with Continue. The new key's options last five minutes, and with less than a minute of them left, the page asks to start again.

| Route | What it does |
|---|---|
| GET `/user/passkeys` | The account's keys (`id`, `name`, `domain`, `created_at`, `last_used_at`), whether a change's proof takes a key's answer (`proof_key`: the account has a key of this domain), `recovery_codes_left`, whether it may add a key (`may_add`) or an app (`totp_may_add`), whether it has an app (`totp`, `totp_added_at`), and `key_only`. |
| POST `/user/passkeys/proof-options` | A `proof` challenge for the account's keys here: `challenge_id` and `options`. |
| POST `/user/passkeys/register-options` | Body: the proof. `challenge_id` and `options` for `navigator.credentials.create`, for five minutes. `?kind=security-key` asks the browser for a security key, and `?kind=passkey` for one kept on this device or on a phone; with no `kind` the browser chooses, and Chrome saves to its password manager. |
| POST `/user/passkeys/register` | Body: `webauthn` and a `name` (up to 60 characters; "Security key" when left out). Adds the key. The account's first second factor, key or app, comes with ten new recovery codes, shown this once; a first key added beside an app keeps the app's codes. |
| POST `/user/passkeys/rename` | Body: `id` and a `name` of 1 to 60 characters. |
| POST `/user/passkeys/remove` | Body: `id` and the proof. Removing the account's last key ends its sessions and turns key-only sign-in off, and with no app left, its recovery codes go too. While `ADMIN_PASSKEY_REQUIRED` is on, an admin keeps its last key. |
| POST `/user/passkeys/recovery-codes` | Body: the proof. Ten new recovery codes, shown once; the old ones stop working. Only for an account with a key or an app. |
| POST `/user/passkeys/key-only` | Body: `enabled` and the proof. [Key-only sign-in](#key-only-sign-in) on or off; on needs a key here. |
| POST `/user/passkeys/reset` | Body: `shortname`, plus the admin's own proof (as for its own keys) when it has a key or an app, when it sends one, or under `REQUIRE_STEP_UP_FOR_PASSKEY_RESET=true`. A global admin removes another account's keys, app, key-only sign-in and recovery codes, takes `servers` off its SSH keys, and ends its sessions; never its own. The reset goes on that account's [history](/access-control#an-accounts-history), by the admin. The answer says how many keys it `removed`, whether the app went (`totp_removed`) and how many recovery codes went (`recovery_codes_removed`). |

**Recovery codes** are ten letters and digits each, shown as `XXXXX-XXXXX`; case and dashes do not matter. Each signs in once, with the password, and the server logs it. An account that loses every key signs in with one, or a global admin resets its keys (above), or whoever runs the server does with [`dmart second-factor reset`](/cli#25-second-factor-reset).

**`ADMIN_PASSKEY_REQUIRED`.** With it on (see [Settings](/settings#security-keys-and-authenticator-apps)), an admin without a key still passes its password and its code or app, but gets no session. The answer is `SECOND_FACTOR_REQUIRED` (116) with `{"factors": ["passkey_setup"], "webauthn": {"challenge_id", "options"}}` in `error.info[0]`: creation options for a new key, for five minutes. `POST /user/passkeys/setup` with `shortname`, `webauthn` and an optional `name` adds the key and signs the admin in, with ten recovery codes in the sign-in record's `recovery_codes`, or none for an admin with an app, which keeps the app's. From then on the key is its second factor.

### Key-Only Sign-In

An account with a key may sign in with the key alone: its name, then the key with its PIN, and no password. A key that checks a PIN is two factors already, something you have and something you know. It is off by default, and each account turns it on for itself, on cxb's profile page or with `POST /user/passkeys/key-only`. The password and key keep working either way.

1. `POST /user/passkeys/login-options` with `shortname`, `email` or `msisdn`, and no session: `challenge_id` and `options` for `navigator.credentials.get`.
2. `POST /user/login` with the same name and `webauthn`, and no password.

Every name gets a challenge in step 1. A name that does not sign in this way, an account or not, gets a decoy: one 64-byte credential id, the same for that name every time. An account that does gets its own keys' ids, so one with several keys, or with an id of another length, can be told from a decoy. Asking can show that such a name uses key-only sign-in, though nothing signs it in without the key. This challenge names no transports and no `hints`, which a decoy would not have. Until the key's answer checks out, every refusal is `SECOND_FACTOR_INVALID` (117), for a wrong answer and for a name that does not sign in this way alike. The account's state, deactivated or deleted, is judged only after it, as a password sign-in judges it after the password.

- **A wrong-password lock does not stop it,** as it does not stop a right one-time code: the lock stops guessing, and a key's answer is not a guess.
- **Admins may use it,** from inside `ADMIN_IP_ALLOWLIST`.
- **The sign-in pages** (OpenID Connect and MCP) offer "Sign in with a security key": the name, then the key.
- **Removing the account's last key** turns it off.

### Authenticator Apps

An account with no key may use an app on its phone (Google Authenticator, Aegis, 1Password and the like) as its second factor instead: a six-digit code that changes every 30 seconds (RFC 6238: SHA-1, 6 digits, 30 seconds, and one step either side for a clock that drifts). An app's code can be phished where a key's answer cannot, so an account with a key signs in with the key, and its app is not asked. `TOTP_FOR` says who may add one (see [Settings](/settings#security-keys-and-authenticator-apps)).

| Route | What it does |
|---|---|
| POST `/user/totp/begin` | Body: the proof (as for [keys](#security-keys-and-passkeys)). `setup_id`, `secret` and `uri`: `uri` is the `otpauth://` URI to show as a QR code, and `secret` the base32 key to type in by hand. The setup stays open ten minutes, and an app the account already has keeps working until the new one is confirmed. |
| POST `/user/totp/confirm` | Body: `setup_id` and `code`, a code from the app. A mistyped one leaves the setup open for another try. An account that had no key or app comes away with ten recovery codes, shown once. |
| POST `/user/totp/remove` | Body: the proof. Ends the account's sessions, this one too. With no key left either, its recovery codes go, and its SSH keys stop opening servers. |

Signing in, the right password answers `OTP_NEEDED` (115) with `{"factors": ["totp", "recovery"]}` in `error.info[0]`, and `/user/login` with the password and `totp` (or `recovery_code`) signs in. Each code signs in once, whichever server takes it, and a wrong one counts toward the lockout as a wrong password does. An admin's app takes the place of its one-time code, as a key does. The app lists the account under the host of `APP_URL`.

The apps' secrets are stored sealed under the key in `KEYS_DIR/totp-key`, outside the database, so a copy of the database opens none of them. Every server of a deployment needs the same file (see [Settings](/settings#security-keys-and-authenticator-apps)).

### Keys in Mobile Apps

A phone offers an app the keys of a domain only when the domain names the app. With the apps listed in `WEBAUTHN_ANDROID_APPS` and `WEBAUTHN_IOS_APPS` (see [Settings](/settings#security-keys-and-authenticator-apps)), DMART serves:

GET `/.well-known/assetlinks.json`

For Android: each app's package and signing-certificate fingerprint, with the relation `delegate_permission/common.get_login_creds`, and `delegate_permission/common.handle_all_urls` too under `WEBAUTHN_ANDROID_HANDLE_ALL_URLS=true`.

GET `/.well-known/apple-app-site-association`

For iOS: the apps under `webcredentials`.

Each answers `404` while no app is listed. The phone reads them from `https://<the key's domain>/.well-known/`, so a proxy in front of DMART must pass that path through, and with `WEBAUTHN_RP_ID` set to a parent domain, that domain has to serve them. The app then signs in as cxb does: the challenge from `/user/login` (or `/user/passkeys/login-options`), the platform's passkey API (Credential Manager on Android, AuthenticationServices on iOS), and the answer back to `/user/login`. An Android app's answer names its signing key as its origin, which DMART accepts for the apps listed.

### SSH Keys

A user keeps their SSH public keys in DMART, for git and for servers, which read them over [LDAP](/settings#ssh-keys-for-git-and-servers). They sign nobody in to DMART. The owner manages them on cxb's or catalog's profile page, or through the routes below.

- **A key** is one line as a `.pub` file holds it: `ssh-ed25519`, `ecdsa-sha2-nistp256`, `-nistp384` or `-nistp521`, `sk-ssh-ed25519@openssh.com`, `sk-ecdsa-sha2-nistp256@openssh.com`, or `ssh-rsa` of 3072 to 16384 bits. A private key, options before the key, a certificate, more than one line, or a second key on the line is refused (`INVALID_DATA`). DMART keeps the type and the key alone as `key`, without the comment, with its `fingerprint` (`SHA256:…`, as `ssh-keygen -l` and sshd's log print it), a `name` (up to 60 characters; else the line's comment, else the key's type), its `uses` and `added_at`.
- **`uses`** is `git`, `servers` or both, and `git` alone when left out. A key for git opens no server, and the other way round.
- **At most 20** to an account, and **one account holds a key:** a key another account has is refused, and is free again once removed or its account deleted.
- **A key that opens servers takes a second factor.** An account with no security key here and no authenticator app cannot add one or turn `servers` on (`NOT_ALLOWED`), nor can an account named as a server's own (`root`, `postgres`, `dmart`, `ubuntu` and others). When the account's last key and app go, by removal or a reset, `servers` is taken off each key, and a key for servers alone is removed.
- **Bots and accounts with `force_password_change` set** cannot manage SSH keys (`NOT_ALLOWED`), and LDAP serves none of their keys.
- **Every change carries the proof** a key's change does ([above](#security-keys-and-passkeys)): the password, with the key's answer or the app's code once the account has one.

| Route | What it does |
|---|---|
| GET `/user/ssh-keys` | The account's keys (`ssh_public_keys`), the most it may hold (`max`), what a change's proof takes besides the password (`proof_key`, `proof_totp`), `key_only`, and whether it may have a key that opens servers (`may_open_servers`). |
| POST `/user/ssh-keys/add` | Body: `key`, an optional `name` and `uses`, and the proof. |
| POST `/user/ssh-keys/update` | Body: `fingerprint`, the `name` or `uses` to change, and the proof. |
| POST `/user/ssh-keys/remove` | Body: `fingerprint` and the proof. |

A user record lists its keys as `ssh_public_keys`; posted back in an update, they change nothing. A manager who may update the user removes keys with `"remove_ssh_keys": ["SHA256:…"]`, or `["all"]`, in its attributes through `/managed/request`, and adds none. An unknown fingerprint is `OBJECT_NOT_FOUND`, and nobody removes their own keys that way. Each change is on the account's [history](/access-control#an-accounts-history).

## Managed Content `/managed`

Endpoints for authenticated management of content and resources.

In a route that ends `{subpath}/{shortname}`, an entry at the root of a space is addressed by leaving the subpath out (`/managed/entry/content/data/my_entry`) or with `__root__` (`/managed/entry/content/data/__root__/my_entry`).

POST `/managed/request`

Performs batch operations (create, update, delete, etc.). A `shortname` of `auto` has the server pick one. Update and patch answer each record by its address and `uuid` alone, an entry's or attachment's with `attributes.revision`, the revision the write produced. The other request types return the records written, an entry's or attachment's with that `revision` too, and an [append](/entity-lifecycle#adding-to-a-jsonl-or-csv-attachment-append) each attachment with its `appended`, `length`, `checksum` and `revision`. Sent back as `attributes.revision`, that revision writes again over what the request wrote, with no read between. When any record fails, the others are still applied and the request answers `SOMETHING_WRONG` (430). Its `error.info[0]` lists the records that succeeded under the key `successful`, and those that failed under `failed`, each as its `record` (the shortname), `error_code` and `error` (the message). An entry update, move or delete, or an attachment update or delete, that finds the record changed since the request read and authorized it, or not at the `attributes.revision` the request names, fails with `CONFLICT` (409) and writes nothing; read it again and resend (see [Writing over what was read](/entity-lifecycle#writing-over-what-was-read-revision)).

A `payload` sent as a JSON string is read as the object it holds, before any check, so it is stored and judged like one; a string holding no object fails with `INVALID_DATA`. An update's `payload` on a user, role, group, permission or space is deep-merged into the stored one, as an entry's is (a `null` removes its key), and the result is checked against its schema before it is written.

A user record takes no `password`, on `create` or `update` (`INVALID_DATA`), and its `is_email_verified` and `is_msisdn_verified` are ignored: the user sets a password with a reset code (a bot's is set on the host with `dmart passwd`), and a code verifies an address (see [Managing User Accounts](/access-control#managing-user-accounts)).

```json
{
  "space_name": "data",
  "request_type": "create",
  "records": [
    {
      "resource_type": "content",
      "shortname": "new_item",
      "subpath": "/items",
      "attributes": {
        "displayname": {"en": "New Item"},
        "payload": {
          "content_type": "json",
          "body": {"key": "value"}
        }
      }
    }
  ]
}
```

A create answers each record with its `uuid`, its owner and its first `revision`, 0:

```json
{
  "status": "success",
  "records": [
    {
      "resource_type": "content",
      "shortname": "new_item",
      "subpath": "items",
      "uuid": "b2abf136-47b4-4eb7-a92d-6bb696913b9e",
      "attributes": {
        "displayname": { "en": "New Item" },
        "payload": { "content_type": "json", "body": { "key": "value" } },
        "owner_shortname": "jdoe",
        "revision": 0
      }
    }
  ]
}
```

An update or patch answers with the address, the `uuid` and the new `revision` only. When records fail, the request answers HTTP `400`, and `info` lists each one with its own `error_code`:

```json
{
  "status": "failed",
  "error": {
    "type": "request",
    "code": 430,
    "message": "Something went wrong",
    "info": [
      { "failed": [ { "record": "new_item", "error": "entry exists", "error_code": 400 } ] }
    ]
  }
}
```

**Delete with `force` / `dry_run`:** a `delete` request accepts two top-level flags. `force: true` cascade-deletes a non-empty folder (and all its contents); a plain delete of a non-empty folder is rejected. `dry_run: true` projects the full cascade and returns an affected-count report _without removing anything_.

```json
{
  "space_name": "data",
  "request_type": "delete",
  "force": true,
  "dry_run": true,
  "records": [
    { "resource_type": "folder", "shortname": "archive", "subpath": "/" }
  ]
}
// -> success envelope; each record's attributes carry a per-category
//    "report" of what WOULD be deleted, plus "dry_run": true (nothing removed).
```

POST `/managed/query`

Executes a query against the database.

```json
{
  "type": "search",
  "space_name": "data",
  "subpath": "/content",
  "limit": 5
}
```

The answer. Each record carries its `payload` without the `body`, unless the query sets `retrieve_json_payload`:

```json
{
  "status": "success",
  "records": [
    {
      "resource_type": "content",
      "shortname": "welcome",
      "subpath": "content",
      "uuid": "550e8400-e29b-41d4-a716-446655440000",
      "attributes": {
        "is_active": true,
        "displayname": { "en": "Welcome" },
        "created_at": "2026-07-06T10:00:00",
        "updated_at": "2026-07-08T14:30:00",
        "owner_shortname": "jdoe",
        "payload": { "content_type": "json", "checksum": "80cc22a8…" },
        "revision": 1,
        "space_name": "data"
      }
    }
  ],
  "attributes": { "total": 1, "returned": 1 }
}
```

Without a `search`, it lists the records under the subpath (and below it, unless `exact_subpath` is true).

`type: spaces`, with `space_name` `management` and `subpath` `/`, lists the spaces in which the caller holds an active grant with `view` or `query`, leaving out a space whose ACL denies the caller either. A grant to `create` alone lists no space, and neither does one that reaches nothing there: one with an empty subpaths list, with only subpaths naming `__current_user__` for the anonymous caller, or with a row filter that does not resolve for the caller.

POST `/managed/semantic-search`

Natural-language (vector) search — embeds the query and returns the top-N most similar entries by cosine distance over `entries.embedding`. Requires the pgvector extension _and_ a configured embedding provider (`EMBEDDING_API_URL`); when either is missing it returns a clean `400` failure envelope. Each hit is checked as a read of that entry, and only the hits the caller may read are returned and counted in `matched`; a `space_name` the caller cannot read returns no matches. `limit` is clamped to a max of 100. `query` is at most 8,000 characters, and an unknown entry in `resource_types` is refused with `INVALID_DATA`. At most 8 embeddings run at once, and 2 for one caller; past that the answer is `LOCK_UNAVAILABLE`, to retry shortly. Candidates are read nearest first, in at most three reads (three times the page, at least 100, then four times the last read) and 2,000 candidates in all, so a page can come back short when most of the nearest entries are hidden from the caller, and `matched` is a lower bound. A hit carries the entry's `displayname`, so a client can show it without reading the entry; its description and payload stay out.

**`"mode": "hybrid"`** also finds misspellings, parts of words and exact codes such as `8GB`, which a vector alone can miss. Besides the vector match, it runs the [plain-text search](/query-search#plain-text-search) of `/managed/query` as the caller, once for each typed word of three or more characters, or two with a digit, up to six words. Each side reads twice the `limit`, at least 20 and at most 100, and the rankings are merged by reciprocal rank fusion, so an entry found by both, or for more of the words, ranks higher. Each hit lists in `found_by` which side found it (`semantic`, `words`); one only the words found has no `similarity`. `matched` then counts the entries either side found. Hybrid needs `space_name` (`MISSING_DATA` without it). The default mode is `"vector"`, and any other value is refused with `INVALID_DATA`.

**`search`** keeps only the entries that meet `@field:value` selectors, written as in a listing's [`search`](/query-search): `"@payload.body.brand:Apple @payload.body.price:[100 500]"`. It holds both sides of a hybrid search. It takes no plain words, which go in `query`: a plain word, or a selector a listing would refuse, is refused with `INVALID_DATA` before the query is embedded. `@email` and `@msisdn` are allowed to the callers a listing allows them to.

**`facets`** names up to 10 fields to count, each a column a listing returns (`tags`, `resource_type`, `owner_shortname`) or a path into a JSON column (`@payload.body.brand`, `displayname.en`); the `@` is optional. `attributes.facets` then maps each field, without its `@`, to `[{"value": …, "count": n}]`: how many of the entries `matched` counts have that value, most frequent first, at most 50 values. Those are the nearest candidates the search read that the caller may read, or in hybrid mode every entry either side found, so the counts describe the neighbourhood of the query, not the whole space. An array counts each of its values once per entry; an object, a null, an empty string or a missing field counts nothing; a value keeps its JSON type. A field with nothing to count has an empty list, which the answer leaves out like any empty value. Any other field, or more than 10, is refused with `INVALID_DATA`. To narrow by a value, send it back in `search`.

An entry is embedded by its shortname, its displayname in every language it has (`en`, `ar` and `ku` first), its tags, its description in every language, and its JSON body, in that order. HTML in a displayname or description is reduced to its text. The embedding model reads only the start of that text, about 512 tokens, so the short fields come first.

```
// request
{
  "query": "how do refunds work",
  "space_name": "data",        // optional; required in hybrid mode
  "subpath": "/articles",       // optional prefix
  "resource_types": ["content"],// optional
  "limit": 10,                   // optional (default 10, max 100)
  "mode": "vector",              // optional: "vector" (default) or "hybrid"
  "search": "@payload.body.lang:en",  // optional: @field:value selectors
  "facets": ["@payload.body.topic", "tags"]  // optional: fields to count
}

// success -> each record's attributes carry space_name, similarity (0..1), uri, displayname
{
  "status": "success",
  "records": [
    {
      "resource_type": "content",
      "shortname": "refund_policy",
      "subpath": "/articles",
      "attributes": { "space_name": "data", "similarity": 0.83,
                      "uri": "dmart://data/articles/refund_policy",
                      "displayname": { "en": "Refund policy" } }
    }
  ],
  "attributes": { "returned": 1, "matched": 3,
                  "facets": { "payload.body.topic": [ { "value": "billing", "count": 2 },
                                                      { "value": "orders", "count": 1 } ],
                              "tags": [ { "value": "faq", "count": 3 } ] } }
}

// not configured
{ "status": "failed",
  "error": { "type": "request", "code": 217,
             "message": "semantic search not configured — set EMBEDDING_API_URL ..." } }
```

POST `/managed/reindex-embeddings`

Admin tool that (re)embeds entries into the pgvector column — used to backfill or rebuild the semantic-search index. Runs as a background job. Global admins only. It embeds what the `semantic_indexer` plugin embeds on a write: the spaces and entries its filters (`plugins/semantic_indexer/config.json`) match. Optional body: `space_name` (default: every space the filters cover), `subpath` (that subpath and below), `resource_types` and `schema_shortnames`, which narrow the filters and never widen them, `only_missing` (default `true`) and `max_per_space`. `{"space_name":"store","schema_shortnames":["product"]}` embeds that space's products and nothing else. An unknown key is refused with `INVALID_DATA`, which names the accepted ones, and so is a `space_name` outside the filters; while the plugin is not active, the answer is `NOT_SUPPORTED_TYPE`.

GET `/managed/reindex-embeddings/status`

Global admins only. Returns the live progress of the current or last re-index run.

POST `/managed/import`

Imports data from a ZIP file. Body: `multipart/form-data` with `zip_file`, or the ZIP itself as the body. Global admins only. It is not cut off at `REQUEST_TIMEOUT`: it runs as long as the archive takes, and stops if the client hangs up. The answer counts what was inserted (`entries_inserted`, `users_inserted`, …), `skipped` and `failed_count`, and lists failed rows in `failed`, the first 1,000 (`failed_truncated: true` past that). Records whose `displayname` or `description` holds a key that is not a language code are imported as they are, and counted in `unknown_language_records`. A user of type `admin`, in the archive or already there, is imported only by a global admin whose own account is of type `admin`; for anyone else its row fails. Rows of a space the instance does not have, and the archive does not create, are refused and reported with `"kind": "space-missing"`. Rows that already exist are replaced from the archive, and every record keeps the owner the archive names. A user, role, group or permission it replaces gets a history row of what changed, by the caller. The server's own `dmart import` command instead skips existing rows unless given `-r` (see [CLI](/cli)).

```bash
curl -X POST "$DMART/managed/import" -H "Authorization: Bearer $TOKEN" -F "zip_file=@shop.zip"
```

```json
{
  "status": "success",
  "attributes": {
    "entries_inserted": 10, "attachments_inserted": 1, "spaces_inserted": 1,
    "users_inserted": 0, "roles_inserted": 0, "groups_inserted": 0, "permissions_inserted": 0,
    "histories_inserted": 0, "skipped": 0, "failed_count": 0
  }
}
```

POST `/managed/export`

Exports data based on a `Query` object, as a ZIP. Global admins only, and not cut off at `REQUEST_TIMEOUT`. Send `"limit": -1` to export everything the query matches; without a `limit` the export holds the page a query would return. Only an export of the whole space (subpath `/`, with no type, shortname, tag, date or search filter) carries the space's own record, so a folder's archive imports only into a space that already exists.

```bash
curl -X POST "$DMART/managed/export" -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" -o shop.zip \
  -d '{ "type": "search", "space_name": "shop", "subpath": "/", "limit": -1 }'
```

POST `/managed/csv`, POST `/managed/csv/{space}`

Exports query results as CSV, at most `MAX_QUERY_LIMIT` rows to a file. With `?preview=1` it answers, instead of the file, what the CSV for the same body would hold: `exported`, `total`, `limit`, `truncated`, the `reason` when it was cut short, and a `message`. `/managed/csv/{space}` also takes a saved query's record as its body. A [saved SQL query](#sql-over-sqlite-datasets) exports its own columns, with no preview, and any failure of one answers HTTP `400`. A query that fails, or that the caller may not run, answers its error (HTTP 400, 401 or 403) instead of a file. A file over 1,000 columns or 64 MiB is refused (`INVALID_DATA`). On `/managed/csv/{space}`, a query body naming another space is refused; one naming none takes the route's.

```bash
curl -X POST "$DMART/managed/csv" -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" -o orders.csv \
  -d '{ "type": "search", "space_name": "shop", "subpath": "/orders", "limit": 2 }'
```

The same body sent to `/managed/csv?preview=1`:

```
// -> attributes: { "exported": 2, "total": 3, "limit": 2, "truncated": true, "reason": "limit",
//                  "message": "The export holds 2 of 3 matching rows, as its limit of 2 asks." }
```

PUT `/managed/progress-ticket/{space}/{subpath}/{shortname}/{action}`

Moves a ticket along its workflow: `{action}` names one of the transitions its workflow allows from the ticket's current state, for the caller's roles. Needs `progress_ticket` on the ticket. The body is optional, except on a transition that requires a `resolution`. A `revision` in it, the ticket's as read, moves the ticket only while it is still at that revision, and answers `CONFLICT` (409) otherwise. The answer's `attributes` hold the new `state`, `is_open` and the `revision` the transition produced.

```json
{
  "resolution": "Fixed",
  "comment": "Done"
}
```

GET `/managed/payload/{resource_type}/{space}/{subpath}/{shortname}.{ext}`

Gets the raw payload of a resource: an entry's payload body as JSON, or an attachment's file. JPEG, PNG, GIF and WebP images, a PDF whose file starts with `%PDF-`, MP3 and MP4, and plain text, Markdown and CSV are shown inline, and JSON is sent with no disposition. Any other type, SVG and HTML included, is sent as a download, and `?download=1` downloads any of them. Range requests are supported. The file name may also be `{shortname}.{schema}.{ext}`; the schema part is ignored. A payload that is not there and one the caller may not read both answer an empty `404`. Fetching an attachment needs `view` on the attachment and `view` on the record it hangs off, under that grant's conditions and row filters; it is refused too when that record's ACL denies the caller `view` or `query`. A reader with `query` on the record and `view` on the attachment sees the attachment listed, and cannot fetch it.

An inline response carries `X-Frame-Options: SAMEORIGIN`; every other response of the API carries `X-Frame-Options: DENY`. Every payload carries a `Content-Security-Policy`: a sandboxing one, or, on a PDF shown inline, a strict one without `sandbox`, so the browser's viewer can open it. So only a page on the API's own origin can frame a payload: a front end on another origin cannot show a PDF or a video from this route in an `<iframe>`.

```bash
# an entry's payload body: {"status":"open","region":"north","total":90}
curl "$DMART/managed/payload/content/shop/orders/order_3.json" -H "Authorization: Bearer $TOKEN"

# an attachment's file: the subpath is the entry's, plus the entry's shortname
curl "$DMART/managed/payload/media/shop/orders/order_3/invoice.pdf" -H "Authorization: Bearer $TOKEN" -o invoice.pdf
```

POST `/managed/resource_with_payload`

Uploads a file as payload. Body: `multipart/form-data` with `payload_file`, `request_record` (the record, as a JSON file part), `space_name`, and an optional `sha`.

- **Attachments** (`media`, `data_asset`, `comment`, `reply`, `reaction`, `json`, `share`, `relationship`, `alteration`, `lock`) store the file's bytes. `payload.body` becomes `<shortname>.<ext>`, and `content_type` comes from the part's MIME type, else the file's extension, else `binary`. Uploading to an existing attachment of the same type overwrites it in place: that needs `update` on it, and keeps its uuid, creation time, owner, owner group and ACL, and the `slug`, `displayname`, `description`, `tags` and `is_active` the record leaves out. A `displayname` or `description` it sends merges into the stored one language by language. The upload writes only over the attachment as it read it, or at the `attributes.revision` the record names: one changed or deleted in between answers `CONFLICT` (409).
- **The answer** is the record with its `uuid` and the `revision` the upload produced, 0 for a new attachment. An attachment of another type at that address answers `SHORTNAME_ALREADY_EXIST`.
- **Every other type** (`content`, `ticket`, `schema`, and also `csv`, `jsonl`, `sqlite` and `parquet`) takes a JSON file, which becomes `payload.body`; any other file answers `INVALID_DATA`.
- **Not** `space`, `user`, `role`, `group` or `permission`: those are written through `/managed/request`, and this route answers them `NOT_SUPPORTED_TYPE` (217) before it reads the file.
- **The record.** `request_record` is at most 1 MB, and a `uuid` in it must be a UUID (`INVALID_DATA`). Its `is_active`, a JSON boolean, is stored; without it the record is active.
- **Checksum.** `payload.checksum` is the file's SHA-256. A `sha` that does not match it answers `INVALID_DATA`; one that matches is stored as `payload.client_checksum`.

To attach `invoice.pdf` to the entry `/orders/order_3`, put the attachment's record in a file, `record.json`. Its `subpath` is the entry's subpath plus the entry's shortname:

```json
{
  "resource_type": "media",
  "subpath": "/orders/order_3",
  "shortname": "invoice",
  "attributes": { "is_active": true }
}
```

```bash
curl -X POST "$DMART/managed/resource_with_payload" -H "Authorization: Bearer $TOKEN" \
  -F "space_name=shop" \
  -F "request_record=@record.json;type=application/json" \
  -F "payload_file=@invoice.pdf"
```

```json
{
  "status": "success",
  "records": [
    {
      "resource_type": "media",
      "subpath": "orders/order_3",
      "shortname": "invoice",
      "uuid": "e36a0de8-b22c-48d7-9873-d02796df9012",
      "attributes": { "is_active": true, "revision": 0 }
    }
  ]
}
```

POST `/managed/resources_from_csv/{resource_type}/{space}/{subpath}/{schema}`

Creates resources from a CSV file. Body: `multipart/form-data` with `resources_file`. `{resource_type}` must be an entry type: an attachment type, `space`, `user`, `role`, `group` or `permission` answers `NOT_SUPPORTED_TYPE` (217) once, for the whole file. The schema in the URL must exist (`OBJECT_NOT_FOUND`), and each row's body is validated against it. `?is_update=true` updates the existing records instead: each row's body is merged into the entry's, and the merged body is validated. A row naming an entry that is not there fails with `OBJECT_NOT_FOUND` when the caller may update there, and `NOT_ALLOWED` when it may not. A row that fails is listed in `failed` (the first 1,000, with `failed_truncated: true` past that; `failed_count` counts all) and the rest import. The answer carries `inserted`, `failed_count` and `failed`, each failure with its `row`, `shortname`, `error` and `code`, and for a body that fails its schema, the first failing field as `key` and `value`.

- **A hand-made file** names each row in its `shortname` column (header in any case), and every other column is a body field. A blank or `auto` shortname gets the first 8 hex digits of a new UUID, which is also the record's uuid; under `is_update` a blank shortname fails the row with `MISSING_DATA`. A shortname `/managed/request` would refuse fails the row with `INVALID_DATA`.
- **A file `/managed/csv` exported** is recognised by a `resource_type`, `uuid` or `payload` header. Each row's body comes from its `payload` column, and the entry's own columns (`uuid`, `created_at`, `tags`, `displayname.en`, `is_active`, …) are not applied. Any other column, and any column the schema declares, is a body field.
- **A folder with `csv_columns`** (see [Folders](/folders)): a header that is one of its columns is read through the column's key, so `payload.body.a.b` fills that body path.
- **Cells** follow RFC 4180: a quoted cell may hold commas, doubled quotes (`""`) and line breaks. A cell that starts with `[` or `{` is parsed as JSON. A column the schema types as `number`, `integer` or `boolean` is converted (booleans: `true`/`false` in any case, `yes`/`no`, `1`/`0`), and a blank cell there is left out. Blank lines are skipped, and a row whose field count differs from the header's fails.
- **Limits.** A file holds at most 100,000 rows, a row at most 1,000 columns, and a cell at most 1,048,576 characters; past either of the last two, the import stops with `INVALID_DATA`, keeping the rows before. Row numbers count rows, not lines, as a spreadsheet numbers them.
- **Resuming.** An upload cut off at `REQUEST_TIMEOUT` answers `504`, with `inserted`, `failed_count`, `failed` (at most 1,000, with `failed_truncated: true` past that) and `resume_row` in `error.info`. Send the same file again with `?start_row=<resume_row>`, or send only the header and the rows still to do with `?first_row=<resume_row>`, which keeps row numbers counting in the original file.

A file with one bad row, `orders.csv`, where the `order` schema types `total` as a number:

```
shortname,status,region,total
order_1,open,south,40
order_2,paid,north,70
order_3,open,north,abc
```

```bash
curl -X POST "$DMART/managed/resources_from_csv/content/shop/orders/order" \
  -H "Authorization: Bearer $TOKEN" -F "resources_file=@orders.csv"
```

The two good rows are in, and the answer says what was wrong with the third (its `error` text is shortened here):

```json
{
  "status": "success",
  "attributes": {
    "inserted": 2,
    "failed_count": 1,
    "failed": [
      { "row": 3, "shortname": "order_3", "code": 402, "key": "total", "value": "abc",
        "error": "payload failed schema validation: /total: type: Value is \"string\" but should be \"number\"" }
    ]
  }
}
```

GET `/managed/entry/{resource_type}/{space}/{subpath}/{shortname}`

Gets the metadata of a resource: the record's own JSON, not wrapped in the envelope, an entry's with its `revision`, a schema's with its `version`, and a record naming a schema with `schema_version`, that schema's version when the record was last written. `?retrieve_json_payload=true` adds the payload body, `?retrieve_attachments=true` the attachments the caller may read (none when the record's ACL denies the caller `query`), and `?retrieve_lock_status=true` the lock holder. `resource_type` may also be `space`, `user`, `role` or `permission`. A record that is missing, or that the caller may not read, answers `404`. A user read this way answers `last_login` as `{"timestamp", "headers"}`: when the account last signed in, and the request headers that sign-in kept (an app's `x-appversion`, for one; see [An Account's History](/access-control#an-accounts-history)), never its method nor a header that carries a credential or a URL. It answers `last_failed_login` too, the time a sign-in last failed since the last success, which clears it (beside `attempt_count`, the failures since then). It leaves out `is_deleted` and `deleted_at`, as a listing does; listings, CSV export and search leave out `last_login` and `last_failed_login` as well. A soft-deleted account answers `404`. This route, `byuuid` and `byslug` read entries, not attachments: read an attachment through its parent's `retrieve_attachments`, a query of `type` `attachments`, or the payload route.

```
GET /managed/entry/content/shop/orders/order_3?retrieve_json_payload=true

{
  "uuid": "ffd9daf3-ad8e-420f-98f7-4a13503c74b3",
  "shortname": "order_3",
  "slug": "march-order",
  "is_active": true,
  "displayname": { "en": "Order 3" },
  "tags": ["priority"],
  "owner_shortname": "dmart",
  "created_at": "2026-12-23T05:05:27.7545552",
  "updated_at": "2026-12-23T05:05:27.7545554",
  "payload": {
    "content_type": "json",
    "schema_shortname": "order",
    "checksum": "<sha256>",
    "body": { "status": "open", "region": "north", "total": 90 }
  },
  "relationships": [],
  "revision": 0,
  "schema_version": 1
}
```

GET `/managed/byuuid/{uuid}`

Gets an entry by UUID, as its own JSON, or `404`. It answers as `/managed/entry` does, and also carries `space_name`, `subpath` and `resource_type`; the payload body comes only with `?retrieve_json_payload=true`.

GET `/managed/byslug/{slug}`

Gets an entry by slug, answered as `byuuid` answers, or `404`. Slugs are neither unique nor checked for format. The route reads the first entry with that slug in any space, in no set order, and answers `404` when the caller may not read that one, even if another entry it may read has the same slug. A folder's `unique_fields` can hold `slug` unique within the folder (see [Folders](/folders#uniqueness)).

GET `/managed/health/{health_type}/{space}`

Runs the health checks on a space and answers `total_issues` and, for each check, its `name` and `count`; `hard` adds `samples` of the records found. Types: `soft`, `hard`. Global admins only.

```
GET /managed/health/soft/shop

// the list of checks is shortened
{
  "status": "success",
  "attributes": {
    "space_name": "shop",
    "health_type": "soft",
    "total_issues": 0,
    "checks": [
      { "name": "orphan_attachments", "count": 0 },
      { "name": "payload_schema_violations", "count": 0 }
    ]
  }
}
```

PUT `/managed/lock/{resource_type}/{space}/{subpath}/{shortname}`

**Acquires** an entry lock for the caller, held for `LOCK_PERIOD` seconds (300 by default), and answers `locked_by` and `lock_period`. It needs `lock` or `update` on the entry. An address with no entry can be locked too. Where the address alone would admit the lock but the entry's ACL, or a row filter of the caller's grants, refuses it, the answer is the one a lock of an empty address gets, and no lease is taken; a caller that can read the entry is refused `NOT_ALLOWED` instead. While a lock is held, `update` and `delete` from any user other than the lock holder are rejected; the holder may re-lock (extend) their own lock. An entry someone else has locked answers `LOCKED_ENTRY` (HTTP `423`). Query results can surface the current holder via `retrieve_lock_status` (see the `Query` shape above).

```
PUT /managed/lock/content/shop/orders/order_3
// -> attributes: { "locked_by": "jane", "lock_period": 300 }

// someone else asks for it -> HTTP 423
// error: { "type": "db", "code": 31, "message": "already locked by jane" }

// someone else updates it through /managed/request -> HTTP 400, code 430, and in error.info[0].failed:
// { "record": "order_3", "error": "This entry is locked by jane", "error_code": 31 }
```

DELETE `/managed/lock/{space}/{subpath}/{shortname}`

**Releases** a lock. The caller's own lock is released with no further check. Otherwise the caller needs `lock`, `update` or `unlock` on the entry before anything is answered, and without one is refused (`NOT_ALLOWED`) alike whether the entry is locked, unlocked or missing. With one, an entry that holds no live lock answers success, and releasing a lock another user holds needs `unlock`.

GET `/managed/reload-security-data`

Reloads the in-process permissions and roles cache from the database, and drops the compiled schemas. Global admins only.

POST `/managed/execute/{task_type}/{space}`

Runs a **saved query**: the entry named by `shortname` and `subpath` in `{space}`, whose payload body is a `Query`. `task_type` is always `query`. [Saved queries](/query-search#saved-queries) covers saving one, its parameters and who may run it.

```json
{
  "shortname": "orders_by_status",
  "subpath": "/queries",
  "query_overrides": { "status": "open", "limit": 20 }
}
```

- **`query_overrides`** fill the `$name` parameters of the saved `search`, and `limit`, `offset`, `from_date` and `to_date` replace the query's own. Any other key is ignored. A plain `@field:$name` whose parameter is not sent is dropped from the search.
- **`subpath`** is `/tasks` when it is left out.
- **The record form**, `{"resource_type": "content", "subpath", "shortname", "attributes"}`, does the same, with the values in `attributes`.

It answers as `/managed/query` does. A saved query that is missing, or that the caller may not read, is `SHORTNAME_DOES_NOT_EXIST` (404), a body that is not a query `INVALID_DATA`, and another `task_type` `NOT_SUPPORTED_TYPE`. A [saved SQL query](#sql-over-sqlite-datasets) and a [metric](#metrics) run here too.

POST `/managed/apply-alteration/{space}/{alteration_name}`

Runs a saved bulk edit: the entry `{alteration_name}` in the space's `/alterations` folder. The request needs no body. See [Alterations](#alterations) for how to write one, and what it answers.

GET `/managed/shortening/{space}/{**rest}`

**Creates** a short link to an entry and returns a random `token` and its `short_url`. The caller must be able to read the entry, its ACL and the grant's conditions included: one that is missing or hidden answers `OBJECT_NOT_FOUND` (404). The link points at the entry's `/managed/entry/content/…` URL under `APP_URL` (a path on the API's own host when `APP_URL` is empty), and the token expires after `URL_SHORTER_EXPIRES` seconds (an hour by default).

```
// -> attributes: { "token": "<token>",
//                  "short_url": "https://app.example.com/managed/s/<token>" }
```

GET `/managed/directory-feed`

On a directory primary: the user and group feed a replica pulls, password hashes included. Readable only by active bot accounts listed in `DIRECTORY_FEED_READERS`; anyone else, a global admin included, gets `403`. Off when that setting is empty.

GET `/managed/s/{token}`

Resolves a short token and issues a `302` redirect to its original URL (anonymous-accessible, rate-limited). It redirects only to a `/managed/entry/` URL under `APP_URL`, which then judges whoever follows it as any read is judged; an unknown or expired token answers `404`.

### SQL over SQLite datasets

A SQLite database stored as a `data_asset` attachment, with content type `sqlite` (an upload ending in `.sqlite` or `.db`, or sent as `application/vnd.sqlite3`), can be queried with SQL. Anyone who may download it may run one read-only `SELECT` over it, alone or joined with other datasets and with a folder's live entries. It is off unless `DATA_ASSET_SQL=true` (see [Settings](/settings#sql-over-sqlite-datasets-opt-in)); while off, these routes answer `INVALID_ROUTE` (HTTP 400). While it is on, an upload of a `sqlite` dataset that is not a sound SQLite database (SQLite's header, and `PRAGMA quick_check`) is refused with `INVALID_DATA`.

**CSV and JSON Lines datasets.** A `data_asset` with content type `csv` (an upload ending in `.csv`, or sent as `text/csv`) or `jsonl` (ending in `.jsonl` or `.ndjson`, or sent as `application/jsonlines` or `application/x-ndjson`) is a dataset too. It reads as a database with one table, `data` (`key.data`, or plain `data` when the query names one such dataset), built from the file the first time it is queried and kept with the other datasets' copies (`DATA_ASSET_SQL_CACHE_DIR`); a changed file gets a new table.

- **CSV:** the first row names the columns. A blank name becomes `column_N`, and a name repeated, ignoring case, gets `_2`, `_3`. Quoted fields, `""` inside quotes and line breaks inside quotes are read as RFC 4180 has them, and blank lines are skipped. The file must be UTF-8; a byte-order mark is fine.
- **JSON Lines:** one object per line, blank lines skipped. Every key any line has is a column, in the order first seen. A missing key or `null` is `NULL`, `true` and `false` are 1 and 0, and a nested object or array is its JSON text.
- **Column types:** `INTEGER` when every non-empty value is a whole number, else `REAL` when every one is a number, else `TEXT`. An empty value is `NULL`. A number written with separators (`1,300,000`) is text.
- **A file that cannot be read** this way, or has more than 1,000 columns, is refused when it is queried, with `INVALID_DATA` and the reason (`not a usable CSV dataset: a quoted CSV field is not closed`).

POST `/managed/data-asset/query`

Runs one read-only statement over the datasets and folders the body names.

```
// request
{
  "space_name": "acme",
  "assets": {
    "sales":   { "subpath": "/reports", "shortname": "sales" },
    "regions": { "subpath": "/reference", "shortname": "regions" }
  },
  "sql": "SELECT r.label, sum(s.amount) AS total FROM sales.orders s JOIN regions.areas r ON r.code = s.region WHERE s.year = :year GROUP BY 1 ORDER BY 2 DESC",
  "params": { "year": 2026 },   // optional
  "limit": 100,                  // optional; default and most DATA_ASSET_SQL_MAX_ROWS
  "format": "json"               // optional: "json" (default) or "csv"
}

// success
{
  "status": "success",
  "attributes": {
    "columns": [{ "name": "label", "type": "TEXT" }, { "name": "total" }],
    "rows": [["North", 13.5], ["South", 7.25]],
    "truncated": false,
    "elapsed_ms": 3
  }
}
```

- **`assets`** attaches each dataset under its key, and the SQL names its tables `key.table`. A dataset is named by the subpath it is stored under, its entry's subpath plus the entry's shortname, and its own shortname: `sales` attached to the folder `reports` at the root of the space is `{"subpath": "/reports", "shortname": "sales"}`. The datasets are in `space_name`. A key is letters, digits and `_`, not starting with a digit, and not `main` or `temp`. A key can instead name a folder's entries, as the table of that name (see below). A query names at most 10 datasets and folders.
- **`sql`** is one statement, in SQLite's dialect, that only reads: `SELECT`, with `WITH` and `VALUES`. The pragmas that describe a table or an index work too, as functions or statements: `pragma_table_info('orders', 'sales')`, and `table_xinfo`, `table_list`, `index_list`, `index_info`, `index_xinfo` and `foreign_key_list`. Anything else is refused with `INVALID_DATA` (HTTP 400): a write, `ATTACH`, `DETACH`, a transaction, any other pragma, and a second statement. So is SQL that SQLite does not accept, with SQLite's message, and so are `randomblob`, `zeroblob`, `load_extension`, `fts3_tokenizer`, `sqlite_offset`, and the functions that describe the SQLite build (`sqlite_version`, `sqlite_source_id`, `sqlite_compileoption_used`, `sqlite_compileoption_get`).
- **`params`** fill the statement's named parameters (`:year`, `$year` or `@year`). Every value is bound, never pasted into the SQL. Strings, numbers and `null` bind as themselves, `true` and `false` as 1 and 0, and an object or array as its JSON text, for SQLite's JSON functions. A parameter with no value in `params`, or a bare `?`, is refused with `INVALID_DATA`.
- **The answer.** `columns` gives each column's name, and its declared `type` when it is read straight from a table. A value is a number, a string or `null`; a blob comes as base64. `truncated` is true when the row cap, or the 16 MB cap on a result, cut the rows, and `truncated_tables` names each folder table that was cut. A query that returns no rows has no `rows` key, as any empty value is left out (see [the response envelope](#response-envelope)). With `"format": "csv"` the rows come as a `text/csv` file with a header row, and a text cell that a spreadsheet would run as a formula gets a leading `'`.
- **Who may query what.** A caller may name a dataset only if it may download it, as `/managed/payload` decides: the attachment's own type, the entry it hangs off, that entry's ACL and its row filters. A dataset the caller may not download answers as one that is not there (`OBJECT_NOT_FOUND`, 404), and one that is not a `data_asset` of content type `sqlite`, `csv` or `jsonl` answers `INVALID_DATA`. SQL has no permission of its own, since it shows nothing a download does not, and a folder's entries reach the SQL as `/managed/query` would return them to the caller. Free-form SQL needs a session: there is no public route for it.
- **Limits.** A query is stopped after `DATA_ASSET_SQL_TIMEOUT_MS` (2 seconds by default) with `SQL_TIMEOUT` (122). At most `DATA_ASSET_SQL_MAX_CONCURRENT` queries run at once, and `DATA_ASSET_SQL_MAX_CONCURRENT_PER_USER` of one caller's; past either the answer is `SQL_BUSY` (123, HTTP 503). The SQL may be up to 100,000 characters, with up to 100 parameters.
- **How a query is kept to reading.** The SQL runs inside DMART, on a SQLite connection of its own that sees only the datasets named and the folder tables written into it, never DMART's own database. Each dataset is attached read-only and immutable, from a copy checked against the checksum stored at upload, and no further `ATTACH` is possible. Defensive mode is on, the datasets' schemas are not trusted, an authorizer allows reading and nothing else, SQLite's limits on lengths, expression depth and compound selects are lowered, and extension loading stays off. What running in-process cannot do is cap one query's memory or contain a crash in SQLite, so datasets come only from those who may upload a `data_asset`.
- **The log.** Every query is logged at Information: the caller, the datasets, a hash of the SQL, and the rows returned and time taken, or the error.

**A folder's entries as a table.** A key of `assets` can name a folder instead of a dataset, and the SQL then reads the folder's entries as the table of that name, so live data joins datasets:

```
"assets": {
  "prices":  { "subpath": "/reference", "shortname": "prices" },
  "tickets": { "folder": "/support/tickets", "search": "@status:open",
               "fields": ["shortname", "payload.body.sku", "payload.body.qty", "created_at"] }
},
"sql": "SELECT t.sku, sum(t.qty * p.price) AS value FROM tickets t JOIN prices.items p ON p.sku = t.sku GROUP BY 1"
```

- **`folder`** is the folder's subpath, and the table holds the entries directly in it, not those in its subfolders. A key gives `folder`, or a dataset's `subpath` and `shortname`, never both, and a folder's key cannot start with `sqlite_`, which SQLite keeps for itself; either is refused with `INVALID_DATA`. **`search`** narrows them, in the [search syntax](/query-search) of `/managed/query`.
- **`fields`** are the columns, up to 50, each read as a folder's `csv_columns` key is (see [Folders](/folders#8-index_attributes-in-depth)): a dotted key is a path (`payload.body.sku`), and a bare one is looked up in the payload body first. A column is named after its key's last part (`sku`), and two fields that would share a name are refused. Without `fields`, the columns are `shortname`, `resource_type`, `schema`, `owner_shortname`, `created_at`, `updated_at` and `body`, the payload body as JSON for SQLite's JSON functions (`json_extract(body, '$.sku')`).
- **A value** is a number, a string (dates too), 1 or 0 for true and false, an object or array as its JSON text, or `null`, and the columns have no declared type.
- **The entries are the caller's.** DMART reads them with its own query engine, as the caller, so every permission and row filter applies, and writes them into the query's own in-memory database: SQLite never reads DMART's database. A table holds at most `MAX_QUERY_LIMIT` entries (10,000 by default), and the folder tables of one query hold 16 MB of values between them; a folder with more is cut, and the answer's `truncated_tables` names each table that was.

GET `/managed/data-asset/schema/{space}/{subpath}/{shortname}`

Describes one dataset, named and checked as in a query: `attributes.tables` lists each table and view with its `type` (`table` or `view`), its `columns` (each a `name`, and the declared `type` when it has one), and for a table its row count in `rows`. It lists at most 200 tables and views, leaving out virtual tables, and counts against the same concurrency limits as a query (`SQL_BUSY`).

**Saved SQL queries.** A `content` entry whose payload schema is `sql_query` is a saved SQL query. Its body holds `sql` and `assets`, datasets or folders as above, and optionally `params`, default values, and `limit`, a default row cap; its datasets are in its own space.

```json
{
  "sql": "SELECT count(*) AS n, sum(amount) AS total FROM sales.orders WHERE region = :region",
  "assets": { "sales": { "subpath": "/reports", "shortname": "sales" } },
  "params": { "region": "south" },
  "limit": 100
}
```

It runs where saved queries run, `/managed/execute/query/{space}`, [`/public/execute/query/{space}`](#public-access-public) and `/managed/csv/{space}`, sent as `{"resource_type": "content", "subpath": "/queries", "shortname": "by_region", "attributes": {"region": "north"}}` or, except for the CSV, as `{"shortname", "subpath", "query_overrides"}`. The request's attributes fill the parameters over the body's `params`, and a numeric `limit` among them caps the rows. Every value is bound, so a caller, anonymous included, only fills in values: a value that reads like SQL is just text the query compares. It runs as its caller, who needs read access to the saved query and to every dataset it names, and answers as `/managed/data-asset/query` does. Its body is checked against the `sql_query` schema in `management`, whatever the saved query's space, as `query`, `report`, `api` and `metric` records are checked against management's schemas of those names: `sql` and `assets` are required, and any other key is kept.

### Metrics

A metric is one agreed definition of a number, so that a report, a person and an agent answering "how many" count the same thing. It is a `content` entry whose payload schema is `metric`; its names are the entry's `displayname` and `description`, and its body says what it counts:

```json
{
  "folder": "/support/tickets",
  "filter": "@payload.body.status:open",
  "schema": "ticket",
  "measure": { "aggregate": "count" },
  "dimensions": [
    { "name": "priority", "field": "payload.body.priority" },
    { "name": "created", "field": "created_at", "date": true }
  ],
  "unit": "tickets"
}
```

| Key | |
|---|---|
| `folder` | Required. The subpath of the entries it counts, in the metric's own space. Subfolders count too unless `exact_subpath` is `true`. |
| `filter` | A search that narrows them. |
| `schema`, `resource_types` | Only entries with this payload schema, or of these types. |
| `measure` | Required. `aggregate` is `count`, `count_distinct`, `sum`, `avg`, `min` or `max`; all but `count` take a `field`. |
| `dimensions` | What it may be cut by: a `name` (letters, digits and `_`, not `value`) and a `field`, a column or a payload path. `"date": true` makes it a date, cut by a period. |
| `unit`, `limit` | A unit for the answer; the most groups returned (1,000 when not given). |

It runs where saved queries run, `/managed/execute/query/{space}`, `/public/execute/query/{space}`, `/managed/csv/{space}` and MCP's `dmart_execute`, with the cut in the request's attributes:

```json
{ "resource_type": "content", "subpath": "/metrics", "shortname": "open_tickets",
  "attributes": { "by": ["created:week", "priority"], "where": { "priority": "high|urgent" },
                  "from_date": "2026-11-01", "limit": 100 } }
```

The answer, each week named by its Monday:

```json
{
  "status": "success",
  "records": [
    { "resource_type": "content", "shortname": "open_tickets", "subpath": "/support/tickets",
      "attributes": { "created": "2026-11-02", "priority": "high", "value": 14 } },
    { "resource_type": "content", "shortname": "open_tickets", "subpath": "/support/tickets",
      "attributes": { "created": "2026-11-02", "priority": "urgent", "value": 3 } }
  ],
  "attributes": { "total": 2, "returned": 2, "metric": "open_tickets", "measure": "count",
                  "by": ["created:week", "priority"], "truncated": false, "unit": "tickets" }
}
```

- `by`: dimension names, as a list or one comma-separated string. A date dimension takes a period, `name:day`, `week`, `month` or `year`, month when none is given. With no `by`, the answer is one row.
- `where`: a value per dimension, or several joined by `|`. A value must be plain (letters, digits, `_`, `-` and `.`), so it cannot add search terms. A date dimension is narrowed with `from_date` and `to_date` instead.
- `limit`: the most groups. An anonymous caller can lower it, not raise it.

It is one aggregation, run as the caller: every permission and row filter applies, and a caller who may read the metric but not its folder counts nothing. Each row's attributes hold the dimensions by name and `value`. Dates come oldest first; otherwise the largest value comes first. The answer's attributes name the `metric`, its `measure`, the `by` it was cut by, its `unit`, and `truncated` when the limit cut the groups. A dimension or `where` the metric does not define, a period on a dimension that is not a date, or a body that is not a metric answers `INVALID_DATA`, naming what is wrong. Its body is checked against the `metric` schema in `management`, whatever its space: `folder` and `measure.aggregate` are required, and any other key is kept. MCP's `dmart_ontology` lists a space's metrics, and the catalog draws one as a chart.

### Alterations

An alteration is a bulk edit kept as an entry: a query that picks the records and a patch to apply to each, run by name. It is a `content` entry in the space's `/alterations` folder, not an attachment of the `alteration` type:

```json
POST /managed/request
{
  "space_name": "shop",
  "request_type": "create",
  "records": [
    {
      "resource_type": "content",
      "subpath": "/alterations",
      "shortname": "close_paid",
      "attributes": {
        "is_active": true,
        "payload": {
          "content_type": "json",
          "body": {
            "target_query": {
              "type": "search",
              "space_name": "shop",
              "subpath": "/orders",
              "search": "@payload.body.status:paid",
              "limit": 100
            },
            "patch": { "payload": { "body": { "status": "closed" } } }
          }
        }
      }
    }
  ]
}
```

- **`target_query`** is a [`Query`](#query) on the alteration's own space; one that names another space is refused (`NOT_ALLOWED`). Without a `limit` it takes 10 records, so set one.
- **`patch`** holds attributes as an `update` takes them. A payload body in it is merged, so this one changes `status` and leaves the rest of each order as it was.

Run it with POST `/managed/apply-alteration/shop/close_paid`:

```json
{
  "status": "success",
  "attributes": { "alteration": "close_paid", "matched": 1, "updated": 1, "failed_count": 0 }
}
```

It runs as whoever calls it: they must be able to read the alteration, it changes only the records they could list and update themselves, and each change is in that record's history under their name. Each record is written over the revision the alteration's query read, so one changed since then is listed as failed (`CONFLICT`). A record that could not be updated is listed in `failed` with its `shortname`, `subpath`, `error` and `code`, and the others still go through. An alteration with `is_active: false` is refused (`NOT_ALLOWED`). One the caller cannot read answers as if it were not there (`SHORTNAME_DOES_NOT_EXIST`).

## Public Access `/public`

Endpoints for unauthenticated or public access (if configured).

**No account names.** A `/public` answer leaves out `owner_shortname`, an account's sign-in name, at every depth outside a payload: in query records, their attachments, joins, history diffs and a lock's holder, in an entry read, in what a `jq_filter` sees, and in the folder tables a saved SQL query reads, whose `owner_shortname` column is empty. A public aggregation that names it is refused (`INVALID_DATA`); a search or sort may still name it. `PUBLIC_SHOWS_OWNER=true` keeps it (see [Settings](/settings)).

POST `/public/query`

Executes a query publicly, as the anonymous user: it sees what the `world` permission grants (see [Access Control](/access-control)). The `events` feed is not served here.

With `PUBLIC_QUERY_SNAPSHOT_SECONDS` above 0, a successful answer is kept that many seconds and served to the next caller who sends the same query, so the blocks of a [published catalog](/folders#publishing-a-catalog) do not query the database for every visitor. Every caller here is anonymous, so the answer is the same for all; the key is the whole query body, `jq_filter` included, and whether owners are left out. At most 2,000 answers are kept at once; past that, a new query goes uncached until older ones expire. A change, unpublishing included, reaches callers within those seconds. `GET /public/query/…` is not kept.

GET `/public/query/{type}/{space}/{subpath}`

Public query via URL params: `limit`, `offset` and `search`.

```
GET /public/query/search/shop/orders?limit=1&search=@payload.body.status:open
// -> the records, and attributes: { "total": -1, "returned": 1 }
```

GET `/public/entry/{resource_type}/{space}/{subpath}/{shortname}`

Retrieves a public entry, as `/managed/entry` returns it (without the lock status).

GET `/public/payload/{resource_type}/{space}/{subpath}/{shortname}.{ext}`

Retrieves a public payload, served as `/managed/payload` serves it.

POST `/public/submit/{space}/{**rest}`

Submits data to a public endpoint (e.g. a form); [Public forms](#public-forms) sets one up step by step. The path takes three forms: `/public/submit/{space}/{schema}/{subpath}`, `/public/submit/{space}/{resource_type}/{schema}/{subpath}`, and, for tickets, `/public/submit/{space}/ticket/{workflow}/{schema}/{subpath}`. The segment after the space is the resource type only when it is `content` or `ticket`; otherwise it is the schema and the type is `content`. The `space.schema` pair must be listed in `ALLOWED_SUBMIT_MODELS`, which is empty — closed — by default, and is matched exactly, case included. The anonymous user still needs a `create` grant there. The entry is created inactive, owned by `anonymous`, under a name the server picks, and the answer carries its `uuid` and `shortname`. The body becomes the entry's `payload.body` and sets nothing else: a field in it named `shortname` or `owner_group_shortname` is data like any other.

POST `/public/attach/{space}`

Attaches an attachment (a comment, media, a reaction, …) to a record anonymously (see [Public forms](#public-forms) for the grants it needs), in a space `ALLOWED_SUBMIT_MODELS` names. Body: `multipart/form-data` with `record` (the attachment's record, as JSON) and an optional `payload_file`. A schema it names must form a listed `space.schema` pair. It takes only a `comment`, `reply`, `reaction`, `media`, `json` or `share` attachment, and only on a record the anonymous user may read (`NOT_ALLOWED` otherwise). What it creates is inactive, owned by `anonymous`, under a name the server picks.

POST `/public/resource_with_payload`

Anonymous variant of `/managed/resource_with_payload`. Like `/public/submit`, it writes only to `space.schema` pairs listed in `ALLOWED_SUBMIT_MODELS`: an entry must be content or a ticket, and its body is validated against the schema; an attachment is one of the types `/public/attach` takes, on a record the anonymous user may read. Whatever it creates is inactive.

POST `/public/execute/{task_type}/{space}`

Runs a [saved query](/query-search#publish-one), sent as to `/managed/execute`, as the anonymous user, who only fills in the stored search's values:

- **A `$parameter` value** may hold only letters, digits, `_`, `-` and `.`, with `|` between several values (`open|closed`). Any other character, such as a space, `@`, `:`, `*` or a bracket, is refused, since it could add search terms or widen the match.
- **A stored search with parameters** is refused when the caller fills none of them, or when dropping the ones left unfilled, or filled with an empty value, would leave it with no search at all, which would list the whole folder.
- **`limit`, `offset`, `from_date` and `to_date`** must be a whole number of at least 1, a whole number of at least 0, and dates. A `limit` above the saved query's own is cut to it, and a date range the saved query fixes may only be narrowed. Anything else is refused. A stored search with no parameters runs as it is.
- **A refused call** answers as a saved query that is not there: `SHORTNAME_DOES_NOT_EXIST` (404), "task not found", as does every other failure to load the task here.

A [saved SQL query](#sql-over-sqlite-datasets) runs here as the anonymous user, over the datasets anonymous may download, and binds the caller's values, so the `$parameter` rules above do not apply to it. A folder table it reads holds each record's `owner_shortname` empty, whatever the SQL calls the column, unless `PUBLIC_SHOWS_OWNER=true`. A saved query that cannot be loaded still answers "task not found"; a failure of its SQL answers as on `/managed/data-asset/query`. Publishing one means granting anonymous read on it and on its datasets.

This narrows only the saved query. `/public/query` still lists and searches any folder where the anonymous user holds `query`, so a saved query does not limit what anonymous callers can read.

GET `/public/client-config`

The server's values a frontend needs, for one that DMART does not serve itself: `otp_length`, `otp_resend_after`, `otp_token_ttl`, `max_upload_size_mb`, `default_query_limit`, `max_query_limit`, `ui_list_limit`, `password_rule_custom` and, when one is set, `password_hint`, `username_rule_custom` and, when one is set, `username_hint`, `sign_up_open` (whether anyone may make their own account: `IS_REGISTRABLE` with a channel in `REGISTRATION_ENABLED_CHANNELS`), `map_tiles_url` when `CATALOG_MAP_TILES_URL` is set, plus `backend_timeout` in milliseconds (`REQUEST_TIMEOUT` plus 5 s), a floor for the client's own timeout.

```json
{
  "status": "success",
  "attributes": {
    "backend_timeout": 40000,
    "otp_length": 6,
    "otp_resend_after": 60,
    "otp_token_ttl": 300,
    "max_upload_size_mb": 50,
    "default_query_limit": 10,
    "max_query_limit": 10000,
    "ui_list_limit": 1000,
    "sign_up_open": false,
    "password_rule_custom": false,
    "username_rule_custom": false
  }
}
```

GET `/public/catalog-theme`

The theme an administrator chose on catalog's **Theme** page, for every visitor's browser: the preset's name (`default`, `daftar`, `ocean` or `sand`), the site's name in each language, and whether there is a logo. It is read from the `content` entry `management/catalog/theme`, whose body is `{"preset": "ocean", "site_name": {"en": "City data", "ar": "…"}}`, and only while that entry is active; otherwise the answer is the `default` preset with no names and no logo. Only a known preset goes out, and only names of 1 to 80 characters under a language code of 2 to 8 lowercase letters or `-`. The colours are catalog's own, so nothing stored there becomes CSS. It may be cached for a minute.

```json
{ "status": "success", "attributes": { "preset": "ocean", "site_name": { "en": "City data" }, "logo": true } }
```

GET `/public/catalog-theme/logo`

The logo: the `media` attachment `logo` of that entry, served only when it is a PNG, JPEG or WebP file (by its name's extension) of at most 2 MB, never SVG. Otherwise, or while the entry is not active, the answer is 404. It may be cached for five minutes.

GET `/public/byuuid/{uuid}`

Gets a public entry by UUID, answered as `/managed/byuuid` answers.

GET `/public/byslug/{slug}`

Gets a public entry by slug, answered as `/managed/byslug` answers.

### Public forms

A contact form, a survey or a comment box can write to DMART with no account and no code on the server. Nothing is open until you allow it in two places, the settings and a permission.

**1. Allow the pair.** In `config.env`, list the space and the schema the form's data must match, then restart. The schema must exist in the space, or every submission is refused with `OBJECT_NOT_FOUND`:

```
ALLOWED_SUBMIT_MODELS="shop.feedback"
```

**2. Let anonymous callers create there.** Give the folder a permission that holds only `create`, so visitors can send an entry and never read one:

```json
POST /managed/request
{
  "space_name": "management",
  "request_type": "create",
  "records": [
    {
      "resource_type": "permission",
      "subpath": "/permissions",
      "shortname": "feedback_form",
      "attributes": {
        "is_active": true,
        "subpaths": { "shop": ["feedback"] },
        "resource_types": ["content"],
        "actions": ["create"]
      }
    }
  ]
}
```

Then add it to the `world` role the anonymous user holds. An update replaces the whole list, so keep what is already in it:

```json
POST /managed/request
{
  "space_name": "management",
  "request_type": "update",
  "records": [
    {
      "resource_type": "role",
      "subpath": "/roles",
      "shortname": "world",
      "attributes": { "permissions": ["world", "feedback_form"] }
    }
  ]
}
```

**3. Send the form.** The body is the data itself, posted to `/public/submit/{space}/{schema}/{subpath}`:

```bash
curl -X POST "$DMART/public/submit/shop/feedback/feedback" \
  -H "Content-Type: application/json" -d '{ "message": "Fast delivery", "rating": 5 }'
```

The answer, shortened:

```json
{
  "status": "success",
  "records": [
    { "resource_type": "content", "subpath": "feedback", "shortname": "8650a40e",
      "attributes": { "is_active": false,
        "payload": { "content_type": "json", "schema_shortname": "feedback",
          "body": { "message": "Fast delivery", "rating": 5 } } } }
  ],
  "attributes": { "uuid": "2e54754c-6bcd-4ddd-a89e-61d44bef4885", "shortname": "8650a40e" }
}
```

Data that does not match the schema answers `INVALID_DATA`, a pair that is not listed "Selected location is not allowed" (206), and a folder with no grant `NOT_ALLOWED`.

**4. Review what came in.** Every submission is inactive and owned by `anonymous`. List the new ones with a query on the folder with `"search": "@is_active:false"`, and accept one by updating it to `"is_active": true`.

**Comments from visitors** go through `/public/attach`. The anonymous user needs `create` on the `comment` type at the folder, and `view` on the record being commented on:

```bash
curl -X POST "$DMART/public/attach/shop" \
  -F 'record={ "resource_type": "comment", "subpath": "/orders/order_3", "shortname": "auto",
      "attributes": { "payload": { "content_type": "json", "body": { "body": "When will it ship?" } } } }'
```

## System Info `/info`

Every `/info` route except `/info/me` is for global admins only (see [Access Control](/access-control): an active permission over all spaces and subpaths with create and update, covering users, roles, permissions and groups, with no conditions, field limits or row filter). A grant on users, roles, permissions and groups counts only for an account of type `admin`, the built-in `dmart` or an exemption (see [The Management Space](/access-control#the-management-space)), so no other account is a global admin.

GET `/info/me`

Returns the caller's `shortname`. Open to any signed-in user.

GET `/info/settings`

Gets the effective settings, secrets redacted.

GET `/info/access`

Returns the access report as the running server sees it, as the response's `attributes`: the same JSON `dmart access report` prints, from this node's own settings, so two nodes behind one balancer can be compared by asking each. See [Checking What an Instance Grants](/access-control#checking-what-an-instance-grants).

GET `/info/manifest`

Returns the server's name, version and API version, and the active plugins.

GET `/info/plugins`

Lists the loaded plugins with their version, type and status; a plugin that failed to load is listed with status `failed`.

GET `/info/metrics`

Returns process and runtime metrics; `?format=prometheus` answers in the Prometheus text format. `gc_heap_hard_limit_bytes` is `0` unless a heap limit is set (`DOTNET_GCHeapHardLimit`), and `gc_total_available_bytes` is the memory the runtime may use: that limit, else the machine's or container's memory. Comparing `gc_heap_bytes` with `process_working_set_bytes` separates managed growth from native growth (password hashing, database drivers, `jq`).

## Health `/health`

GET `/health/live`, GET `/health/ready`

Liveness and readiness probes, open without authentication. `ready` checks the database, and on a directory replica that it has synced; when the server is not ready it answers `503`, with the reason in `error.message`.

## OpenID Connect

With `OIDC_ISSUER` set, DMART is an OpenID Connect provider, and the OAuth 2 server of the services that deal with it: discovery at `{issuer}/.well-known/openid-configuration`, and `/oidc/authorize`, `/oidc/token`, `/oidc/userinfo`, `/oidc/introspect`, `/oidc/access-check` and `/oidc/jwks`, all under `OIDC_ISSUER`. Its relying parties are the clients listed in `OIDC_CLIENTS_FILE` (see [LDAP and OpenID Connect](/settings#directory-ldap-replicas-and-openid-connect)) and the [integration records](#integration-records) allowed `authorization_code`, and it issues them RS256 tokens of its own, never a DMART session token. It runs the authorization code flow, with PKCE for a client that has no secret. A service gets a token of its own with [`client_credentials`](#a-services-own-token-client_credentials), or one acting for a user with [token exchange](#acting-for-a-user-token-exchange).

| Scope | Claims |
|---|---|
| `openid` (required) | `sub`: the user's uuid, stable across renames |
| `profile` | `name` (the display name, else the shortname), `preferred_username` (the shortname), `locale`, `updated_at` |
| `email` | `email`: the hosted mailbox, else the contact email; `email_verified` |
| `phone` | `phone_number`, `phone_number_verified` |
| `groups` | `groups`: the user's DMART groups |
| `roles` | `roles`: the user's DMART roles, as the user record holds them |

The claims are in the ID token as well as at `/oidc/userinfo`, which releases only those of the token's scopes. It answers only while the account is active, not deleted and not locked by failed sign-ins, still holds one of the client's `services`, and has no `force_password_change`, and never for a bot; otherwise it answers `invalid_token` (HTTP `401`). `/oidc/token` is rate-limited per client address, as the sign-in routes are (`AUTH_RATE_LIMIT_PER_MINUTE`, 10 a minute by default), `/oidc/introspect` on its own (`INTROSPECT_RATE_LIMIT_PER_MINUTE`, 600 a minute), and [`/oidc/access-check`](#asking-whether-a-person-may-view-entries) per calling client (`ACCESS_CHECK_RATE_LIMIT_PER_MINUTE`, 600 a minute).

- **Single sign-on.** A browser with a live DMART session (the `auth_token` cookie) is not asked again, and a sign-in through the form opens that session. `prompt=login` and `max_age` force a fresh sign-in; `prompt=none` without a session answers `login_required`.
- **The form** takes a shortname, contact email or hosted mailbox with the password. Under it, "Forgot password?" links to the catalog's reset page (`CAT_URL/reset-password`), and "Create account" to its sign-up page (`CAT_URL/register`), shown only while sign-up is open (`IS_REGISTRABLE` with a channel in `REGISTRATION_ENABLED_CHANNELS`). After either, the person goes back to the application and signs in.
- **Security keys and authenticator apps.** For an account with one, a second page follows the password and asks for the key, the app's code or a recovery code (see [Security Keys and Passkeys](#security-keys-and-passkeys)). While keys work on the issuer's address, the form also offers "Sign in with a security key", for an account that turned on [key-only sign-in](#key-only-sign-in).
- **Who may sign in.** A client that lists `services` admits only users who hold one of them. An account with `force_password_change` set gets a page asking it to change its password in DMART first. Bots never sign in. The form sends no code, so an admin signs in through it only with a security key or an authenticator app, and otherwise only by single sign-on; either way only from inside `ADMIN_IP_ALLOWLIST`.
- **One instance.** Authorization codes live 60 seconds in the process's memory, so run the provider on one instance, or route `/oidc/*` to one.
- **Not supported:** refresh tokens and a logout endpoint (`end_session_endpoint`).

### Apps and services: tokens from OAuth 2

DMART signs its session tokens with a key only it holds and publishes the public half, and a service gets its own tokens from DMART through OAuth 2. A service that checks DMART's tokens holds nothing that signs one.

**An app, and a service it calls.** The app signs in and passes the user's token on; the service checks it with DMART's public key.

```mermaid
flowchart TB
    App["Your app<br/>web, mobile or SDK"]
    Svc["Your service<br/>checks the user's token<br/>with DMART's public key"]
    D["DMART<br/>signs with a key<br/>only it holds"]
    App <-->|"signs in,<br/>gets a token"| D
    App -->|"the user's token"| Svc
    Svc -->|"gets the public key"| D
```

**Service to service.** A billing service calls DMART as its own bot, and calls a ledger service. It gets both tokens from DMART with a client secret, and the ledger's token works nowhere else.

```mermaid
flowchart TB
    A["Billing service<br/>keeps a client secret"]
    B["Ledger service<br/>checks tokens with<br/>DMART's public key"]
    D["DMART<br/>signs with a key<br/>only it holds"]
    A -->|"gets its bot's token,<br/>and one for the ledger,<br/>with its client secret"| D
    A -->|"the ledger's token,<br/>which DMART refuses"| B
    B -->|"gets the public key"| D
```

What each one does:

| Who | How |
|---|---|
| **An app** (web, mobile, the SDKs) | Signs in and sends its token |
| **A service that checks a user's token** | With DMART's [public key](#verifying-dmarts-tokens-in-another-service), which signs nothing; [introspection](#introspection) sees a logout before `exp` |
| **A service that calls DMART** | Is an [integration record](#integration-records), and gets its bot's token with [`client_credentials`](#a-services-own-token-client_credentials), from a client secret or a key pair |
| **A service that calls DMART for a user** | Exchanges the user's token for a token naming the service ([token exchange](#acting-for-a-user-token-exchange)) |
| **A service that calls another service** | Sends a [token for that service alone](#tokens-for-one-service) |
| **A service that shows its user what DMART holds** | Asks whether that user may view each entry ([access check](#asking-whether-a-person-may-view-entries)) |

### Integration records

Each service that deals with DMART can be a record in `management/integrations`, of type `integration`: an OAuth client, a resource that takes DMART's tokens, or both. Only an account of type `admin` that is also a global admin reads, lists or writes them (see [The Management Space](/access-control#the-management-space)). The record's shortname is the `client_id`, its `displayname` the name a relying party is shown by, and its payload is JSON under the built-in `integration` schema:

| Field | Meaning |
|---|---|
| `user` | A client's account: a bot that holds no global admin's grant. Its tokens are that bot's, so its roles are what the service may do. |
| `grant_types` | Any of `client_credentials`, `authorization_code` and `token_exchange`. |
| `token_seconds` | Lifetime of the client's tokens, 60–86400; 600 when not set. |
| `redirect_uris`, `services`, `public_client` | A relying party's, as in the [clients file](/settings#openid-connect-clients). `public_client: true` holds no secret and must use PKCE. |
| `jwks` | Public keys, for a client that signs in with a [key pair](#signing-in-with-a-key-pair-private_key_jwt). |
| `audience` | A resource's URI, which a [token for it](#tokens-for-one-service) carries in `aud`. |
| `audiences` | The resources the client may ask tokens for. |
| `act_for_roles` | With `token_exchange`: the roles a web user holds for the client to [act for them by name](#acting-for-a-user-token-exchange). |
| `access_check` | With `client_credentials`: `{"spaces": [...], "subject_clients": [...]}`, the spaces whose entries the client may [ask about](#asking-whether-a-person-may-view-entries), never `management`, and the relying parties whose access tokens stand for the person asked about. Both lists need at least one name. |
| `credentials` | DMART's own: the client's secrets as SHA-256 hashes, written by the [secrets endpoint](#client-secrets) alone. An update keeps them as stored, and a create naming them is refused. |

```json
{
  "space_name": "management",
  "request_type": "create",
  "records": [{
    "resource_type": "integration", "subpath": "/integrations", "shortname": "billing",
    "attributes": {
      "is_active": true,
      "displayname": { "en": "Billing" },
      "payload": {
        "content_type": "json", "schema_shortname": "integration",
        "body": { "user": "billing_bot", "grant_types": ["client_credentials"], "token_seconds": 600 }
      }
    }
  }]
}
```

A record is refused when its `user` is not a bot or holds a global admin's grant, when a public client is allowed `client_credentials` or `token_exchange`, when `act_for_roles` comes without `token_exchange`, when `access_check` comes without `client_credentials`, names no space, `management` or no subject client, and when one allowed `authorization_code` has no `redirect_uris`, or a redirect URI or service name the clients file would refuse. An inactive record issues no token, signs nobody in and may not introspect. In cxb, the create dialog of `management/integrations` offers the `integration` type with its schema.

### Client secrets

POST `/oidc/clients/{client_id}/secrets`

Makes a secret for an integration client. The answer's `attributes` carry `client_id`, `secret_id` and `client_secret`, the secret itself, shown this once: DMART keeps only its SHA-256. A client holds two at most, so a service moves to a new secret before the old one goes; a third is refused with `INVALID_DATA`. A public client holds none: making one answers `INVALID_DATA`.

DELETE `/oidc/clients/{client_id}/secrets/{secret_id}`

Takes a secret away. Both routes need an account of type `admin` that is also a global admin (`NOT_ALLOWED` otherwise), and answer `OBJECT_NOT_FOUND` for a record or secret that is not there. They write the record through an ordinary update, so each change is in its history. In cxb, an integration record's **Secrets** tab does the same: it makes a secret, shown once with a copy button, lists those kept by id and date, and deletes one.

### A service's own token (`client_credentials`)

A service that calls DMART gets a token of its own instead of signing in with a password:

```bash
curl -s -u "billing:$CLIENT_SECRET" -d grant_type=client_credentials https://id.example.com/oidc/token
# {"access_token": "<token>", "token_type": "Bearer", "expires_in": 600}
```

- **The client authenticates** with HTTP Basic, or with `client_id` and `client_secret` in the form, never both, or with a [key pair](#signing-in-with-a-key-pair-private_key_jwt). A failure answers `invalid_client` (HTTP `401`).
- **The token** is an RS256 access token for the record's bot, typed `at+jwt` and naming the client in `client_id`, for the record's `token_seconds`. There is no refresh token: the service asks again. It is refused with `unauthorized_client` when the record is inactive, does not allow `client_credentials`, or names no usable bot, and when the bot has gained a global admin's grant since the record was saved.
- **When it stops.** The token counts at DMART while the bot is usable and its sessions have not been ended, and while the record is active, still names the bot and still allows `client_credentials`, checked on every request (within `AUTH_CACHE_TTL`).

### Tokens for one service

A service that takes DMART's tokens can be a resource: a record naming its URI in `audience`. A client whose `audiences` lists that URI asks with `resource=<the URI>` beside `grant_type=client_credentials`, and the token's `aud` is the URI. DMART's own API refuses that token, since it requires `JWT_AUDIENCE`, and so does every other service that checks `aud`. One `resource` per token; one the client's `audiences` does not list, or that no active record, or more than one record, names answers `invalid_target`. Without `resource` the token is for DMART.

### Signing in with a key pair (`private_key_jwt`)

A client can hold no secret at all. Its record lists its public RSA keys in `jwks` (`{"keys": [{"kty": "RSA", "kid": "…", "n": "…", "e": "…"}]}`, 2048 bits at least), and at `/oidc/token` and `/oidc/introspect` it sends `client_assertion_type=urn:ietf:params:oauth:client-assertion-type:jwt-bearer` and `client_assertion`, a JWT it signed RS256 with the private key:

- `iss` and `sub` are its `client_id`, and `aud` is `OIDC_ISSUER`, or the URL of the endpoint the assertion is sent to;
- `exp` is no more than five minutes ahead, and an `nbf` is honoured;
- `jti` is new each time: an assertion is taken once. The server that took it remembers it, so on several servers one assertion could be taken once on each within its five minutes;
- a `kid` in its header, when a key in `jwks` names one too, picks that key.

A secret and an assertion together are refused (`invalid_request`). A relying party (`authorization_code`) authenticates with its secret, or with PKCE alone.

### Acting for a user (token exchange)

A client allowed `token_exchange` gets a token for one of its users:

```
POST /oidc/token
grant_type=urn:ietf:params:oauth:grant-type:token-exchange
subject_token=<the user's DMART access token>
subject_token_type=urn:ietf:params:oauth:token-type:access_token
```

It authenticates as for its own token, and sends no `actor_token`. The answer is an access token for the user, with the user's permissions, naming the client in `act` (`{"sub": "<client_id>"}`) and `client_id`, with `issued_token_type` `urn:ietf:params:oauth:token-type:access_token`. The subject is one of:

- **The user's own token** (`urn:ietf:params:oauth:token-type:access_token`): a DMART access token, for DMART itself, that still counts, acts for no one, and was issued neither to an integration client nor by `/oauth/token`; of an account that is not an admin, a bot, locked, under `force_password_change` or holding a global admin's grant. The new token lives ten minutes at most, and no longer than it.
- **The user's name** (`urn:dmart:params:oauth:token-type:shortname`, the shortname as `subject_token`), for a service that signs its users in itself. Only when the record lists `act_for_roles`, and only for a usable, unlocked account of type `web`, without `force_password_change`, that holds one of those roles and no grant that reaches the management space (by name or `__all_spaces__`) or makes a global admin: never an admin-type account or a bot. The token lives ten minutes at most.

Neither lives longer than the record's `token_seconds`. A refusal answers `invalid_grant`, or `unauthorized_client` for a record that does not allow `token_exchange`. Each token issued is logged (`OIDC: client <client_id> acts for <user>`). Such a token needs no session row: it counts while the user's sessions have not all been ended, and while the record stays active and allows `token_exchange`.

### Introspection

POST `/oidc/introspect`

For a service that verifies DMART's tokens with the public key and must see a logout, a deactivation or a client turned off sooner than the token's `exp` (RFC 7662). The caller is an active integration client with a secret or a key pair, authenticating as at `/oidc/token`, that is a resource (`audience`) or allowed `client_credentials` or `token_exchange` (`unauthorized_client` otherwise), and sends `token` in a form. The answer is `{"active": false}`, or:

```json
{ "active": true, "token_type": "Bearer", "sub": "billing_bot", "username": "billing_bot",
  "client_id": "billing", "iss": "dmart", "aud": "dmart", "exp": 1795000000 }
```

`sub` and `username` are the account's shortname, `client_id` is there for a token issued to a client or acting for a user, and `iss` is `JWT_ISSUER`. A token is active as it would be on a request to DMART: valid, of a usable account, and live, with its session row for a person's own token, or, for a bot's token or one acting for a user, the account's sessions not ended and its client active. A token for a resource is judged by that resource's audience while the record is active. A token of an admin, or of an account holding a global admin's grant, is `{"active": false}` to every client. A client sees the tokens issued to it or acting through it; beyond those, a resource sees only tokens for its own audience, and any other client only tokens for DMART. The address an admin account is held to (`ADMIN_IP_ALLOWLIST`) is not judged: the token's holder is not the service asking. The route has its own limit per client address, `INTROSPECT_RATE_LIMIT_PER_MINUTE` (600 a minute by default, `429` past it), apart from the sign-in limit `/oidc/token` keeps, so a service may introspect on every request it serves.

### Asking whether a person may view entries

POST `/oidc/access-check`

For a service that shows the person using it what DMART holds, an assistant for example, and must leave out what that person may not see. It names entries and is told, for each, whether the person may view it; never its content. The caller is a service client's bot, with its own `client_credentials` token as the bearer, whose active integration record carries `access_check` (see [Integration records](#integration-records)); only an account of type `admin` that is also a global admin writes that, so no grant hands it out. The person is never named: the service passes on the access token the person's app got from `/oidc/token`, from a relying party the record lists in `subject_clients`.

```
POST /oidc/access-check
Authorization: Bearer <the bot's token>
Content-Type: application/json

{"subject_token": "<the person's access token>",
 "action": "view",
 "entries": [{"space_name": "kb", "subpath": "restricted/billing", "shortname": "a1"}]}
```

```json
{"sub": "<the person's uuid>",
 "results": [{"space_name": "kb", "subpath": "restricted/billing", "shortname": "a1", "allowed": true}]}
```

- **The entries:** 1 to 50, each a `space_name`, `subpath` and `shortname`, answered in the order asked. `action` may be left out; when sent it is `view`. A space the record does not list, or `management`, refuses the whole call (`403`, `access_denied`), as does a caller that is not such a bot.
- **Each answer** is judged as a read of the entry by name: the person's grants with their conditions and row filters, and the entry's ACL. An entry the bot cannot read itself is `false`, and so is one that is not there, so the answer tells the bot nothing it could not learn by reading. A folder, a space or an attachment is `false`.
- **The person's token** is judged as `/oidc/userinfo` judges it. One that is not current (expired, from a client the record does not list, or ended by a logout everywhere or a password change) answers `401`, `invalid_subject_token`. A current one whose account cannot use that relying party (deactivated, locked, held to a password change, or without one of its `services`) is answered `false` for every entry.
- **Limits and log.** `ACCESS_CHECK_RATE_LIMIT_PER_MINUTE` (600 a minute by default, `429` past it) counts each client apart, on each node. Each call writes one log line naming the client, the person's uuid, how many entries were asked about and how many allowed; never the entries.

### Verifying DMART's tokens in another service

DMART signs its session tokens with each node's own key (see [Keys](/settings#keys)), and a service verifies them from DMART's `/oidc/jwks`, served whether or not the OpenID Connect provider is on, holding nothing that signs. A service checks:

- the signature, with the key the header's `kid` names in the JWKS (cache the set; fetch it again on an unknown `kid`, as a new node's key appears there);
- `alg` is `RS256` and `typ` is `at+jwt`;
- `iss` is `JWT_ISSUER`, and `aud` is `JWT_AUDIENCE`, or the service's own URI for a [token for one service](#tokens-for-one-service);
- `exp` is in the future, and `token_use` is `access`;
- `sub` is the account.

The usual libraries read a JWKS URL: `Microsoft.IdentityModel` in .NET, `PyJWT`'s `PyJWKClient` in Python, `jose`'s `createRemoteJWKSet` in Node. A token checked by its signature alone stays good until `exp`, after a logout too; [introspection](#introspection) sees one sooner. The provider signs its ID tokens and userinfo tokens with the same key, but DMART takes an RS256 token as a session token only when it is typed `at+jwt` and says `"token_use": "access"`, so neither opens its API. Every token DMART signs is RS256, with a node's key, integration clients' and tokens acting for a user included.

## Plugin Routes

Each API plugin mounts its own routes under `/{plugin_shortname}`. They require authentication. The built-in `db_size_info` plugin answers `GET /db_size_info/` with each table's size, to global admins only.

## Realtime & WebSockets `/ws`

DMART pushes live updates over WebSocket connections. A built-in notifier plugin broadcasts entry changes to subscribed clients.

GET `/ws`

Opens an authenticated WebSocket connection for realtime notifications. The client names itself by a ticket (`/ws?ticket=…`), an `Authorization: Bearer` header, the `auth_token` cookie, which is not taken from a cross-site browser handshake (one whose `Origin` is neither this host nor listed in `ALLOWED_CORS_ORIGINS`), or a `token` query param, which proxy logs keep. POST `/ws/ticket`, signed in, answers a `ticket` good for one connection within 30 seconds (`expires_in`). A token from `/oauth/token` is refused (`403`). The handshake is refused with HTTP `401` if the token is invalid, the user is inactive, or the session has been revoked, and an open socket is closed when its session ends. A socket is not cut at `REQUEST_TIMEOUT`. At most 64 sockets per client address and 4,096 in all; past either, or past 30 client messages in 10 seconds, the socket is closed. A server that starts to stop ends every open socket at once, so a restart does not wait for WebSocket clients; a client reconnects to reach the new process.

After connecting, the client subscribes by sending a `notification_subscription` message with at least `space_name` and `subpath`. Subscribing needs `view` there, and the server answers with a `notification_subscription` message whose `status` is `success` or `failed`; a `notification_unsubscribe` message drops every subscription. DMART builds a channel name of the form `space:subpath:schema:action:state`, defaulting any omitted segment to the `__ALL__` wildcard. The realtime notifier plugin then broadcasts every matching CRUD event to subscribed clients, each judged when the event is sent: a subscriber hears only of the records it may read, and of an attachment only when it may also read the record the attachment hangs off.

```
// client -> server: subscribe (omit fields to wildcard them)
{
  "type": "notification_subscription",
  "space_name": "data",
  "subpath": "/tickets",
  "schema_shortname": "ticket",   // optional -> __ALL__
  "action_type": "update",         // optional -> __ALL__
  "ticket_state": "open"           // optional -> __ALL__
}
// -> channel "data:/tickets:ticket:update:open"

// server -> client on connect
{ "type": "connection_response", "message": { "status": "success" } }

// server -> client on a change
{ "type": "notification_subscription",
  "message": { "title": "updated", "space": "data", "subpath": "/tickets",
               "shortname": "t_1001", "action_type": "update",
               "owner_shortname": "jdoe" } }
```

`title` is always `updated`; `action_type` says what happened, and `owner_shortname` names the user who made the change.

- **Subpaths.** A subscription's `subpath` is used exactly as sent, and events are published on subpaths with a leading slash and no trailing one: subscribe to `"/tickets"`, since `"tickets"` and `"/tickets/"` hear nothing. An event is published on every folder above it too, so `"/a"` hears changes anywhere under `/a`.
- **The space root is never published.** A subscription to `"/"` hears nothing, and a change to an entry at the root of a space notifies no one.
- **One socket, one subscription.** A user holds one socket: a new connection closes the old one. A new `notification_subscription` replaces the previous one.
- **One instance.** Notifications reach only the clients connected to the instance that handled the write.

POST `/send-message/{user}`

Sends a message to a specific connected user. Global admins only.

POST `/broadcast-to-channels`

Broadcasts a message to subscribers of one or more channels. Global admins only.

```
POST /send-message/jane
{ "type": "note", "message": { "text": "Your export is ready" } }

POST /broadcast-to-channels
{ "type": "note", "channels": ["shop:/orders:__ALL__:__ALL__:__ALL__"],
  "message": { "text": "Orders close at 18:00" } }

// both answer { "status": "success", "message_sent": true }, false when no one was connected to hear it
// the client receives { "type": "note", "message": { ... } }
```

GET `/ws-info`

Returns information about active WebSocket connections. Global admins only.

## Model Context Protocol `/mcp`

DMART ships a built-in **MCP server** (Streamable HTTP transport; MCP 2026-07-28, 2025-11-25, 2025-06-18 and 2025-03-26, on the one endpoint, chosen per request) so AI agents can query and mutate entries as tools. It is **off by default** — set `ENABLE_MCP=true` to expose it; otherwise `/mcp` and the OAuth 2.1 endpoints are unmapped and answer `INVALID_ROUTE` (HTTP 404). All requests are authenticated — the caller's JWT flows through to each tool handler. A client of 2025-11-25 or older opens a session with `initialize` and sends its `Mcp-Session-Id` header on every later request; a 2026-07-28 client has no session, and each of its requests says what it needs. Pair it with the OAuth 2.1 Authorization Server for automatic client onboarding. Its sign-in form takes a password, then, for an account with a security key or an authenticator app, the key, the app's code or a recovery code, as the OpenID Connect form does, and offers [key-only sign-in](#key-only-sign-in). Accounts of type `admin`, and any account that holds a global admin's grant (the built-in `dmart` included), are refused, one with a key or an app after that step, and `/oauth/token` refuses their codes and refresh tokens (`invalid_grant`); an integration signs in as a `bot` account. `/mcp` itself answers `403` to such an account whatever token it brings, a session token from `/user/login` pasted into a client included. It checks on every request, and an open event stream ends within about half a minute of its account becoming one. `/mcp` takes only an `Authorization: Bearer` token (`401` otherwise). A token from `/oauth/token` works only on `/mcp`, `GET /user/profile` and `POST /user/logout`.

- **Protocol versions.** A POST is served as 2026-07-28 when its `params._meta` names `io.modelcontextprotocol/protocolVersion` or its `MCP-Protocol-Version` header says `2026-07-28`; an `initialize` never is. `initialize` answers the version a client asks for when it is 2025-11-25, 2025-06-18 or 2025-03-26, else 2025-11-25, and is not refused for its header. After it, a request without the header speaks its session's version. A POST whose header or `_meta` names a version DMART does not speak answers `400` with the JSON-RPC error `-32022`, whose `data` holds the `supported` versions and the `requested` one; `GET` and `DELETE /mcp` answer such a header `400` with a text listing the versions. From 2025-06-18, a tool's JSON result also comes as `structuredContent`, beside the text.
- **2026-07-28 requests** need no `initialize` and get no `Mcp-Session-Id`, so any node answers any of them, and a restart loses only a call in flight. Each POST sends `MCP-Protocol-Version: 2026-07-28`, `Mcp-Method` with its method, and, for `tools/call` and `resources/read`, `Mcp-Name` with the tool's name or the URI (a value outside printable ASCII as `=?base64?<its UTF-8 in Base64>?=`). Its `params._meta` names the same `io.modelcontextprotocol/protocolVersion`, carries `io.modelcontextprotocol/clientCapabilities` (`{}` for none), and may carry `io.modelcontextprotocol/clientInfo`. A header missing, or differing from the body, answers `400` with `-32020`; `_meta` without client capabilities, `400` with `-32602`. The methods are `server/discover` (the versions, the capabilities and the `instructions` that `initialize` gives the older revisions), `tools/list`, `tools/call`, `resources/list`, `resources/templates/list`, `resources/read`, `skills/list`, `skills/get`, `subscriptions/listen` and `ping`, which answers an empty result; any other answers `404` with `-32601`. Each result carries `resultType` and, in `_meta`, `io.modelcontextprotocol/serverInfo`. The lists, `server/discover`, `skills/get` and the skill's pages carry `ttlMs: 3600000` and `cacheScope: "public"`; a read of data, `ttlMs: 0` and `"private"`.
- **Discovery.** A request to `/mcp` without a valid token answers `401` with `WWW-Authenticate: Bearer realm="dmart-mcp", resource_metadata="<base>/.well-known/oauth-protected-resource"`, which starts a client's OAuth discovery.
- **`JWT_ISSUER`.** The base of the `/.well-known/oauth-*` and `/oauth/*` URLs is the first of `JWT_ISSUER`, `OIDC_ISSUER` and `APP_URL` that is an absolute `http(s)` URL, else the request's host. Under a path prefix, set it to the public base URL (e.g. `https://host.example/dmart`). DMART then answers the discovery documents both at their bare names and where RFC 8414 and RFC 9728 put them for an issuer with a path, and where MCP clients look: `/.well-known/oauth-authorization-server/dmart`, and `/.well-known/oauth-protected-resource/dmart/mcp` (or `/dmart`). Any other path after the name is a 404. Every token carries it as `iss`, so changing it invalidates every token already issued.
- **Registered clients** (`/oauth/register`) are kept in memory and lost on restart. One that has completed no sign-in within 15 minutes is dropped; one that has, 24 hours after its last sign-in. Each may register at most 8 redirect URIs. A redirect URI uses `https`, or `http` on a loopback host (`localhost`, `127.0.0.1`, `::1`). At most 64 clients are kept per client address and 4,096 in all; past either, a registration drops the least recently used, unused ones first.
- **The sign-in form** (`/oauth/authorize`) carries a one-time token that must match a `SameSite=Strict` cookie it sets, so a page on another site cannot post it; a form left open past 15 minutes asks to sign in again. An account with `force_password_change` set is refused there with a page asking it to choose its own password in DMART first, and `/oauth/token` refuses its code and its refresh token alike (`invalid_grant`, "password change required").
- **Requests.** `/mcp` takes only a bearer token, never the cookie. A request whose `Origin` is not in `ALLOWED_CORS_ORIGINS`, `APP_URL`, `OIDC_ISSUER` or `JWT_ISSUER` (nor loopback on both sides) answers 403. A POST must be `application/json` (415 otherwise) of at most 2 MB (413), and one of 2025-11-25 or older naming an `Mcp-Session-Id` the server does not hold for the caller answers 404. An unknown `resource_type`, `type` or `sort_type` in a tool call is a tool error.
- **Refresh tokens** come only from `/oauth/token`; `/user/login` issues none. Each is single-use and works only for the client it was issued to: a refresh answers a new access token and a new refresh token, and a spent one sent again ends the session its successor opened (`invalid_grant`). It lasts `JWT_REFRESH_DAYS`, and the chain ends `SESSION_MAX_LIFETIME_SECONDS` (30 days by default) after the first sign-in. The refresh of an admin account, or of one holding a global admin's grant, is refused.
- **Sessions** live in the process's memory, at most 32 per user and 1,024 in all, and a `subscriptions/listen` stream counts as one: an `initialize` or a `subscriptions/listen` past either limit ends the session idle longest, preferring one with no open stream. A session with no open stream and no request for 2 hours is ended too.
- **One stream per session.** A second `GET /mcp` on a session takes over from its open stream: the newer stream receives everything still queued, including a message the older one had not finished sending, and the older one ends. Ending a session (`DELETE /mcp`, eviction, the idle sweep) ends its stream at once, so the session limits bound the open streams too. A stream whose write is stuck for 10 seconds is ended; what it had not sent waits for the next one. A server that starts to stop ends every open stream at once, so a restart does not wait for MCP clients; since sessions live in memory, a client starts a new session with the new process, and a 2026-07-28 client listens again.
- **Change notices.** Each session gets, on its SSE stream, `notifications/resources/updated` for every create, update, delete and progress-ticket, with the record's `dmart://` URI, the `action`, the `owner` (the user who made the change) and the `resource_type`. A session hears only of the records its user may read when the notice is sent, and of an attachment only when the user may also read the record the attachment hangs off. A 2026-07-28 client hears them on a `subscriptions/listen` stream.
- **`subscriptions/listen`** (2026-07-28) is a POST answered with an SSE stream. `params.notifications.resourceSubscriptions` lists up to 64 `dmart://` addresses, and the stream hears of a change at one of them or below it: `dmart://shop` for the whole space, `dmart://shop/orders` for that folder. It opens with `notifications/subscriptions/acknowledged`, naming the addresses it took, then sends each `notifications/resources/updated` as a session's stream does, with the listen request's `id` as `io.modelcontextprotocol/subscriptionId` in `_meta`. It offers no list-change notices. It ends when the client goes, when its token stops counting, or when the server stops, and unless the client went, it ends with the listen request's result.
- **Behind a proxy**, `/.well-known/*` must reach DMART as well as its prefix, and the SSE streams must not be buffered. DMART sends `X-Accel-Buffering: no`, which nginx honours; Caddy needs `flush_interval -1`.

POST `/mcp`

Sends a JSON-RPC MCP request (initialize, list/call tools, etc.).

A session starts with `initialize`. Its answer carries an `Mcp-Session-Id` header, which every later request sends back:

```bash
curl -i -X POST "$DMART/mcp" -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" \
  -d '{ "jsonrpc": "2.0", "id": 1, "method": "initialize",
        "params": { "protocolVersion": "2025-11-25", "capabilities": {},
                    "clientInfo": { "name": "curl", "version": "1" } } }'

curl -X POST "$DMART/mcp" -H "Authorization: Bearer $TOKEN" -H "Mcp-Session-Id: <id>" \
  -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" \
  -d '{ "jsonrpc": "2.0", "id": 2, "method": "tools/call",
        "params": { "name": "dmart_query",
                    "arguments": { "space_name": "shop", "subpath": "/orders", "limit": 5 } } }'
```

A 2026-07-28 client sends the same call with no session, naming its version and capabilities in the request itself:

```bash
curl -X POST "$DMART/mcp" -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2026-07-28" -H "Mcp-Method: tools/call" -H "Mcp-Name: dmart_query" \
  -d '{ "jsonrpc": "2.0", "id": 1, "method": "tools/call",
        "params": { "name": "dmart_query",
                    "arguments": { "space_name": "shop", "subpath": "/orders", "limit": 5 },
                    "_meta": { "io.modelcontextprotocol/protocolVersion": "2026-07-28",
                               "io.modelcontextprotocol/clientCapabilities": {},
                               "io.modelcontextprotocol/clientInfo": { "name": "curl", "version": "1" } } } }'
```

GET `/mcp`

Opens the server-sent-events (SSE) stream for the MCP session, replacing the one already open. It takes the `Mcp-Session-Id` that `initialize` returned. Without one it answers `405`, the MCP spec's "no stream here", and the client carries on over POST. An id the server does not hold for the caller (unknown, ended, lost in a restart, or another user's) answers `404`, and the client initializes again. A request with `MCP-Protocol-Version: 2026-07-28` answers `405`: that revision opens no stream here, and `subscriptions/listen` takes its place.

DELETE `/mcp`

Terminates the current MCP session. A request with `MCP-Protocol-Version: 2026-07-28` answers `405`, since that revision has no session to end.

### Available tools (24)

The MCP server exposes these tools to agents. Every tool runs under the caller's JWT, through the code its REST route runs, so DMART's permission model is enforced identically to the HTTP API — there is no admin escape hatch. What only a global admin may do, such as a zip import or export and the health checks, has no tool, since `/mcp` refuses admin accounts.

| Tool | Purpose |
|---|---|
| `dmart_me` | Return the authenticated caller's profile. |
| `dmart_spaces` | List the spaces in which the caller holds a `view` or `query` grant, as `type: spaces` does on `/managed/query`. |
| `dmart_ontology` | A space's map in one call, as the caller may read it: its schemas (their fields, the required ones, and the fields that link to a folder's entries through `x-dmart-lookup`), its folders (which types, schemas and workflows each takes), its workflows (each state's actions, the roles they are open to, and which need a resolution or a person), its saved queries with their parameters, and its [metrics](#metrics), with what each counts and may be cut by, each with its owner. At most 200 of each; a part cut short is named in `truncated`. |
| `dmart_query` | Search / list entries. A search the server cannot run is a tool error giving the reason REST gives with its 400. Results are hard-capped at **50** records per call; without a `limit` it returns `DEFAULT_QUERY_LIMIT`. Page past them with `offset` (the next page starts at `offset` + `limit`), giving a `sort_by` and `sort_type` so pages don't overlap. `retrieve_json_payload: true` adds each entry's payload body (off by default; bodies can be large), and `exact_subpath: true` leaves out the subpath's subfolders. `type: "aggregation"` counts and sums instead, with `aggregation_data` as `/managed/query` takes it (`group_by`, `reducers`, `load`), under the caller's permissions and row filters: `{"group_by": ["@payload.body.status"], "reducers": [{"reducer_name": "count", "alias": "n"}]}` answers one record per status, its value under `payload_body_status` (a group-by field with its dots made underscores) beside `n`, up to 500 groups per call. |
| `dmart_read` | Read a single entry (metadata + payload), by its address or by its `uuid` or `slug` alone. |
| `dmart_schema` | Fetch a schema definition for a space/subpath. |
| `dmart_create` | Create a new entry. `resource_type` must be an entry type: a space, user, role, group, permission or attachment type is refused. The answer names the entry, with its `uuid` and `revision`. |
| `dmart_update` | Update / patch an existing entry, of an entry type as for `dmart_create`. A `revision` in the patch writes only over that revision. The answer carries the `revision` the update produced. |
| `dmart_delete` | Delete an entry. A client that can ask the person is made to, whatever `confirm` says; one that cannot must pass `confirm: true`, or is refused (see **Confirmations** below). Folders take an optional `force` flag to cascade-delete non-empty contents. A `revision`, the entry's as read, deletes it only while it is still at that revision. |
| `dmart_history` | Retrieve the change history of an entry. It needs `view` or `query` on `history` at the entry's folder, as a `history` query does; without it the tool returns no changes. |
| `dmart_download` | Download the raw payload / attachment of an entry. An attachment the caller may not read answers the tool error `attachment not found`, as a missing one does. |
| `dmart_semantic_search` | Natural-language vector search (requires pgvector + an embedding provider, same as `/managed/semantic-search`). Takes the same `mode`: `"hybrid"`, with `space_name`, adds the word search; and the same `search` and `facets`. |
| `dmart_sql` | One read-only SQL `SELECT` over SQLite, CSV and JSON Lines datasets, taking `space_name`, `assets` (datasets or folders), `sql`, `params` and `limit` as [`/managed/data-asset/query`](#sql-over-sqlite-datasets) does, and answering its columns and rows as JSON. Needs `DATA_ASSET_SQL`; without it the tool answers an error. |
| `dmart_dataset_schema` | A dataset's tables and views, their columns and types, and each table's row count, from `space_name`, `subpath` and `shortname`. Needs `DATA_ASSET_SQL`. |
| `dmart_execute` | Run a saved query (a `query`, `report`, `api`, `sql_query` or [metric](#metrics) entry) by its address, with `params` filling its parameters, as `/managed/execute` does. Rows are capped at 50, 500 for an aggregation, and its `jq_filter` applies. |
| `dmart_progress` | Take a ticket's next workflow step, as `/managed/progress-ticket` does: an `action` its current state offers the caller's roles, with `resolution` and `comment` when needed and an optional `revision`. A step marked `human_only` is taken only when the person confirms it in their own client (see **Confirmations** below and [Tickets](/tickets)). |
| `dmart_attach` | Attach a comment, reply or reaction (`body`, stored at `payload.body.body` as cxb and catalog store it), a JSON fragment (`payload`) or a file (`content_base64` and `file_name`, within `MAX_UPLOAD_SIZE_MB`) to an entry. One of the same type at the same shortname is updated in place. |
| `dmart_move` | Move or rename an entry, to another subpath, shortname or space, with its attachments and history, as `/managed/request`'s `move` does. A `revision` moves it only while it is still at that revision. |
| `dmart_assign` | Hand an entry to another owner or owner group, as `/managed/request`'s `assign` does; it changes nothing else. A `revision` as for `dmart_move`. |
| `dmart_share` | Share an entry with one user, or stop: `user_shortname`'s line in the entry's ACL gets `allowed_actions` and `denied` (each replacing that line's list), or goes with `remove: true`; give one or the other. Everyone else's lines are written back as read. It is an `update_acl` request, so it needs `update` on the entry and grants only what the caller may grant (see [ACL Evaluation](/access-control#1-acl-evaluation-short-circuit)). It asks the person first, as `dmart_delete` does. It writes only over the revision the tool read, or the `revision` given, so a change made since is refused. On 2026-07-28 the person's yes is for the entry at the revision it was asked about: a change made before the yes comes back asks them again. The answer names the entry, with `status` `shared`, `unshared`, `unchanged` (no line to remove) or `cancelled`. |
| `dmart_lock` | Lock an entry for the caller while the agent edits it, as `PUT /managed/lock` does: for `LOCK_PERIOD` seconds, with `lock` or `update` on the entry; locking it again extends the caller's own lock. `resource_type` defaults to `content`; give `ticket` for a ticket. While it holds, other accounts' writes are refused. Locking an entry another account holds is a tool error naming the holder. The answer carries `locked_by` and `lock_period`. |
| `dmart_unlock` | Release a lock, as `DELETE /managed/lock` does: the caller's own at once; another account's needs `unlock`. It takes no `resource_type`, and answers `status: "unlocked"`. |
| `dmart_csv_export` | A query's records as CSV text, as `/managed/csv` does, from `dmart_query`'s arguments: up to `MAX_QUERY_LIMIT` rows and 5 MB of text. |
| `dmart_csv_import` | Create entries from CSV text, one per row, each checked against `schema_shortname`, as `/managed/resources_from_csv` does; with `is_update`, update the entries the rows name. It answers how many were saved and which rows failed, and takes at most `MAX_UPLOAD_SIZE_MB`. |

**Hints.** Every tool carries a `title` and `annotations`: `readOnlyHint`; for a tool that writes, `destructiveHint`, whether its writes may overwrite or remove; `idempotentHint`; and `openWorldHint: false`. A client may use them to decide what to ask before a call. DMART's permissions decide what a call may do.

**Confirmations.** `dmart_delete`, `dmart_share` and a `human_only` step of `dmart_progress` ask the person in their own client when it takes form-mode elicitation (`elicitation: {}` or `{"form": {}}` among its capabilities), whatever `confirm` says. Any answer but an accept with `confirm: true` is a no: a delete or a share then answers `status: "cancelled"`, and a step is a tool error. A client that cannot ask must pass `confirm: true` to `dmart_delete` and `dmart_share`, and cannot take a `human_only` step.

- **On 2025-11-25 and older,** the question goes out as `elicitation/create` on the session's open stream, and the client posts the answer back on the same session. A session with no open stream counts as a client that cannot ask.
- **On 2026-07-28,** the call answers at once, and nothing is written yet. Its result has `resultType: "input_required"`, one question under `inputRequests.confirm` (`method: "elicitation/create"`, with `params` holding `mode: "form"`, a `message` and a `requestedSchema` of one boolean, `confirm`), and a `requestState`. The client asks the person and sends the same `tools/call` again, with the same arguments, the answer as `params.inputResponses.confirm`, and `params.requestState` as it came. The state is signed for the account, the tool, its arguments (less `confirm`) and the question (for `dmart_share`, the question about the entry at its revision then; for a `human_only` step, about the ticket at its revision then, so an answer sent again after the step was taken asks the person again), and lasts 10 minutes. One for another call, or past its time, gets the question again; one DMART did not sign, or signed for another account, is a tool error. Every node holds the key that signs it, so the answer may reach any node.

```
// the first call's result
{ "resultType": "input_required",
  "inputRequests": { "confirm": { "method": "elicitation/create",
    "params": { "mode": "form", "message": "Confirm delete of shop/orders/order_3 (content)? This action cannot be undone.",
                "requestedSchema": { "type": "object", "required": ["confirm"],
                  "properties": { "confirm": { "type": "boolean",
                    "description": "Whether to proceed with the deletion." } } } } } },
  "requestState": "<state>" }

// the call sent again: the same name and arguments, and in params
"inputResponses": { "confirm": { "action": "accept", "content": { "confirm": true } } },
"requestState": "<state>"
```

**The call log.** With `MCP_CALL_LOG` on, the default, each tool call, reads included, writes a history row on the caller's user record (`management:/users/<shortname>`), which only an admin reads. Its diff is `{"mcp_call": {"old": null, "new": {…}}}`: the tool, its arguments, the outcome (`success`, `tool_error`, `internal_error`, or `input_required` for a 2026-07-28 call that asked the person first), any error, `duration_ms`, how many records it returned or the address it wrote, and the client's name and version: the session's on 2025-11-25 and older, the `clientInfo` in `_meta` on 2026-07-28 (left out when it names none). In the arguments, a string longer than 256 characters is kept as its length and the start of its SHA-256, and a value under a name holding `password`, `secret`, `token` or `otp` is hidden. A row that fails to be written never fails the call. [`dmart prune-mcp-calls`](/cli#28-prune-mcp-calls) removes old rows.

**Limits.** `dmart_download` refuses a payload over 5 MB, and returns text (`text/*` and JSON) as UTF-8 and anything else as base64. `dmart_history` returns the newest changes first, at most 50 (`DEFAULT_QUERY_LIMIT` unless `limit` says otherwise). On a session, a confirmation waits up to 2 minutes for the client's answer. A session's SSE outbox holds 256 messages, and past that drops the oldest.

### Resources

`resources/read` takes `dmart://` URIs:

| URI | Reads |
|---|---|
| `dmart://spaces` | Up to 50 spaces in which the caller holds a `view` or `query` grant. |
| `dmart://<space>` | Up to 50 entries at the space's root. |
| `dmart://<space>/<subpath>/` | Up to 50 entries under the subpath. The trailing slash marks a listing. |
| `dmart://<space>/ontology.json` | The space's map, as `dmart_ontology` answers it. No shortname holds a dot, so it is no entry's address. |
| `dmart://<space>/<subpath>/<shortname>` | The entry of that shortname, of any type, at exactly that subpath, with its body; never one of the same name in a folder below. A `?…` suffix is part of the shortname. |

`resources/list` returns `dmart://spaces` and the agent skill's pages, and `resources/templates/list` offers `dmart://{space}/ontology.json`.

**The agent skill.** A client learns how to use DMART from the server itself, with nothing to install:

- **`instructions`** in the `initialize` answer, and in `server/discover`'s on 2026-07-28: a short text with the rules that trip a model most often (how records are addressed, paging, the search syntax, shortnames, the management space, partial failures) and where the full guide is. It tells an agent to start in a space it does not know with `dmart_ontology`, to answer "how many" with a metric and name it, to use a saved query over a count of its own, to say when nothing defines what it was asked, and to propose a `human_only` step rather than take it. Clients that support it put it in the model's context.
- **The skill as resources:** `dmart://skill/SKILL.md` (rules and recipes) and `dmart://skill/references/<page>.md` (these documentation pages), read with `resources/read` as `text/markdown` by any signed-in caller. They are the [agent skill](https://dmart.cc/skill/dmart.zip) built for the release that serves them and kept inside the binary, so they need no network. Its build note names the release it describes.
- **The Skills extension** (`io.modelcontextprotocol/skills`, which `server/discover` names) on 2026-07-28: `skills/list` names one skill, `skill://dmart/SKILL.md`, with its frontmatter (`name`, `description`) and each of its files' `uri`, `digest` (`sha256:` and hex) and `size`; `skills/get` with that `uri` answers the same entry, and any other `uri` a JSON-RPC error. `resources/read` takes `skill://dmart/<file>` as it takes `dmart://skill/<file>`: they are the same files.
- Only a URI under `dmart://skill/` or `skill://dmart/` ending in `.md` names the skill; one that names no page answers a JSON-RPC error. No record's path ends in `.md`, so a space called `skill` is reached as any other, `dmart://skill/<subpath>/<shortname>`.

A deep technical overview of the DMART Access Control system. The system implements a hybrid model combining **Role-Based Access Control (RBAC)** for broad permissions and **Access Control Lists (ACLs)** for fine-grained, resource-specific overrides.

## Core Architecture

The access control logic is centralized in the `PermissionService` class. Data models are defined in `Dmart.Models.Core`.

### Key Components

**Permission** The atomic unit of access. Defines _what_ can be done on _which_ resources under _what_ conditions, and optionally which rows of them.

**Role** A named collection of Permission shortnames. Its `grantable_by` lists the roles whose holders may give it to a user.

**Group** A named set of users. Groups carry no roles: they matter for shared ownership (an entry's `owner_group_shortname` satisfies the `own_group` condition for its members), for query policies, and for a group's own `grantable_by`, which lists the groups whose members may add a user to it.

**User** The actor. Holds Roles directly; every signed-in user also gets the implicit `logged_in` role. Its `type` (`web`, `mobile`, `bot` or `admin`) decides how it signs in (see [Accounts and Sign-in](#accounts-and-sign-in)), and whether its grants on users, roles, permissions and groups count (see [The Management Space](#the-management-space)).

**ACL** Optional list embedded in a Resource that grants specific users specific actions, or denies them, before standard RBAC is consulted.

**Global admin** An account holding an active permission over `__all_spaces__` / `__all_subpaths__` that grants `view`, `create`, `update` and `delete` on every resource type (or at least on users, roles, permissions and groups), with no conditions, field limits or row filter. The bootstrapped `super_manager` permission is one. Only an account of type `admin`, the built-in `dmart`, an exempt account, or one holding that permission through an exempt role can be a global admin, since nobody else's grants reach users, roles, permissions and groups (see [The Management Space](#the-management-space)). Several rules below leave a decision to a global admin alone.

## The Authorization Algorithm

The `CanAsync` method is the gatekeeper. It evaluates requests based on the following precedence order:

```mermaid
graph TD
    A["Request: User, Action, Resource"] --> U{"Account active and<br/>not deleted?<br/>(anonymous skips this)"}
    U -- No --> O[Access Denied]
    U -- Yes --> D{"Item ACL names<br/>the user?"}
    D -- "action denied<br/>(not a global admin)" --> O
    D -- "action allowed" --> F[Access Granted]
    D -- "no ACL or no match" --> H["Load the user's permissions<br/>(roles + logged_in)"]
    H --> I["Determine context conditions<br/>(is_active, own)"]
    I --> J[Traverse path hierarchy]
    J --> K{"Permission matches<br/>action, type and path?"}
    K -- Yes --> L{"Conditions and<br/>field rules pass?"}
    L -- Yes --> F
    L -- No --> M[Continue traversal]
    K -- No --> M
    M --> N{"Every level<br/>tried?"}
    N -- No --> J
    N -- Yes --> O
```

## Detailed Evaluation Steps

### 1. ACL Evaluation (Short-Circuit)

Before evaluating roles, the system checks if the specific resource instance has an **Access Control List (ACL)** defined. An account that is inactive or deleted is refused before that, whatever an ACL says.

- **Check:** Per-entry `acl` list match. Each entry names a user, with the actions it is allowed and/or denied:

```json
{ "acl": [
  {"user_shortname": "alice", "allowed_actions": ["view", "update"]},
  {"user_shortname": "carol", "denied": ["query", "view"]}
] }
```

- **Logic:** Every entry naming the user counts. If any of them lists the requested action in `denied`, access is **refused at once**, whatever another entry or the user's roles allow, owner or not. Otherwise, if one lists it in `allowed_actions`, access is **granted at once**, and no grant's conditions, field limits or row filter apply. A request that names one user in several entries stores them as one.

- **Note:** ACLs are checked _before_ Roles, so a `denied` entry overrides any role. Only a global admin is exempt from a deny, so whoever writes an ACL cannot shut one out. A write a deny refuses answers as one of a record that is not there wherever the record's address alone would admit it and the caller cannot read the record; a caller that can read it is refused `NOT_ALLOWED` (see [What a Refusal Says](#what-a-refusal-says)).

- **Listings:** A deny of `query` or `view` also keeps the record out of listings: query pages and totals, counters, tags, aggregations, joins, CSV and ZIP / Parquet exports, live notifications, and the attachments and history that hang off it. An allow of `query` lists the record past the grants' types, conditions and row filters, in a folder where one of the caller's grants lets it list at all. In a folder where none does, a record shared by ACL opens by name only.

- **Writing an ACL:** An entry's ACL is set when it is created, or later with an `update_acl` request (MCP's `dmart_share` makes one), which needs `update` on the entry. It may hand out only what its writer holds: granting a user an action, or placing or lifting a deny, needs the writer to hold that action on the record through its roles, on a grant with no field limits or row filter. A writer the ACL itself denies an action can neither grant that action nor lift the deny. A global admin may write any ACL.

### 2. Permission Aggregation

If no ACL decides, the system compiles the user's effective permissions.

- **Source:** the user's Roles, plus the implicit `logged_in` role for every signed-in user. Inactive roles and permissions are skipped. The anonymous user also gets the `world` permission, once it holds at least one active role. What these reach in the management space is then limited (see [The Management Space](#the-management-space)).

- **Defaults:** A new install creates an empty `logged_in` role (attach a permission to it to grant it to every signed-in user, anywhere but the management space), and an inactive, credential-less `anonymous` user holding a `world` role. Its `world` permission grants nothing until its `subpaths` are filled in; it then lets anonymous callers `view` and `query` active `content`, `folder`, `media`, `json`, `schema` and `comment` records there. Later starts never change these rows once they exist.

- **The sample seed** (`dmart seed`) fills `logged_in` with grants, three of them on each user's own tree in the `personal` space. `access_personal` reaches the records inside the user's `private`, `protected`, `public`, `messages`, `inbox` and `notifications` folders (`personal:/people/<me>/…`): content, folders, media, tickets, comments and the like, but no users, roles, groups or permissions. `own_personal_folders` gives the user its own folder, `people/<me>`, and every folder beneath it: folders only, `query`, `view`, `create`, `update`, `delete` and `move`, nothing in another user's tree. `own_personal_root` lists the user's own folder in `personal:/people`: folders only, `query` and `view` under `own`, read-only so that nobody creates folders beside their own. The folders made for a new account belong to the account, whoever created it (see [resource_folders_creation](/plugins)), so `own_personal_root` lists them. Without `--force`, `dmart seed` leaves a role or permission that already exists as it is, so an install seeded before these grants existed adds them to its `logged_in` role by hand.

- **Storage:** Permissions are stored in the SQL database for fast lookup. Each server caches a user's resolved permissions for `AUTHZ_CACHE_TTL` seconds (60 by default); writing a role, group or permission clears that server's cache at once, and `GET /managed/reload-security-data` clears it by hand. `AUTHZ_CACHE_TTL=0` turns the cache off.

### 3. Contextual Conditions

The system determines the "state" of the request to match against Permission conditions.

- **`is_active`:** Set if the resource's `is_active` flag is True.

- **`own`:** Set if `resource.owner_shortname == user.shortname`: the owner by name, and only that.

- **`own_group`:** Set if `resource.owner_group_shortname` is in `user.groups`. Joining a group therefore widens only the grants that say `own_group`, the group every registrant joins (`USER_CREATE_DEFAULT_GROUP`) included.

  Neither is set for an account's own user record, whatever its `owner_shortname` or owner group says, and the anonymous user owns nothing, though anonymous submissions name it as their owner. A grant takes `own` or `own_group`, not both, since each of its conditions must hold: `/managed/request` refuses the pair, as it refuses a condition it does not know (`INVALID_DATA`), and two grants reach either. A grant stored with an unknown condition anyway, by an import or in the database, reaches nothing.

- **Owner groups.** A record's owner group hands it to the group's members wherever `own_group` applies, so a create may name as `owner_group_shortname` only a group its creator belongs to. Any other group needs `assign` at the record's address, through a grant with no row filter and no condition, since there is no record yet to judge them on (a global admin's carries neither); otherwise the create is refused with `NOT_ALLOWED`. A group that does not exist answers `OBJECT_NOT_FOUND`, asked only once the caller may name it, so a caller that may not learns nothing of which groups exist. The group judged is the one the record is written with, so the rule holds for an entry created from a CSV row, MCP or a plugin, for a user, role, group or permission created through `/managed/request`, and for an attachment create that names one. A `/public/submit` body field named `owner_group_shortname` is the submission's data, not an owner group. Moving a record to another owner group later, or out of one, needs `assign` on the record and holds both groups to the same rule: the caller must be in both the group the record leaves and the one it names, or hold `assign` there through a grant with no row filter and no condition (a global admin's carries neither). Otherwise it is refused with `NOT_ALLOWED` ("no assign access to change the owner group"). The group it names must exist; the group it leaves need not, so a record whose group was deleted can still be moved out of it. An entry moves through an [`assign` request](/entity-lifecycle#reassigning-ownership-assign), an attachment through an update.

### 4. Hierarchy Traversal & Global Wildcards

The system checks the record's folder and every folder above it, up to the space root. A permission on a folder therefore covers everything below it, and one on `/` covers the whole space. Listings agree: a grant lists at its own folder and every folder below it, and a grant on `/` lists the whole space, with its conditions and row filter applied in every folder.

`/space/folder/subfolder/resource`

**Traversal Order:** (a match at any level grants, so the order changes nothing)

1. Root: `space:/`

2. `space:/folder`

3. ...

4. The record's own folder: `space:/folder/subfolder`

For a folder record, the folder's own name joins the walk: the `subfolder` record, which sits at `/folder`, is also covered by a permission on `folder/subfolder`.

**Wildcard Checks:**

- `__all_spaces__` — As a `subpaths` key, grants access across all spaces.

- `__all_subpaths__` — As a whole subpath, grants access to any subpath. It also stands for one segment: each step of the walk is also tried with its second-to-last segment replaced by `__all_subpaths__`, so `people/__all_subpaths__/protected` covers `people/<any one name>/protected` and everything below it, in listings as in reads.

- `__current_user__` — Inside a subpath, stands for the caller's shortname (for example `people/__current_user__/protected`).

- `__current_user__owner__` — Inside a subpath, stands for the shortname of the account that created the caller, its user record's `owner_shortname`. It is one word, never `__current_user__` followed by `owner__`.

The two words are resolved the same way in a subpath and in a [row filter](#naming-the-caller-in-a-filter), for listings, reads and writes by name, and the permissions `/user/profile` reports. A word that stands for no one is not resolved, and a subpath holding one reaches nothing: either word for the anonymous caller or for a name of the form `__name__`, and `__current_user__owner__` for an account no one owns or one whose record names itself as its owner. `__current_user_groups__` belongs in a row filter only; a subpath that names it reaches nothing.

A permission's subpaths are compared without their leading and trailing slashes, and with `//` read as `/`, so `/orders/` and `orders` name the same folder. An empty list (`{"sales": []}`) names no subpath and reaches nothing, for listings as for reads; write `"/"` for the space's root.

### 5. Constraint Validation

When a matching Permission key is found, three checks must pass:

1. **Action Check:** Is `action_type` (e.g., `view`, `create`) in the permission's `actions`, and the resource type in its `resource_types`?

2. **Condition Check:** Does the Permission require conditions (e.g., `own` or `own_group`)? If yes, does the current Context satisfy them?

3. **Field Check:** For `create` and `update` only:

   - **Restricted Fields:** Ensures the request writes no field listed in `restricted_fields`, nor any field below one (`payload.body` covers `payload.body.price`). An update also counts every stored field it would delete, such as the fields of a body sent as `[]`. A field of the objects in an array (`payload.body.items.price`) is each element's field (see [Review Statuses](#review-statuses--allowed-field-values)).

   - **Allowed Values:** Checks if the values being assigned to fields match `allowed_fields_values` (see [Review Statuses](#review-statuses--allowed-field-values)).

A permission that fails a check is passed over, and the next one is tried. A permission with a row filter adds one more test when a stored record is read or written by name, and on the record a create or update would leave (see [Row Filters](#row-filters)).

### 6. User Profile Protection

Users edit themselves through `POST /user/profile`, not through their permissions: an account never owns its own user record, and nobody changes their own sign-in or access fields through `/managed/request` (see [Managing User Accounts](#managing-user-accounts)). For an account whose grants reach the management space (see [The Management Space](#the-management-space)), a grant on its own record lets `/managed/request` change it, held as `/user/profile` is, a global admin aside. The profile endpoint changes the display name, description, language and payload, and the password only against the current one; email and phone change through `POST /user/verify-contact`. The `USER_PROFILE_PAYLOAD_PROTECTED_FIELDS` setting names payload fields a user may not set on their own account: on the profile, at self-registration, or on their own record through `/managed/request` (`PROTECTED_FIELD`); one sent back with the value it holds is accepted. `USER_PROFILE_PAYLOAD_EDITABLE_FIELDS`, when set, names the only ones they may set there, so a field added to the user schema later is protected until it is listed. Nor does a user set their own tags: sign-up ignores a registrant's `tags`, as it ignores `roles` and `groups`, and a change to them on their own record answers `PROTECTED_FIELD`, though a record posted back with its tags unchanged is accepted. Only an admin tags an account.

Nor does a user choose their record's payload schema, which decides how its payload is checked. A user's own request that names a `schema_shortname` other than the one the record has, sends an empty one, or changes the payload's `content_type` is refused with `PROTECTED_FIELD` (210): on `/user/profile`, at `/user/create`, and on their own record through `/managed/request`, a global admin aside. A record with no schema may take only `USER_PAYLOAD_SCHEMA`, which every self-registered account gets when it is set; while it is empty, only an admin gives a user a schema. An account a code sign-in creates has no payload body, so nothing is checked then: its first profile save that brings one is checked against the schema in full, required fields included. The account's create event carries the schema, so a plugin filtered on it hears the sign-up.

## Permission JSON Structure

Permissions are defined as JSON objects. Understanding these keys is critical for configuring access.

| Key | Type | Description |
|---|---|---|
| `subpaths` | `Dictionary<string, List<string>>` | **Target Scope.** Maps Space names to subpaths. A subpath covers that folder and everything below it; `/` covers the whole space. Use `__all_subpaths__` for any subpath, and `__all_spaces__` as the key for every space. An empty list reaches nothing. `/managed/request` refuses a value that is not an object mapping each space to a list of strings (`INVALID_DATA`). |
| `resource_types` | `List<string>` | **Target Resources.** The types of objects this permission applies to — one or more resource types (see [Allowed Values](#allowed-values) below). An empty list applies to _all_ types. |
| `actions` | `List<string>` | **Allowed Operations.** What the user can do — one or more of the 11 action types (see [Allowed Values](#allowed-values) below). An empty list grants nothing. |
| `conditions` | `List<string>` | **Contextual Requirements.** `is_active`, with `own` or `own_group` or neither (see [Allowed Values](#allowed-values) below). An empty list = no conditions. |
| `restricted_fields` | `List<string>` | **Field Protection.** Fields that _cannot_ be modified in `create` or `update` requests. |
| `allowed_fields_values` | `Dictionary<string, object>` | **Value Constraints.** Enforces that specific fields can only take specific values. |
| `filter_fields_values` | `string` | **Row Filter.** A search, in the [query syntax](/query-search), that limits which records the permission covers, for reads and writes alike, and may name the caller (see [Row Filters](#row-filters)). Empty = every record in scope. |

### Allowed Values

These are the values DMART checks for. Other strings in `actions`, `conditions` or `resource_types` are stored as given, but never match anything.

#### Actions — the 11 operation types

| Action | Authorizes |
|---|---|
| `view` | Read a single entry's metadata and payload. |
| `query` | Search / list entries via the `/query` endpoint. |
| `create` | Create a new entry. |
| `update` | Modify an existing entry's metadata or payload, or set its ACL (`update_acl`). |
| `delete` | Remove an entry. Deleting a folder takes `delete` on every entry and attachment below it too, a global admin aside; one refused is `NOT_ALLOWED`, and nothing is deleted. |
| `attach` | Not checked by the server. Adding an attachment (comment, media, reaction, relationship) needs `create` on the attachment's own resource type at the entry's path. Reading one needs `view` or `query` on that type, and fetching one also needs `view` on the record it hangs off (see [Row Filters](#row-filters)). |
| `assign` | Change an entry's owner or owner group (the `assign` request). Also what changing an attachment's owner group takes, and what a create takes to name an owner group its creator is not in. |
| `move` | Move or rename an entry (the `move` request). It takes `move` and `update` where the entry is, and `create` where it goes. Moving a folder takes `move`, `update` and `create` for every entry below it too, and `update` and `create` for every attachment, a global admin aside; one refused is `NOT_ALLOWED`, and nothing is moved. A user's rename takes `update` on the account and `create` of an account under the new name, not `move`. |
| `progress_ticket` | Advance a ticket through its workflow states. |
| `lock` | Place a lock on an entry to block concurrent edits. `update` allows it too. |
| `unlock` | Release a lock another user holds. A holder releases its own lock without it. |

#### Conditions — the 3 contextual gates

| Condition | Requirement |
|---|---|
| `own` | The requesting user must own the entry by name: its `owner_shortname` equals the user. Never true for the user's own user record, nor for the anonymous user. |
| `own_group` | The entry's owner group (`owner_group_shortname`) must be one of the user's groups. Never true for the user's own user record, nor for the anonymous user. |
| `is_active` | The entry's `is_active` flag must be `true`. |

Conditions gate access to _existing_ entries, so the `create` and `query` actions are exempt from condition checks. A listing still returns only the rows a grant's conditions admit: active ones under `is_active`, the caller's own under `own`, its groups' under `own_group`. A grant that names a condition DMART does not know, or both `own` and `own_group`, lists nothing.

Owning a row does not list it on its own. A listing follows the grants as a read by name does: a row is listed only through a grant whose resource types and conditions admit it (an `own` grant lists the rows the caller owns by name, an `own_group` grant those its groups own, as a read by name counts them), or through an ACL that grants the caller `query`. A user's own user record is never listed through an `own` or `own_group` grant alone, and its attachments, a profile picture say, are listed only through a grant on user records that reaches it.

**The spaces listing** (`type: spaces` on `/managed/query` and `/public/query`, MCP's `dmart_spaces` and `dmart://spaces`) lists a space through an active grant that holds `view` or `query` and reaches something there, by the space's name or `__all_spaces__`, unless the space's ACL denies the caller `view` or `query`. A grant to `create` alone, such as a submission form's `world` grant, lists no space. Nor does a grant reach anything under an empty subpaths list, a subpath whose magic word does not resolve for the caller (an anonymous `world` grant on `people/__current_user__`), or a row filter that cannot be resolved. A query at a space's root is let in on the same terms when no grant admits it there directly. A space the listing shows the caller can also be read by name (`GET /managed/entry/space/...`, and `FetchSpaceAsync` in `Dmart.SqlAdapter`) and named as a relationship's target.

#### Resource types — what the permission targets

Any of the platform's [resource types](/data-model) may be listed. An empty `resource_types` array applies to **all** types. The full set, grouped:

**Identity** `user`, `group`

**Structure** `folder`, `space`

**Content** `content`, `schema`, `data_asset`, `csv`, `jsonl`, `sqlite`, `parquet`

**Workflow** `ticket`

**Social** `comment`, `reply`, `post`, `reaction`, `notification`, `share`

**Attachments** `media`, `log`, `relationship`, `alteration`, `history`, `lock`

**Management** `role`, `permission`, `acl`

**Extensions** `locator`, `json`, `plugin_wrapper`

## Row Filters

A permission's `filter_fields_values` is a search, written in the [query syntax](/query-search), that narrows the records the permission covers, for reads and writes alike:

- **Listings** return, of the grant's types, only the rows that pass it. Several grants on one type widen each other: a row is listed when any one of them lists it, and a grant with no filter or condition over the whole query lists every row.

- **A read by name** (`/managed/entry`, `/public/entry`, `byuuid`, `byslug` and the payload routes) is held to it too. When every grant that admits the `view` carries a filter, the record must pass one of them, or the read is refused as if the record were not there.

- **A write of a stored record** is held to it the same way, by the grants that hold the write's action: update, patch, assign, update_acl, delete, move, progress-ticket, lock and unlock of an entry; update and delete of a user, role, group or permission, and a user's rename; and update, delete and change of owner group of an attachment, judged by the record it hangs off (below). When every grant that admits the write carries a filter, the record must pass one of them, checked with one query against the stored row. This holds on every route: `/managed/request` with one record or many, CSV import, MCP, alterations, the multipart upload, and a hard self-delete, which leaves the records a delete request from the account would be refused.

- **A record the filters hide** from a caller that cannot read it answers exactly as the same write of a record that is not there (see [What a Refusal Says](#what-a-refusal-says)), and nothing in it changes. A lock of it answers as a lock of an empty address, reported taken, and takes no lease, which would hold off writers the caller cannot see; an unlock of it, as one of an address with no lock. A caller that can read the record, through a `view` grant without the filter say, already knows it is there: its write, lock or unlock is refused `NOT_ALLOWED`, and nothing changes. A field limit does not hide a record: one the action's grants reach, their limits aside, is refused `NOT_ALLOWED`, an answer that turns on what the caller sent.

- **A create or update may not leave the filter.** When only filtered grants admit a create, the record as it will be written (its owner, a ticket's initial state and the rest) must pass one of their filters; an update admitted that way must leave the record passing one. A caller held to `@payload.body.region:south` can neither create a `north` record nor turn a `south` one into `north`: either is refused with `NOT_ALLOWED` before anything is written. The record is judged by the same SQL that filters listings, on PostgreSQL and SQLite alike. A move is held to the filters of the `create` grants at its destination, and a user's rename likewise. Assign and progress-ticket are not: handing a record to someone else is what assign is for, and a grant filtered by state must still move a ticket out of that state.

- **Names still say a record exists.** A create under a name that a record hidden from the caller holds answers `SHORTNAME_ALREADY_EXIST`, and a create or update that would break a folder's `unique_fields` with a hidden record's values says so. Names and unique values are unique across the rows a caller cannot see as well, so this cannot be hidden.

- **Cost.** A caller admitted by a grant with no filter, an ACL allow, or global admin rights runs no row-filter query. A caller held to filters runs one per record judged, and one more for what a create or update would leave.

- **Attachments and history** follow the record they hang off: they are listed, and an attachment is read, only where that record would be. A grant's row filter narrows that record, not its attachments. An attachment's update, delete or change of owner group holds that record to the filters of the action's grants in the same way: a record they hide, or one that cannot be found, takes the attachment with it, answered as missing to a caller that cannot read the attachment and refused `NOT_ALLOWED` to one that can. Creating an attachment is judged at its own address. For a caller whose grants on the record it would hang off carry a row filter, that record must also be one the caller can read: a create under a record the filters hide, or under an address two records share, is refused with `NOT_ALLOWED`.

- **An attachment follows its record's ACL** on every read. Where the record it hangs off denies the caller `view` or `query` in its ACL, the attachment is refused: in listings, in `retrieve_attachments` on `/managed/entry` and `/public/entry`, on the payload routes, in an MCP download, in a [SQL query over datasets](/api-docs#sql-over-sqlite-datasets), and in WebSocket and MCP event notices. So is an attachment whose record's address two records share (a role created at `/users` under a user's name, say). A global admin is exempt, as from any deny.

- **An attachment also needs a grant of its own**, on top of that rule. Reading one, through `retrieve_attachments`, an `attachments` listing, `attachments_aggregation` or an attachment's history, takes a grant with `view` or `query` on the attachment's own resource type (`comment`, `media`, `reaction` and so on) at its subpath, held to that grant's conditions. An attachment whose own ACL denies the caller is left out. A `world` grant that names only `content` therefore shows visitors a public entry but none of its comments, reactions or media. A global admin reads every attachment.

- **Fetching an attachment needs `view` on its record**, with that grant's conditions and row filter, whatever the record's type: an entry's media, an attachment of a folder, a file on a user record. This holds on the payload routes, in `retrieve_attachments`, in an MCP download and for live notices. A listing asks only `query` on the record, so a reader with `query` on `content` and `view` on `media` sees an entry's media listed, and is answered not found when it fetches one.

- **History needs a `history` grant**, on top of reading the record. A diff holds a record's old values, even ones since removed from it, so a history query and MCP's `dmart_history` take a grant with `view` or `query` on the `history` type at the folder queried or above it; a query at a space's root needs the grant at the root. Without one, the query returns nothing, with no error. The events feed shows an event without one, but not the old and new values of its change, and its search does not reach them. The `history` grant's conditions narrow it: under `own` it reads the history of the records the caller owns, under `own_group` of those its groups own, and under `is_active` of active records only; in the events feed, the old and new values show only for those records.

- **Folders and spaces** are not held to a row filter. A filter narrows the records in a folder, and the folder is their container.

- **An ACL allow** on a record admits it whatever the filters say, in a listing too: a record whose ACL lets the caller `query` it passes them, as [`@acl_allows`](/query-search#acl_allows) does, in a folder the caller may list.

### Naming the Caller in a Filter

A filter may say `__current_user__`, the caller's shortname, and `__current_user__owner__`, the account that created the caller, as a subpath may. Both are resolved per caller wherever the filter applies: listings, reads and writes by name, and the permissions `/user/profile` reports. `@payload.body.parent_shortname:__current_user__` covers the accounts whose parent is whoever asks, and follows a change of parent at once.

A filter may also say `__current_user_groups__`: every group the caller is in, as alternatives. It is resolved in the same places, so one grant with `@payload.body.audience:__current_user_groups__` serves every group. A member of `sales` and `support` gets it as `@payload.body.audience:sales|support`, and reaches the records whose `audience` names either group, as a value or in a list.

A filter with a word that cannot be resolved takes the grant away whole: it lists nothing, a read through it is refused, a write of a stored record through it alone answers as for a record that is not there (or is refused `NOT_ALLOWED`, when another grant lets the caller read the record), a create through it alone is refused, and it is left out of the profile's permissions. A word is not resolved:

- for the anonymous caller, any of the words;
- for an account no one owns, or one whose record names itself as its owner, `__current_user__owner__`;
- for an account in no group, `__current_user_groups__`, which also stands for no one when any one of the caller's groups is a name the points below rule out;
- when the name has the form `__name__`, which every magic word and wildcard has;
- when the name would read as more than one value in the search grammar: one holding a space, `|`, `:`, `*`, `@`, `!`, `<`, `>`, `=`, a bracket, a brace, a quote or a backslash;
- when the name is one of the grammar's words, in any case: `null`, `true`, `false`, `or`, `and`. A user named `Null` would otherwise match every row without the field.

## What a Refusal Says

A write the caller may not make is refused in the same words whether or not its record exists, so a refusal does not tell the caller which records are there that it cannot read.

- **A record that is not there** is judged on its address alone, with no owner, `is_active` or ACL to lend it. A caller the address refuses gets `NOT_ALLOWED` ("no update access", "no move access", "not allowed to update attachment", …), as it would of a record that exists; one it admits hears the record is missing (`OBJECT_NOT_FOUND` or `SHORTNAME_DOES_NOT_EXIST`, or an empty success for a delete). This holds for update, patch, assign, update_acl, move and delete of an entry, update and delete of an attachment, update and delete of a user, role, group, permission or space, a dry-run delete included, and a user's rename. A CSV update row that names a missing entry reports `NOT_ALLOWED` to a caller without `update` there.

- **A record refused for what is stored** answers the same way to a caller that cannot read it. One whose ACL denies the caller the action, one stored with another type than the request names (a ticket where it says `content`), and one the write's row filters hide get what a missing record at that address gets, whenever the address alone would admit the write; only a caller the address refuses too hears `NOT_ALLOWED`. Nothing is written either way.

- **A record the caller can read** is refused `NOT_ALLOWED` instead. "Can read" is the judgement a read of the record by name gets, row filters and ACL included: a caller that can read the record already knows it is there, and answered as missing it would be misled (a delete would report success while the record stayed). It holds for every write above and for lock, unlock and progress-ticket, on `/managed/request`, `/managed/lock`, CSV imports and MCP alike. The read is judged only when a write is refused for what is stored, so an allowed write costs nothing more. A refusal by a condition (`own`, `own_group`, `is_active`) or a field limit stays `NOT_ALLOWED`, since a missing record is refused the same way. A global admin, whom no deny binds, and an ACL allow are unaffected.

- **Users, roles, groups, permissions and spaces are judged where they live.** Each is found by its shortname alone, so an update or delete of one, and a user's rename, is judged at its type's folder in the management space (`management:/users`, `/roles`, `/groups`, `/permissions`), or a space at its own root, whatever space and subpath the request names and whether or not it is there. An account stored outside the management space is judged at `management:/users` too. A space whose ACL refuses the caller its update or delete, where its address admits it, answers as a missing space ("space not found", or an empty success for a delete) only when its ACL also keeps the caller from reading it.

- **Creating a user, role, group or permission** through `/managed/request` is judged there too: it needs `create` at the type's folder in `management`, or global admin rights, whatever space and subpath the request names. The record is still stored where the request names (a pack may keep its permissions in its own space). A `create` grant elsewhere, such as one in the caller's own personal space, creates none of these, and a caller without the right hears `NOT_ALLOWED` whether or not the name is taken. A new account's ACL may hold only actions its creator holds in `management`, and a user's rename is judged as a create of the new name there.

- **Assign** checks `assign` on the record, and whether the caller may name the new owner group, before it looks up the new owner or owner group. **Unlock**, past releasing the caller's own lock, needs `lock`, `update` or `unlock` on the entry before it answers, and refuses alike whether the entry is locked, unlocked or missing.

- **A refused attachment payload**, on `/managed/payload` and `/public/payload`, is an empty 404, as a missing one is, and MCP `dmart_download` answers a refused attachment with the "attachment not found" error a missing one gets.

## The Management Space

The management space holds the accounts and the rows that grant access, so the server limits what grants reach there. The limits are applied where a caller's permissions are resolved, so every check, listing, search, history read and export follows them. There is no switch to turn them off; an exemption is the way to keep access.

- **What every caller holds reaches nothing in management.** That is whatever the anonymous caller holds (its roles and `world`), and a permission held only through `logged_in` or the sign-up default role (`USER_CREATE_DEFAULT_ROLE`). Through `__all_spaces__` such a grant still reaches every other space. A permission another of the caller's roles also grants counts as that role's. Data that every user reads, and its schemas, belong in a space of their own.

- **The management space is for admins.** A grant there counts only for an account of type `admin`, for the built-in `dmart` whatever its type, for an account listed in `MANAGEMENT_EXEMPT_ACCOUNTS`, and for the grants that come through a role listed in `MANAGEMENT_EXEMPT_ROLES` (the holder's other roles are not exempted with it). Any other account's grants reach nothing in management, whatever its roles say: it cannot read, list, search or change users, roles, permissions, groups or any other record there, nor their attachments and history, which are judged by the record they hang off, and a listing it makes there returns nothing but the core schemas. Its own user record is no exception: `/user/profile` is the way to it. Through `__all_spaces__` its grants still reach every other space. An ACL allow on a management record, or on what hangs off one, counts only for an account of type `admin`, the built-in `dmart` or an account in `MANAGEMENT_EXEMPT_ACCOUNTS`, in a listing as on a read by name: an ACL entry comes through no role, so a role exemption does not reach it. A deny still binds. Any other web, mobile or bot account holding `super_admin` still reaches every record outside management, but is not a global admin: exports, `/info` and the other decisions this page leaves to a global admin are not its.

- **Integration records are for admin-type global admins.** The records in `management/integrations`, of type `integration`, are the services DMART signs people in to or issues tokens for (see [Integration records](/api-docs#integration-records)). They count only for an account of type `admin` that is also a global admin. Any other account's grants that reach management, by naming it or `__all_spaces__`, lose the type, the built-in `dmart` and both exemptions included, so it cannot read, list or change them. The type is refused anywhere but that folder, the folder holds nothing else, and the records take no attachments. A client's `user` must be a bot that holds no global admin's grant, judged on its roles whatever its type cuts. The folder cannot be moved, and only those who manage the records delete it with them. An import brings them in only for such an account, or from the command line. A record's `access_check` lets its service ask whether the person using it may view entries in the spaces it lists, never `management`, so only these accounts decide which services may ask (see [Asking whether a person may view entries](/api-docs#asking-whether-a-person-may-view-entries)). Every start creates the folder and the `integration` schema, and adds the type to `super_manager`'s grant when that grant lists types.

- **Every signed-in account reads the core schemas** in `management:/schema`: `meta_schema`, `folder_rendering`, `workflow`, `query`, `report`, `api`, `sql_query` and `metric`, and the schema its own user record names. It reads no other schema there unless a grant says so, and this does not list the management space among its spaces. A `logged_in` grant on any of them, such as the `view_management_schema` some installs carry, reaches nothing in management like any other `logged_in` grant there, so `dmart check management` names it and removing it changes nothing.

- **Self-service needs no grant**, so it is unaffected: sign-in, `/user/profile`, password reset, codes and registration. So are the directory replica's feed, LDAP service accounts, the OpenID Connect provider, and the commands run on the host, such as `dmart check`, `dmart passwd` and `dmart import-ldif`. `dmart cli` is not one of them: it signs in as a user, and is held to these limits like any other client.

- **What a client is told** follows these limits too. The permissions map that `/user/profile`, `/user/permissions` and MCP return lists what the server allows, the core schemas included, so an app that builds its menus from it offers no screen the server then refuses. A grant on `__all_spaces__` held by an account the limits keep out is listed there per space, every space but management.

Both exemptions are comma-separated shortnames in `config.env`, empty by default (see [Settings](/settings#admin-accounts)). An exemption naming what every caller holds, `anonymous` in `MANAGEMENT_EXEMPT_ACCOUNTS` or `world`, `logged_in` or the sign-up default role in `MANAGEMENT_EXEMPT_ROLES`, stops the server from starting. At every start the server logs `MANAGEMENT_ADMIN_ONLY` with the roles whose grants in management count only for admins and that an account the rule limits holds, with how many hold each, by type, deactivated accounts apart; `dmart check management hard` says the same. A role only admins, `dmart` or exempt accounts hold limits nobody and is not named.

### Checking What an Instance Grants

`dmart access report` prints what an instance grants, as JSON with sorted keys and lists, so two reports compare line by line. It only reads, and it reads no user but `anonymous`, whose roles decide what the public reaches. `GET /info/access` (global admins only) returns the same report from the running server. Ask each node when nodes may differ, since a node's settings come from its service environment as well as its `config.env`.

| Section | What it holds |
|---|---|
| `settings` | The settings that decide who may sign up or sign in and what the public reaches, such as `sign_up_open` (`IS_REGISTRABLE` with at least one channel), `allowed_submit_models`, `registration_email_domains`, `email_contact_only_roles` and the two exemptions, and whether Google, Facebook and Apple sign-in are set up. No secret is shown. |
| `public` | The anonymous account's roles, and the permissions anonymous callers reach through them (with `world` once it holds an active one). |
| `signed_in` | The permissions every signed-in account reaches through `logged_in`. |
| `roles`, `permissions`, `groups` | Each row's access fields, with a checksum of them. |
| `spaces` | Each space, and whether it is active. |
| `warnings` | What the checks below find, each line led by the check's name. |

A checksum covers the access fields alone, with lists sorted: not the timestamps, uuid, owner or display name. The same grant has the same checksum on every instance.

To catch drift, save a report you have checked and compare later ones with it:

```bash
dmart access report > access-approved.json
dmart access report --compare access-approved.json
```

`--compare` prints a line for each setting that changed and each role, permission, group or space added, removed or changed, naming the fields that changed. It exits 1 if anything changed, 0 if nothing did ("No changes."), and 2 if it cannot read the saved report, so a cron job or a release checklist can run it. Two nodes, or a test instance and production, compare the same way. A saved report is how an admin keeps core roles such as `world` and `logged_in` in check.

`dmart check management`, and `GET /managed/health/{type}/management`, add these checks to the health checks; `hard` and `all` name the rows found:

| Check | Finds |
|---|---|
| `everyone_grant_in_management` | A grant anonymous callers, `logged_in` or the sign-up default role hold in management, which reaches nothing there. |
| `management_admin_only` | A role that is not exempt and reaches the management space, which therefore counts there only for admins, a grant on the caller's own record through `__current_user__` included, and that an account it limits holds: one not of type `admin`, not exempt and not `dmart`. `hard` counts those holders by type, deactivated accounts apart. A role only admins hold, such as `super_admin` on most instances, is not named; `dmart access report`, which reads no account, lists every such role. |
| `broad_user_read` | A grant that reads every user record: `query` or `view` on users with no condition, row filter or restricted field. A leak of the user list takes this shape. |
| `public_broad_grant` | A permission anonymous callers or every signed-in account reach that names `__all_spaces__`, `__all_subpaths__` or a space's root, or the `user`, `role`, `permission`, `group` or `history` type, or no type at all (every type). |
| `role_missing_permission` | A role naming a permission that does not exist. |
| `permission_missing_space` | A permission naming a space that does not exist. |
| `grant_at_space_root` | An active grant at a space's root, which lists the whole space. |
| `access_test_failed` | With `ACCESS_TESTS` set, an assertion of the access tests it names that does not hold, or a file there that cannot be read (see [Testing Access](#testing-access)). |
| `empty_subpaths_grant` | An active grant with an empty subpath list for a space, which reaches nothing. |

The `management` check also counts, once for the instance, records no request reaches, which `dmart access report` leaves out: `records_in_missing_space`, the entries, attachments, histories and locks of a space that no longer exists, and `access_records_outside_management`, the users, roles, permissions and groups whose space is not `management`. Roles and permissions are looked up by name whatever their space, so a stray permission a role names still grants. [`dmart prune-stray-records`](/cli#27-prune-stray-records) removes the ones nothing uses.

### Testing Access

`dmart access explain` says whether an account may do something, and why:

```bash
dmart access explain alice update shop /orders order_17
dmart access explain anonymous query shop /orders
```

It takes the actor (`anonymous` for the public), the action, the space and the subpath, then optionally a record's shortname and `--type <resource_type>` (by default the record's own type, or `content`). Its first line is the answer, `ALLOWED` or `REFUSED`, from the check the API itself makes: a read of the record by name, an update or delete of the stored record, another action on it, a create at a free address, or a listing of the folder. Below it is the working: the record's ACL entry for the actor, whether the actor is a global admin, which conditions the record meets for it, and each grant the actor holds, with the role that brings it and what it does there.

An access test states such answers in advance. It is a JSON file holding a list of assertions, or an object holding the list under `assertions`:

```json
{"assertions": [
  {"name": "clerks read orders", "actor": "alice", "action": "view",
   "space_name": "shop", "subpath": "/orders", "shortname": "order_17", "expect": "allow"},
  {"actor": "anonymous", "action": "query", "space_name": "shop", "subpath": "/orders", "expect": "deny"}
]}
```

Each assertion names the `action`, the `space_name` and `expect` (`allow` or `deny`), and may name the `actor` (`anonymous` when left out), the `subpath` (`/`), a `shortname`, a `resource_type` and a `name`. `dmart access test <file or folder>...` runs the files, and every `*.json` file in a folder, in name order. It prints each miss with its working, and exits 1 when one misses, 0 when all hold and 2 when it cannot read a file. With `ACCESS_TESTS` naming files or folders, the `management` space's health check (`dmart check management` and `GET /managed/health/{type}/management`) runs them too, and counts each miss, and each file it cannot read, as `access_test_failed`. A pack can ship a test beside its space, so a change to the roles that opens or closes something the pack relies on shows before it reaches production.

## Permission Examples

The grants below on users count only for accounts of type `admin`, the built-in `dmart` and exemptions (see [The Management Space](#the-management-space)).

### Super Manager — Full Access

```json
{
  "shortname": "super_manager",
  "subpaths": {
    "__all_spaces__": ["__all_subpaths__"]
  },
  "resource_types": [
    "schema", "space", "content", "user", "..."
  ],
  "actions": [
    "delete", "move", "update", "query", "create", "view", "attach",
    "assign", "progress_ticket", "lock", "unlock"
  ],
  "conditions": [],
  "restricted_fields": []
}
```

Grants **unrestricted access** to all resources in all spaces. No ownership requirement, no field restrictions. Every start creates it when it is missing, held by the `super_admin` role that the built-in `dmart` account holds, and each start adds `assign`, `move`, `progress_ticket`, `lock` or `unlock` to a stored copy that lacks it. It makes a global admin only of an account of type `admin`, of `dmart`, of an exempt account, and of anyone holding it through an exempt role; any other holder reaches everything but users, roles, permissions and groups.

### View Users — Read-Only Scope

```json
{
  "shortname": "view_users",
  "subpaths": {
    "management": ["users"]
  },
  "resource_types": [
    "user", "folder"
  ],
  "actions": ["view", "query"],
  "conditions": []
}
```

Read-only access to the accounts in the `users` subpath of the `management` space (`user`) and to the `users` folder itself (`folder`). A permission that lists only `content`, `ticket` or `folder` there covers no account: accounts are records of type `user`.

### Edit Owned Accounts — Restricted Update

```json
{
  "shortname": "edit_owned_users",
  "subpaths": {
    "management": ["users"]
  },
  "resource_types": ["user"],
  "actions": ["update"],
  "conditions": ["own"],
  "restricted_fields": ["roles", "is_active"],
  "allowed_fields_values": {}
}
```

Can only edit user records it owns. Cannot modify `roles` or `is_active` fields — prevents self-promotion or account manipulation. A permission needs `subpaths`: without them it never matches. An account never owns its own user record, so this does not let anyone edit themselves; users do that through `POST /user/profile`. The sign-in fields of an owned account are further held to [Managing User Accounts](#managing-user-accounts).

### Regional Orders — Row Filter

```json
{
  "shortname": "read_north_orders",
  "subpaths": {
    "sales": ["orders"]
  },
  "resource_types": ["content"],
  "actions": ["view", "query"],
  "conditions": [],
  "filter_fields_values": "@payload.body.region:north"
}
```

Lists and opens only the orders whose body says `region: north`. Another order in the same folder is left out of its holder's listings, and answers `404` when read by name.

### Child Accounts — Row Filter Naming the Caller

```json
{
  "shortname": "manage_child_accounts",
  "subpaths": {
    "management": ["users"]
  },
  "resource_types": ["user"],
  "actions": ["view", "query", "create", "update"],
  "conditions": [],
  "filter_fields_values": "@payload.body.parent_shortname:__current_user__"
}
```

Each holder lists, opens and updates only the accounts whose body names it as `parent_shortname`, and creates only such accounts. A create or update that would name another parent is refused with `NOT_ALLOWED`; an account with another parent answers an update as one that does not exist. The rules of [Managing User Accounts](#managing-user-accounts) apply on top. Like any grant in management, it counts only for an account of type `admin`, an exempt account, or through an exempt role (see [The Management Space](#the-management-space)).

### Review Statuses — Allowed Field Values

```json
{
  "shortname": "write_reviews",
  "subpaths": {
    "reviews": ["/"]
  },
  "resource_types": ["content"],
  "actions": ["create", "update"],
  "conditions": [],
  "allowed_fields_values": {
    "payload.body.status": ["draft", "submitted"],
    "tags": [["public"], ["internal", "draft"]]
  }
}
```

Lets its holder write reviews whose status is `draft` or `submitted`, never `approved`, and whose tags are either `public` alone or drawn from `internal` and `draft`.

- **Keys** are field paths, flattened with dots (`payload.body.status`, `is_active`). Each value lists what the field may take.
- **A single value** must equal one in the list. **An array field** passes when every element is in the list. A list of lists allows an array whose elements all fit any one of the sublists.
- **An empty list limits nothing**: the field is not considered, whatever is written. To forbid writing a field, list it in `restricted_fields`.
- **Only what the request writes is checked.** A create or update that leaves `payload.body.status` out passes. A field an update deletes, such as one under a body sent as `[]`, is checked as `null`, so it passes only when the list holds `null`.
- **A field inside an array's objects binds every element.** For `payload.body.items: [{"name": "a", "price": 5}, …]`, the key `payload.body.items.price` is each item's price: `allowed_fields_values` needs an allowed value in every element that has the field (an element without it is not limited), and `restricted_fields` refuses a write that sets it in any element. An array inside an array is read through. An update writes an array whole, so sending it back writes every element's fields again, and dropping a field from every element, or sending `[]`, deletes the stored ones: under `restricted_fields: ["payload.body.items.price"]`, an update that names `items` at all is refused while any item, stored or sent, has a price.
- Like `restricted_fields`, this applies to `create` and `update` only.
- **No permission hides a field from a read.** `restricted_fields` and `allowed_fields_values` are not consulted on one, `filter_fields_values` chooses rows, each returned whole, and a query's `exclude_fields` is ignored. A field some readers must not have belongs in a record they cannot read.

## Managing User Accounts

Users, roles, groups and permissions are records in the `management` space, under the subpaths `users`, `roles`, `groups` and `permissions`, and are created, updated and deleted through `/managed/request`, by admins and exemptions alone (see [The Management Space](#the-management-space)). Creating a user:

```json
{
  "space_name": "management",
  "request_type": "create",
  "records": [
    {
      "resource_type": "user",
      "subpath": "/users",
      "shortname": "jdoe",
      "attributes": {
        "displayname": {"en": "Jane Doe"},
        "email": "jane@example.com",
        "roles": ["editor"],
        "groups": ["sales"]
      }
    }
  ]
}
```

A role, group or permission takes the same request, with `resource_type` `role`, `group` or `permission` and its own subpath. Each is found by its shortname, so an update or delete of one, and a user's rename, is judged where it lives, whatever coordinates the request names (see [What a Refusal Says](#what-a-refusal-says)). On a user:

- **No admin sets a password.** Whoever knows a password can sign in with it, so a `create` or `update` carrying `password` is refused with `INVALID_DATA`, for every account type; an empty one counts as absent. An account `/managed/request` creates has no password and has `force_password_change` on. Its owner signs in with a code, and sets a password with a reset by code (`/user/otp-request` with `purpose: reset`, then `/user/password-reset-confirm`). A bot receives no code, so its password is set on the host with [`dmart passwd`](/cli#8-passwd), which clears `force_password_change` as a reset does. Catalog's create-user form works this way: it sets no password, and offers to send the new user the code by email or phone at once, with the reset-password link to pass on. To get someone back into an account, set `force_password_change` and have them reset the password by code, or run `dmart passwd` on the host.

- **A contact `email` is unique, whatever its case.** A create or update whose `email` another account in the same folder holds, in any case, is refused with `DATA_SHOULD_BE_UNIQUE` (415, naming `@email`); one held by an account in another folder, by the database, with `INVALID_DATA` ("… already in use"). An update that keeps the account's own email, in any case, is not checked for it.

- **An admin's request never verifies an address.** `/managed/request` ignores `is_email_verified` and `is_msisdn_verified`, since admin screens send them back on every save: a new account starts with neither, and an update leaves both as stored. Until an address is verified, a password sign-in that names that email or phone is refused with `USER_ISNT_VERIFIED` (11); one by shortname is not. A sign-in by code needs no verified address: the code proves it, and the sign-in marks the address it went to verified, as a password reset by code does. So an account an admin created signs in by code whichever identifier it names.

- **Changing an email or phone unverifies it.** An update that changes an account's email or phone (a change of case alone does not count) clears that address's verified flag, so only a code sent to the new address verifies it again. A `mobile` account, and a `web` account under `WEB_DEVICE_OTP`, also loses its trusted device, so its next sign-in asks for a code. An account locked to its device keeps the device. A change the user makes through `/user/verify-contact` is proved by its code and stays verified.

- **Without a code**, three things mark an address verified: `dmart import-ldif`, for the email the directory gives; an import that restores accounts, which keeps their flags as exported; and [`dmart mark-verified`](/cli#24-mark-verified), run on the host, for a server with no mail or SMS channel to send the code.

User managers are also held to these rules there. A global admin is held to none of them.

- **Account types.** A request that sets `type` to `bot` takes a global admin, even when the account already is a bot. Setting it to `admin` takes a global admin or an active admin account.

- **Giving roles and groups.** A role may be given to a user only by someone holding a role its `grantable_by` lists, and a group only by a member of a group its `grantable_by` lists. A role or group that is inactive, missing (a name with no `role` or `group` record), or has no `grantable_by` is a global admin's to give. Holding a role does not by itself let you give it.

- **What roles and permissions grant.** Setting a role's `permissions` or `grantable_by`, a group's `grantable_by`, or a permission's `subpaths`, `resource_types`, `actions`, `conditions`, `restricted_fields`, `allowed_fields_values` or `filter_fields_values` takes a global admin, as does switching a role, group or permission back on.

- **Nobody changes their own account's sign-in or access fields** there: `email`, `msisdn`, `force_password_change`, `type`, `is_active`, `roles`, `groups`, `locked_to_device` (and `device_id` where it decides the sign-in: a mobile account's, and a web account's under `WEB_DEVICE_OTP`), the hosted `mailbox` and `mail_aliases`, nor an `unlock`. Posting a record back unchanged is fine.

- **On another account**, the same fields need a global admin when the account holds a role or group the actor could not give. On an admin account they need a global admin, or the admin that owns the account while that owner is an active admin able to give every role and group the account holds.

- **An account an ACL grants an action** (an entry on any record naming it with a non-empty `allowed_actions`) has its sign-in fields, every field above but `is_active`, `roles` and `groups`, changed only by a global admin, since whoever reset it would gain what the ACL opens. A name an ACL grants, a name an account had before, and a directory feed reader's name are given to an account, by a create or a rename, only by a global admin. A name of the form `__name__` is given to no account, by a global admin's create or rename included (`NOT_ALLOWED`).

## Accounts and Sign-in

### Account Types

| Type | How it signs in |
|---|---|
| `web` | A password, or a one-time code. With `WEB_DEVICE_OTP` on, a password or Google, Facebook or Apple sign-in works only from the account's trusted browser (see [Trusted Browser](#trusted-browser-web_device_otp)). |
| `mobile` | As `web`, naming its device in `device_id` on every sign-in (or in an `X-DeviceId` header, when the body has none); one that names none is refused (`INVALID_DATA`, 402). A password or provider sign-in from a device other than the account's trusted one, or while it has none (its very first sign-in included), is asked for a code (`OTP_NEEDED`, 115), and the sign-in by code then trusts that device. |
| `bot` | For integrations. Never locked by failed attempts and outside the session limit; its token works until it expires or is ended by a sign-out. |
| `admin` | A password **and** a one-time code, both checked, or once it has a security key or an authenticator app, the password and that in the code's place. Never through Google, Facebook, Apple, an LDAP bind or the MCP sign-in form, and through the OpenID Connect one only with a key or app; `/mcp` refuses its token, whatever the token. An account that holds a global admin's grant, whatever its type (the built-in `dmart` included), is refused as an admin is at an LDAP bind, the MCP sign-in form, `/oauth/token` and `/mcp`. With `ADMIN_IP_ALLOWLIST` set, served only from those addresses, at sign-in and on every request. |

The type grants no permissions; roles do. What it decides is whether grants on users, roles, permissions and groups count: for an `admin` account they do, and for other types only through an exemption, the built-in `dmart` aside (see [The Management Space](#the-management-space)). An admin account needs a phone or an email for its codes, which `/managed/request` enforces. It creates an admin without a password and with `force_password_change` on, so the admin sets its first password with a reset code sent there. Such an admin can be updated before its first reset, so a mistyped phone or email is corrected before the code goes out; what `/managed/request` refuses is making an existing account that has no password an admin. Making an account an admin ends its sessions. An admin resets its password by code only while a global admin, or the active admin that owns the account, has set `force_password_change` on it; the reset clears it. The built-in `dmart` account is held at every start to `ADMIN_USER_TYPE`: `web` (the default) or `admin`.

**Second factors.** Any account but a bot may add a security key, a passkey or an authenticator app, as `PASSKEYS_FOR` and `TOTP_FOR` allow (see [Security Keys and Passkeys](/api-docs#security-keys-and-passkeys)). From then on it signs in with its password and that, and nothing weaker gets it in: a code sign-in and Google, Facebook or Apple answer `SECOND_FACTOR_REQUIRED` (116). The key or app takes the place of the code an admin would be sent, and of the code a `mobile` account's new device, or a web account's new browser under `WEB_DEVICE_OTP`, would be asked for. With `ADMIN_PASSKEY_REQUIRED` on, an admin without a key adds one at its next sign-in before it gets a session.

### Trusted Browser (`WEB_DEVICE_OTP`)

Off by default, for tightly secured instances. With `WEB_DEVICE_OTP=true`, an account of type `web` gets what a `mobile` account has, a trusted device, except that the device is a browser and the server names it. Mobile, admin and bot accounts, and LDAP binds, are unaffected.

- **The browser's identity** is a random token the server sets in the `dmart_device` cookie (HttpOnly, `SameSite=Lax`, `Path=/`, `Secure` [over HTTPS](/settings#https-behind-a-proxy), for 400 days). A `device_id` in the request body counts for nothing for a web account. Only the token's SHA-256 fingerprint is stored, in the account's `device_id`: one trusted browser per account, with no expiry.
- **Password and provider sign-ins** (`/user/login` with a password; Google, Facebook, Apple) succeed only from the trusted browser. From any other browser, the first one included, the right password answers `OTP_NEEDED` (115), which cxb's and catalog's sign-in forms turn into a code step. A wrong password is still just a wrong password.
- **A sign-in by code** makes its browser the trusted one, with a new token. The browser trusted before needs a code next time.
- **A verified email or phone is required.** A web account with neither cannot sign in by password or provider: once the credential checks out it gets `USER_ISNT_VERIFIED` (11), before the trusted-browser check. A code is the way in: a sign-in by code, or a password reset by code, marks the address the code went to verified, and the sign-in by code also trusts the browser. Where no code can be sent, `dmart mark-verified` on the host marks an address verified.
- **The stored browser is guarded:** nobody sets their own account's `device_id` through `/managed/request`, and the profile does not change it.
- **Other sign-in forms.** The MCP and OpenID Connect sign-in forms take no code, so a web account without a security key or an authenticator app signs in there only from its trusted browser. Apple's web sign-in always asks for a code, since its callback carries no `SameSite=Lax` cookie. A script or the `dmart` CLI signing in to a web account with a password must keep the cookie and handle the code step; a `bot` account is the type for those.
- **The built-in `dmart` account** is a web account unless `ADMIN_USER_TYPE=admin`, so give it a verified email or phone the server can send to before turning this on. `WEB_DEVICE_OTP=false` and a restart is the way back in.

**Locked to a device.** `locked_to_device` works on an account of any type, and on password, code and Google, Facebook and Apple sign-in alike. The first sign-in that sends a `device_id` (in the body, or an `X-DeviceId` header) claims the device. After that, a sign-in with no `device_id`, or with another one, is refused with `USER_ACCOUNT_LOCKED` (110); unlike a `mobile` account's new device, it is not offered a code. A user who replaces the phone needs an admin to clear the account's `device_id` with a user update.

### Password Rule

Every new password must meet one rule: at registration, on `/user/profile`, at password reset and in `dmart passwd`. The built-in rule asks for 8–64 characters with at least one digit and one uppercase letter (Latin or Arabic), from a set of allowed symbols. A deployment sets its own with a `password` pattern and a `password_hint`, the message a refused password gets, in the regex file (`REGEX_CONFIG_PATH`, `~/.dmart/regex.json` by default). Existing passwords are never re-checked.

The same file overrides the `email` and `msisdn` formats, and holds the [username rule](#usernames). The built-in formats are `^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}\z` and `^\+?[0-9]{6,15}\z`.

- **End a pattern with `\z`**, not `$`, which also matches before a final newline. The file is JSON, so it writes each backslash twice: `\\z`.
- **A pattern that does not compile** is logged and its default applies. A file that is not valid JSON is ignored whole, so every default stays.
- **A match is cut off after 100 ms**, and counts as a refusal.
- **The file is read at start**, so a change needs a restart.

### Usernames

A user's shortname is its username. Self-registration (`POST /user/create`) takes one as a top-level `shortname`; without one, or with `auto`, the server makes an 8-character name. A chosen name must be free and meet dmart's shortname rule: up to 64 letters, digits and `_`, Arabic ones included. A taken name is refused before any code is spent.

A deployment narrows that with a `username` pattern in the regex file, and a `username_hint`, what a refused name is told. A name must then match both rules. The same rules hold for a name an admin chooses in a create through `/managed/request`, and for the names `dmart import-ldif` brings in, which skips any it refuses. A name the server makes is never held to the narrower rule.

- **Before a code is sent.** `GET /user/check-existing?shortname=` answers `unique: false`, with a `message` (the hint, when one is set), for a name the rules refuse. The client config cxb and catalog read, and `/public/client-config`, carry `username_hint` and `username_rule_custom`, so a sign-up form can show the rule.
- **Matrix IDs.** Where dmart's names become Matrix IDs (`preferred_username`), use a Matrix-safe rule, such as `^[a-z][a-z0-9_]{2,31}\z`.

### Email Domains and Contact-Only Email

Two settings limit what a user's own email may be and do (see [Settings](/settings#registration-otp--profiles)). Both are empty by default, which limits nothing.

- **`REGISTRATION_EMAIL_DOMAINS`** (`a.com,b.org`) lists the only domains a user may give their own account: at `/user/create`, in the account a sign-in by code creates, and when changing their email on `/user/verify-contact`. A domain matches exactly, so `mail.a.com` must be listed on its own. A code asked for to register, or to verify a new address, at another domain is refused with the list of allowed domains, and none is sent; the account a sign-in by code would create is refused quietly, as the rest of that gate is. Admins creating or editing users are not limited, and an account keeps the email it has: it can still confirm it, and still gets codes there.

- **`EMAIL_CONTACT_ONLY_ROLES`** names roles whose accounts sign in by phone alone. On an account that holds one, has a phone and no password, and is not of type `admin`, the email is for contact only:
  - no sign-in or reset code goes to it, whether the request names the email or the shortname; a request naming the email answers as usual and sends nothing;
  - a Google, Facebook or Apple sign-in is never linked to the account through it;
  - adding or changing it needs only a code sent to the new address, with no `current_code`;
  - changing the phone still needs a code sent to the current phone, and a code sent to the email does not count.

  Someone who loses the phone then cannot recover the account through the email, so check that nothing signs those accounts in by email before turning it on.

### Forced Password Change

`force_password_change` marks an account whose password is missing or temporary. It is set on every account created without a password: every account an admin creates, a self-registration with only an email or phone, and a code sign-in that registers the account (`ENABLE_OTP_IMPLICIT_REGISTRATION`). An admin may also set it. Setting a password on `/user/profile`, through a reset or with `dmart passwd` clears it, and `GET /user/profile` returns it.

`/user/login` does not stop on it, so a client reads the flag and asks the user for a new password. The MCP and OpenID Connect sign-in forms stop such a user with a page asking them to choose their own password in dmart first, and their token endpoints refuse the account (`invalid_grant`) until then.

### Lockout

Wrong passwords and codes, an authenticator app's included, add to one counter per account: at sign-in, at password reset, on a profile password change, at `/user/validate_password`, on an email or phone change at `/user/verify-contact`, at the MCP and OpenID Connect sign-in forms, on a change to the account's security keys or authenticator app, on a self-delete that sends a password, and on an LDAP bind. A refused key answer or recovery code does not count. At `MAX_FAILED_LOGIN_ATTEMPTS` (5) the account is locked and refuses even the right password, until no attempt has been made for `LOCKOUT_COOLDOWN_SECONDS` (900) or a user update carrying `unlock: true` lifts it.

The lock stops guessing at the password. Anyone who knows a username can keep it in force, so it does not shut the owner out: a one-time code sent to the account's own phone or email still signs it in and still resets its password. While the cool-down has not run out:

| Path | While locked |
|---|---|
| Password sign-in: `/user/login` with a password, the MCP and OpenID Connect sign-in forms | Refused before the password is checked, the right one included (`USER_ACCOUNT_LOCKED`, 110, at `/user/login`). The attempt restarts the cool-down. |
| Code sign-in: `/user/login` with `otp` | A right code signs in and clears the counter. A wrong code answers 110, is not counted again, and restarts the cool-down; the expired code itself answers `OTP_EXPIRED` (308). An admin still needs its password with the code, and a wrong one answers 110. |
| `/user/otp-request` for `login` or `reset` | The code is sent as for any account; a deactivated or deleted one gets none. An admin gets no `login` code here, since only a password sign-in sends it, so a locked admin waits out the cool-down, or resets once a global admin or its owner has set `force_password_change`. An admin's codes are sent only to a request from inside `ADMIN_IP_ALLOWLIST`. |
| `/user/otp-request` for `verify-contact` | Nothing is sent; the answer is the same 200. |
| `/user/password-reset-confirm` | A right code sets the new password and clears the counter. A wrong code counts and answers `OTP_INVALID` (307); the expired code itself counts and answers `OTP_EXPIRED` (308). |
| A password a session presents: `/user/validate_password`, `old_password` on `/user/profile`, `password` on `/user/verify-contact` and on `/user/delete`, and the proof a change to the account's keys or app carries | Refused as locked; the password is not checked. |
| LDAP bind | Refused as a wrong password is (`invalidCredentials`); the password is not checked. |
| Key-only sign-in: `/user/login` with a key's answer alone | Not stopped: a key's answer is not a guess. |
| `/oauth/token`, both grants | `invalid_grant`. |
| A token issued before the lock | Works until it expires. |

Guesses at a code are capped by that code's own `MAX_OTP_VERIFY_ATTEMPTS`, lock or no lock. The one session a lock ends is the one whose own wrong password tripped it, on `/user/validate_password`, `/user/profile` or `/user/verify-contact`. The counter is the server's own: an `attempt_count` sent in an update is ignored. Who may unlock an account follows [Managing User Accounts](#managing-user-accounts), and an unlock that clears the counter writes a history row naming who lifted it. The [settings](/settings) page draws the lock over time.

### Sessions

Each sign-in issues a token valid for `JWT_ACCESS_EXPIRES` (30 days) and records a session, and every request checks that the session is still there. Signing out ends it. An account keeps at most `MAX_SESSIONS_PER_USER` (5) sessions; a sign-in past that ends the oldest, and 0 means no limit. With `SESSION_INACTIVITY_TTL` set, a session unused for that many seconds ends. A bot keeps no session, so neither limit applies to it. A password change or reset ends the account's sessions while `LOGOUT_ON_PWD_CHANGE` is on (the default), and so do deactivating the account, making it an admin, switching it to or from `bot`, removing its last security key or its authenticator app, and a reset of its keys by a global admin or `dmart second-factor reset`.

### An Account's History

An account's history (a [`history`](/query-search#history) query under `management:/users`) holds the edits made to it through `/managed/request`, `/user/profile` and `/user/verify-contact`, by whoever made them, and these rows, each in the `{field: {old, new}}` shape of every history row:

- **Each sign-in**, by the account: `last_login`, from the previous sign-in's time to this one's, and `login_method`, from the previous sign-in's way to this one's: `password`, `code`, `password+code` (an admin), `password+key`, `password+app` or `password+recovery` (the password with a security key, an authenticator app's code or a recovery code), `key` ([key-only sign-in](/api-docs#key-only-sign-in)), `provider` (Google, Facebook or Apple) or `registration` (the sign-in that ends a self-registration). When the sign-in made a device the trusted one, `device_id`, masked `********`, with no `old` value for the account's first trusted device: the row says that it changed, never to what. When its code verified an address, `is_email_verified` or `is_msisdn_verified`. The row also keeps the sign-in request's headers, as `users.last_login` does: every header but those with `auth`, `cookie`, `key`, `token`, `secret`, `session`, `signature`, `password`, `passwd`, `credential`, `jwt`, `assertion` or `otp` anywhere in the name, and those that hold a URL (`referer`, `location`, `x-forwarded-uri`, `x-original-uri`, `x-original-url` and `x-rewrite-url`), so an app's own `x-appversion` is kept. They are stored as sent, and go into backups and exports: check that no app or proxy sends a credential with a sign-in under any other name. A history query does not answer them; a user's read by name answers those of `last_login` (see [API](/api-docs#managed-content-managed)).
- **A password reset by code**, by the account: `password`, masked, with the verified flag and `force_password_change` it changed.
- **`dmart mark-verified`**, by `dmart`: the flag it set.
- **A reset of an account's keys:** `passkeys`, from the number of keys it removed to `0`. By the global admin who made it with `POST /user/passkeys/reset`, which also writes `totp` and `recovery_codes`, or by `dmart` for `dmart second-factor reset`.
- **A change to its second factors**, by the account: `second_factor.passkey_enrolled` (the key's name), `second_factor.passkey_removed` (its id), `second_factor.totp` (`enrolled` or `removed`), `second_factor.recovery_codes` (`regenerated`) and `second_factor.key_only` (`enabled` or `disabled`), each with a `new` value only.
- **A change to its [SSH keys](/api-docs#ssh-keys)** through `/user/ssh-keys`, by the account: `ssh_public_keys`, each key named by its fingerprint, name and uses (`SHA256:… "laptop" (git)`), so a rename shows too, as in a manager's edit that removes some.
- **Each MCP tool call it makes,** with `MCP_CALL_LOG` on: `mcp_call`, holding the tool, its arguments, the outcome and how long it took (see [The call log](/api-docs#available-tools-24)).
- **An import that overwrites the account** (`dmart import`, `/managed/import`, a pack install), by the account that ran it, `dmart` for the commands run on the host: what it changed. Roles, groups and permissions get the same row (see [History & alterations](/data-model#8-history--alterations)).

No row holds a code or a password. [`prune-login-histories`](/cli#23-prune-login-histories) removes old rows that record only a sign-in, and keeps one that trusted a device or verified an address; [`prune-mcp-calls`](/cli#28-prune-mcp-calls) removes old MCP call rows.

### Mailbox, Aliases and Services

A user carries three directory fields beside its contact `email`, for the mail, chat and code services that sign in against dmart over [LDAP and OpenID Connect](/settings#directory-ldap-replicas-and-openid-connect):

| Field | Holds |
|---|---|
| `mailbox` | The address this deployment hosts for the user. The contact `email` stays where codes and resets go. |
| `mail_aliases` | Up to 100 further addresses delivered to the mailbox. |
| `services` | Up to 64 services the user may use, such as `mail` or `gitea`. |

- **Addresses** are trimmed, lowercased, and must pass the email format. Each mailbox and alias is unique across all live users, whatever its case. The database enforces it, and a clash is `INVALID_DATA` ("… is already in use"), without naming the holder. With `USER_MAIL_DOMAINS` set, each must be in one of those domains. An address may not be another user's contact `email`, and a contact `email` may not be another user's mailbox or alias. Aliases need a mailbox, and may not repeat it.

- **Services** must match `^[a-z][a-z0-9_-]{0,63}$`, and be listed in `USER_SERVICES` when that is set. Only a change is checked against `USER_SERVICE_GRANTERS`: a user holding the role paired with `mail` can add or remove `mail` on a user who also has `gitea`. A change the actor may not make is refused with `NOT_ALLOWED`. A global admin may change any.

- **Who sets them.** They are set through `/managed/request`, never through `/user/profile`, and nobody changes their own `mailbox` or `mail_aliases` (see [Managing User Accounts](#managing-user-accounts)). An update checks only the fields it changes. A soft delete clears all three, which frees the addresses.

- **Sign-in and reset.** A user signs in with the mailbox in `email` and a password, never with a one-time code. A password reset that names the mailbox sends its code where a code asked for by shortname would go, in the order `OTP_SHORTNAME_CHANNELS` sets (see [Settings](/settings#registration-otp--profiles); with `none`, the default order, a verified phone first), and never to the mailbox.

- **Where they show.** LDAP serves `mail` as the mailbox, else the contact email once it is verified, with `mailAlias` and `authorizedService`. OpenID Connect asserts the mailbox, else the contact email, as `email`.

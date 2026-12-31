A folder in DMART is deceptively simple — and quietly one of the most powerful concepts in the platform. It is at once a **structural node** (the thing that makes a subpath browsable) and a **declarative control panel** that tells an admin UI how to list, sort and edit everything inside it, and tells the backend exactly what is allowed to live there. All of that lives in one small JSON body validated against a schema called `folder_rendering`. This page dissects every property.

## 1. A folder is just an entry

There is no special `Folder` class with dozens of fields. A folder is an [entry](/data-model) like any other, with `resource_type = folder`. It inherits the exact same Meta as a user or a blog post — uuid, shortname, ownership, tags, timestamps. It adds **no fields of its own**.

All of a folder's "rendering" power lives entirely in its **payload body**, a JSON object whose `schema_shortname` is `folder_rendering`. That body is the subject of this whole page.

```mermaid
graph TD
    F["Folder entry<br/>(resource_type = folder)"] --> M["Meta<br/>uuid, shortname, owner, tags…"]
    F --> P["Payload"]
    P --> SS["schema_shortname:<br/>folder_rendering"]
    P --> B["body = the rendering config<br/>index_attributes, allow_*, query, icons…"]
    B --> UI["Admin UI reads it → renders the listing"]
    B --> BE["Backend reads it → enforces what may be created here"]
```

The folder does not store its children. It stores _the rules and the view_ for its children. The children are ordinary entries that happen to share its subpath. Moving a folder takes its whole subtree with it, deleting one that is not empty needs `force`, both need the action's permission on everything beneath it, a global admin aside, and a folder cannot be moved into itself or a folder beneath it (see [Moving and renaming](/entity-lifecycle#moving-and-renaming)). A delete of an address where nothing is stored deletes nothing. For a subpath with no folder entry, that holds even with `force`: the records beneath the path stay, to be deleted directly.

## 2. Anatomy: where the config actually lives

At runtime a folder is a single row in the database like any entry, but when a space is exported to disk (DMART's import / export & seed format) the split between a folder's _meta_ and its _body_ becomes physically visible. The meta sits inside the subpath's `.dm` directory; the body is a sibling JSON file named after the folder, one level up.

```
spaces/management/
├── schema.json                       ← the BODY  (the folder_rendering config)
└── schema/                           ← the /schema subpath
    └── .dm/
        └── meta.folder.json          ← the META  (points at ../schema.json as body)
```

The meta simply references the body file and names the schema:

```
// management/schema/.dm/meta.folder.json
{
  "uuid": "b9b2b289-7f7c-4d40-a5a5-e896a9c146b4",
  "shortname": "schema",
  "is_active": true,
  "owner_shortname": "dmart",
  "payload": {
    "content_type": "json",
    "schema_shortname": "folder_rendering",   // ← validated against THE schema
    "body": "schema.json"                      // ← the sibling file with the config
  }
}
```

## 3. The `folder_rendering` schema — centralized & exact

Every folder body that names `folder_rendering` as its schema (cxb's folder editor always does) is validated against a **single** canonical schema that lives in the `management` space at `management/schema/folder_rendering`. Every start creates that schema when it is missing, and replaces a stock copy no one has edited with the one the server ships. It never overwrites an edited copy: a property that copy lacks, such as `require_revision`, is refused until an operator adds it there. Two design decisions make it strict and safe:

**Centralized** The schema validator special-cases the shortname `folder_rendering` and always resolves it from the `management` space — so one definition governs all spaces, and you never copy it per space.

**Exact** `additionalProperties: false` at every level; only the objects inside `filter` are free-form. An unknown or _misspelled_ field is rejected, not silently ignored — you find the typo immediately instead of debugging a prop that "does nothing".

**Minimal required** The only required property is `index_attributes`. A folder with nothing but one index attribute is valid; everything else is optional and defaulted.

Because validation is exact, the props below are the **complete** vocabulary. There is no hidden `columns`, `render_type` or `list_columns` — those don't exist here. What you see is what a folder can declare.

## 4. Props — display & columns

These control what the listing (the "index page") looks like: which columns appear, their headers, the folder's icons, and the label for the shortname column.

| Property | Type | What it does |
|---|---|---|
| `index_attributes` _(required)_ | `[{key, name}]` | The star of the show. Each item is a column: `key` is the entry field/attribute to read, `name` is the header text shown. Order = column order. Must be unique. See §8. |
| `shortname_title` | `string` | The header label meant for the shortname column (e.g. "Permission Shortname", "API Name") — lets a technical `shortname` read as a friendly noun. |
| `search_columns` | `[{key, name}]` | The columns meant for the search/results view when searching within the folder. Same `{key, name}` shape as index_attributes. |
| `csv_columns` | `[{key, name}]` | The columns, and their headers, of the folder's CSV download. The server writes exactly these, each read by its key as in §8, and a CSV upload to the folder reads a file of that shape back. |
| `icon` | `string` | The folder's main icon, for the tree/sidebar. |
| `icon_opened` | `string` | Icon for the folder when expanded. |
| `icon_closed` | `string` | Icon for the folder when collapsed. |
| `enable_pdf_schema_shortnames` | `string[]` | Entries using one of these schemas are meant to get a "download as PDF" icon. |

Of these, the bundled admin UIs (cxb and catalog) act on `index_attributes` and `csv_columns`; the others are kept for any front end that reads them, and cxb's folder editor sets them all. Catalog's folder pages read `index_attributes` only for which of the folder's fields show as columns (see [Catalog folder pages](#catalog-folder-pages)).

## 5. Props — what may live here (server-enforced)

These four are not just UI hints — the **backend** enforces them on the folder's direct children: all four whenever a record is created in the folder, an entry in it is updated, or an entry is moved into it. An empty (or absent) array means "no restriction". See §10 for the enforcement details.

| Property | Type | What it restricts |
|---|---|---|
| `content_resource_types` | `string[]` (enum) | A child's `resource_type` must be one of these. Values are drawn from the full resource-type enum (`content`, `ticket`, `folder`, `media`, …). |
| `content_schema_shortnames` | `string[]` | A child that declares a `payload.schema_shortname` must use one of these. Also drives which form the UI loads (see §9). |
| `workflow_shortnames` | `string[]` | A `ticket` created here that declares a `workflow_shortname` must use one of these. |
| `unique_fields` | `string[][]` | A list of composite uniqueness constraints. Each inner list is a set of fields that together must be unique across all entries in the folder — e.g. `[["payload.body.email"], ["payload.body.first_name","payload.body.last_name"]]`. See §10 for the fields a path can name. |

## 6. Props — action toggles

Booleans meant to show or hide the corresponding buttons/affordances in an admin UI for this folder. They shape what an operator _can do_ from the listing. Both bundled UIs act on `allow_csv` and `allow_upload_csv`, showing their CSV buttons only when these are on. Catalog's folder pages also offer New item only with `allow_create`, and Edit only with `allow_update`. cxb's folder editor sets every toggle, but no bundled UI acts on the others, which are there for front ends that read them.

| Property | Default | Effect |
|---|---|---|
| `allow_view` | `true` | Allow opening/viewing a resource inside the folder. |
| `allow_create` | `true` | Allow creating resources from the listing. |
| `allow_create_category` | `false` | Allow creating a _sub-folder_ (a "category") inside this folder. |
| `allow_update` | `true` | Allow editing existing resources. |
| `allow_delete` | `false` | Allow deleting resources. |
| `allow_csv` | `false` | Show the CSV **download** button (export the displayed list). |
| `allow_upload_csv` | `false` | Show the CSV **upload** feature (batch-create from a CSV). |
| `use_media` | `false` | Declares that entries here carry a media attachment. |

These are UI hints for a smooth operator experience — they are _not_ a security boundary. Real authorization is always enforced by [RBAC + ACLs](/access-control) on the server regardless of what a folder's toggles say.

## 7. Props — query, sort, filter & behavior

These decide _which_ entries the listing loads, in what order, and how it behaves.

| Property | Type | What it does |
|---|---|---|
| `query` | `{type, search, filter_types}` | `type` is `"subpath"` or `"search"`. When `type` and `search` are both set, cxb adds `search` (a [query string](/query-search)) to the folder's listing, together with whatever the operator types; the listing is still the folder's own. `filter_types` (resource types) is in the schema, but neither bundled UI reads it. |
| `append_subpath` | `string` | A string meant to be appended to the query subpath; neither bundled UI reads it. |
| `sort_by` | `string` | The field cxb first orders the listing by (e.g. `created_at`, `shortname`); without one, `shortname`. Catalog's folder pages order every view but the feed by it too, until a reader sorts by a column or searches; without one, newest first. |
| `sort_type` | `"ascending" \| "descending"` | The direction of that sort; without one, ascending. |
| `filter` | `object[]` | Additional filter options meant for above the listing; no bundled UI shows them. Catalog keeps its own settings for the folder in one item of this list, `{"catalog_settings": {…}}` (see [Catalog folder pages](#catalog-folder-pages)), since `filter`'s items are the one place the schema leaves free, and leaves the other items as they are. |
| `disable_filter` | `boolean` | Meant to hide the search/filter icon for this folder; neither bundled UI reads it. |
| `expand_children` | `boolean` | cxb and catalog's admin pages then list the folder's whole subtree, not just the entries directly inside it. Catalog's folder pages do not read it: their feed always lists the subtree, and their other views the folder's own entries, with its subfolders as links above them. |
| `stream` | `boolean` | Enables a folder-level **websocket watch**: cxb and catalog's folder pages subscribe to the folder. cxb flags its Refresh button when an entry changes, and catalog reloads its feed view, not its other views, when an entry is created, updated or deleted. Only subscribers who may read the changed record hear of it. |
| `require_revision` | `boolean` | An update of an entry in the folder must name the `revision` its writer read; one that does not is refused. Unlike the rest of this table, the **server** enforces it. See [Requiring the revision](#requiring-the-revision). |

## 8. `index_attributes` in depth

This is the one required property and the heart of folder rendering. It is an ordered array of column descriptors, each a two-field object:

```
"index_attributes": [
  { "key": "shortname",        "name": "API Name"  },   // column 1
  { "key": "subpath",          "name": "Sub path"  },   // column 2
  { "key": "end_point",        "name": "End point" },   // column 3  (a payload.body field)
  { "key": "verb",             "name": "Verb"      }    // column 4  (a payload.body field)
]
```

**key** Which value to read from each entry. It can be a Meta field (`shortname`, `created_at`, `owner_shortname`) or a field inside the entry's `payload.body` (`end_point`, `verb`). A bare key is looked up in the entry's `payload.body` first, then its payload, its meta and the record itself; a dotted key (`payload.body.verb`) is a path. cxb also reads `status`, `author` and `displayname` specially.

**name** The human-friendly column header rendered in the table. Purely presentational.

### Fallback columns

If a folder somehow has no usable index attributes, the admin UI falls back to a sensible default set so the listing is never blank. cxb shows shortname, resource type, schema, created and updated; catalog's admin pages show shortname, status (`is_active`), created and updated, and its folder pages each item's name, owner and last change.

### Editing columns live

Operators don't hand-edit JSON. Catalog's admin pages expose a **column-settings modal** that adds, removes and edits `index_attributes` visually, then writes them back into `payload.body.index_attributes` via a folder `update` request; its folder pages set them on their Fields page (see [Catalog folder pages](#catalog-folder-pages)); cxb's folder form edits them along with the folder's other display, sort and toggle props. The folder config is data you edit through the same CRUD API as everything else.

## 9. How the admin UI renders a folder

Putting the props together, here is the pipeline cxb and catalog's admin pages (`/cat/dashboard/admin/…`) run when you open a folder; catalog's folder pages work differently (see [Catalog folder pages](#catalog-folder-pages)):

```mermaid
sequenceDiagram
    participant UI as Admin UI
    participant API as DMART API
    UI->>API: GET folder entry (meta + payload.body)
    API-->>UI: folder_rendering config
    UI->>UI: fill missing props with defaults
    UI->>UI: build columns from index_attributes (or fallback)
    UI->>API: query the folder (its subtree with expand_children), sort_by, sort_type, query.search
    API-->>UI: page of entries
    UI->>UI: render table — one column per index_attribute
    UI->>UI: CSV buttons gated by allow_csv / allow_upload_csv
    Note over UI: click "Create" → load form from content_schema_shortnames
```

1. **Load** the folder entry and read `payload.body`.

2. **Default** every missing property (see §11) — a stored value of the right type is kept, so an explicit `false` from the server is preserved, not overwritten by a truthy default.

3. **Columns** from `index_attributes`, or the fallback set.

4. **Fetch** entries: the folder's own entries, or its whole subtree with `expand_children`. In cxb, `sort_by`/`sort_type` give the starting order (default `shortname` / `ascending`) and `query.search` narrows the list.

5. **Toolbar**: in both, CSV download appears only if `allow_csv`, and CSV upload only if `allow_upload_csv`.

6. **Create form**: driven by `content_schema_shortnames` — _zero_ schemas → a free-form entry; _one_ → that schema's form is auto-loaded and rendered; _many_ → the user picks which schema first. cxb's create dialog offers only the resource types and schemas the folder lists, when it lists any. Create New Item on catalog's admin pages offers the folder's own schemas with the first one picked, or, in a folder that lists none, every schema in the space with none picked. It always offers "No schema" too, since the server accepts an item without one; such an item can be given a body in JSON, Markdown, HTML or plain text. It creates content and tickets, as far as the folder's `content_resource_types` and the user's grants allow, a ticket with one of the folder's `workflow_shortnames` or else of the space's workflows; where it can create neither, the button does not show.

### Catalog folder pages

Catalog's folder pages, `/cat/catalogs/<space>/<folder>`, open a folder as a table, cards, a board, a calendar, a gallery, a graph or the feed. They keep what they need in the folder's body and its schema:

- **Fields** are the properties of the schema named first in `content_schema_shortnames`, read from the `/schema` folder of the folder's own space. The schema gives each its type: a string `enum` is a choice, a `number` or `integer` a number, a string with `format` `date` or `date-time` a date, one with `maxLength` over 100 long text, and one with `x-dmart-field` `link` or `file` a link to another item or a file. Their order is the schema's `x-dmart-field-order`; without one, the fields `index_attributes` names come first, in its order. Their labels are the properties' `title`. A folder whose schema the reader cannot read shows its `index_attributes` as plain columns.
- **Columns,** in a folder whose schema has `x-dmart-field-order`: a field shows in the table when `index_attributes` names it, under its label and in the schema's order; when `index_attributes` names none of them, every field but long text and those of no type above does. After them come the tags and the values inside a field (`specs.memory`) that `index_attributes` names; another meta key it names, such as `shortname` or `created_at`, is left out.
- **Columns,** in a folder whose schema has none: `index_attributes` itself, in its order, each under the `name` it gives, else its label: fields, values inside a field, tags, `displayname` as the Name column, and meta keys such as `created_at`. The Name column comes first when `index_attributes` does not name `displayname`, and the fields follow it as above when `index_attributes` names nothing else.
- **In either table,** a column of a field the reader may not see is left out. A field or a value inside one sorts where its key is a plain name; the Name, tag and meta columns do not sort. Tags show as chips, and clicking one filters by it.
- **Views:** the board groups by the last choice field, the calendar shows the first date field and is offered only when there is one, and the gallery shows the first file field. The choice fields are the filters.
- **Tags:** every view lists the tags of the folder's items, the 200 most used spellings at most, with how many carry each, counted by the server over every page under the search and filters that are on. In the feed, the type and status filters narrow only the cards already loaded, in the browser, and the counts leave them out. Choosing tags keeps the items that carry every one chosen, spellings that differ only in case are one tag, and the choice holds from one view to another. Clicking a tag in the graph filters by it too.
- **Settings** are one `catalog_settings` item in the folder's `filter` list: `opens_as`, the view the folder opens as (`table`, `cards`, `board`, `calendar`, `gallery`, `graph` or `feed`; without one, `table`), `no_filter`, the choice fields not offered as filters, `graph_hubs` and `graph_color` (below), and the folder's `icon` and `color`, names from catalog's own lists. A reader's own choice of view is kept in their browser, for that folder.
- **Graph:** the graph view links each item to hubs: its tags and its choice fields' values, unless the folder's `graph_hubs` lists what to use, `tags` and field keys of choice or short-text fields. `graph_color` names a choice or short-text field whose value colours the items: its first eight values (a choice field's in its own order, then any others by name) take the chart colours, and the rest, and items without a value, share one, "Other or none", with a legend under the graph. The Fields page sets both: a **Graph hub** box on each such field (ticked for a choice field), **Tags as graph hubs**, and **Colour graph items by**. It stores no `graph_hubs` when the choice is the default, and refuses to save with no hub at all. Clicking a hub filters by it only for a field the folder offers as a filter.
- **The Fields page,** for whoever may update the folder and write its schema, edits the fields with a preview. For a schema with no `x-dmart-field-order`, saving writes one, in the order the page shows, so the items are named from then on by the first short text field (below). It writes them into the schema, making `/schema/catalog_<folder path>` when the folder has none, and writes `index_attributes`, `content_schema_shortnames` (with that schema first) and the `catalog_settings` item into the folder, changing no other key. A folder that listed no schema then holds its children to that one: a child naming another schema is refused (see §10). It cannot edit a schema whose root uses `oneOf`, `anyOf`, `allOf` or `$ref`.
- **New item** is a form of the schema's fields, shown while `allow_create` is on, `content_resource_types` allows `content` and the reader may create content. It makes a `content` entry with a shortname the server picks and the folder's schema. In a folder with no fields, it opens the general entry form. Edit needs `allow_update` and the update grant.
- **An item's name** comes from a field only in a folder whose schema has `x-dmart-field-order`, as every schema the Fields page writes does: its first short text field, else its first field. New item saves that value as the displayname, in English, Arabic and Kurdish, and Edit does so only when the field changed or the item has no displayname; the item's page shows it as the heading rather than among the fields. In a folder whose schema has no `x-dmart-field-order`, an item is called by its displayname: in the reader's language, else in English, Arabic, Kurdish or any other it is written in, else by its shortname. There New item and Edit ask for the displayname, optionally, in each of the site's languages, and Edit sends only the languages that changed, clearing one that was emptied.
- **The space's own body** holds `catalog_settings` too: `is_catalog`, which New catalog sets, so the space's overview leaves out its all-items table, its link to the feed and New post; `kind`, `blog` for a [blog](#blogs) and otherwise a collection; `template` and `published` (below); and its `icon` and `color`.

#### Catalog pages

A catalog's pages are Markdown entries in its `catalog_pages` folder. A fenced code block named `catalog-…` is drawn live from the catalog's data, and each of its lines is `key: value`. The page editor's **Insert block** menu writes them.

````
```catalog-dataset
dataset: /sites/visits
sql: SELECT month, sum(visits) AS value FROM data GROUP BY month ORDER BY month
type: line
```
````

- **`catalog-table`, `catalog-tiles`, `catalog-chart`** read `folder:`, a folder's subpath. A table takes `columns:`, `sort:` and `limit:` (10 by default, at most 100). A chart counts `field:`, a choice field (else the folder's first), or draws `metric:`, a [metric](/api-docs#metrics), cut by `by:` (`created:month, priority`) and narrowed by `where:` (`region=north`).
- **`catalog-dataset`** charts one read-only `SELECT` over a SQLite, CSV or JSON Lines dataset: `dataset:` is the folder's subpath and the dataset's shortname, and `sql:` is the statement, on one line (without one, `SELECT * FROM data LIMIT 100`). A CSV or JSON Lines file is the table `data`; a SQLite file's tables keep their names. The number is the column named `value`, else the last one, and the other columns are what it is cut by; a column whose values all read as dates (`2026`, `2026-11`, `2026-11-01`) draws a line. `limit:` is 100 by default, at most 100. It runs as the reader, through [`/managed/data-asset/query`](/api-docs#sql-over-sqlite-datasets), so the reader needs to be signed in, `DATA_ASSET_SQL=true` and the right to download the dataset; on a [published](#publishing-a-catalog) page the block says it needs sign-in.
- **`catalog-map`** with `folder:` and a place draws a map: `geo:`, a field holding `{"lat": …, "lon": …}`, or `lat:` and `lon:`, two number fields (a dotted key reaches inside a field). `style:` is `points` (clustered as you zoom out, coloured by `color:`, a choice field), `heat`, or `areas`, which shades `shape:`, a field holding GeoJSON, by `value:`, a number field; with only `shape:`, `areas` is the default. A map reads 1,000 items at most; a folder with more is read again for the points in each view. The base map is `CATALOG_MAP_TILES_URL` (see [Settings](/settings#server--network)); without it the points sit on a plain background. A `catalog-map` with none of `geo`, `lat` and `lon`, or `shape` draws the diagram of links between the folder's items.
- **`catalog-filters`** puts one filter row at the top of the page: `date:` is `created_at`, `updated_at` or a date field, offered as a range, and `fields:` lists fields to narrow by (`fields: region, priority`); a field that is a choice in one of the page's folders offers its options. Tables, tiles, choice charts and maps add it to their search, a metric chart takes the values of fields that are its dimensions, and a dataset block takes none of it. A block names under it what it could not apply. The choice is kept in the page's address (`?from=2026-01-01&to=2026-03-31&f.region=north`), so a filtered view can be shared. Only a page's first `catalog-filters` block counts.
- **`type:`** (`bar`, `line` or `stacked`) and **`title:`** shape a metric or dataset chart, and each of those can be shown as a table.

#### Blogs

New catalog's **Blog** template makes a catalog of kind `blog` with one folder of posts. A post is an item with the fields `name` (its title), `summary`, `body` (Markdown), `cover` (a file field holding a picture) and `published` (its publish date, `YYYY-MM-DD`), and its tags are the entry's own tags. A post without a `published` date is dated by its `created_at`. The blog's front page shows the newest post large, with its cover, then the rest newest first, with tags and months to narrow them. A post switched off (`is_active: false`) is a draft, and one dated after today is scheduled: both are shown, marked, only to those who may create entries in the folder.

#### Catalog templates

A catalog whose space body says `"catalog_settings": {"template": true}` is offered in New catalog, under "From your catalogs", to anyone who can read its space, with a Preview link. A pack ships that line in its space's meta, and whoever may update a catalog's space sets or clears it with **Offer as a template**. Using one makes a new space with the template's catalog settings and copies its schemas, its top-level folders, up to 50 items in each, and all its pages. A copy keeps an item's displayname, description, tags, relationships, `is_active` and a JSON, Markdown or text payload; files, owners, dates and history are not copied, nor are `template` and `published`, nor catalog's meetings and tasks. Nothing links the copy to its template.

#### Publishing a catalog

A catalog's **Publish** dialog, for whoever may create permissions and update roles in `management`, opens the folders chosen, and the pages if chosen, to readers who are not signed in, after an explicit confirmation. They read it at `/cat/p/{space}` (under `CAT_URL`): the catalog's mark, name and navigation, a blog's front page and posts, or a collection's first page, its other pages, tables and item pages. Publishing:

- **makes or rewrites the permission `catalog_<space>_public`** in `management`: `view` and `query` on `content`, `folder`, `media` and `schema`, at the chosen folders, `catalog_pages` when pages are chosen, and `schema`, under the condition `is_active`, so a record switched off never reaches a visitor;
- **adds it to the `world` role,** the anonymous user's (see [Access Control](/access-control)). The shared `world` permission is left as it is;
- **records what is shown** in the space body, `"catalog_settings": {"published": {"folders": ["/posts"], "pages": true}}`, for the reader's navigation. What a visitor may read is the permission's alone.

Unpublishing takes the permission off `world` and switches it off. A visitor reads through [`/public/query`](/api-docs#public-access-public), which `PUBLIC_QUERY_SNAPSHOT_SECONDS` can answer from a few seconds' copy. A post dated after today is left out by the reader, not by the server: a direct `/public/query` returns it.

## 10. Content policy is enforced on the server

The three content arrays plus uniqueness are not merely UI conveniences. When a record is created in a folder, when an entry in it is updated, and when an entry is moved into it, the backend reads the _parent folder's_ config and validates the child against it:

- `content_resource_types` — the child's resource type must be allowed.

- `content_schema_shortnames` — a schema-declaring child must use an allowed schema.

- `workflow_shortnames` — a ticket's workflow must be allowed.

Semantics that matter in practice:

**Empty = open** An empty or absent array imposes no restriction. Restrictions are opt-in.

**Declared values only** A child that names no schema passes `content_schema_shortnames`, and a ticket without a workflow passes `workflow_shortnames`. Pair them with `content_resource_types` when a folder must be airtight.

**Direct children** A folder's policy covers the records directly inside it, not those in its sub-folders, which follow their own folder.

**Fails closed** If the parent folder can't be read, the write is refused (`SOMETHING_WRONG`).

**Checked at commit** An entry's write reads its folder again inside its transaction, and one whose folder changed since its rules were read answers `CONFLICT` (HTTP 409), to be retried.

**Toggleable** Global enforcement is controlled by `ENFORCE_FOLDER_CONTENT_POLICY` (default `true`). Set to `false`, a violation is logged and the write goes through; either way `dmart check` lists content that breaks its folder's policy (`folder_content_violations`).

### Uniqueness

`unique_fields` is checked on every create and update in the folder, and on a move into it. Each inner list is a compound key: a write is refused (`DATA_SHOULD_BE_UNIQUE`) when another record in the folder already holds the same values for every field of it.

- A field is `payload.body.<path>` for a body field, or one of `shortname`, `slug`, `owner_shortname`, `tags`, `displayname.<lang>` and `description.<lang>`. In a folder of users, roles, groups or permissions it names the record's own attribute, such as `email` or `msisdn`.

- An update is checked for a compound when it changes any of its fields, and then against the record as it will be: a field a partial update leaves out counts with its stored value. An update that changes none of a compound's fields is not checked for it.

- A soft-deleted account still counts in the users folder, so its delete removes from its payload the `payload.body` fields named here, as it clears its email and phone, and a new account can take those values. They are not kept, nor written to its history.

- An entry's check runs inside the write's transaction, and writes into a folder with `unique_fields` take their turn, so two writes racing to the same values cannot both pass.

- A folder save that changes its body checks the entries already in the folder against its `unique_fields`, and is refused (`DATA_SHOULD_BE_UNIQUE`) when two of them collide.

- A list value counts each of its elements, and `[]` reaches into a list of objects: `payload.body.variants[].sku`. Only one `[]` per path is supported: a path with two, such as `a[].b[].c`, is not enforced, and the server only logs a warning.

- Values are compared exactly as written, except a user's `email`, which matches in any case. They are compared against every record in the folder, whether or not the writer can read it, so a write can be refused over a record the writer cannot see.

- A user is always held unique by `email` and `msisdn`, whatever the folder declares. An update that keeps the account's own email, in any case, is not checked for it.

- A compound with list values runs one search per combination of them. A write that would need more than `UNIQUENESS_MAX_PROBES` searches (default `1000`, see [Settings](/settings)) is refused with `INVALID_DATA`.

- Uniqueness fails closed, as the content policy does: when the check cannot run (the folder cannot be read, or a search fails), the write is refused with "uniqueness could not be verified" (`SOMETHING_WRONG`).

### Requiring the revision

With `"require_revision": true` in its body, a folder takes an update of an entry directly inside it only when the update names the revision its writer read (see [Writing over what was read](/entity-lifecycle#writing-over-what-was-read-revision)), so no write overwrites a change its writer never saw. An update that names none is refused with `MISSING_DATA` (202, HTTP 400), `this folder requires the revision you read: send "revision" with the update`, and writes nothing. One that names a revision the entry has moved past answers `CONFLICT` (409), as anywhere.

- **A client's update of an entry** is held to it: `update` and `patch`, `assign`, `update_acl`, a workflow step through progress-ticket or MCP's `dmart_progress` (the body's `revision`), and MCP's `dmart_update`. Moves and deletes are not.

- **Writes the server makes over what it has just read** carry that revision themselves, so they need none from the caller: the `collaborators.processed_by` a ticket's lock sets, each row of a saved [alteration](/api-docs#alterations), and an integration record's secrets as [`/oidc/clients/{client_id}/secrets`](/api-docs#integration-records) adds or removes them. A client in such a folder reads the entry, then sends its `revision` with its own write.

- **Not held to it:** a CSV import's updates, a plugin's `save_entry`, and `Dmart.SqlAdapter`, which skip the folder's rules.

- **Direct children only,** as the content policy: an update of the folder itself follows the folder that holds it.

- **Setting it.** Write it into the folder's body through the API. The stock `folder_rendering` schema takes it, and an edited copy only once an operator adds it (see §3).

## 11. Default values

When a property is absent, the admin UI applies these defaults (a stored value of the right type is kept, so a real `false`/empty value is never clobbered):

| Group | Default |
|---|---|
| `allow_view`, `allow_create`, `allow_update` | `true` |
| `allow_delete`, `allow_create_category`, `allow_csv`, `allow_upload_csv`, `use_media`, `stream`, `expand_children`, `disable_filter` | `false` |
| `index_attributes`, `content_schema_shortnames`, `content_resource_types`, `*_columns`, `workflow_shortnames`, `enable_pdf_schema_shortnames` | `[]` |
| `query` | `{ type: "", search: "", filter_types: [] }` |
| `icon`, `icon_opened`, `icon_closed`, `shortname_title`, `sort_by`, `sort_type` | `""` |

The empty `query.type` and `sort_type` are the forms' placeholders, not values a body may store: `folder_rendering` takes only `subpath` or `search` as `query.type` and `ascending` or `descending` as `sort_type`. When cxb and catalog's admin pages save a folder, they leave out an empty `sort_type`, and a `query` with no type: dropped when it holds nothing, saved as a `search` when it has a search or filter types. They write none of the entry's own fields, such as `tags` or `is_active`, into the body.

## 12. Worked examples (real seed folders)

### a. Minimal, read-only listing — `management/permissions`

One column, every edit toggle off. Meant as a pure browse view.

```json
{
  "shortname_title": "Permission Shortname",
  "content_schema_shortnames": [],
  "index_attributes": [
    { "key": "shortname", "name": "Permission Shortname" }
  ],
  "allow_create": false,
  "allow_update": false,
  "allow_delete": false,
  "use_media": false,
  "filter": [],
  "allow_view": true
}
```

### b. Rich, editable listing — `applications/api`

Four columns (two of them payload fields), every edit toggle on, CSV export, a listing of its whole subtree (`expand_children`), constrained to one schema and the `content` type.

```json
{
  "shortname_title": "API Name",
  "content_schema_shortnames": ["api"],
  "content_resource_types": ["content"],
  "index_attributes": [
    { "key": "shortname",  "name": "name" },
    { "key": "subpath",    "name": "Sub path" },
    { "key": "end_point",  "name": "End point" },
    { "key": "verb",       "name": "Verb" }
  ],
  "expand_children": true,
  "allow_create": true,
  "allow_update": true,
  "allow_delete": true,
  "allow_csv": true,
  "use_media": false,
  "allow_view": true
}
```

### c. Distinct search view — `management/notifications`

Two schemas allowed, and a bespoke `search_columns` set that differs from the index columns.

```json
{
  "shortname_title": "ID",
  "content_schema_shortnames": ["system_notification_request", "admin_notification_request"],
  "content_resource_types": ["content"],
  "index_attributes": [
    { "key": "shortname",  "name": "Shortname" },
    { "key": "on_subpath", "name": "On Subpath" },
    { "key": "on_action",  "name": "On Action" },
    { "key": "on_state",   "name": "On State" },
    { "key": "priority",   "name": "Priority" }
  ],
  "search_columns": [
    { "key": "shortname",  "name": "username" },
    { "key": "on_subpath", "name": "On Subpath" }
  ],
  "allow_create": true,
  "allow_update": true,
  "allow_delete": true,
  "allow_view": false
}
```

### d. Sorted folder with a query — `management/health_check`

A `search`-type `query` with an empty search, so cxb adds nothing to the listing, and opens it oldest first (`sort_by`/`sort_type`).

```json
{
  "index_attributes": [ { "key": "shortname", "name": "name" } ],
  "sort_by": "created_at",
  "sort_type": "ascending",
  "query": { "type": "search", "search": "" },
  "content_schema_shortnames": [],
  "content_resource_types": [],
  "workflow_shortnames": [],
  "enable_pdf_schema_shortnames": [],
  "allow_create": false,
  "allow_view": false
}
```

## 13. Validation, strictness & the auto-fixer

Because the schema is exact, a folder body that names it is rejected when it is saved if it contains an unknown field or misses `index_attributes`. `dmart check [space]` counts the folders whose bodies break the schema they name, or this one when they name none (`folder_body_schema_violations`; `hard` adds sample paths). To repair legacy folders that predate the tightened schema, DMART ships a CLI:

```
dmart fix-folder-rendering [space] [--apply]
```

- **Strips** fields that aren't in the canonical schema (kills typos and dead props).

- **Fills** a required-but-missing `index_attributes` with `[]`.

- **Widens** non-empty content-policy arrays so they still cover the folder's existing direct children (won't retroactively orphan data).

- **Reports** invalid `content_resource_types` enum values without silently deleting them.

A folder whose payload names a schema of its own is held to that schema, not this one, so the fixer neither strips nor fills its fields; it still widens and reports.

Run it without `--apply` for a dry-run report; add `--apply` to write the fixes. Without a space it goes through every space. It never touches the folders' content. See the [CLI reference](/cli).

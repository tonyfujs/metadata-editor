# Projects API

Core project operations that apply to all project types.

Base path: `{base_url}` (see skill.md for base URL and auth)

---

## Search / List Projects

```
GET /editor
```

Query parameters:

| Parameter | Type | Description |
|-----------|------|-------------|
| `keywords` | string | Search by title and IDNO |
| `type` | string | Filter by type: `microdata`, `document`, `table`, `timeseries`, `timeseries-db`, `geospatial`, `image`, `script`, `video` |
| `date_start` | date (YYYY-MM-DD) | Projects changed on or after this date |
| `date_end` | date (YYYY-MM-DD) | Projects changed on or before this date |
| `offset` | integer | Pagination offset |
| `limit` | integer | Page size |
| `sort_by` | string | `title_asc`, `title_desc`, `updated_asc`, `updated_desc` |
| `collection` | string | Comma-separated collection IDs e.g. `1,2,3` |
| `exclude_collections` | string | `"true"` to negate the collection filter |
| `ownership` | string | `self`, `shared`, or `self,shared` |
| `users` | string | Comma-separated user IDs e.g. `1,2,3` |

Response: paginated list with `total`, `found`, `offset`, `limit`.

---

## Get Project by ID

```
GET /editor/{id}
```

| Parameter | Location | Required | Description |
|-----------|----------|----------|-------------|
| `id` | path | yes | Project ID (numeric) or IDNO (string) |
| `version` | query | no | Specific version number e.g. `1.0.0` |

Returns study-level metadata for the project.

---

## Get Project as JSON

```
GET /editor/json{id}
```

Note: the path is `/editor/json{id}` (no slash before `{id}`), e.g. `/editor/json42` or `/editor/jsonMY-IDNO-001`.

| Parameter | Location | Required | Default | Description |
|-----------|----------|----------|---------|-------------|
| `id` | path | yes | — | Project ID or IDNO |
| `version` | query | no | — | Specific version number |
| `exclude_variables` | query | no | `0` | Set to `1` to omit variables array (microdata only) |
| `exclude_private_fields` | query | no | `0` | Set to `1` to omit private fields |
| `external_resources` | query | no | `0` | Set to `1` to include external resources array |
| `admin_metadata` | query | no | `0` | Set to `1` to include admin metadata object |

Returns the full project metadata as a JSON object conforming to the relevant type schema.

---

## Delete Project

```
GET /editor/delete/{id}
```

| Parameter | Location | Required | Description |
|-----------|----------|----------|-------------|
| `id` | path | yes | Project ID or IDNO |

Note: uses GET method (not DELETE).

---

## Generate PDF Documentation

```
GET /editor/generate_pdf/{id}
```

| Parameter | Location | Required | Default | Description |
|-----------|----------|----------|---------|-------------|
| `id` | path | yes | — | Project ID or IDNO |
| `include_private_fields` | query | no | `0` | `0` or `1` |
| `template_uid` | query | no | — | Template UID for PDF layout |
| `include_external_resources` | query | no | `0` | `0` or `1` |

Response:
```json
{
  "status": "success",
  "result": { ... }
}
```

---

## Import Project

```
POST /importproject/
Content-Type: application/x-www-form-urlencoded
```

Request body:

| Field | Required | Description |
|-------|----------|-------------|
| `type` | yes | Project type: `microdata`, `document`, `table`, `timeseries`, etc. |
| `file` | yes | Project file (XML, JSON, or zip package) — binary |

Creates a project by importing from an existing metadata file or package.

---

## Get Collections by Project

```
GET /editor/collections/{id}
```

Returns all collections that contain the specified project.

---

## Set Project Template or Change IDNO

```
POST /editor/options/{id}
Content-Type: application/json
```

Set template:
```json
{ "template_uid": "my-template-uid" }
```

Change IDNO:
```json
{ "idno": "NEW-IDNO-001" }
```

---

## Project Versions

### List versions

```
GET /versions/{id}
```

| Parameter | Location | Description |
|-----------|----------|-------------|
| `id` | path | Project ID or IDNO |
| `version` | query | Get a specific version number |

### Create version

```
POST /versions/create
Content-Type: application/json
```

```json
{
  "id": "project-id-or-idno",
  "version_type": "major",        // "major", "minor", or "patch"
  "version_notes": "Description of what changed in this version"
}
```

### Delete version by version number

```
POST /versions/delete
Content-Type: application/json
```

```json
{
  "id": "project-id-or-idno",
  "version": "1.2.0"
}
```

### Delete version by version record ID

```
POST /versions/delete_by_id
Content-Type: application/json
```

```json
{
  "id": "version-record-id"
}
```

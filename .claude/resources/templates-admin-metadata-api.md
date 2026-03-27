# Templates and Admin Metadata API

Manage project display templates and administrative metadata (internal workflow metadata attached to projects).

Base path: `{base_url}` (see skill.md for base URL and auth)

---

## Templates

Templates control how project metadata is displayed and which fields are shown/hidden in the editor UI.

### List templates

```
GET /templates
```

Returns all available templates.

---

### Create template

```
POST /templates
Content-Type: application/json
```

Body conforms to `api-documentation/editor/template-schema.json`. Key fields:

```json
{
  "type": "survey",
  "template": {
    // Template definition object
  }
}
```

---

### Get template by UID

```
GET /templates/{uid}
```

| Parameter | Location | Required | Description |
|-----------|----------|----------|-------------|
| `uid` | path | yes | Template UID string |

---

### Update template

```
POST /templates/update/{uid}
Content-Type: application/json
```

```json
{
  "type": "survey",
  "template": { ... }
}
```

---

### Delete template

```
POST /templates/delete/{uid}
```

---

### Duplicate template

```
POST /templates/duplicate/{uid}
```

Creates a copy of the specified template with a new UID.

---

### Get template translation keys

```
GET /templates/translation_keys/{uid}
```

| Parameter | Location | Required | Default | Description |
|-----------|----------|----------|---------|-------------|
| `uid` | path | yes | — | Template UID |
| `format` | query | no | `full` | `"full"` for detailed array, `"compact"` for key:value pairs |

Response (`format=full`):
```json
{
  "status": "success",
  "translation_keys": [
    {
      "key": "field_title",
      "title": "Title",
      "prop_key": "title"
    }
  ]
}
```

Response (`format=compact`):
```json
{
  "status": "success",
  "translations": {
    "field_title": "Title",
    "field_abstract": "Abstract"
  }
}
```

---

## Admin Metadata Templates

Admin metadata templates define schemas for internal/workflow metadata (e.g. review checklists, quality scores, publishing workflows). These are separate from project display templates.

### List admin metadata templates

```
GET /admin-metadata/templates
```

---

### Get single admin metadata template

```
GET /admin-metadata/templates/{templateUid}
```

---

## Admin Metadata Data

Administrative metadata is associated with a specific project + template combination.

### Get admin metadata for a project

```
GET /admin-metadata/data/{projectId}/{templateUid}
```

| Parameter | Location | Required | Description |
|-----------|----------|----------|-------------|
| `projectId` | path | yes | Project ID or IDNO |
| `templateUid` | path | yes | Admin metadata template UID |

---

### Query admin metadata across projects

```
GET /admin-metadata/data_query
```

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `project_id` | string | no | — | Filter by project ID or IDNO |
| `template` | string | no | — | Template UID(s) — comma-separated for multiple |
| `limit` | integer | no | 50 | Max results |
| `offset` | integer | no | 0 | Pagination offset |
| `date_from` | date (YYYY-MM-DD) | no | — | Filter by changed date ≥ date_from |
| `date_to` | date (YYYY-MM-DD) | no | — | Filter by changed date ≤ date_to |

---

### Create or update admin metadata

```
POST /admin-metadata/data/
Content-Type: application/json
```

```json
{
  "project_id": "SURVEY-001",
  "template_uid": "review-checklist-v1",
  "metadata": {
    "review_status": "approved",
    "reviewer": "Jane Doe",
    "review_date": "2024-03-15",
    "quality_score": 95
  }
}
```

If admin metadata already exists for this project + template combination, it is updated. Otherwise it is created.

---

### Partially update admin metadata (JSON Patch)

```
POST /admin-metadata/data_patch/
Content-Type: application/json
```

```json
{
  "project_id": "SURVEY-001",
  "template_uid": "review-checklist-v1",
  "patches": [
    {
      "op": "replace",
      "path": "/metadata/review_status",
      "value": "needs_revision"
    },
    {
      "op": "add",
      "path": "/metadata/comments",
      "value": "Please update the abstract."
    }
  ]
}
```

`patches` is an array of RFC 6902 JSON Patch operations:

| Field | Required | Description |
|-------|----------|-------------|
| `op` | yes | Operation: `add`, `remove`, `replace`, `move`, `copy`, `test` |
| `path` | yes | JSON Pointer (RFC 6901) e.g. `/metadata/review_status` |
| `value` | conditional | Required for `add`, `replace`; can be any JSON type |
| `from` | conditional | Required for `move`, `copy` operations |

---

### Delete admin metadata

```
POST /admin-metadata/data_remove/
Content-Type: application/json
```

```json
{
  "project_id": "SURVEY-001",
  "template_uid": "review-checklist-v1"
}
```

---

### Get edit history

```
GET /admin-metadata/edit_history/{projectId}/{templateUid}
```

Returns the full edit history for admin metadata associated with a project and template.

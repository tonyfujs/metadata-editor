# Skill: Metadata Editor API Client

## Purpose

This skill equips an agent to build API client functions for the **Metadata Editor API** — a World Bank tool for creating and managing metadata across 9 project types (microdata/survey, document, table, timeseries, timeseries-db, geospatial, image, video, script).

The full OpenAPI specs are in:
- `api-documentation/editor/openapi.yaml` — Editor API (OpenAPI 3.0.0)
- `api-documentation/jobs/swagger.yaml` — Jobs API (Swagger 2.0)
- `api-documentation/editor/*-schema.json` — JSON schemas for each project type

---

## Authentication

All endpoints require an API key passed as a request header:

```
X-API-Key: <your-api-key>
```

There are no OAuth flows or token refreshes. Every request must include this header.

---

## Base URL

```
{scheme}://{host}/index.php/api/
```

- `scheme`: `https` (recommended) or `http`
- `host`: configurable per deployment (e.g. `localhost`, `metadata.example.org`)

Example: `https://metadata.example.org/index.php/api/editor`

When building a client, accept `base_url` as a constructor parameter so callers can point to any deployment.

---

## Standard Response Format

All endpoints return JSON with this envelope:

```json
{
  "status": "success",       // "success" or "failed"
  "message": "...",          // present on errors
  "data": { ... },           // resource data (varies by endpoint)
  "total": 100,              // total matching records (list endpoints)
  "found": 10,               // records in this page (list endpoints)
  "offset": 0,               // current offset
  "limit": 50                // current page size
}
```

Check `status === "success"` before consuming `data`. On failure, `message` contains the error description.

---

## Pagination

List endpoints support:

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `limit` | integer | varies | Max records to return |
| `offset` | integer | 0 | Number of records to skip |

Use `total` from the response to determine if more pages exist.

---

## HTTP Status Codes

| Code | Meaning |
|------|---------|
| 200 | Success |
| 201 | Created |
| 400 | Bad request / validation error |
| 401 | Missing or invalid API key |
| 403 | Access denied (insufficient permissions) |
| 404 | Resource not found |
| 422 | Unprocessable entity |
| 500 | Server error |

---

## Project Types

The API uses these type identifiers consistently across all endpoints:

| Type identifier | Description |
|----------------|-------------|
| `survey` | Microdata / survey data (DDI standard) |
| `timeseries` | Time series indicators |
| `timeseries-db` | Time series database projects |
| `geospatial` | Geospatial / GIS data (ISO 19139) |
| `document` | Publications and documents (Dublin Core) |
| `table` | Tabular data |
| `image` | Images (IPTC/Dublin Core) |
| `video` | Videos (Dublin Core/schema.org) |
| `script` | Research scripts and code |

---

## Resource Index

Load the relevant resource file(s) for the API domain you are working on:

| Task | Resource file |
|------|--------------|
| Search, get, delete, import, version projects | [projects-api.md](resources/projects-api.md) |
| Create or update any project type (full replace) | [project-types-api.md](resources/project-types-api.md) |
| Partial metadata updates (JSON Patch) | [project-types-api.md](resources/project-types-api.md) |
| Microdata data files, variables, uploads, stats | [microdata-api.md](resources/microdata-api.md) |
| Collections CRUD, project membership, ACL | [collections-api.md](resources/collections-api.md) |
| External resources / documentation files | [external-resources-api.md](resources/external-resources-api.md) |
| Project templates and admin metadata | [templates-admin-metadata-api.md](resources/templates-admin-metadata-api.md) |
| Background jobs (PDF generation, data import) | [jobs-api.md](resources/jobs-api.md) |
| Publishing to NADA catalogs | [publishing-api.md](resources/publishing-api.md) |

---

## Common Patterns

### Project ID vs IDNO

Most endpoints accept either a numeric project ID or a user-defined string IDNO interchangeably in path parameters labelled `{id}`, `{sid}`, or `{projectId}`.

### Content Types

- JSON endpoints: `Content-Type: application/json`
- File upload endpoints: `Content-Type: multipart/form-data`
- Import endpoints: `Content-Type: application/x-www-form-urlencoded`

### JSON Patch (partial updates)

Partial updates use RFC 6902 JSON Patch. Operations are sent as an array:

```json
[
  { "op": "replace", "path": "/metadata/title", "value": "New title" },
  { "op": "add", "path": "/metadata/tags/-", "value": "economics" },
  { "op": "remove", "path": "/metadata/deprecated_field" }
]
```

Operations: `add`, `remove`, `replace`, `move`, `copy`, `test`.

### Async / background jobs

Long-running operations (PDF generation, data import, summary statistics) are queued as background jobs. The pattern is:

1. Trigger operation → receive `{ uuid }` in response
2. Poll `GET /jobs/{uuid}` until `status` is `"completed"` or `"failed"`
3. Read `result` (on success) or `error_message` (on failure)

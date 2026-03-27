# Publishing API

Publish project metadata and files to NADA data catalogs, and manage catalog connections.

Base path: `{base_url}` (see skill.md for base URL and auth)

---

## Catalog Connections

A catalog connection stores credentials and URL for a target NADA catalog. Two sets of endpoints manage connections: one under `/catalog-connections` (general management) and one under `/publish/catalog_connections` (publish-context listing).

### List catalog connections

```
GET /catalog-connections
```

Returns all catalog connections.

```
GET /publish/catalog_connections
```

Returns catalog connections configured by the current user for publishing purposes.

---

### Create catalog connection

```
POST /catalog-connections
Content-Type: application/json
```

```json
{
  "title": "World Bank Open Data",
  "url": "https://your-nada-catalog.org",
  "api_key": "your-nada-catalog-api-key"
}
```

Also available under the publish context:

```
POST /publish/catalog_connections
Content-Type: application/json
```

Same request body.

---

### Get catalog connection

```
GET /catalog-connections/{id}
```

| Parameter | Location | Required | Description |
|-----------|----------|----------|-------------|
| `id` | path | yes | Numeric catalog connection ID |

---

### Update catalog connection

```
POST /catalog-connections/update
Content-Type: application/json
```

```json
{
  "title": "Updated Title",
  "url": "https://new-catalog-url.org",
  "api_key": "new-api-key"
}
```

---

### Delete catalog connection

```
POST /catalog-connections/delete
Content-Type: application/json
```

```json
{
  "catalog_id": 5
}
```

---

## Publishing Projects

### Publish project metadata

```
POST /publish/{sid}/{catalog_connection_id}
Content-Type: application/json
```

Sends the complete project JSON metadata to the target NADA catalog.

| Parameter | Location | Required | Description |
|-----------|----------|----------|-------------|
| `sid` | path | yes | Project ID or IDNO |
| `catalog_connection_id` | path | yes | Numeric catalog connection ID |

Request body (all optional):

```json
{
  "repositoryid": "CENTRAL",
  "access_policy": "open",
  "data_remote_url": "https://data.example.org/dataset/001",
  "overwrite": "yes",
  "published": 1
}
```

| Field | Type | Description |
|-------|------|-------------|
| `repositoryid` | string | Target collection/repository in the NADA catalog |
| `access_policy` | string | Access type: `open`, `direct`, `public`, `licensed`, `remote`, `data_na`, `data_enclave` |
| `data_remote_url` | string | URL to remote data repository (required when `access_policy` is `"remote"`) |
| `overwrite` | string | `"yes"` or `"no"` (default `"no"`) — whether to overwrite existing dataset |
| `published` | integer | `0` = draft, `1` = published in catalog |

---

### Publish project thumbnail

```
POST /publish/thumbnail/{sid}/{catalog_connection_id}
```

Publishes the project's thumbnail image to the catalog.

| Parameter | Location | Required | Description |
|-----------|----------|----------|-------------|
| `sid` | path | yes | Project ID or IDNO |
| `catalog_connection_id` | path | yes | Numeric catalog connection ID |

Response:
```json
{
  "status": "success",
  "result": { ... }
}
```

---

### Publish a single external resource

```
POST /publish/external_resource/{sid}
Content-Type: application/json
```

Publishes one external resource (documentation file) to a NADA catalog.

| Parameter | Location | Required | Description |
|-----------|----------|----------|-------------|
| `sid` | path | yes | Project ID or IDNO |

Request body:

```json
{
  "resource_id": 12,
  "catalog_id": 3,
  "overwrite": "no"
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `resource_id` | integer | yes | Resource ID to publish |
| `catalog_id` | integer | yes | Catalog connection ID |
| `overwrite` | string | no | `"yes"` or `"no"` (default `"no"`) |

Response:
```json
{
  "resource": { ... },
  "resource_upload": { ... }
}
```

---

### Publish all external resources

```
POST /publish/external_resources/{sid}/{connection_id}
```

Publishes all external resources for a project to the specified catalog.

| Parameter | Location | Required | Description |
|-----------|----------|----------|-------------|
| `sid` | path | yes | Project ID or IDNO |
| `connection_id` | path | yes | Numeric catalog connection ID |

Response: array of publish results, one per resource.

---

## Typical Publishing Workflow

1. Look up or create a catalog connection (`GET /catalog-connections` / `POST /catalog-connections`)
2. Publish project metadata (`POST /publish/{sid}/{catalog_connection_id}`)
3. Optionally publish thumbnail (`POST /publish/thumbnail/{sid}/{catalog_connection_id}`)
4. Optionally publish external resources (`POST /publish/external_resources/{sid}/{connection_id}`)

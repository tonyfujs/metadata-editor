# Project Types API

Create, update, and partially update projects of each supported type.

Base path: `{base_url}` (see skill.md for base URL and auth)

---

## Create / Update Pattern

Every project type has two full-replacement endpoints:

```
POST /editor/create/{type}          # Create new project
POST /editor/update/{type}/{id}     # Replace existing project metadata
```

Both accept `Content-Type: application/json` and a body conforming to the type's JSON schema (see schema files in `api-documentation/editor/`).

The `id` path parameter accepts either the numeric project ID or the IDNO string.

---

## Survey / Microdata

```
POST /editor/create/survey
POST /editor/update/survey/{id}
```

Schema file: `api-documentation/editor/survey-schema.json`

Key top-level fields:

| Field | Type | Description |
|-------|------|-------------|
| `idno` | string | User-defined unique identifier |
| `repositoryid` | string | Repository/collection ID (e.g. `"CENTRAL"`) |
| `access_policy` | string | `licensed`, `direct`, `open`, `public`, `remote`, `data_na`, `data_enclave` |
| `published` | integer | `0` = draft, `1` = published |
| `overwrite` | string | `"yes"` to overwrite if IDNO already exists |

Metadata is nested under a `study_desc` object following DDI CodeBook 2.5 structure. Key nested fields:

```json
{
  "idno": "SURVEY-001",
  "repositoryid": "CENTRAL",
  "access_policy": "open",
  "published": 1,
  "overwrite": "yes",
  "study_desc": {
    "title_statement": {
      "idno": "SURVEY-001",
      "title": "National Household Survey 2022"
    },
    "study_info": {
      "nation": [{ "name": "Pakistan" }],
      "abstract": "Survey abstract..."
    },
    "production_statement": {
      "producers": [{ "name": "Statistics Bureau", "role": "Primary investigator" }]
    }
  }
}
```

---

## Timeseries

```
POST /editor/create/timeseries
POST /editor/update/timeseries/{id}
```

Schema file: `api-documentation/editor/timeseries-schema.json`

Key fields:

| Field | Type | Description |
|-------|------|-------------|
| `idno` | string | Unique identifier |
| `series_description` | object | Core metadata object |
| `published` | integer | `0` or `1` |
| `overwrite` | string | `"yes"` to overwrite existing |

---

## Timeseries Database

```
POST /editor/create/timeseries-db
POST /editor/update/timeseries-db/{id}
```

Schema file: `api-documentation/editor/timeseries-db-schema.json`

Key fields:

| Field | Type | Description |
|-------|------|-------------|
| `idno` | string | Unique identifier |
| `metadata` | object | Database-level metadata |
| `published` | integer | `0` or `1` |
| `overwrite` | string | `"yes"` to overwrite existing |

---

## Geospatial

```
POST /editor/create/geospatial
POST /editor/update/geospatial/{id}
```

Schema file: `api-documentation/editor/geospatial-schema.json`

Follows ISO 19139 standard. Key fields:

| Field | Type | Description |
|-------|------|-------------|
| `idno` | string | Unique identifier |
| `metadata` | object | ISO 19139 metadata object |
| `published` | integer | `0` or `1` |
| `overwrite` | string | `"yes"` to overwrite existing |

---

## Document

```
POST /editor/create/document
POST /editor/update/document/{id}
```

Schema file: `api-documentation/editor/document-schema.json`

Follows Dublin Core + BibTeX + MARC21. Key fields:

| Field | Type | Description |
|-------|------|-------------|
| `idno` | string | Unique identifier |
| `metadata` | object | Document metadata object |
| `published` | integer | `0` or `1` |
| `overwrite` | string | `"yes"` to overwrite existing |

Example metadata fields inside `metadata`:

```json
{
  "idno": "DOC-001",
  "metadata": {
    "title_statement": { "idno": "DOC-001", "title": "Annual Report 2023" },
    "authors": [{ "first_name": "Jane", "last_name": "Doe" }],
    "date_published": "2023-12-01",
    "abstract": "Report abstract...",
    "languages": [{ "name": "English", "code": "EN" }]
  },
  "published": 1
}
```

---

## Table

```
POST /editor/create/table
POST /editor/update/table/{id}
```

Schema file: `api-documentation/editor/table-schema.json`

Key fields:

| Field | Type | Description |
|-------|------|-------------|
| `idno` | string | Unique identifier |
| `metadata` | object | Table metadata object |
| `published` | integer | `0` or `1` |
| `overwrite` | string | `"yes"` to overwrite existing |

---

## Image

```
POST /editor/create/image
POST /editor/update/image/{id}
```

Schema file: `api-documentation/editor/image-schema.json`

Follows IPTC + Dublin Core standards. Key fields:

| Field | Type | Description |
|-------|------|-------------|
| `idno` | string | Unique identifier |
| `metadata` | object | Image metadata object |
| `published` | integer | `0` or `1` |
| `overwrite` | string | `"yes"` to overwrite existing |

---

## Video

```
POST /editor/create/video
POST /editor/update/video/{id}
```

Schema file: `api-documentation/editor/video-schema.json`

Follows Dublin Core + schema.org. Key fields:

| Field | Type | Description |
|-------|------|-------------|
| `idno` | string | Unique identifier |
| `metadata` | object | Video metadata object |
| `published` | integer | `0` or `1` |
| `overwrite` | string | `"yes"` to overwrite existing |

---

## Script

```
POST /editor/create/script
POST /editor/update/script/{id}
```

Schema file: `api-documentation/editor/script-schema.json`

Key fields:

| Field | Type | Description |
|-------|------|-------------|
| `idno` | string | Unique identifier |
| `metadata` | object | Script metadata object |
| `published` | integer | `0` or `1` |
| `overwrite` | string | `"yes"` to overwrite existing |

---

## Partial Update (JSON Patch)

```
POST /editor/patch/{project-type}/{id}
Content-Type: application/json
```

Applies RFC 6902 JSON Patch operations to partially update project metadata. Works for all project types.

Path parameters:

| Parameter | Values |
|-----------|--------|
| `project-type` | `survey`, `timeseries`, `timeseries-db`, `geospatial`, `document`, `table`, `image`, `script`, `video` |
| `id` | Project ID or IDNO |

Request body — array of patch operations:

```json
[
  {
    "op": "replace",
    "path": "/metadata/title",
    "value": "Updated Title"
  },
  {
    "op": "add",
    "path": "/metadata/keywords/-",
    "value": "poverty"
  },
  {
    "op": "remove",
    "path": "/metadata/deprecated_field"
  }
]
```

Supported operations:

| `op` | Description |
|------|-------------|
| `add` | Add value at path (or append to array with `-` suffix) |
| `remove` | Remove field at path |
| `replace` | Replace value at path |
| `move` | Move value from `from` path to `path` |
| `copy` | Copy value from `from` path to `path` |
| `test` | Assert value at path equals `value` (fails if mismatch) |

`path` is a JSON Pointer (RFC 6901). Example: `/study_desc/title_statement/title`.

---

## SDMX Metadata Report Set

```
POST /editor/sdmx/{id}
Content-Type: application/json
```

Create or update an SDMX metadata report set for a project. Body conforms to `api-documentation/editor/sdmx-json-metadata-schema.json`.

# External Resources API

Manage documentation files and links associated with projects (reports, questionnaires, tables, etc.).

Base path: `{base_url}` (see skill.md for base URL and auth)

---

## List Resources

```
GET /resources/{projectId}
```

Returns all external resources for a project.

| Parameter | Location | Required | Description |
|-----------|----------|----------|-------------|
| `projectId` | path | yes | Numeric project ID |

---

## Create Resource

```
POST /resources/{projectId}
Content-Type: multipart/form-data
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `projectId` (path) | integer | yes | Numeric project ID |
| `dctype` | string | yes | Resource type (see types below) |
| `title` | string | yes | Resource title |
| `author` | string | no | Author(s) |
| `dcdate` | string | no | Date |
| `country` | string | no | Country |
| `language` | string | no | Language |
| `contributor` | string | no | Contributor(s) |
| `publisher` | string | no | Publisher |
| `rights` | string | no | Rights/license |
| `description` | string | no | Short description |
| `abstract` | string | no | Abstract |
| `toc` | string | no | Table of contents |
| `file` | binary | no | File to upload and attach |
| `filename` | string | no | Filename string or URL (alternative to file upload) |

### Resource type values (`dctype`)

Common values used in the Metadata Editor context:

| Value | Description |
|-------|-------------|
| `Document [doc/oth]` | Generic document or other |
| `Document [doc/ref]` | Reference document |
| `Document [doc/rep]` | Report |
| `Document [doc/tec]` | Technical document |
| `Table` | Data table |
| `Questionnaire` | Survey questionnaire |
| `Microdata File [dat/micro]` | Microdata file |
| `Map` | Geographic map |
| `Photo` | Photograph |
| `Script` | Code/script |

Use `file` to upload a binary file (PDF, document, image, etc.), or `filename` to reference an external URL or existing filename. These are mutually exclusive — use one or the other.

---

## Update Resource

```
POST /resources/{projectId}/{resourceId}
Content-Type: multipart/form-data
```

Same fields as Create. Both `projectId` and `resourceId` are numeric.

If `file` is provided, it replaces any existing attached file.

---

## Delete Resource

```
POST /resources/delete/{projectId}/{resourceId}
```

Note: uses POST method (not DELETE).

---

## Generate / Export

### Generate JSON representation

```
GET /resources/write_json{projectId}
```

Note: no slash before `{projectId}`, e.g. `/resources/write_json42`.

Generates a JSON representation of all resources for the project.

---

### Generate RDF

```
GET /resources/write_rdf{projectId}
```

Generates RDF data for all resources.

---

### Download RDF

```
GET /resources/rdf{projectId}
```

Downloads the RDF file directly.

---

## Import Resources

```
POST /resources/import/{projectId}
Content-Type: application/x-www-form-urlencoded
```

Imports resources from an RDF or JSON file.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `file` | binary | yes | RDF or JSON file to import |

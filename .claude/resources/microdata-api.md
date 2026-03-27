# Microdata API

Endpoints specific to microdata/survey projects: data files, variables, file uploads, and statistics generation.

Base path: `{base_url}` (see skill.md for base URL and auth)

---

## Data Files

### List data files

```
GET /editor/{id}/data_files
```

Returns all data files associated with a microdata project.

| Parameter | Location | Required | Description |
|-----------|----------|----------|-------------|
| `id` | path | yes | Project ID or IDNO |

Response includes file metadata: `file_id`, `file_name`, `file_type`, `case_count`, `var_count`.

---

### Upload data file

```
POST /data/datafile/{id}
Content-Type: multipart/form-data
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` (path) | string | yes | Project ID or IDNO |
| `file` | binary | yes | Data file (CSV, Stata .dta, SPSS .sav, etc.) |
| `store_data` | string | yes | `"store"` (keep data accessible) or `"remove"` (delete after metadata extraction) |
| `overwrite` | integer | no | `0` (default) or `1` to overwrite existing file |

Response:
```json
{
  "status": "success",
  "result": {
    "uploaded": {
      "uploaded_file_name": "survey_data.dta",
      "base64": "..."
    },
    "file_id": "42"
  }
}
```

---

### Replace existing data file

```
POST /data/replace_datafile/{sid}/{file_id}
Content-Type: multipart/form-data
```

Replaces an existing data file and automatically detects variable changes (added, removed, updated).

| Parameter | Location | Required | Description |
|-----------|----------|----------|-------------|
| `sid` | path | yes | Project ID or IDNO |
| `file_id` | path | yes | ID of the data file to replace |
| `file` | form field (binary) | yes | New data file |

Response:
```json
{
  "status": "success",
  "message": "3 variable(s) removed, 10 variable(s) updated, 2 new variable(s) added",
  "result": { ... }
}
```

---

## Variables

### List variables

```
GET /editor/{id}/variables
```

| Parameter | Location | Required | Default | Description |
|-----------|----------|----------|---------|-------------|
| `id` | path | yes | — | Project ID (numeric) |
| `detailed` | query | no | `0` | Set to `1` for full variable metadata; `0` returns only `name`, `labl`, `fid`, `vid`, `field_dtype`, `sort_order` |
| `limit` | query | no | all | Max variables to return; omit or `0` for all |
| `offset` | query | no | `0` | Variables to skip (for pagination) |

---

### Get single variable

```
GET /editor/{id}/variables/{varId}
```

| Parameter | Location | Required | Description |
|-----------|----------|----------|-------------|
| `id` | path | yes | Project ID or IDNO |
| `varId` | path | yes | Variable ID |

Returns full variable metadata object.

---

## Summary Statistics

### Queue statistics for all variables

```
GET  /data/generate_summary_stats_queue/{sid}/{file_id}
POST /data/generate_summary_stats_queue/{sid}/{file_id}
```

Queues summary statistics and frequency generation for all variables in a data file as a background job.

| Parameter | Location | Required | Description |
|-----------|----------|----------|-------------|
| `sid` | path | yes | Project ID or IDNO |
| `file_id` | path | yes | Data file ID |

---

### Generate statistics for specific variables

```
POST /data/generate_summary_stats_variable/{sid}/{file_id}
Content-Type: application/json
```

| Parameter | Location | Required | Description |
|-----------|----------|----------|-------------|
| `sid` | path | yes | Project ID or IDNO |
| `file_id` | path | yes | Data file ID |

Request body:
```json
{
  "var_names": ["age", "income", "region"]
}
```

Response:
```json
{
  "status": "success",
  "result": "...",
  "variables_imported": { ... },
  "response": { ... }
}
```

---

## CSV Generation

### Convert data file to CSV

```
GET /data/generate_csv/{sid}/{file_id}
```

Queues a background job to convert a data file (DTA, SAV, etc.) to CSV format.

| Parameter | Location | Required | Description |
|-----------|----------|----------|-------------|
| `sid` | path | yes | Project ID or IDNO |
| `file_id` | path | yes | Data file ID |

---

## Data File Utilities

### Get columns diff (sync with CSV)

```
GET /datafiles/columns_diff/{sid}/{file_id}
```

Returns the difference between variable names in the metadata database and column headers in the CSV. Use to identify sync issues.

Response:
```json
{
  "status": "success",
  "columns_diff": {
    "in_sync": false,
    "columns_in_db_not_in_csv": ["old_var"],
    "columns_in_csv_not_in_db": ["new_var"]
  }
}
```

---

### Get invalid variable names

```
GET /datafiles/invalid_variable_names/{sid}/{file_id}
```

Lists variables that do not meet Stata/SPSS naming rules.

Response:
```json
{
  "status": "success",
  "invalid_names": [
    {
      "name": "_badvar",
      "message": "Variable name starts with underscore",
      "reason": "leading_underscore"
    }
  ]
}
```

Possible `reason` values: `leading_underscore`, `invalid_chars`, `starts_with_number`, `too_long`, `empty`.

---

## File Uploads (with Chunked Support)

For large files, use the chunked upload endpoint.

### Upload file

```
POST /upload/{sid}
Content-Type: multipart/form-data
```

**Normal upload** — send the file in field `file`:

```
POST /upload/{sid}
Content-Type: multipart/form-data

file=<binary>
```

**Chunked upload** — send each chunk in field `chunk` with these headers:

| Header | Required | Description |
|--------|----------|-------------|
| `X-Chunk-Index` | yes | Current chunk number (0-based) |
| `X-Total-Chunks` | yes | Total number of chunks |
| `X-Upload-ID` | yes | Unique identifier for this upload (generate a UUID) |
| `X-File-Name` | yes | Original filename |
| `X-File-Size` | yes | Total file size in bytes |
| `X-Is-Final-Chunk` | yes | `1` for the last chunk, `0` otherwise |

Response (chunked, non-final chunk):
```json
{
  "status": "chunk_received",
  "upload_method": "chunked",
  "upload_id": "abc-123",
  "chunk_index": 2,
  "chunks_received": 3,
  "total_chunks": 10,
  "percent_complete": 30.0
}
```

Response (final chunk or normal upload):
```json
{
  "status": "success",
  "upload_method": "normal",
  "upload_id": "abc-123",
  "file_name": "large_survey.dta",
  "file_path": "/uploads/...",
  "file_size": 104857600,
  "file_type": "application/octet-stream"
}
```

---

### Get upload status

```
GET /upload/status/{sid}/{upload_id}
```

| Parameter | Location | Description |
|-----------|----------|-------------|
| `sid` | path | Project ID or IDNO |
| `upload_id` | path | Upload ID from the upload response |

Response:
```json
{
  "chunks_received": 7,
  "total_chunks": 10,
  "percent_complete": 70.0
}
```

---

### Cancel chunked upload

```
DELETE /upload/{sid}/{upload_id}
```

Cancels an in-progress chunked upload and removes temporary files.

Response:
```json
{
  "status": "success",
  "message": "Upload cancelled successfully"
}
```

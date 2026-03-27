# Jobs API

Background job queue for asynchronous processing tasks (PDF generation, data import, statistics).

Base path: `{base_url}` (see skill.md for base URL and auth)

Spec: `api-documentation/jobs/swagger.yaml`

---

## Job Lifecycle

```
pending → processing → completed
                    → failed
```

All long-running operations are processed asynchronously:
1. Trigger the operation → get back a `uuid`
2. Poll `GET /jobs/{uuid}` until `status` is `"completed"` or `"failed"`
3. On `"completed"`: read `result` for output data
4. On `"failed"`: read `error_message` for failure details

---

## Job Object

Full job object returned by `GET /jobs/{uuid}`:

| Field | Type | Description |
|-------|------|-------------|
| `uuid` | string | Unique job identifier (use this for polling) |
| `job_type` | string | Type of job e.g. `"generate_pdf"`, `"import_microdata"` |
| `status` | string | `pending`, `processing`, `completed`, or `failed` |
| `priority` | integer | Job priority |
| `user_id` | integer | User who created the job (null for system jobs) |
| `payload` | object | Job-specific input parameters |
| `result` | object | Job output (null until completed) |
| `error_message` | string | Error details when status is `failed` |
| `attempts` | integer | Number of processing attempts so far |
| `max_attempts` | integer | Maximum retry attempts |
| `created_at` | datetime | When job was created |
| `started_at` | datetime | When job started processing (null if not started) |
| `completed_at` | datetime | When job finished (null if not done) |
| `worker_id` | string | Worker processing this job (null if not processing) |

---

## List Jobs

```
GET /jobs
```

Returns basic job info (without `payload` and `result`). Use `GET /jobs/{uuid}` for full details.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `status` | string | — | Filter: `pending`, `processing`, `completed`, `failed` |
| `job_type` | string | — | Filter by job type |
| `user_id` | integer | — | Filter by user ID (admin only, or own jobs) |
| `limit` | integer | 50 | Page size |
| `offset` | integer | 0 | Pagination offset |

---

## Get Job Details

```
GET /jobs/{uuid}
```

Returns the full job object including `payload` and `result`.

| Parameter | Location | Description |
|-----------|----------|-------------|
| `uuid` | path | Job UUID (or numeric ID for backward compatibility) |

---

## Create Generic Job

```
POST /jobs
Content-Type: application/json
```

```json
{
  "job_type": "generate_pdf",
  "payload": {
    "project_id": "SURVEY-001",
    "include_private_fields": 0
  }
}
```

---

## Convenience: Create PDF Generation Job

```
POST /jobs/generate_pdf
Content-Type: application/json
```

Equivalent to `POST /jobs` with `job_type="generate_pdf"`.

```json
{
  "project_id": "SURVEY-001",
  "include_private_fields": 0,
  "template_uid": "my-template",
  "include_external_resources": 1
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `project_id` | string | yes | Project ID or IDNO |
| `include_private_fields` | integer | no | `0` or `1` |
| `template_uid` | string | no | Template UID for PDF layout |
| `include_external_resources` | integer | no | `0` or `1` |

Response (201 Created):
```json
{
  "status": "success",
  "uuid": "3f7a1c2e-...",
  "job_status_link": "https://host/index.php/api/jobs/3f7a1c2e-..."
}
```

---

## Convenience: Import Microdata

```
POST /jobs/import_microdata/{project_id}
Content-Type: multipart/form-data
```

Uploads a data file and queues an import job in one step.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `project_id` (path) | string | yes | Project ID or IDNO |
| `file` | binary | yes | Data file (CSV, DTA, SAV, etc.) |
| `overwrite` | integer | no | `0` (default) or `1` |
| `store_data` | string | no | `"store"` (default) or `"remove"` |

Response (201 Created):
```json
{
  "status": "success",
  "uuid": "8d2e4f1a-...",
  "file_id": "99",
  "job_status_link": "https://host/index.php/api/jobs/8d2e4f1a-..."
}
```

---

## Get Available Job Types

```
GET /jobs/types
```

Returns all registered job types with descriptions.

---

## Queue Status

```
GET /jobs/status
```

| Parameter | Location | Required | Description |
|-----------|----------|----------|-------------|
| `user_id` | query | no | Filter stats by user (admin only, or own stats) |

Returns counts by status: total pending, processing, completed, failed.

---

## Worker Status

```
GET /jobs/worker_status
```

Checks if the background worker daemon is running (via PID file and heartbeat).

Response:
```json
{
  "status": "success",
  "worker_running": true,
  "pid": 12345,
  "last_heartbeat": "2024-03-15T10:30:00Z"
}
```

---

## Polling Example

```python
import time

# 1. Create job
response = post("/jobs/generate_pdf", json={"project_id": "MY-SURVEY"})
uuid = response["uuid"]

# 2. Poll until done
while True:
    job = get(f"/jobs/{uuid}")
    if job["status"] in ("completed", "failed"):
        break
    time.sleep(2)

# 3. Handle result
if job["status"] == "completed":
    print(job["result"])
else:
    print("Job failed:", job["error_message"])
```

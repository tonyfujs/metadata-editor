# Collections API

Manage collections (groupings of projects), project membership, and user access control.

Base path: `{base_url}` (see skill.md for base URL and auth)

---

## Collection CRUD

### List collections

```
GET /collections
```

Returns all collections accessible to the authenticated user.

---

### Create collection

```
POST /collections
Content-Type: application/json
```

```json
{
  "title": "Climate Data Projects",
  "description": "Collection of climate-related datasets"
}
```

---

### Get collection by ID

```
GET /collections/{id}
```

Returns full collection details including `id`, `title`, `description`, `created`, `changed`, `created_by`, `username`.

---

### Update collection

```
POST /collections/update/{collectionId}
Content-Type: application/json
```

```json
{
  "title": "Updated Title",
  "description": "Updated description"
}
```

---

### Delete collection

```
DELETE /collections/{id}
```

---

### Copy collection

```
POST /collections/copy
Content-Type: application/json
```

```json
{
  "source_id": 5,
  "target_id": 10
}
```

---

### Move collection

```
POST /collections/move
Content-Type: application/json
```

```json
{
  "source_id": 5,
  "target_id": 10
}
```

---

## Project Membership

### List projects in a collection

```
POST /collections/projects?collection_id={id}
```

| Parameter | Location | Required | Description |
|-----------|----------|----------|-------------|
| `collection_id` | query | yes | Collection ID |

---

### Add projects to collection(s)

```
POST /collections/add_projects
Content-Type: application/json
```

```json
{
  "collections": [1, 2, 3],
  "id_format": "id",          // "id" (numeric) or "idno" (string)
  "projects": ["42", "58"]    // project IDs or IDNOs depending on id_format
}
```

---

### Remove projects from collection(s)

```
POST /collections/remove_projects
Content-Type: application/json
```

Same body structure as `add_projects`.

---

### Set template for all projects in a collection

```
POST /collections/template
Content-Type: application/json
```

```json
{
  "collection_id": 3,
  "template_uid": "my-template-uid",
  "project_type": "survey"    // e.g. survey, timeseries, table, document, geospatial
}
```

---

## User Permissions

### Get current user's collection permissions

```
GET /collections/permissions
```

Returns permission summary for all collections the user can access:

```json
{
  "status": "success",
  "user_id": 123,
  "is_admin": false,
  "admin_type": "collection",     // "global", "collection", or "none"
  "collections": {
    "1": {
      "id": 1,
      "title": "Research Data",
      "permission_level": "edit",  // "view", "edit", or "admin"
      "can_edit": true,
      "can_admin": false,
      "can_delete": false,
      "can_manage_access": false,
      "can_add_projects": true,
      "can_remove_projects": true
    }
  }
}
```

---

## User Project Access

Controls which users can access projects within a collection.

### List users with project access

```
GET /collections/user_project_access/{collectionId}
```

### Grant user project access

```
POST /collections/user_project_access
Content-Type: application/json
```

```json
{
  "collection_id": 3,
  "user_id": 42,
  "permissions": ["view"]
}
```

### Remove user project access

```
POST /collections/remove_user_project_access
Content-Type: application/json
```

```json
{
  "collection_id": 3,
  "user_id": 42
}
```

---

## User ACL (Collection-level Access)

Controls which users can administer the collection itself.

### List users with collection ACL

```
GET /collections/user_acl/{collectionId}
```

### Add user to collection ACL

```
POST /collections/user_acl
Content-Type: application/json
```

```json
{
  "collection_id": 3,
  "user_id": 42,
  "permissions": ["view"]
}
```

### Update user ACL permissions

```
POST /collections/user_acl_update
Content-Type: application/json
```

Same body as add.

### Remove user from collection ACL

```
POST /collections/user_acl_remove
Content-Type: application/json
```

```json
{
  "collection_id": 3,
  "user_id": 42
}
```

### Check if user has ACL access

```
GET /collections/user_acl_check/{collectionId}/{userId}
```

# Flow Tags

Tags allow you to classify flows with reusable labels for improved organization and filtering.

---

## Overview

Tags complement the folder structure by allowing **cross-cutting classification**. A flow can belong to one folder but have multiple tags (e.g. `notifications`, `onboarding`, `critical`).

Key characteristics:
- Tags are **global** and **reusable** across all flows
- A flow can have **multiple tags**
- Slugs are **auto-generated** from the tag name
- Deleting a tag **automatically removes** all its flow associations

---

## API Reference

### List All Tags

```http
GET /autobuilder/api/tags
```

**Response:**
```json
{
  "data": [
    { "id": "01JN2...", "name": "critical", "slug": "critical" },
    { "id": "01JN3...", "name": "notifications", "slug": "notifications" }
  ]
}
```

---

### Create a Tag

```http
POST /autobuilder/api/tags
Content-Type: application/json

{
  "name": "onboarding"
}
```

The `slug` is automatically generated from the name (`onboarding` → `onboarding`, `My Tag` → `my-tag`).

**Response (201):**
```json
{
  "data": {
    "id": "01JN4...",
    "name": "onboarding",
    "slug": "onboarding"
  }
}
```

**Validation:**
- `name` is required, max 50 characters, must be unique

---

### Attach a Tag to a Flow

```http
POST /autobuilder/api/flows/{flow}/tags/{tag}
```

This operation is **idempotent** — attaching the same tag twice has no effect.

**Response (200):**
```json
{ "message": "Tag attached" }
```

---

### Detach a Tag from a Flow

```http
DELETE /autobuilder/api/flows/{flow}/tags/{tag}
```

**Response (200):**
```json
{ "message": "Tag detached" }
```

---

## Filtering Flows by Tag

Use the `tag` query parameter on the flows index endpoint:

```http
GET /autobuilder/api/flows?tag=critical
```

The filter accepts both the tag **slug** and the tag **name**.

You can combine it with other filters:

```http
GET /autobuilder/api/flows?tag=critical&active=true
GET /autobuilder/api/flows?tag=onboarding&search=welcome
```

---

## Tags in Flow Responses

Tags are included in the `FlowResource` response when loaded:

```json
{
  "id": "01JN...",
  "name": "My Flow",
  "active": true,
  "tags": [
    { "id": "01JN2...", "name": "critical", "slug": "critical" },
    { "id": "01JN3...", "name": "notifications", "slug": "notifications" }
  ]
}
```

Tags are returned in `GET /autobuilder/api/flows` (index) and `GET /autobuilder/api/flows/{flow}` (show).

---

## Example Workflow

```bash
# 1. Create tags
curl -X POST /autobuilder/api/tags -d '{"name": "critical"}'
curl -X POST /autobuilder/api/tags -d '{"name": "notifications"}'

# 2. Attach tags to a flow
curl -X POST /autobuilder/api/flows/{flow_id}/tags/{critical_tag_id}
curl -X POST /autobuilder/api/flows/{flow_id}/tags/{notifications_tag_id}

# 3. Filter flows by tag
curl /autobuilder/api/flows?tag=critical
```

---

## Next Steps

- [Configuration](Configuration) - Package configuration options
- [Webhooks](Webhooks) - Trigger flows via HTTP webhooks
- [Health Endpoints](Health-Endpoints) - Monitor your installation

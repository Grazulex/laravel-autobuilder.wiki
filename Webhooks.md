# Webhooks

Complete guide to using webhooks with Laravel AutoBuilder.

---

## Overview

Webhooks allow external systems to trigger flows by sending HTTP requests to a dedicated URL. AutoBuilder handles routing, secret validation, rate limiting, and response customization.

---

## Setting Up a Webhook

### 1. Create a Flow with Webhook Trigger

Add a **Webhook Received** trigger to your flow. Configure:

| Field | Description |
|-------|-------------|
| `path` | Unique path segment (e.g., `my-webhook`, `api/v1/orders`) |
| `method` | HTTP method to accept: POST, GET, PUT, PATCH, DELETE, or ANY |
| `secret` | (Optional) Secret for `X-Webhook-Secret` header validation |

### 2. Webhook URL Format

The full webhook URL is:

```
{APP_URL}/{prefix}/webhook/{path}
```

With default configuration:
```
https://your-app.test/autobuilder/webhook/my-webhook
```

The prefix is configurable in `config/autobuilder.php`:
```php
'routes' => [
    'prefix' => 'autobuilder', // Change this to customize
],
```

### 3. Copy the URL

In the flow editor, select the webhook trigger node. The Properties Panel shows the full URL with a **Copy URL** button.

---

## Path Normalization

Webhook paths are automatically normalized for consistent matching:

- Converted to **lowercase**
- **Slugified** per segment (spaces become dashes, special chars removed)
- **Leading/trailing slashes** trimmed
- **Multiple slashes** collapsed

| Input | Stored As |
|-------|-----------|
| `My-Webhook` | `my-webhook` |
| `/api/v1/orders/` | `api/v1/orders` |
| `API/V1/My Hook` | `api/v1/my-hook` |
| `  test  ` | `test` |

This means incoming requests are matched case-insensitively and slash-tolerantly.

---

## Webhook Context

When a webhook fires, the following data is available to downstream nodes.

### Namespaced Keys (Recommended)

Access via `{{ webhook.* }}`:

| Key | Description |
|-----|-------------|
| `webhook.method` | HTTP method (GET, POST, etc.) |
| `webhook.path` | Normalized path |
| `webhook.query` | Query string parameters |
| `webhook.payload` | Request body (all fields) |
| `webhook.headers` | All request headers |
| `webhook.ip` | Client IP address |
| `webhook.content_type` | Content-Type header value |
| `webhook.user_agent` | User-Agent header value |

### Flat Keys (Backward Compatible)

These keys are also available for backward compatibility:

| Key | Description |
|-----|-------------|
| `method` | HTTP method |
| `path` | Normalized path |
| `query` | Query string parameters |
| `body` | Request body (same as `webhook.payload`) |
| `headers` | All request headers |

### Example Usage in Nodes

```
# Access a field from the webhook body
{{ webhook.payload.email }}
{{ body.email }}          # Same thing, backward compatible

# Access query parameters
{{ webhook.query.page }}

# Access metadata
{{ webhook.ip }}
{{ webhook.user_agent }}
```

---

## Webhook Answer

By default, webhooks return:

```json
HTTP 202
{"status": "accepted", "run_id": "..."}
```

Use the **Webhook Answer** action to send a custom HTTP response.

### Fields

| Field | Type | Description |
|-------|------|-------------|
| `status_code` | Number | HTTP status code (default: 200) |
| `content_type` | Select | Response content type (JSON, Text, HTML, XML) |
| `response_body` | Code | Response body (supports `{{ variables }}`) |
| `response_headers` | KeyValue | Additional response headers |

### Example: Custom JSON Response

```
status_code: 201
content_type: application/json
response_body: {"id": "{{ created_model.id }}", "status": "created"}
```

### Example: Plain Text Acknowledgement

```
status_code: 200
content_type: text/plain
response_body: OK - processed {{ webhook.payload.event }}
```

### How It Works

1. The Webhook Answer action stores the response in the flow context
2. After flow execution completes, the webhook controller checks for a custom response
3. If found, it returns the custom response instead of the default 202
4. If multiple Webhook Answer actions execute, the last one wins

> **Note:** Flows with a Webhook Answer action are automatically set to synchronous execution to ensure the response is available before the HTTP connection closes.

---

## Secret Validation

When a secret is configured on the trigger:

1. The caller must include an `X-Webhook-Secret` header
2. The header value must exactly match the configured secret
3. Invalid or missing secrets return `401 Unauthorized`

```bash
# With secret
curl -X POST https://your-app.test/autobuilder/webhook/my-hook \
  -H "Content-Type: application/json" \
  -H "X-Webhook-Secret: your-secret-here" \
  -d '{"event": "test"}'
```

The header name is configurable:
```php
// config/autobuilder.php
'security' => [
    'webhook_signature_header' => 'X-Webhook-Secret',
],
```

---

## HTTP Method Validation

Webhooks validate the incoming HTTP method against the trigger configuration:

- If the trigger is configured for `POST`, only POST requests are accepted
- If configured for `ANY`, all HTTP methods are accepted
- Mismatched methods return `405 Method Not Allowed`

```json
HTTP 405
{"error": "Method not allowed", "allowed": "POST"}
```

---

## Rate Limiting

Webhooks are rate-limited by default:

```php
// config/autobuilder.php
'rate_limiting' => [
    'enabled' => true,
    'webhooks' => [
        'max_attempts' => 60,    // per minute
        'decay_minutes' => 1,
    ],
],
```

Rate limit headers are included in responses:
- `X-RateLimit-Limit`
- `X-RateLimit-Remaining`

When exceeded, returns `429 Too Many Requests`.

---

## Debugging

### Common Issues

**"Webhook not found" (404)**
- Verify the path matches exactly (normalization handles case/slashes)
- Check the flow is **active** (`active = true`)
- Check the webhook_path column: `Flow::where('webhook_path', 'your-path')->first()`

**"Method not allowed" (405)**
- The HTTP method doesn't match the trigger configuration
- Use `ANY` to accept all methods

**"Invalid webhook signature" (401)**
- The `X-Webhook-Secret` header is missing or incorrect
- Check for extra whitespace in the secret value

### Debug Logging

When a webhook returns 404, AutoBuilder logs a debug message with both the original and normalized path. Check your logs:

```bash
tail -f storage/logs/laravel.log | grep "AutoBuilder webhook"
```

### Testing with cURL

```bash
# Simple POST
curl -X POST http://localhost/autobuilder/webhook/my-hook \
  -H "Content-Type: application/json" \
  -d '{"test": true}'

# With query parameters
curl "http://localhost/autobuilder/webhook/my-hook?page=1&limit=10"

# With secret
curl -X POST http://localhost/autobuilder/webhook/my-hook \
  -H "X-Webhook-Secret: my-secret" \
  -H "Content-Type: application/json" \
  -d '{"event": "order.created"}'
```

---

## Examples

### Stripe Webhook

```
Trigger: Webhook Received
  path: stripe/events
  method: POST
  secret: whsec_...

Condition: Field Equals
  field: body.type
  value: checkout.session.completed

Action: Create Model
  model: App\Models\Order
  data: {"stripe_id": "{{ body.data.object.id }}"}

Action: Webhook Answer
  status_code: 200
  response_body: {"received": true}
```

### GitHub Webhook

```
Trigger: Webhook Received
  path: github/push
  method: POST

Condition: Field Equals
  field: webhook.headers.x-github-event.0
  value: push

Action: Send Notification
  ...

Action: Webhook Answer
  status_code: 200
  content_type: text/plain
  response_body: OK
```

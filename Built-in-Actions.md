# Built-in Actions

Actions perform operations when executed in a flow.

![Actions Palette](images/actions-palette.png)

---

## Communication Actions

### Send Notification

Sends a Laravel notification.

| Field | Type | Description |
|-------|------|-------------|
| `notification_class` | Text | Fully qualified notification class |
| `notifiable_field` | Text | Field containing the notifiable |
| `channels` | Select (multi) | Channels: mail, database, broadcast, slack |
| `data` | Textarea | Additional JSON data |

**Example:**
```
notification_class: App\Notifications\OrderConfirmation
notifiable_field: user
channels: ["mail", "database"]
```

---

### Send Email

Sends a simple email (without a notification class).

| Field | Type | Description |
|-------|------|-------------|
| `to` | Text | Recipient email |
| `subject` | Text | Email subject |
| `body` | Textarea | Email body (HTML or plain) |
| `from` | Text | (Optional) Sender email |

---

### Send Slack Message

Sends a message to Slack.

| Field | Type | Description |
|-------|------|-------------|
| `webhook_url` | Text | Slack webhook URL |
| `message` | Textarea | Message text |
| `channel` | Text | (Optional) Channel override |
| `username` | Text | (Optional) Bot username |

---

### Send Discord Message

Sends a message to a Discord channel through a channel webhook (Channel settings → Integrations → Webhooks).

| Field | Type | Description |
|-------|------|-------------|
| `webhook_url` | Text | Discord webhook URL (`https://discord.com/api/webhooks/...`) |
| `message` | Textarea | Message content (supports templates) |
| `username` | Text | (Optional) Overrides the webhook name (default: `AutoBuilder`) |
| `avatar_url` | Text | (Optional) Overrides the webhook avatar |
| `tts` | Toggle | Send as a text-to-speech message |

**Example:**
```
webhook_url: https://discord.com/api/webhooks/123/abc
message: New order #{{ order.id }} from {{ order.customer_name }}
```

---

### Send Teams Message

Sends a message to a Microsoft Teams channel through a webhook.

| Field | Type | Description |
|-------|------|-------------|
| `webhook_url` | Text | Teams webhook URL |
| `format` | Select | `message_card` (default) or `adaptive_card` |
| `title` | Text | (Optional) Card title (supports templates) |
| `message` | Textarea | Message text (supports templates) |
| `theme_color` | Text | (Optional) Hex accent color, Message Card only (e.g. `0076D7`) |

Use **Message Card** with legacy Office 365 connector incoming webhooks, and **Adaptive Card** with webhooks created through the Teams *Workflows* app ("Post to a channel when a webhook request is received").

---

### Send Telegram Message

Sends a message to a Telegram chat, group or channel through the Bot API (`sendMessage`).

| Field | Type | Description |
|-------|------|-------------|
| `bot_token` | Text | Bot token issued by @BotFather |
| `chat_id` | Text | Chat ID or `@channelusername` (supports templates) |
| `message` | Textarea | Message text (supports templates) |
| `parse_mode` | Select | Plain text (default), `MarkdownV2` or `HTML` |
| `disable_notification` | Toggle | Send silently, without a notification sound |

**Example:**
```
chat_id: -1001234567890
parse_mode: HTML
message: <b>Payment failed</b> for order {{ order.id }}
```

> The bot must be a member of the target group or an administrator of the target channel. With `MarkdownV2`, reserved characters in the message must be escaped as required by Telegram.

All three actions log a success message, or an error containing the API response body when the request is rejected.

---

## Database Actions

### Create Model

Creates a new model record.

| Field | Type | Description |
|-------|------|-------------|
| `model_class` | ModelSelect | Model class to create |
| `attributes` | KeyValue | Attribute values |

**Output Variable:** `created_model`

---

### Update Model

Updates an existing model.

| Field | Type | Description |
|-------|------|-------------|
| `model_class` | ModelSelect | Model class |
| `model_field` | Text | Field containing the model |
| `attributes` | KeyValue | Attributes to update |

---

### Delete Model

Deletes a model record.

| Field | Type | Description |
|-------|------|-------------|
| `model_field` | Text | Field containing the model |
| `force` | Toggle | Force delete (for soft deletes) |

---

## API Actions

### Call Webhook

Makes an HTTP request to an external URL.

| Field | Type | Description |
|-------|------|-------------|
| `url` | Text | Target URL |
| `method` | Select | HTTP method (GET, POST, PUT, DELETE) |
| `headers` | KeyValue | Request headers |
| `body` | Textarea | Request body (JSON) |
| `timeout` | Number | Timeout in seconds |

**Output Variable:** `webhook_response`

---

### Webhook Answer

Sends a custom HTTP response to the incoming webhook request. Only works in flows triggered by **Webhook Received**. See [Webhooks](Webhooks) for full documentation.

| Field | Type | Description |
|-------|------|-------------|
| `status_code` | Number | HTTP status code (default: 200) |
| `content_type` | Select | JSON, Plain Text, HTML, or XML |
| `response_body` | Code | Response body (supports `{{ variables }}`) |
| `response_headers` | KeyValue | Additional response headers |

**Example:**
```
status_code: 201
content_type: application/json
response_body: {"created": true, "id": "{{ created_model.id }}"}
```

> Flows with Webhook Answer are automatically set to synchronous execution.

---

## Event Actions

### Dispatch Event

Dispatches a Laravel event.

| Field | Type | Description |
|-------|------|-------------|
| `event_class` | Text | Fully qualified event class |
| `data` | Textarea | Event constructor data (JSON) |

---

### Dispatch Job

Queues a Laravel job.

| Field | Type | Description |
|-------|------|-------------|
| `job_class` | Text | Fully qualified job class |
| `data` | Textarea | Job constructor data (JSON) |
| `queue` | Text | (Optional) Queue name |
| `delay` | Number | (Optional) Delay in seconds |

---

## Flow Control Actions

### Set Variable

Stores a value for use in later nodes.

| Field | Type | Description |
|-------|------|-------------|
| `name` | Text | Variable name |
| `value` | Text | Value (supports templates) |

**Example:**
```
name: full_name
value: {{ user.first_name }} {{ user.last_name }}
```

---

### Transform Data

Transforms data using expressions.

| Field | Type | Description |
|-------|------|-------------|
| `input_field` | Text | Source field |
| `output_name` | Text | Output variable name |
| `transformation` | Select | Transform type |

**Transformations:** `json_encode`, `json_decode`, `array_keys`, `array_values`, `count`, `sum`, `flatten`

---

### Sub Flow

Executes another flow as a sub-flow.

| Field | Type | Description |
|-------|------|-------------|
| `flow_id` | Select | Flow to execute |
| `pass_context` | Toggle | Pass current context |
| `wait` | Toggle | Wait for completion |

---

### Stop Flow

Stops flow execution immediately.

| Field | Type | Description |
|-------|------|-------------|
| `reason` | Text | (Optional) Stop reason for logs |

---

### Delay

Pauses execution for a duration.

| Field | Type | Description |
|-------|------|-------------|
| `seconds` | Number | Seconds to wait |

**Note:** For long delays, consider async flows.

---

### Wait

Waits for an external event or condition.

| Field | Type | Description |
|-------|------|-------------|
| `event` | Text | Event to wait for |
| `timeout` | Number | Max wait time (seconds) |

---

### For Each

Loops over an array and executes connected nodes.

| Field | Type | Description |
|-------|------|-------------|
| `array_field` | Text | Field containing array |
| `item_name` | Text | Variable name for each item |
| `index_name` | Text | Variable name for index |

---

## Utility Actions

### Log Message

Logs a message to the flow execution log.

| Field | Type | Description |
|-------|------|-------------|
| `level` | Select | Log level: debug, info, warning, error |
| `message` | Textarea | Message (supports templates) |

**Use Case:** Debugging, audit trails.

---

### Cache

Store or retrieve cached values.

| Field | Type | Description |
|-------|------|-------------|
| `operation` | Select | get, put, forget |
| `key` | Text | Cache key |
| `value` | Text | Value (for put) |
| `ttl` | Number | TTL in seconds (for put) |

---

### Execute Code

Runs custom PHP code (must be enabled in config).

| Field | Type | Description |
|-------|------|-------------|
| `code` | Code | PHP code to execute |

**Security:** Disabled by default. Enable with `security.allow_custom_code`.

---

## Action Outputs

Most actions have a single output handle for chaining. The action adds data to the context that downstream nodes can access.

---

## Next Steps

- [Built-in Gates](Built-in-Gates) - Combine conditions
- [Creating Actions](Creating-Actions) - Build custom actions
- [Examples](Examples) - Real-world examples

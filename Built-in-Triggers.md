# Built-in Triggers

Triggers start a flow when specific events occur.

![Triggers Palette](images/triggers-palette.png)

---

## Where Triggers Listen

The triggers of active flows are registered when the application boots, in HTTP requests and in console processes: queue workers, artisan commands and the scheduler. A `User` created by a queued job or an import command starts its "Model Created" flows too.

- Set `AUTOBUILDER_TRIGGERS_CONSOLE=false` to listen in HTTP requests only. See [Configuration - Triggers](Configuration#triggers).
- Webhook, manual and scheduled triggers do not rely on registered listeners and work the same either way.
- Queue workers and other long-running processes read the active flows once, at start. Run `php artisan queue:restart` (or restart your daemons) after a flow is activated, deactivated or edited.

---

## Database Triggers

### Model Created

Fires when a new model record is created.

| Field | Type | Description |
|-------|------|-------------|
| `model` | ModelSelect | The Eloquent model class to watch |

**Payload:**
```php
[
    'model' => [...],      // Model attributes
    'model_class' => 'App\Models\User',
    'model_id' => 1,
]
```

---

### Model Updated

Fires when an existing model is updated.

| Field | Type | Description |
|-------|------|-------------|
| `model` | ModelSelect | The Eloquent model class to watch |

**Payload:**
```php
[
    'model' => [...],
    'model_class' => 'App\Models\User',
    'model_id' => 1,
    'original' => [...],   // Original attributes
    'changes' => [...],    // Changed attributes
]
```

---

### Model Deleted

Fires when a model is deleted.

| Field | Type | Description |
|-------|------|-------------|
| `model` | ModelSelect | The Eloquent model class to watch |

**Payload:**
```php
[
    'model' => [...],
    'model_class' => 'App\Models\User',
    'model_id' => 1,
]
```

---

## Authentication Triggers

### User Login

Fires when a user logs in.

**Payload:**
```php
[
    'user' => [...],       // User attributes
    'user_id' => 1,
    'guard' => 'web',
]
```

---

### User Logout

Fires when a user logs out.

**Payload:**
```php
[
    'user' => [...],
    'user_id' => 1,
    'guard' => 'web',
]
```

---

## Event Triggers

### Event Dispatched

Fires when a specific Laravel event is dispatched.

| Field | Type | Description |
|-------|------|-------------|
| `event_class` | Text | Fully qualified event class name |

**Payload:**
```php
[
    'event' => [...],      // Event data
    'event_class' => 'App\Events\OrderPlaced',
]
```

---

### Queue Job Failed

Fires when a queued job fails.

| Field | Type | Description |
|-------|------|-------------|
| `job_class` | Text | (Optional) Filter by job class |

**Payload:**
```php
[
    'job' => 'App\Jobs\ProcessOrder',
    'exception' => 'Error message...',
    'connection' => 'redis',
    'queue' => 'default',
]
```

---

## External Triggers

### Webhook Received

Fires when an HTTP request is received at the webhook URL. See [Webhooks](Webhooks) for full documentation.

| Field | Type | Description |
|-------|------|-------------|
| `path` | Text | Unique webhook path (auto-normalized) |
| `method` | Select | HTTP method: POST, GET, PUT, PATCH, DELETE, or ANY |
| `secret` | Text | (Optional) Webhook secret for `X-Webhook-Secret` validation |

**Webhook URL:**
```
{APP_URL}/autobuilder/webhook/{path}
```

**Payload:**
```php
[
    // Namespaced (recommended)
    'webhook' => [
        'method' => 'POST',
        'path' => 'my-hook',
        'query' => [...],
        'payload' => [...],
        'headers' => [...],
        'ip' => '127.0.0.1',
        'content_type' => 'application/json',
        'user_agent' => '...',
    ],
    // Backward compatible flat keys
    'method' => 'POST',
    'path' => 'my-hook',
    'query' => [...],
    'body' => [...],
    'headers' => [...],
]
```

---

## Time Triggers

### Scheduled

Fires on a cron schedule.

| Field | Type | Description |
|-------|------|-------------|
| `schedule` | Text | Cron expression (e.g., `* * * * *`) |
| `timezone` | TimezoneSelect | Timezone for the schedule |

**Common Schedules:**

| Expression | Description |
|------------|-------------|
| `* * * * *` | Every minute |
| `0 * * * *` | Every hour |
| `0 0 * * *` | Daily at midnight |
| `0 9 * * 1-5` | Weekdays at 9 AM |
| `0 0 1 * *` | First of every month |

**Payload:**
```php
[
    'scheduled_at' => '2025-01-15T10:00:00Z',
    'timezone' => 'Europe/Brussels',
]
```

#### Server Setup Required

For scheduled flows to work, you must configure your server to run Laravel's scheduler every minute. Add this cron entry to your server:

```bash
* * * * * cd /path-to-your-project && php artisan schedule:run >> /dev/null 2>&1
```

AutoBuilder automatically registers its schedule command with Laravel's scheduler. The package runs `autobuilder:schedule-run` every minute to check which flows are due.

#### Manual Testing

You can manually run the schedule command to test your scheduled flows:

```bash
# Run all due scheduled flows
php artisan autobuilder:schedule-run

# Dry-run to see which flows would execute
php artisan autobuilder:schedule-run --dry-run
```

#### Disabling Scheduling

To disable automatic scheduling (useful in testing environments):

```php
// config/autobuilder.php
'scheduling' => [
    'enabled' => false,
],
```

Or via environment variable:

```env
AUTOBUILDER_SCHEDULING_ENABLED=false
```

---

## Manual Trigger

### Manual Trigger

For testing or manual execution only.

| Field | Type | Description |
|-------|------|-------------|
| `payload` | Code | JSON payload to use when triggered |

**Usage:** Click the "Test" button in the editor to execute.

---

## Trigger Outputs

All triggers output to a single handle that can connect to:
- Conditions (for branching logic)
- Actions (for direct execution)
- Gates (when combined with other conditions)

---

## Next Steps

- [Built-in Conditions](Built-in-Conditions) - Available condition bricks
- [Creating Triggers](Creating-Triggers) - Build custom triggers
- [Examples](Examples) - Real-world examples

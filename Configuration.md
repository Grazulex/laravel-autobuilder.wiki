# Configuration

Customize Laravel AutoBuilder to fit your needs.

---

## Publish Configuration

First, publish the configuration file:

```bash
php artisan vendor:publish --tag=autobuilder-config
```

This creates `config/autobuilder.php`.

---

## Configuration Options

### Routes

Configure how AutoBuilder routes are registered:

```php
'routes' => [
    // Enable/disable all AutoBuilder routes
    'enabled' => true,

    // URL prefix for all routes
    'prefix' => 'autobuilder',

    // Middleware applied to routes
    'middleware' => ['web', 'autobuilder.auth'],
],
```

#### Examples

```php
// Admin-only access
'middleware' => ['web', 'auth', 'admin'],

// Custom prefix
'prefix' => 'admin/automations',
```

---

### Authorization

Configure access control:

```php
'authorization' => [
    // Authorization gate name (null to disable)
    'gate' => 'access-autobuilder',

    // User IDs with full access (bypass gate)
    'super_admins' => [],
],
```

#### Super Admin Example

```php
'super_admins' => [1, 2], // User IDs 1 and 2 have full access
```

---

### Brick Discovery

Configure custom brick paths:

```php
'bricks' => [
    // Enable auto-discovery
    'discover' => true,

    // Paths to scan for custom bricks
    'paths' => [
        app_path('AutoBuilder'),
    ],

    // Namespaces for auto-discovered bricks
    'namespaces' => [
        'App\\AutoBuilder',
    ],
],
```

#### Organizing Custom Bricks

```
app/AutoBuilder/
├── Triggers/
│   └── OnPaymentReceived.php
├── Conditions/
│   └── HasActiveSubscription.php
└── Actions/
    └── SendSlackMessage.php
```

---

### Built-in Bricks

Control which built-in bricks are available:

```php
'built_in' => [
    // Enable built-in brick types
    'triggers' => true,
    'conditions' => true,
    'actions' => true,

    // Disable specific bricks by class name
    'disabled' => [
        // 'Grazulex\\AutoBuilder\\BuiltIn\\Actions\\ExecuteCode',
    ],
],
```

---

### Triggers

Configure trigger behavior:

```php
'triggers' => [
    // Enable/disable all triggers globally
    'enabled' => env('AUTOBUILDER_TRIGGERS_ENABLED', true),

    // Also register triggers in console processes
    // (queue workers, artisan commands, scheduler)
    'console' => env('AUTOBUILDER_TRIGGERS_CONSOLE', true),
],
```

The triggers of active flows (Model Created/Updated/Deleted, Login, Logout, Event Dispatched, Queue Job Failed and custom triggers) are registered when the application boots, in HTTP requests and in console processes. A model created by a queued job or an import command starts its flows just like one created in a controller.

Set `AUTOBUILDER_TRIGGERS_CONSOLE=false` to register them in HTTP requests only. Webhook, manual and scheduled flows do not depend on this option.

On a fresh install, artisan commands run before the AutoBuilder tables exist (`migrate`...). A missing flows table is ignored silently in console, so no warning is logged on every command.

> **Important:** Long-running processes such as queue workers read the active flows once, when they start. After a flow is activated, deactivated or edited, restart them so they pick up the change:
>
> ```bash
> php artisan queue:restart
> ```
>
> Do the same for Horizon (`php artisan horizon:terminate`) or any other daemon running your application.

---

### Scheduling

Configure scheduled flow execution:

```php
'scheduling' => [
    // Enable/disable scheduled flow execution
    'enabled' => env('AUTOBUILDER_SCHEDULING_ENABLED', true),
],
```

When enabled, AutoBuilder automatically registers a command with Laravel's scheduler that runs every minute to check for due scheduled flows.

**Server Requirement:** Your server must run the Laravel scheduler:

```bash
* * * * * cd /path-to-your-project && php artisan schedule:run >> /dev/null 2>&1
```

See [Built-in Triggers - Scheduled](Built-in-Triggers#scheduled) for more details.

---

### Execution

Configure flow execution behavior:

```php
'execution' => [
    // Run flows asynchronously via queue
    'async' => env('AUTOBUILDER_ASYNC', true),

    // Queue connection for async flows
    'queue' => env('AUTOBUILDER_QUEUE', 'default'),

    // Maximum execution time in seconds
    'timeout' => 300,

    // Maximum total node executions per flow run
    'max_nodes' => 100,

    // Maximum times a single node can execute (loop detection)
    'max_node_executions' => 10,

    // Retries for a failing action, after the first attempt (0 disables retries)
    'retry_attempts' => 3,

    // Delay between action retries in seconds (0 retries immediately)
    'retry_delay' => 60,
],
```

With `async` set to `false`, every flow runs synchronously in the process that fired its trigger, whatever its own Sync setting. See [Sync vs Async](Getting-Started#sync-vs-async).

When an action throws, the flow runner retries it up to `retry_attempts` times, waiting `retry_delay` seconds between attempts, before failing the flow. These values are the defaults returned by `Action::maxRetries()` and `Action::retryDelay()`. An action class can override them, and a node can override them with `retry_attempts` / `retry_delay` keys in its `config`. Actions whose `canRetry()` returns `false` are never retried. See [Creating Actions](Creating-Actions#retries).

> **Note:** The wait happens in the running process. With synchronous execution (`async` set to `false`), a failing action can block the request for `retry_attempts × retry_delay` seconds. Lower these values or keep `async` enabled. Keep the total below `timeout` for queued runs.

---

### Logging

Configure execution logging:

```php
'logging' => [
    // Enable/disable all AutoBuilder internal logging
    'activated' => env('AUTOBUILDER_LOG', true),

    // Log channel for flow execution
    'channel' => env('AUTOBUILDER_LOG_CHANNEL', 'stack'),

    // Days to keep execution logs
    'retention_days' => 30,
],
```

Set `AUTOBUILDER_LOG=false` to completely silence AutoBuilder logs — useful in high-traffic production environments where log noise is a concern.

---

### UI Settings

Configure the visual editor:

```php
'ui' => [
    // UI driver: 'inertia', 'livewire', or 'blade'
    'driver' => 'inertia',

    // Theme: 'light', 'dark', or 'auto'
    'theme' => 'light',
],
```

---

### Security

Security-related settings:

```php
'security' => [
    // Enable/disable custom code execution (CustomClosure, ExecuteCode)
    'allow_custom_code' => false,

    // Header name for webhook signature validation
    'webhook_signature_header' => 'X-Webhook-Secret',
],
```

---

### Rate Limiting

Configure rate limiting for webhooks:

```php
'rate_limiting' => [
    // Enable/disable rate limiting
    'enabled' => env('AUTOBUILDER_RATE_LIMITING', true),

    'webhooks' => [
        // Maximum requests per time window
        'max_attempts' => env('AUTOBUILDER_WEBHOOK_RATE_LIMIT', 60),

        // Time window in minutes
        'decay_minutes' => 1,
    ],
],
```

**Note:** When enabled, webhook endpoints are automatically protected with rate limiting.

---

## Environment Variables

You can use environment variables for configuration:

```env
# Triggers
AUTOBUILDER_TRIGGERS_ENABLED=true
AUTOBUILDER_TRIGGERS_CONSOLE=true

# Scheduling
AUTOBUILDER_SCHEDULING_ENABLED=true

# Execution
AUTOBUILDER_ASYNC=true
AUTOBUILDER_QUEUE=redis

# Logging
AUTOBUILDER_LOG=true
AUTOBUILDER_LOG_CHANNEL=stack

# Rate Limiting
AUTOBUILDER_RATE_LIMITING=true
AUTOBUILDER_WEBHOOK_RATE_LIMIT=60
```

---

## Authorization Gate

Define who can access AutoBuilder:

```php
// AppServiceProvider.php
use Illuminate\Support\Facades\Gate;

public function boot()
{
    Gate::define('access-autobuilder', function ($user) {
        return $user->hasRole('admin');
    });
}
```

---

## Full Configuration Example

```php
<?php

return [
    'routes' => [
        'enabled' => true,
        'prefix' => 'autobuilder',
        'middleware' => ['web', 'autobuilder.auth'],
    ],

    'authorization' => [
        'gate' => 'access-autobuilder',
        'super_admins' => [],
    ],

    'bricks' => [
        'discover' => true,
        'paths' => [
            app_path('AutoBuilder'),
        ],
        'namespaces' => [
            'App\\AutoBuilder',
        ],
    ],

    'built_in' => [
        'triggers' => true,
        'conditions' => true,
        'actions' => true,
        'disabled' => [],
    ],

    'triggers' => [
        'enabled' => env('AUTOBUILDER_TRIGGERS_ENABLED', true),
        'console' => env('AUTOBUILDER_TRIGGERS_CONSOLE', true),
    ],

    'scheduling' => [
        'enabled' => env('AUTOBUILDER_SCHEDULING_ENABLED', true),
    ],

    'execution' => [
        'async' => env('AUTOBUILDER_ASYNC', true),
        'queue' => env('AUTOBUILDER_QUEUE', 'default'),
        'timeout' => 300,
        'max_nodes' => 100,
        'max_node_executions' => 10,
        'retry_attempts' => 3,
        'retry_delay' => 60,
    ],

    'logging' => [
        'activated' => env('AUTOBUILDER_LOG', true),
        'channel' => env('AUTOBUILDER_LOG_CHANNEL', 'stack'),
        'retention_days' => 30,
    ],

    'ui' => [
        'driver' => 'inertia',
        'theme' => 'light',
    ],

    'security' => [
        'allow_custom_code' => false,
        'webhook_signature_header' => 'X-Webhook-Secret',
    ],

    'rate_limiting' => [
        'enabled' => env('AUTOBUILDER_RATE_LIMITING', true),
        'webhooks' => [
            'max_attempts' => env('AUTOBUILDER_WEBHOOK_RATE_LIMIT', 60),
            'decay_minutes' => 1,
        ],
    ],
];
```

---

## Next Steps

- [Bricks Overview](Bricks-Overview) - Understand the building blocks
- [Security](Security) - Security best practices
- [Health Endpoints](Health-Endpoints) - Monitor your installation

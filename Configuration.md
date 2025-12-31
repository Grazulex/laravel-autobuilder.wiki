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
    // URL prefix for all AutoBuilder routes
    'prefix' => 'autobuilder',

    // Middleware applied to all routes
    'middleware' => ['web', 'auth'],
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

### Custom Bricks

Register paths to your custom bricks:

```php
'bricks' => [
    // Paths to scan for custom bricks
    'paths' => [
        app_path('AutoBuilder/Bricks'),
    ],

    // Namespace for auto-discovered bricks
    'namespace' => 'App\\AutoBuilder\\Bricks',
],
```

#### Organizing Custom Bricks

```
app/AutoBuilder/Bricks/
├── Triggers/
│   └── OnPaymentReceived.php
├── Conditions/
│   └── HasActiveSubscription.php
└── Actions/
    └── SendSlackMessage.php
```

---

### Database

Configure the database connection and table names:

```php
'database' => [
    // Database connection to use
    'connection' => env('AUTOBUILDER_DB_CONNECTION', null),

    // Table name prefix
    'prefix' => 'autobuilder_',
],
```

---

### Execution

Configure flow execution behavior:

```php
'execution' => [
    // Default execution mode
    'default_sync' => false,

    // Queue connection for async flows
    'queue_connection' => env('AUTOBUILDER_QUEUE', 'default'),

    // Queue name for async flows
    'queue_name' => 'autobuilder',

    // Maximum execution time in seconds
    'timeout' => 300,

    // Maximum retry attempts for failed jobs
    'max_retries' => 3,
],
```

---

### Logging

Configure execution logging:

```php
'logging' => [
    // Enable detailed execution logging
    'enabled' => true,

    // Log level: 'debug', 'info', 'warning', 'error'
    'level' => 'info',

    // Days to keep execution logs
    'retention_days' => 30,
],
```

---

### Security

Security-related settings:

```php
'security' => [
    // Enable/disable custom code execution (CustomClosure)
    'allow_custom_code' => false,

    // Forbidden functions in custom code
    'forbidden_functions' => [
        'eval', 'exec', 'system', 'shell_exec', 'passthru',
        'proc_open', 'popen', 'curl_exec', 'file_get_contents',
    ],

    // Webhook secret header name
    'webhook_secret_header' => 'X-Webhook-Secret',
],
```

---

### UI

Configure the visual editor:

```php
'ui' => [
    // Show debug information in editor
    'debug' => env('AUTOBUILDER_DEBUG', false),

    // Maximum nodes per flow
    'max_nodes' => 100,

    // Auto-save interval in seconds (0 to disable)
    'autosave_interval' => 0,
],
```

---

## Environment Variables

You can use environment variables for sensitive settings:

```env
# Database
AUTOBUILDER_DB_CONNECTION=mysql

# Queue
AUTOBUILDER_QUEUE=redis

# Debug
AUTOBUILDER_DEBUG=false
```

---

## Authorization

### Custom Gate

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

### Per-Flow Permissions

Implement custom logic in a policy:

```php
// FlowPolicy.php
class FlowPolicy
{
    public function view(User $user, Flow $flow)
    {
        return $user->id === $flow->created_by;
    }

    public function update(User $user, Flow $flow)
    {
        return $user->id === $flow->created_by || $user->isAdmin();
    }
}
```

---

## Full Configuration Example

```php
<?php

return [
    'routes' => [
        'prefix' => 'autobuilder',
        'middleware' => ['web', 'auth'],
    ],

    'bricks' => [
        'paths' => [
            app_path('AutoBuilder/Bricks'),
        ],
        'namespace' => 'App\\AutoBuilder\\Bricks',
    ],

    'database' => [
        'connection' => null,
        'prefix' => 'autobuilder_',
    ],

    'execution' => [
        'default_sync' => false,
        'queue_connection' => 'redis',
        'queue_name' => 'autobuilder',
        'timeout' => 300,
        'max_retries' => 3,
    ],

    'logging' => [
        'enabled' => true,
        'level' => 'info',
        'retention_days' => 30,
    ],

    'security' => [
        'allow_custom_code' => false,
        'forbidden_functions' => [
            'eval', 'exec', 'system', 'shell_exec', 'passthru',
        ],
        'webhook_secret_header' => 'X-Webhook-Secret',
    ],

    'ui' => [
        'debug' => false,
        'max_nodes' => 100,
        'autosave_interval' => 0,
    ],
];
```

---

## Next Steps

- [Bricks Overview](Bricks-Overview) - Understand the building blocks
- [Creating Actions](Creating-Actions) - Build custom actions
- [Security](Security) - Security best practices

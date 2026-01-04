# Security

Best practices for securing your AutoBuilder installation.

---

## Access Control

### Route Middleware

Configure middleware in `config/autobuilder.php`:

```php
'routes' => [
    'prefix' => 'autobuilder',
    'middleware' => ['web', 'auth', 'can:access-autobuilder'],
],
```

### Authorization Gate

Define who can access AutoBuilder:

```php
// AppServiceProvider.php
use Illuminate\Support\Facades\Gate;

public function boot()
{
    Gate::define('access-autobuilder', function ($user) {
        return $user->hasRole('admin');
        // or: return $user->is_admin;
        // or: return in_array($user->email, config('autobuilder.admins'));
    });
}
```

### Per-Flow Permissions

Implement a policy for fine-grained control:

```php
// FlowPolicy.php
class FlowPolicy
{
    public function view(User $user, Flow $flow)
    {
        return $user->id === $flow->created_by
            || $user->hasRole('admin');
    }

    public function update(User $user, Flow $flow)
    {
        return $user->id === $flow->created_by
            || $user->hasRole('admin');
    }

    public function delete(User $user, Flow $flow)
    {
        return $user->hasRole('admin');
    }
}
```

Register in `AuthServiceProvider`:

```php
protected $policies = [
    \Grazulex\AutoBuilder\Models\Flow::class => \App\Policies\FlowPolicy::class,
];
```

---

## Webhook Security

### Secret Validation

Configure the secret header in `config/autobuilder.php`:

```php
'security' => [
    'webhook_secret_header' => 'X-Webhook-Secret',
],
```

When setting up webhooks, provide a secret in the trigger configuration. Incoming requests must include this secret in the specified header.

### Signature Validation

For providers that sign payloads (Stripe, GitHub, etc.), implement custom validation in your trigger:

```php
public function register(): void
{
    Route::post('webhook/stripe', function (Request $request) {
        $signature = $request->header('Stripe-Signature');
        $payload = $request->getContent();

        try {
            $event = \Stripe\Webhook::constructEvent(
                $payload,
                $signature,
                config('services.stripe.webhook_secret')
            );
        } catch (\Exception $e) {
            abort(400, 'Invalid signature');
        }

        $this->dispatch($event->toArray());
    });
}
```

---

## Code Execution Security

### Disable Custom Code

By default, custom code execution is disabled:

```php
'security' => [
    'allow_custom_code' => false,
],
```

**Only enable this if you trust all AutoBuilder users.**

### Forbidden Functions

When custom code is enabled, these functions are blocked:

```php
'security' => [
    'forbidden_functions' => [
        'eval',
        'exec',
        'system',
        'shell_exec',
        'passthru',
        'proc_open',
        'popen',
        'curl_exec',
        'file_get_contents',
        'file_put_contents',
        'fopen',
        'fwrite',
    ],
],
```

### Code Sandboxing

Custom closures run in a restricted environment:

- No access to filesystem functions
- No shell execution
- No external HTTP requests (by default)
- Limited to FlowContext operations

---

## Data Protection

### Sensitive Data in Payloads

Avoid storing sensitive data in flow payloads:

```php
// BAD - Password in payload
$this->dispatch([
    'user' => $user->toArray(), // May include password hash
]);

// GOOD - Select specific fields
$this->dispatch([
    'user' => $user->only(['id', 'name', 'email']),
]);
```

### Execution Logs

Logs are stored in `autobuilder_flow_run_logs`. Configure retention:

```php
'logging' => [
    'retention_days' => 30, // Auto-delete after 30 days
],
```

Consider masking sensitive data in logs:

```php
$context->log('info', 'User authenticated', [
    'email' => Str::mask($user->email, '*', 3),
]);
```

---

## Environment Variables

### Secret Management

Store secrets in environment variables, not flow configurations:

```php
// In .env
SLACK_WEBHOOK_URL=https://hooks.slack.com/...

// In flow configuration, reference env var
// Or use a custom brick that reads from config
```

### Database Configuration

Use a separate database connection for AutoBuilder if needed:

```php
'database' => [
    'connection' => env('AUTOBUILDER_DB_CONNECTION', null),
],
```

---

## Rate Limiting

### Built-in Webhook Rate Limiting

AutoBuilder includes built-in rate limiting for webhook endpoints. Configure in `config/autobuilder.php`:

```php
'rate_limiting' => [
    'enabled' => env('AUTOBUILDER_RATE_LIMITING', true),
    'webhooks' => [
        'max_attempts' => env('AUTOBUILDER_WEBHOOK_RATE_LIMIT', 60), // per minute
        'decay_minutes' => 1,
    ],
],
```

When enabled, all webhook endpoints are automatically protected. Requests exceeding the limit receive a `429 Too Many Requests` response.

### Environment Variables

```env
AUTOBUILDER_RATE_LIMITING=true
AUTOBUILDER_WEBHOOK_RATE_LIMIT=60
```

### Flow Execution Throttling

Use the Throttle condition for per-key rate limiting within flows:

```
[Webhook Received] → [Throttle: 10/minute per user_id] → [Action]
```

This is useful for:
- Per-user rate limiting
- Per-resource throttling
- Preventing spam from specific sources

---

## Audit Trail

### Track Changes

Listen to flow events for auditing:

```php
Event::listen(FlowCompleted::class, function ($event) {
    AuditLog::create([
        'flow_id' => $event->flow->id,
        'user_id' => auth()->id(),
        'action' => 'flow_executed',
        'payload' => $event->context->toArray(),
    ]);
});
```

### Flow Version History

Consider implementing version control for flow configurations:

```php
// Before saving a flow
$flow->versions()->create([
    'config' => $flow->getOriginal('config'),
    'user_id' => auth()->id(),
]);
```

---

## Production Checklist

- [ ] `allow_custom_code` is `false` (unless absolutely needed)
- [ ] Route middleware includes authentication
- [ ] Authorization gate is defined
- [ ] Webhook secrets are configured
- [ ] Sensitive data is excluded from payloads
- [ ] Log retention is configured
- [ ] Rate limiting is in place
- [ ] Debug mode is disabled (`AUTOBUILDER_DEBUG=false`)

---

## Security Configuration Example

```php
// config/autobuilder.php
return [
    'routes' => [
        'prefix' => 'autobuilder',
        'middleware' => ['web', 'auth', 'can:access-autobuilder'],
    ],

    'security' => [
        'allow_custom_code' => false,
        'forbidden_functions' => [
            'eval', 'exec', 'system', 'shell_exec', 'passthru',
            'proc_open', 'popen', 'curl_exec',
        ],
        'webhook_secret_header' => 'X-Webhook-Secret',
    ],

    'logging' => [
        'enabled' => true,
        'level' => 'info', // Not 'debug' in production
        'retention_days' => 30,
    ],

    'ui' => [
        'debug' => false,
    ],
];
```

---

## Next Steps

- [Configuration](Configuration) - All configuration options
- [Events](Events) - Monitor flow execution
- [Testing](Testing) - Test your security setup

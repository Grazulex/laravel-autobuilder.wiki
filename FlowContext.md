# FlowContext

The data object that travels through flow execution.

---

## Overview

`FlowContext` carries all data during flow execution:

- Initial payload from the trigger
- Variables set by actions
- Execution logs
- Gate input tracking
- Pause state

---

## Properties

| Property | Type | Description |
|----------|------|-------------|
| `flowId` | string | The flow's ULID |
| `runId` | string | Unique execution ID |
| `payload` | array | Initial trigger data |
| `variables` | array | Variables set during execution |
| `logs` | array | Execution log entries |
| `paused` | bool | Whether execution is paused |
| `pausedAt` | ?string | Node ID where paused |
| `startedAt` | CarbonInterface | Execution start time |
| `gateInputs` | array | Condition results for gates |

---

## Reading Data

### get()

Get a value using dot notation:

```php
// From payload
$userName = $context->get('user.name');

// From variables
$computedValue = $context->get('total');

// With default
$status = $context->get('order.status', 'pending');
```

Priority: Variables → Payload → Default

---

### has()

Check if a key exists:

```php
if ($context->has('discount_code')) {
    // Apply discount
}
```

---

### all()

Get the complete payload:

```php
$allData = $context->payload;
```

---

## Writing Data

### set()

Set a variable (available to downstream nodes):

```php
$context->set('full_name', $firstName . ' ' . $lastName);
$context->set('api_response', $response->json());
$context->set('processed_at', now()->toIso8601String());
```

Variables support dot notation:

```php
$context->set('result.status', 'success');
$context->set('result.data', $data);
```

---

### merge()

Merge additional data into payload:

```php
$context->merge([
    'extra_field' => 'value',
    'timestamp' => now(),
]);
```

---

## Logging

### log()

Add a log entry:

```php
$context->log('info', 'Processing started');
$context->log('warning', 'Missing optional field');
$context->log('error', 'API call failed');
```

With additional data:

```php
$context->log('info', 'User created', [
    'user_id' => $user->id,
    'email' => $user->email,
]);
```

### Shorthand Methods

```php
$context->info('Message');
$context->warning('Message');
$context->error('Message');
```

---

## Pause Control

### setPaused()

Pause execution at a specific node:

```php
$context->setPaused(true, 'action-5');
```

### isPaused()

Check if execution is paused:

```php
if ($context->isPaused()) {
    // Handle paused state
}
```

---

## Gate Inputs

Used internally by the flow runner to track condition results for gates.

### recordGateInput()

Record a condition result:

```php
$context->recordGateInput('gate-1', 'condition-1', true);
$context->recordGateInput('gate-1', 'condition-2', false);
```

### getGateInputs()

Get all inputs for a gate:

```php
$inputs = $context->getGateInputs('gate-1');
// ['condition-1' => true, 'condition-2' => false]
```

### hasAllGateInputs()

Check if all expected inputs are ready:

```php
if ($context->hasAllGateInputs('gate-1', 3)) {
    // All 3 conditions have reported
}
```

---

## Webhook Response

These methods are used by the **Webhook Answer** action to set custom HTTP responses. See [Webhooks](Webhooks).

### setWebhookResponse()

```php
$context->setWebhookResponse(201, 'application/json', '{"ok":true}', ['X-Custom' => 'value']);
```

### hasWebhookResponse()

```php
if ($context->hasWebhookResponse()) {
    $response = $context->getWebhookResponse();
    // ['status_code' => 201, 'content_type' => '...', 'body' => '...', 'headers' => [...]]
}
```

---

### Webhook Payload Keys

When a flow is triggered by a webhook, these keys are available in the payload:

| Key | Example |
|-----|---------|
| `webhook.method` | `{{ webhook.method }}` |
| `webhook.path` | `{{ webhook.path }}` |
| `webhook.payload.*` | `{{ webhook.payload.email }}` |
| `webhook.query.*` | `{{ webhook.query.page }}` |
| `webhook.ip` | `{{ webhook.ip }}` |
| `webhook.content_type` | `{{ webhook.content_type }}` |
| `webhook.user_agent` | `{{ webhook.user_agent }}` |
| `body.*` | `{{ body.email }}` (backward compat) |

---

## Serialization

### toArray()

Convert to array for storage:

```php
$data = $context->toArray();
// Store in database, cache, etc.
```

### fromArray()

Restore from array:

```php
$context = FlowContext::fromArray($data);
```

Useful for:
- Resuming paused flows
- Queue job serialization
- Debugging

---

## Usage in Bricks

### In Triggers

```php
public function register(): void
{
    Model::created(function ($model) {
        $this->dispatch([
            'model' => $model->toArray(),
            'model_id' => $model->id,
        ]);
    });
}
```

### In Conditions

```php
public function evaluate(FlowContext $context): bool
{
    $value = $context->get('order.total');
    $threshold = $this->config('threshold');

    $context->log('info', "Checking {$value} > {$threshold}");

    return $value > $threshold;
}
```

### In Actions

```php
public function handle(FlowContext $context): FlowContext
{
    $user = $context->get('user');

    // Perform action...

    $context->set('action_result', 'success');
    $context->log('info', 'Action completed');

    return $context;
}
```

### In Gates

```php
public function evaluate(array $inputs, FlowContext $context): bool
{
    $passed = count(array_filter($inputs));
    $total = count($inputs);

    $context->log('info', "{$passed}/{$total} conditions passed");

    return $passed === $total;
}
```

---

## Best Practices

1. **Use descriptive keys** - `order_total` not `val`
2. **Log important steps** - Helps debugging
3. **Set output variables** - Let downstream nodes access results
4. **Check for existence** - Use `has()` before accessing optional data
5. **Use dot notation** - Access nested data cleanly

---

## Next Steps

- [Variable Templating](Variable-Templating) - Use context data in fields
- [Creating Actions](Creating-Actions) - Work with context in actions
- [Testing](Testing) - Test flows with mock context

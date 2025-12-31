# Events

Laravel AutoBuilder dispatches events during flow execution.

---

## Available Events

| Event | When Dispatched |
|-------|-----------------|
| `FlowStarted` | Flow execution begins |
| `FlowCompleted` | Flow execution finishes |
| `FlowFailed` | Flow execution fails |
| `FlowPaused` | Flow execution is paused |
| `FlowResumed` | Paused flow resumes |
| `BrickExecuted` | A brick finishes execution |

---

## FlowStarted

Dispatched when a flow begins execution.

```php
use Grazulex\AutoBuilder\Events\FlowStarted;

Event::listen(FlowStarted::class, function (FlowStarted $event) {
    Log::info('Flow started', [
        'flow_id' => $event->flow->id,
        'flow_name' => $event->flow->name,
        'run_id' => $event->context->runId,
        'payload' => $event->context->payload,
    ]);
});
```

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `flow` | Flow | The flow model |
| `context` | FlowContext | Execution context |

---

## FlowCompleted

Dispatched when a flow finishes successfully.

```php
use Grazulex\AutoBuilder\Events\FlowCompleted;

Event::listen(FlowCompleted::class, function (FlowCompleted $event) {
    Log::info('Flow completed', [
        'flow_id' => $event->flow->id,
        'run_id' => $event->context->runId,
        'duration_ms' => $event->durationMs,
        'variables' => $event->context->variables,
    ]);
});
```

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `flow` | Flow | The flow model |
| `context` | FlowContext | Final execution context |
| `durationMs` | int | Execution duration in milliseconds |

---

## FlowFailed

Dispatched when a flow fails with an exception.

```php
use Grazulex\AutoBuilder\Events\FlowFailed;

Event::listen(FlowFailed::class, function (FlowFailed $event) {
    Log::error('Flow failed', [
        'flow_id' => $event->flow->id,
        'run_id' => $event->context->runId,
        'error' => $event->exception->getMessage(),
        'node_id' => $event->nodeId,
    ]);

    // Send alert
    Notification::send($admins, new FlowFailedNotification($event));
});
```

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `flow` | Flow | The flow model |
| `context` | FlowContext | Execution context at failure |
| `exception` | Throwable | The exception that was thrown |
| `nodeId` | ?string | Node where failure occurred |

---

## FlowPaused

Dispatched when a flow is paused (e.g., by Wait action).

```php
use Grazulex\AutoBuilder\Events\FlowPaused;

Event::listen(FlowPaused::class, function (FlowPaused $event) {
    Log::info('Flow paused', [
        'flow_id' => $event->flow->id,
        'run_id' => $event->context->runId,
        'paused_at' => $event->nodeId,
    ]);
});
```

---

## FlowResumed

Dispatched when a paused flow resumes execution.

```php
use Grazulex\AutoBuilder\Events\FlowResumed;

Event::listen(FlowResumed::class, function (FlowResumed $event) {
    Log::info('Flow resumed', [
        'flow_id' => $event->flow->id,
        'run_id' => $event->context->runId,
    ]);
});
```

---

## BrickExecuted

Dispatched after each brick finishes execution.

```php
use Grazulex\AutoBuilder\Events\BrickExecuted;

Event::listen(BrickExecuted::class, function (BrickExecuted $event) {
    Log::debug('Brick executed', [
        'flow_id' => $event->flow->id,
        'node_id' => $event->nodeId,
        'brick_class' => $event->brickClass,
        'duration_ms' => $event->durationMs,
        'result' => $event->result, // For conditions: true/false
    ]);
});
```

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `flow` | Flow | The flow model |
| `context` | FlowContext | Current execution context |
| `nodeId` | string | The node ID |
| `brickClass` | string | Brick class name |
| `durationMs` | int | Brick execution time |
| `result` | mixed | Result (boolean for conditions) |

---

## Registering Listeners

### In EventServiceProvider

```php
protected $listen = [
    \Grazulex\AutoBuilder\Events\FlowStarted::class => [
        \App\Listeners\LogFlowStart::class,
    ],
    \Grazulex\AutoBuilder\Events\FlowCompleted::class => [
        \App\Listeners\LogFlowComplete::class,
        \App\Listeners\UpdateStatistics::class,
    ],
    \Grazulex\AutoBuilder\Events\FlowFailed::class => [
        \App\Listeners\AlertOnFlowFailure::class,
    ],
];
```

### Inline Listeners

```php
// In a service provider
Event::listen(FlowFailed::class, function ($event) {
    // Handle failure
});
```

---

## Use Cases

### Monitoring & Logging

```php
Event::listen(FlowCompleted::class, function ($event) {
    Metrics::timing('autobuilder.flow.duration', $event->durationMs, [
        'flow' => $event->flow->name,
    ]);
});
```

### Alerting

```php
Event::listen(FlowFailed::class, function ($event) {
    if ($event->flow->is_critical) {
        PagerDuty::alert("Critical flow failed: {$event->flow->name}");
    }
});
```

### Auditing

```php
Event::listen(BrickExecuted::class, function ($event) {
    AuditLog::create([
        'flow_id' => $event->flow->id,
        'node_id' => $event->nodeId,
        'brick' => $event->brickClass,
        'executed_at' => now(),
    ]);
});
```

### Statistics

```php
Event::listen(FlowCompleted::class, function ($event) {
    $event->flow->increment('run_count');
    $event->flow->update([
        'last_run_at' => now(),
        'avg_duration' => DB::raw("(avg_duration + {$event->durationMs}) / 2"),
    ]);
});
```

---

## Queueing Listeners

For heavy operations, queue your listeners:

```php
class AlertOnFlowFailure implements ShouldQueue
{
    public function handle(FlowFailed $event)
    {
        // This runs in the background
        Mail::to('admin@example.com')->send(
            new FlowFailedMail($event->flow, $event->exception)
        );
    }
}
```

---

## Next Steps

- [Testing](Testing) - Test event listeners
- [Security](Security) - Secure your flows
- [Examples](Examples) - Real-world examples

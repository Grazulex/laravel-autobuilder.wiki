# Creating Actions

Build custom actions to perform any operation.

---

## Action Structure

An action extends the `Action` abstract class. The example below is a minimal Discord action; a complete version ships as the built-in [Send Discord Message](Built-in-Actions#send-discord-message) action.

```php
<?php

namespace App\AutoBuilder\Bricks\Actions;

use Grazulex\AutoBuilder\Bricks\Action;
use Grazulex\AutoBuilder\Fields\Select;
use Grazulex\AutoBuilder\Fields\Text;
use Grazulex\AutoBuilder\Fields\Textarea;
use Grazulex\AutoBuilder\Flow\FlowContext;
use Illuminate\Support\Facades\Http;

class PostToDiscord extends Action
{
    public function name(): string
    {
        return 'Post to Discord';
    }

    public function description(): string
    {
        return 'Sends a message to a Discord channel via webhook.';
    }

    public function icon(): string
    {
        return 'message-circle';
    }

    public function category(): string
    {
        return 'Communication';
    }

    public function fields(): array
    {
        return [
            Text::make('webhook_url')
                ->label('Webhook URL')
                ->description('Discord webhook URL')
                ->placeholder('https://discord.com/api/webhooks/...')
                ->required(),

            Textarea::make('message')
                ->label('Message')
                ->description('Message content (supports variables)')
                ->supportsVariables()
                ->required(),

            Text::make('username')
                ->label('Bot Username')
                ->description('Override the webhook username')
                ->placeholder('AutoBuilder Bot'),
        ];
    }

    public function handle(FlowContext $context): FlowContext
    {
        $webhookUrl = $this->config('webhook_url');
        $message = $this->resolveValue($this->config('message'), $context);
        $username = $this->config('username');

        $payload = [
            'content' => $message,
        ];

        if ($username) {
            $payload['username'] = $username;
        }

        try {
            $response = Http::post($webhookUrl, $payload);

            $context->log('info', 'Discord message sent successfully');
            $context->set('discord_response', [
                'status' => $response->status(),
                'success' => $response->successful(),
            ]);

        } catch (\Exception $e) {
            $context->log('error', 'Discord send failed: ' . $e->getMessage());
        }

        return $context;
    }

    public function rollback(FlowContext $context): void
    {
        // Optional: Implement rollback logic
        // e.g., delete the message if possible
    }
}
```

---

## Required Methods

### name()

Display name shown in the palette and on nodes.

```php
public function name(): string
{
    return 'Post to Discord';
}
```

---

### description()

Help text explaining what the action does.

```php
public function description(): string
{
    return 'Sends a message to a Discord channel.';
}
```

---

### icon()

Lucide icon name for visual identification.

```php
public function icon(): string
{
    return 'message-circle';
}
```

---

### fields()

Configuration fields for the action.

```php
public function fields(): array
{
    return [
        Text::make('webhook_url')
            ->label('Webhook URL')
            ->required(),
    ];
}
```

---

### handle()

The core logic that performs the action.

```php
public function handle(FlowContext $context): FlowContext
{
    // 1. Get configuration
    $url = $this->config('webhook_url');

    // 2. Resolve variable templates
    $message = $this->resolveValue($this->config('message'), $context);

    // 3. Perform the action
    Http::post($url, ['content' => $message]);

    // 4. Log and set output variables
    $context->log('info', 'Message sent');
    $context->set('result', 'success');

    // 5. Return the context
    return $context;
}
```

**Important:** Always return the `$context` object.

---

## Optional Methods

### category()

Group the action in the palette.

```php
public function category(): string
{
    return 'Communication';
}
```

---

### rollback()

Implement undo logic for failed flows.

```php
public function rollback(FlowContext $context): void
{
    // Undo the action if possible
    $recordId = $context->get('created_record_id');
    if ($recordId) {
        Model::destroy($recordId);
    }
}
```

---

## Working with FlowContext

### Reading Values

```php
// Get payload/variable values
$user = $context->get('user');
$orderId = $context->get('order.id');
```

### Setting Output Values

```php
// Make data available to downstream nodes
$context->set('api_response', $response);
$context->set('created_id', $model->id);
```

### Logging

```php
$context->log('info', 'Action completed');
$context->log('warning', 'Partial success');
$context->log('error', 'Action failed');
```

### Resolving Templates

```php
// Convert {{ user.name }} to actual value
$message = $this->resolveValue($this->config('message'), $context);
```

---

## Registering Custom Actions

Add to `config/autobuilder.php`:

```php
'bricks' => [
    'paths' => [
        app_path('AutoBuilder/Bricks'),
    ],
],
```

---

## Examples

### Database Operation

```php
public function handle(FlowContext $context): FlowContext
{
    $data = $this->resolveKeyValue($this->config('attributes'), $context);

    $model = Model::create($data);

    $context->set('created_model', $model->toArray());
    $context->log('info', "Created model #{$model->id}");

    return $context;
}
```

### External API Call

```php
public function handle(FlowContext $context): FlowContext
{
    $url = $this->config('url');
    $headers = $this->resolveKeyValue($this->config('headers', []), $context);
    $body = $this->resolveValue($this->config('body'), $context);

    $response = Http::withHeaders($headers)
        ->post($url, json_decode($body, true));

    $context->set('api_response', $response->json());
    $context->set('api_status', $response->status());

    return $context;
}
```

### File Operation

```php
public function handle(FlowContext $context): FlowContext
{
    $content = $this->resolveValue($this->config('content'), $context);
    $path = $this->resolveValue($this->config('path'), $context);

    Storage::put($path, $content);

    $context->log('info', "File written to {$path}");

    return $context;
}
```

---

## Error Handling

```php
public function handle(FlowContext $context): FlowContext
{
    try {
        // Action logic
        $this->performAction($context);

    } catch (ValidationException $e) {
        $context->log('error', 'Validation failed: ' . $e->getMessage());
        $context->set('action_error', $e->getMessage());

    } catch (\Exception $e) {
        $context->log('error', 'Action failed: ' . $e->getMessage());
        throw $e; // Re-throw to stop flow
    }

    return $context;
}
```

---

## Retries

When `handle()` throws, the flow runner retries the action before failing the flow. Only the action itself is retried; a failure in a downstream node never re-runs it.

| Setting | Source (highest priority first) |
|---------|---------------------------------|
| Number of retries | node config `retry_attempts` → `maxRetries()` → `autobuilder.execution.retry_attempts` |
| Delay between retries (seconds) | node config `retry_delay` → `retryDelay()` → `autobuilder.execution.retry_delay` |

`retry_attempts` is the number of retries after the first failure: with `3`, the action runs at most 4 times. A delay of `0` retries immediately. Every retry adds a `warning` entry to the flow logs. Failed attempts that are retried do not dispatch `BrickFailed`: the event is dispatched for the action only once, after the last attempt fails.

### Per-action settings

Override the methods to give an action class its own policy:

```php
public function maxRetries(): int
{
    return 5;
}

public function retryDelay(): int
{
    return 10; // seconds
}
```

Return `false` from `canRetry()` for actions that must never run twice, such as non-idempotent side effects. Node configuration cannot re-enable retries for such actions.

```php
public function canRetry(): bool
{
    return false;
}
```

### Per-node settings

Add `retry_attempts` and/or `retry_delay` to a node's `config` to override the action and global values for that node only:

```php
[
    'id' => 'notify-api',
    'type' => 'action',
    'brick' => CallWebhook::class,
    'config' => [
        'url' => 'https://api.example.com/notify',
        'retry_attempts' => 2,
        'retry_delay' => 5,
    ],
]
```

Set `retry_attempts` to `0` to disable retries for a node.

> **Note:** The runner waits between retries in the current process. In synchronous runs this blocks the request, so keep delays short or run flows asynchronously. Context changes made by a failed attempt are not rolled back before the next attempt.

---

## Best Practices

1. **Always return context** - Don't forget `return $context`
2. **Use templates** - Support `{{ }}` in text fields
3. **Set output variables** - Let downstream nodes access results
4. **Log everything** - Help with debugging
5. **Handle errors** - Log errors, optionally re-throw
6. **Implement rollback** - For reversible actions

---

## Next Steps

- [Creating Gates](Creating-Gates) - Build custom gates
- [Field Types](Field-Types) - Available field types
- [FlowContext](FlowContext) - Context object reference

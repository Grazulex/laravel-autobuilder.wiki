# Creating Triggers

Build custom triggers to start flows from any event.

---

## Trigger Structure

A trigger extends the `Trigger` abstract class:

```php
<?php

namespace App\AutoBuilder\Bricks\Triggers;

use Grazulex\AutoBuilder\Bricks\Trigger;
use Grazulex\AutoBuilder\Fields\Text;

class OnPaymentReceived extends Trigger
{
    public function name(): string
    {
        return 'Payment Received';
    }

    public function description(): string
    {
        return 'Triggers when a payment is successfully processed.';
    }

    public function icon(): string
    {
        return 'credit-card';
    }

    public function category(): string
    {
        return 'Payments';
    }

    public function fields(): array
    {
        return [
            Text::make('provider')
                ->label('Payment Provider')
                ->description('Filter by provider (optional)')
                ->placeholder('stripe'),
        ];
    }

    public function register(): void
    {
        // Register your event listener
        \App\Events\PaymentReceived::class::listen(function ($event) {
            $provider = $this->config('provider');

            // Filter by provider if configured
            if ($provider && $event->provider !== $provider) {
                return;
            }

            $this->dispatch([
                'payment' => $event->payment->toArray(),
                'amount' => $event->payment->amount,
                'currency' => $event->payment->currency,
                'provider' => $event->provider,
            ]);
        });
    }

    public function samplePayload(): array
    {
        return [
            'payment' => ['id' => 'pay_123', 'status' => 'succeeded'],
            'amount' => 9999,
            'currency' => 'EUR',
            'provider' => 'stripe',
        ];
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
    return 'Payment Received';
}
```

---

### description()

Help text explaining what the trigger does.

```php
public function description(): string
{
    return 'Triggers when a payment is successfully processed.';
}
```

---

### icon()

Lucide icon name for visual identification.

```php
public function icon(): string
{
    return 'credit-card';
}
```

Browse icons at [lucide.dev](https://lucide.dev/icons)

---

### fields()

Configuration fields displayed in the properties panel.

```php
public function fields(): array
{
    return [
        Text::make('provider')
            ->label('Payment Provider')
            ->required(),
    ];
}
```

See [Field Types](Field-Types) for all available fields.

---

### register()

Register event listeners or observers. Called when the flow is activated.

```php
public function register(): void
{
    // Listen to Laravel events
    Event::listen(PaymentReceived::class, function ($event) {
        $this->dispatch($event->toArray());
    });
}
```

---

### dispatch()

Call `$this->dispatch($payload)` to trigger the flow with data.

```php
$this->dispatch([
    'key' => 'value',
    'nested' => ['data' => 'here'],
]);
```

Always go through `dispatch()` from your callbacks: it does nothing once the trigger is unregistered (see [unregister()](#unregister)).

---

## Optional Methods

### unregister()

Called when the flow is deactivated, deleted, or edited (an edited active flow is unregistered, then registered again with its new configuration).

Laravel cannot detach a single model or event callback, so the callbacks added by `register()` stay attached until the process ends. The base `unregister()` switches the trigger off instead: from then on, `dispatch()` does nothing, so an old callback no longer runs the flow. This matters in long-lived processes (Octane, queue workers) where an active flow can be edited many times.

Override it only to release extra resources, and call the parent:

```php
public function unregister(): void
{
    parent::unregister();

    // Release anything register() opened
}
```

`isUnregistered()` tells whether the trigger was switched off. The trigger manager switches the trigger off even when an override forgets to call `parent::unregister()`.

---

### category()

Group the trigger in the palette (default: 'General').

```php
public function category(): string
{
    return 'Payments';
}
```

---

### samplePayload()

Provide sample data for the Test mode.

```php
public function samplePayload(): array
{
    return [
        'payment' => ['id' => 'pay_123'],
        'amount' => 9999,
    ];
}
```

---

## Registering Custom Triggers

### Option 1: Configuration File

Add the path to `config/autobuilder.php`:

```php
'bricks' => [
    'paths' => [
        app_path('AutoBuilder/Bricks'),
    ],
    'namespace' => 'App\\AutoBuilder\\Bricks',
],
```

---

### Option 2: Manual Registration

Register in a service provider:

```php
use Grazulex\AutoBuilder\Registry\BrickRegistry;

public function boot(BrickRegistry $registry)
{
    $registry->register(OnPaymentReceived::class);
}
```

---

## Examples

### Listening to Laravel Events

```php
public function register(): void
{
    Event::listen(OrderShipped::class, function ($event) {
        $this->dispatch([
            'order' => $event->order->toArray(),
            'tracking_number' => $event->trackingNumber,
        ]);
    });
}
```

### Listening to Model Events

```php
public function register(): void
{
    $modelClass = $this->config('model');

    $modelClass::observe(new class($this) {
        public function created($model) {
            $this->trigger->dispatch(['model' => $model->toArray()]);
        }
    });
}
```

### External Webhook (Custom Implementation)

```php
public function register(): void
{
    // Register a route for this trigger
    Route::post('webhooks/custom/' . $this->flowId, function (Request $request) {
        $this->dispatch($request->all());
    });
}
```

---

## Best Practices

1. **Filter early** - Check config in `register()` before dispatching
2. **Include context** - Pass all relevant data in the payload
3. **Use sample payloads** - Make testing easier with realistic data
4. **Document fields** - Use descriptions to help users configure
5. **Handle errors** - Wrap dispatch in try-catch if needed

---

## Next Steps

- [Field Types](Field-Types) - Available configuration fields
- [Creating Conditions](Creating-Conditions) - Build custom conditions
- [Creating Actions](Creating-Actions) - Build custom actions

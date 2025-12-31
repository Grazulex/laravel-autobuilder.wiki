# Creating Conditions

Build custom conditions for complex flow logic.

---

## Condition Structure

A condition extends the `Condition` abstract class:

```php
<?php

namespace App\AutoBuilder\Bricks\Conditions;

use Grazulex\AutoBuilder\Bricks\Condition;
use Grazulex\AutoBuilder\Fields\Number;
use Grazulex\AutoBuilder\Fields\Text;
use Grazulex\AutoBuilder\Flow\FlowContext;

class OrderTotalExceeds extends Condition
{
    public function name(): string
    {
        return 'Order Total Exceeds';
    }

    public function description(): string
    {
        return 'Checks if the order total exceeds a threshold.';
    }

    public function icon(): string
    {
        return 'dollar-sign';
    }

    public function category(): string
    {
        return 'Orders';
    }

    public function fields(): array
    {
        return [
            Text::make('order_field')
                ->label('Order Field')
                ->description('Field containing the order')
                ->default('order')
                ->supportsVariables(),

            Number::make('threshold')
                ->label('Threshold')
                ->description('Minimum order total')
                ->required(),
        ];
    }

    public function evaluate(FlowContext $context): bool
    {
        $orderField = $this->config('order_field', 'order');
        $threshold = (float) $this->config('threshold', 0);

        $order = $context->get($orderField);

        if (!$order) {
            $context->log('warning', 'OrderTotalExceeds: Order not found');
            return false;
        }

        $total = data_get($order, 'total', 0);

        $context->log('info', "Order total: {$total}, threshold: {$threshold}");

        return $total > $threshold;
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
    return 'Order Total Exceeds';
}
```

---

### description()

Help text explaining what the condition checks.

```php
public function description(): string
{
    return 'Checks if the order total exceeds a threshold.';
}
```

---

### icon()

Lucide icon name for visual identification.

```php
public function icon(): string
{
    return 'dollar-sign';
}
```

---

### fields()

Configuration fields for the condition.

```php
public function fields(): array
{
    return [
        Number::make('threshold')
            ->label('Threshold')
            ->required(),
    ];
}
```

---

### evaluate()

The core logic that returns `true` or `false`.

```php
public function evaluate(FlowContext $context): bool
{
    // Access configuration
    $threshold = $this->config('threshold');

    // Access payload/variables
    $value = $context->get('order.total');

    // Log for debugging
    $context->log('info', "Checking: {$value} > {$threshold}");

    // Return boolean result
    return $value > $threshold;
}
```

---

## Working with FlowContext

### Reading Values

```php
// Get from payload or variables
$value = $context->get('user.email');

// With default
$status = $context->get('order.status', 'pending');

// Check existence
if ($context->has('discount_code')) {
    // ...
}
```

### Using Templates

Resolve values that may contain `{{ }}` syntax:

```php
$field = $this->resolveValue($this->config('field'), $context);
```

### Logging

```php
$context->log('info', 'Condition passed');
$context->log('warning', 'Missing field');
$context->log('error', 'Invalid configuration');
```

---

## Optional Methods

### category()

Group the condition in the palette.

```php
public function category(): string
{
    return 'Orders';
}
```

---

## Registering Custom Conditions

Add to `config/autobuilder.php`:

```php
'bricks' => [
    'paths' => [
        app_path('AutoBuilder/Bricks'),
    ],
],
```

Or manually:

```php
use Grazulex\AutoBuilder\Registry\BrickRegistry;

$registry->register(OrderTotalExceeds::class);
```

---

## Examples

### Database Check

```php
public function evaluate(FlowContext $context): bool
{
    $userId = $context->get('user.id');
    $role = $this->config('role');

    return DB::table('role_user')
        ->where('user_id', $userId)
        ->where('role_id', $role)
        ->exists();
}
```

### External API Check

```php
public function evaluate(FlowContext $context): bool
{
    $email = $context->get('user.email');

    $response = Http::get('https://api.example.com/verify', [
        'email' => $email,
    ]);

    return $response->json('verified', false);
}
```

### Complex Logic

```php
public function evaluate(FlowContext $context): bool
{
    $user = $context->get('user');
    $order = $context->get('order');

    // Multiple checks
    $isVerified = $user['email_verified_at'] !== null;
    $isHighValue = $order['total'] > 1000;
    $isNewCustomer = $user['orders_count'] < 3;

    // Custom logic
    return $isVerified && ($isHighValue || $isNewCustomer);
}
```

---

## Best Practices

1. **Return boolean** - Always return `true` or `false`, never null
2. **Handle missing data** - Check if required fields exist
3. **Log decisions** - Help with debugging flow execution
4. **Keep it simple** - One condition = one check
5. **Use templates** - Support `{{ }}` in field values

---

## Next Steps

- [Creating Actions](Creating-Actions) - Build custom actions
- [Creating Gates](Creating-Gates) - Build custom gates
- [Field Types](Field-Types) - Available field types

# Creating Gates

Build custom gates for advanced logic combinations.

---

## Gate Structure

A gate extends the `Gate` abstract class:

```php
<?php

namespace App\AutoBuilder\Bricks\Gates;

use Grazulex\AutoBuilder\Bricks\Gate;
use Grazulex\AutoBuilder\Fields\Number;
use Grazulex\AutoBuilder\Fields\Select;
use Grazulex\AutoBuilder\Flow\FlowContext;

class WeightedGate extends Gate
{
    public function name(): string
    {
        return 'Weighted Gate';
    }

    public function description(): string
    {
        return 'Passes if the weighted sum of inputs exceeds a threshold.';
    }

    public function icon(): string
    {
        return 'scale';
    }

    public function category(): string
    {
        return 'Logic';
    }

    public function fields(): array
    {
        return [
            Number::make('threshold')
                ->label('Threshold')
                ->description('Minimum weighted score to pass')
                ->default(50)
                ->required(),

            Select::make('weight_mode')
                ->label('Weight Mode')
                ->options([
                    'equal' => 'Equal weights',
                    'priority' => 'Priority-based (first = highest)',
                ])
                ->default('equal'),
        ];
    }

    public function evaluate(array $inputs, FlowContext $context): bool
    {
        if (empty($inputs)) {
            $context->log('warning', 'WeightedGate: No inputs received');
            return false;
        }

        $threshold = (float) $this->config('threshold', 50);
        $weightMode = $this->config('weight_mode', 'equal');

        $totalWeight = 0;
        $earnedWeight = 0;
        $index = 0;

        foreach ($inputs as $sourceId => $result) {
            $weight = $weightMode === 'priority'
                ? count($inputs) - $index
                : 1;

            $totalWeight += $weight;

            if ($result === true) {
                $earnedWeight += $weight;
            }

            $index++;
        }

        $percentage = ($earnedWeight / $totalWeight) * 100;
        $passed = $percentage >= $threshold;

        $context->log('info', sprintf(
            'WeightedGate: %.1f%% (threshold: %.1f%%) - %s',
            $percentage,
            $threshold,
            $passed ? 'PASS' : 'FAIL'
        ));

        return $passed;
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
    return 'Weighted Gate';
}
```

---

### description()

Help text explaining the gate's logic.

```php
public function description(): string
{
    return 'Passes if weighted sum exceeds threshold.';
}
```

---

### icon()

Lucide icon name for visual identification.

```php
public function icon(): string
{
    return 'scale';
}
```

---

### fields()

Configuration fields for the gate.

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

The core logic that evaluates all inputs.

```php
public function evaluate(array $inputs, FlowContext $context): bool
{
    // $inputs = ['source-node-id' => true/false, ...]

    foreach ($inputs as $sourceId => $result) {
        // Process each input
    }

    return $combinedResult;
}
```

**Parameters:**
- `$inputs` - Associative array: source node ID → boolean result
- `$context` - Flow context for logging and data access

**Returns:** `true` (Pass) or `false` (Fail)

---

## How Gates Receive Inputs

1. Conditions connect their True/False outputs to the gate
2. The flow runner collects results as conditions execute
3. When ALL inputs are ready, `evaluate()` is called
4. The gate outputs to Pass or Fail branches

```
[Condition A] ──True──┐
                      │
[Condition B] ──True──┼──► [Gate] ──Pass──► [Action]
                      │           └──Fail──► [Other]
[Condition C] ──False─┘
```

In this example, `$inputs` would be:
```php
[
    'condition-a' => true,
    'condition-b' => true,
    'condition-c' => false,
]
```

---

## Optional Methods

### category()

Group the gate in the palette.

```php
public function category(): string
{
    return 'Logic';
}
```

---

## Examples

### Majority Gate

```php
public function evaluate(array $inputs, FlowContext $context): bool
{
    $trueCount = count(array_filter($inputs));
    $total = count($inputs);

    return $trueCount > ($total / 2);
}
```

### Exact Count Gate

```php
public function evaluate(array $inputs, FlowContext $context): bool
{
    $required = $this->config('exact_count');
    $trueCount = count(array_filter($inputs));

    return $trueCount === $required;
}
```

### XOR Gate (Exactly One)

```php
public function evaluate(array $inputs, FlowContext $context): bool
{
    $trueCount = count(array_filter($inputs));

    return $trueCount === 1;
}
```

### Consensus Gate (All Same)

```php
public function evaluate(array $inputs, FlowContext $context): bool
{
    $values = array_values($inputs);

    // All true or all false
    return count(array_unique($values)) === 1;
}
```

---

## Registering Custom Gates

Add to `config/autobuilder.php`:

```php
'bricks' => [
    'paths' => [
        app_path('AutoBuilder/Bricks'),
    ],
],
```

---

## Best Practices

1. **Handle empty inputs** - Check for empty `$inputs` array
2. **Log decisions** - Help debug complex gate logic
3. **Document behavior** - Clear description of pass/fail criteria
4. **Keep it deterministic** - Same inputs = same output

---

## Built-in Gates Reference

| Gate | Passes When |
|------|-------------|
| AND Gate | ALL inputs are true |
| OR Gate | AT LEAST ONE input is true |
| AtLeast Gate | N inputs are true (configurable) |

---

## Next Steps

- [Built-in Gates](Built-in-Gates) - Available gate bricks
- [Field Types](Field-Types) - Available field types
- [Examples](Examples) - Real-world examples

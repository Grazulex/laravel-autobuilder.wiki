# Field Types

Configure bricks with various field types.

---

## Overview

Fields define the configuration UI for bricks. Each field type provides appropriate input controls in the properties panel.

---

## Text

Single-line text input.

```php
use Grazulex\AutoBuilder\Fields\Text;

Text::make('email')
    ->label('Email Address')
    ->description('Recipient email')
    ->placeholder('user@example.com')
    ->default('admin@example.com')
    ->required()
    ->supportsVariables();
```

| Method | Description |
|--------|-------------|
| `label()` | Display label |
| `description()` | Help text |
| `placeholder()` | Placeholder text |
| `default()` | Default value |
| `required()` | Mark as required |
| `supportsVariables()` | Allow `{{ }}` syntax |

---

## Textarea

Multi-line text input.

```php
use Grazulex\AutoBuilder\Fields\Textarea;

Textarea::make('message')
    ->label('Message Body')
    ->description('Email content')
    ->placeholder('Hello {{ user.name }}...')
    ->supportsVariables();
```

---

## Select

Dropdown selection.

```php
use Grazulex\AutoBuilder\Fields\Select;

Select::make('operator')
    ->label('Operator')
    ->options([
        '==' => 'Equals',
        '!=' => 'Not Equals',
        '>' => 'Greater Than',
        '<' => 'Less Than',
    ])
    ->default('==')
    ->required();
```

### Multiple Selection

```php
Select::make('channels')
    ->label('Notification Channels')
    ->options([
        'mail' => 'Email',
        'database' => 'Database',
        'slack' => 'Slack',
    ])
    ->multiple()
    ->default(['mail']);
```

---

## Toggle

Boolean switch.

```php
use Grazulex\AutoBuilder\Fields\Toggle;

Toggle::make('force_delete')
    ->label('Force Delete')
    ->description('Bypass soft delete')
    ->default(false);
```

---

## Number

Numeric input.

```php
use Grazulex\AutoBuilder\Fields\Number;

Number::make('threshold')
    ->label('Threshold')
    ->description('Minimum value')
    ->default(0)
    ->min(0)
    ->max(100)
    ->step(1);
```

| Method | Description |
|--------|-------------|
| `min()` | Minimum value |
| `max()` | Maximum value |
| `step()` | Increment step |

---

## Code

Code editor with syntax highlighting.

```php
use Grazulex\AutoBuilder\Fields\Code;

Code::make('custom_code')
    ->label('Custom PHP Code')
    ->description('Return a boolean value')
    ->language('php')
    ->default('return true;');
```

| Method | Description |
|--------|-------------|
| `language()` | Syntax highlighting: `php`, `json`, `javascript` |

---

## KeyValue

Key-value pair editor with dynamic add/remove UI.

```php
use Grazulex\AutoBuilder\Fields\KeyValue;

KeyValue::make('headers')
    ->label('HTTP Headers')
    ->description('Request headers')
    ->keyLabel('Header Name')
    ->valueLabel('Header Value')
    ->maxPairs(10)
    ->default([
        'Content-Type' => 'application/json',
    ]);
```

| Method | Description |
|--------|-------------|
| `keyLabel()` | Label for the key input (default: "Key") |
| `valueLabel()` | Label for the value input (default: "Value") |
| `maxPairs()` | Maximum number of key-value pairs allowed |

### UI Features

In the properties panel, KeyValue fields render as:
- Side-by-side **Key** and **Value** input fields for each pair
- **"+ Add pair"** button to add new rows
- **Remove** button (X) on each row to delete a pair

Data is stored as a JSON object (e.g., `{"Content-Type": "application/json"}`).

Useful for:
- HTTP headers
- Model attributes
- Custom data mapping
- Switch Case conditions

---

## ModelSelect

Eloquent model class selector.

```php
use Grazulex\AutoBuilder\Fields\ModelSelect;

ModelSelect::make('model')
    ->label('Model')
    ->description('Select the model to watch')
    ->required();
```

Automatically discovers models in `app/Models`.

---

## TimezoneSelect

Timezone selector.

```php
use Grazulex\AutoBuilder\Fields\TimezoneSelect;

TimezoneSelect::make('timezone')
    ->label('Timezone')
    ->default('UTC');
```

Lists all PHP timezones.

---

## LogChannelSelect

Laravel log channel selector.

```php
use Grazulex\AutoBuilder\Fields\LogChannelSelect;

LogChannelSelect::make('channel')
    ->label('Log Channel')
    ->default('stack');
```

Lists channels from `config/logging.php`.

---

## Common Methods

All field types support these methods:

| Method | Description |
|--------|-------------|
| `make($name)` | Create field with name |
| `label($text)` | Set display label |
| `description($text)` | Set help text |
| `default($value)` | Set default value |
| `required($bool)` | Mark as required |
| `rules($array)` | Laravel validation rules |
| `supportsVariables($bool)` | Allow `{{ }}` syntax |
| `placeholder($text)` | Set placeholder |
| `visibleWhen($field, $value)` | Conditional visibility |
| `disabled($bool)` | Disable input |
| `hidden($bool)` | Hide field |

---

## Conditional Visibility

Show fields based on other field values:

```php
Select::make('method')
    ->label('HTTP Method')
    ->options(['GET' => 'GET', 'POST' => 'POST']),

Textarea::make('body')
    ->label('Request Body')
    ->visibleWhen('method', 'POST'),
```

The `body` field only appears when `method` is `POST`.

---

## Custom Validation

Add Laravel validation rules:

```php
Text::make('email')
    ->rules(['email', 'max:255']);

Number::make('percentage')
    ->rules(['min:0', 'max:100']);
```

---

## Variable Support

Fields with `supportsVariables()` allow `{{ }}` template syntax:

```php
Text::make('recipient')
    ->label('Recipient')
    ->supportsVariables()
    ->placeholder('{{ user.email }}');
```

Users can then enter:
- Static values: `admin@example.com`
- Variables: `{{ user.email }}`
- Mixed: `Order {{ order.id }} confirmation`

---

## Creating Custom Fields

Extend the base `Field` class:

```php
<?php

namespace App\AutoBuilder\Fields;

use Grazulex\AutoBuilder\Fields\Field;

class ColorPicker extends Field
{
    public function type(): string
    {
        return 'color';
    }

    public function toArray(): array
    {
        return array_merge(parent::toArray(), [
            'format' => 'hex',
        ]);
    }
}
```

---

## Next Steps

- [Creating Triggers](Creating-Triggers) - Build custom triggers
- [Variable Templating](Variable-Templating) - Use variables in fields
- [Examples](Examples) - Real-world examples

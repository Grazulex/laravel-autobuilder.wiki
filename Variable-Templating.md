# Variable Templating

Use dynamic values in your flows with template syntax.

---

## Basic Syntax

Access data using double curly braces:

```
{{ variable_name }}
```

### Dot Notation

Access nested values with dots:

```
{{ user.name }}
{{ order.customer.email }}
{{ model.created_at }}
```

---

## Available Data

### From Triggers

Each trigger provides specific payload data:

**OnModelCreated / OnModelUpdated / OnModelDeleted:**
```
{{ model.id }}
{{ model.name }}
{{ model.created_at }}
{{ model_class }}
{{ model_id }}
```

**OnWebhookReceived:**
```
{{ headers.X-Custom-Header }}
{{ body.event }}
{{ body.data.id }}
```

**OnLogin / OnLogout:**
```
{{ user.id }}
{{ user.email }}
{{ user.name }}
```

---

### From Variables

Variables set by the `SetVariable` action:

```
{{ full_name }}
{{ computed_total }}
{{ api_response }}
```

---

## Filters

Apply transformations with the pipe (`|`) operator:

```
{{ variable | filter }}
```

### Available Filters

| Filter | Description | Example |
|--------|-------------|---------|
| `upper` | Uppercase | `{{ name | upper }}` → `JOHN` |
| `lower` | Lowercase | `{{ name | lower }}` → `john` |
| `ucfirst` | Capitalize first | `{{ name | ucfirst }}` → `John` |
| `ucwords` | Capitalize words | `{{ title | ucwords }}` → `Hello World` |
| `trim` | Remove whitespace | `{{ text | trim }}` |
| `json` | JSON encode | `{{ data | json }}` → `{"key":"value"}` |
| `date` | Format as date | `{{ created_at | date }}` → `2025-01-15` |
| `datetime` | Format as datetime | `{{ created_at | datetime }}` → `2025-01-15 10:30:00` |
| `time` | Format as time | `{{ created_at | time }}` → `10:30:00` |
| `count` | Count items/length | `{{ items | count }}` → `5` |
| `first` | First item | `{{ tags | first }}` → `featured` |
| `last` | Last item | `{{ tags | last }}` → `sale` |
| `join` | Join array | `{{ tags | join }}` → `a, b, c` |
| `keys` | Array keys | `{{ data | keys }}` |
| `values` | Array values | `{{ data | values }}` |
| `reverse` | Reverse | `{{ name | reverse }}` → `nhoJ` |
| `sort` | Sort array | `{{ items | sort }}` |
| `unique` | Remove duplicates | `{{ items | unique }}` |

---

## Usage Examples

### In Text Fields

```
Hello {{ user.name | ucfirst }}, your order #{{ order.id }} is confirmed.
```

### In Email Subject

```
Order Confirmation - {{ order.total | json }} EUR
```

### In JSON Data

```json
{
  "customer_name": "{{ user.name }}",
  "order_date": "{{ order.created_at | date }}",
  "items_count": {{ order.items | count }}
}
```

### In API URLs

```
https://api.example.com/users/{{ user.id }}/orders
```

---

## Fields That Support Variables

Not all fields accept variables. Look for the variable icon in the field:

| Field Type | Supports Variables |
|------------|-------------------|
| Text | Yes (with `supportsVariables()`) |
| Textarea | Yes (with `supportsVariables()`) |
| Select | No |
| Toggle | No |
| Number | Sometimes |
| Code | Yes |
| KeyValue | Yes (values only) |

---

## Common Patterns

### Conditional Content

Use the `default` filter to provide fallback values:

```
{{ user.nickname | default }}  # Empty if no nickname
```

### Dynamic Recipients

```
{{ order.customer.email }}
```

### Formatted Dates

```
Created on {{ model.created_at | date }}
```

### JSON Payloads

```json
{
  "event": "user.created",
  "user": {{ user | json }}
}
```

---

## Debugging Variables

Use the `LogMessage` action to inspect available data:

```
User data: {{ user | json }}
All variables: {{ _variables | json }}
```

---

## Next Steps

- [FlowContext](FlowContext) - Understanding the context object
- [Field Types](Field-Types) - Available field types
- [Examples](Examples) - Real-world examples

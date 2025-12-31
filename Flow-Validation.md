# Flow Validation

Ensure your flows are correctly configured before activation.

---

## What is Validation?

Flow validation checks your automation for common errors and potential issues:

- Missing required fields
- Orphan nodes (not connected)
- Invalid configurations
- Missing triggers
- Disconnected paths

---

## Using Validation

### In the Editor

1. Open a flow in the visual editor
2. Click **"Validate"** in the toolbar
3. View the validation status badge
4. Review any errors or warnings

![Validation in toolbar](images/validation-valid.png)

### Validation Status

| Status | Badge | Description |
|--------|-------|-------------|
| Valid | Green checkmark | No errors, flow can be activated |
| Warnings | Yellow exclamation | Non-critical issues |
| Errors | Red X | Must fix before activating |

---

## Validation Rules

### Trigger Checks

| Rule | Severity | Description |
|------|----------|-------------|
| No trigger | Error | Flow must have at least one trigger |
| Disconnected trigger | Warning | Trigger not connected to any node |

### Connection Checks

| Rule | Severity | Description |
|------|----------|-------------|
| Orphan node | Error | Node has no incoming connections |
| Dead end | Warning | Node output not connected |

### Field Checks

| Rule | Severity | Description |
|------|----------|-------------|
| Missing required | Error | Required field is empty |
| Invalid format | Error | Field value doesn't match expected format |

### Gate Checks

| Rule | Severity | Description |
|------|----------|-------------|
| Single input gate | Warning | Gate only has one input (defeats purpose) |
| No gate inputs | Error | Gate has no incoming connections |

---

## Validation API

### Endpoint

```
GET /autobuilder/flows/{flow}/validate
```

### Response

```json
{
  "valid": false,
  "errors": [
    {
      "node_id": "action-1",
      "message": "Field 'notification_class' is required."
    }
  ],
  "warnings": [
    {
      "node_id": "condition-2",
      "message": "Condition has no false branch connected."
    }
  ],
  "flow_id": "01abc123..."
}
```

---

## Programmatic Validation

```php
use Grazulex\AutoBuilder\Flow\FlowValidator;

$validator = app(FlowValidator::class);
$result = $validator->validate($flow);

if (!$result->isValid()) {
    foreach ($result->errors as $error) {
        echo $error['message'];
    }
}
```

### FlowValidationResult Methods

| Method | Returns | Description |
|--------|---------|-------------|
| `isValid()` | bool | True if no errors |
| `hasErrors()` | bool | True if has errors |
| `hasWarnings()` | bool | True if has warnings |
| `errorCount()` | int | Number of errors |
| `warningCount()` | int | Number of warnings |
| `errorsForNode($id)` | array | Errors for specific node |
| `warningsForNode($id)` | array | Warnings for specific node |
| `getSummary()` | string | Human-readable summary |

---

## Auto-Validation

Flows are automatically validated:

1. **On Save** - Warnings displayed but save proceeds
2. **On Activate** - Errors prevent activation
3. **On Test** - Full validation before test run

---

## Common Errors

### "Flow must have at least one trigger"

**Solution:** Add a trigger brick from the palette.

### "Field 'X' is required"

**Solution:** Click the node and fill in the required field.

### "Node has no incoming connections"

**Solution:** Connect the node to the flow, or delete it if not needed.

### "Invalid model class"

**Solution:** Ensure the model class exists and is fully qualified (`App\Models\User`).

---

## Best Practices

1. **Validate often** - Check validation after major changes
2. **Fix errors first** - Warnings can wait, errors cannot
3. **Test before activating** - Use Test mode to verify logic
4. **Review orphans** - Delete unused nodes to keep flows clean

---

## Next Steps

- [Getting Started](Getting-Started) - Build your first flow
- [Testing](Testing) - Test flows safely
- [Examples](Examples) - Real-world examples

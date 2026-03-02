# Built-in Conditions

Conditions evaluate data and determine flow branching.

![Conditions Palette](images/conditions-palette.png)

---

## Comparison Conditions

### Field Equals

Checks if a field equals a specific value.

| Field | Type | Description |
|-------|------|-------------|
| `field` | Text | Field path (dot notation) |
| `operator` | Select | `==`, `===`, `!=`, `!==` |
| `value` | Text | Expected value |

**Example:**
```
field: user.status
operator: ==
value: active
```

---

### Field Not Equals

Checks if a field does NOT equal a value.

| Field | Type | Description |
|-------|------|-------------|
| `field` | Text | Field path (dot notation) |
| `value` | Text | Value to compare against |

---

### Field Contains

Checks if a field contains a substring.

| Field | Type | Description |
|-------|------|-------------|
| `field` | Text | Field path |
| `value` | Text | Substring to search for |
| `case_sensitive` | Toggle | Case-sensitive match |

---

### Field Greater Than

Checks if a numeric field is greater than a value.

| Field | Type | Description |
|-------|------|-------------|
| `field` | Text | Field path |
| `value` | Number | Threshold value |
| `inclusive` | Toggle | Include equal (>=) |

---

### Field Less Than

Checks if a numeric field is less than a value.

| Field | Type | Description |
|-------|------|-------------|
| `field` | Text | Field path |
| `value` | Number | Threshold value |
| `inclusive` | Toggle | Include equal (<=) |

---

### Field Is Empty

Checks if a field is empty, null, or missing.

| Field | Type | Description |
|-------|------|-------------|
| `field` | Text | Field path |
| `invert` | Toggle | Check if field is NOT empty instead |

**Example:**
```
field: user.phone
invert: true  → returns true if phone is NOT empty
```

---

### Field Matches Regex

Checks if a field matches a regular expression.

| Field | Type | Description |
|-------|------|-------------|
| `field` | Text | Field path |
| `pattern` | Text | Regex pattern (e.g., `/^\d{5}$/`) |

---

## Logic Conditions

### AND Condition

Combines multiple field checks with AND logic.

| Field | Type | Description |
|-------|------|-------------|
| `conditions` | KeyValue | Field → Value pairs (all must match) |

---

### OR Condition

Combines multiple field checks with OR logic.

| Field | Type | Description |
|-------|------|-------------|
| `conditions` | KeyValue | Field → Value pairs (any must match) |

---

### Switch Case

Routes to different outputs based on a field value. Checks the value against multiple cases and stores the matched case name in context.

| Field | Type | Description |
|-------|------|-------------|
| `value` | Text | Value to check (supports variables) |
| `cases` | KeyValue | Case Name → Match Value pairs |
| `default_case` | Text | Case name when no match found (empty = return false) |
| `comparison` | Select | Comparison type: Loose, Strict, Contains, Starts With, Ends With, Regex |
| `store_as` | Text | Variable name to store the matched case (default: `switch_matched_case`) |

**Example:**
```
value: {{ user.role }}
cases:
  admin → admin
  editor → editor
  viewer → viewer
default_case: guest
store_as: matched_role
```

After evaluation, use `{{ matched_role }}` in downstream nodes to branch further with **Field Equals** conditions.

---

## User Conditions

### User Has Role

Checks if a user has a specific role (Spatie compatible).

| Field | Type | Description |
|-------|------|-------------|
| `user_field` | Text | Field containing user (default: `user`) |
| `role` | Text | Role name to check |

---

### User Has Permission

Checks if a user has a specific permission.

| Field | Type | Description |
|-------|------|-------------|
| `user_field` | Text | Field containing user |
| `permission` | Text | Permission name to check |

---

## Time Conditions

### Time Is Between

Checks if current time is within a range.

| Field | Type | Description |
|-------|------|-------------|
| `start` | Text | Start time (HH:MM) |
| `end` | Text | End time (HH:MM) |
| `timezone` | TimezoneSelect | Timezone |

---

### Day of Week

Checks if today is a specific day.

| Field | Type | Description |
|-------|------|-------------|
| `days` | Select (multi) | Days to match (Monday-Sunday) |
| `timezone` | TimezoneSelect | Timezone |

---

## Utility Conditions

### Random Chance

Randomly passes based on probability.

| Field | Type | Description |
|-------|------|-------------|
| `percentage` | Number | Chance to pass (0-100) |

**Use Case:** A/B testing, gradual rollouts.

---

### Throttle

Limits execution frequency.

| Field | Type | Description |
|-------|------|-------------|
| `key` | Text | Unique identifier (supports variables) |
| `max_attempts` | Number | Max executions |
| `decay_seconds` | Number | Time window in seconds |

**Use Case:** Rate limiting, preventing spam.

---

### Custom Closure

Execute custom PHP code (must be enabled in config).

| Field | Type | Description |
|-------|------|-------------|
| `code` | Code | PHP code returning boolean |

**Security:** Disabled by default. Enable with `security.allow_custom_code`.

---

## Condition Outputs

All conditions have two output handles:

- **True** (green) - Condition passed
- **False** (red) - Condition failed

Connect different actions to each output for branching logic.

---

## Next Steps

- [Built-in Actions](Built-in-Actions) - Available action bricks
- [Built-in Gates](Built-in-Gates) - Combine multiple conditions
- [Creating Conditions](Creating-Conditions) - Build custom conditions

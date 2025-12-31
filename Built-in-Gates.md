# Built-in Gates

Gates combine multiple condition results using logic operators.

![Gates Palette](images/gates-palette.png)

---

## What are Gates?

Gates are special nodes that:

1. **Wait** for all incoming connections to provide results
2. **Combine** the boolean results using logic
3. **Output** Pass (true) or Fail (false)

Unlike conditions that evaluate data, gates aggregate condition outputs.

---

## AND Gate

All inputs must be true.

| Inputs | Result |
|--------|--------|
| true, true | **Pass** |
| true, false | Fail |
| false, true | Fail |
| false, false | Fail |

**Use Case:** Multiple requirements must all be met.

**Example:**
```
[User has Role: admin] ──┐
                         ├──► [AND Gate] ──► [Admin Action]
[Time is Business Hours] ┘
```

---

## OR Gate

At least one input must be true.

| Inputs | Result |
|--------|--------|
| true, true | **Pass** |
| true, false | **Pass** |
| false, true | **Pass** |
| false, false | Fail |

**Use Case:** Any of several conditions is acceptable.

**Example:**
```
[User has Role: admin] ──┐
                         ├──► [OR Gate] ──► [Privileged Action]
[User has Role: super]  ─┘
```

---

## AtLeast Gate

A configurable number of inputs must be true.

| Field | Type | Description |
|-------|------|-------------|
| `mode` | Select | `count`, `percentage`, `majority` |
| `threshold` | Number | Required count or percentage |

### Modes

**Count Mode:**
```
threshold: 2
```
Requires at least 2 inputs to be true.

**Percentage Mode:**
```
threshold: 75
```
Requires at least 75% of inputs to be true.

**Majority Mode:**
```
(no threshold needed)
```
Requires more than half of inputs to be true.

**Example:**
```
[Condition 1] ──┐
[Condition 2] ──┼──► [AtLeast: 2 of 3] ──► [Action]
[Condition 3] ──┘
```

---

## Gate Inputs

Gates accept connections from:

- **Condition outputs** (True or False handles)
- **Other gate outputs**

### How It Works

1. Each incoming connection provides a boolean value
2. The gate waits until ALL inputs have values
3. The gate evaluates using its logic
4. Outputs Pass or Fail

---

## Gate Outputs

Gates have two output handles:

- **Pass** (green) - Gate condition met
- **Fail** (red) - Gate condition not met

---

## Common Patterns

### Multi-Condition Approval

```
[Manager Approved] ──┐
[Budget Available] ──┼──► [AND Gate] ──► [Process Order]
[Stock Available]  ──┘
```

### Flexible Access Control

```
[Is Admin]     ──┐
[Is Owner]     ──┼──► [OR Gate] ──► [Allow Edit]
[Has Permission]┘
```

### Voting System

```
[Reviewer 1 Approved] ──┐
[Reviewer 2 Approved] ──┼──► [AtLeast: 2] ──► [Publish]
[Reviewer 3 Approved] ──┘
```

### Tiered Conditions

```
                    ┌─ Pass ─► [Premium Action]
[AND Gate] ──────┤
                    └─ Fail ──► [OR Gate] ──► [Basic Action]
                                   ↑
[Fallback Condition] ──────────────┘
```

---

## Gates vs Conditions

| Aspect | Conditions | Gates |
|--------|------------|-------|
| Inputs | Context data | Boolean values |
| Evaluation | Immediate | Waits for all inputs |
| Purpose | Check data | Combine results |
| Outputs | True/False | Pass/Fail |

---

## Best Practices

1. **Use gates for combining** - Don't chain conditions when a gate is clearer
2. **Name connections** - Use clear condition names so gate logic is understandable
3. **Single responsibility** - Each condition should check one thing
4. **Test all paths** - Verify both Pass and Fail branches work

---

## Next Steps

- [Bricks Overview](Bricks-Overview) - Understanding bricks
- [Creating Gates](Creating-Gates) - Build custom gates
- [Examples](Examples) - Real-world examples

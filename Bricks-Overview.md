# Bricks Overview

Bricks are the fundamental building blocks of Laravel AutoBuilder. Every node in a flow is a Brick.

---

## What is a Brick?

A Brick is a self-contained automation component that performs a specific task. Each brick has:

- **Name** - Default display name shown in the UI (can be customized per node)
- **Description** - Help text explaining what it does
- **Icon** - Visual identifier (Lucide icon)
- **Category** - Grouping in the palette
- **Fields** - Configuration options
- **Type** - Determines behavior (trigger, condition, action, gate)

> **Tip:** You can rename any node instance by clicking its name in the Properties Panel. This helps organize complex flows with descriptive labels like "Check VIP status" instead of "Field Equals".

---

## Brick Types

### Triggers

Triggers start a flow when an event occurs.

- Listen for Laravel events (model created, deleted, updated)
- Receive webhooks from external services
- Run on a schedule (cron)
- Manual execution for testing

**Examples:** `OnModelCreated`, `OnWebhookReceived`, `OnSchedule`

[View Built-in Triggers](Built-in-Triggers)

---

### Conditions

Conditions evaluate data and determine flow branching.

- Check field values (equals, contains, greater than)
- Validate user roles and permissions
- Time-based checks
- Custom logic via closures

**Examples:** `FieldEquals`, `UserHasRole`, `TimeIsBetween`

[View Built-in Conditions](Built-in-Conditions)

---

### Actions

Actions perform operations when executed.

- Send notifications (email, Slack, Discord, Teams, Telegram)
- CRUD operations on models
- Call external APIs
- Log messages
- Transform data

**Examples:** `SendNotification`, `CreateModel`, `CallWebhook`

[View Built-in Actions](Built-in-Actions)

---

### Gates

Gates combine multiple condition results using logic operators.

- **AND Gate** - All inputs must be true
- **OR Gate** - At least one input must be true
- **AtLeast Gate** - N inputs must be true (configurable)

Gates wait for all incoming connections before evaluating.

**Examples:** `AndGate`, `OrGate`, `AtLeastGate`

[View Built-in Gates](Built-in-Gates)

---

## Brick Categories

Bricks are organized into categories in the palette:

| Category | Description |
|----------|-------------|
| **Database** | Model events and operations |
| **Communication** | Notifications, emails, Slack, Discord, Teams, Telegram |
| **Comparison** | Field comparisons and checks |
| **Logic** | Logic gates and flow control |
| **Authentication** | User roles, permissions |
| **Time** | Schedule and time-based triggers |
| **Utility** | Variables, transforms, logging |

### Condition Sub-Categories

Conditions can be further filtered using pill buttons in the palette:

| Sub-Category | Conditions |
|--------------|------------|
| **Comparison** | FieldEquals, FieldContains, FieldGreaterThan, FieldLessThan, FieldIsEmpty, FieldNotEquals, FieldMatchesRegex |
| **Logic** | AndCondition, OrCondition |
| **Time** | TimeIsBetween, DayOfWeek |
| **Authorization** | UserHasRole, UserHasPermission |
| **Flow Control** | SwitchCase, Throttle, RandomChance |
| **Advanced** | CustomClosure |

---

## How Bricks Connect

Bricks connect through handles (ports) on their edges:

```
[Trigger] ──► [Condition] ──► [Action]
                  │
                  ├── True ──► [Action A]
                  │
                  └── False ──► [Action B]
```

### Connection Types

- **Triggers** - One output, connects to conditions or actions
- **Conditions** - One input, two outputs (True/False)
- **Actions** - One input, one output (for chaining)
- **Gates** - Multiple inputs, two outputs (Pass/Fail)

---

## Next Steps

- [Built-in Triggers](Built-in-Triggers) - Available trigger bricks
- [Built-in Conditions](Built-in-Conditions) - Available condition bricks
- [Built-in Actions](Built-in-Actions) - Available action bricks
- [Built-in Gates](Built-in-Gates) - Available gate bricks
- [Creating Triggers](Creating-Triggers) - Build custom triggers

# Examples

Real-world automation examples.

![Flow Canvas Example](images/flow-canvas-example.png)

---

## Welcome Email Flow

Send a welcome email when a user registers.

### Flow Structure

```
[Model Created: User] → [Send Notification: WelcomeEmail]
```

### Configuration

**Trigger: Model Created**
- Model: `App\Models\User`

**Action: Send Notification**
- Notification Class: `App\Notifications\WelcomeEmail`
- Notifiable Field: `model`
- Channels: `mail`

---

## Order Processing Flow

Process new orders with validation and notifications.

### Flow Structure

```
[Model Created: Order]
        │
        ▼
[Field Greater Than: total > 100]
        │
   ┌────┴────┐
   ▼         ▼
 True      False
   │         │
   ▼         ▼
[Flag VIP] [Standard]
   │         │
   └────┬────┘
        ▼
[Send Confirmation Email]
        │
        ▼
[Call Webhook: Inventory API]
```

### Configuration

**Trigger: Model Created**
- Model: `App\Models\Order`

**Condition: Field Greater Than**
- Field: `model.total`
- Value: `100`

**Action: Set Variable (Flag VIP)**
- Name: `priority`
- Value: `high`

**Action: Send Notification**
- Notification: `App\Notifications\OrderConfirmation`
- Notifiable: `model.customer`

**Action: Call Webhook**
- URL: `https://api.warehouse.com/orders`
- Method: `POST`
- Body:
```json
{
  "order_id": "{{ model.id }}",
  "items": {{ model.items | json }},
  "priority": "{{ priority }}"
}
```

---

## User Verification Reminder

Send reminders to users who haven't verified their email.

### Flow Structure

```
[Scheduled: 0 9 * * *]
        │
        ▼
[For Each: unverified_users]
        │
        ▼
[Field Is Empty: email_verified_at]
        │
   ┌────┴────┐
   ▼         ▼
 True      False
   │         │
   ▼         │
[Send Reminder]
```

### Configuration

**Trigger: Scheduled**
- Schedule: `0 9 * * *` (Daily at 9 AM)
- Payload:
```json
{
  "unverified_users": "{{ App\\Models\\User::whereNull('email_verified_at')->get() }}"
}
```

**Action: For Each**
- Array Field: `unverified_users`
- Item Name: `user`

**Condition: Field Is Empty**
- Field: `user.email_verified_at`

**Action: Send Notification**
- Notification: `App\Notifications\VerifyEmailReminder`
- Notifiable: `user`

---

## Multi-Condition Approval

Require multiple conditions before processing.

### Flow Structure

```
[Webhook Received]
        │
        ▼
┌───────┴───────┐
│               │
▼               ▼
[Has Role:    [Amount < 10000]
 manager]        │
   │             │
   └──────┬──────┘
          ▼
     [AND Gate]
          │
     ┌────┴────┐
     ▼         ▼
   Pass      Fail
     │         │
     ▼         ▼
[Approve]  [Escalate]
```

### Configuration

**Trigger: Webhook Received**
- Secret: `your-webhook-secret`

**Condition: User Has Role**
- User Field: `requester`
- Role: `manager`

**Condition: Field Less Than**
- Field: `amount`
- Value: `10000`

**Gate: AND Gate**
- (No configuration needed)

**Action: Update Model (Approve)**
- Model: `App\Models\Request`
- Model Field: `request`
- Attributes: `{"status": "approved"}`

**Action: Send Notification (Escalate)**
- Notification: `App\Notifications\EscalationRequired`
- Notifiable: `admins`

---

## Slack Alert on Errors

Alert the team when errors occur.

### Flow Structure

```
[Queue Job Failed]
        │
        ▼
[Time Is Between: 9-18]
        │
   ┌────┴────┐
   ▼         ▼
 True      False
   │         │
   ▼         ▼
[Slack]   [Log Only]
```

### Configuration

**Trigger: Queue Job Failed**
- (No filter - catch all failures)

**Condition: Time Is Between**
- Start: `09:00`
- End: `18:00`
- Timezone: `Europe/Brussels`

**Action: Send Slack Message**
- Webhook URL: `https://hooks.slack.com/services/...`
- Message:
```
:warning: Job Failed!
*Job:* {{ job }}
*Error:* {{ exception }}
*Queue:* {{ queue }}
```

**Action: Log Message**
- Level: `error`
- Message: `Job failed outside business hours: {{ job }}`

---

## A/B Testing Flow

Randomly split users into test groups.

### Flow Structure

```
[Model Created: User]
        │
        ▼
[Random Chance: 50%]
        │
   ┌────┴────┐
   ▼         ▼
 True      False
   │         │
   ▼         ▼
[Group A]  [Group B]
   │         │
   ▼         ▼
[Set: test_group=A] [Set: test_group=B]
   │         │
   └────┬────┘
        ▼
[Update Model: user.test_group]
```

### Configuration

**Condition: Random Chance**
- Percentage: `50`

**Action: Set Variable (Group A)**
- Name: `test_group`
- Value: `A`

**Action: Set Variable (Group B)**
- Name: `test_group`
- Value: `B`

**Action: Update Model**
- Model: `App\Models\User`
- Model Field: `model`
- Attributes: `{"test_group": "{{ test_group }}"}`

---

## Subscription Renewal Reminder

Send reminders before subscription expires.

### Flow Structure

```
[Scheduled: 0 8 * * *]
        │
        ▼
[For Each: expiring_soon]
        │
        ▼
[Throttle: 1 per user per day]
        │
   ┌────┴────┐
   ▼         ▼
 Pass      Throttled
   │
   ▼
[Send Reminder Email]
        │
        ▼
[Log Message]
```

### Configuration

**Trigger: Scheduled**
- Schedule: `0 8 * * *`
- Payload:
```json
{
  "expiring_soon": "{{ App\\Models\\Subscription::whereDate('expires_at', now()->addDays(7))->with('user')->get() }}"
}
```

**Condition: Throttle**
- Key: `renewal_reminder_{{ subscription.user_id }}`
- Max Attempts: `1`
- Decay Seconds: `86400`

**Action: Send Notification**
- Notification: `App\Notifications\SubscriptionExpiring`
- Notifiable: `subscription.user`
- Data:
```json
{
  "expires_at": "{{ subscription.expires_at | date }}",
  "plan": "{{ subscription.plan_name }}"
}
```

---

## Export Flow JSON

You can export these flows and import them into your AutoBuilder installation:

1. Create the flow manually
2. Click **Export** in the toolbar
3. Save the JSON file
4. Share with your team

---

## Next Steps

- [Getting Started](Getting-Started) - Build your first flow
- [Bricks Overview](Bricks-Overview) - Available bricks
- [Variable Templating](Variable-Templating) - Dynamic values

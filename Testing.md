# Testing

Test your flows and custom bricks.

---

## Test Mode

### In the Editor

1. Open a flow in the visual editor
2. Click **"Test"** in the toolbar
3. The flow runs with sample payload
4. Review results in the execution panel

Test mode:
- Uses sample payloads from triggers
- Does not trigger real external actions (notifications mocked)
- Shows detailed execution logs

---

## Testing Flows Programmatically

### Basic Flow Test

```php
use Grazulex\AutoBuilder\Models\Flow;
use Grazulex\AutoBuilder\Flow\FlowRunner;

public function test_user_welcome_flow()
{
    $flow = Flow::where('name', 'User Welcome')->first();

    $runner = app(FlowRunner::class);

    $result = $runner->run($flow, [
        'user' => [
            'id' => 1,
            'name' => 'John Doe',
            'email' => 'john@example.com',
        ],
    ]);

    $this->assertTrue($result->isCompleted());
    $this->assertNotEmpty($result->context->get('notification_sent'));
}
```

### Testing with Mocks

```php
use Illuminate\Support\Facades\Notification;

public function test_flow_sends_notification()
{
    Notification::fake();

    $flow = Flow::factory()->create([
        'config' => $this->getFlowConfig(),
    ]);

    $runner = app(FlowRunner::class);
    $runner->run($flow, ['user' => $this->user]);

    Notification::assertSentTo($this->user, WelcomeNotification::class);
}
```

---

## Testing Custom Bricks

### Testing Triggers

```php
use Grazulex\AutoBuilder\Testing\BrickTestCase;

class OnPaymentReceivedTest extends BrickTestCase
{
    public function test_dispatches_on_payment_event()
    {
        $trigger = new OnPaymentReceived([
            'provider' => 'stripe',
        ]);

        $dispatched = false;
        $trigger->onDispatch(function ($payload) use (&$dispatched) {
            $dispatched = true;
            $this->assertEquals('stripe', $payload['provider']);
        });

        $trigger->register();

        // Simulate event
        event(new PaymentReceived($this->payment, 'stripe'));

        $this->assertTrue($dispatched);
    }

    public function test_filters_by_provider()
    {
        $trigger = new OnPaymentReceived([
            'provider' => 'stripe',
        ]);

        $dispatched = false;
        $trigger->onDispatch(function () use (&$dispatched) {
            $dispatched = true;
        });

        $trigger->register();

        // Different provider - should not dispatch
        event(new PaymentReceived($this->payment, 'paypal'));

        $this->assertFalse($dispatched);
    }
}
```

### Testing Conditions

```php
use Grazulex\AutoBuilder\Testing\BrickTestCase;
use Grazulex\AutoBuilder\Flow\FlowContext;

class OrderTotalExceedsTest extends BrickTestCase
{
    public function test_returns_true_when_above_threshold()
    {
        $condition = new OrderTotalExceeds([
            'order_field' => 'order',
            'threshold' => 100,
        ]);

        $context = new FlowContext('test-flow', [
            'order' => ['total' => 150],
        ]);

        $result = $condition->evaluate($context);

        $this->assertTrue($result);
    }

    public function test_returns_false_when_below_threshold()
    {
        $condition = new OrderTotalExceeds([
            'order_field' => 'order',
            'threshold' => 100,
        ]);

        $context = new FlowContext('test-flow', [
            'order' => ['total' => 50],
        ]);

        $result = $condition->evaluate($context);

        $this->assertFalse($result);
    }

    public function test_handles_missing_order()
    {
        $condition = new OrderTotalExceeds([
            'threshold' => 100,
        ]);

        $context = new FlowContext('test-flow', []);

        $result = $condition->evaluate($context);

        $this->assertFalse($result);
        $this->assertStringContainsString('not found', $context->logs[0]['message']);
    }
}
```

### Testing Actions

```php
use Grazulex\AutoBuilder\Testing\BrickTestCase;
use Illuminate\Support\Facades\Http;

class PostToDiscordTest extends BrickTestCase
{
    public function test_sends_message_to_discord()
    {
        Http::fake([
            'discord.com/*' => Http::response([], 204),
        ]);

        $action = new PostToDiscord([
            'webhook_url' => 'https://discord.com/api/webhooks/123/abc',
            'message' => 'Hello {{ user.name }}!',
        ]);

        $context = new FlowContext('test-flow', [
            'user' => ['name' => 'John'],
        ]);

        $result = $action->handle($context);

        Http::assertSent(function ($request) {
            return $request->url() === 'https://discord.com/api/webhooks/123/abc'
                && $request['content'] === 'Hello John!';
        });

        $this->assertEquals('success', $result->get('discord_response.success'));
    }

    public function test_handles_failed_request()
    {
        Http::fake([
            'discord.com/*' => Http::response([], 500),
        ]);

        $action = new PostToDiscord([
            'webhook_url' => 'https://discord.com/api/webhooks/123/abc',
            'message' => 'Test',
        ]);

        $context = new FlowContext('test-flow', []);
        $result = $action->handle($context);

        $this->assertStringContainsString('failed', $result->logs[0]['message']);
    }
}
```

### Testing Gates

```php
use Grazulex\AutoBuilder\Testing\BrickTestCase;

class WeightedGateTest extends BrickTestCase
{
    public function test_passes_when_threshold_met()
    {
        $gate = new WeightedGate([
            'threshold' => 50,
            'weight_mode' => 'equal',
        ]);

        $context = new FlowContext('test-flow', []);

        $inputs = [
            'condition-1' => true,
            'condition-2' => true,
            'condition-3' => false,
            'condition-4' => false,
        ];

        $result = $gate->evaluate($inputs, $context);

        $this->assertTrue($result); // 50% = threshold
    }

    public function test_fails_when_below_threshold()
    {
        $gate = new WeightedGate([
            'threshold' => 75,
        ]);

        $context = new FlowContext('test-flow', []);

        $inputs = [
            'condition-1' => true,
            'condition-2' => false,
            'condition-3' => false,
            'condition-4' => false,
        ];

        $result = $gate->evaluate($inputs, $context);

        $this->assertFalse($result); // 25% < 75%
    }
}
```

---

## Test Helpers

### Creating Test Context

```php
use Grazulex\AutoBuilder\Testing\FlowTestCase;

class MyTest extends FlowTestCase
{
    public function test_example()
    {
        $context = $this->createContext([
            'user' => ['name' => 'Test'],
            'order' => ['total' => 100],
        ]);

        // Use context...
    }
}
```

### Asserting Flow Results

```php
$this->assertFlowCompleted($result);
$this->assertFlowFailed($result);
$this->assertFlowPaused($result);

$this->assertContextHas($context, 'user.name');
$this->assertContextEquals($context, 'status', 'success');
```

---

## Mocking External Services

### HTTP Requests

```php
Http::fake([
    'api.example.com/*' => Http::response(['success' => true]),
    'slack.com/*' => Http::response([], 200),
]);
```

### Notifications

```php
Notification::fake();

// Run flow...

Notification::assertSentTo($user, OrderConfirmation::class);
Notification::assertNotSentTo($user, AdminAlert::class);
```

### Events

```php
Event::fake();

// Run flow...

Event::assertDispatched(OrderProcessed::class);
```

---

## Integration Testing

```php
public function test_complete_order_flow()
{
    // Setup
    $user = User::factory()->create();
    $order = Order::factory()->create(['user_id' => $user->id]);

    Notification::fake();
    Http::fake();

    // Create and run flow
    $flow = Flow::factory()->orderConfirmation()->create();
    $runner = app(FlowRunner::class);

    $result = $runner->run($flow, [
        'order' => $order->toArray(),
        'user' => $user->toArray(),
    ]);

    // Assert
    $this->assertTrue($result->isCompleted());

    Notification::assertSentTo($user, OrderConfirmation::class);

    Http::assertSent(function ($request) use ($order) {
        return str_contains($request->url(), 'slack')
            && str_contains($request['text'], $order->id);
    });
}
```

---

## Next Steps

- [Examples](Examples) - More test examples
- [Events](Events) - Test event listeners
- [Creating Actions](Creating-Actions) - Build testable actions

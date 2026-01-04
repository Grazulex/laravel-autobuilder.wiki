# Health Endpoints

AutoBuilder provides health check endpoints for monitoring your installation.

---

## Overview

Three health endpoints are available:

| Endpoint | Purpose | Authentication |
|----------|---------|----------------|
| `/autobuilder/health` | Basic liveness check | None |
| `/autobuilder/health/detailed` | Component status | None |
| `/autobuilder/health/stats` | Statistics | None |

All health endpoints are public and do not require authentication.

---

## Basic Health Check

**Endpoint:** `GET /autobuilder/health`

Returns a simple status to verify the service is running.

### Response

```json
{
    "status": "ok",
    "service": "autobuilder",
    "timestamp": "2025-01-04T10:30:00+00:00"
}
```

### Use Case

- Load balancer health checks
- Kubernetes liveness probes
- Simple uptime monitoring

---

## Detailed Health Check

**Endpoint:** `GET /autobuilder/health/detailed`

Returns detailed status of all AutoBuilder components.

### Response (Healthy)

```json
{
    "status": "ok",
    "service": "autobuilder",
    "timestamp": "2025-01-04T10:30:00+00:00",
    "checks": {
        "database": {
            "status": "ok",
            "message": "Database connection successful"
        },
        "cache": {
            "status": "ok",
            "message": "Cache is working"
        },
        "bricks": {
            "status": "ok",
            "message": "25 bricks registered",
            "counts": {
                "triggers": 10,
                "conditions": 12,
                "actions": 3
            }
        }
    }
}
```

### Response (Degraded)

When one or more components fail, the response includes status `degraded` and HTTP status `503`:

```json
{
    "status": "degraded",
    "service": "autobuilder",
    "timestamp": "2025-01-04T10:30:00+00:00",
    "checks": {
        "database": {
            "status": "error",
            "message": "Database connection failed: Connection refused"
        },
        "cache": {
            "status": "ok",
            "message": "Cache is working"
        },
        "bricks": {
            "status": "ok",
            "message": "25 bricks registered",
            "counts": {
                "triggers": 10,
                "conditions": 12,
                "actions": 3
            }
        }
    }
}
```

### Components Checked

| Component | What it checks |
|-----------|---------------|
| `database` | Connection and required tables exist |
| `cache` | Read/write operations |
| `bricks` | Brick registry and counts |

### Use Case

- Kubernetes readiness probes
- Detailed monitoring dashboards
- Debugging connection issues

---

## Statistics

**Endpoint:** `GET /autobuilder/health/stats`

Returns statistics about flows and executions.

### Response

```json
{
    "status": "ok",
    "timestamp": "2025-01-04T10:30:00+00:00",
    "statistics": {
        "flows": {
            "total": 15,
            "active": 10,
            "inactive": 5
        },
        "runs": {
            "total": 1250,
            "today": 45,
            "this_week": 312,
            "by_status": {
                "completed": 1180,
                "failed": 50,
                "running": 5,
                "pending": 15
            }
        },
        "bricks": {
            "triggers": 10,
            "conditions": 12,
            "actions": 19
        }
    }
}
```

### Statistics Explained

**Flows:**
- `total` - Total number of flows
- `active` - Flows that are active (will trigger)
- `inactive` - Flows in draft/disabled state

**Runs:**
- `total` - Total flow executions ever
- `today` - Executions since midnight
- `this_week` - Executions since start of week
- `by_status` - Breakdown by execution status

**Bricks:**
- Counts of registered brick types

### Use Case

- Admin dashboards
- Capacity planning
- Activity monitoring

---

## Integration Examples

### Kubernetes Probes

```yaml
livenessProbe:
  httpGet:
    path: /autobuilder/health
    port: 80
  initialDelaySeconds: 5
  periodSeconds: 10

readinessProbe:
  httpGet:
    path: /autobuilder/health/detailed
    port: 80
  initialDelaySeconds: 10
  periodSeconds: 30
```

### Docker Compose

```yaml
services:
  app:
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost/autobuilder/health"]
      interval: 30s
      timeout: 10s
      retries: 3
```

### Monitoring Script

```bash
#!/bin/bash
response=$(curl -s http://your-app.com/autobuilder/health/detailed)
status=$(echo $response | jq -r '.status')

if [ "$status" != "ok" ]; then
    echo "AutoBuilder health check failed!"
    echo $response | jq '.checks'
    exit 1
fi
```

### Laravel Scheduler Check

```php
// app/Console/Kernel.php
$schedule->call(function () {
    $response = Http::get(config('app.url') . '/autobuilder/health/detailed');

    if ($response->json('status') !== 'ok') {
        Log::alert('AutoBuilder health check failed', $response->json());
    }
})->everyFiveMinutes();
```

---

## Custom Health Checks

You can extend the health check by listening to events or creating custom middleware.

### Example: Add Custom Check

```php
// Extend HealthController in your app
use Grazulex\AutoBuilder\Http\Controllers\HealthController;

class CustomHealthController extends HealthController
{
    public function detailed(): JsonResponse
    {
        $response = parent::detailed();
        $data = $response->getData(true);

        // Add custom check
        $data['checks']['redis'] = $this->checkRedis();

        return response()->json($data);
    }

    protected function checkRedis(): array
    {
        try {
            Redis::ping();
            return ['status' => 'ok', 'message' => 'Redis is working'];
        } catch (\Exception $e) {
            return ['status' => 'error', 'message' => $e->getMessage()];
        }
    }
}
```

---

## Next Steps

- [Configuration](Configuration) - Configure AutoBuilder
- [Security](Security) - Security best practices
- [Testing](Testing) - Test your setup

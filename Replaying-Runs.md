# Replaying Runs

When a run fails, you do not have to rerun the whole flow: replay it from the node that failed (or from any other node of the flow).

---

## How Failed Runs Are Stored

Every execution is stored in the `autobuilder_flow_runs` table. When a node throws, the run is stored with:

| Column | Value |
|--------|-------|
| `status` | `failed` |
| `error` | The exception message |
| `logs` | The last `error` entry carries the failing node ID in `data.node_id` |

```php
use Grazulex\AutoBuilder\Models\FlowRun;

$run = FlowRun::failed()->latest()->first();

$run->failedNodeId(); // "action-2"
```

> When a node fails inside a branch, the deepest node that threw is recorded, not the nodes upstream of it.

---

## HTTP API

```
POST /autobuilder/api/runs/{run}/replay
```

Route name: `autobuilder.runs.replay`. It uses the same prefix and middleware as the other API routes (`autobuilder.routes.*` configuration).

### Body

| Field | Type | Description |
|-------|------|-------------|
| `node` | string, optional | ID of the node to start from. Defaults to the node that failed. |

### Example

```bash
# Replay from the node that failed
curl -X POST /autobuilder/api/runs/01JD.../replay

# Replay from a specific node
curl -X POST /autobuilder/api/runs/01JD.../replay -d '{"node": "action-1"}'
```

The response has the same shape as `POST /autobuilder/api/flows/{flow}/test`:

```json
{
    "data": {
        "status": "completed",
        "run_id": "01JD...",
        "flow_id": "01JC...",
        "output": { "...": "..." },
        "logs": [
            { "level": "info", "message": "Replaying run 01JD... from node action-2", "data": { "replay_of": "01JD...", "node_id": "action-2" } }
        ],
        "paused": false,
        "paused_at": null,
        "error": null,
        "duration_ms": 12
    }
}
```

### Errors

| Status | Reason |
|--------|--------|
| `404` | The run does not exist |
| `422` | The run did not fail, the node does not exist in the flow, the run has no recorded failed node, or `node` is not a string |

---

## Programmatic Usage

```php
use Grazulex\AutoBuilder\Flow\FlowRunner;
use Grazulex\AutoBuilder\Models\FlowRun;

$run = FlowRun::findOrFail($runId);

// From the node that failed
$result = app(FlowRunner::class)->replay($run);

// From a given node
$result = app(FlowRunner::class)->replay($run, 'action-1');

$result->isCompleted();
```

`replay()` throws a `Grazulex\AutoBuilder\Exceptions\FlowException` when no start node can be determined or when the node does not exist in the flow. Unlike the HTTP route, it does not check the status of the run.

---

## Replay Semantics

- The replay is stored as a **new run** with its own ID; the original run is left untouched. Its first log entry references the original run (`data.replay_of`).
- The **payload** and the **variables** of the original run are reused, so the outputs of the nodes executed before the failure stay available to the replayed nodes. The internal `_stop_requested` flag is cleared.
- Execution starts at the chosen node and follows its outgoing edges, using the **current** definition of the flow. Nodes upstream of the start node are not executed again.
- The flow does not need to be active, like the test endpoint.
- Gate inputs collected in the original run are not restored: replaying from a node located after a gate starts directly from that node.

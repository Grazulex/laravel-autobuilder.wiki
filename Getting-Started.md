# Getting Started

Create your first automation flow in 5 minutes.

---

## The Visual Editor

The AutoBuilder interface consists of:

1. **Flow List** (`/autobuilder`) - View, create, search, and manage flows
2. **Flow Editor** (`/autobuilder/flows/{id}`) - Visual drag-and-drop editor

### Editor Components

- **Toolbar** - Save, test, validate, export, auto-layout, and toggle flow status
- **Node Palette** (left) - Available bricks organized by category, with sub-category filters for conditions
- **Canvas** (center) - Where you build your flow
- **Properties Panel** (right) - Configure the selected node

---

## Searching Flows

The flow list page includes a **search bar** to quickly find flows by name or description. Just type in the search field and results are filtered instantly.

---

## Creating Your First Flow

### 1. Create a New Flow

1. Go to `/autobuilder`
2. Click **"New Flow"**
3. Enter a name: "Welcome Email"
4. Optionally add a description
5. Click **"Create Flow"**

You'll be redirected to the visual editor.

### 2. Add a Trigger

Every flow needs at least one trigger - the event that starts the automation.

1. In the left palette, find **"On Model Created"** under Triggers
2. Drag it onto the canvas
3. Click on the node to configure it:
   - **Model Class**: `App\Models\User`

### 3. Add an Action

1. Find **"Send Notification"** under Actions
2. Drag it onto the canvas, to the right of the trigger
3. Click on the node to configure it:
   - **Notification Class**: Your notification class
   - **Recipient Field**: `user.email`
   - **Channel**: `mail`

### 4. Connect the Nodes

1. Click on the gray handle on the right side of the trigger
2. Drag to the gray handle on the left side of the action
3. Release to create a connection

Your flow should look like:

```
[On Model Created] ──► [Send Notification]
```

### 5. Save and Test

1. Click **"Save"** in the toolbar
2. Click **"Validate"** to check for errors
3. Click **"Test"** to run with sample data
4. Review the test result

### 6. Activate

Once tested, click the **"Draft"** badge to activate the flow.

---

## Renaming Nodes

Every node can be renamed to give it a more descriptive label:

1. Click on a node to open its **Properties Panel**
2. Click on the **node name** at the top of the panel
3. Type a new name
4. Press **Enter** to save, or **Escape** to cancel

**Example:** Rename "Field Is Empty" to "Phone is provided" for better readability.

This works for all node types (triggers, conditions, actions) and the custom name is displayed on the canvas.

---

## Auto Layout

When your flow becomes messy or nodes overlap, click **"Auto Layout"** in the toolbar to automatically arrange all nodes in a clean top-to-bottom layout. The canvas will fit to view after rearranging.

---

## Filtering Conditions by Category

The Node Palette shows filter pills above the conditions list to narrow down by sub-category:

- **All** - Show all conditions
- **Comparison** - Field checks (equals, contains, greater than, etc.)
- **Logic** - AND/OR conditions
- **Time** - Time-based checks (day of week, time between)
- **Authorization** - User roles and permissions
- **Flow Control** - Switch case, throttle, random chance
- **Advanced** - Custom closures

The condition count updates dynamically when a filter is active.

---

## Using Variables

You can reference data from the trigger or previous actions using template syntax:

```
{{ user.name }}        - Access the user's name
{{ user.email }}       - Access the user's email
{{ created_at }}       - Access the creation timestamp
```

### Available Filters

Apply transformations to values:

```
{{ user.name | upper }}      - JOHN DOE
{{ user.name | lower }}      - john doe
{{ user.name | ucfirst }}    - John doe
{{ data | json }}            - {"key": "value"}
{{ items | count }}          - 5
{{ date | date }}            - 2025-01-15
```

---

## Adding Conditions

Branch your flow based on logic:

### Example: Send Different Emails Based on Role

1. Add a trigger: **On Model Created** (User)
2. Add a condition: **Field Equals**
   - Field: `user.role`
   - Value: `admin`
3. Connect the trigger to the condition
4. Add two actions:
   - **Send Notification** (Admin Welcome)
   - **Send Notification** (User Welcome)
5. Connect:
   - Condition's ✓ (true) output → Admin notification
   - Condition's ✗ (false) output → User notification

```
                         ┌─ ✓ ─► [Admin Welcome]
[On Model Created] ──► [Role = admin?]
                         └─ ✗ ─► [User Welcome]
```

---

## Using Logic Gates

Combine multiple conditions:

### Example: AND Gate

Both conditions must be true:

```
[UserHasRole: admin] ──┐
                       ├─► [AND Gate] ──► [Action]
[TimeIsBetween: 9-17] ─┘
```

### Example: AtLeast Gate

Flexible logic - majority, percentage, or fixed count:

```
[Condition 1] ──┐
[Condition 2] ──┼─► [AtLeast: 2 of 3] ──► [Action]
[Condition 3] ──┘
```

---

## Storing and Retrieving Variables

Use the **Set Variable** action to store computed values:

1. Add **Set Variable** action
   - Variable Name: `full_name`
   - Value: `{{ user.first_name }} {{ user.last_name }}`

2. Use in later actions:
   - Reference as `{{ full_name }}`

---

## Debugging Flows

### Test Mode

Click **"Test"** to run the flow with sample data without triggering real actions.

### Execution History

Click **"History"** in the toolbar to see:
- Past executions
- Status (completed, failed, paused)
- Duration
- Payload and variables
- Detailed logs

### Validation

Click **"Validate"** to check for:
- Missing required fields
- Orphan nodes (not connected)
- Invalid configurations

---

## Import and Export

### Export

1. Open a flow in the editor
2. Click **"Export"** in the toolbar
3. A JSON file will be downloaded

### Import

1. Go to `/autobuilder`
2. Click **"Import"**
3. Select a JSON file
4. Review the preview
5. Click **"Import Flow"**

---

## Sync vs Async

Choose how flows execute:

- **Sync**: Execute immediately when triggered (blocking)
- **Async**: Queue for background processing (non-blocking)

Toggle this in the toolbar or during flow creation.

A flow runs synchronously when its **Sync** toggle is on, or when `autobuilder.execution.async` is `false` (which applies to every flow). Otherwise each trigger pushes a `RunFlowJob` onto the `autobuilder.execution.queue` queue, so a queue worker must be running.

> **Note:** A sync flow runs inside the process that fired the trigger. With a model trigger, that is the request (and the database transaction, if any) that saved the model, so a slow flow slows that request down. A failing flow does not break it: the failure is stored on the run and logged.

---

## Next Steps

- [Configuration](Configuration) - Customize the package
- [Bricks Overview](Bricks-Overview) - Understand the building blocks
- [Variable Templating](Variable-Templating) - Advanced templating
- [Examples](Examples) - More detailed examples

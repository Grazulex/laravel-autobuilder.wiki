# Laravel AutoBuilder

> Visual automation builder for Laravel - Create workflows with a drag-and-drop interface

[![Latest Version on Packagist](https://img.shields.io/packagist/v/grazulex/laravel-autobuilder.svg?style=flat-square)](https://packagist.org/packages/grazulex/laravel-autobuilder)
[![Total Downloads](https://img.shields.io/packagist/dt/grazulex/laravel-autobuilder.svg?style=flat-square)](https://packagist.org/packages/grazulex/laravel-autobuilder)

---

## What is Laravel AutoBuilder?

Laravel AutoBuilder is a visual automation builder inspired by **Node-RED**, **n8n**, and **Zapier**. It allows you to create complex automations using a drag-and-drop interface directly in your Laravel application.

Build workflows that react to events, make decisions, and execute actions - all without writing code.

![Flow Editor](images/flow-editor.png)

### Key Features

- **Visual Flow Editor** - Intuitive drag-and-drop interface built with Vue Flow
- **Trigger-based Automation** - React to model events, webhooks, schedules, and more
- **Conditional Logic** - Branch flows based on field values, user roles, or custom conditions
- **Rich Action Library** - Send notifications, create models, call APIs, transform data
- **Logic Gates** - AND, OR, AtLeast gates for complex decision making
- **Flow Validation** - Check for configuration errors before activation
- **Execution History** - Debug with detailed logs and variable inspection
- **Flow Tags** - Classify and filter flows with reusable labels
- **Import/Export** - Share flows between projects as JSON files
- **Sync/Async Execution** - Choose immediate or queued execution per flow

---

## Quick Navigation

| Getting Started | Core Concepts | Extending |
|----------------|---------------|-----------|
| [Installation](Installation) | [Bricks Overview](Bricks-Overview) | [Creating Triggers](Creating-Triggers) |
| [Getting Started](Getting-Started) | [Triggers](Built-in-Triggers) | [Creating Conditions](Creating-Conditions) |
| [Configuration](Configuration) | [Conditions](Built-in-Conditions) | [Creating Actions](Creating-Actions) |
| | [Actions](Built-in-Actions) | [Creating Gates](Creating-Gates) |
| | [Gates](Built-in-Gates) | [Field Types](Field-Types) |
| | [Variable Templating](Variable-Templating) | |

---

## Learning Paths

### Beginner Path

1. [Installation](Installation) - Install the package
2. [Getting Started](Getting-Started) - Create your first flow in 5 minutes
3. [Examples](Examples) - Common use cases

### Intermediate Path

1. [Configuration](Configuration) - Customize behavior
2. [Bricks Overview](Bricks-Overview) - Understand triggers, conditions, actions, and gates
3. [Variable Templating](Variable-Templating) - Use dynamic values in your flows
4. [Flow Validation](Flow-Validation) - Ensure flows are correctly configured

### Advanced Path

1. [Creating Triggers](Creating-Triggers) - Build custom event triggers
2. [Creating Actions](Creating-Actions) - Build custom actions
3. [FlowContext](FlowContext) - Understand the execution context
4. [Events](Events) - Hook into flow lifecycle events
5. [Health Endpoints](Health-Endpoints) - Monitor your installation

---

## Quick Example

Create a flow that sends a notification when a user is created:

1. Add a **"On Model Created"** trigger for the `User` model
2. Connect it to a **"Send Notification"** action
3. Configure the notification with `{{ user.email }}` and `{{ user.name }}`
4. Activate the flow

```
[OnModelCreated: User] ──► [SendNotification: Welcome!]
```

That's it! The automation will run whenever a new user is created.

---

## Requirements

| Requirement | Version |
|-------------|---------|
| PHP | 8.2+ |
| Laravel | 10.x, 11.x |
| Node.js | 18+ (for development) |

---

## External Resources

- [GitHub Repository](https://github.com/Grazulex/laravel-autobuilder)
- [Packagist](https://packagist.org/packages/grazulex/laravel-autobuilder)
- [Issues & Discussions](https://github.com/Grazulex/laravel-autobuilder/issues)
- [Changelog](https://github.com/Grazulex/laravel-autobuilder/releases)

---

## License

The MIT License (MIT). Please see [License File](https://github.com/Grazulex/laravel-autobuilder/blob/main/LICENSE.md) for more information.

## Author

Created by [Jean-Marc Strauven (@Grazulex)](https://github.com/Grazulex)

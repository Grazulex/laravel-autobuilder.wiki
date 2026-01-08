# Installation

This guide will help you install Laravel AutoBuilder in your Laravel application.

---

## Requirements

Before installing, make sure your environment meets the following requirements:

| Requirement | Version |
|-------------|---------|
| PHP | 8.2+ |
| Laravel | 10.x, 11.x |
| Node.js | 18+ (for development only) |

---

## Install via Composer

Install the package using Composer:

```bash
composer require grazulex/laravel-autobuilder
```

---

## Publish Assets

Publish the JavaScript and CSS assets for the visual editor:

```bash
php artisan vendor:publish --tag=autobuilder-assets
```

This will copy the assets to `public/vendor/autobuilder/`.

---

## Publish Migrations

Publish and run the database migrations:

```bash
php artisan vendor:publish --tag=autobuilder-migrations
php artisan migrate
```

This creates three tables:
- `autobuilder_flows` - Flow definitions
- `autobuilder_flow_runs` - Execution history
- `autobuilder_flow_run_logs` - Detailed execution logs

---

## Publish Configuration (Optional)

Publish the configuration file to customize the package behavior:

```bash
php artisan vendor:publish --tag=autobuilder-config
```

This will create `config/autobuilder.php` with all available options.

---

## Service Provider

The package uses Laravel's auto-discovery, so the service provider is automatically registered.

If you have disabled auto-discovery, add the service provider manually to `config/app.php`:

```php
'providers' => [
    // ...
    Grazulex\AutoBuilder\AutoBuilderServiceProvider::class,
],
```

---

## Setup Scheduler (For Scheduled Flows)

If you plan to use scheduled flows (with the `OnSchedule` trigger), you need to configure your server to run Laravel's scheduler every minute.

Add this cron entry to your server:

```bash
* * * * * cd /path-to-your-project && php artisan schedule:run >> /dev/null 2>&1
```

AutoBuilder automatically registers its `autobuilder:schedule-run` command with Laravel's scheduler.

See [Built-in Triggers - Scheduled](Built-in-Triggers#scheduled) for more details.

---

## Access the Editor

After installation, access the visual editor at:

```
http://your-app.test/autobuilder
```

You should see the AutoBuilder dashboard with no flows yet.

---

## Authentication

By default, the AutoBuilder routes use the `web` and `auth` middleware. You can customize this in the configuration file.

To use a custom authorization gate:

```php
// AppServiceProvider.php
use Illuminate\Support\Facades\Gate;

public function boot()
{
    Gate::define('access-autobuilder', function ($user) {
        return $user->isAdmin();
    });
}
```

---

## Verify Installation

Create a simple test flow:

1. Go to `/autobuilder`
2. Click "New Flow"
3. Give it a name like "Test Flow"
4. Add any trigger from the palette
5. Save the flow

If everything works, you're ready to go!

---

## Troubleshooting

### Assets not loading

If the visual editor shows a blank page:

```bash
php artisan vendor:publish --tag=autobuilder-assets --force
php artisan cache:clear
```

### Migration errors

If you encounter migration errors, ensure your database connection is configured correctly and the tables don't already exist.

### Routes not found

Clear the route cache:

```bash
php artisan route:clear
```

---

## Next Steps

- [Getting Started](Getting-Started) - Create your first automation flow
- [Configuration](Configuration) - Customize the package behavior

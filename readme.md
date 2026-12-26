# Taxi App — Ride Booking and Fleet Management

A legacy Laravel web application and API source for managing taxi/ride booking workflows, providers, dispatch operations and accounts. It includes separate administration, provider, dispatch and account interfaces, plus user and provider API routes. It does not contain a complete standalone rider or driver mobile application.

## Features represented in the source

- User and provider registration, authentication and profile management.
- Ride requests, cancellation, current and upcoming trips, scheduled ride and fare/ETA estimation flows.
- Admin/provider/dispatcher/account management, service types and vehicle/document administration.
- Trip ratings, disputes, lost-item requests, notifications, promotional codes and wallet-related workflows.
- Payment and real-time integration code; third-party integrations require separate sandbox configuration and compatibility verification.

The original project notes also identify surge pricing, Stripe card payments, provider daily targets and cancellation before pickup. Their end-to-end behaviour has not been verified in this documentation update.

## Technology

| Layer | Stack in this repository |
| --- | --- |
| Backend | Laravel 5.7, PHP (manifest: `>=7.1.3`), Composer |
| Authentication | Laravel Passport, Socialite, JWT and role/permission packages |
| Data | MySQL-compatible database, Eloquent models and migrations |
| Frontend | Blade, JavaScript, jQuery, Bootstrap Sass, Vue 2, Laravel Elixir / Gulp 3 |
| Real time | Express and Socket.IO; a separate legacy Node server |
| Tests | PHPUnit 7 (declared development dependencies) |

These manifest versions describe the historical implementation, not currently supported or recommended versions.

## Repository structure

| Path | Purpose |
| --- | --- |
| `app/` | Application models, controllers, services and middleware |
| `routes/` | Web, user/provider API, admin, dispatcher and account routing |
| `database/migrations/`, `database/seeds/` | Historical database definitions and seeders |
| `resources/views/` | Blade templates |
| `public/` | Web entry point and published frontend assets |
| `server.js` | Separate legacy real-time server source |
| `composer.json`, `composer.lock` | PHP dependencies |
| `package.json`, `yarn.lock`, `gulpfile.js` | Historical frontend and real-time dependencies |
| `tests/` | Basic PHPUnit test scaffold |

## Local installation (conditional)

**This checkout is not currently a complete, reproducible Laravel installation.** The checked-in entry points reference missing `bootstrap/autoload.php` and `bootstrap/app.php`, and no `.env.example` was found at the root. Obtain the matching, reviewed bootstrap files and a safe configuration template from the maintainer before attempting to run the application. Do not copy framework files from an arbitrary unrelated Laravel version.

1. Clone into a disposable development workspace.

   ```bash
   git clone https://github.com/abhaysingh7295/taxiapp.git
   cd taxiapp
   ```

2. Select a PHP/Composer environment compatible with the locked legacy dependencies, including the required PHP extensions (PDO with MySQL, OpenSSL, Mbstring, XML and other dependencies). Laravel 5.7 and its historical PHP/runtime dependencies are unsupported; use an isolated local environment only. A supported production runtime requires an upgrade.
3. Restore the missing reviewed bootstrap files and create a private local `.env` from a sanitized configuration template, using a fresh local database, dummy credentials and a loopback application URL. Ensure email, push, payment, map, socket and other external integrations are disabled or mocked.
4. Install the locked dependencies with scripts disabled while reviewing the application and verify compatibility. This is conditional on restoring the missing files and choosing a compatible environment.

   ```bash
   composer install --no-scripts
   ```

5. After reviewing startup and package-discovery behaviour, configure an application key and test database. Review every migration for compatibility before running it on the empty isolated database. Do not import production snapshots; use synthetic fixtures, and review seeders separately before running them.

   ```bash
   php artisan key:generate
   php artisan package:discover
   php artisan migrate
   ```

6. Ensure Laravel's local runtime directories are present and writable. Start the app bound to localhost only when setup is complete.

   ```bash
   php artisan serve --host=127.0.0.1 --port=8000
   ```

   Open `http://127.0.0.1:8000/`. If using a local web server instead, its document root must be `public/`.

### Optional assets and real-time service

The historical frontend assets use the committed Yarn lockfile and Gulp/Elixir build. Its declared scripts are `gulp --production` (production build) and `gulp watch` (development watch). Use a compatible isolated Node/Yarn environment and review old packages and scripts before installing or rebuilding. The separate `server.js` also references external infrastructure and dependencies not all declared in the manifest, so it needs review and local-only configuration before running; it is not required for an initial safe code review.

## Verification checklist (after prerequisites are restored)

- Verify Laravel starts without framework/configuration errors.
- Verify user/provider authentication and role restrictions with synthetic accounts.
- Exercise a synthetic fare estimate, ride request, trip status and cancellation.
- Verify administration, dispatch and account views with test records.
- Review migration integrity and run the existing PHPUnit scaffold through `vendor/bin/phpunit` using a separate test database.
- Test third-party integrations only against approved sandbox accounts after security review.

## Project status and deployment

This README is based on the checked-in routes, models, migration names and manifests. No dependency installation, database migration, live payment, real-time, security or end-to-end tests were executed. The documented workflow remains conditional on recovering the missing setup files, sanitizing data/configuration and resolving legacy dependency compatibility. No production readiness is claimed.

Before public deployment, upgrade supported PHP/Laravel/Node dependencies, review access control, webhook validation, payments, file uploads and data privacy; remove real records, sensitive configuration and obsolete tooling from the repository, and rotate any credentials that may have been exposed.

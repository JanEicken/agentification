---
name: laravel
description: "Develop Laravel and Lumen applications."
---

# Laravel

## Workflow

1. Inspect composer.json, framework version, routes and existing conventions.
2. Keep HTTP handling separate from complex business logic and use supported validation and authorization.
3. Use Eloquent relationships, eager loading, transactions and safe migrations.
4. Test behavior with existing PHPUnit or Pest setup and account for queues and config caching.

## Output

Framework-compatible implementation and tests.

## Constraints

Do not assume Laravel features exist in Lumen or add repositories for trivial Eloquent calls.

---
name: helm
description: "Package and deploy Kubernetes applications with Helm."
---

# Helm

## Workflow

1. Inspect chart version, dependencies and values conventions.
2. Use clear defaults and validate required values.
3. Lint and render templates for target environments.
4. Review upgrade impact and rollback options.

## Output

Chart changes and rendered manifest validation.

## Constraints

Do not put plaintext secrets in values or assume rollback reverses database changes.

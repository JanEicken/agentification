---
name: github-actions
description: "Build secure GitHub Actions workflows."
---

# Github Actions

## Workflow

1. Inspect existing triggers, runners and required checks.
2. Define jobs, dependencies, caching and artifact handling.
3. Scope permissions, prefer OIDC and pin third-party actions to trusted immutable revisions.
4. Validate workflow syntax and execution results.

## Output

Workflow changes and verification.

## Constraints

Do not expose secrets to untrusted pull request code or grant broad write permissions.

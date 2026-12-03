---
name: docker
description: "Build and troubleshoot containerized environments."
---

# Docker

## Workflow

1. Inspect runtime dependencies and existing Dockerfiles and Compose files.
2. Use pinned trusted images, appropriate multi-stage builds and least privilege.
3. Separate development mounts from immutable production images and configure health, storage and networking.
4. Validate builds, startup and integration without exposing secrets.

## Output

Docker configuration and verification.

## Constraints

Do not embed secrets, remove persistent volumes or install production dependencies at startup.

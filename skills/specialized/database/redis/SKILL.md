---
name: redis
description: "Use Redis for caching and transient coordination."
---

# Redis

## Workflow

1. Identify data lifetime, access pattern and durability needs.
2. Define key namespaces, TTLs and invalidation.
3. Choose atomic operations and account for eviction and failover.
4. Monitor memory and latency.

## Output

Redis design or implementation.

## Constraints

Do not treat cache data as durable by default or use unsafe global key scans in production.

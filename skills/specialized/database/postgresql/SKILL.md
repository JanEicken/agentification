---
name: postgresql
description: "Design and optimize PostgreSQL persistence."
---

# Postgresql

## Workflow

1. Inspect version, schema, constraints and access patterns.
2. Use appropriate types, indexes and transaction isolation.
3. Inspect query plans with safe EXPLAIN and representative data.
4. Plan migrations, locks and recovery.

## Output

Schema or query changes and performance evidence.

## Constraints

Do not run EXPLAIN ANALYZE on mutating queries or production workloads without authorization.

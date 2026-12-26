---
title: Databases
weight: 3
prev: /docs/infrastructure/monitoring/
next: /docs/infrastructure/storage/
---

## PostgreSQL

PostgreSQL clusters are managed by the [CloudNativePG operator](https://github.com/cloudnative-pg/cloudnative-pg).
Each application gets its own cluster, in its own namespace, reachable only by the workloads that need it.

### Disaster Recovery

A `CronJob` dumps each database every night, on a volume separate from the one the database runs on.

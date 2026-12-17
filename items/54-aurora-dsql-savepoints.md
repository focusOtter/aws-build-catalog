# Amazon Aurora DSQL savepoints

## What it is

**Available in all AWS Regions where Aurora DSQL is available, at no additional cost.** Aurora DSQL now supports the PostgreSQL commands `SAVEPOINT`, `ROLLBACK TO SAVEPOINT`, and `RELEASE SAVEPOINT`. You can undo part of a transaction after an error such as a unique-key violation without discarding earlier work. A transaction can have multiple savepoints, and you can roll back to the same savepoint more than once.

## Why it fits our stack

Prototype a batch roster import from a Next.js admin page through a CDK-managed API backed by Aurora DSQL. Set a savepoint before each insert. If a player is already on the roster, roll back that insert, report the duplicate, and continue importing valid rows in the same transaction.

## Gotchas

- **Retry the whole transaction on concurrency errors:** Savepoints do not recover from serialization failures (`40001`) or write conflicts detected at commit.
- **Releasing is not committing:** `RELEASE SAVEPOINT` removes the rollback marker without undoing its changes; the outer transaction still needs to commit. Rolling back to a savepoint removes any savepoints created after it.

## Official sources

- [AWS What's New: Amazon Aurora DSQL now supports savepoints](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-dsql-savepoints/)
- [`SAVEPOINT`](https://docs.aws.amazon.com/aurora-dsql/latest/userguide/savepoint-syntax-support.html)
- [`ROLLBACK TO SAVEPOINT`](https://docs.aws.amazon.com/aurora-dsql/latest/userguide/rollback-to-savepoint-syntax-support.html)
- [`RELEASE SAVEPOINT`](https://docs.aws.amazon.com/aurora-dsql/latest/userguide/release-savepoint-syntax-support.html)

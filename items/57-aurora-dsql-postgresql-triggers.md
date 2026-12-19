# Amazon Aurora DSQL PostgreSQL triggers

## What it is

**Available in all AWS Regions where Aurora DSQL is available, at no additional cost.** Aurora DSQL now supports PostgreSQL triggers that run a PL/pgSQL function automatically when an `INSERT`, `UPDATE`, or `DELETE` changes a table or view. Triggers can run before or after the operation, once per row or once per statement, and support `INSTEAD OF` triggers on views, `WHEN` conditions, `UPDATE OF` column lists, transition tables, and deferrable constraint triggers.

## Why it fits our stack

Prototype an order-status audit trail for a Next.js admin app backed by Aurora DSQL. The CDK-managed API keeps writing order updates normally, while an `AFTER UPDATE OF status` trigger records old and new statuses in an audit table without duplicating audit logic across route handlers or adding another application round trip.

## Gotchas

- **Constraint timing differs from intuition:** Aurora DSQL checks primary key and unique constraints at the end of the statement and foreign keys after row-level `AFTER` triggers, so do not write trigger logic that assumes those constraints already rejected the row.
- **Some PostgreSQL trigger forms are unsupported:** Trigger functions must use PL/pgSQL rather than C; `TRUNCATE` triggers are unsupported because Aurora DSQL does not support `TRUNCATE`; DDL event triggers are also unsupported.

## Official sources

- [AWS What's New: Amazon Aurora DSQL now supports PostgreSQL triggers](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-dsql-triggers/)
- [Triggers in Aurora DSQL](https://docs.aws.amazon.com/aurora-dsql/latest/userguide/working-with-triggers.html)
- [Supported SQL for Aurora DSQL](https://docs.aws.amazon.com/aurora-dsql/latest/userguide/working-with-postgresql-compatibility-supported-sql-features.html)

# Aurora DSQL foreign keys

## What it is

Aurora DSQL supports foreign keys on new and existing tables, with actions including `RESTRICT`, `CASCADE`, `SET NULL`, `SET DEFAULT`, and `NO ACTION`.

## Why it fits our stack

Evaluate DSQL behind a CDK-managed serverless API when the Next.js app needs relationships like teams and rosters enforced in the database.

## Gotchas

Concurrent writes can cause a serialization failure at commit. Retry failed transactions as AWS recommends.

## Official sources

- [Foreign key launch](https://aws.amazon.com/about-aws/whats-new/2026/08/aurora-dsql-foreign-key-constraints/)
- [Working with foreign keys](https://docs.aws.amazon.com/aurora-dsql/latest/userguide/working-with-foreign-key-constraints.html)

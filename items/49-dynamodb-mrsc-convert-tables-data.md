# DynamoDB global tables with MRSC conversion for tables with data

## What it is

**Generally available** in all 15 commercial AWS Regions where DynamoDB multi-Region strong consistency (MRSC) is supported. An existing single-Region DynamoDB table can now be converted into an MRSC global table whether it is empty or already contains data. DynamoDB retains the original table, creates either two additional replicas or one additional replica plus a DynamoDB-managed witness, and copies existing data while the original table continues serving non-transactional reads and writes. Once active, MRSC provides strongly consistent reads across Regions and a recovery point objective (RPO) of zero for acknowledged writes.

## Why it fits our stack

This removes the migration pipeline and traffic cutover that previously made strong multi-Region DynamoDB hard to adopt for an existing CDK-managed serverless application. It is directly relevant to globally available Next.js backends that store user profiles, inventory, order state, or other data where cross-Region consistency and zero-RPO failover matter more than the lowest write latency.

## Gotchas

- **Schema and feature prerequisites:** The table must be `ACTIVE`, TTL must be disabled, local secondary indexes are unsupported, and applications must not use `TransactWriteItems` or `TransactGetItems`; an in-flight transaction rolls back the conversion. Global secondary indexes are supported, but their reads remain eventually consistent.
- **Latency starts before conversion finishes:** Within minutes of acceptance, the original table takes on the higher write and strongly consistent read latency of the chosen Regions, while data copying can take hours. New replicas are not failover destinations until `ReplicaStatus` is `ACTIVE`; `TableStatus` returning to `ACTIVE` alone does not mean conversion is complete.
- **Topology and cost are fixed:** MRSC requires exactly three participating Regions—three replicas, or two replicas plus a witness—and replicas cannot be added later. Adding replicas to a table with data incurs restore charges in the new replica Regions, plus global-table write and storage charges in each replica Region; a witness does not incur replicated write-unit, storage, or replication data-transfer charges.

## Official sources

- [AWS What’s New: DynamoDB global tables with MRSC now support converting single-Region tables with data](https://aws.amazon.com/about-aws/whats-new/2026/12/dynamodb-mrsc-convert-tables-data/)
- [Converting a single-Region table to MRSC](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/global-tables-mrsc.html#global-tables-mrsc.conversion)
- [Tutorials: Creating DynamoDB global tables configured for MRSC](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/global-tables-mrsc.create.html)

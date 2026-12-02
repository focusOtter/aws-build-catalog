# Amazon Athena powered by DuckDB

## What it is

**Preview.** Athena runs DuckDB SQL as a managed, serverless query engine over data in Amazon S3 and the AWS Glue Data Catalog, including Apache Iceberg v3 tables. Eligible queries can use multiple workers. The Athena extension for DuckDB supports prototyping locally and running larger queries remotely; the Arrow streaming API and ADBC driver are available for consuming results.

## Why it fits our stack

Try it for a Next.js reporting or analytics view on Vercel or Amplify. Keep query submission and access control in the CDK-managed serverless backend. Benchmark representative queries in a separate DuckDB workgroup before changing an existing analytics workflow.

## Gotchas

- The preview is available in US East (N. Virginia and Ohio), US West (Oregon), Europe (Ireland), and Asia Pacific (Tokyo).
- Not all queries distribute: for example, queries that read files directly by S3 path run on one worker. The launch’s “up to 2x faster” and “up to 50% less” comparison is for large datasets against Athena engine version 3, not a guarantee.
- DuckDB workgroups use Athena-managed results by default, with automatic deletion after 24 hours. Check result storage and permissions before relying on results beyond that window.

## Official sources

- [AWS launch announcement](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-athena-now-powered-by-duckdb/)
- [Athena user guide: use DuckDB](https://docs.aws.amazon.com/athena/latest/ug/use-duckdb.html)
- [DuckDB query execution and worker selection](https://docs.aws.amazon.com/athena/latest/ug/duckdb-query-execution.html)
- [DuckDB query results and permissions](https://docs.aws.amazon.com/athena/latest/ug/duckdb-query-results.html)

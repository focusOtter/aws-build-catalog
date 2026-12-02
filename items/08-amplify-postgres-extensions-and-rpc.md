# Amplify Postgres extensions and RPC

## What it is

Migrations enable supported extensions such as `vector` (pgvector) and `postgis`. Call functions in the `public` schema via SDK RPC or HTTP.

## Why it fits our stack

Try vector search or location filtering in the PostgreSQL backend of an Amplify-hosted Next.js app before adding a separate CDK-managed service.

## Gotchas

Grant `EXECUTE` only to roles that should invoke the function. Keep row-level security helpers private if the app should not call them directly.

## Official sources

- [Amplify database extensions](https://docs.aws.amazon.com/amplify/latest/userguide/backend-extensions.md)
- [Call database functions](https://docs.aws.amazon.com/amplify/latest/userguide/backend-data-api-rpc.md)

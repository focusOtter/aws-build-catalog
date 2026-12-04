# Amplify Gen 3

## What it is

Amplify Gen 3 combines hosting with Next.js SSR and an optional backend with PostgreSQL 17, built-in auth, and a Data API. Built-in auth runs on managed Better Auth, not Cognito. It keeps users, sessions, and linked sign-in accounts in the backend branch’s PostgreSQL database (`auth."user"`, `auth.session`, and `auth.account`). An existing Cognito user pool is an optional sign-in provider, not a requirement. Its managed firewall uses AWS WAF.

## Why it fits our stack

Choose Amplify when the web app and app backend should deploy together. Use Amplify’s built-in sign-in and keep service-specific infrastructure in a separate CDK stack.

## Gotchas

- **Database branches start empty (docs-only).** Each backend branch gets its own PostgreSQL database, created as a new empty database (with migrations applied) rather than a copy of production. Bringing production data into a branch requires point-in-time restore (`RestoreBranch`), which creates a `production-<epoch>` branch that is only used when deployed with `--branch-arn`.
- **No standalone function resource (source-verified).** Gen 3 drops Gen 2’s `defineFunction` and CDK `backend.ts` layer. None of the 83 service API operations manages functions, Lambda triggers, or schedules: Next.js route handlers, server actions, and SSR are bundled into one managed Lambda compute (`NodeJs-24.x`, 250 MB limit) with no memory, timeout, concurrency, or schedule fields in the deployment manifest (`maxDuration` is declared in adapter types but never read). Only environment variables/secrets (`var`), VPC access (`network` connectors), the runtime IAM role, and startup/shutdown timeout env vars (`STARTUP_TIMEOUT_MS`, `SHUTDOWN_GRACE_PERIOD_MS`) are configurable.
- **S3 requires an existing bucket and has no event hooks (source-verified).** There is no Gen 2 `defineStorage` equivalent: `integration connect s3` links an existing bucket (`--id` or `--arn`) and never provisions one. The API has no S3 event, trigger, or notification hooks; wire upload notifications to Lambda or EventBridge outside Amplify (for example, in CDK).
- **Calling your own Lambdas requires `--role-permissions-mode full` (source-verified).** The CLI creates one IAM role per environment with `PowerUserAccess` (or accepts your own role ARN). Default `scoped` mode narrows runtime permissions to connected integrations via a session policy; `--role-permissions-mode full` exposes the role’s full permissions so server code can invoke your own Lambdas and other AWS services with the AWS SDK.
- **Plans and Regions (docs-only).** The monthly plan has allowances; an affected resource can pause when it reaches a limit. Eligible overages are optional. Check the launch’s supported Regions.

_Verification basis: `source-verified` items were confirmed from AWS CLI v2.43.2 `amplifygen3` Python modules, the `amplifygen3` (2025-09-18) service API model, and `@aws-amplifygen3/deployment-manifest`, `adapter-nextjs`, and `nodejs-server-runtime` (not deployed to the cloud). `docs-only` items come from AWS CLI v2.43.2 help/examples and official docs._

## Official sources

- [Amplify relaunch](https://aws.amazon.com/about-aws/whats-new/2026/11/reintroducing-aws-amplify-for-web-apps/)
- [PostgreSQL 17](https://docs.aws.amazon.com/amplify/latest/userguide/backend-postgres.md)
- [Backend architecture](https://docs.aws.amazon.com/amplify/latest/userguide/backend-how-it-works.md)
- [Built-in auth](https://docs.aws.amazon.com/amplify/latest/userguide/backend-auth.md)
- [PostgreSQL connection and auth tables](https://docs.aws.amazon.com/amplify/latest/userguide/backend-database-connect.md)
- [Managed firewall](https://docs.aws.amazon.com/amplify/latest/userguide/WAF-integration.md)
- [Plans and spend limits](https://docs.aws.amazon.com/amplify/latest/userguide/pricing.md)

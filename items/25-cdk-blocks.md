# CDK Blocks

## What it is

AWS CDK Blocks is a generally available extension to AWS CDK for TypeScript apps. A Block combines a CDK construct, a typed API and AWS runtime integration, and a local implementation. Deploy the backend as a CDK stack in your AWS account, or run the local implementations for development without an AWS account.

### Built-in Blocks and the AWS resources they use

| Block | What it provisions or uses on AWS |
| --- | --- |
| `Auth` | A Cognito user pool by default for user identity and sign-in. The built-in store can verify OIDC and OAuth sign-ins without a user pool. |
| `KVStore` | A DynamoDB table with optional secondary indexes for key-value and document storage. |
| `Database` | A PostgreSQL schema with migrations and transactions on Aurora DSQL by default; Aurora PostgreSQL Serverless v2 is an option when you need PostgreSQL features such as row-level security. |
| `FileBucket` | An S3 bucket for file uploads and downloads using presigned URLs. |
| `Realtime` | A shared API Gateway WebSocket API and a DynamoDB table for connections. It uses API Gateway, not AppSync Events. |
| `AsyncJob` | An SQS queue and dead-letter queue plus a Lambda consumer by default, or a container consumer. Optional status tracking adds a DynamoDB table. |
| `CronJob` | An EventBridge Scheduler schedule, backed by Lambda by default, for recurring work. |
| `Compute` | Selects Lambda serverless compute or Fargate containers for supported workloads. |
| `Agent` | A Bedrock AgentCore Runtime for the agent loop, with streaming over a Realtime WebSocket. |
| `KnowledgeBase` | A Bedrock knowledge base for document ingestion and retrieval, with embeddings stored in S3 Vectors. |
| `EmailClient` | Sends transactional email through SES; verify a sender identity before deploying. |
| `AppSetting` | An SSM Parameter Store parameter for a non-sensitive setting. |
| `Secret` | A Secrets Manager secret, or a wrapper for an existing one; read-only at runtime by default. |
| `Metrics` | Emits custom metrics to CloudWatch via Embedded Metric Format. |
| `Logger` | Sends structured JSON logs to CloudWatch Logs. |
| `Tracer` | Records traces in X-Ray and enables active tracing for app compute Lambda functions by default. |
| `Dashboard` | Provisions a CloudWatch dashboard with health and logs sections per compute and optional traces and custom metrics. |
| `Hosting` | A CDK-layer construct that serves static assets from S3 through CloudFront by default, with Lambda for SSR and optional WAF. |

## Why it fits our stack

- **Keep Next.js on Vercel or Amplify:** Have the frontend call a Blocks API deployed in AWS. Use `BlocksBackend` to add it to an existing CDK stack, or `BlocksStack` to deploy it separately. AWS documents an Amplify Gen 2 integration; do not assume that scaffold applies to Gen 3.
- **Host Next.js through CDK instead:** The `Hosting` construct detects Next.js and supports SSR. Its default CloudFront front door can also proxy a Blocks API under the same domain. AWS documents Lambda Web Functions as an opt-in SSR compute option requiring the default CloudFront front door and a supported Region.

## Choosing blocks for this stack

- Start with `AsyncJob` for a TypeScript background worker or `CronJob` for scheduled work. `AsyncJob` handles retries and dead-letter routing instead of making the app implement them.
- Use `KVStore` for key-based app records, `Database` for relational queries, and `Realtime` for a new typed WebSocket channel. Keep an existing AppSync Event API in plain CDK if the app already relies on it.
- Use Blocks where the built-in resource and runtime behavior fit. Keep plain CDK constructs for resources without a Block, workloads in another language, or settings you need to control yourself. Where a Block supports `fromExisting`, try wrapping an existing resource rather than reprovisioning it.

## Gotchas

- Local development needs Node.js 22 or later; AWS runs the app on Node.js 24. Blocks code shares one IAM execution role. Use a permissions boundary if you need to cap that role, or separate workloads requiring their own roles.
- Keep API responses within about 29 seconds. Put longer background work in `AsyncJob`; AWS recommends a container for jobs over 15 minutes. `Realtime` and `RawRoute` stay on the app’s default compute.
- Test on a deployed sandbox as well as locally. The Dashboard route, sign-in through Cognito providers, and KnowledgeBase sources in S3 require a deployed stack.
- Use the `cdk` condition when synthesizing from an existing CDK app; otherwise imports resolve to local implementations. Keep stateful Block IDs stable: changing an Auth Block ID or scope can replace the user pool.
- For Next.js, check front-door support before deviating from the default: AWS documents middleware only behind CloudFront and rejects the ALB and stacked front doors for the streaming Next.js server.

## Official sources

- [AWS CDK Blocks general availability](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-cdk-blocks-ga/)
- [CDK Blocks reference](https://docs.aws.amazon.com/cdk/blocks/devguide/building-blocks-reference.html)
- [Choosing AWS CDK Blocks](https://docs.aws.amazon.com/cdk/blocks/devguide/choosing-blocks.html)
- [CDK Blocks for existing apps](https://docs.aws.amazon.com/cdk/blocks/devguide/existing-apps.html)
- [Integrating with existing AWS infrastructure](https://docs.aws.amazon.com/cdk/blocks/devguide/existing-infrastructure.html)
- [Authentication](https://docs.aws.amazon.com/cdk/blocks/devguide/bb-authentication.html)
- [Data storage](https://docs.aws.amazon.com/cdk/blocks/devguide/bb-data-storage.html)
- [Realtime and async](https://docs.aws.amazon.com/cdk/blocks/devguide/bb-realtime-async.html)
- [AI](https://docs.aws.amazon.com/cdk/blocks/devguide/bb-ai.html)
- [Communication](https://docs.aws.amazon.com/cdk/blocks/devguide/bb-communication.html)
- [Configuration](https://docs.aws.amazon.com/cdk/blocks/devguide/bb-configuration.html)
- [Observability](https://docs.aws.amazon.com/cdk/blocks/devguide/bb-observability.html)
- [Hosting and front-door options](https://docs.aws.amazon.com/cdk/blocks/devguide/bb-hosting.html)

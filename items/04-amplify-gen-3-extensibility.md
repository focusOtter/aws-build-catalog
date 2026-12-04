# Amplify Gen 3 extensibility

## What it is

Documented paths include first-party and custom integrations, Lambda deployments with AWS SAM, scheduled Lambda jobs via EventBridge Scheduler, outbound VPC connectivity, and Gen 3 hosting with a Gen 2 backend.

## Why it fits our stack

Keep Next.js in Amplify and independently owned services in CDK. Gen 3 has no CDK `backend.ts` layer or standalone function resource (source-verified), so integrating with a separate CDK stack is the path for custom Lambda functions, buckets, and event-driven workflows.

## Gotchas

- **No function resource or CDK layer (source-verified).** Unlike Gen 2’s `defineFunction`, Gen 3 exposes no function, trigger, or schedule API operations. Server code is bundled into a single managed Lambda compute (`NodeJs-24.x`) where only env vars/secrets, VPC network connectors, the runtime IAM role, and startup/shutdown timeout env vars are configurable (no memory, timeout, concurrency, or schedule knobs). Separate Lambdas must be deployed outside Amplify (for example, in CDK or via the SAM workflow below).
- **S3 integration requires an existing bucket and has no event hooks (source-verified).** `integration connect s3` links an existing bucket (`--id` or `--arn`) and never creates it. The API has no S3 event or notification hooks; configure S3-to-Lambda or EventBridge notifications in CDK outside Amplify.
- **IAM and `--role-permissions-mode full` (source-verified).** Custom integrations pass env vars/ARN and grant no AWS permissions themselves. Default `scoped` mode restricts the runtime to connected first-party integrations via a session policy; `--role-permissions-mode full` exposes the full environment role (`PowerUserAccess` on the CLI-managed role, or a custom role ARN you supply) so server code can call your own Lambdas and other AWS services via the AWS SDK.
- **SAM workflow (docs-only).** The documented SAM workflow deploys the functions separately after Amplify.

_Verification basis: `source-verified` items were confirmed from AWS CLI v2.43.2 `amplifygen3` source, the `amplifygen3` (2025-09-18) API model, and `@aws-amplifygen3/*` npm packages (not deployed to the cloud). `docs-only` items come from official AWS docs._

## Official sources

- [First-party integrations](https://docs.aws.amazon.com/amplify/latest/userguide/integrations-first-party.md)
- [Custom integrations](https://docs.aws.amazon.com/amplify/latest/userguide/integrations-custom.md)
- [SAM Lambda deployment](https://docs.aws.amazon.com/amplify/latest/userguide/backend-lambda-deploy.md)
- [EventBridge scheduling](https://docs.aws.amazon.com/amplify/latest/userguide/backend-lambda-schedule.md)
- [Outbound VPC connectivity](https://docs.aws.amazon.com/amplify/latest/userguide/customize-your-app-vpc.md)
- [Amplify Gen 2 backend](https://docs.aws.amazon.com/amplify/latest/userguide/build-with-amplifygen3-amplify-gen2-backend.md)

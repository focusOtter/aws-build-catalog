# Amplify Gen 3 extensibility

## What it is

Documented paths include first-party and custom integrations, Lambda deployments with AWS SAM, scheduled Lambda jobs via EventBridge Scheduler, outbound VPC connectivity, and Gen 3 hosting with a Gen 2 backend.

## Why it fits our stack

Keep Next.js in Amplify and independently owned services in CDK. No Gen 3 CDK override was verified in these docs; integration with a separate stack is the path to try.

## Gotchas

Custom integrations require `full` role permissions mode and grant no permissions. The documented SAM workflow deploys the functions separately after Amplify.

## Official sources

- [First-party integrations](https://docs.aws.amazon.com/amplify/latest/userguide/integrations-first-party.md)
- [Custom integrations](https://docs.aws.amazon.com/amplify/latest/userguide/integrations-custom.md)
- [SAM Lambda deployment](https://docs.aws.amazon.com/amplify/latest/userguide/backend-lambda-deploy.md)
- [EventBridge scheduling](https://docs.aws.amazon.com/amplify/latest/userguide/backend-lambda-schedule.md)
- [Outbound VPC connectivity](https://docs.aws.amazon.com/amplify/latest/userguide/customize-your-app-vpc.md)
- [Amplify Gen 2 backend](https://docs.aws.amazon.com/amplify/latest/userguide/build-with-amplifygen3-amplify-gen2-backend.md)

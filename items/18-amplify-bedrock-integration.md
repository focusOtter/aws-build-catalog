# Amplify Bedrock integration

## What it is

The first-party Amplify integration grants permissions for Bedrock model inference, including Converse. This is Bedrock Runtime, not AgentCore.

## Why it fits our stack

Use a Next.js route handler on Amplify to call a pinned model and keep other service infrastructure in CDK.

## Gotchas

Pin the model or inference profile to limit what the app can call. Amplify does not request model access on your behalf.

## Official sources

- [Amplify Amazon Bedrock integration](https://docs.aws.amazon.com/amplify/latest/userguide/integrations-amazon-bedrock.md)
- [Amplify server code](https://docs.aws.amazon.com/amplify/latest/userguide/backend-server-code.md)

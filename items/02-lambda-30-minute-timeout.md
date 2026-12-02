# Lambda 30-minute timeout

## What it is

Lambda Event Functions can be configured for 1,800 seconds (30 minutes). Managed Instances have a separate 90-minute limit for eligible asynchronous and event-source-mapping invocations.

## Why it fits our stack

Use a CDK-managed serverless worker for a longer operation so a Next.js request from Vercel or Amplify need not wait for it.

## Gotchas

A synchronous caller can stop waiting before the function times out. For SQS, increase queue visibility timeout before raising function timeout.

## Official sources

- [Lambda Event Function timeout](https://docs.aws.amazon.com/lambda/latest/dg/configuration-timeout.html)

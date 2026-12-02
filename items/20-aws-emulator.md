# AWS Emulator

## What it is

AWS Emulator handles SDK and CLI calls locally without an AWS account. AWS publishes a fidelity report for API behavior.

## Why it fits our stack

Use it for quick feedback on the AWS code behind Next.js, such as service calls to S3 or SQS, before testing the CDK deployment in AWS.

## Gotchas

Coverage varies by API. Check the fidelity report and retain cloud tests for authorization and actual service behavior.

## Official sources

- [AWS Emulator overview and FAQ](https://aws.amazon.com/products/developer-tools/emulator/)

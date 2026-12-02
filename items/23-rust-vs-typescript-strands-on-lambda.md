# Rust vs. TypeScript Strands agent on Lambda

## What it is

**Proposed demo.** Deploy equivalent Rust and TypeScript Strands Harness agents as Lambda functions. Start with the published arm64, 1,024 MB, and Amazon Nova on Bedrock setup. Hold prompts, model, tools, and tasks constant.

## Why it fits our stack

Deploy the pair via CDK and display the comparison in Next.js on Vercel or Amplify.

## Gotchas

Separate Lambda `Init Duration` from total latency, report cold and warm samples separately, and check quality as well as speed. The published 50 ms Rust median is a reference, not a result for this demo.

## Official sources

- [Strands benchmark setup](https://strandsagents.com/blog/strands-agents-rust-harness-sdk/)
- [Lambda Rust runtime](https://docs.aws.amazon.com/lambda/latest/dg/lambda-rust.html)
- [Lambda Node.js runtimes](https://docs.aws.amazon.com/lambda/latest/dg/lambda-nodejs.html)
- [Lambda CloudWatch invocation reports](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs-view.html)
- [AWS CDK](https://docs.aws.amazon.com/cdk/v2/guide/home.html)

# Amazon Ergo

## What it is

Ergo is an open-weight mixture-of-experts model with 1.1 trillion total parameters and 55 billion active per token. Amazon offers it on Bedrock.

## Why it fits our stack

Try Bedrock inference behind a CDK-managed serverless API for a Next.js frontend before evaluating self-hosting.

## Gotchas

Review the weights license before self-hosting. Measure latency, price, and task quality on your own workload rather than relying on published benchmarks.

## Official sources

- [Amazon Ergo model details and license](https://www.aboutamazon.com/amazon-ergo)

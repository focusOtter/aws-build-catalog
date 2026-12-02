# Strands in Rust

## What it is

The Strands Harness and Harness SDK for Rust launched in developer preview. Strands measured a 50 ms median cold start over 100 runs on arm64 Lambda with 1,024 MB and Amazon Nova on Bedrock.

## Why it fits our stack

Consider Rust for a latency-sensitive CDK-managed agent function behind Next.js and run the comparison demo before replacing TypeScript.

## Gotchas

50 ms is a measured cold start, not an SLA or total request latency. Plan for preview API changes and benchmark what you actually ship.

## Official sources

- [Strands Rust Harness and Harness SDK](https://strandsagents.com/blog/strands-agents-rust-harness-sdk/)
- [Lambda Rust runtime](https://docs.aws.amazon.com/lambda/latest/dg/lambda-rust.html)

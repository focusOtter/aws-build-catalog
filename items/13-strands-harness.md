# Strands harness

## What it is

Strands harness is an open-source, assembled general-purpose agent built on the Strands Harness SDK. Its defaults include prompt caching and context management.

## Why it fits our stack

Prototype behind a serverless API that Next.js on Vercel or Amplify can call instead of implementing the agent loop in the frontend.

## Gotchas

Default context management can truncate long tool results. Measure cost and task quality before assuming published benchmarks hold for the app.

## Official sources

- [Introducing Strands harness](https://strandsagents.com/blog/introducing-strands-harness/)

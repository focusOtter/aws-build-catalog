# AgentCore payments

## What it is

AgentCore payments connects shopping agents with providers such as Stripe. It requires buyer approval of the exact items and total and retains a signed record of the approval.

## Why it fits our stack

Prototype checkout in a Next.js chat on Vercel or Amplify, with payment-provider credentials kept out of the UI.

## Gotchas

The provider serves the payment form and moves funds. The merchant remains the merchant of record and keeps its existing fraud and dispute processes.

## Official sources

- [AWS AgentCore payments launch](https://aws.amazon.com/about-aws/whats-new/2026/11/agentcore-payments-agentic-e-commerce/)

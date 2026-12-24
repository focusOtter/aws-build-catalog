# Roll out third-party guardrails for AI agents in Amazon Bedrock AgentCore

## What it is

**AWS Machine Learning Blog walkthrough for an existing feature.** The [launch entry](31-agentcore-third-party-guardrails.md) covers what AgentCore Policy supports. This walkthrough shows how to reuse an existing provider profile for a support agent behind AgentCore Gateway: register the provider, write a Cedar policy that checks matching prompts, and review the policy in log-only mode before enabling enforcement.

## Why it fits our stack

Prototype with a Next.js support UI and a CDK-managed backend that invokes the agent through AgentCore Gateway. Use synthetic prompts with known expected outcomes and check CloudWatch for would-allow and would-deny decisions before switching to enforce mode. The UI and the agent don’t need to call the provider directly.

## Gotchas

- **A forbid rule doesn’t grant access:** AgentCore Policy denies by default. Start with a permit scoped to the principals and target that need access, then add the guardrail check as a forbid rule.
- **Coverage depends on the request path:** The policy only checks traffic routed through the associated gateway that matches the actions and data paths in the policy. Verify those matches before turning on enforcement.
- **Test provider failures before rollout:** In enforce mode, a timeout or provider error denies the request. Enable gateway tracing to see policy decisions and per-provider guardrail latency.

## Official sources

- [AWS Machine Learning Blog: Bring third-party guardrails to your AI agents in Amazon Bedrock AgentCore](https://aws.amazon.com/blogs/machine-learning/bring-third-party-guardrails-to-your-ai-agents-in-amazon-bedrock-agentcore/)

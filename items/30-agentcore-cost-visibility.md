# AgentCore agent and fleet cost visibility

## What it is

**Preview.** AgentCore Observability shows estimated spend by agent, session, trace, and span, broken down across model inference, compute, memory, gateway, and tools. AWS Agent Registry’s fleet view aggregates cost and usage for AgentCore Runtime agents across AWS accounts. Publish cost metrics to Amazon CloudWatch if you want threshold alarms.

## Why it fits our stack

Monitor the CDK-managed AgentCore backend independently of where Next.js is hosted. Start with a single agent and use trace-level estimates to see which steps cost the most; consider the fleet view once agents span accounts.

## Gotchas

- Estimates use public price-list rates and telemetry; they are not your bill and do not reflect discounts. Earlier work is not backfilled after setup. Use AWS Cost Explorer or the Cost and Usage Report for billed amounts.
- Cost metrics are off by default and incur CloudWatch charges when enabled. The organization-wide fleet view requires CloudWatch Logs centralization into the registry account.
- AWS lists both cost visibility previews in US West (Oregon) and US East (N. Virginia and Ohio).

## Official sources

- [AWS launch announcement](https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-agent-fleet-cost-visibility/)
- [AgentCore Observability cost visibility](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/acv-about-agent-cost-visibility.html)
- [Publish cost as CloudWatch metrics](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/acv-turn-on-cost-metrics.html)
- [Fleet cost and usage in AWS Agent Registry](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/registry-cost-observability.html)

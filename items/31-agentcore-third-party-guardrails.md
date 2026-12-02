# AgentCore Policy third-party guardrails

## What it is

**Generally available.** AgentCore Policy can call a supported third-party guardrail to evaluate selected prompts, responses, or tool interactions. The provider returns a detection result; your AgentCore policy makes the final allow or deny decision. You can combine partner checks with Amazon Bedrock Guardrails.

## Why it fits our stack

Keep the Next.js UI on Vercel or Amplify and put checks in the AgentCore policy layer of the CDK-managed backend rather than duplicating enforcement in the UI and agent code. Start with one sensitive interaction and verify both allowed and denied cases.

## Gotchas

- Bring your provider account and credentials. Store the provider API key in AgentCore Identity, register the provider on the policy engine, and check which detectors or profiles it supports.
- The check sends the selected content to the provider. Review its terms and data handling. Checks fail closed if the provider cannot return a result; test provider errors and monitor latency and decisions in CloudWatch.
- AWS lists availability in Regions that support AgentCore Policy, excluding AWS GovCloud.

## Official sources

- [AWS launch announcement](https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-policy-3-p-guardrails/)
- [AgentCore third-party guardrail providers](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/policy-third-party-guardrails.html)
- [Guardrail checks in AgentCore policies](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/policy-guardrails-in-policies.html)
- [AgentCore supported AWS Regions](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/agentcore-regions.html)

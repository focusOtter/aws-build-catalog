# AWS Greenlight and Trust in Depth for AI agents

## What it is

**Preview.** AWS Greenlight starts from deny by default, uses AI to draft rules from procedures, security standards, and recorded tool calls, and uses automated reasoning to check what those rules allow in combination. In AWS's Trust in Depth model, Greenlight helps scope the job, [IAM for agents](34-iam-agent-and-workload-identity.md) identifies who acted, AgentCore Gateway or Strands Box enforces approved rules, and CloudWatch Omni traces and CloudTrail records provide evidence of what happened.

## Why it fits our stack

Prototype a rebooking agent behind a Next.js dashboard on Vercel or Amplify, with mock reservation tools in a CDK-managed backend exposed only through AgentCore Gateway. Try one rule: deny cancellation until every passenger is confirmed on the replacement flight. Show the denied cancel-first attempt and the allowed cancellation after confirmation.

## Gotchas

- **Greenlight does not enforce policies itself:** Route calls through the AgentCore Gateway policy engine or Strands Box so the agent cannot bypass the approved rules.
- **Review policy changes:** Greenlight shows scenarios and recorded calls a proposed rule would block. Review those effects before approving the rule; when the agent gains new tools, use fresh traces to review proposed updates.
- **Only precise requirements become rules:** A rule can require confirmation for every passenger before cancellation; it cannot define whether a traveler was treated with care. Keep that in evaluations and human review.

## Official sources

- [AWS Machine Learning Blog: Trust in Depth at work: Let agents do more, on your terms](https://aws.amazon.com/blogs/machine-learning/trust-in-depth-at-work-let-agents-do-more-on-your-terms/)
- [AWS Greenlight](https://aws.amazon.com/greenlight/)

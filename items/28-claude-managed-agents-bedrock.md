# Claude Managed Agents for Amazon Bedrock

## What it is

**Preview.** Bedrock runs the Claude agent loop and keeps conversation state across messages in a session via four building blocks—**Agent** (versioned model/instructions/tools), **Environment** (AgentCore Runtime or self-hosted compute), **Session**, and **Events** (streamed or listed progress)—with built-in prompt caching and mid-run steering/interrupts. The tool runner executes tools separately in an AgentCore Runtime sandbox in your AWS account (with optional AWS PrivateLink and AgentCore Gateway integration) or in an environment you host. The API follows the Claude API but authenticates with IAM and Signature Version 4 instead of an Anthropic API key.

## Why it fits our stack

Keep the Next.js UI on Vercel or Amplify and try a CDK-managed serverless API that creates sessions and reports their progress. Start with one multi-step workflow, such as processing documents and producing a report, and test it with a restricted session role.

## Gotchas

- The preview API, IAM action names, and endpoints may change. Review the supported Regions and preview limits, and configure the agent’s model with a Bedrock inference profile ID (`us.`, `eu.`, or `global.`, such as `us.anthropic.claude-sonnet-5-5`). Create calls are not idempotent; check for an existing agent or session before retrying a create.
- The agent session acts as its configured IAM role, not as the signed-in app user. Restrict which files, networks, and credentials the tool runner can reach.
- Claude Managed Agents has no additional charge during preview, but Claude model usage and the AWS resources the agent uses (AgentCore Runtime, S3) are billed—and Amazon ECR storage for the tool runner image plus CloudWatch Logs storage accrue charges even while no session is running, until deleted. Anthropic’s content is subject to the terms for Anthropic models on Bedrock.

## Official sources

- [AWS launch announcement](https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/)
- [AWS Machine Learning Blog: Introducing Claude Managed Agents for Amazon Bedrock (preview)](https://aws.amazon.com/blogs/machine-learning/introducing-claude-managed-agents-for-amazon-bedrock-preview/)
- [Bedrock user guide: Claude Managed Agents](https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock.html)
- [Preview availability and limitations](https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-limitations.html)
- [Sample repository (`aws-samples/anthropic-on-aws`)](https://github.com/aws-samples/anthropic-on-aws/tree/main/claude-managed-agents-for-amazon-bedrock)

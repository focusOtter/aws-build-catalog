# Claude Managed Agents for Amazon Bedrock

## What it is

**Preview.** Bedrock runs the Claude agent loop and keeps conversation state across messages in a session. The tool runner executes tools separately, in an AgentCore Runtime sandbox in your AWS account or in an environment you host. AWS documents IAM and Signature Version 4 for API access instead of an Anthropic API key.

## Why it fits our stack

Keep the Next.js UI on Vercel or Amplify and try a CDK-managed serverless API that creates sessions and reports their progress. Start with one multi-step workflow, such as processing documents and producing a report, and test it with a restricted session role.

## Gotchas

- The preview API, IAM action names, and endpoints may change. Review the supported Regions and preview limits. Create calls are not idempotent; check for an existing agent or session before retrying a create.
- The agent session acts as its configured IAM role, not as the signed-in app user. Restrict which files, networks, and credentials the tool runner can reach.
- Claude Managed Agents has no additional charge during preview, but Claude model usage and the AWS resources the agent uses are still billed. Anthropic’s content is subject to the terms for Anthropic models on Bedrock.

## Official sources

- [AWS launch announcement](https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/)
- [Bedrock user guide: Claude Managed Agents](https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock.html)
- [Preview availability and limitations](https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-limitations.html)

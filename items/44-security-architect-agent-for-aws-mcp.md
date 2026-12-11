# Security Architect Agent for AWS (SA3) MCP server

## What it is

**Open-source MCP server (`awslabs/security-architect-agent`)** that connects AI coding assistants (such as Kiro or Claude Code) to your AWS Organization so they can assess live configurations against the **AWS Security Reference Architecture (AWS SRA)**—inspecting AWS Organizations, GuardDuty, Security Hub CSPM, AWS Config, and CloudTrail—and generate prioritized, agile remediation plans (epics, user stories, acceptance criteria, and definitions of done) grounded in an AWS SRA knowledge base.

## Why it fits our stack

Complements our CDK and multi-account AWS work by letting an AI coding agent audit real AWS account posture directly from the IDE, track drift locally across runs, and turn security gaps into structured implementation tickets without manually cross-referencing SRA guidance.

## Gotchas

- **Multi-account CloudFormation setup:** Requires a delegated-administrator Security Tooling account (`SraAgentOperatorRole`) plus a management-account StackSet (`SraAgentCustomerRoleOrg`) that deploys read-only `SraAgentCustomerRole` across member accounts. By default (`pIncludeManagementAccountRole=false`), SA3 does not deploy a role in the management account and marks management-account checks as not assessed.
- **Optional knowledge base costs and Region requirements:** Assessment stacks incur no ongoing charges, but generating full implementation plans requires deploying `SraAgentKnowledgeBase` in a Region supporting **Amazon Bedrock Knowledge Bases, Amazon Titan Text Embeddings V2, Amazon S3 Vectors, and Amazon Bedrock Guardrails**, and re-running `scripts/upload_corpus.py` after each release.
- **Temporary credentials via `AWS_PROFILE`:** Install with `uv tool install`, register the binary by absolute path, and configure an `~/.aws/config` profile that assumes the operator role from your own identity (e.g., IAM Identity Center) rather than static keys.

## Official sources

- [AWS Security Blog: Introducing Security Architect Agent for AWS (SA3)](https://aws.amazon.com/blogs/security/introducing-security-architect-agent-for-aws-an-mcp-server-for-aws-sra-alignment/)
- [Security Architect Agent for AWS on GitHub (`awslabs/security-architect-agent`)](https://github.com/awslabs/security-architect-agent)
- [AWS Security Reference Architecture (AWS SRA) Prescriptive Guidance](https://docs.aws.amazon.com/prescriptive-guidance/latest/security-reference-architecture/introduction.html)

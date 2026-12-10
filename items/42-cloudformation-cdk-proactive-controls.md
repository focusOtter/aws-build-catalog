# AWS managed proactive controls in CloudFormation and CDK

## What it is

**Generally available at no additional charge** in all AWS Regions supporting CloudFormation (except China Regions). AWS CloudFormation and AWS CDK now provide 88 AWS managed proactive controls (`AWS::Controls::*` CloudFormation Hooks) for data protection and business continuity—plus optional security and compliance controls—that inspect stack operations and change sets before any resource changes. In-use controls check live account activity (for example, `AWS::Controls::DynamoDBTableInUseRemoved` checks DynamoDB reads/writes over the last 24 hours) and run in `Warn` (default on every account), `Fail`, or `Disabled` mode across CloudFormation, AWS CDK (`cdk deploy`), and AWS SAM.

## Why it fits our stack

Because our backends are managed in AWS CDK and often refactored or cleaned up by AI coding agents, enabling `Fail` mode on critical data-protection controls stops an agent or CI/CD pipeline from accidentally deleting live stateful resources (like DynamoDB tables or queues) that aren’t referenced in the repo anymore, without writing or maintaining custom CloudFormation Hooks.

## Gotchas

- **Lock down `DisableValidation` overrides:** By default, any IAM role that can create or update a stack can bypass a `Fail` control by passing `DisableValidation`. Attach an IAM policy (or Organizations SCP) denying `cloudformation:CreateStack`, `cloudformation:UpdateStack`, and `cloudformation:CreateChangeSet` when `cloudformation:DisableValidation` is `true` on pipeline and AI agent roles, leaving overrides only for break-glass/human roles.
- **Required read permissions:** In-use controls evaluate live activity using the stack execution role (for example, `cloudwatch:GetMetricData`, `iam:GetRole`). If the role lacks those permissions, a `Fail` control blocks the operation and names the missing permission, while a `Warn` control lets the update proceed.
- **Default is `Warn` and `Retain` bypasses findings:** Controls start in `Warn` mode account-wide (which does not stop direct updates unless switched to `Fail` via `set-type-configuration`, the Hooks console, or StackSets across OUs). Resources with `DeletionPolicy` or `UpdateReplacePolicy` set to `Retain` produce no finding.

## Official sources

- [AWS DevOps Blog: Guardrails for AI agents — AWS managed proactive controls in CloudFormation and CDK](https://aws.amazon.com/blogs/devops/guardrails-for-ai-agents-aws-managed-proactive-controls-in-cloudformation-and-cdk/)
- [Data protection and business continuity controls (CloudFormation Hooks User Guide)](https://docs.aws.amazon.com/cloudformation-cli/latest/hooks-userguide/aws-managed-proactive-controls.html)
- [Proactive controls with CloudFormation Hooks](https://docs.aws.amazon.com/cloudformation-cli/latest/hooks-userguide/proactive-controls-hooks.html)

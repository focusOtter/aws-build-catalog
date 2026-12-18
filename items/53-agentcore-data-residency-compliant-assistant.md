# Build a data-residency-compliant AI assistant with Amazon Bedrock AgentCore

## What it is

**Architecture walkthrough with companion code, not a new managed feature.** A natural language assistant answers questions from a live database while every step that processes prompts, model output, or query results runs in one AWS Region. A Strands agent on Lambda uses AgentCore Gateway for database query tools and AgentCore Memory for conversation history, with Amazon Bedrock called through a base model ID (no cross-Region inference profile) so inference stays in the invocation Region. The walkthrough uses an Indian rooftop-solar subsidy program in ap-south-1 as its example, with fully synthetic sample data, and adapts to other geographies such as EU data-protection rules.

## Why it fits our stack

The companion repository ships CDK deployment scripts and synthetic sample data, and the sample UI is already Amplify Hosting behind CloudFront and AWS WAF — close to the Next.js on Amplify default. The backend is CDK-managed Lambda, API Gateway, Aurora PostgreSQL, and Secrets Manager, so the residency controls can be reused as a starting point for any build where a customer asks where their data is processed, swapping the sample schema for real tables.

## Gotchas

- **Residency is layered, not one switch:** The design uses five controls together — in-Region on-demand invocation with a base model ID, an IAM policy that excludes inference profile ARNs, a cold-start residency guard that fails loudly if a cross-Region profile ID is configured, network isolation for database access, and regional endpoints for every service call. An optional Organizations SCP can deny `bedrock:InvokeModel` on inference-profile resources as an account-level backstop.
- **Not every model supports in-Region invocation:** Some models are available only through inference profiles. Confirm `ON_DEMAND` support with `aws bedrock list-foundation-models` in the target Region before deploying; the architecture doesn't depend on a specific model, so the model ID can change without redesigning it.
- **The sample API is not production-ready:** The API Gateway endpoint has no authorizer so the demo is quick to try — don't use it as-is in production. The post also suggests tightening outbound rules on the Lambda security group and moving the Agent Lambda into private subnets with interface VPC endpoints after confirming endpoint availability.
- **Governed text-to-SQL limits blast radius:** The Tool Lambda is the only component with database credentials, uses a read-only role, validates requests against an allowlist, and builds parameterized SELECT queries — code, not the model, decides what data can be reached.

## Official sources

- [AWS Security Blog: Build a data-residency-compliant AI assistant with Amazon Bedrock AgentCore](https://aws.amazon.com/blogs/security/build-a-data-residency-compliant-ai-assistant-with-amazon-bedrock-agentcore/)
- [Companion repository (`aws-samples/sample-data-residency-chatbot-with-bedrock-agentcore`)](https://github.com/aws-samples/sample-data-residency-chatbot-with-bedrock-agentcore)
- [Amazon Bedrock AgentCore Gateway](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway.html)
- [Securing Amazon Bedrock cross-Region inference: Geographic and global](https://aws.amazon.com/blogs/security/securing-amazon-bedrock-cross-region-inference-geographic-and-global/)

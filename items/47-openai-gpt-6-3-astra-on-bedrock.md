# OpenAI GPT-6.3 Astra on Amazon Bedrock

## What it is

**Generally available** on Amazon Bedrock. OpenAI GPT-6.3 Astra is the successor to GPT-6.2 Astra—a flagship model designed for complex coding, visual design, codebase investigation, data/document analysis, and multi-revision professional work with fewer instructions and improved token efficiency. Available through the Bedrock console and supported Bedrock APIs with AWS IAM governance, monitoring, and audit logging.

## Why it fits our stack

Gives CDK-managed serverless backends and Next.js apps another frontier OpenAI model option directly on Amazon Bedrock alongside Claude and GLM 5.4, keeping IAM auth, billing, and observability inside AWS rather than managing a separate OpenAI API key.

## Gotchas

- **Verify Region, inference profile, and API feature support:** Check the OpenAI model card in Bedrock docs for supported Regions, endpoints, inference profiles, and whether features like [Web Search on Bedrock for OpenAI GPT models](36-bedrock-web-search-openai-gpt.md) apply to GPT-6.3 Astra before wiring it into production.
- **Evaluate cost per task, not just token price:** Flagship reasoning models can vary widely in latency and token spend depending on prompt complexity; benchmark against your actual coding/design workload on Bedrock pricing before switching defaults.

## Official sources

- [AWS What’s New: OpenAI GPT-6.3 Astra is generally available on Amazon Bedrock](https://aws.amazon.com/about-aws/whats-new/2026/12/openai-gpt-6-3-astra-on-amazon-bedrock/)
- [Amazon Bedrock OpenAI model cards](https://docs.aws.amazon.com/bedrock/latest/userguide/model-cards-openai.html)
- [Amazon Bedrock pricing](https://aws.amazon.com/bedrock/pricing/)

# GLM 5.4 on Amazon Bedrock

## What it is

**Generally available (eligible enterprise customers).** GLM 5.4 is Z.AI’s first Loop Transformer model on Amazon Bedrock, running 28 layers of the GLM-5 base model across two iterations at a 750B-parameter scale. It offers a 1M-token context window, up to 128K output tokens, text input/output, and configurable reasoning effort (`low`, `high`, or `highest`, defaulting to `highest`). It supports the `bedrock-runtime` endpoint (Converse, Invoke, Responses, and Chat Completions APIs), streaming, client-side tool calling, structured outputs, Bedrock Guardrails, and Standard/Priority/Flex service tiers.

## Why it fits our stack

Worth testing behind a CDK-managed serverless API or Strands Agent on Bedrock when you want a long-context (1M-token) coding and reasoning model with selectable reasoning effort and AWS security/compliance boundaries. Benchmark latency, token spend, and task quality against your existing Bedrock models using the Converse API or OpenAI-compatible Chat Completions endpoint.

## Gotchas

- **Enterprise eligibility required:** AWS restricts access to eligible enterprise customers (contact your AWS account team if the model is not enabled in your account).
- **Use a cross-Region inference profile:** In-Region on-demand inference with a bare model ID is not supported. Requests must target the US Geo profile (`us.zai.glm-5.4`, supported from `us-east-1`, `us-east-2`, `us-west-1`, and `us-west-2`) or the Global profile (`global.zai.glm-5.4`).
- **Text-only and `bedrock-runtime` only:** Audio, image, video, speech, and embedding modalities are not supported, and the `bedrock-mantle` endpoint is not supported. Prompt caching (implicit and explicit) is listed for the Responses and Chat Completions APIs.
- **10x output quota burndown and default reasoning:** Each output token counts as 10 tokens against your `bedrock-runtime` token quota, and reasoning effort defaults to `highest`. Set reasoning effort to `low` or `high` for simpler requests to control latency and quota burn.

## Official sources

- [AWS launch announcement](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-glm-5-4/)
- [Bedrock model card: GLM 5.4](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-zai-glm-5-4.html)
- [Bedrock Z.AI models overview](https://docs.aws.amazon.com/bedrock/latest/userguide/model-cards-zai.html)
- [Amazon Bedrock pricing](https://aws.amazon.com/bedrock/pricing/)

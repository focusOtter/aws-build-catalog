# Amazon Ergo

## What it is

Ergo is an open-weight mixture-of-experts model with 1.1 trillion total parameters and 55 billion active per token. Its Bedrock foundation-model ID is `amazon.ergo-1.0`.

## Why it fits our stack

Try Bedrock inference behind a CDK-managed serverless API for a Next.js frontend before evaluating self-hosting.

The Bedrock AgentCore harness supports Ergo as a default model or for a single invocation. It calls the Bedrock Converse API; set the harness model ID to the cross-Region inference profile ID.

## Pricing

For requests from US East (N. Virginia), `us-east-1`, prices are in USD per 1 million tokens:

| Inference profile | Input | Output | Cache read |
| --- | ---: | ---: | ---: |
| `us.amazon.ergo-1.0` | $1.10 | $3.30 | $0.033 |
| `global.amazon.ergo-1.0` | $1.00 | $3.00 | $0.03 |

Batch and Flex use the same rates as Standard for each profile. See [Bedrock pricing](https://aws.amazon.com/bedrock/pricing/) and the [AWS Price List for Bedrock in us-east-1](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonBedrock/current/us-east-1/index.json).

## Gotchas

- **Use a profile, not the bare model ID.** Bedrock supports Ergo through US Geo (`us.amazon.ergo-1.0`) or Global (`global.amazon.ergo-1.0`) cross-Region inference. Both accept requests from `us-east-1` and `us-west-2`, among other source Regions listed in the model card. In-Region on-demand inference with the bare ID is not supported.
- **Grant IAM permissions for the selected profile.** For non-streaming inference, grant `bedrock:InvokeModel`; for streaming, grant `bedrock:InvokeModelWithResponseStream`. In either case, allow the profile ARN in the source Region and the foundation-model ARN in the source Region. For US Geo, also allow the foundation-model ARN in every destination Region returned by `GetInferenceProfile` from the source Region. For Global, also allow the Regionless model ARN `arn:aws:bedrock:::foundation-model/amazon.ergo-1.0`, rather than enumerating destination Regions.
- Review the weights license before self-hosting. Measure latency, price, and task quality on your own workload rather than relying on published benchmarks.

## Official sources

- [Amazon Ergo model details and license](https://www.aboutamazon.com/amazon-ergo)
- [AWS announcement: Ergo on Bedrock](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-ergo-open-weight-foundation-model-amazon-bedrock/)
- [AWS announcement: Ergo in the AgentCore harness](https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-harness-amazon-ergo/)
- [Bedrock model card: model IDs, source Regions, and pricing](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html)
- [Bedrock IAM for geographic cross-Region inference](https://docs.aws.amazon.com/bedrock/latest/userguide/geographic-cross-region-inference.html)
- [Bedrock IAM for global cross-Region inference](https://docs.aws.amazon.com/bedrock/latest/userguide/global-cross-region-inference.html)
- [Bedrock inference profile prerequisites](https://docs.aws.amazon.com/bedrock/latest/userguide/inference-profiles-prereq.html)

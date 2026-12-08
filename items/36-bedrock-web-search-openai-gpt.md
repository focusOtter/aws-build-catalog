# Web Search on Amazon Bedrock for OpenAI GPT models

## What it is

**Generally available.** Web Search on Amazon Bedrock is now available on the `bedrock-runtime` endpoint for all OpenAI GPT frontier models supported on Bedrock (it already worked on `bedrock-mantle`). It is a built-in, server-side tool backed by an Amazon-operated web index and knowledge graph that returns semantic snippets and citations with zero data egress outside AWS. Adding the tool to an OpenAI Responses API request lets Bedrock handle search server-side, with domain filtering, user location, and support for English, Spanish, French, German, Italian, and Japanese.

## Why it fits our stack

Apps already calling OpenAI GPT models on `bedrock-runtime` from a CDK-managed serverless backend or Strands Agent can add live web grounding and citations without switching endpoints or running a third-party search proxy. Cross-Region inference profiles also let requests route across Regions for higher throughput.

## Gotchas

- **Cross-Region inference profiles only:** Available on `bedrock-runtime` through US and Global cross-Region inference profiles. Authorization, tool invocation, and CloudTrail logging stay in your source Region, while model inference runs in a Region allowed by the selected profile.
- **Model and API scope:** This launch applies to OpenAI GPT frontier models on `bedrock-runtime` via the OpenAI Responses API; check the Bedrock Web Search user guide for exact model IDs and request schema.
- **Language and pricing:** Supports six languages (English, Spanish, French, German, Italian, Japanese). Check the Amazon Bedrock pricing page for per-search tool charges on top of model token costs.

## Official sources

- [AWS launch announcement](https://aws.amazon.com/about-aws/whats-new/2026/12/bedrock-web-search-runtime/)
- [Amazon Bedrock User Guide: Web Search](https://docs.aws.amazon.com/bedrock/latest/userguide/web-search.html)
- [Amazon Bedrock pricing](https://aws.amazon.com/bedrock/pricing/)

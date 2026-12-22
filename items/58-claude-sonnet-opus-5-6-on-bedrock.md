# Claude Sonnet 5.6 and Claude Opus 5.6 on Amazon Bedrock

## What it is

**Available on Amazon Bedrock through cross-Region inference profiles.** AWS positions Anthropic’s Claude Sonnet 5.6 for everyday coding, agent, and knowledge work, and Claude Opus 5.6 for harder tasks such as large codebase audits, outage investigations, and visual or spatial reasoning. Both models support the Bedrock Invoke and Converse APIs and the Anthropic Messages API on `bedrock-runtime`.

## Why it fits our stack

Prototype a document review workflow in a Next.js app with a CDK-managed Lambda backend. Use Sonnet to extract structured fields and flag inconsistencies, then send cases that need deeper analysis to Opus. Compare output quality, latency, and cost per document before deciding when to escalate.

## Gotchas

- **Check where inference can run:** Both models offer Global, US, and AWS GovCloud (US) profiles; AWS also lists an India profile for Sonnet. Check the supported source and destination Regions before choosing a profile for a workload with data residency requirements.
- **Review Opus data retention before invoking it:** Anthropic designates Opus 5.6 a Covered Model. The default on Bedrock requires the `aws_review` retention mode, with prompts and completions retained for up to 30 days and human safety review by AWS personnel within the AWS boundary. Eligible customers can use zero data retention with Enterprise Frontier Safeguards.

## Official sources

- [AWS What's New: Claude Sonnet 5.6 and Claude Opus 5.6 are now available on AWS](https://aws.amazon.com/about-aws/whats-new/2026/12/claude-sonnet-opus-5-6-aws/)
- [AWS Machine Learning Blog: Introducing Claude Opus 5.6 and Claude Sonnet 5.6 on AWS](https://aws.amazon.com/blogs/machine-learning/introducing-claude-opus-5-6-and-claude-sonnet-5-6-on-aws/)

# Claude Fable 5.2 and Mythos 5.2 on Amazon Bedrock with EU cross-Region inference

## What it is

**Available on Amazon Bedrock through EU geographic cross-Region inference profiles.** AWS positions Anthropic’s Claude Fable 5.2 for demanding coding, reasoning, and vision tasks. Claude Mythos 5.2 is the same underlying model, offered to organizations approved through Anthropic’s Cyber and Life Sciences Verification Programs. Requests sent to the EU profiles are processed only in EU AWS Regions.

## Why it fits our stack

Prototype a Next.js workflow for reviewing EU documents with a CDK-managed Lambda backend. Send synthetic documents to Fable through its EU inference profile, evaluate the extraction quality, and check the destination Region reported in CloudTrail.

## Gotchas

- **EU doesn’t mean one Region:** Check the profile’s supported source and destination Regions and make sure your organization’s permissions allow the destinations. Global profiles are still available but don’t provide EU-only routing.
- **The profile controls inference routing, not the whole application:** Review where your app stores documents, responses, and logs separately.
- **Mythos access is gated:** Check your organization’s eligibility before making it a dependency.

## Official sources

- [AWS What's New: Claude Fable 5.2 and Mythos 5.2 now available on Amazon Bedrock with EU cross-Region inference](https://aws.amazon.com/about-aws/whats-new/2026/12/claude-fable-mythos-bedrock-eu/)
- [Amazon Bedrock User Guide: Cross-Region inference](https://docs.aws.amazon.com/bedrock/latest/userguide/cross-region-inference.html)

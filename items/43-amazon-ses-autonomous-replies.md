# Amazon SES Autonomous Replies

## What it is

**Generally available** across all AWS Regions where Amazon SES is available. Autonomous Replies turns outbound emails (order confirmations, appointment reminders, newsletters) and inbound dedicated addresses (support, booking) into two-way email conversations powered by an AI agent on **Amazon Bedrock AgentCore Runtime** (with optional Amazon Bedrock Guardrails) or custom **AWS Lambda** logic. Amazon SES handles email receiving, message threading, conversation history, and reply delivery so you focus on agent logic and tools.

## Why it fits our stack

Lets a CDK-managed serverless backend or Next.js SaaS app turn transactional or newsletter emails into interactive agent workflows without building custom IMAP/SMTP parsers, thread-tracking tables, or bounce/reply pipelines. The companion AWS sample pairs CDK stacks with AgentCore Runtime, Bedrock Guardrails, DynamoDB, and SES Mail Manager.

## Gotchas

- **Console wizard vs. API pricing tiers:** The guided console setup wizard requires an **SES Essentials, Pro, or Enterprise** pricing plan in Regions where Amazon Bedrock AgentCore is available; accounts on à la carte pricing must configure Autonomous Replies via APIs.
- **Multi-service cost stack:** Each answered email incurs SES send charges, SES Mail Manager rule-set processing (plus optional open ingress point monthly fee and archive storage), 1–8 LLM calls (typically 2–4) plus AgentCore Runtime compute, and per-text-unit Bedrock Guardrails checks on both the inbound email and outbound reply.
- **Teardown order & compliance:** In the companion CDK sample, tear down SES rule/configuration sets (`setup_ses.py --teardown`) before running `cdk destroy` because they reference the stack’s archive and runtime. You remain responsible for email-marketing and data-protection compliance and for configuring human handoff when guardrails block a reply.

## Official sources

- [AWS What’s New: Amazon SES introduces Autonomous Replies](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-ses-autonomous-replies/)
- [AWS Messaging Blog: Turn your newsletter into a conversation with Amazon SES and Amazon Bedrock AgentCore](https://aws.amazon.com/blogs/messaging-and-targeting/turn-your-newsletter-into-a-conversation-with-amazon-ses-and-amazon-bedrock-agentcore/)
- [Amazon SES Autonomous Replies Developer Guide](https://docs.aws.amazon.com/ses/latest/dg/autonomous-replies.html)
- [Sample repository (`aws-samples/sample-ses-autonomous-replies`)](https://github.com/aws-samples/sample-ses-autonomous-replies)

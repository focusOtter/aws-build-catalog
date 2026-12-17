# AWS IAM agent and workload identity

## What it is

**Preview.** IAM agent and workload identity gives each workload or AI agent a unique SPIFFE identity (`spiffe://<trust-domain>/...`) managed centrally in IAM for one account or across an AWS Organization. When a workload starts, its hosting service sends attestation facts to AWS STS, which checks them against a workload identity template and attestation policy before issuing short-lived credentials:

- **IAM role sessions** for AWS API calls (15 minutes–12 hours, capped by the attesting service), with the workload identity matched via `aws:OriginIdentity/Subject` and `aws:OriginIdentity/Issuer` and logged in CloudTrail under `onBehalfOf.subject`.
- **JWT-SVIDs** signed by AWS STS (up to 1 hour, verified via the provider’s published OIDC discovery document) for calling external SaaS APIs without client secrets (for example, OAuth 2.0 token exchange or JWT bearer grant).
- **X.509-SVIDs** signed by your AWS Private CA (1–12 hours, 12 hours default, verified via the provider’s trust bundle) for mutual TLS (mTLS) to peer or on-premises services.

## Why it fits our stack

For Strands Agents hosted on Amazon Bedrock AgentCore Runtime or exposed through AgentCore Gateway behind a Next.js frontend, this gives each agent its own attested identity instead of shared roles or stored third-party secrets. Existing AWS SDK code keeps working through the default credential provider chain, resource-based policies and RCPs can scope access to a single agent, and CloudTrail traces each API call back to that agent.

In AWS's [Trust in Depth architecture](53-aws-greenlight.md), IAM for agents tells you which agent acted, while policies drafted and checked with Greenlight can constrain what actions it takes.

## Gotchas

- **Supported runtimes in preview:** Amazon EKS, Amazon Bedrock AgentCore Runtime, and Amazon Bedrock AgentCore Gateway only. AWS Lambda is not listed in the preview announcement, so this applies to AgentCore-hosted or EKS-hosted agents rather than Lambda-hosted functions.
- **Always pair subject and issuer in policies:** Match both `aws:OriginIdentity/Subject` and `aws:OriginIdentity/Issuer` in resource-based policies. An identifier is unique only within its provider, and S3 Block Public Access treats a bucket policy matching `Subject` alone as public.
- **X.509-SVIDs require AWS Private CA:** IAM creates JWT signing keys automatically for each provider, but issuing X.509-SVIDs requires attaching your own AWS Private CA and granting the workload’s role permission for `IssueCertificate`.
- **Availability and pricing:** Available in preview at no additional charge in AWS commercial Regions (standard AWS Private CA charges apply if you attach one). Organization-level providers and templates must be managed from the management account or an IAM delegated administrator and reflect read-only into member accounts without bypassing SCPs, RCPs, or account policies.

## Official sources

- [AWS Security Blog: IAM agent and workload identity (preview)](https://aws.amazon.com/blogs/security/aws-iam-now-gives-each-ai-agent-and-workload-its-own-identity-preview/)
- [IAM user guide: agent and workload identity](https://docs.aws.amazon.com/IAM/latest/UserGuide/agent-workload-identity.html)
- [Getting started with agent and workload identity](https://docs.aws.amazon.com/IAM/latest/UserGuide/workload-identity-getting-started.html)
- [Create a workload identity provider](https://docs.aws.amazon.com/IAM/latest/UserGuide/workload-identity-create-provider.html#wi-cp-org)
- [Attestation policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/workload-identity-attestation-policies.html)

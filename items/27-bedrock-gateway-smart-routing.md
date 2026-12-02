# Amazon Bedrock Gateway and smart routing

## What it is

Amazon Bedrock Gateway and smart routing are both in **gated preview for select customers**.

- **Bedrock Gateway** is a managed entry point for Bedrock models and supported external providers. It supports IAM or a connected identity provider, controls which models users or groups can access, enforces spending limits, and records caller, model, and cost in Amazon S3. External providers use credentials you supply.
- **Smart routing** picks a model within a model family for each request based on task complexity, cache state, and cost and quality goals. Shadow mode shows model choices and projected savings on live traffic before you switch.

## Why it fits our stack

Keep Next.js on Vercel or Amplify and try the gateway from a CDK-managed serverless backend. Use it to test model allowlists and spend limits for one workload, then compare smart routing in shadow mode against that workload’s existing model. This is a proposed integration, not a tested CDK deployment.

## Gotchas

- **Request access separately:** AWS provides a Gateway signup form and a smart routing signup form. Each requires an AWS account number. Submitting a form requests an invitation; AWS contacts you with instructions if accepted.
- Smart routing selects within a model family. Gateway’s support for external providers does not establish that smart routing selects across those providers.
- AWS reported early results of 40–50% lower inference cost at comparable quality versus always using the most capable model in the family. Measure quality and cost on your own workload; the early results are not a guarantee.

## Official sources

- [AWS launch announcement](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-gateway-smart-routing-gated-preview/)
- [Amazon Bedrock Gateway product page](https://aws.amazon.com/bedrock/gateway/)
- [Smart routing in Amazon Bedrock product page](https://aws.amazon.com/bedrock/smart-routing/)
- [Request Bedrock Gateway preview access](https://pages.awscloud.com/Amazon-Bedrock-Gateway-Preview.html)
- [Request smart routing preview access](https://pages.awscloud.com/Amazon-Bedrock-Smart-Routing-Preview.html)

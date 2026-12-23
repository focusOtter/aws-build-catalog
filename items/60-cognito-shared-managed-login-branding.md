# Amazon Cognito shared managed login branding

## What it is

**Available in all AWS Regions that support Cognito managed login.** App clients in the same user pool can share a managed login style and a set of terms-of-use and privacy-policy documents. A single style can serve up to 100 app clients. Clients can switch styles or sets of terms documents without deleting the existing style. Assignments are supported in the Cognito console, API, AWS CLI, SDKs, and CloudFormation.

## Why it fits our stack

Prototype shared sign-in for a Next.js customer portal and a separate partner app. Give each app its own client and callback URLs in a CDK-managed Cognito user pool, then assign both clients the same branding and terms documents. Change the shared logo once and verify that both hosted sign-in flows pick it up without changing the client settings.

## Gotchas

- **Sharing is scoped to one user pool:** It doesn’t sync branding across pools. This feature is for managed login, not the classic hosted UI.
- **Shared edits affect every assigned client:** Use a separate style or set of terms documents for apps that need independent branding or legal copy.

## Official sources

- [AWS What's New: Amazon Cognito now supports shared managed login branding](https://aws.amazon.com/about-aws/whats-new/2026/12/cognito-shared-branding/)
- [Amazon Cognito Developer Guide: Apply branding to managed login pages](https://docs.aws.amazon.com/cognito/latest/developerguide/managed-login-branding.html)

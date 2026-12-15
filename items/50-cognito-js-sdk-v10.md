# Cognito Identity SDK for JavaScript v10

## What it is

**Generally available** for Amazon Cognito user pools in all AWS Regions where Cognito is available. Version 10 of the Amazon Cognito Identity SDK for JavaScript is a standalone rewrite for browser, server, edge, and React Native applications. It handles sign-up, sign-in, token refresh, and session management without depending on the AWS SDK or the Amplify framework. It supports passkeys, choice-based authentication, email one-time passwords, authenticator-app MFA, failover between multi-Region user pool replicas, and confidential server app clients that keep user sessions in secure cookies.

## Why it fits our stack

This is a lighter auth client for Next.js applications backed by CDK-managed Cognito user pools, especially when we want Cognito directly rather than adopting the full Amplify framework. The server entry point fits server-rendered Next.js routes and edge runtimes, while method names, inputs, outputs, and events follow Amplify JS v6 (`aws-amplify/auth`), making existing Amplify-shaped auth code easier to port.

## Gotchas

- **New API, carried-over sessions:** Version 10 is a rewrite rather than a drop-in v6 API upgrade, but users signed in through v6 stay signed in because the new SDK can read v6-stored sessions.
- **Use the right entry point:** Only `amazon-cognito-identity-js/server` verifies token signatures and provides request-scoped storage, confidential-client helpers, and cookie sessions. Browser code reads back tokens it stored itself, so applications receiving tokens from the network should verify them server-side.
- **Runtime and architecture requirements:** The SDK requires Node.js 20 or later on servers and browser targets with `fetch`, `crypto.getRandomValues`, and ES2020 support. Multi-Region failover still requires the user pool replication architecture and application routing to be designed and tested; installing the SDK does not create that topology.

## Official sources

- [AWS What’s New: Amazon Cognito launches version 10 of the Identity SDK for JavaScript](https://aws.amazon.com/about-aws/whats-new/2026/12/cognito-js-sdk-v10/)
- [Amazon Cognito Identity SDK for JavaScript on GitHub](https://github.com/aws/amazon-cognito-identity-js)
- [Amazon Cognito user pools](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools.html)

# Cognito token exchange

## What it is

In a Cognito delegation exchange, the exchanged access token retains the user in `sub` and identifies the calling actor in `act`.

## Why it fits our stack

Have an agent or intermediary exchange a user token before calling a CDK-managed serverless API behind a Next.js frontend. Authorize user and actor separately.

## Gotchas

The actor making the exchange might be an intermediary, not the agent. Enable the grant on the app client and validate audience, scopes, and actor at the downstream API.

## Official sources

- [AWS Security Blog on delegation](https://aws.amazon.com/blogs/security/delegate-user-access-to-ai-agents-with-amazon-cognito-token-exchange/)
- [Cognito exchange requirements](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-token-exchange.html)

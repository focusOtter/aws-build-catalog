# Auth0 with Amplify Gen 3

## What it is

Proposed setup: put Auth0 upstream of Amplify’s built-in auth via its documented generic OpenID Connect provider configuration. This is federation into Amplify auth, not a replacement.

## Why it fits our stack

Try it in an Amplify preview of the Next.js app before committing to this sign-in architecture.

## Gotchas

AWS documents generic OIDC, not an Auth0-specific integration. Verify discovery, register `<backend URL>/auth/callback/<providerId>` for each backend, and test trusted origins and account linking.

## Official sources

- [Amplify generic OAuth/OIDC providers](https://docs.aws.amazon.com/amplify/latest/userguide/backend-auth-social.md)
- [Amplify auth configuration](https://docs.aws.amazon.com/amplify/latest/userguide/backend-auth-config.md)

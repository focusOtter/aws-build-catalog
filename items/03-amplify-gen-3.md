# Amplify Gen 3

## What it is

Amplify Gen 3 combines hosting with Next.js SSR and an optional backend with PostgreSQL 17, built-in auth, and a Data API. Built-in auth runs on managed Better Auth, not Cognito. It keeps users, sessions, and linked sign-in accounts in the backend branch’s PostgreSQL database (`auth."user"`, `auth.session`, and `auth.account`). An existing Cognito user pool is an optional sign-in provider, not a requirement. Its managed firewall uses AWS WAF.

## Why it fits our stack

Choose Amplify when the web app and app backend should deploy together. Use Amplify’s built-in sign-in and keep service-specific infrastructure in a separate CDK stack.

## Gotchas

The monthly plan has allowances; an affected resource can pause when it reaches a limit. Eligible overages are optional. Check the launch’s supported Regions.

## Official sources

- [Amplify relaunch](https://aws.amazon.com/about-aws/whats-new/2026/11/reintroducing-aws-amplify-for-web-apps/)
- [PostgreSQL 17](https://docs.aws.amazon.com/amplify/latest/userguide/backend-postgres.md)
- [Backend architecture](https://docs.aws.amazon.com/amplify/latest/userguide/backend-how-it-works.md)
- [Built-in auth](https://docs.aws.amazon.com/amplify/latest/userguide/backend-auth.md)
- [PostgreSQL connection and auth tables](https://docs.aws.amazon.com/amplify/latest/userguide/backend-database-connect.md)
- [Managed firewall](https://docs.aws.amazon.com/amplify/latest/userguide/WAF-integration.md)
- [Plans and spend limits](https://docs.aws.amazon.com/amplify/latest/userguide/pricing.md)

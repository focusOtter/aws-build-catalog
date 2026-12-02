# Amplify Gen 3 pricing vs. Neon

## What it is

AWS lists Basic at $0, Pro at $20, and Pro Plus at $45 per month (USD). The plan covers hosting and, when used, the integrated database, auth, and Data API.

## Why it fits our stack

Compare the same Next.js app on Amplify versus Vercel with Neon and equivalent auth and API layers. Use the same workload, environments, retention, and database usage; include separately deployed CDK services.

## Gotchas

Allowances can pause Amplify resources, eligible overages are off by default, and some AWS services are billed separately. Neon rates were not verified from an AWS, Strands, or Amazon source; use the actual Neon quote or bill before drawing a cost conclusion.

## Official sources

- [Amplify pricing and spend limits](https://docs.aws.amazon.com/amplify/latest/userguide/pricing.md)

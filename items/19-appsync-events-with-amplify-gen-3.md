# AppSync Events with Amplify Gen 3

## What it is

**Untested design.** Pass connection settings for an AppSync Event API to the app via a custom integration. AppSync Events supports HTTP publishing and WebSocket subscriptions.

## Why it fits our stack

Keep Next.js in Amplify and own the Event API in CDK. Try IAM authorization for publishing from a server route, with separate browser subscription authorization.

## Gotchas

Custom integrations require `full` role permissions mode and grant no IAM permissions. Grant only the publish access needed. Verify browser auth and channel isolation; do not assume an Amplify session is accepted by AppSync.

## Official sources

- [Amplify custom integrations](https://docs.aws.amazon.com/amplify/latest/userguide/integrations-custom.md)
- [AppSync Event APIs](https://docs.aws.amazon.com/appsync/latest/eventapi/event-api-welcome.html)
- [AppSync authorization modes](https://docs.aws.amazon.com/appsync/latest/eventapi/configure-event-api-auth.html)
- [CDK EventApi construct](https://docs.aws.amazon.com/cdk/api/v2/docs/aws-cdk-lib.aws_appsync.EventApi.html)

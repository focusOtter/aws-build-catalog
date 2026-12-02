# Amplify Gen 3 app with a CDK AppSync Events stack

## What it is

**Proposed demo.** Deploy a CDK `EventApi` and namespace and connect them to an Amplify Gen 3 preview via a custom integration. Publish from a Next.js server route over HTTP and receive the event in a browser over WebSocket.

## Why it fits our stack

Test the [untested design](19-appsync-events-with-amplify-gen-3.md), with Amplify owning the web app and CDK owning the event infrastructure.

## Gotchas

Keep AWS credentials and signing on the server. Prove that a permitted subscriber receives the event and an unauthorized one cannot join. Verify any mapping from Amplify auth to the chosen AppSync authorization mode.

## Official sources

- [CDK EventApi construct](https://docs.aws.amazon.com/cdk/api/v2/docs/aws-cdk-lib.aws_appsync.EventApi.html)
- [Amplify custom integrations](https://docs.aws.amazon.com/amplify/latest/userguide/integrations-custom.md)
- [Amplify server code](https://docs.aws.amazon.com/amplify/latest/userguide/backend-server-code.md)
- [AppSync HTTP publishing](https://docs.aws.amazon.com/appsync/latest/eventapi/publish-http.html)
- [AppSync WebSocket protocol](https://docs.aws.amazon.com/appsync/latest/eventapi/event-api-websocket-protocol.html)
- [AppSync authorization](https://docs.aws.amazon.com/appsync/latest/eventapi/configure-event-api-auth.html)

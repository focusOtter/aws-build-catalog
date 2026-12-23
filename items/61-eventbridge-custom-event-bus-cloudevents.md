# CloudEvents with the Amazon EventBridge Custom event bus

## What it is

**AWS Compute Blog walkthrough for the enhanced EventBridge Custom event bus, generally available in 14 AWS Regions at publication.** Publish a CNCF CloudEvent as structured JSON with `PutRawEvents` and `ContentType: application/json` to preserve the full envelope. Subscribers can filter on attributes like `type` and `source` or fields inside `data`, then reshape the event with JSONata before delivering it to targets such as Amazon SQS. The Custom event bus also supports FIFO ordering, retention and replay, and cross-account sharing with AWS Resource Access Manager.

## Why it fits our stack

Prototype order notifications from a Next.js server route using a CDK-managed backend. Publish `order.placed` and `order.cancelled` as CloudEvents, route each to a separate SQS queue with Subscriber filters, and use JSONata to send the fulfillment worker only the order ID and fields it needs.

## Gotchas

- **Use structured mode and the raw API:** Binary-mode attributes live in transport headers rather than the JSON payload that Subscribers evaluate. Classic `PutEvents` wraps the event under `detail` instead of delivering the CloudEvents envelope as the entire payload.
- **Treat `source` as routing data, not identity:** A publisher can set it arbitrarily. Use IAM and the bus resource policy to control who can publish.
- **Compare costs before migrating:** The Custom event bus charges for ingested data (each event rounded up to 1 KB) and data delivered to each Subscriber. Check typical event size and fan-out against Classic event bus pricing.

## Official sources

- [AWS Compute Blog: Using CloudEvents with the Amazon EventBridge Custom event bus](https://aws.amazon.com/blogs/compute/using-cloudevents-with-the-amazon-eventbridge-custom-event-bus/)
- [Amazon EventBridge User Guide: Custom event bus](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-custom-bus.html)

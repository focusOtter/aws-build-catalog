# Amazon SQS 100 message attributes

## What it is

**Available in all commercial AWS Regions and AWS GovCloud (US) Regions.** Amazon SQS raised the limit from 10 to 100 message attributes per message on standard and FIFO queues. The existing `SendMessage` and `SendMessageBatch` APIs support the higher limit, as do Amazon SNS subscriptions that deliver to SQS with raw message delivery enabled.

## Why it fits our stack

Prototype a shared job queue for a Next.js app with a CDK-managed SQS queue and Lambda worker. Put tenant IDs, job types, schema versions, and trace IDs in separate attributes so the worker can select a handler and tag logs before parsing the job payload.

## Gotchas

- **The total message size is still 1 MiB:** Attribute names, types, and values count toward the same size limit as the body. Use attributes for small metadata fields, not large payloads.
- **Check what consumers request:** If a worker polls SQS directly with `ReceiveMessage`, update its `MessageAttributeNames` selection when it needs newly added fields. Adding fields on the producer doesn’t change an existing consumer’s selection.

## Official sources

- [AWS What's New: Amazon SQS now supports up to 100 message attributes](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-sqs-100-message-attributes/)
- [Amazon SQS API Reference: ReceiveMessage](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_ReceiveMessage.html)

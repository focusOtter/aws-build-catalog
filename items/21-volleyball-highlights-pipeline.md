# Volleyball highlights pipeline

## What it is

**Proposed build.** Send S3 part-ready notifications to standard SQS and use Lambda to read each part with GetPart. For independently decodable clips, try Amazon Nova video understanding on Bedrock. Store candidate highlights in DynamoDB and publish progress through AppSync Events.

## Why it fits our stack

Put the upload and highlights timeline in Next.js on Vercel or Amplify. Own S3, SQS, Lambda, DynamoDB, and the Event API in CDK.

## Gotchas

Validate clip boundaries before inference. Plan for duplicate and out-of-order work, reconcile against the completed upload, and measure how soon useful highlights appear.

## Official sources

- [S3 part-read launch](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-s3-supports-reading-parts-multipart-uploads/)
- [GetPart API](https://docs.aws.amazon.com/AmazonS3/latest/API/API_GetPart.html)
- [Multipart upload workflow](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpuoverview.html)
- [S3 notification types and destinations](https://docs.aws.amazon.com/AmazonS3/latest/userguide/notification-how-to-event-types-and-destinations.html)
- [Lambda with SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html)
- [Amazon Nova video understanding](https://docs.aws.amazon.com/nova/latest/userguide/modalities-video.html)
- [DynamoDB PutItem](https://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_PutItem.html)
- [AppSync Events](https://docs.aws.amazon.com/appsync/latest/eventapi/event-api-welcome.html)
- [AWS CDK](https://docs.aws.amazon.com/cdk/v2/guide/home.html)

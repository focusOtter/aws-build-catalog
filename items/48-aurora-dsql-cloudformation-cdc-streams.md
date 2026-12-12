# Aurora DSQL CloudFormation support for CDC streams

## What it is

**Generally available** in all AWS Regions where Amazon Aurora DSQL is available. The new `AWS::DSQL::Stream` CloudFormation resource lets you provision and manage Aurora DSQL change data capture (CDC) streams as infrastructure as code in the same stack as your cluster and Amazon Kinesis Data Streams target. A CDC stream delivers committed row changes to a Kinesis data stream in your account as one JSON record per net-changed row, exports the stream ARN and ID for downstream resources/outputs, supports in-place tag updates, and—on a multi-Region cluster—captures changes committed in every Region from a single stream in any one Region.

## Why it fits our stack

Because our backends are built in AWS CDK, `AWS::DSQL::Stream` (via L1 `CfnStream` or CloudFormation templates) lets us wire Aurora DSQL clusters, IAM roles, Kinesis data streams, and downstream Lambda/EventBridge consumers in one versioned CDK stack instead of configuring CDC out of band.

## Gotchas

- **Multi-Region single-stream behavior:** On a multi-Region cluster, one stream in a single Region captures commits across all Regions—don’t accidentally provision duplicate streams per Region unless you specifically want independent regional pipelines.
- **Combined billing:** Standard Aurora DSQL and Amazon Kinesis Data Streams charges both apply; ensure the stack’s IAM role grants the permissions required for Aurora DSQL to publish to the target Kinesis stream.

## Official sources

- [AWS What’s New: Amazon Aurora DSQL now supports AWS CloudFormation for CDC streams](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-dsql-cloudformation-cdc-streams/)
- [Configuring Aurora DSQL CDC streams using AWS CloudFormation](https://docs.aws.amazon.com/aurora-dsql/latest/userguide/cdc-setup-cfn.html)
- [`AWS::DSQL::Stream` CloudFormation Resource Reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-dsql-stream.html)

# Amazon Aurora data groups

## What it is

**Preview.** A data group holds one or more databases in a shared Aurora PostgreSQL cluster. Give each tenant’s group its own AWS KMS key, monitor its load, or move it to another compatible cluster in the same account and Region. A group’s endpoints follow it when it moves.

## Why it fits our stack

Keep Next.js on Vercel or Amplify and have the backend connect to each tenant’s data group endpoint. This is worth testing for apps that want per-tenant encryption and recovery without running a separate cluster for every tenant. If one tenant outgrows the shared cluster, it can move without changing its database hostname.

## Gotchas

- **Availability:** Aurora PostgreSQL 19 Beta 4 (engine version `19.0`) only, in the Amazon RDS Database Preview environment in US East (Ohio). It is not for production; the environment deletes clusters, instances, and backups after 60 days.
- **Aurora Serverless v2:** The preview environment lists `db.serverless` as an allowed instance class, but AWS does not explicitly confirm that it works with data groups on 19 Beta 4. Treat that combination as unverified.
- **CDK and CloudFormation:** AWS does not document native data group support in either. For the preview, AWS documents managing groups through the RDS console, AWS CLI, or RDS API.
- **Pricing:** Data groups require Aurora I/O-Optimized storage. Under standard I/O-Optimized pricing, compute and storage are billed without read/write I/O charges. AWS does not document a separate data-group price in the preview announcement or guide.
- **Restore and moves:** Backups are cluster-wide. A selective restore creates a new cluster and always includes the default data group. A move requires both clusters to share a data group domain, and the moving tenant’s databases are briefly unavailable.

## Official sources

- [AWS preview announcement](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-aurora-data-groups/)
- [Aurora user guide: working with data groups](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-data-groups.html)
- [Data group requirements and limitations](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-data-groups-reqs-limits.html)
- [Backing up and restoring clusters with data groups](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-data-groups-backup.html)
- [RDS Database Preview environment](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/working-with-the-apg-database-preview-environment.html)
- [Aurora Serverless v2 instance configuration](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.create.html)
- [AWS CDK RDS module](https://docs.aws.amazon.com/cdk/api/v2/docs/aws-cdk-lib.aws_rds-readme.html)
- [CloudFormation RDS resource types](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/AWS_RDS.html)
- [Aurora pricing](https://aws.amazon.com/rds/aurora/pricing/)

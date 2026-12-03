# Aurora PostgreSQL database branching

## What it is

**Preview.** An Aurora PostgreSQL database branch is an isolated, copy-on-write version of an Aurora cluster’s data. Each branch has its own read/write endpoint and Aurora Serverless compute that scales to zero when idle. Use branches to test schema or data changes without changing the parent database.

## Why it fits our stack

Keep Next.js preview deployments on Vercel or Amplify and the parent Aurora cluster in CDK. For an Aurora-backed app, use the documented AWS API, CLI, or EventBridge workflow to create a database branch when a pull request opens and delete it when it closes. Point the preview backend at the branch endpoint. The preview docs do not list native CDK or CloudFormation support for branch resources, so keep the branch lifecycle in CI rather than assuming a construct exists.

**Compared with Neon:** The Neon-managed Vercel integration automatically provisions an isolated database branch for each Vercel preview deployment. Aurora can provide similar isolation for an app already on Aurora, but its documented pull-request workflow requires you to wire up branch creation, endpoint configuration, and cleanup.

## Gotchas

- Preview is for Aurora PostgreSQL 17 and later in US East (Ohio), Europe (Frankfurt), and Asia Pacific (Mumbai). AWS does not recommend branches for production workloads; a branch has no Multi-AZ failover or automated backups.
- There is no separate branching fee. AWS bills the serverless compute each branch consumes and the data changed on it at existing Aurora Serverless rates. The required time to live is 1 hour to 90 days; delete the branch on PR close rather than waiting for expiry.
- The branch inherits the parent cluster’s network settings, database roles, and masking policies. If the preview uses production-derived data, verify what its backend can reach and what its database role can read before exposing it.

## Official sources

- [AWS Builder Center introduction](https://builder.aws.com/content/3MISi36HkFzQjTRWcLL8kPvDAOf/introducing-database-branching-for-amazon-aurora-postgresql)
- [AWS launch announcement](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-postgresql-branching-preview/)
- [Watch: Aurora database branching demo (AWS Developers)](https://www.youtube.com/watch?v=HxUZeO0eTnk)
- [Aurora user guide: how database branches work](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-branching-how-it-works.html)
- [Aurora user guide: branch lifecycle and CI/CD](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-branching-getting-started.html)
- [Branch availability, limits, and quotas](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-branching-limitations.html)
- [RDS resource types in CloudFormation](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/AWS_RDS.html)
- [Neon-managed Vercel integration](https://neon.com/docs/guides/neon-managed-vercel-integration.md)

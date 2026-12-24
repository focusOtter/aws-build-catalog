# AWS build catalog

AWS services and build ideas for Next.js on Vercel or Amplify, with a serverless backend managed in AWS CDK. Product notes link to official sources; proposed builds are not tested implementations.

## Compute and hosting

- [Lambda Web Functions](items/01-lambda-web-functions.md) — Run a standard Next.js or Express HTTP server on Lambda.
- [Lambda 30-minute timeout](items/02-lambda-30-minute-timeout.md) — Give a Lambda Event Function invocation up to 30 minutes.
- [Amplify Gen 3](items/03-amplify-gen-3.md) — Host Next.js with optional PostgreSQL 17, auth, and a Data API.
- [Amplify Gen 3 extensibility](items/04-amplify-gen-3-extensibility.md) — Connect external services and deploy workers alongside Amplify.
- [Amplify Gen 3 pricing vs. Neon](items/05-amplify-gen-3-pricing-vs-neon.md) — Compare full-stack bills, not just the database line item.

## Data and storage

- [S3 reads of in-progress multipart uploads](items/06-s3-multipart-in-progress-reads.md) — Read an uploaded part before the complete object exists.
- [Aurora DSQL foreign keys](items/07-aurora-dsql-foreign-keys.md) — Enforce relational integrity in Aurora DSQL.
- [Amplify Postgres extensions and RPC](items/08-amplify-postgres-extensions-and-rpc.md) — Use pgvector, PostGIS, and SQL functions through the Data API.
- [Aurora PostgreSQL database branching](items/32-aurora-postgresql-database-branching.md) — Preview: test migrations on an isolated database branch per pull request.
- [Amazon Aurora data groups](items/33-aurora-data-groups.md) — Preview: encrypt, restore, or move a tenant’s databases as a unit on shared Aurora PostgreSQL.
- [Aurora DSQL CloudFormation support for CDC streams](items/48-aurora-dsql-cloudformation-cdc-streams.md) — Manage Aurora DSQL-to-Kinesis CDC streams as code with AWS::DSQL::Stream.
- [DynamoDB global tables with MRSC conversion for tables with data](items/49-dynamodb-mrsc-convert-tables-data.md) — Convert an existing single-Region table without a migration or traffic cutover.
- [Amazon Aurora DSQL savepoints](items/55-aurora-dsql-savepoints.md) — Roll back part of a PostgreSQL transaction and continue without restarting it.
- [Amazon Aurora DSQL three-active multi-Region cluster peering](items/56-aurora-dsql-three-active-multi-region-clusters.md) — Serve strongly consistent reads and writes from endpoints in three peer Regions.
- [Amazon Aurora DSQL PostgreSQL triggers](items/57-aurora-dsql-postgresql-triggers.md) — Run PL/pgSQL audit, validation, and derived-data logic inside the database.

## Auth and payments

- [Cognito token exchange](items/09-cognito-token-exchange.md) — Delegate scoped access while preserving user and actor identity.
- [AgentCore payments](items/11-agentcore-payments.md) — Add Stripe-backed, buyer-approved checkout to agent chat.
- [AWS IAM agent and workload identity](items/34-iam-agent-and-workload-identity.md) — Preview: give each AI agent or workload a unique SPIFFE identity for AWS and external calls.
- [Unify multi-service authentication for AI agents with AgentCore Gateway](items/38-agentcore-gateway-multi-service-auth.md) — Route 3LO OAuth, 2LO client credentials, and IAM targets behind one MCP endpoint.
- [Verifying mobile app integrity at the API layer using AWS serverless](items/39-mobile-app-integrity-api-gateway.md) — Pair platform attestation with a Lambda authorizer and AWS WAF Mobile SDK.
- [Cognito Identity SDK for JavaScript v10](items/50-cognito-js-sdk-v10.md) — Add Cognito sign-in and secure server sessions without the AWS SDK or Amplify framework.
- [Amazon Cognito shared managed login branding](items/60-cognito-shared-managed-login-branding.md) — Reuse one sign-in style and one set of terms documents across app clients in a user pool.

## AI and agents

- [Amazon Ergo](items/12-amazon-ergo.md) — Evaluate Amazon’s open-weight model on Bedrock.
- [Strands harness](items/13-strands-harness.md) — Start with an assembled agent and built-in context management.
- [Strands in Rust](items/14-strands-in-rust.md) — Benchmark the developer preview against your Lambda latency budget.
- [Strands Box](items/15-strands-box.md) — Evaluate sandbox controls for agent execution.
- [Strands Evals harness optimization](items/16-strands-evals-harness-optimization.md) — Tune an agent against task quality and token budgets.
- [Strands Factory](items/17-strands-factory.md) — Study an AgentCore-hosted software engineering reference architecture.
- [Amplify Bedrock integration](items/18-amplify-bedrock-integration.md) — Call Bedrock models from server-side Amplify code.
- [Strands Stash](items/26-strands-stash.md) — Keep agent notes and large tool results in a filesystem workspace.
- [Amazon Bedrock Gateway and smart routing](items/27-bedrock-gateway-smart-routing.md) — Gated preview: govern model access and test per-request model selection.
- [Claude Managed Agents for Amazon Bedrock](items/28-claude-managed-agents-bedrock.md) — Preview: run stateful Claude agents with tools in an environment you control.
- [AgentCore agent and fleet cost visibility](items/30-agentcore-cost-visibility.md) — Preview: inspect estimated agent spend from a single trace to a fleet.
- [AgentCore Policy third-party guardrails](items/31-agentcore-third-party-guardrails.md) — Apply partner security detections through AgentCore Policy.
- [GLM 5.4 on Amazon Bedrock](items/35-glm-5-4-on-bedrock.md) — Evaluate Z.AI’s 1M-context Loop Transformer coding and reasoning model on Bedrock.
- [Web Search on Amazon Bedrock for OpenAI GPT models](items/36-bedrock-web-search-openai-gpt.md) — Add AWS-hosted web grounding with citations on bedrock-runtime.
- [Cross-agent semantic memory with Amazon Bedrock AgentCore](items/37-agentcore-cross-agent-semantic-memory.md) — Share extracted facts and preferences across specialized agents via namespaces.
- [Strands Box on Amazon Bedrock AgentCore Runtime](items/40-strands-box-on-agentcore-runtime.md) — Deploy agents with layered Firecracker microVM, Dogwood policy, Gateway credential injection, and private VPC isolation.
- [Amazon Transcribe synchronous API (TranscribeAudio)](items/41-amazon-transcribe-synchronous-api.md) — Transcribe recorded audio up to 1 hour in a single synchronous request.
- [Amazon SES Autonomous Replies](items/43-amazon-ses-autonomous-replies.md) — Turn outbound and inbound SES emails into two-way AI conversations backed by AgentCore or Lambda.
- [Conversational voice agents on WebRTC with Amazon IVS](items/45-conversational-voice-agents-webrtc-amazon-ivs.md) — Connect browser/mobile WebRTC audio to Nova 2.5 Sonic using the IVS Linux broadcast SDK.
- [Amazon NeptuneMemory](items/46-amazon-neptunememory.md) — Open-source MCP server for shared, graph-based persistent agent memory on Neptune Analytics.
- [OpenAI GPT-6.3 Astra on Amazon Bedrock](items/47-openai-gpt-6-3-astra-on-bedrock.md) — Flagship OpenAI model on Bedrock for complex coding, visual design, and multi-revision work.
- [Build human-in-the-loop multi-agent workflows with Amazon Bedrock AgentCore](items/51-agentcore-human-in-the-loop-multi-agent-workflows.md) — Coordinate long-running agent tasks with DynamoDB and require human approval for irreversible actions.
- [Answer customer email with Amazon SES and Amazon Bedrock AgentCore](items/52-amazon-ses-agentcore-customer-email.md) — Answer inbound support emails in-thread and hand off sensitive cases to a person.
- [Build a data-residency-compliant AI assistant with Amazon Bedrock AgentCore](items/53-agentcore-data-residency-compliant-assistant.md) — Answer database questions while every processing step stays in one AWS Region.
- [AWS Greenlight and Trust in Depth for AI agents](items/54-aws-greenlight.md) — Preview: draft and verify agent tool-use policies, then enforce them outside the agent.
- [Claude Sonnet 5.6 and Claude Opus 5.6 on Amazon Bedrock](items/58-claude-sonnet-opus-5-6-on-bedrock.md) — Use Sonnet for routine work and evaluate Opus for complex tasks.
- [Build a self-correcting Text-to-SQL agent with semantic caching on Amazon Bedrock](items/62-bedrock-agentcore-self-correcting-text-to-sql.md) — Retry failed queries with Strands on AgentCore Runtime and use a semantic cache for repeat questions.
- [Roll out third-party guardrails for AI agents in Amazon Bedrock AgentCore](items/63-agentcore-third-party-guardrails-walkthrough.md) — Reuse a provider profile and review policy decisions in log-only mode before enforcing them.
- [Claude Fable 5.2 and Mythos 5.2 on Amazon Bedrock with EU cross-Region inference](items/64-claude-fable-mythos-5-2-bedrock-eu.md) — Use EU inference profiles to keep model processing in EU AWS Regions.

## Realtime and tooling

- [AppSync Events with Amplify Gen 3](items/19-appsync-events-with-amplify-gen-3.md) — Untested: connect Amplify to a separately managed Event API.
- [AWS Emulator](items/20-aws-emulator.md) — Test supported AWS API calls locally before deploying.
- [CDK Blocks](items/25-cdk-blocks.md) — Add typed backend capabilities to CDK, or host Next.js in the same stack.
- [AWS managed proactive controls in CloudFormation and CDK](items/42-cloudformation-cdk-proactive-controls.md) — Block destructive CDK/CloudFormation changes to in-use resources before deployment.
- [Security Architect Agent for AWS (SA3) MCP server](items/44-security-architect-agent-for-aws-mcp.md) — Assess your AWS Organization against AWS SRA and generate prioritized remediation plans from your IDE.
- [Amazon SQS 100 message attributes](items/59-amazon-sqs-100-message-attributes.md) — Attach up to 100 structured metadata fields to each standard or FIFO queue message.
- [CloudEvents with the Amazon EventBridge Custom event bus](items/61-eventbridge-custom-event-bus-cloudevents.md) — Publish a standard event envelope and route or reshape it with Subscriber filters and JSONata.

## Build ideas

- [Volleyball highlights pipeline](items/21-volleyball-highlights-pipeline.md) — Prototype highlight detection while match footage uploads.
- [Five S3 multipart use cases](items/22-five-s3-multipart-use-cases.md) — Identify workflows that benefit from early access to file bytes.
- [Rust vs. TypeScript Strands agent on Lambda](items/23-rust-vs-typescript-strands-on-lambda.md) — Measure startup, total latency, memory, and task quality.
- [Amplify Gen 3 app with a CDK AppSync Events stack](items/24-amplify-gen-3-cdk-appsync-events-demo.md) — Prove one end-to-end publish–subscribe round trip.

# Build a self-correcting Text-to-SQL agent with semantic caching on Amazon Bedrock

## What it is

**Architecture walkthrough with companion code, not a new managed feature.** A Strands Agents SDK agent hosted on Amazon Bedrock AgentCore Runtime generates, validates, and executes SQL, then explains the result in plain English. Amazon Bedrock Knowledge Bases backed by Amazon S3 Vectors supplies schema context. If execution fails, the agent classifies the error and generates a revised query, with up to three retries. An Amazon MemoryDB for Valkey cache uses vector search to find similar questions and a small model to verify paraphrases before reusing answers. AgentCore observability traces each question.

## Why it fits our stack

Prototype a Next.js analytics dashboard over a synthetic Amazon RDS for PostgreSQL dataset. Start with the sample’s CloudFormation backend and call AgentCore Runtime from a server-side route. Compare an uncached question, a paraphrase, and a deliberately induced schema error to see when the agent retrieves schema context, serves a cached answer, or revises its SQL.

## Gotchas

- **Similarity isn’t intent:** Questions such as “top 10” and “bottom 10” can have similar embeddings but require different answers. The walkthrough verifies candidate paraphrases with a small model and serves only near-exact matches directly.
- **Cache savings depend on repeat volume and freshness:** MemoryDB is always on, and cached results can go stale. Choose an expiration time that fits how often the underlying data changes, and measure repeat queries before budgeting for savings.
- **A retry loop isn’t an authorization layer:** Use read-only database permissions scoped to approved tables or views, enforce query validation outside the model, and keep cached results scoped to callers with the same data access.

## Official sources

- [AWS Machine Learning Blog: Build a self-correcting Text-to-SQL agent with semantic caching on Amazon Bedrock](https://aws.amazon.com/blogs/machine-learning/build-a-self-correcting-text-to-sql-agent-with-semantic-caching-on-amazon-bedrock/)
- [Companion repository (`aws-samples/sample-self-correcting-text-to-sql-agent`)](https://github.com/aws-samples/sample-self-correcting-text-to-sql-agent)
- [Amazon Bedrock AgentCore Runtime](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/agents-tools-runtime.html)

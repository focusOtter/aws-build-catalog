# Amazon NeptuneMemory

## What it is

**Open-source (Apache 2.0) MCP server** (`aws/neptune-memory`) that gives AI coding and workflow agents shared, graph-based persistent memory backed by **Amazon Neptune Analytics** in your own AWS account. It works with Kiro CLI, Claude Code, Codex, Cursor, and other MCP-compatible harnesses, capturing turns, storing decisions with reasoning/evidence, surfacing project rules automatically, and ranking agent-rated procedures. In AWS internal testing, graph-based retrieval and injection used up to 80x fewer context tokens than loading equivalent knowledge from Markdown files.

## Why it fits our stack

Useful for multi-agent or team-wide development across Next.js and AWS CDK repos where multiple people and coding harnesses need shared, queryable architectural decisions and conventions without manually syncing Markdown memory files across tools.

## Gotchas

- **Choose the right Neptune Analytics backing mode:** Supports either a provisioned **Neptune Analytics** graph (continuous/heavy team use) or **Neptune Graph Sessions** (lighter/occasional use that scales to zero when idle). There is no software license fee, but you pay for the underlying Neptune Analytics resources in your AWS account.
- **In-account deployment:** Because memory lives in your AWS account, check IAM permissions, data-retention expectations, and idle/provisioned Neptune Analytics pricing before connecting shared coding harnesses.

## Official sources

- [AWS What’s New: Amazon Neptune announces NeptuneMemory](https://aws.amazon.com/about-aws/whats-new/2026/12/neptunememory-amazon-neptune/)
- [NeptuneMemory get-started skill (`aws/neptune-memory`)](https://github.com/aws/neptune-memory/blob/main/skills/neptune-memory-get-started/SKILL.md)

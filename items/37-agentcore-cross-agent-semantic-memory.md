# Cross-agent semantic memory with Amazon Bedrock AgentCore

## What it is

**Generally available (architecture pattern).** Amazon Bedrock AgentCore memory lets multiple specialized agents (such as sales, support, and recommendations) read from and write to a shared managed memory store. It combines hierarchical namespaces (for example, `/customer-456/preferences/`), configurable extraction strategies (semantic memory for objective facts, preference memory for subjective choices), automatic consolidation, and semantic retrieval across agents.

## Why it fits our stack

For multi-agent Strands or Bedrock systems behind a Next.js frontend, a shared AgentCore memory resource avoids building custom event buses or synchronization pipelines to pass conversational context and learned customer preferences between agents. It complements document-based RAG rather than replacing it.

## Gotchas

- **Prompt injection across agents:** Untrusted user input captured by one agent can become trusted context for another. Apply Bedrock Guardrails (including the prompt attack filter) before `create_event`, place retrieved memories in a delimited data section rather than instructions, never authorize sensitive actions (like refunds) from memory alone, and grant `CreateEvent` only to agents that must write.
- **Asynchronous extraction latency:** Long-term memory extraction runs asynchronously. Pair it with synchronous short-term event retrieval when a second agent needs immediate context from an interaction that just happened.
- **Design namespaces and actor IDs up front:** Use a stable customer ID (not a session ID) as `actorId`, enforce sensitive namespace boundaries with namespace-scoped IAM conditions, and sanitize PII before calling `create_event` because extracted records are harder to remove later. Changing namespace structure later requires migrating existing memories.
- **SDK version and billing:** Requires `boto3 >= 1.43.0` for `namespaceTemplates` in `create_memory`. AgentCore memory is billed on stored events, memory records, and retrieval usage.

## Official sources

- [AWS Machine Learning Blog: Cross-agent semantic memory with AgentCore](https://aws.amazon.com/blogs/machine-learning/cross-agent-semantic-memory-with-amazon-bedrock-agentcore/)
- [Amazon Bedrock AgentCore memory documentation](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/memory.html)
- [AgentCore samples repository](https://github.com/awslabs/agentcore-samples)

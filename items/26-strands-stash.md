# Strands Stash

## What it is

Strands Stash is an open-source filesystem workspace for an agent’s notes, connected sources, and tool results. Its CLI manages a local daemon and mount. Within configured limits, Stash saves supported results to files and returns a bounded preview and path for large outputs. The harness decides what enters the model context. It can start with local notes and optionally connect to supported MCP servers or memory sources such as Bedrock AgentCore Memory.

## Why it fits our stack

Keep the Next.js UI on Vercel or Amplify and evaluate Stash alongside the agent in an AWS backend, not in the frontend. Start locally, then try the documented single-tenant AgentCore Runtime integration for a CDK-managed agent backend. A good pilot is a multi-step workflow that repeatedly reads large structured source results. Compare task success, tokens, latency, and source calls with and without Stash.

## Gotchas

- Stash 0.1 runs alongside one agent on single-tenant compute. It does not manage remote MCP OAuth credentials or support SSE transport or Windows. The Strands harness’s built-in subagent does not receive the mount in 0.1.
- On AgentCore Runtime, the mount is per session. Supply writable session storage yourself and wait for the mount to be ready before constructing the agent. Use a configured memory provider for permitted state that should reach later sessions.
- The mount is a readable working copy, not the source of record. Restrict access to it and enable write-back only for supported sources when needed. Short tasks or results the agent must read in full may see little benefit.

## Official sources

- [Introducing Strands Stash](https://strandsagents.com/blog/introducing-strands-stash/)
- [Strands Stash quickstart](https://strandsagents.com/docs/user-guide/stash/quickstart/)
- [Deploy Stash on AgentCore Runtime](https://strandsagents.com/docs/user-guide/stash/integrations/agentcore-runtime/)
- [Use Stash with Strands Agents](https://strandsagents.com/docs/user-guide/stash/integrations/strands-agents/)
- [Connect Stash sources](https://strandsagents.com/docs/user-guide/stash/guides/connect-sources/)

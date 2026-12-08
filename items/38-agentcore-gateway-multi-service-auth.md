# Unify multi-service authentication for AI agents with AgentCore Gateway

## What it is

**Architecture pattern.** Amazon Bedrock AgentCore Gateway exposes multiple backend tool servers behind a single Model Context Protocol (MCP) endpoint while handling outbound authentication, token storage, refresh, and request signing on the agent’s behalf. One gateway can combine three outbound auth strategies simultaneously: three-legged user OAuth (`3LO`, authorization code flow, such as a GitHub App), two-legged machine-to-machine OAuth (`2LO`, client credentials, such as Cognito for CI/CD), and IAM role-based SigV4 signing for internal AWS targets.

## Why it fits our stack

When a Strands or coding agent behind a Next.js app needs tools across GitHub, internal AWS APIs, and third-party services, AgentCore Gateway keeps all tokens and refresh logic out of agent code. Agents connect to one MCP endpoint, browse a merged tool catalog (`<target>___<tool>`), and never hold backend credentials; changing a backend’s auth scheme requires only a gateway config update.

## Gotchas

- **MCP protocol version `2025-11-25` is required for 3LO:** URL-mode elicitation (JSON-RPC `-32042`) surfaces the per-user OAuth consent link only when the gateway supports `2025-11-25`. Changing the protocol version after targets are registered requires recreating the gateway and re-registering targets, and `update-gateway` replaces the full configuration (re-supply existing name, role ARN, and authorizer settings).
- **Auth runs at `tools/call`, not `tools/list`:** The gateway returns cached tool definitions on discovery without triggering outbound auth; in a chained prompt, IAM and 2LO tools execute immediately while an unauthorized 3LO tool pauses for user consent.
- **Blast radius and auditability:** Scope OAuth grants per action and enforce them at the resource server (a misused 2LO credential acts as the machine client; a misused 3LO token acts as the user). Enable CloudTrail and CloudWatch Logs Insights before deploying to production.

## Official sources

- [AWS Machine Learning Blog: Unify multi-service authentication with AgentCore Gateway](https://aws.amazon.com/blogs/machine-learning/unify-multi-service-authentication-for-ai-agents-with-agentcore-gateway/)
- [Sample repository: multi-service auth gateway](https://github.com/aws-samples/sample-agentcore-multi-service-auth-gateway)
- [AgentCore Gateway documentation](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway.html)
- [AgentCore Gateway outbound authentication](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway-outbound-auth.html)

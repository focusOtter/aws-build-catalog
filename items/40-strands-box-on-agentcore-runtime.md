# Strands Box on Amazon Bedrock AgentCore Runtime

## What it is

**New AgentCore CLI deployment capability.** Deploys an AI agent inside [Strands Box](15-strands-box.md) on Amazon Bedrock AgentCore Runtime with four layers of isolation:

1. **Per-session Firecracker microVM** (AgentCore Runtime hardware boundary per session).
2. **OS sandbox + Dogwood policy engine** (Strands Box confines the agent with Linux namespaces/seccomp and intercepts files, shell commands, HTTP host/method/path, and MCP calls—including stateful rules like blocking outbound email after reading customer data).
3. **AgentCore Gateway credential injection** (Box re-routes permitted outbound requests through passthrough targets on the gateway, which injects API keys, OAuth tokens, or IAM SigV4 signatures outside the microVM so the agent only sees placeholders; AgentCore memory calls go directly to AgentCore signed by the runtime role).
4. **Optional private VPC** (`private-vpc` containment level removes internet routes so the gateway VPC endpoint is the only exit).

## Why it fits our stack

For Strands Agents that run shell commands, write code, or call external APIs behind a Next.js app, this moves Strands Box from manual Linux host packaging to a single AgentCore CLI workflow where local testing and production runs share the same Dogwood policy and keep tool credentials out of the agent’s microVM.

## Gotchas

- **Use `private-vpc` for production:** The default `contained` level does not restrict the gateway or execution role credentials to your VPC. `private-vpc` locks the gateway to VPC-only calls and scopes VPC endpoint policies to your account and execution role.
- **Box alone enforces Dogwood rules:** AgentCore Gateway does not evaluate Dogwood policies. Because Box shares the microVM kernel via namespaces/seccomp, keep the runtime execution role least-privilege (attach explicit denies in `agentcore/agentcore.json` or supply a custom `executionRoleArn`) so an escaped agent cannot abuse extra IAM permissions.
- **Teardown and log cleanup:** `agentcore remove all --yes` leaves the VPC, subnets, route table, and security groups in place because AgentCore can hold runtime ENIs for up to 8 hours; delete VPC resources afterward along with the identity credential provider and CloudWatch log groups. Policy verdicts log to the runtime’s CloudWatch log group (`"strands.box.policy.verdict" "severityNumber"`).

## Official sources

- [AWS Machine Learning Blog: Layered, policy-governed isolation with Strands Box on AgentCore Runtime](https://aws.amazon.com/blogs/machine-learning/deploy-ai-agents-with-layered-policy-governed-isolation-using-strands-box-on-amazon-bedrock-agentcore-runtime/)
- [Strands Box on GitHub](https://github.com/strands-agents/box)
- [Amazon Bedrock AgentCore Runtime Developer Guide](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/agents-tools-runtime.html)
- [AgentCore CLI documentation](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/agentcore-cli-way-to-interact.html)

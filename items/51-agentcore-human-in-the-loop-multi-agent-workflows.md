# Build human-in-the-loop multi-agent workflows with Amazon Bedrock AgentCore

## What it is

**Production architecture pattern, not a new managed workflow feature.** Amazon Finance Technology uses five specialized Strands agents on separate AgentCore runtimes to plan bank account requests, identify documents to retrieve, map form fields, interpret bank replies, and draft system-of-record updates. DynamoDB stores requests and tasks, DynamoDB Streams and Amazon SQS route ready work, and a scheduled Lambda reconciler decides whether to advance, wait, or return to an earlier checkpoint. Treasury reviewers approve bank submissions and system-of-record updates before either runs.

## Why it fits our stack

Start with a vendor-onboarding demo: host a request and approval dashboard in Next.js on Vercel or Amplify and use a CDK-managed backend with API Gateway, Lambda, EventBridge, DynamoDB, and SQS. Let one AgentCore agent draft a document checklist using a tool exposed through AgentCore Gateway, while deterministic code tracks tasks and only activates the vendor after a human approves.

## Gotchas

- **Workflow state belongs to the reconciler:** Agents and task handlers write results, not checkpoint transitions. The AWS design runs the scheduled reconciler with reserved concurrency of one to avoid races and records each transition for audit. A bank acknowledgment leaves the task open; a request for more documents can send the workflow back.
- **Keep irreversible actions outside the model:** Agents propose actions; deterministic handlers execute them after approval. Ambiguous bank replies go to Treasury instead of being treated as final.
- **Context and data handling matter:** Provide structured checklists and form profiles instead of having agents infer requirements from scratch. The AWS design passes identifiers to each task's runtime session, applies Bedrock Guardrails to model calls, and fills real values into the final PDF in code rather than sending them to the form-mapping agent.

## Official sources

- [AWS Machine Learning Blog: Build human-in-the-loop multi-agent workflows with Amazon Bedrock AgentCore](https://aws.amazon.com/blogs/machine-learning/build-human-in-the-loop-multi-agent-workflows-with-amazon-bedrock-agentcore/)
- [Amazon Bedrock AgentCore Runtime](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/agents-tools-runtime.html)
- [Amazon Bedrock AgentCore Gateway](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway.html)
- [Amazon DynamoDB Streams](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Streams.html)

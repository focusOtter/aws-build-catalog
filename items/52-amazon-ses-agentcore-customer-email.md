# Answer customer email with Amazon SES and Amazon Bedrock AgentCore

## What it is

**AWS sample built on generally available [Amazon SES Autonomous Replies](43-amazon-ses-autonomous-replies.md).** This is the inbound support counterpart to the outbound newsletter example in item 43. SES Mail Manager accepts email at a dedicated support subdomain and invokes the sample's reply engine on AgentCore Runtime. SES sends replies in the same thread, DynamoDB holds conversation state beyond an idle runtime session, and sensitive cases can go to a human in Amazon Connect Customer.

## Why it fits our stack

Use the CDK sample as a starting point for email support alongside a Next.js storefront on Vercel or Amplify. Replace the sample's JSON order data with a backend order lookup, start with read-only order status, and use the provided Connect Customer handoff or a team mailbox for anything that needs a person. SES handles threading and delivery, so the app can focus on order access and escalation rules.

## Gotchas

- **Domain authentication is not customer authorization:** The sample checks sender authentication before invoking a model and scopes every order lookup to the sender's address rather than trusting an order number alone. Code, not the model, enforces ownership, credit limits, and one credit per order.
- **Handoff is part of the design:** The sample escalates sensitive, uncertain, or out-of-policy cases and routes subsequent replies on escalated threads to a human rather than sending another AI reply. It does not use Bedrock Guardrails; AWS suggests considering one for production.
- **Plan for setup and running costs:** The sample needs a Region that supports both SES Autonomous Replies and AgentCore, a verified domain with DKIM and a custom MAIL FROM domain, and a dedicated receiving subdomain. Verify test addresses in the SES sandbox and request production access before accepting customer mail. Budget for model calls, runtime, SES and Mail Manager, DynamoDB, and any Connect Customer handoffs; the ingress point and KMS key incur charges even when no email arrives.

## Official sources

- [AWS Messaging Blog: Answer customer email with Amazon SES and Amazon Bedrock AgentCore](https://aws.amazon.com/blogs/messaging-and-targeting/answer-customer-email-with-amazon-ses-and-amazon-bedrock-agentcore/)
- [Amazon SES Autonomous Replies Developer Guide](https://docs.aws.amazon.com/ses/latest/dg/autonomous-replies.html)
- [Amazon Connect Customer email setup](https://docs.aws.amazon.com/connect/latest/adminguide/enable-email1.html)
- [AWS sample repository (`aws-samples/sample-ses-autonomous-replies`)](https://github.com/aws-samples/sample-ses-autonomous-replies)

# Strands Box

## What it is

Strands Box is an open-source, OS-level agent sandbox with file and network controls and Dogwood policies.

## Why it fits our stack

Evaluate it separately from the Next.js app and use a documented host for tool execution rather than assuming CDK-managed Lambda compatibility.

## Gotchas

The Linux release describes ARM64 Linux support in preview. Test the actual host and verify policy enforcement before allowing sensitive tools.

## Official sources

- [AWS introduction to Strands Box](https://aws.amazon.com/blogs/opensource/introducing-strands-box-ai-agent-sandboxes-powered-by-dogwood/)
- [Strands Box Linux support](https://strandsagents.com/blog/strands-box-linux-sandbox/)

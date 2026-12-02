# Lambda Web Functions

## What it is

Run port-listening Node.js apps such as Next.js and Express without rewriting routes as Lambda event handlers. AWS documents up to 128 concurrent requests per environment.

## Why it fits our stack

Try it as a Next.js host, or keep Vercel or Amplify for the frontend and run a separate HTTP service alongside CDK-managed event workers.

## Gotchas

Billing is not CPU-only: Lambda meters active CPU and also meters memory for the environment’s lifetime. The Express example binds to the Lambda-provided host and port. Check launch Regions and Node.js 24/Arm64 requirements.

## Official sources

- [AWS launch](https://aws.amazon.com/blogs/aws/announcing-aws-lambda-web-functions-for-fast-consistent-web-app-performance-anywhere/)

# Strands Evals harness optimization

## What it is

Strands Evals can search harness settings such as prompts, skills, and effort. It measures candidates against the baseline on separate test tasks and returns proposed edits for review.

## Why it fits our stack

Run it offline before shipping changes to a CDK-managed agent, independent of where Next.js runs.

## Gotchas

Start with representative tasks, evaluators, and a quality or token target. Review the diff and held-out results before applying changes.

## Official sources

- [Harness optimization in Strands Evals](https://strandsagents.com/blog/introducing-harness-optimization-strands-evals/)

# 05 · Prompt and context engineering

> **Level:** Intermediate · **Course module:** 3

Getting reliable results from models: prompt patterns, structured outputs, prompt chaining, routing, and managing what goes into the context window.

## Learning goals

- Write prompts with role, task, context, constraints and output format
- Chain and route prompts into simple workflows
- Explain why agent quality depends on what is in the context at each step

## Key concepts

- [ ] Prompt patterns (zero-shot, few-shot, chain of thought)
- [ ] Structured output (JSON, schemas)
- [ ] Prompt chaining and routing workflows
- [ ] Context engineering: selection, compression, memory
- [ ] Prompt injection basics

_Tick a concept once this folder has at least one merged contribution that explains it._

## Recommended reading

- [Anthropic: Prompt engineering overview](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview)
- [Anthropic: Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)

## How this folder is organised

```text
05-prompt-and-context-engineering/
├── README.md        ← this page
└── examples/        ← one sub-folder per contribution
    └── <short-name>/
        ├── README.md    ← based on _templates/example-README.md
        └── ...          ← diagrams, configs, notebooks, screenshots
```

Architecture cards for this topic go in [`/atlas`](../atlas/) and should link back here.

## Contribution ideas

Good first contributions for this topic:

- A prompt pattern library with before/after examples
- A routing workflow diagram
- Architecture cards: prompt chaining, routing

See [CONTRIBUTING.md](../CONTRIBUTING.md) before opening a pull request.

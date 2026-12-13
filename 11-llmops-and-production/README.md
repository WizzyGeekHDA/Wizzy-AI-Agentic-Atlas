# 11 · LLMOps: deploy, scale, operate

> **Level:** Expert · **Course module:** 8

Running AI in production: gateways, model routing, caching, evals, observability, cost per task, and build/buy/partner decisions.

## Learning goals

- Draw a production AI stack
- Design an evaluation plan for an AI feature
- Estimate cost per task across models and architectures

## Key concepts

- [ ] AI gateway and model routing
- [ ] Prompt and semantic caching
- [ ] Evals (offline, online, LLM-as-judge)
- [ ] Observability and tracing
- [ ] Cost per task and token economics
- [ ] Build vs buy vs partner

_Tick a concept once this folder has at least one merged contribution that explains it._

## Recommended reading

- [Chip Huyen: Building a Generative AI Platform](https://huyenchip.com/2024/07/25/genai-platform.html)
- [OpenTelemetry GenAI semantic conventions](https://opentelemetry.io/docs/specs/semconv/gen-ai/)

## How this folder is organised

```text
11-llmops-and-production/
├── README.md        ← this page
└── examples/        ← one sub-folder per contribution
    └── <short-name>/
        ├── README.md    ← based on _templates/example-README.md
        └── ...          ← diagrams, configs, notebooks, screenshots
```

Architecture cards for this topic go in [`/atlas`](../atlas/) and should link back here.

## Contribution ideas

Good first contributions for this topic:

- A production stack reference diagram
- A cost-per-task calculator (spreadsheet)
- An eval plan template

See [CONTRIBUTING.md](../CONTRIBUTING.md) before opening a pull request.

# Wizzy AI & Agentic Atlas

An open, community-built map of the main topics of AI and agentic systems, created by participants of the **MIT xPRO AI Products & Agentic Solutions** program (Dec 2026 – Feb 2027 cohort) and open to anyone who wants to learn.

Each folder covers one topic. Folders are numbered: **the higher the number, the more advanced the topic.** Start at `01` if you are new to AI, or jump to the topic of the week.

> This is an unofficial, student-run project. It is not affiliated with or endorsed by MIT or MIT xPRO, and it does not contain course materials or graded work. See [Academic integrity](#academic-integrity).

## Learning path

| Folder | Topic | Level | Course module |
|--------|-------|-------|:---:|
| [00-technology-benchmark](00-technology-benchmark/) | Languages, protocols (REST, GraphQL, gRPC, MCP, A2A…), the layers of an AI app, and a security register | Reference | all |
| [01-ai-fundamentals](01-ai-fundamentals/) | What AI is, the AI design process, the single LLM call | Beginner | 1 |
| [02-machine-learning](02-machine-learning/) | Classic ML and the ML pipeline | Beginner | 2 |
| [03-deep-learning](03-deep-learning/) | Neural networks, CNNs, autoencoders, GANs | Beginner → Intermediate | 2 |
| [04-generative-ai-and-transformers](04-generative-ai-and-transformers/) | Tokens, embeddings, attention, LLMs | Intermediate | 3 |
| [05-prompt-and-context-engineering](05-prompt-and-context-engineering/) | Prompt patterns, chaining, routing, context | Intermediate | 3 |
| [06-rag](06-rag/) | Retrieval-augmented generation and its variants | Intermediate | 3 |
| [07-ai-agents-and-mcp](07-ai-agents-and-mcp/) | Agent loop, tools, MCP, always-on agents | Intermediate → Advanced | 4 |
| [08-guardrails-and-human-oversight](08-guardrails-and-human-oversight/) | Guardrails, human-in-the-loop, physical AI | Advanced | 5 |
| [09-ai-powered-apps](09-ai-powered-apps/) | Copilots, generative UI, coding agents | Advanced | 6 |
| [10-multi-agent-systems](10-multi-agent-systems/) | Orchestrator-workers, A2A, superminds | Advanced | 7 |
| [11-llmops-and-production](11-llmops-and-production/) | Gateways, evals, observability, cost | Expert | 8 |
| [12-ai-business-cases](12-ai-business-cases/) | KPIs, reference architecture, pilots | Expert | 9 |
| [atlas](atlas/) | One-page **architecture cards** for every pattern | All | all |

## What you can contribute

You do **not** need to code. Useful contributions include:

- **Architecture cards**: a one-page diagram + explanation of a pattern ([template](_templates/architecture-card.md))
- **Explainers**: a concept explained in plain language, with a diagram
- **No-code experiments**: what you tried in ChatGPT, Claude, Cursor, n8n or OpenClaw, with screenshots and lessons learned
- **Code examples**: small, runnable, well-commented examples in any language
- **Security register entries**: public vulnerabilities in AI stacks, with fixed versions and patching steps ([page](00-technology-benchmark/00-security-and-vulnerabilities.md))
- **Toolbox entries**: coding agents, skills, MCP servers and other ready-to-use elements for agentic coding ([catalog](00-technology-benchmark/06-agentic-toolbox/))
- **Benchmark updates**: new technologies, corrected ratings, fresher sources in `00-technology-benchmark`
- **Reviews**: reading and commenting on other people's pull requests

Read [CONTRIBUTING.md](CONTRIBUTING.md) to get started. First time on GitHub? The guide explains how to contribute directly from the browser.

## Academic integrity

- Do **not** publish graded checkpoint or capstone answers, quiz answers, or anything that would let someone copy graded work.
- Do **not** copy course videos, slides, notebooks or text. Link to public sources and write in your own words.
- Use **synthetic or fictional data only**. No confidential company data and no personal data.

## Repository structure

```text
.
├── 00-technology-benchmark/   reference: layers, languages, protocols
├── 01-… to 12-…/              one folder per topic, simple → advanced
│   ├── README.md              goals, concepts, readings, contribution ideas
│   └── examples/              contributions, one sub-folder each
├── atlas/                     architecture cards
├── _templates/                templates for cards and examples
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── SECURITY.md                how to report security problems
└── LICENSE                    MIT
```

## Contributors

Thanks to everyone who contributes. Add yourself to [CONTRIBUTORS.md](CONTRIBUTORS.md) in your first pull request.

## License

Code and text are released under the [MIT License](LICENSE). Linked external resources keep their own licenses.

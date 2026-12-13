# 07 · AI agents, tools and MCP

> **Level:** Intermediate → Advanced · **Course module:** 4

Agents that plan and act: the agent loop, tool use, memory, the Model Context Protocol (MCP) and always-on agents.

## Learning goals

- Explain the agent loop (reason → act → observe) and when to use an agent instead of a workflow
- Describe MCP: host, client, server, tools, resources and prompts
- Draw an agent harness: trigger, loop, tools, context, permissions, logs

## Key concepts

- [ ] Workflows vs agents
- [ ] ReAct and the agent loop
- [ ] Tool use and function calling
- [ ] Memory (short-term, long-term)
- [ ] Model Context Protocol (MCP)
- [ ] Always-on / scheduled agents
- [ ] Agent harnesses (coding agents, OpenClaw)

_Tick a concept once this folder has at least one merged contribution that explains it._

## Recommended reading

- [Lilian Weng: LLM Powered Autonomous Agents](https://lilianweng.github.io/posts/2023-06-23-agent/)
- [Model Context Protocol documentation](https://modelcontextprotocol.io)
- [Anthropic: Writing effective tools for agents](https://www.anthropic.com/engineering/writing-tools-for-agents)

## How this folder is organised

```text
07-ai-agents-and-mcp/
├── README.md        ← this page
└── examples/        ← one sub-folder per contribution
    └── <short-name>/
        ├── README.md    ← based on _templates/example-README.md
        └── ...          ← diagrams, configs, notebooks, screenshots
```

Architecture cards for this topic go in [`/atlas`](../atlas/) and should link back here.

## Contribution ideas

Good first contributions for this topic:

- An annotated MCP architecture diagram
- A catalogue of useful public MCP servers by use case
- Architecture cards: agent loop, MCP, always-on agent

See [CONTRIBUTING.md](../CONTRIBUTING.md) before opening a pull request.

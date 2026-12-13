# Agent frameworks and SDKs

Use these when **the agent you build is the product**: a support agent, a research assistant, an internal automation. For the bigger picture of where they fit, see [AI platform building blocks](../04-ai-platform-building-blocks.md).

| Framework | Language | Install | Best for | License |
|-----------|----------|---------|----------|---------|
| [Claude Agent SDK](#claude-agent-sdk) | Python, TypeScript | `pip install claude-agent-sdk` / `npm install @anthropic-ai/claude-agent-sdk` | Agents with Claude Code's harness: tools, files, skills, MCP | See package |
| [CrewAI](#crewai) | Python | `pip install crewai` | Role-based multi-agent teams | MIT |
| [Google ADK](#google-adk) | Python (and others) | `pip install google-adk` | Agents on Google Cloud, A2A support | Apache-2.0 |
| [LangGraph](#langgraph) | Python, TypeScript | `pip install langgraph` | Stateful, controllable agent graphs | MIT |
| [Mastra](#mastra) | TypeScript | `npm install @mastra/core` | Agents and workflows in TypeScript apps | See package |
| [OpenAI Agents SDK](#openai-agents-sdk) | Python, TypeScript | `pip install openai-agents` / `npm install @openai/agents` | Lightweight agents with handoffs and guardrails | MIT |
| [Pydantic AI](#pydantic-ai) | Python | `pip install pydantic-ai` | Type-safe agents with structured outputs | MIT |

## Entries

### Claude Agent SDK

- **What it is:** the same agent harness that powers Claude Code, as a library.
- **Benefits:** file, shell and web tools, context management, subagents, skills, plugins and MCP built in; less code to a working agent.
- **Limitations:** Claude models only; a powerful harness needs careful permission settings.
- **Link:** <https://code.claude.com/docs/en/agent-sdk/overview>
- **Last checked:** 2026-12-13

### CrewAI

- **What it is:** a framework for teams of agents with roles, goals and tasks.
- **Benefits:** intuitive "crew" mental model; quick to prototype multi-agent flows.
- **Limitations:** multi-agent designs cost more and are harder to debug; see the multi-agent trade-offs in [10-multi-agent-systems](../../10-multi-agent-systems/).
- **Link:** <https://github.com/crewAIInc/crewAI>
- **Last checked:** 2026-12-13

### Google ADK

- **What it is:** Google's Agent Development Kit for building and deploying agents.
- **Benefits:** model-agnostic by design but optimized for Gemini; built-in evaluation; A2A support; deploys to Google Cloud.
- **Limitations:** best experience on Google Cloud.
- **Link:** <https://github.com/google/adk-python>
- **Last checked:** 2026-12-13

### LangGraph

- **What it is:** a low-level library for building agents as graphs of steps with persistent state.
- **Benefits:** fine control over the loop, human-in-the-loop interrupts, durable execution; large ecosystem.
- **Limitations:** steeper learning curve; check the [security register](../00-security-and-vulnerabilities.md) for its 2026 checkpoint advisories.
- **Link:** <https://github.com/langchain-ai/langgraph>
- **Last checked:** 2026-12-13

### Mastra

- **What it is:** a TypeScript framework for agents, workflows, RAG and evals.
- **Benefits:** one language for the web app and the agent; good developer experience.
- **Limitations:** a younger ecosystem than the Python frameworks.
- **Link:** <https://mastra.ai>
- **Last checked:** 2026-12-13

### OpenAI Agents SDK

- **What it is:** OpenAI's lightweight framework with agents, tools, handoffs, guardrails and tracing.
- **Benefits:** small API surface, easy to learn; built-in tracing; works with other providers too.
- **Limitations:** fewer high-level features than larger frameworks.
- **Link:** <https://github.com/openai/openai-agents-python>
- **Last checked:** 2026-12-13

### Pydantic AI

- **What it is:** an agent framework from the Pydantic team, built around typed, validated outputs.
- **Benefits:** type safety and structured outputs; model-agnostic; good testing story.
- **Limitations:** Python only.
- **Link:** <https://ai.pydantic.dev>
- **Last checked:** 2026-12-13

---
_Last reviewed: 13 December 2026._

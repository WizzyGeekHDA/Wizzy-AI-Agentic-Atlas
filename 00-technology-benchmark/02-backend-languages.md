# Back-end languages

The back end holds three layers of an AI application: the **API and edge layer** (security, routing), the **orchestration layer** (workflows, agents, guardrails) and, sometimes, the **model layer** (serving your own models). Different languages shine in different layers.

## Languages

| Language | Advantages for AI | Limits | Best layer | Choose it when |
|----------|-------------------|--------|------------|----------------|
| **Python** | The language of AI research and data science. First-class SDK from every model provider. Almost every framework exists here first (LangGraph, LlamaIndex, CrewAI, PydanticAI, Hugging Face, PyTorch, scikit-learn). | Slower and less suited to high-concurrency services; packaging can be messy | Orchestration, model, data | You work with ML, data, RAG or agents. **Default for AI logic.** |
| **TypeScript (Node.js, Bun, Deno)** | Same language as the front end; excellent at many simultaneous connections (streaming, WebSockets); strong AI SDKs (Vercel AI SDK, Mastra, provider SDKs); official MCP SDK | Fewer ML and data-science libraries | API, orchestration | Full-stack web AI products, MCP servers, real-time chat. **Default for product teams.** |
| **Go** | Fast, simple, very easy to deploy (one binary), great concurrency. Used for gateways and infrastructure. Official MCP SDK. | Small ML ecosystem, more verbose | API and edge, infrastructure | AI gateways, high-traffic APIs, MCP servers, platform tooling |
| **Java / Kotlin (JVM)** | Enterprise standard, mature tooling, strong typing; Spring AI and LangChain4j bring AI to existing systems | Heavier, slower to iterate | API, orchestration in enterprises | Adding AI to existing Java systems (banks, insurers, telecoms) |
| **C# (.NET)** | Microsoft ecosystem, Semantic Kernel and Microsoft Agent Framework, Azure integration | Mostly Microsoft-centred | API, orchestration | Organisations on Microsoft/Azure |
| **Rust** | Maximum speed and memory safety; used inside many AI tools (tokenizers, Hugging Face TGI, vector DBs like Qdrant) | Steep learning curve, slower development | Model serving, infrastructure, performance-critical parts | Building infrastructure, not business logic |
| **C++ / CUDA** | Runs the models themselves on GPUs (PyTorch internals, llama.cpp, TensorRT) | Very specialised | Model runtime | You optimise inference or build model runtimes |
| **SQL** | Talks to data where it lives; text-to-SQL is a top enterprise AI use case; vector search inside PostgreSQL (pgvector) | Not a general-purpose language | Data | Always useful to know alongside another language |

## No-code and low-code back ends

Not every AI back end needs code. Visual tools can host the orchestration layer:

| Tool type | Examples | Advantages | Limits |
|-----------|----------|------------|--------|
| Visual workflow automation | n8n, Make, Zapier | Fast, many connectors, easy to show to business people | Complex logic and testing get hard |
| Agent builders | OpenAI Agent Builder, Microsoft Copilot Studio, Dify, Flowise | Agents with tools and knowledge without code | Vendor lock-in, limited control |
| Always-on agent harnesses | OpenClaw (used in the course) | Agents triggered by channels and schedules, extended with skills | Needs care with permissions and security |

## Rating summary

| Need | Python | TypeScript | Go | Java/Kotlin | C# | Rust |
|------|:---:|:---:|:---:|:---:|:---:|:---:|
| Agents and RAG | ★★★ | ★★★ | ★★ | ★★ | ★★ | ★ |
| Classic ML / data science | ★★★ | ★ | ★ | ★★ | ★★ | ★ |
| Real-time streaming APIs | ★★ | ★★★ | ★★★ | ★★ | ★★ | ★★★ |
| MCP servers | ★★★ | ★★★ | ★★★ | ★★ | ★★ | ★★ |
| Enterprise integration | ★★ | ★★ | ★★ | ★★★ | ★★★ | ★ |
| Learning curve (more stars = easier) | ★★★ | ★★ | ★★ | ★ | ★★ | ★ |

## A common pattern: two languages

Many real AI products use **TypeScript** for the web app and API, and **Python** for the AI services (RAG pipelines, ML models, evaluations). They talk to each other over REST or gRPC. Small teams often go all-TypeScript or all-Python to keep things simple.

---
_Last reviewed: 13 December 2026._

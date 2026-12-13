# 00 · Technology benchmark

> **Level:** Reference (read any time) · **Course module:** all

This folder is the map of the technologies you can use to build an AI or agentic application. It explains each **layer** of an AI app, the **languages** you can use on the front end and back end, and the **protocols** an AI system uses to talk to people, to other software and to other agents. For each one it says what it is good at, where it struggles, and when to choose it.

It is written for people who design AI products, not only for developers. You do not need to code to use it.

## The layers of an AI application

Almost every AI or agentic application has the same six layers. Each layer has its own job, its own technologies and its own trade-offs.

```mermaid
flowchart TB
    U([People and channels<br/>web, mobile, chat, voice, email]) --> P
    subgraph APP[Your AI application]
      P[1 · Presentation layer<br/>UI, chat, copilots] -->|REST · SSE · WebSocket · AG-UI| A
      A[2 · API and edge layer<br/>gateway, auth, rate limits] --> O
      O[3 · Orchestration layer<br/>workflows, agent loop, guardrails] --> M
      M[4 · Model layer<br/>LLMs, ML models, embeddings]
      O --> D[5 · Data and memory layer<br/>databases, vector stores, files]
      O --> I[6 · Integration layer<br/>tools and external systems]
    end
    I -->|MCP| T[(Tools and data:<br/>CRM, ERP, docs, APIs)]
    I -->|A2A| X[(Other agents)]
    I -->|REST · GraphQL · gRPC · webhooks · queues| S[(Enterprise systems)]
```

| # | Layer | Its job | Typical technologies | Why this layer matters |
|---|-------|---------|----------------------|------------------------|
| 1 | **Presentation** | Lets people talk to the AI and see what it does | TypeScript + React/Next.js, Vue, Svelte, Swift, Kotlin, Flutter, Streamlit/Gradio | Trust and adoption are won or lost here: streaming answers, showing sources, asking for approval |
| 2 | **API and edge** | One secure front door for every client | API gateway, OAuth 2.1/OIDC, rate limiting, AI gateway | Centralises security, quotas and cost control; lets you swap models without touching the UI |
| 3 | **Orchestration** | Runs the workflow or agent loop, calls tools, applies guardrails | Python or TypeScript with agent SDKs and frameworks, workflow engines, no-code tools (n8n…) | This is where the "intelligence architecture" lives: the decisions about workflow vs agent, single vs multi-agent |
| 4 | **Model** | Generates, classifies, predicts, embeds | Hosted LLM APIs, open-weight models (served with vLLM, Ollama…), classic ML models | Choosing the right model per task controls quality, latency and cost |
| 5 | **Data and memory** | Stores knowledge, conversation memory, logs | PostgreSQL (+ pgvector), vector databases, object storage, caches (Redis) | RAG quality depends on this layer far more than on the model |
| 6 | **Integration** | Connects the AI to the rest of the world | MCP, A2A, REST, GraphQL, gRPC, webhooks, message queues | Without it an agent can only talk; with it, an agent can act |

## What is in this folder

| File | What it covers |
|------|----------------|
| [00-security-and-vulnerabilities.md](00-security-and-vulnerabilities.md) | Community register of public vulnerabilities from 2026 onwards, with fixed versions and safe production patching steps |
| [01-frontend-languages.md](01-frontend-languages.md) | Languages and frameworks for the presentation layer |
| [02-backend-languages.md](02-backend-languages.md) | Languages for the API, orchestration and model layers |
| [03-communication-protocols.md](03-communication-protocols.md) | Protocols to communicate with users, systems and agents: REST, GraphQL, gRPC, WebSockets, SSE, webhooks, queues, MCP, A2A, AG-UI |
| [04-ai-platform-building-blocks.md](04-ai-platform-building-blocks.md) | The AI-specific components: model APIs, model serving, vector stores, agent frameworks, observability |
| [05-choosing-a-stack.md](05-choosing-a-stack.md) | Ready-made stack recommendations for common project types |
| [06-agentic-toolbox/](06-agentic-toolbox/) | Community catalog of ready-to-use agentic coding elements: coding agents, Agent Skills, MCP servers, plugins, rules files, frameworks, evals and security tools |
| [07-ai-models.md](07-ai-models.md) | Paid (proprietary) and open-weight models: API model IDs, release dates, parameters, context, prices, licenses and the hardware needed to run open models |

## How to read the ratings

Tables use a simple scale so that people without a technical background can compare quickly:

- ★★★ strong fit, widely used for this purpose
- ★★ works well with some effort
- ★ possible but unusual or limited

Ratings are a shared opinion of the cohort, not a measurement. If you disagree, open a pull request that changes the rating and explains why.

## Keeping this benchmark up to date

AI protocols and tools move fast. Every page ends with a **"Last reviewed"** date. When you update a page, change the date and add the source you used. Prefer official documentation and specifications over blog posts.

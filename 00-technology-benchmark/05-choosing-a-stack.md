# Choosing a stack

Starting points for the kinds of projects the cohort is likely to build. Each one lists a stack per layer and why. Add your own scenario by pull request.

## 1. Class demo or proof of concept (no or little code)

| Layer | Choice | Why |
|-------|--------|-----|
| Presentation | ChatGPT / Claude projects, or Streamlit / Gradio | Zero front-end work |
| Orchestration | n8n or an agent builder | Visual, easy to explain in a presentation |
| Model | Hosted model API | No infrastructure |
| Integration | Built-in connectors, MCP servers | Real data access in minutes |
| Data | Uploaded synthetic files | Respects the course's synthetic-data rule |

## 2. Internal knowledge assistant (RAG)

| Layer | Choice | Why |
|-------|--------|-----|
| Presentation | Next.js (TypeScript) or a Teams/Slack bot | Where employees already work |
| API and edge | AI gateway + company SSO (OIDC) | Access control and cost tracking |
| Orchestration | Python with LlamaIndex or LangGraph | Best RAG tooling |
| Model | Hosted LLM + embedding model | Quality without GPUs |
| Data | PostgreSQL + pgvector, or a vector DB with hybrid search | Retrieval quality is everything |
| Integration | MCP servers for SharePoint/Drive/Confluence | Reusable connectors |
| Protocols | REST + SSE to the UI | Simple and streaming |

## 3. Customer-facing copilot inside a web product

| Layer | Choice | Why |
|-------|--------|-----|
| Presentation | React/Next.js + Vercel AI SDK or CopilotKit (AG-UI) | Streaming, generative UI, approvals |
| Orchestration | TypeScript agent framework, same codebase | One language for the team |
| Model | Two models via a gateway: small and fast for routing, larger for hard requests | Cost and latency control |
| Integration | Your own REST/GraphQL APIs exposed as tools | The copilot acts on the product's real features |
| Ops | Tracing + evals before each release | Avoid regressions in front of customers |

## 4. Always-on operations agent

| Layer | Choice | Why |
|-------|--------|-----|
| Triggers | Webhooks, schedules, email/Slack channels | The agent reacts to events, not chat |
| Orchestration | Agent harness (e.g. OpenClaw, Claude Agent SDK) + durable workflow engine | Long-running, retryable work |
| Integration | MCP for tools; message queue for jobs | Standard connectors, reliability |
| Guardrails | Permission tiers + human approval for irreversible actions | Safety |
| Ops | Full audit log of every tool call | Accountability |

## 5. Multi-agent system across teams

| Layer | Choice | Why |
|-------|--------|-----|
| Orchestration | Orchestrator agent + specialist agents | Parallel, specialised work |
| Agent ↔ agent | A2A between agents owned by different teams or vendors | Vendor-neutral delegation |
| Agent ↔ tools | MCP inside each agent | Each agent keeps its own tools |
| Internal transport | gRPC or a message queue | Speed and reliability |
| Ops | Distributed tracing across agents | Debug who did what |

---
_Last reviewed: 13 December 2026._

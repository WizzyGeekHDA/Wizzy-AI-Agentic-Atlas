# Communication protocols

An AI application talks in three directions. Each direction has its own protocols:

```mermaid
flowchart LR
    H([People]) <-->|REST · SSE · WebSocket · WebRTC · AG-UI| APP[AI application / agent]
    APP <-->|MCP| T[(Tools and data)]
    APP <-->|A2A| AG([Other agents])
    APP <-->|REST · GraphQL · gRPC · webhooks · queues| SYS[(Enterprise systems)]
```

1. **Agent ↔ people** (through the front end): how answers stream to the user and how the user approves actions.
2. **Agent ↔ tools, data and systems**: how the agent reads information and takes actions.
3. **Agent ↔ agent**: how independent agents, possibly from different companies, delegate work to each other.

## Quick comparison

| Protocol | Direction | Style | Strengths | Weaknesses | Typical AI use |
|----------|-----------|-------|-----------|------------|----------------|
| **REST (HTTP + JSON)** | Any | Request / response | Universal, simple, cacheable, every tool supports it | One round trip per request; no push from server | Calling model APIs, exposing your AI service, most enterprise integrations |
| **GraphQL** | App ↔ systems | Query language over HTTP | Client asks for exactly the fields it needs; one endpoint; strongly typed schema | More complex server; caching harder | Letting an agent query rich business data in one call |
| **gRPC** | Service ↔ service | Binary RPC over HTTP/2 | Very fast, strongly typed contracts (Protocol Buffers), streaming both ways | Not browser-friendly without a proxy; binary is harder to debug | Internal calls between microservices, model inference servers |
| **Server-Sent Events (SSE)** | Server → client | One-way stream over HTTP | Simple, works through proxies; the standard way LLM APIs stream tokens | One direction only | Streaming model answers to the UI |
| **WebSockets** | Two-way | Persistent full-duplex connection | Real-time in both directions, low latency | Stateful connections are harder to scale | Live chat, collaborative AI editors, realtime voice APIs |
| **WebRTC** | Two-way, media | Peer-to-peer audio/video/data | Lowest latency for voice and video | Complex setup (signalling, NAT traversal) | Voice agents, live video understanding |
| **Webhooks** | System → app | HTTP callback on an event | Event-driven, no polling, very simple | Receiver must be reachable and secure; retries to manage | Triggering an agent when a ticket, email or payment arrives |
| **Message queues / event streaming** (Kafka, RabbitMQ/AMQP, cloud queues) | Service ↔ service | Asynchronous messages | Decoupling, buffering, reliability, scale | More infrastructure to run | Long-running agent jobs, batch AI processing, event-driven agents |
| **MCP** (Model Context Protocol) | Agent → tools and data | JSON-RPC over stdio or Streamable HTTP | One standard way to plug any tool into any AI app; huge ecosystem of servers | Security of third-party servers must be managed | Giving an agent access to CRM, files, databases, SaaS |
| **A2A** (Agent2Agent) | Agent ↔ agent | JSON-RPC / gRPC / REST over HTTP, Agent Cards | Agents from different vendors can discover each other and delegate tasks without sharing internals | Younger ecosystem; adds a network hop and trust questions | Multi-agent systems across teams or companies |
| **AG-UI** (Agent-User Interaction) | Agent ↔ front end | Event stream (SSE/WebSocket) | Standard events for messages, tool calls, state and human approval in the UI | Young, mostly adopted by agent frameworks | Connecting an agent back end to a rich interactive UI |

## The classic protocols

### REST

The default of the web. Resources (`/customers/42`) are read and changed with HTTP verbs (`GET`, `POST`, `PUT`, `DELETE`). Almost every model provider (chat/completions and responses APIs) and every SaaS product exposes REST.

- **Advantage for AI:** an agent can call almost any system with REST, and an OpenAPI description can be turned into tools automatically.
- **Choose it when:** you expose or consume a public API. It is the safe default.

### GraphQL

The client sends a query describing the shape of the data it wants and gets exactly that back.

- **Advantage for AI:** fewer calls and fewer wasted tokens, because the agent fetches only the fields it needs; the schema documents itself, which helps a model write correct queries.
- **Choose it when:** the data is a rich graph (customers → orders → products) and many clients need different views.

### gRPC

Services define their methods in a `.proto` contract and exchange compact binary messages over HTTP/2.

- **Advantage for AI:** speed and strict contracts between internal services, with streaming in both directions. Inference servers (e.g. NVIDIA Triton) and A2A offer gRPC bindings.
- **Choose it when:** two of your own services talk to each other at high volume.

### SSE, WebSockets and WebRTC (real-time)

- **SSE** is how nearly every LLM API streams tokens: simple, one-way, HTTP-friendly.
- **WebSockets** add two-way real time: the user can interrupt, and the server can push updates.
- **WebRTC** is for media: realtime voice agents use it for the lowest latency.

### Webhooks and message queues (event-driven)

Agents are increasingly **triggered by events**, not by a person typing. A webhook (an HTTP call sent by another system when something happens) or a message on a queue starts the agent. Queues also make long jobs reliable: the agent can retry, and the work survives a crash.

## The AI-native protocols

### MCP: Model Context Protocol

MCP standardises how an AI application connects to tools and data, "like USB-C for AI".

- **Roles:** a **host** (the AI app, e.g. a chat app or IDE) runs one **client** per **server**; each server exposes **tools** (actions), **resources** (data) and **prompts** (templates).
- **Transports:** `stdio` for local servers, **Streamable HTTP** for remote servers. The older HTTP+SSE transport is deprecated.
- **2026-07-28 specification:** makes the protocol stateless (no more initialisation handshake or session ID, so any server instance behind a load balancer can answer any request), adds routing headers for gateways, introduces an extensions framework (including MCP Apps for interactive UI, and Tasks for long-running work), and tightens OAuth-based authorisation.
- **Governance:** MCP is now hosted by the Agentic AI Foundation under the Linux Foundation.
- **Advantages:** write an integration once and use it in every MCP-compatible app; thousands of existing servers; clear separation between the agent and the systems it touches.
- **Watch out for:** a third-party MCP server is code with access to your data. Review it, limit its permissions and keep a human approval step for risky actions.

### A2A: Agent2Agent protocol

A2A lets independent agents, built with different frameworks or by different companies, work together without exposing their internal memory or tools.

- **Key ideas:** each agent publishes an **Agent Card** (who it is, what skills it has, how to authenticate); a client agent sends it a **task**; the remote agent returns status updates and **artifacts**. Supports synchronous calls, streaming and push notifications for long tasks.
- **Governance:** started by Google in 2025, donated to the Linux Foundation, and moved to the Agentic AI Foundation in 2026; supported by more than 150 organisations.
- **Advantages:** vendor-neutral delegation between agents; agents stay "opaque", which protects intellectual property and security.
- **MCP vs A2A:** MCP connects an agent to **tools** (the agent stays in control). A2A connects an agent to **another agent** (which makes its own decisions). Many systems use both.

### AG-UI: Agent-User Interaction protocol

An open, event-based protocol (started by CopilotKit) that standardises how an agent back end streams messages, tool calls, state changes and approval requests to a front end.

- **Advantage:** any AG-UI-compatible front end can work with any compatible agent framework.
- **Choose it when:** your agent needs a rich UI beyond a plain chat box.

## How to choose

| If you need to… | Use |
|-----------------|-----|
| Call a model or expose a simple AI service | REST (+ SSE for streaming) |
| Stream answers to a web UI | SSE, or WebSockets if the user must interrupt |
| Build a voice agent | WebRTC or WebSockets with a realtime speech API |
| Let an agent use your company's tools and data | MCP |
| Let your agent delegate to agents owned by other teams or companies | A2A |
| Start an agent when something happens elsewhere | Webhooks or a message queue |
| Run long or high-volume background AI jobs reliably | Message queue |
| Connect your own internal services at high speed | gRPC |
| Let clients query complex business data flexibly | GraphQL |

## Security checklist for any protocol

- Authenticate every call (OAuth 2.1 / OIDC, API keys stored in a secret manager, never in code).
- Give the agent the **least privilege** it needs, and separate read tools from write tools.
- Treat everything that comes back from a tool, a web page or another agent as **untrusted input** (prompt injection).
- Log every tool call and agent-to-agent exchange so a human can audit it.
- Require human approval for actions that cannot be undone (payments, deletions, external messages).

## Sources

- [MCP specification and changelog](https://modelcontextprotocol.io/specification/latest/changelog)
- [MCP blog: the 2026-07-28 specification](https://blog.modelcontextprotocol.io/posts/2026-07-28/)
- [A2A protocol](https://a2a-protocol.org)
- [Linux Foundation: A2A passes 150 organisations](https://linuxfoundation.org/press/a2a-protocol-surpasses-150-organizations-lands-in-major-cloud-platforms-and-sees-enterprise-production-use-in-first-year)
- [Axios: A2A moves to the Agentic AI Foundation (Aug 2026)](https://axios.com/2026/08/17/a2a-agentic-ai-foundation-open-ai-standards)
- [AG-UI documentation](https://docs.ag-ui.com)

---
_Last reviewed: 13 December 2026._

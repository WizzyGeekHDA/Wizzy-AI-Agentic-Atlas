# Architecture atlas

One-page **architecture cards**, one per pattern, from the simplest (a single model call) to full enterprise reference architectures. Every card follows the [card template](../_templates/architecture-card.md) so they can be compared side by side.

Name each card `NN-short-name.md`, where `NN` is the number of the topic folder it belongs to (for example `06-contextual-rag.md`).

## Cards wanted

| Topic | Cards |
|-------|-------|
| 01 | Single LLM call |
| 02 | Classic ML pipeline · ML model as a tool |
| 04 | One LLM request end to end |
| 05 | Prompt chaining · Routing |
| 06 | Naive RAG · Hybrid search + reranking · Contextual retrieval · GraphRAG · Agentic RAG |
| 07 | Agent loop (ReAct) · MCP host/client/server · Always-on agent |
| 08 | Guardrails stack · Human approval gate · Physical AI loop |
| 09 | Copilot · Coding agent harness · Generative UI |
| 10 | Orchestrator-workers · Evaluator-optimizer · A2A delegation |
| 11 | Production AI stack · AI gateway |
| 12 | Enterprise reference architecture |

Claim a card by opening an issue with the "New architecture card" template.

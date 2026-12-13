# AI platform building blocks

Beyond languages and protocols, AI applications are assembled from a set of specialised components. This page lists them by layer, with the advantage each one brings. Product names are examples, not endorsements; add others by pull request.

| Layer | Building block | What it gives you | Examples |
|-------|----------------|-------------------|----------|
| Model | **Hosted model APIs** | Frontier quality with no infrastructure; pay per token | Anthropic Claude, OpenAI, Google Gemini, Mistral |
| Model | **Open-weight models** | Control, privacy, on-premise or on-device, no per-token fee | Llama, Mistral, Qwen, Gemma, DeepSeek |
| Model | **Model serving** | Run open models efficiently | vLLM, Ollama, llama.cpp, Hugging Face TGI, NVIDIA Triton |
| Model | **Classic ML** | Cheap, explainable scoring, forecasting and classification | scikit-learn, XGBoost, cloud AutoML |
| Data | **Relational database + vectors** | One database for business data and embeddings | PostgreSQL + pgvector |
| Data | **Vector databases** | Fast similarity search at scale, hybrid search | Qdrant, Weaviate, Pinecone, Milvus, Chroma |
| Data | **Graph databases** | Relationships for GraphRAG and knowledge graphs | Neo4j |
| Data | **Cache** | Lower cost and latency for repeated prompts | Redis, provider prompt caching |
| Orchestration | **Agent SDKs and frameworks** | Agent loop, tools, memory, handoffs out of the box | Claude Agent SDK, OpenAI Agents SDK, Google ADK, LangGraph, LlamaIndex, CrewAI, Microsoft Agent Framework, PydanticAI, Mastra |
| Orchestration | **Workflow engines** | Durable, retryable long-running processes | Temporal, n8n, cloud step functions |
| API and edge | **AI gateway** | One entry point for all models: routing, fallbacks, quotas, cost tracking, guardrails | LiteLLM, Portkey, Cloudflare AI Gateway, cloud API gateways |
| Integration | **MCP servers and registries** | Ready-made connectors to tools and data | Official MCP registry, vendor MCP servers |
| Ops | **Observability and evals** | Traces of every model and tool call, quality scores, regressions | OpenTelemetry GenAI conventions, Langfuse, LangSmith, Arize Phoenix |
| Ops | **Guardrails** | Filter inputs and outputs, detect PII and prompt injection | Provider safety filters, NeMo Guardrails, Guardrails AI |

## Build, buy or partner

| Option | Advantages | Risks |
|--------|------------|-------|
| **Buy** a SaaS AI product | Fastest time to value, vendor handles updates | Lock-in, limited differentiation, data leaves your perimeter |
| **Build on model APIs** | Differentiation, control of the workflow, no GPUs to run | Engineering effort, token costs at scale |
| **Self-host open models** | Full data control, predictable cost at high volume | GPUs, MLOps skills, keeping up with model releases |
| **Partner** | Access to expertise and data you lack | Shared control, contract complexity |

---
_Last reviewed: 13 December 2026._

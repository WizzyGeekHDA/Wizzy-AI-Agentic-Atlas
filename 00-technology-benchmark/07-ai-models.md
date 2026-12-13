# AI models for agentic work

A synthetic view of the models people use to build agents today: **paid (proprietary) models** you call through an API, and **open-weight models** you can download and run yourself. For each one: the provider, the exact **API model ID**, release date, size, context window, price or license, and, for open models, the **hardware** needed to run it.

> **Read this first**
>
> - **"(see model card)"** means the exact repository name wasn't confirmed: open the organization on Hugging Face and copy it from there.
> - **Data checked on 13 December 2026.** New models ship every few weeks. Always confirm IDs and prices on the provider's official page before using them in code.
> - **"n/p" means not published** by the provider (for example, proprietary models never disclose their parameter count).
> - **Prices** are standard API rates in US dollars per 1 million tokens (input / output), for short prompts. Long prompts, batch, caching and regional endpoints change the price.
> - **Hardware figures** come from published download sizes where available. Values marked **≈** are estimates calculated with the formula in [Sizing hardware for open models](#sizing-hardware-for-open-models).

## Proprietary models (paid API)

These run on the provider's servers. You pay per token, need no hardware, and get the provider's tools (tool use, structured outputs, caching…). Your prompts leave your infrastructure, so check the provider's data policy.

| Provider | Model | API model ID | Released | Context / max output | Input / output price | Agentic notes |
|----------|-------|--------------|----------|----------------------|---------------------:|---------------|
| Anthropic | Claude Fable 5.2 | `claude-fable-5-2` | 2026-11-09 | 1M / 128K | $8 / $40 | Most capable Claude; thinking always on; long-horizon agents |
| Anthropic | Claude Opus 5.5 | `claude-opus-5-5` | 2026-09-22 | 1M / 128K | $4 / $20 | Default choice for complex agents and coding; tool use, computer use, vision; fast mode at 2× price |
| Anthropic | Claude Sonnet 5.5 | `claude-sonnet-5-5` | 2026-09-28 | 1M / 128K | $2 / $10 | Speed and capability for everyday coding and agent work |
| Anthropic | Claude Haiku 5.5 | `claude-haiku-5-5` | 2026-10-07 | 1M / 128K | $0.10 / $0.50 | Fast, cheap sub-agents and high-volume tasks (price up to 100K-token prompts) |
| OpenAI | GPT-6.3 Astra | `gpt-6.3-astra` | 2026-12-11 | 1.05M / 128K | $8 / $40 | OpenAI's newest flagship; text, image and audio input |
| OpenAI | GPT-6.2 Sol | `gpt-6.2-sol` | 2026-11-17 | 1.05M / n/p | $2 / $10 | Mid-tier general and agent work |
| OpenAI | GPT-6.1 Terra | `gpt-6.1-terra` | 2026-10-26 | 1.05M / 128K | $1 / $5 | Lower-cost tier |
| OpenAI | GPT-6 Luna | `gpt-6-luna` | 2026-09-22 | n/p | $0.10 / $0.50 | Smallest, cheapest tier for high volume |
| Google | Gemini 4 Argon | `gemini-4-argon` | 2026-10-13 | 1.05M / 66K | $2 / $10 | Google's frontier model, positioned for agents |
| Google | Gemini 3.8 Flash | `gemini-3.8-flash` | 2026-09-02 | 1.05M / 66K | $0.75 / $3.75 | Fast mid-tier |
| Google | Gemini 3.5 Flash-Lite | `gemini-3.5-flash-lite` | 2026-07-21 | 1.05M / 66K | $0.30 / $2.50 | Low-cost, high-volume |

Parameters are not published for any proprietary model.

**How to call them:** use the provider's SDK with the model ID above (for example `client.messages.create(model="claude-opus-5-5", ...)` with the Anthropic SDK). Most of these models are also available through cloud platforms (Amazon Bedrock, Google Cloud Vertex AI, Microsoft Foundry), where the model ID can carry a prefix: check that platform's model list.

## Open-weight models

Open-weight models publish their weights, so you can run them on your own hardware or a cloud GPU, keep data in-house, and fine-tune them. Most are also served by API providers (the model creator's own API, or hosts such as Together, Fireworks or OpenRouter) if you don't want to run them yourself.

**MoE** (mixture of experts) models have a large **total** size but use only the **active** parameters for each token. They run fast for their size, but **all** the weights must still fit in memory (GPU VRAM plus system RAM).

### Frontier-class (data-center hardware)

| Provider | Model | Weights ID (Hugging Face) | Released | Total / active params | Context | License | Size to run |
|----------|-------|---------------------------|----------|----------------------|---------|---------|-------------|
| Moonshot AI | Kimi K3.1 Pro | `moonshotai/…` (see model card) | 2026-11 | 2.8T / 104B | 1M | Custom (Kimi K3.1 Pro license) | 1,561 GB (MXFP4 download): multi-node GPU cluster |
| Alibaba Qwen | Qwen3.8-Max | `Qwen/…` (see model card) | 2026-08 | ≈2.45T / 95B | 262K (1M extended) | Custom (Qwen3.8-Max license) | 4,892 GB (BF16): multi-node GPU cluster |
| DeepSeek | DeepSeek V4 Pro | `deepseek-ai/…` (see model card) | 2026-04 (update 2026-08) | 1.65T / 49B | 1M | MIT | 893 GB (quantized download): 8 × 141 GB GPU node |
| Mistral AI | Mistral Large 4 | `mistralai/Mistral-Large-4-1T-A52B` | 2026-10-06 | ≈1T / 52B | 1M | Mistral open-weight license (modified MIT) | 1,061 GB (FP8): 8 × 141 GB+ GPU node |
| Meta | Muse Spark Open | `meta-models/Muse-Spark-Open-816B-A42B` | 2026-10-15 | 816B / 42B | 1M | Muse Model License (attribution required) | 533 GB (NVFP4); ≈700 GB VRAM per Meta |
| DeepSeek | DeepSeek V4.1 Flash | `deepseek-ai/…` (see model card) | 2026-10 | 763B stored / 8–16B | 1M | MIT | 510 GB (FP8 + FP4 download): 8 × 80 GB GPU node |
| Z.ai | GLM-5.3 | `zai-org/…` (see model card) | 2026-08 | 753B / 40B | 1M | Custom (GLM-5.3 license) | 756 GB (FP8): 8 × 141 GB GPU node |
| MiniMax | MiniMax M3.1 Flash | `MiniMaxAI/…` (see model card) | 2026-10 | ≈428B / 23B | 1M | MiniMax community license (check commercial terms) | 252 GB (FP8 + FP4): 4 × 80 GB GPUs |
| Z.ai | GLM-5.3 Flash | `zai-org/…` (see model card) | 2026-08 | 320B / 18B | 1M | MIT | 328 GB (FP8): 4–8 × 80 GB GPUs |

### Workstation and laptop class

| Provider | Model | Weights ID (Hugging Face) | Released | Total / active params | Context | License | Size to run | Ollama |
|----------|-------|---------------------------|----------|----------------------|---------|---------|-------------|--------|
| DeepSeek | DeepSeek V4 Flash | `deepseek-ai/…` (see model card) | 2026-04 (update 2026-07) | 284B / 13B | 1M | MIT | 167 GB download; 3-bit runs in ≈112 GB RAM (128 GB Mac) | — |
| Mistral AI | Mistral Small 4 | `mistralai/…` (see model card) | 2026-03 | 119B / 6B | 256K | Apache 2.0 | ≈65 GB at 4-bit: 80 GB GPU or 96–128 GB Mac | — |
| OpenAI | gpt-oss-120b | `openai/gpt-oss-120b` | 2025-08-05 | 117B / 5.1B | 128K | Apache 2.0 | 65 GB (MXFP4): one 80 GB GPU or 128 GB Mac | `gpt-oss:120b` |
| Alibaba Qwen | Qwen4-35B-A3B | `Qwen/…` (see model card) | 2026-12 | 35B / 3B | 1M | Apache 2.0 | 33–36 GB (Q4_K_M); fits 24 GB GPU with experts offloaded | `qwen4:35b-a3b-q4_K_M` |
| Google | Gemma 4 31B | `google/…` (see model card) | 2026-04 | 30.7B dense | 256K | Apache 2.0 | ≈18 GB at 4-bit: 24 GB GPU | — |
| Meta | Muse Glimmer 30B | `meta-models/…` (see model card) | 2026-08 | 30B dense | — | Apache 2.0 | 17 GB (4-bit): 24–32 GB GPU | — |
| Alibaba Qwen | Qwen3.8-27B | `Qwen/…` (see model card) | 2026-08 | 27.8B dense | 262K (1M extended) | Apache 2.0 | 56 GB BF16; ≈31 GB FP8; 4-bit fits a 32 GB GPU | — |
| Google | Gemma 4 26B A4B | `google/…` (see model card) | 2026-03 | 25.2B / 3.8B | 256K | Apache 2.0 | ≈15 GB at 4-bit: 16–24 GB GPU | — |
| OpenAI | gpt-oss-20b | `openai/gpt-oss-20b` | 2025-08-05 | 21B / 3.6B | 128K | Apache 2.0 | 13 GB: 16 GB GPU or 16 GB Mac | `gpt-oss:20b` |
| Google | Gemma 4 12B | `google/…` (see model card) | 2026 | 12B dense | — | Apache 2.0 | fits 16 GB GPU | — |
| Google | Gemma 4 E4B | `google/…` (see model card) | 2026-03 | ≈4B effective | — | Apache 2.0 | 8–12 GB GPU; runs on recent laptops | — |

"—" in the Ollama column means no official tag was confirmed; check `ollama.com/library`.

## Sizing hardware for open models

**Memory for the weights ≈ total parameters (in billions) × bytes per parameter:**

| Precision | Bytes per parameter | Example: 30B model | Quality |
|-----------|--------------------:|-------------------:|---------|
| BF16 / FP16 | 2 | ≈60 GB | Reference |
| FP8 / INT8 | 1 | ≈30 GB | Nearly identical |
| 4-bit (Q4_K_M, MXFP4, NVFP4) | ≈0.5–0.6 | ≈16–18 GB | Small loss; the usual local choice |
| 3-bit and below | ≈0.35–0.45 | ≈11–14 GB | Noticeable loss; last resort |

Then add:

- **KV cache** for the context you use: from 1–2 GB for short chats up to tens of GB for 100K+ tokens on large models.
- **About 10–20%** overhead for the runtime.

**Hardware tiers (rule of thumb):**

| Tier | Typical hardware | Runs comfortably |
|------|------------------|------------------|
| Laptop | 16 GB RAM / 8–12 GB GPU or Apple M-series 16–24 GB | Models up to ≈12B at 4-bit (Gemma 4 E4B, gpt-oss-20b) |
| Gaming PC / workstation | 24–32 GB GPU (RTX 4090/5090 class) | Dense models up to ≈30B at 4-bit; small MoE models |
| High-memory Mac or single data-center GPU | 128 GB unified memory, or one 80 GB GPU | ≈100–120B MoE models at 4-bit (gpt-oss-120b, Mistral Small 4) |
| GPU server | 4–8 × 80–141 GB GPUs | 300–800B MoE models at FP8/FP4 |
| GPU cluster | Several 8-GPU nodes | 1T+ parameter models |

**Tools to run models locally:** [Ollama](https://ollama.com) and [LM Studio](https://lmstudio.ai) (easiest), [llama.cpp](https://github.com/ggml-org/llama.cpp) (GGUF quantized files, CPU + GPU), [vLLM](https://github.com/vllm-project/vllm) and SGLang (servers for production; see the [security register](00-security-and-vulnerabilities.md) for vLLM advisories).

## How to choose

| Need | Good starting point |
|------|---------------------|
| Hardest reasoning and long autonomous agents | Claude Fable 5.2, Claude Opus 5.5, GPT-6.3 Astra, Gemini 4 Argon |
| Everyday coding agents at a good price | Claude Sonnet 5.5, GPT-6.2 Sol |
| Cheap, fast sub-agents and classification | Claude Haiku 5.5, GPT-6 Luna, Gemini 3.5 Flash-Lite |
| Data must stay in-house, with frontier quality | DeepSeek V4 Pro, Kimi K3.1 Pro, GLM-5.3 or Mistral Large 4 on your own GPU servers |
| Local prototype on a laptop or workstation | gpt-oss-20b, Gemma 4, Qwen3.8-27B, Qwen4-35B-A3B |
| Permissive license for a commercial product | Apache 2.0 or MIT models (gpt-oss, Gemma 4, Qwen small models, DeepSeek, GLM-5.3 Flash) |

Benchmark scores change monthly, so compare candidates on **your own tasks** (see [11-llmops-and-production](../11-llmops-and-production/) for evals).

## Sources

Checked on 13 December 2026:

- Anthropic: [models overview](https://platform.claude.com/docs/en/about-claude/models/overview) and [pricing](https://www.anthropic.com/pricing); release dates from launch coverage (TechCrunch, The New Stack, 9to5Mac)
- OpenAI: [API pricing](https://developers.openai.com/api/docs/pricing) and [models](https://developers.openai.com/api/docs/models); release dates from OpenAI announcements
- Google: [Gemini API models](https://ai.google.dev/gemini-api/docs/models) and [pricing](https://ai.google.dev/gemini-api/docs/pricing); dates and codes cross-checked with Developers Digest
- Open-weight models: each provider's Hugging Face organization ([Qwen](https://huggingface.co/Qwen), [deepseek-ai](https://huggingface.co/deepseek-ai), [moonshotai](https://huggingface.co/moonshotai), [zai-org](https://huggingface.co/zai-org), [MiniMaxAI](https://huggingface.co/MiniMaxAI), [mistralai](https://huggingface.co/mistralai), [google](https://huggingface.co/google), [openai](https://huggingface.co/openai)); sizes and quantizations from Second Talent's open-weight list and ComputingForGeeks' open-source LLM comparison

Third-party pages were used where the provider's page doesn't list a field. If you find a difference with an official page, the official page wins: open a pull request to fix it.

## Add or update a model

When a new model is released, add it within days. That's the most useful contribution to this page. Follow the "Adding or updating a model" rules in [CONTRIBUTING.md](../CONTRIBUTING.md) and the [model entry template](../_templates/model-entry.md), or open a "New model" issue if you can't write the entry yourself.

---
_Last reviewed: 13 December 2026._

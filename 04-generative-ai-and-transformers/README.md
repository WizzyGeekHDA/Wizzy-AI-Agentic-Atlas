# 04 · Generative AI and transformers

> **Level:** Intermediate · **Course module:** 3

How large language models work: tokens, embeddings, attention and the transformer. What generative models can and cannot do.

## Learning goals

- Explain tokens, embeddings, attention and next-token prediction
- Compare model families (open vs closed, small vs frontier, text vs multimodal)
- Describe hallucinations, context windows and knowledge cut-offs

## Key concepts

- [ ] Tokenisation and embeddings
- [ ] Attention and the transformer architecture
- [ ] Pre-training, fine-tuning, RLHF
- [ ] Multimodal models (text, image, audio, video)
- [ ] Limits: hallucination, context window, cut-off

_Tick a concept once this folder has at least one merged contribution that explains it._

## Recommended reading

- [Jay Alammar: The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/)
- [Andrej Karpathy: Intro to Large Language Models](https://www.youtube.com/watch?v=zjkBMFhNj_g)

## How this folder is organised

```text
04-generative-ai-and-transformers/
├── README.md        ← this page
└── examples/        ← one sub-folder per contribution
    └── <short-name>/
        ├── README.md    ← based on _templates/example-README.md
        └── ...          ← diagrams, configs, notebooks, screenshots
```

Architecture cards for this topic go in [`/atlas`](../atlas/) and should link back here.

## Contribution ideas

Good first contributions for this topic:

- A tokenizer experiment write-up
- A model comparison matrix (cost, context, modality, licence)
- An architecture card: how one LLM request flows end to end

See [CONTRIBUTING.md](../CONTRIBUTING.md) before opening a pull request.

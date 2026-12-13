# 06 · Retrieval-augmented generation (RAG)

> **Level:** Intermediate · **Course module:** 3

Grounding models in your own documents: the RAG pipeline and its variants, from naive RAG to GraphRAG and agentic RAG.

## Learning goals

- Draw the RAG pipeline: ingest, chunk, embed, store, retrieve, generate
- Compare naive, hybrid + reranking, contextual, Graph and agentic RAG
- Diagnose retrieval failures vs generation failures

## Key concepts

- [ ] Chunking and embeddings
- [ ] Vector databases and hybrid search
- [ ] Reranking and contextual retrieval
- [ ] GraphRAG
- [ ] Agentic RAG
- [ ] Evaluating RAG (faithfulness, recall)

_Tick a concept once this folder has at least one merged contribution that explains it._

## Recommended reading

- [Anthropic: Contextual Retrieval](https://www.anthropic.com/news/contextual-retrieval)
- [Microsoft GraphRAG](https://microsoft.github.io/graphrag/)

## How this folder is organised

```text
06-rag/
├── README.md        ← this page
└── examples/        ← one sub-folder per contribution
    └── <short-name>/
        ├── README.md    ← based on _templates/example-README.md
        └── ...          ← diagrams, configs, notebooks, screenshots
```

Architecture cards for this topic go in [`/atlas`](../atlas/) and should link back here.

## Contribution ideas

Good first contributions for this topic:

- A RAG variant comparison table
- A no-code RAG experiment on synthetic documents
- Architecture cards for each RAG variant

See [CONTRIBUTING.md](../CONTRIBUTING.md) before opening a pull request.

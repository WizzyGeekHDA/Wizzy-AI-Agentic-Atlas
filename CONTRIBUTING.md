# Contributing

Thank you for helping build the atlas. Every contribution counts, from fixing a typo to adding a full architecture card.

## Ground rules

1. **Your own words.** Don't copy course materials, paywalled content or other people's work. Link to sources instead.
2. **No graded answers.** Never publish checkpoint, capstone or quiz answers.
3. **Synthetic data only.** No confidential, client or personal data, including in screenshots.
4. **No secrets.** Never commit API keys, passwords or tokens. Use `.env` files (ignored by git) and provide a `.env.example`.
5. **Be kind.** Follow the [Code of Conduct](CODE_OF_CONDUCT.md). Review others the way you'd like to be reviewed.

## How to contribute (no coding required)

### Option A: from your browser

1. Open the folder you want to contribute to on GitHub.
2. Click **Add file → Create new file**. Name it, for example, `examples/my-topic/README.md` (typing `/` creates folders).
3. Paste your content (start from a file in [`_templates/`](_templates/)).
4. Click **Commit changes…** and choose **Create a new branch and start a pull request**.
5. Fill in the pull request template and submit. A classmate will review it.

### Option B: with git

```bash
git clone https://github.com/WizzyGeekHDA/Wizzy-AI-Agentic-Atlas.git
cd Wizzy-AI-Agentic-Atlas
git checkout -b add-rag-card
# add your files
git add .
git commit -m "Add contextual RAG architecture card"
git push -u origin add-rag-card
```

Then open a pull request on GitHub.

## Where to put things

| You are adding… | Put it in | Start from |
|-----------------|-----------|------------|
| An architecture card | `atlas/NN-short-name.md` (NN = topic folder number) | [`_templates/architecture-card.md`](_templates/architecture-card.md) |
| An example, experiment or explainer | `NN-topic/examples/short-name/README.md` | [`_templates/example-README.md`](_templates/example-README.md) |
| A technology or protocol | the right page in `00-technology-benchmark/` | the existing tables |
| A new AI model, or a price or ID change | [`00-technology-benchmark/07-ai-models.md`](00-technology-benchmark/07-ai-models.md) | [`_templates/model-entry.md`](_templates/model-entry.md) |
| A new topic idea | open an issue first | "Topic proposal" issue template |

Use lowercase, hyphenated names: `examples/contextual-rag-demo/`, not `Examples/My Demo/`.

## Adding or updating an AI model

New models ship every few weeks, so the [AI models page](00-technology-benchmark/07-ai-models.md) needs the community to stay current. When a model is released or changes:

1. **Official sources only.** Take every value from the provider: API docs, pricing page, Hugging Face model card or release post. Link them in the pull request description. Blogs and news can confirm a release date, never replace the provider.
2. **Copy the API model ID exactly** as written in the provider's docs (for example `claude-opus-5-5`, `gpt-6.2-sol`, `openai/gpt-oss-20b`). This is the string people paste into code, so one wrong character breaks it.
3. **Release date** as `YYYY-MM-DD` (or `YYYY-MM` if only the month is known).
4. **Prices** in US dollars per 1 million tokens, `input / output`, standard tier. Note it if the price depends on prompt length.
5. **Never guess.** Write `n/p` when the provider does not publish a value (for example parameters of proprietary models) and `—` when you could not find it.
6. **Hardware needs** for open-weight models: use the published download size when there is one. Otherwise mark your estimate with `≈` and use the formula on the page (parameters × bytes per parameter, plus context memory).
7. **State the license** by name, and say if commercial use is restricted.
8. **Keep old models** while their API is still served; move a model out when the provider retires it, and say so in the pull request.
9. **Update the "Last reviewed" date** at the bottom of the page.

Can't write the entry yourself? Open a [New or updated AI model issue](https://github.com/WizzyGeekHDA/Wizzy-AI-Agentic-Atlas/issues/new?template=model-entry.yml) with the official link, and someone else will add it.

## Diagrams

Prefer [Mermaid](https://mermaid.js.org/) diagrams written directly in Markdown: GitHub renders them, and anyone can edit them. Images (PNG/SVG) are fine too; keep them under 1 MB and put them next to the README that uses them.

## Code examples

- Any language is welcome. Keep examples small and focused on one idea.
- Include a README with what it shows, how to run it, and what it costs to run (API calls).
- Pin dependencies (`requirements.txt`, `package.json`).

## Reviews and merging

- Every pull request needs **one approving review** from another participant.
- Maintainers merge once the review is approved and the checks pass.
- Checks run automatically: Markdown style and broken links. Click **Details** on a failing check to see why.

## Picking something to work on

- Look at the **Contribution ideas** section of each topic README.
- Browse issues labelled [`good first issue`](https://github.com/WizzyGeekHDA/Wizzy-AI-Agentic-Atlas/issues?q=is%3Aopen+label%3A%22good+first+issue%22).
- Comment on an issue to claim it, so two people don't do the same work.

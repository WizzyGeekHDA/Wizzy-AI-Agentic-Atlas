# Contributing

Thank you for helping build the atlas. Every contribution counts, from fixing a typo to adding a full architecture card.

## Ground rules

1. **Your own words.** Don't copy course materials, paywalled content or other people's work. Link to sources instead.
2. **No graded answers.** Never publish checkpoint, capstone or quiz answers.
3. **Synthetic data only.** No confidential, client or personal data, including in screenshots.
4. **No secrets.** Never commit API keys, passwords or tokens. Use `.env` files (ignored by git) and provide a `.env.example`.
5. **Be kind.** Follow the [Code of Conduct](CODE_OF_CONDUCT.md). Review others the way you'd like to be reviewed.
6. **Validated rules** All contribution rules validated and merged into this file apply to every contribution, whatever the topic. **`CONTRIBUTING.md`** is the only place where contribution rules are defined.

## Intellectual property and contributor responsibility

By opening a pull request, you confirm that you have the right to share everything it contains.

- Do **not** add proprietary or restricted material: MIT course content (slides, videos, assignments, graded answers), paid training content, copyrighted books or articles, or anyone's private data.
- Write content in your own words, and cite and link original sources instead of copying them.
- **You are solely responsible** for the content you contribute. The maintainers review contributions in good faith but cannot verify the origin of every line.

### Reporting and removal

If you believe content in this repository infringes someone's rights, open an issue with the `content-removal` label (or contact the maintainer privately), indicating the file and the problem. The administrator will review the report and remove the highlighted content as quickly as possible, without needing the contributor's agreement.

## How to contribute (not only coding required)

You don't need to write code to make a valuable contribution. If you learned, noticed or tested something useful, the community wants to know. Every kind of contribution counts:

- **Code and demos:** notebooks, small apps, agents, examples for any topic folder.
- **Processes and golden rules:** best practices, checklists, workflows or lessons learned that help others work better and safer.
- **Security:** document a newly published CVE (affected languages or libraries, fixed versions, patching steps) in the [Security & Vulnerabilities](00-technology-benchmark/00-security-and-vulnerabilities.md) register.
- **Technology benchmark:** add or update anything in [00-technology-benchmark](00-technology-benchmark/), such as:
  - a new skill, coding agent, MCP server or plugin in the [Agentic toolbox](00-technology-benchmark/06-agentic-toolbox/);
  - a new AI or agentic practice that people are starting to adopt;
  - a new feature or model released by an AI provider, proprietary or open source.
- **Documentation:** fix typos, clarify explanations, add diagrams, translate content.
- **Reviews and feedback:** comment on open pull requests, report errors or outdated information through an issue.

Whatever the topic, the same rules apply: follow the branch naming rule, use the matching template, write in your own words and cite your sources.

### Option A: from your browser

1. Open the folder you want to contribute to on GitHub.
2. Click **Add file → Create new file**. Name it, for example, `examples/my-topic/README.md` (typing `/` creates folders).
3. Paste your content (start from a file in [`_templates/`](_templates/)).
4. Click **Commit changes…**, choose **Create a new branch and start a pull request**, and replace GitHub's suggested branch name (`yourname-patch-1`) with a numbered one, such as `0012-add-rag-card` (see [Branch names](#branch-names)).
5. Fill in the pull request template and submit. A classmate will review it.

### Option B: with git

```bash
git clone https://github.com/WizzyGeekHDA/Wizzy-AI-Agentic-Atlas.git
cd Wizzy-AI-Agentic-Atlas
git checkout -b 0012-add-rag-card   # 0012 = the issue number
# add your files
git add .
git commit -m "Add contextual RAG architecture card"
git push -u origin 0012-add-rag-card
```

Then open a pull request on GitHub.

## Branch names

Every branch starts with a **4-digit number**, then a short description in lowercase words joined by hyphens:

```text
NNNN-short-description
0012-add-rag-card
0027-fix-broken-links-in-06-rag
```

- **The number is the issue number** you are working on, padded with zeros to 4 digits (issue #12 → `0012`). Issue and pull request numbers come from one shared counter that only goes up, so a higher number always means newer work, and two contributors never pick the same number.
- **No issue yet?** Open one first (it takes a minute, and it lets others see what you are working on), then use its number.
- **Keep the description short**: 2 to 5 words, starting with a verb (`add`, `fix`, `update`, `remove`).
- **Why:** GitHub's branch list sorts names alphabetically, so numbered branches line up from oldest to newest, the same way the topic folders do.
- **Exceptions:** bots such as Dependabot keep their own branch names (`dependabot/...`), and `main` stays as it is.
- **After merging**, delete the branch with the button on the pull request page to keep the list short.

**⚠️ Enforcement:** Pull requests that do not follow the naming rules will be closed and not merged, with no exception, including for maintainers and admins. The rule is the rule.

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

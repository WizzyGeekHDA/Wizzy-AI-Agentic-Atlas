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

## Where to put things

| You are adding… | Put it in | Start from |
|-----------------|-----------|------------|
| An architecture card | `atlas/NN-short-name.md` (NN = topic folder number) | [`_templates/architecture-card.md`](_templates/architecture-card.md) |
| An example, experiment or explainer | `NN-topic/examples/short-name/README.md` | [`_templates/example-README.md`](_templates/example-README.md) |
| A technology or protocol | the right page in `00-technology-benchmark/` | the existing tables |
| A new topic idea | open an issue first | "Topic proposal" issue template |

Use lowercase, hyphenated names: `examples/contextual-rag-demo/`, not `Examples/My Demo/`.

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

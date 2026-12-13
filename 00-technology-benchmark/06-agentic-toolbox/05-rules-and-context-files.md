# Rules and context files

A rules file is a Markdown file in your repository that tells coding agents how your project works: how to install, build and test it, the coding conventions, and what never to do. It is the cheapest and most effective improvement you can make to any agent's results.

| File | Read by | Where |
|------|---------|-------|
| [AGENTS.md](#agentsmd) | Codex, Cursor, GitHub Copilot, OpenCode, goose and many others | Repository root (and sub-folders) |
| [CLAUDE.md](#claudemd) | Claude Code | Repository root, sub-folders, `~/.claude/` |
| [CLAUDE.md management](#claudemd-management) ⭐ | Claude Code (plugin) | Keeps `CLAUDE.md` accurate over time |
| [Cursor rules](#cursor-rules) | Cursor | `.cursor/rules/` |
| [Copilot instructions](#copilot-instructions) | GitHub Copilot | `.github/copilot-instructions.md` |

## Entries

### AGENTS.md

- **What it is:** an open format, "a README for agents", now stewarded by the Agentic AI Foundation. One file serves many agents.
- **Install:** create `AGENTS.md` at the root of your repository. Sections that work well: setup commands, how to run tests, code style, PR rules, and things to avoid.
- **Benefits:** works across most agents, so one file avoids keeping several in sync; plain Markdown that is easy to review.
- **Limitations:** agents treat it as guidance, not as a guarantee; long files waste context, so keep it short and specific.
- **Link:** <https://agents.md>
- **Last checked:** 2026-12-13

### CLAUDE.md

- **What it is:** Claude Code's project memory file, loaded at the start of every session.
- **Install:** create `CLAUDE.md` at the repository root, or run `/init` in Claude Code to generate a first draft.
- **Benefits:** supports imports, per-folder files and personal files in `~/.claude/`; Claude can update it as it learns your project.
- **Limitations:** Claude Code only. Tip: keep the shared content in `AGENTS.md` and import it into `CLAUDE.md`.
- **Link:** <https://code.claude.com/docs/en/memory>
- **Last checked:** 2026-12-13

### CLAUDE.md management

- **What it is:** an Anthropic plugin that audits the quality of your `CLAUDE.md` files, captures what was learned in a session, and keeps project memory current. One of the [Top 10 most-installed components](README.md#top-10-most-installed-components).
- **Install:** `/plugin install claude-md-management@claude-plugins-official`
- **Benefits:** rules files go stale quickly; this keeps them short, correct and useful.
- **Limitations:** Claude Code only; review its suggested edits like any other change to shared files.
- **Link:** <https://github.com/anthropics/claude-plugins-official/tree/main/plugins/claude-md-management>
- **Last checked:** 2026-12-13

### Cursor rules

- **What it is:** rule files in `.cursor/rules/` that Cursor applies always, by file pattern, or on request.
- **Benefits:** fine-grained control over when a rule applies.
- **Limitations:** Cursor only (Cursor also reads `AGENTS.md`).
- **Link:** <https://cursor.com/docs/context/rules>
- **Last checked:** 2026-12-13

### Copilot instructions

- **What it is:** repository-wide custom instructions for GitHub Copilot.
- **Install:** create `.github/copilot-instructions.md`.
- **Benefits:** applies across Copilot chat, agent mode and code review.
- **Limitations:** Copilot only (Copilot also reads `AGENTS.md`).
- **Link:** <https://docs.github.com/copilot/customizing-copilot/adding-repository-custom-instructions-for-github-copilot>
- **Last checked:** 2026-12-13

## A good starter AGENTS.md

```markdown
# AGENTS.md

## Setup
- Install: `npm install`
- Run locally: `npm run dev`

## Tests
- Run all tests before committing: `npm test`

## Conventions
- TypeScript strict mode; no `any`.
- Small pull requests, one topic each.

## Never
- Commit secrets or `.env` files.
- Use real customer or personal data; synthetic data only.
```

---
_Last reviewed: 13 December 2026._

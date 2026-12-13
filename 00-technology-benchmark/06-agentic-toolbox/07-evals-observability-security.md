# Evals, observability and security

Agentic coding speeds up writing code, so checking it matters more. These tools test prompts and agents, trace what happens in production, and catch security problems in AI-written code.

| Tool | Category | Install | License |
|------|----------|---------|---------|
| [Arize Phoenix](#arize-phoenix) | Observability and evals | `pip install arize-phoenix` | Elastic-2.0 (source-available) |
| [Gitleaks](#gitleaks) | Secret scanning | Binary, Homebrew or Docker | MIT |
| [Langfuse](#langfuse) | Observability, prompt management, evals | Cloud or self-hosted | MIT (core) |
| [promptfoo](#promptfoo) | Prompt and agent testing, red teaming | `npx promptfoo@latest init` | MIT |
| [Security guidance](#security-guidance) ⭐ | Security review of agent-written code | Claude Code plugin | See repository |
| [Semgrep](#semgrep) | Static analysis (code security) | `pip install semgrep` | Open source engine (LGPL-2.1) |

## Entries

### Arize Phoenix

- **What it is:** open-source tracing and evaluation for LLM apps, built on OpenTelemetry.
- **Benefits:** runs locally in a notebook or as a server; good RAG and agent evaluation views.
- **Limitations:** Elastic License 2.0 is source-available, not OSI open source; check it before offering Phoenix as a hosted service.
- **Link:** <https://github.com/Arize-ai/phoenix>
- **Last checked:** 2026-12-13

### Gitleaks

- **What it is:** a scanner that finds secrets (API keys, tokens, passwords) in code and git history.
- **Benefits:** catches the most common AI-assisted coding mistake, a hard-coded key; fast; easy to run as a pre-commit hook or in CI.
- **Limitations:** false positives on test strings; can't un-leak a secret that's already pushed, so rotate it.
- **Link:** <https://github.com/gitleaks/gitleaks>
- **Last checked:** 2026-12-13

### Langfuse

- **What it is:** an open-source LLM engineering platform for traces, prompt versions, datasets and evaluations.
- **Benefits:** self-hostable, so data can stay with you; integrations with most frameworks and with OpenTelemetry.
- **Limitations:** self-hosting means running several services; some enterprise features are paid.
- **Link:** <https://langfuse.com>
- **Last checked:** 2026-12-13

### promptfoo

- **What it is:** a CLI and library for testing prompts, agents and RAG pipelines, and for red-teaming them for prompt injection and other risks.
- **Benefits:** tests defined in simple YAML; compares models side by side; runs in CI.
- **Limitations:** OpenAI announced in March 2026 that it would acquire promptfoo; OpenAI says the open-source project continues, but watch the roadmap.
- **Link:** <https://www.promptfoo.dev>
- **Last checked:** 2026-12-13

### Security guidance

- **What it is:** an Anthropic plugin that reviews the code Claude writes for security problems: pattern-based warnings while editing, an AI review of the diff when Claude finishes, and an agent that checks commits for injection, XSS, SSRF, hard-coded secrets and more than 25 other vulnerability classes. One of the [Top 10 most-installed components](README.md#top-10-most-installed-components).
- **Install:** `/plugin install security-guidance@claude-plugins-official`
- **Benefits:** catches common security mistakes at the moment they are written, not weeks later.
- **Limitations:** Claude Code only; adds review time and tokens; not a replacement for dedicated scanners (Semgrep, Gitleaks) or a human security review.
- **Link:** <https://github.com/anthropics/claude-plugins-official/tree/main/plugins/security-guidance>
- **Last checked:** 2026-12-13

### Semgrep

- **What it is:** a fast static analysis tool that finds security bugs and bad patterns in many languages.
- **Benefits:** good at catching insecure code an agent may write (injection, unsafe deserialization); runs locally or in CI; custom rules are easy to write.
- **Limitations:** the most advanced rules and features are in the paid platform; the engine's license has changed over time, so check it.
- **Link:** <https://semgrep.dev>
- **Last checked:** 2026-12-13

---
_Last reviewed: 13 December 2026._

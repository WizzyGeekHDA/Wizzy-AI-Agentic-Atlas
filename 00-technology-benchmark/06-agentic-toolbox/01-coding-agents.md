# Coding agents

Coding agents read your code, plan changes, edit files, run commands and tests, and explain what they did. They differ mainly in **where they run** (terminal, IDE, desktop, cloud) and **which models they can use**.

| Agent | Where it runs | Models | License | Cost |
|-------|---------------|--------|---------|------|
| [Aider](#aider) | Terminal | Many (bring your own API key) | Open source (Apache-2.0) | Free tool + your API costs |
| [Antigravity CLI](#antigravity-cli) | Terminal, desktop | Google Gemini | Proprietary | Google plans |
| [Claude Code](#claude-code) | Terminal, desktop, IDE, web | Anthropic Claude | Proprietary | Paid Claude plan or API |
| [Cline](#cline) | VS Code extension | Many (bring your own key) | Open source (Apache-2.0) | Free tool + your API costs |
| [Codex CLI](#codex-cli) | Terminal, IDE | OpenAI | Open source (Apache-2.0) | ChatGPT plan or API |
| [Cursor](#cursor) | Desktop IDE (VS Code-based) | Many | Proprietary | Free tier + paid plans |
| [GitHub Copilot](#github-copilot) | IDEs, GitHub.com, terminal (Copilot CLI) | Many | Proprietary | Free tier + paid plans |
| [goose](#goose) | Terminal, desktop | Many | Open source (Apache-2.0) | Free tool + your API costs |
| [OpenCode](#opencode) | Terminal | Many | Open source (MIT) | Free tool + your API costs |

## Entries

### Aider

- **What it is:** a terminal pair programmer that edits files in your git repository and commits each change.
- **Install:** `python -m pip install aider-chat` (see the docs for other options), then run `aider` in your project.
- **Benefits:** works with almost any model provider; automatic git commits make every change easy to review or undo; lightweight.
- **Limitations:** terminal only; you manage your own API keys and costs; less autonomous than full agent harnesses.
- **Link:** <https://aider.chat>
- **Last checked:** 2026-12-13

### Antigravity CLI

- **What it is:** Google's terminal coding agent, part of Google Antigravity. It replaces Gemini CLI for most users: since 18 June 2026, Gemini CLI no longer serves Google AI Pro/Ultra or free Code Assist individual users (it stays available to Code Assist Standard/Enterprise and paid API keys).
- **Install:** download from <https://antigravity.google/download>.
- **Benefits:** supports Agent Skills, hooks, subagents and plugins; can run several agents in the background.
- **Limitations:** new product, without full feature parity with Gemini CLI at launch; Google models only.
- **Link:** [Google's transition announcement](https://developers.googleblog.com/en/an-important-update-transitioning-gemini-cli-to-antigravity-cli/)
- **Last checked:** 2026-12-13

### Claude Code

- **What it is:** Anthropic's agentic coding tool. It runs in the terminal, a desktop app, VS Code and JetBrains, and in the cloud.
- **Install:** `curl -fsSL https://claude.ai/install.sh | bash` (macOS, Linux, WSL) or `irm https://claude.ai/install.ps1 | iex` (Windows PowerShell). Homebrew and WinGet also work. Then run `claude` in your project.
- **Benefits:** strong at multi-step tasks across a codebase; supports Agent Skills, plugins, hooks, subagents and MCP; `CLAUDE.md` for project memory.
- **Limitations:** Claude models only; needs a paid plan (Pro, Max, Team, Enterprise) or an API account, as the free claude.ai plan doesn't include it.
- **Link:** <https://code.claude.com/docs/en/setup>
- **Last checked:** 2026-12-13

### Cline

- **What it is:** an open-source autonomous coding agent inside VS Code that asks for approval before each file change or command.
- **Install:** install "Cline" from the VS Code Extensions marketplace and add a model provider key.
- **Benefits:** step-by-step approvals make it easy to learn what an agent does; works with many providers, including local models; supports MCP.
- **Limitations:** usage costs can grow quickly on large tasks; VS Code-based editors only.
- **Link:** <https://cline.bot>
- **Last checked:** 2026-12-13

### Codex CLI

- **What it is:** OpenAI's open-source coding agent that runs locally in your terminal.
- **Install:** `npm install -g @openai/codex`, then run `codex`.
- **Benefits:** open source; sandboxed command execution with approval modes; sign in with a ChatGPT plan; reads `AGENTS.md`; supports MCP and skills.
- **Limitations:** OpenAI models only; usage limits depend on your ChatGPT plan.
- **Link:** <https://github.com/openai/codex>
- **Last checked:** 2026-12-13

### Cursor

- **What it is:** an AI-first code editor built on VS Code, with chat, inline edits, and an agent mode for multi-file tasks.
- **Install:** download from <https://cursor.com>. It can import your VS Code settings and extensions.
- **Benefits:** the easiest start for people who prefer an editor to a terminal; choice of models; project rules (`.cursor/rules`); supports MCP and Agent Skills. It is used in the course.
- **Limitations:** proprietary; the free tier is limited; heavy agent use needs a paid plan.
- **Link:** <https://cursor.com/docs>
- **Last checked:** 2026-12-13

### GitHub Copilot

- **What it is:** GitHub's AI assistant, with agent mode in VS Code, JetBrains and other IDEs, a cloud coding agent that works on GitHub issues, and a terminal CLI.
- **Install:** the GitHub Copilot extension in your IDE; for the terminal, `npm install -g @github/copilot`.
- **Benefits:** deep GitHub integration (issues, pull requests, code review); free tier available; several model choices; supports MCP and Agent Skills.
- **Limitations:** proprietary; the free tier has monthly limits; advanced features need a paid plan.
- **Link:** <https://docs.github.com/copilot>
- **Last checked:** 2026-12-13

### goose

- **What it is:** an open-source, extensible AI agent started by Block, now hosted by the Agentic AI Foundation.
- **Install:** see the install guide (desktop app or CLI).
- **Benefits:** open source and model-agnostic; extensions are built on MCP; goes beyond coding to general automation.
- **Limitations:** you bring and pay for your own model; a smaller ecosystem than the big commercial agents.
- **Link:** <https://github.com/block/goose>
- **Last checked:** 2026-12-13

### OpenCode

- **What it is:** an open-source terminal coding agent that works with many model providers.
- **Install:** `npm install -g opencode-ai`, then run `opencode`.
- **Benefits:** MIT license; model-agnostic, including local models; polished terminal interface; reads `AGENTS.md`.
- **Limitations:** you manage your own keys and costs; features move fast, so check the docs.
- **Link:** <https://opencode.ai>
- **Last checked:** 2026-12-13

---
_Add an agent with the [toolbox entry template](../../_templates/toolbox-entry.md)._

# Plugins and extensions

A **plugin** bundles several elements into one install: skills, slash commands, subagents, hooks and MCP servers. Plugins are how a team shares a complete setup in one step. They are distributed through **marketplaces**, which are catalogs you add once.

| Item | For | What it gives you |
|------|-----|-------------------|
| [Claude Code plugins](#claude-code-plugins) | Claude Code | Official and community marketplaces of plugins |
| [Code review](#code-review) ⭐ | Claude Code | Multi-agent pull request review |
| [Code simplifier](#code-simplifier) ⭐ | Claude Code | An agent that cleans up recently changed code |
| [Feature dev](#feature-dev) ⭐ | Claude Code | A guided feature workflow: explore, design, build, review |
| [VS Code extensions for AI](#vs-code-extensions-for-ai) | VS Code and forks (including Cursor) | Agents and AI tools inside the editor |
| [Antigravity plugins](#antigravity-plugins) | Antigravity CLI | Successor to Gemini CLI extensions |

⭐ = in the [Top 10 most-installed components](README.md#top-10-most-installed-components). Several top plugins are listed in other sections because of what they contain: [Superpowers](02-agent-skills.md#superpowers) and [Frontend design](02-agent-skills.md#frontend-design) (skills), [Context7, Playwright and GitHub](03-mcp-servers.md) (MCP servers), [CLAUDE.md management](05-rules-and-context-files.md#claudemd-management) (rules files) and [Security guidance](07-evals-observability-security.md#security-guidance) (security).

## Entries

### Claude Code plugins

- **What it is:** Claude Code's plugin system. Anthropic's official marketplace (`claude-plugins-official`) is added automatically; you can add others from any GitHub repository.
- **Install:** in Claude Code, `/plugin` to browse, or `/plugin install commit-commands@claude-plugins-official`. To add another marketplace: `/plugin marketplace add owner/repo`.
- **Benefits:** one command installs a whole workflow; project scope lets you share plugins with everyone on a repository through `.claude/settings.json`; the details pane shows what a plugin adds and its context cost.
- **Limitations:** Claude Code only; plugins can run hooks and MCP servers, so read the details pane before installing; third-party marketplaces don't auto-update by default.
- **Link:** <https://code.claude.com/docs/en/plugins/install>
- **Last checked:** 2026-12-13

### Code review

- **What it is:** an Anthropic plugin that reviews a pull request with several specialized agents and scores each finding by confidence to filter out false positives.
- **Install:** `/plugin install code-review@claude-plugins-official`
- **Benefits:** a second pair of eyes on every PR, useful when classmates review each other's contributions; fewer noisy comments thanks to confidence scoring.
- **Limitations:** uses many tokens on large PRs; it complements human review but doesn't replace it.
- **Link:** <https://github.com/anthropics/claude-plugins-official/tree/main/plugins/code-review>
- **Last checked:** 2026-12-13

### Code simplifier

- **What it is:** an Anthropic agent that refines recently modified code for clarity, consistency and maintainability without changing behaviour.
- **Install:** `/plugin install code-simplifier@claude-plugins-official`
- **Benefits:** cleans up the verbose code agents often produce; focuses on what changed, so it stays fast.
- **Limitations:** run your tests afterwards, because any refactor can break things; its idea of "simpler" may differ from your team's style.
- **Link:** <https://github.com/anthropics/claude-plugins-official/tree/main/plugins/code-simplifier>
- **Last checked:** 2026-12-13

### Feature dev

- **What it is:** an Anthropic workflow plugin for building a feature end to end, with specialized agents to explore the codebase, design the architecture and review quality.
- **Install:** `/plugin install feature-dev@claude-plugins-official`
- **Benefits:** a structured path from idea to reviewed code; good for larger features in unfamiliar codebases.
- **Limitations:** heavier than a direct prompt for small changes; overlaps with Superpowers, so pick one workflow to avoid conflicting instructions.
- **Link:** <https://github.com/anthropics/claude-plugins-official/tree/main/plugins/feature-dev>
- **Last checked:** 2026-12-13

### VS Code extensions for AI

- **What it is:** the VS Code Marketplace hosts AI agents (GitHub Copilot, Cline, Claude Code, Codex) and helpers.
- **Install:** Extensions panel in VS Code, search by name.
- **Benefits:** agents live where you already code; many work in VS Code forks too.
- **Limitations:** extension quality and security vary a lot, so check the publisher, downloads and permissions.
- **Link:** <https://marketplace.visualstudio.com/vscode>
- **Last checked:** 2026-12-13

### Antigravity plugins

- **What it is:** the plugin system of Google's Antigravity CLI, which replaced Gemini CLI extensions in 2026.
- **Install:** see the Antigravity documentation.
- **Benefits:** brings skills, hooks and integrations to Google's agent.
- **Limitations:** a young ecosystem; Gemini CLI extensions may need porting.
- **Link:** [Google's transition announcement](https://developers.googleblog.com/en/an-important-update-transitioning-gemini-cli-to-antigravity-cli/)
- **Last checked:** 2026-12-13

---
_Last reviewed: 13 December 2026._

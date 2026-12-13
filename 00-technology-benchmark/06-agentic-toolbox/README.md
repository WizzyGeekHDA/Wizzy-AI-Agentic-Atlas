# 06 · Agentic toolbox

A community catalog of **ready-to-use AI elements for agentic coding**: tools, skills, servers and files you can download, install and use today. If you want help from AI while you build, start here to see what already exists before building anything yourself.

Every entry says what the element is, how to install it, its benefits, its limitations, its cost or license, and when someone last checked it. Anyone can add an entry; once it is merged, it is available to the whole community.

## How the pieces fit together

```mermaid
flowchart LR
    You([You]) --> A[Coding agent<br/>Claude Code, Codex, Cursor…]
    R[Rules and context files<br/>AGENTS.md, CLAUDE.md] --> A
    S[Agent Skills<br/>SKILL.md folders] --> A
    P[Plugins and extensions] --> A
    A -->|MCP| M[MCP servers<br/>GitHub, browser, docs…]
    A --> C[Your code]
    C --> E[Evals, observability<br/>and security tools]
    F[Agent frameworks and SDKs] --> C
```

- The **coding agent** is the assistant that reads, writes and runs code with you.
- **Rules files**, **skills** and **plugins** teach it how your project and your team work.
- **MCP servers** give it tools: GitHub, a browser, up-to-date documentation, databases.
- **Frameworks and SDKs** are what you use when the agent you build is itself the product.
- **Evals, observability and security tools** check that what you built works and is safe.

## Sections

| # | Section | What you find there |
|---|---------|---------------------|
| 1 | [Coding agents](01-coding-agents.md) | Terminal, IDE and desktop agents that write and run code with you |
| 2 | [Agent Skills](02-agent-skills.md) | Installable skill packs that teach an agent a task or a domain |
| 3 | [MCP servers](03-mcp-servers.md) | Connectors that give agents tools and data |
| 4 | [Plugins and extensions](04-plugins-and-extensions.md) | Bundles of skills, commands, hooks and servers, and where to find them |
| 5 | [Rules and context files](05-rules-and-context-files.md) | Files that tell an agent how your project works |
| 6 | [Agent frameworks and SDKs](06-agent-frameworks-and-sdks.md) | Libraries for building your own agents |
| 7 | [Evals, observability and security](07-evals-observability-security.md) | Tools to test, trace and secure AI apps and AI-written code |

## Top 10 most-installed components

The ten most-installed items in Claude Code's official plugin marketplace, the largest public source of install counts for agentic coding add-ons. Each one is listed in the section that matches what it contains.

| Rank | Component | What it is | Installs | Section |
|:---:|-----------|-----------|---------:|---------|
| 1 | Frontend design | Skill for polished web interfaces | 1,134,112 | [Agent Skills](02-agent-skills.md#frontend-design) |
| 2 | Superpowers | Skill library: brainstorm, plan, TDD, debug, review | 1,009,371 | [Agent Skills](02-agent-skills.md#superpowers) |
| 3 | Code review | Multi-agent pull request review | 438,525 | [Plugins](04-plugins-and-extensions.md#code-review) |
| 4 | Context7 | MCP server: up-to-date library docs | 417,801 | [MCP servers](03-mcp-servers.md#context7) |
| 5 | Code simplifier | Agent that cleans up changed code | 346,763 | [Plugins](04-plugins-and-extensions.md#code-simplifier) |
| 6 | Playwright | MCP server: browser automation and testing | 319,887 | [MCP servers](03-mcp-servers.md#playwright-mcp) |
| 7 | GitHub | MCP server: repositories, issues, PRs | 319,381 | [MCP servers](03-mcp-servers.md#github-mcp-server) |
| 8 | CLAUDE.md management | Keeps project memory files current | 287,247 | [Rules and context files](05-rules-and-context-files.md#claudemd-management) |
| 9 | Feature dev | Guided feature development workflow | 256,017 | [Plugins](04-plugins-and-extensions.md#feature-dev) |
| 10 | Security guidance | Security review of agent-written code | 241,800 | [Evals, observability and security](07-evals-observability-security.md#security-guidance) |

**How to read it:** install counts come from claude.com's plugin marketplace on 10 November 2026, as compiled by [Locus](https://paywithlocus.com/guides/best-claude-code-plugins). They measure Claude Code users only, so tools that are popular elsewhere are under-represented. Many of these components also work with other agents: Superpowers supports more than 15 agents, and the MCP servers work with any MCP-compatible agent. By npm downloads across all agents, [Playwright MCP](03-mcp-servers.md#playwright-mcp) is the most-used MCP server. Popularity is not a quality or security review, so read each entry's limitations.

## How to choose (quick guide)

| You want to… | Start with |
|--------------|-----------|
| Get AI help in your editor without the terminal | An IDE agent (Cursor, GitHub Copilot, Cline) |
| Delegate whole tasks: features, refactors, tests | A terminal agent (Claude Code, Codex CLI, OpenCode, Aider) |
| Make any agent follow your project's conventions | An `AGENTS.md` file at the root of your repository |
| Teach an agent a repeatable workflow (PDF forms, a review checklist…) | An Agent Skill |
| Let an agent use GitHub, a browser or live documentation | An MCP server |
| Build your own agent as a product | An agent framework or SDK |

## Safety rules for everything in this catalog

- **Anything you install runs with your permissions.** Skills, plugins and MCP servers can execute code and read your files. Read what you install, prefer official or well-known sources, and pin versions.
- **Least privilege:** give tokens and MCP servers the smallest scope they need (read-only when possible).
- **Never paste secrets into a prompt**, and keep them out of rules files and skills.
- **Check the security register** in [00-security-and-vulnerabilities.md](../00-security-and-vulnerabilities.md) for known issues before installing.
- **Respect the course rules:** synthetic data only, and no graded work.

## Add an entry

1. Pick the right section page.
2. Copy the [toolbox entry template](../../_templates/toolbox-entry.md) and fill in every field, including the limitations. An entry without limitations will be sent back.
3. Add a row to the section's summary table and your entry card below it, in alphabetical order.
4. Open a pull request. Not ready to write it up? Open a "Toolbox suggestion" issue instead and someone else can pick it up.

What we accept:

- Tools, skills, servers and files that **anyone can get** (open source, free tier, or a widely available paid product).
- Your **own** skills, rules files and MCP servers, if they are public and documented. Put the source in your own repository or under `examples/` in the matching topic folder, and link it.
- Honest limitations and costs. Marketing copy is removed.

---
_Last reviewed: 13 December 2026._

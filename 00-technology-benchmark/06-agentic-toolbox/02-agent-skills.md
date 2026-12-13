# Agent Skills

An **Agent Skill** is a folder containing a `SKILL.md` file (instructions plus a short description) and, optionally, scripts, templates and reference files. The agent reads only the short description at first, and loads the full skill only when a task needs it, so you can install many skills without filling the context window.

Agent Skills is an **open standard**, now hosted by the Agentic AI Foundation, and more than 70 agent platforms support it, including Claude, ChatGPT, Codex, Cursor, GitHub Copilot and VS Code. A skill you write once can work across several agents.

| Skill or collection | What it covers | Source | License |
|---------------------|----------------|--------|---------|
| [Anthropic skills](#anthropic-skills) | Documents (Word, PDF, Excel, PowerPoint), design, development, examples | anthropics/skills | Mixed (see repository) |
| [Frontend design](#frontend-design) ⭐ | Distinctive, production-grade web interfaces | Anthropic | See repository |
| [Superpowers](#superpowers) ⭐ | A full development method: brainstorm, plan, TDD, debugging, code review, subagents | obra/superpowers | MIT |
| [Write your own skill](#write-your-own-skill) | Any workflow your team repeats | You | Your choice |

⭐ = in the [Top 10 most-installed components](README.md#top-10-most-installed-components).

## Entries

### Anthropic skills

- **What it is:** Anthropic's public repository of example and production skills, including the document skills (`docx`, `pdf`, `xlsx`, `pptx`) that power Claude's file creation.
- **Install (Claude Code):** run `/plugin marketplace add anthropics/skills`, then `/plugin install document-skills@anthropic-agent-skills` or `/plugin install example-skills@anthropic-agent-skills`.
- **Benefits:** high-quality, real-world examples of how to structure a skill; document skills work out of the box.
- **Limitations:** written for Claude first, so other agents may need small adaptations; some skills are source-available rather than open source, so check each license.
- **Link:** <https://github.com/anthropics/skills>
- **Last checked:** 2026-12-13

### Frontend design

- **What it is:** a skill from Anthropic that guides the agent to build polished, distinctive web interfaces instead of generic "AI-looking" pages. It is the most-installed plugin in Claude Code's official marketplace.
- **Install (Claude Code):** `/plugin install frontend-design@claude-plugins-official`. It is also in the [anthropics/skills](https://github.com/anthropics/skills) repository for other agents.
- **Benefits:** much better visual quality for prototypes, demos and capstone mock-ups with no design skills needed.
- **Limitations:** it shapes style, not product decisions, so you still need to say what the interface is for; the generated design still needs accessibility and responsiveness checks.
- **Link:** <https://github.com/anthropics/claude-plugins-official/tree/main/plugins/frontend-design>
- **Last checked:** 2026-12-13

### Superpowers

- **What it is:** a complete software development method for coding agents, packaged as a library of about 15 composable skills by Jesse Vincent (Prime Radiant). When you start building something, the agent doesn't jump straight into code. It first brainstorms with you to clarify the goal, shows you the design in short chunks to approve, writes a step-by-step plan, and then executes it with subagents using test-driven development and code review between tasks.
- **Skills inside:**
  - **Testing:** `test-driven-development` (red, green, refactor)
  - **Debugging:** `systematic-debugging`, `verification-before-completion`, `diagnosing-superpowers`
  - **Collaboration:** `brainstorming`, `writing-plans`, `executing-plans`, `dispatching-parallel-agents`, `subagent-driven-development`, `requesting-code-review`, `receiving-code-review`, `using-git-worktrees`, `finishing-a-development-branch`
  - **Meta:** `writing-skills` (how to write and test your own skills), `using-superpowers`
- **Install:**
  - Claude Code: `/plugin install superpowers@claude-plugins-official`
  - Codex CLI or the Codex app: search for "Superpowers" in `/plugins` (official Codex plugin marketplace)
  - Cursor: `/add-plugin superpowers` in Agent chat
  - GitHub Copilot CLI: `copilot plugin marketplace add obra/superpowers-marketplace`, then install `superpowers`
  - Antigravity: `agy plugin install https://github.com/obra/superpowers`
  - OpenCode and more than 10 other agents: see the README
- **Benefits:**
  - Turns a "just write the code" assistant into a disciplined engineer: spec first, plan second, tests always.
  - Skills trigger automatically, so you don't need to remember commands.
  - Lets an agent work autonomously for long stretches without drifting from the approved plan.
  - Works across many agents, and its `writing-skills` skill is the best hands-on lesson in how to write your own skills.
  - Open source (MIT), and the second most-installed plugin in Claude Code's official marketplace.
- **Limitations:**
  - Process has a cost: small one-line fixes still go through questions and planning, and the extra steps use more tokens and time.
  - Strongly opinionated (TDD, YAGNI, worktrees). If your team works differently, you will need to adapt or turn off some skills.
  - Long autonomous runs still need a human review of the final result.
  - Its optional "visual companion" loads a logo from the author's website to count usage (no project data). Turn it off with the `SUPERPOWERS_DISABLE_TELEMETRY` environment variable.
- **Best for this cohort:** building a capstone prototype with a coding agent; learning what a good agentic workflow looks like (it is a live example of topics 05, 07 and 10).
- **Link:** <https://github.com/obra/superpowers>
- **Last checked:** 2026-12-13

### Write your own skill

- **What it is:** a folder such as `my-skill/SKILL.md`. The file starts with a YAML header containing `name` and `description` (what the skill does and when to use it), followed by the instructions in Markdown.
- **Where to put it:** in your agent's skills folder (for example `.claude/skills/` in a project for Claude Code) or packaged in a plugin. See your agent's documentation.
- **Benefits:** captures team know-how once (review checklists, report formats, deployment steps); portable across agents that support the standard; easy to version in git.
- **Limitations:** a vague `description` means the agent won't pick the skill at the right time; scripts inside a skill run with your permissions, so review shared skills before installing them.
- **Specification:** <https://agentskills.io>
- **Last checked:** 2026-12-13

## Share your skill with the cohort

Put your skill's folder under `examples/` in the matching topic folder (for example `07-ai-agents-and-mcp/examples/skills/my-skill/`) or in your own public repository. Then add an entry above with the [toolbox entry template](../../_templates/toolbox-entry.md).

---
_Last reviewed: 13 December 2026._

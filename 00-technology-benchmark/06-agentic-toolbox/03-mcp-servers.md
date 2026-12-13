# MCP servers

An **MCP server** gives an agent tools and data through the [Model Context Protocol](../03-communication-protocols.md#mcp-model-context-protocol). Install a server once, and every MCP-compatible agent (Claude Code, Codex, Cursor, Copilot, Cline…) can use it.

> Adding a server in Claude Code, for example: `claude mcp add playwright -- npx @playwright/mcp@latest`. Other agents use a JSON configuration file; see their documentation.

| Server | Gives the agent | Runs | Cost |
|--------|-----------------|------|------|
| [Chrome DevTools MCP](#chrome-devtools-mcp) | A live Chrome: performance traces, network, console | Local (npx) | Free |
| [Context7](#context7) ⭐ | Up-to-date library documentation | Local (npx) or remote | Free tier |
| [Filesystem](#filesystem) | Read and write files in chosen folders | Local (npx) | Free |
| [GitHub MCP server](#github-mcp-server) ⭐ | Issues, pull requests, code, Actions | Remote or local | Free with a GitHub account |
| [MCP Registry](#mcp-registry) | A searchable catalog of public servers | Website and API | Free |
| [Playwright MCP](#playwright-mcp) ⭐ | A real browser: navigate, click, fill forms, test | Local (npx) | Free |

⭐ = in the [Top 10 most-installed components](README.md#top-10-most-installed-components). By npm downloads, Playwright MCP is the most-downloaded MCP server (about 43 million in November 2026), followed by Storybook's addon, Chrome DevTools MCP, Filesystem and Context7 ([source](https://mcp-hunter.com/blog/most-used-mcp-servers)).

## Entries

### Chrome DevTools MCP

- **What it is:** the Chrome DevTools team's server that lets an agent control and inspect a live Chrome browser.
- **Install:** `npx chrome-devtools-mcp@latest`, or in Claude Code `/plugin install chrome-devtools-mcp@claude-plugins-official`.
- **Benefits:** the agent can record performance traces, read network requests and console errors with source-mapped stack traces, so it can debug the front end it wrote.
- **Limitations:** Chrome only; like any browser agent, keep it away from logged-in accounts with real data.
- **Link:** <https://github.com/ChromeDevTools/chrome-devtools-mcp>
- **Last checked:** 2026-12-13

### Context7

- **What it is:** a server that fetches current, version-specific documentation for thousands of libraries and adds it to the agent's context.
- **Install:** `npx -y @upstash/context7-mcp`, the hosted server at `https://mcp.context7.com/mcp`, or in Claude Code `/plugin install context7@claude-plugins-official`.
- **Benefits:** fewer hallucinated or outdated APIs, especially for fast-moving frameworks.
- **Limitations:** only covers indexed libraries; rate limits without an API key; adds tokens to every lookup.
- **Link:** <https://github.com/upstash/context7>
- **Last checked:** 2026-12-13

### Filesystem

- **What it is:** a reference server from the MCP project that lets an agent read and write files, limited to the folders you list.
- **Install:** `npx -y @modelcontextprotocol/server-filesystem /path/to/allowed/folder`
- **Benefits:** simple and well documented, a good first server to understand MCP; access is limited to the folders you allow.
- **Limitations:** a reference implementation, not a hardened product; coding agents usually have file access already.
- **Link:** <https://github.com/modelcontextprotocol/servers>
- **Last checked:** 2026-12-13

### GitHub MCP server

- **What it is:** GitHub's official server for working with repositories, issues, pull requests and Actions.
- **Install:** use the hosted server at `https://api.githubcopilot.com/mcp/` (sign in with OAuth or a token), run it locally with Docker, or in Claude Code `/plugin install github@claude-plugins-official`.
- **Benefits:** official and maintained by GitHub; the remote version needs no local install; toolsets let you turn on only what you need.
- **Limitations:** a token with broad scopes is a real risk, so use fine-grained, read-only tokens where you can; content from issues and PRs is untrusted input (prompt injection).
- **Link:** <https://github.com/github/github-mcp-server>
- **Last checked:** 2026-12-13

### MCP Registry

- **What it is:** the official, community-driven catalog of publicly available MCP servers.
- **Install:** nothing to install; browse it or query its API.
- **Benefits:** one place to discover servers, with metadata on how to run them.
- **Limitations:** being listed is not a security review, so check the publisher and the code before you install.
- **Link:** <https://registry.modelcontextprotocol.io>
- **Last checked:** 2026-12-13

### Playwright MCP

- **What it is:** Microsoft's server that lets an agent drive a real browser using the page's accessibility tree, not screenshots.
- **Install:** `npx @playwright/mcp@latest`, or in Claude Code `/plugin install playwright@claude-plugins-official`.
- **Benefits:** lets an agent test the web app it just built, reproduce bugs, and fill forms; fast and deterministic.
- **Limitations:** a browser agent can reach any site, so keep it away from accounts with real data; pages it reads are untrusted input.
- **Link:** <https://github.com/microsoft/playwright-mcp>
- **Last checked:** 2026-12-13

## Before you install any MCP server

- Prefer official servers from the vendor of the system you connect to.
- Pin the version (for example `@playwright/mcp@0.0.87`) for anything you rely on.
- Give the server the smallest permissions and token scopes possible.
- Check the [security register](../00-security-and-vulnerabilities.md): MCP SDKs and servers have had vulnerabilities in 2026.

---
_Last reviewed: 13 December 2026._

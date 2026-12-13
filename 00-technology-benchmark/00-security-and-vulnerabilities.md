# Security and vulnerabilities

A community register of **known, public vulnerabilities from 2026 onwards** that affect the languages, frameworks and tools used to build AI and agentic applications. For each one, it lists what is affected, which versions fix it, and how to patch safely, including on systems already running in production.

If you see, read about or detect something that belongs here, add it. One entry can save a classmate's production app.

> **This page does not replace official sources.** The authoritative, complete lists are the [GitHub Advisory Database](https://github.com/advisories), [OSV](https://osv.dev) and the [NVD](https://nvd.nist.gov). This register highlights the issues most relevant to AI stacks and explains them in plain language. Always confirm versions in the official advisory before patching.

## Rules before you add anything

1. **Only public vulnerabilities.** An entry must have a published CVE or GitHub Security Advisory (GHSA) ID and a link to the official advisory.
2. **Never disclose a new vulnerability here.** If you found a problem that is not public yet, or not fixed yet, report it privately to the maintainer (their `SECURITY.md` or a [private GitHub vulnerability report](https://docs.github.com/en/code-security/security-advisories/guidance-on-reporting-and-writing-information-about-vulnerabilities/privately-reporting-a-security-vulnerability)). Publishing it first puts every user at risk. See [SECURITY.md](../SECURITY.md).
3. **No exploit code.** Describe the impact and the fix, not how to attack.
4. **Cite the source** and the date you checked it. Fixed versions sometimes change when a fix turns out to be incomplete.
5. **No details about real systems.** Don't name a company, a server or an app that is vulnerable.

## How to read the register

- **Severity** comes from the official advisory (Critical, High, Moderate, Low) with its CVSS score.
- **Fixed in** is the first patched version. Upgrading to the **latest** release of the same major line is usually better, because later releases often fix related issues.
- **Status** is `Fixed` when a patched version exists, or `No fix yet` when only workarounds are available.

## Register

Sorted by date published, newest first.

| Published | ID | Component | Language | Severity | Affected | Fixed in | Impact in one line |
|-----------|----|-----------|----------|----------|----------|----------|--------------------|
| 2026-10-14 | [CVE-2026-96889](https://github.com/advisories/GHSA-2464-fhr4-w9xw) | Next.js (`next`) | TypeScript / JavaScript | Critical (9.5) | 10.0.0–15.5.27, 16.0.0–16.4.0 | 15.5.28, 16.4.1 | Remote code execution through the Image Optimization API on glibc-based Linux, via the `sharp` image library |
| 2026-08-27 | [CVE-2026-37004](https://github.com/advisories/GHSA-6wvf-77m9-58rm) | LiteLLM proxy (`litellm`) | Python | Critical (9.8) | < 1.83.7 | 1.83.7 | Unauthenticated command execution through template injection in the `/prompts/test` endpoint |
| 2026-06-05 | [CVE-2026-52869](https://github.com/advisories/GHSA-jpw9-pfvf-9f58) | MCP Python SDK (`mcp`) | Python | High (7.1) | ≤ 1.27.1 | 1.27.2 | On SSE and Streamable HTTP servers with auth, one client can send messages into another client's session if it knows the session ID |
| 2026-05-26 | [CVE-2026-4372](https://github.com/advisories/GHSA-29pf-2h5f-8g72) | Hugging Face Transformers (`transformers`) | Python | High (7.8) | < 5.3.0 | 5.3.0 | Loading a malicious model can run attacker code even without `trust_remote_code` |
| 2026-05-05 | [CVE-2026-44843](https://github.com/advisories/GHSA-pjwx-r37v-7724) | LangChain (`langchain-core`) | Python | High (8.2) | ≤ 0.3.84, 1.0.0–1.3.2 | 0.3.85, 1.3.3 | Unsafe deserialization of run data lets attacker-supplied input instantiate trusted classes |
| 2026-02-27 | [CVE-2026-28416](https://github.com/advisories/GHSA-jmh7-g254-2cq9) | Gradio (`gradio`) | Python | High (8.2) | < 6.6.0 | 6.6.0 | Server-side request forgery when `gr.load()` loads an untrusted Space, exposing internal services and cloud metadata |
| 2026-02-25 | [CVE-2026-27577](https://github.com/advisories/GHSA-vpcf-gvg4-6qwr) | n8n (`n8n`) | TypeScript / JavaScript | Critical (9.4) | < 1.123.22, 2.0.0–2.9.2, 2.10.0 | 1.123.22, 2.9.3, 2.10.1 | Users who can edit workflows can escape the expression sandbox and run commands on the host |
| 2026-02-23 | [CVE-2026-27794](https://github.com/advisories/GHSA-mhr3-j7m5-c7c9) | LangGraph (`langgraph-checkpoint`) | Python | Moderate (6.6) | < 4.0.0 | 4.0.0 | Remote code execution through pickle in the caching layer, if an attacker can write to the cache backend |
| 2026-02-02 | [CVE-2026-22778](https://github.com/advisories/GHSA-4r2x-xpjr-7cvv) | vLLM (`vllm`) | Python | Critical (9.8) | 0.8.3–0.14.0 | 0.14.1 (use ≥ 0.24.0) | Remote code execution through a crafted video URL on servers that serve video models. A follow-up leak ([CVE-2026-54236](https://github.com/advisories/GHSA-hgg8-fqqc-vfmw)) was fixed in 0.24.0 |
| 2026-01-26 | [CVE-2026-24747](https://github.com/advisories/GHSA-63cw-57p8-fm3p) | PyTorch (`torch`) | Python | High (8.8) | < 2.10.0 | 2.10.0 | A malicious checkpoint can corrupt memory even with `torch.load(..., weights_only=True)` |

_Seed entries checked against the GitHub Advisory Database and PyPI vulnerability data on 13 December 2026._

## Entry details

Add a short section for an entry when it needs more than one line: workarounds, who is really exposed, or special patching steps. Use the [vulnerability entry template](../_templates/vulnerability-entry.md).

### CVE-2026-96889 · Next.js Image Optimization RCE

- **Who is exposed:** self-hosted Next.js apps on glibc-based Linux that use the built-in image optimization.
- **Fix:** upgrade `next` to 15.5.28 or 16.4.1 or later. This also pulls in a fixed `sharp`.
- **Workaround if you can't upgrade today:** make sure the installed `sharp` is at least 0.35.5 (`npm ls sharp`).

### CVE-2026-37004 · LiteLLM proxy template injection

- **Who is exposed:** anyone running the LiteLLM proxy (AI gateway) reachable from a network.
- **Fix:** upgrade to 1.83.7 or later. Several other LiteLLM proxy advisories were published in 2026, so prefer the latest release.
- **After patching:** an AI gateway holds API keys for every model provider. If the proxy was exposed while vulnerable, **rotate those keys**.

### CVE-2026-52869 · MCP Python SDK session isolation

- **Who is exposed:** MCP servers built with the Python SDK that use SSE or stateful Streamable HTTP **with authentication**. stdio servers, stateless servers and servers without auth are not affected.
- **Fix:** upgrade `mcp` to 1.27.2 or later. If many users share one OAuth client, also set `AccessToken.subject` from the token's `sub` claim.

### CVE-2026-4372 and CVE-2026-24747 · Loading untrusted models

- **Lesson:** a model file is code. Load models only from sources you trust, prefer the `safetensors` format, and keep `transformers` and `torch` up to date.

### CVE-2026-44843 · LangChain deserialization

- **Workarounds from the advisory:** never pass user-controlled data to `load()` or `loads()`; if you use `load()`, pass a narrow `allowed_objects` list instead of `"all"`; move off `RunnableWithMessageHistory`, `astream_log()` and `astream_events(version="v1")`.

### CVE-2026-27577 · n8n expression sandbox escape

- **Short-term mitigation from the advisory:** limit workflow creation and editing to fully trusted users, and run n8n with restricted OS privileges and network access. This reduces risk but does not replace the upgrade.

## Patching a production system safely

Follow these steps so users are not impacted while you fix a vulnerability.

### 1. Find out if you are affected (15 minutes)

- Check the exact installed version, including **transitive** dependencies (a library that your library uses):
  - Python: `pip show <package>` or `pip list`, `pip-audit`, `uv tree`
  - JavaScript / TypeScript: `npm ls <package>`, `npm audit`, `pnpm why <package>`
  - Any language: `osv-scanner scan source -r .`
- Read the "who is exposed" conditions in the advisory. Many issues only apply when a specific feature or endpoint is enabled.

### 2. Reduce exposure right away (if critical and exposed)

- Turn off the affected feature or endpoint, put it behind authentication, or block it at the gateway or firewall.
- Apply the workaround from the advisory, if there is one.
- If remote code execution was possible, assume secrets may have leaked: plan to **rotate API keys and credentials**.

### 3. Patch in a branch, never directly in production

- Upgrade to the fixed version (prefer the latest release of the same major version) and update the **lockfile** (`package-lock.json`, `pnpm-lock.yaml`, `poetry.lock`, `uv.lock`, `requirements.txt` with pinned versions).
- If the vulnerable package is transitive and its parent hasn't released a fix yet, force the safe version: `overrides` in `package.json` (npm), `resolutions` (Yarn) or `pnpm.overrides`; for Python, a constraints file (`pip install -c constraints.txt`).
- Read the release notes for breaking changes, especially for major versions.

### 4. Test

- Run the automated tests, then a short manual check of the main user journeys, including AI features (a few prompts, a tool call, a RAG query).
- For AI components, re-run your evals if you have them. A library upgrade can change model behaviour or output formats.

### 5. Deploy gradually, with a way back

- Deploy to **staging** first.
- Then roll out to production with **blue-green** or **canary** deployment (a small share of traffic first), during a low-traffic window if possible.
- Keep the previous version ready for an immediate **rollback**.
- Watch errors, latency and logs closely for the first hour.

### 6. Close the loop

- Check logs for signs of exploitation from before the patch.
- Rotate secrets if exposure was possible.
- Update the register entry if you learned something useful (an extra step, a breaking change, a workaround).

## Keeping dependencies healthy

Most vulnerabilities reach an AI app through its dependencies. These habits prevent most surprises:

| Habit | Why | How |
|-------|-----|-----|
| Commit a lockfile | Everyone, including production, installs exactly the same versions | `package-lock.json`, `pnpm-lock.yaml`, `uv.lock`, `poetry.lock` |
| Turn on automated alerts and updates | You hear about a vulnerability the day it is published | GitHub Dependabot alerts and security updates, or Renovate |
| Scan in CI | A vulnerable version can't be merged unnoticed | `npm audit --audit-level=high`, `pip-audit`, `osv-scanner` |
| Keep an inventory (SBOM) | In a crisis you know in minutes which apps use the package | `syft`, GitHub dependency graph |
| Update often, in small steps | Small upgrades are easy to test; big jumps are risky | A monthly dependency day |
| Treat models and MCP servers as dependencies | Model files and MCP servers run code with access to your data | Pin model revisions, prefer `safetensors`, review and pin MCP servers, give them least privilege |
| Remove what you don't use | Every dependency is attack surface | Periodic clean-up |

## Where to watch for new vulnerabilities

- [GitHub Advisory Database](https://github.com/advisories): filter by ecosystem (pip, npm, Go, Maven, NuGet, Rust)
- [OSV.dev](https://osv.dev): open source vulnerabilities across ecosystems
- [NVD](https://nvd.nist.gov) and [CISA Known Exploited Vulnerabilities](https://www.cisa.gov/known-exploited-vulnerabilities-catalog): vulnerabilities actively used by attackers
- The security pages and release notes of the frameworks you use
- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/): AI-specific risk categories such as prompt injection and excessive agency

## How to contribute an entry

1. Check the issue is public and has a CVE or GHSA ID.
2. Add one row to the register table, in date order.
3. If needed, add a details section using the [entry template](../_templates/vulnerability-entry.md).
4. Open a pull request with the "Security register" type ticked. To flag one quickly without writing it up, open a "Security register entry" issue instead.

---
_Last reviewed: 13 December 2026._

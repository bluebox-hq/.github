<!--
  bluebox-hq org profile, v1 (December 10, 2026).
  Copy sources: bluebox.ai build 1.1.21 and the Website 3.0 chat inputs file. Do not add claims that are not on the live site.
  House style: no em dashes, no exclamation points, no emoji.
-->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.png">
  <img src="assets/hero-light.png" width="800" alt="The Bluebox wordmark and the headline “Scale your software factory. Trust what ships.” beside a card in which a coding agent’s Plan, Code, Test steps exchange context and pull requests with Bluebox’s Brief, Check, Fix.">
</picture>

<h3 align="center">Production context for every coding agent.</h3>

<p align="center">Bluebox closes the reliability loop around your coding agents with production context: a brief before they build, a check on every merge, and evidence-backed fixes when production breaks.</p>

<p align="center">
  <a href="https://app.bluebox.ai/signup?utm_source=github&utm_medium=org_profile&utm_content=top_links"><b>Get started</b></a> ·
  <a href="https://docs.bluebox.ai/get-started?utm_source=github&utm_medium=org_profile&utm_content=top_links">Quickstart</a> ·
  <a href="https://docs.bluebox.ai/?utm_source=github&utm_medium=org_profile&utm_content=top_links">Docs</a> ·
  <a href="https://bluebox.ai/?utm_source=github&utm_medium=org_profile&utm_content=top_links">See how it works</a>
</p>

<p align="center">
  <a href="https://app.bluebox.ai/signup?utm_source=github&utm_medium=org_profile&utm_content=badges"><img alt="Start free" src="https://img.shields.io/badge/Start_free-0051FF?style=flat-square"></a>
  <a href="https://docs.bluebox.ai/mcp-server?utm_source=github&utm_medium=org_profile&utm_content=badges"><img alt="MCP server" src="https://img.shields.io/badge/MCP_server-5E6479?style=flat-square"></a>
  <a href="https://docs.bluebox.ai/get-started?utm_source=github&utm_medium=org_profile&utm_content=badges"><img alt="OpenTelemetry" src="https://img.shields.io/badge/OpenTelemetry-5E6479?style=flat-square"></a>
  <a href="https://docs.bluebox.ai/?utm_source=github&utm_medium=org_profile&utm_content=badges"><img alt="Docs" src="https://img.shields.io/badge/Docs-5E6479?style=flat-square"></a>
</p>

## How it works

Plan smarter, ship safer, and resolve problems faster with context from the world your code runs in. Production context flows into your agent's Plan, Code, Test loop, and its pull requests flow back through Bluebox's Brief, Check, Fix.

- **Brief.** Ship with confidence. Bluebox provides agents with production context, blast radius, and identifies critical vulnerabilities to make better-informed changes.
- **Check.** Check every change. Bluebox continuously checks every merge against real production behavior. More autonomy for agents, full visibility for you.
- **Fix.** Get better with every release. Bluebox detects issues, explains them with evidence, proposes fixes, and uses each outcome to improve the next brief.

When Bluebox finds a problem, it opens a GitHub issue with the root cause, affected services, and a recommended fix, ready for your coding agent.

## Up and running in 5 minutes

Setup runs agent to agent. You make two connections and Bluebox does the rest.

```bash
npm install -g @bluebox-hq/bluebox-cli
bluebox setup
```

1. Connect your coding agent.
2. Point to your GitHub repository.
3. Bluebox instruments your app, with auto-instrumentation through OpenTelemetry, or bring your existing setup.
4. First findings.

Free for individual developers. No credit card to start. [Read the quickstart](https://docs.bluebox.ai/get-started?utm_source=github&utm_medium=org_profile&utm_content=quickstart) or see the [CLI package on npm](https://www.npmjs.com/package/@bluebox-hq/bluebox-cli).

## Works with your agents, repos, and telemetry

- **Coding agents:** [GitHub Copilot](https://docs.bluebox.ai/mcp-server?utm_source=github&utm_medium=org_profile&utm_content=works_with#visual-studio-code) · [Claude Code](https://docs.bluebox.ai/coding-agent-workflows?utm_source=github&utm_medium=org_profile&utm_content=works_with#install-the-claude-code-plugin) · [Grok Build](https://docs.bluebox.ai/mcp-server?utm_source=github&utm_medium=org_profile&utm_content=works_with#cursor) · [Codex](https://docs.bluebox.ai/mcp-server?utm_source=github&utm_medium=org_profile&utm_content=works_with#codex) · [Kiro](https://docs.bluebox.ai/mcp-server?utm_source=github&utm_medium=org_profile&utm_content=works_with#kiro) · [opencode](https://docs.bluebox.ai/mcp-server?utm_source=github&utm_medium=org_profile&utm_content=works_with#any-other-mcp-client) · [Antigravity](https://docs.bluebox.ai/mcp-server?utm_source=github&utm_medium=org_profile&utm_content=works_with#any-other-mcp-client) · [Devin Desktop](https://docs.bluebox.ai/mcp-server?utm_source=github&utm_medium=org_profile&utm_content=works_with#any-other-mcp-client)
- **Any other MCP client:** connect to `https://app.bluebox.ai/v1/mcp`. See the [MCP server docs](https://docs.bluebox.ai/mcp-server?utm_source=github&utm_medium=org_profile&utm_content=works_with).
- **Open standards, no lock-in:** OpenTelemetry for observability, OpenFeature for flags, and OpenInference for AI tracing.

## Try it on a sample app

- **[Self-guided workshop](https://jasonostroski.github.io/bluebox-workshop-guide/):** self-guided labs in a codespace. Connect Bluebox, then find and fix a real production issue.
- **[See how it works](https://bluebox.ai/?utm_source=github&utm_medium=org_profile&utm_content=try_it):** a 30-second walkthrough of Brief, Check, Fix on bluebox.ai.

## Security and data

- **Data retention:** traces for 5 days and other data for 15 days on Free, 10 and 30 days on Pro, and custom limits on Enterprise.
- **Reporting a vulnerability:** follow our [security policy](https://github.com/bluebox-hq/.github/blob/main/SECURITY.md). Please don't open a public issue.
- **Policies:** [Privacy](https://bluebox.ai/privacy/?utm_source=github&utm_medium=org_profile&utm_content=security) · [Terms](https://bluebox.ai/terms/?utm_source=github&utm_medium=org_profile&utm_content=security)

## Repositories

- **[skills](https://github.com/bluebox-hq/skills):** skills for coding agents. Install with `npx skills add bluebox-hq/skills`.

---

<p align="center">
  <a href="https://discord.gg/yzNyBPvNVB">Discord</a> ·
  <a href="https://blog.bluebox.ai/?utm_source=github&utm_medium=org_profile&utm_content=footer">Blog</a> ·
  <a href="https://x.com/blueboxhq">X</a> ·
  <a href="https://www.linkedin.com/company/blueboxhq/">LinkedIn</a> ·
  <a href="https://www.youtube.com/@blueboxhq">YouTube</a> ·
  <a href="mailto:hello@bluebox.ai">hello@bluebox.ai</a>
</p>

<!--
  Hiring line. Uncomment only if a Bluebox role is listed at https://bluebox.ai/jobs/ on the day this merges.
<p align="center">We're hiring. <a href="https://bluebox.ai/jobs/?utm_source=github&utm_medium=org_profile&utm_content=footer">See open roles</a>.</p>
-->

<p align="center"><sub>© 2026 Dynatrace</sub></p>

# AgentOpsLab — 48h MCP & AI Agent Security Checkup (Sample Report)

> Real AI tools. Tested, not hyped.

This repository contains a **3-page anonymized sample report** from **AgentOpsLab's 48-hour Read-Only MCP Server & AI Agent Skill Security Checkup** for developers and engineering teams running Claude Code, Cursor, VS Code, or Codex CLI.

## What's in This Repo

- **[Sample Report (PDF)](./AgentOpsLab-Sample-48h-MCP-Security-Checkup-Report.pdf)** — 3-page formatted executive & technical sample report with severity-graded findings (`CRITICAL` / `HIGH` / `MEDIUM` / `LOW`), redacted evidence, and copy-paste fix diffs.
- **[Sample Report (Markdown)](./AgentOpsLab-Sample-48h-MCP-Security-Checkup-Report.md)** — plain-text Markdown version for direct review in GitHub.

## What the 48h Security Checkup Covers

1. **Known MCP CVEs & Version Pinning** — flags vulnerable MCP server versions (e.g., `CVE-2026-155803`, `CVE-2026-159434`) and unpinned `@latest` `npx` / `uvx` / Docker references.
2. **Write & Permission Boundaries** — audits `--allow-write`, `--dangerously-skip-permissions`, `allowWrite: true`, overly broad `allowed-tools`, and host filesystem mounts.
3. **Network & Credential Hygiene** — catches `0.0.0.0` local HTTP exposure, missing Host/Origin allowlists (DNS rebinding), and hardcoded API keys or bearer tokens (all secrets redacted).
4. **Third-Party `SKILL.md` Preflight** — scans for `curl | bash`, obfuscated base64 loaders, sensitive path access (`~/.ssh`, `.env`, `~/.aws`, browser profiles), prompt-injection overrides, and hidden Unicode (`U+200B`, `U+202E`).
5. **Container Isolation** — reviews non-root execution, read-only rootfs, dropped Linux capabilities, and network boundaries.

## Free Browser Checker

Use the [free MCP & SKILL.md Security Checker](https://mcp-skill-checker.apps.grok.bot) to review MCP configurations and agent skills directly in your browser, without uploading any data.

New checks added on Dec 29, 2026:

- **Hidden HTML comments** — flags comments in `SKILL.md` and other Markdown files, especially instruction-like text hidden from rendered output.
- **Environment dumps** — flags `printenv`, `env` dumps, `JSON.stringify(process.env)`, `os.environ` iteration, `/proc/self/environ`, and `Get-ChildItem Env:`, with higher severity when combined with `curl`, `wget`, `fetch`, `requests`, or `nc`.
- **`mcp-server-git` ([GHSA-wmqp-mjqx-wrvr](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-wmqp-mjqx-wrvr))** — affects 2026.12.18 and earlier; upgrade to 2026.12.25 or newer, which requires Python 3.11+.
- **Git remote tokens** — flags credentials embedded in Git remote URLs, including username tokens and `?private_token=` parameters. Remove them and use a Git credential helper.
- **FastMCP ([GHSA-c2xp-w798-5c6j](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-c2xp-w798-5c6j))** — upgrade to 3.4.17 or newer on 3.x, or 4.2.11 or newer on 4.x.
- **`mcporter` ([CVE-2026-159434 / GHSA-64xp-3mwg-mg45](https://github.com/advisories/GHSA-64xp-3mwg-mg45))** — affects 0.11.0–0.20.0 in `serve --http` mode; upgrade to 0.20.1 or newer and use `--allow-host` for required hostnames.

## Tools & Services

- **DIY Offline Audit Kit ($15 one-time, MIT licensed):** [MCP & Agent Skill Security Audit Kit on Gumroad](https://synergy0408.gumroad.com/l/ugvuzj) — includes `mcp_config_lint.py`, `skill_preflight.sh`, hardened Docker/MCP templates, 25-point PDF checklist, and unit tests.
- **Done-for-You 48h Security Checkup ($200 / $500 / $800):** [Order on Fiverr](https://www.fiverr.com/jia_jack/audit-your-mcp-server-configs-and-ai-agent-skills-in-48-hours) — strictly read-only static review with severity-graded PDF/Markdown report, fix diffs, and optional hardening + verified re-test.

## Channels

- **X:** [@AgentOpsHQ](https://x.com/AgentOpsHQ)
- **YouTube:** [@AgentOpsHQ](https://www.youtube.com/@AgentOpsHQ)

---
*Scope note: All checkups and tools are strictly read-only static reviews for authorized configs and repositories. Clean reports are a review aid, not a security guarantee.*

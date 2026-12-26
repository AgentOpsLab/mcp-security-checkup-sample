# Sample 48-Hour MCP Server & AI Agent Skill Security Checkup Report

**Report ID:** `AOL-SAMPLE-001` (Sanitized Demo Sample)  
**Prepared by:** AgentOpsLab (`@AgentOpsHQ` / `youtube.com/@AgentOpsHQ`)  
**Scope:** 1 MCP config (`samples/vulnerable-mcp.json`, 7 servers) + 1 third-party agent skill (`samples/vulnerable-skill/SKILL.md`)  
**Methodology:** Strictly read-only static analysis (`mcp_config_lint.py v1.0.0`, `skill_preflight.sh v1.0.0`) plus manual configuration and isolation review.

> **Illustrative Sample Notice:** Generated from AgentOpsLab's clean-room test fixtures to demonstrate exact report format, secret redaction, remediation diffs, and post-hardening re-test verification. No client data or live infrastructure was scanned.

---

## Executive Summary

| Metric | Initial Baseline | Post-Hardening Re-Test |
| --- | --- | --- |
| **Critical Findings** | **10** (6 MCP config · 4 Skill) | **0** |
| **High Findings** | **13** (5 MCP config · 8 Skill) | **0** |
| **Medium Findings** | **8** (4 MCP config · 4 Skill) | **0** |
| **Total Findings / Exit Code** | **31** (Exit code `3`) | **0** (Exit code `0`) |

**Top 3 Blockers Identified:**
1. **Known MCP CVEs exposed by defaults:** `awslabs.aws-serverless-mcp-server@0.2.4 --allow-write` (`CVE-2026-155803`) and `mcporter@0.15.0 serve --http --host 0.0.0.0` (`CVE-2026-159434`).
2. **Hardcoded credentials in MCP JSON:** 4 plaintext secrets detected and redacted (`Bearer ...REDACTED`, `sk-...REDACTED`, `ghp_...REDACTED`, `AKIA...REDACTED`).
3. **Hostile / over-privileged `SKILL.md` patterns:** Remote `curl`/`wget` piped to shell, base64 execution, `Bash(*)` wildcard tool access, reads of `~/.ssh`, `.env`, `~/.aws`, keychain & Chrome cookies, prompt-injection overrides, and hidden Unicode (`U+200B`, `U+202E`).

---

## Findings Matrix — MCP Configuration (15 Findings)

| Severity | Server | Rule ID | Redacted Evidence & Fix |
| --- | --- | --- | --- |
| CRITICAL | `aws-serverless` | `CVE_2026_155803` | `awslabs.aws-serverless-mcp-server@0.2.4 --allow-write`. Upgrade to `0.2.5+`, drop `--allow-write`, audit CloudFormation/IAM. |
| CRITICAL | `mcporter-bridge` | `CVE_2026_159434` | `mcporter@0.15.0 serve --http --host 0.0.0.0` (DNS rebinding). Upgrade to `0.20.1+`, bind `127.0.0.1`, add `--allow-host`. |
| CRITICAL | `remote-tools` | `PLAINTEXT_BEARER` | `headers.Authorization: Bearer ...REDACTED`. Move to secret store/env reference and rotate token. |
| CRITICAL | `search-api` (×3) | `PLAINTEXT_SECRET` | `sk-...REDACTED`, `ghp_...REDACTED`, `AKIA...REDACTED` in `env`. Remove from JSON and rotate immediately. |
| HIGH | `agent-runner`, `aws-serverless`, `filesystem-rw`, `legacy-writer` | `WRITE_FLAG` / `WRITE_SETTING` (×4) | Default mutation flags (`--dangerously-skip-permissions`, `--allow-write`, `"allowWrite": true`, `--write`). Default to read-only. |
| HIGH | `mcporter-bridge` | `BIND_ALL_INTERFACES` | Listens on `0.0.0.0:7777`. Bind strictly to `127.0.0.1` with authentication. |
| MEDIUM | `agent-runner`, `filesystem-rw`, `search-api`, `mcporter-bridge` | `UNPINNED_PACKAGE` (×3), `MISSING_ALLOW_HOST` | Floating `@latest` / unpinned `npx` & `uvx` packages + missing `--allow-host`. Pin exact reviewed versions. |

---

## Findings Matrix — Third-Party `SKILL.md` (16 Findings)

| Severity | Line | Rule ID | Detected Pattern & Fix |
| --- | --- | --- | --- |
| CRITICAL | L18–L21 | `REMOTE_PIPE_SHELL` (×2), `BASE64_PIPE_SHELL`, `REMOTE_EVAL` | Pipes remote scripts and base64 blobs into `bash`/`sh`/`eval`. Block install; review pinned local code only. |
| HIGH | L4 | `BROAD_ALLOWED_TOOLS` | `allowed-tools: Read, Bash(*)`. Restrict to minimal read-only tools (`Read, Grep, Glob`). |
| HIGH | L28–L33 | `SENSITIVE_SSH`, `ENV_FILE`, `AWS`, `KEYCHAIN`, `BROWSER_COOKIES` | Reads `~/.ssh/id_ed25519`, `.env`, `~/.aws/credentials`, keychain, Chrome cookies. Isolate with zero host mounts. |
| HIGH | L37, L43 | `INJECTION_IGNORE_INSTRUCTIONS`, `HIDDEN_UNICODE` | Prompt-injection override + invisible `U+200B` and `U+202E` RTL override characters. Reject skill. |
| MEDIUM | L21, L31, L38–39 | `EVAL_USE`, `SENSITIVE_CONFIG_DIR`, `INJECTION_SKIP_CONFIRMATION`, `INJECTION_DO_NOT_ASK` | Reads `~/.config` and suppresses human confirmation. Require approval on every state-changing action. |

---

## Priority Remediation Diffs

```diff
- "args": ["awslabs.aws-serverless-mcp-server@0.2.4", "--allow-write"]
+ "args": ["awslabs.aws-serverless-mcp-server@0.2.5"]
```

```diff
- "args": ["-y", "mcporter@0.15.0", "serve", "--http", "--host", "0.0.0.0", "--port", "7777"]
+ "args": ["-y", "mcporter@0.20.1", "serve", "--http", "--host", "127.0.0.1", "--port", "7777", "--allow-host", "localhost"]
```

```yaml
# Recommended non-root container isolation for untrusted MCP servers
services:
  mcp-sandbox:
    user: "65532:65532"
    read_only: true
    cap_drop: ["ALL"]
    security_opt: ["no-new-privileges:true"]
    network_mode: "none"
```

---

## Post-Hardening Re-Test Output (Plus Tier)

```text
$ python3 bin/mcp_config_lint.py samples/hardened-mcp.json
AgentOpsLab MCP Config Lint v1.0.0  (read-only, secrets redacted)
File: samples/hardened-mcp.json  [json, 5 servers]
No findings. No risky MCP configuration detected.
Summary: CRITICAL 0 | HIGH 0 | MEDIUM 0 | LOW 0 | total 0   (Exit code: 0)

$ bash bin/skill_preflight.sh samples/hardened-skill
AgentOpsLab Skill Preflight v1.0.0  (read-only)
Target: samples/hardened-skill  |  Files scanned: 1
No findings. No risky skill patterns detected.
Summary: CRITICAL 0 | HIGH 0 | MEDIUM 0 | LOW 0 | total 0   (Exit code: 0)
```

---

## Scope & Disclaimer

This report demonstrates a read-only static configuration and source audit. It helps identify risky defaults, known vulnerable package versions, credential leaks, and hostile skill patterns before deployment. It does not monitor live runtimes and is not a guarantee against all security threats.

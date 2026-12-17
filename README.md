# Agent Guardrail CLI

[![Live Demo](https://img.shields.io/badge/Live%20Demo-agent--guardrail--cli.vercel.app-00e5ff?style=for-the-badge&logo=vercel&logoColor=black)](https://agent-guardrail-cli.vercel.app) [![Built by Ramon Cortez](https://img.shields.io/badge/Built%20by-Ramon%20Cortez-00ff9d?style=for-the-badge)](https://linkedin.com/in/ramon-cortez-a227a2112)

A simulation of a CLI design that audits AI agent actions before they fire and issues a **pass/fail verdict**. The page is scripted; the CLI itself is not built yet. See Honest limits.

Built for 10–50 employee companies who are deploying AI agents and need confidence that agents won't hallucinate, leak PII, or make destructive API calls.


---

## What It Does

In the design, before any agent action executes you run it through `guardrail audit-check`. It validates the payload against your active policy rules and returns a clear verdict:

```
✅  VERDICT: PASS — Safe to execute
🚫  VERDICT: BLOCKED — Destructive write operation
⚠️  VERDICT: WARN — Rate limit threshold approached
```

In the design, every check is logged to an audit trail. In this simulation the log entries and hashes are fixed text.

---

## Core Commands

| Command | Purpose |
|---|---|
| `guardrail audit-check --payload <file.json>` | Pre-execution audit — validates action against policy rules |
| `guardrail log-inspect --last <n>` | Planned: read the audit trail |
| `guardrail policy-set --rule <name> --level <block\|warn>` | Configure guardrail rules |

---

## Example

```bash
$ guardrail audit-check --payload crm_action.json

  Payload:    crm_action.json
  Action:     query_crm(fields=["name","deal_value"])
  Agent:      sales-research-agent

  Checking rule: no_pii_in_payload .............. ✓
  Checking rule: no_external_writes ............. ✓
  Checking rule: max_api_calls_per_min ........... ✓
  Checking rule: token_budget_guard .............. ✓
  Checking rule: hallucination_score ............. ✓

  ✅  VERDICT: PASS — Safe to execute
  Audit log updated · hash: a3f8b2c1d4e5
```

---

## Active Policy Rules

| Rule | Default Level |
|---|---|
| `no_pii_in_payload` | BLOCK |
| `no_external_writes` | BLOCK |
| `hallucination_score` | BLOCK |
| `max_api_calls_per_min` | WARN |
| `token_budget_guard` | WARN |
| `require_human_approval` | Optional |

---

## Why This Matters

Most AI agent failures are silent — the agent runs, something goes wrong, and you find out after the damage is done. Guardrail puts a checkpoint before execution:

- **Clients** get confidence their agents won't leak data or make bad calls
- **Operators** get a full audit trail for every action taken
- **Teams** get deterministic policy enforcement, not AI hoping for the best

---

## Tech

- Pure HTML/JS — zero frameworks, single file
- Terminal-style UI with live audit log simulation
- Real-time KPI counters: checks run, passed, blocked, warned

---

## Honest limits

- **There is no `guardrail` command.** The repo is one static HTML page, `index.html`. The commands above describe the planned design.
- **Verdicts are scripted.** The payload, rule results and PASS/BLOCKED/WARN outcomes are fixed text, not computed from a policy.
- **No audit log exists.** The hashes shown (`a3f8b2c1d4e5`, `7f2a9d3c8b1e`) are hardcoded. Nothing is stored, hashed or chained.
- **The KPI counters** only count the scripted steps on screen and reset on reload.
- **No tests or CI**, because there is no logic outside the page.

## Planned (not built)

- A real CLI that checks a JSON payload against policy rules.
- A hash-chained audit file with a verifier that recomputes every hash. [airlock](https://github.com/rcortez056-spec/airlock) already does this for tool calls.

## Author

**Ramon Cortez** — AI Architect  
[linkedin.com/in/ramon-cortez-a227a2112](https://linkedin.com/in/ramon-cortez-a227a2112)  
San Diego, CA

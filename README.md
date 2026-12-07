# Agent Guardrail CLI

[![Live Demo](https://img.shields.io/badge/Live%20Demo-agent--guardrail--cli.vercel.app-00e5ff?style=for-the-badge&logo=vercel&logoColor=black)](https://agent-guardrail-cli.vercel.app) [![Built by Ramon Cortez](https://img.shields.io/badge/Built%20by-Ramon%20Cortez-00ff9d?style=for-the-badge)](https://linkedin.com/in/ramon-cortez-a227a2112)

A CLI tool that audits AI agent actions before they fire — issuing a **pass/fail security verdict** and building an **immutable audit trail** in real time.

Built for 10–50 employee companies who are deploying AI agents and need confidence that agents won't hallucinate, leak PII, or make destructive API calls.

**Live demo:** [agent-guardrail-cli.vercel.app](https://agent-guardrail-cli.vercel.app)

---

## What It Does

Before any agent action executes, run it through `guardrail audit-check`. It validates the payload against your active policy rules and returns a clear verdict:

```
✅  VERDICT: PASS — Safe to execute
🚫  VERDICT: BLOCKED — Destructive write operation
⚠️  VERDICT: WARN — Rate limit threshold approached
```

Every check is logged to a tamper-evident audit trail with a unique hash — no silent edits, no missing records.

---

## Core Commands

| Command | Purpose |
|---|---|
| `guardrail audit-check --payload <file.json>` | Pre-execution audit — validates action against policy rules |
| `guardrail log-inspect --last <n>` | Read the tamper-evident audit trail |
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

## Author

**Ramon Cortez** — AI Architect  
[linkedin.com/in/ramon-cortez-a227a2112](https://linkedin.com/in/ramon-cortez-a227a2112)  
San Diego, CA

# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A **Claude Code plugin**, not application code. There is no build, no tests, no runtime — the repo is a bundle of Markdown + JSON read by the Claude Code CLI. Changes are validated by installing the skill locally and invoking `/audit-deploy`.

Install locally for testing:
```bash
cp -r skills/audit-deploy ~/.claude/skills/audit-deploy
```

The plugin targets PHP/JS projects deploying to **Netsons shared hosting** (PHP 8.x, cPanel, constrained CPU/RAM/I/O). Checklists and user-facing text are in **Italian** — preserve language when editing. Internal comments may be English.

## Architecture

Two pieces, loosely coupled:

1. **Plugin manifest** ([.claude-plugin/plugin.json](.claude-plugin/plugin.json) + [marketplace.json](.claude-plugin/marketplace.json)) — identity + distribution metadata for the Claude Code marketplace.

2. **The actual logic** lives entirely in [skills/audit-deploy/SKILL.md](skills/audit-deploy/SKILL.md). It is an **orchestrator prompt** — Claude reads it as instructions and spawns sub-agents per the recipe inside. The skill has no imperative code; behavior is defined by the prose + checklist includes.

### The 3-phase pipeline (model-tiered for cost)

[SKILL.md](skills/audit-deploy/SKILL.md) hard-codes this sequence — do not change models casually, the tiering is deliberate:

| Phase | Model | Purpose |
|-------|-------|---------|
| 1. Pre-check | `haiku` | Single agent scans project, emits JSON feature flags (`has_login`, `has_db`, `has_email`, …). Downstream agents are skipped based on these flags. |
| 2. Audit | `sonnet` | **Up to 10 agents run in parallel**, each loading its checklist via `!cat "${CLAUDE_SKILL_DIR}/checklists/NN-*.md"`. Each returns findings as structured JSON (id, severity, file:line, problema, soluzione, categoria). |
| 3. Scoring | `haiku` | One agent assigns 0–100 confidence, drops findings < 60, deduplicates across agents, writes `AUDIT-REPORT.md` from [templates/report-template.md](skills/audit-deploy/templates/report-template.md). |

Opus is intentionally left free for the user's main work.

### Iterative fix loop

After the first report, the orchestrator auto-fixes findings (CRITICO → BASSO), tags each fix with `// AUDIT-FIX:`, and re-runs Phase 2+3. Cap: **10 iterations**. Business logic is off-limits — only security, perf, compliance, best-practices fixes. Architectural changes must be flagged `RICHIEDE INTERVENTO MANUALE`.

### Checklist layout

Each [checklists/NN-*.md](skills/audit-deploy/checklists/) is a self-contained specialist brief (backend-php, frontend-uiux, mobile-ux, database-sqli, cybersec-owasp, algoritmica, seo, gdpr-cookie, ingegnerizzazione, email-smtp). Numbered prefixes are referenced by `SKILL.md` — if you rename a file, update `SKILL.md` too. Adding a new agent = new `NN-*.md` + new `### Agente N` block in [SKILL.md](skills/audit-deploy/SKILL.md) + (usually) a new feature flag in the Phase 1 JSON and a skip-rule in Phase 2.

## Editing conventions

- When changing the finding JSON schema in Phase 2, update both `SKILL.md` and [templates/report-template.md](skills/audit-deploy/templates/report-template.md) — the template consumes those fields.
- When adding a new Phase-1 feature flag, also add the corresponding "skip this agent if flag=false" rule in Phase 2. Missing skip rules silently waste tokens.
- `${CLAUDE_SKILL_DIR}` is resolved by Claude Code at runtime — don't hardcode paths.
- Severity vocabulary is Italian (`CRITICO|ALTO|MEDIO|BASSO`) — do not translate, the report template matches on these strings.

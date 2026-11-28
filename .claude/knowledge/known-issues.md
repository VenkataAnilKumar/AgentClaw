# Known issues and decisions log (project memory)

This is the persistent memory for Claude sessions. Each session starts from a fresh
clone, so record findings and decisions here. When an item is fixed, move it to
"Resolved", with the commit or PR.

## Fix plan

The full review (2026-11-28) and the phased plan are in `docs/FIX_PLAN.md`. Its IDs
(P0.1, P1.3, …) are the canonical names for issues. Reference them in commits.
Top blockers:
- P0.1: `@gtm` doesn't resolve to `gtm-agent`.
- P0.2: the router is never called.
- P0.3: gates are never posted to Slack.
- P0.5: nothing creates bootstrap files.
- P0.7: the heartbeat keeps only the last company.
- P1.1: secrets are stored in plain text.
- P1.4: the REST memory API allows actor spoofing.

## Open issues (found 2026-11-28, first pass)

- [ ] **No tests or linter.** Only `tsc` type checking exists. The best first
      candidates for tests are `output-parser.ts`, the bootstrap parsers in
      `bootstrap/loader.ts`, `intent-router.ts`, the gate role checks and `cost-service.ts`.
- [ ] **`agents/*.md` and `skills/*.md` aren't loaded at runtime.** The runtime
      reads the bootstrap `AGENTS.md` and `SKILLS.md`. `loadSkillsFromDir()` is unused
      and expects `<dir>/<name>/SKILL.md`, but the repo has flat `skills/<name>.md`.
      Decide on one source of truth and wire it up.
- [ ] **Missing example `bootstrap/SKILLS.md.example`.** `loadSkills()` throws if
      `SKILLS.md` is missing.
- [ ] **Missing `agents/legal-agent.md`** (the README lists it, and `AGENTS.md.example`
      has `legal-agent` as inactive).
- [ ] **13 skills named in the README and AGENTS.md.example have no definition file:**
      dev (`spec`, `adr`, `sprint-plan`, `postmortem`, `tech-debt`), finance
      (`runway-check`, `investor-update`, `burn-scenario`, `spend-review`) and legal
      (`nda`, `contractor-agreement`, `saas-terms`, `privacy-policy`).
- [ ] **`agents/gtm-agent.md` has duplicate frontmatter keys** (`gate-types`,
      `memory-category`). The second, shorter `gate-types` list wins.
- [ ] **The root `pnpm dev` runs `node --watch server/src/index.ts`.** That probably
      fails on `.js`→`.ts` import resolution. Use `tsx` like `server/package.json` does.
- [ ] **Model IDs are dated** (`claude-sonnet-4-6`, `claude-opus-4-6`,
      `claude-haiku-4-5-20251001`, `gpt-4o`, `gemini-2.0-flash`). Check current IDs
      and pricing (the `claude-api` skill) before changing the defaults or `estimateCostUsd`.
- [ ] **The README advertises features with no code:** CLI `status` and
      `memory list`, and the Stripe, Linear, GitHub and HubSpot integrations.
- [ ] **Gate roles don't match the README.** `assertCanResolveGate` lets an admin
      approve `hire` and `legal` gates, but the README says owner only. Decide
      which is intended, then fix the code or the docs.
- [ ] **The rate limiter is in-memory**, so it is lost on restart and is per process.

## Decisions

- 2026-11-28: Added `CLAUDE.md`, the `.claude/knowledge/` files, the
  `add-agentclaw-agent-or-skill` skill and a SessionStart hook (`pnpm install`).
  `.gitignore` now ignores only `.claude/settings.local.json`, not all of `.claude/`.

- 2026-11-28: Added **Phase M (modernization)** to `docs/FIX_PLAN.md`. The direction
  is to reposition AgentClaw as the open-source governance and memory layer for AI
  agents in Slack, and to rebuild the core on a tool-calling agent loop (M.1), built-in
  tools instead of text markers (M.2), approvals enforced on tools with pause and
  resume (M.3), an MCP client (M.4), the Agent Skills `SKILL.md` format (M.5), and
  current models with prompt caching (M.6). Phase M starts after Phases 0–1. New
  skills should be written in the SKILL.md format (after M.5), not as flat files.

## Resolved

(none yet)

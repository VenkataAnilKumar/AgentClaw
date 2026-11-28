# AgentClaw: Review Findings and Fix Plan

*Review date: 2026-11-28. Scope: every package, the server, the CLI, agent and skill
definitions, bootstrap examples and docs. Method: I read the code and ran type checks.
Nothing was run end to end, because that needs Postgres, a Slack app and an LLM key.*

## Summary

The codebase is well organised and type-checks cleanly. However, **the main product
flow does not work end to end yet**:

- The usage shown in the README fails. `/claw @gtm …` looks up an agent named `gtm`,
  which doesn't exist.
- The intent router is never called.
- Approval gates are saved to the database but never posted to Slack, so nobody can
  approve them.
- No code path creates the company bootstrap files, and every run needs them.

On top of that, there are security gaps: secrets are stored in plain text, the API
lets callers impersonate users, and skill installs have no permission check.

The plan has 7 phases. **Phases 0 and 1 make the product work and safe to run.**
Phases 2–6 harden it, fill in content and add tests.

Severity: 🔴 blocker or security · 🟠 incorrect behaviour · 🟡 quality or polish

---

## Decisions needed from the maintainer

| # | Question | Recommendation |
|---|---|---|
| D1 | Can an **admin** approve `hire` and `legal` gates? The code says yes; the README says owner only. | Owner only, as the README says: these are the highest-risk actions. |
| D2 | Where is the **source of truth** for agents and skills: `agents/*.md` + `skills/*.md`, or each company's `AGENTS.md` + `SKILLS.md`? | Repo files are the defaults. A company's `AGENTS.md` can override or disable them. |
| D3 | Where do bootstrap files live: the filesystem (`~/.agentclaw/<id>`) or the `bootstrap_files` table? | The database for multi-workspace hosting; the filesystem for local development. Seed the database at OAuth install. |
| D4 | What happens after a gate is **approved**? Today nothing does. | Phase 0: record the decision and notify the channel. Later: resume the gated action. |
| D5 | Test framework. | Vitest. It works with ESM and TypeScript without configuration. |

---

## Phase 0: make the core flow work (🔴 blockers)

| ID | Issue | Where | Fix |
|---|---|---|---|
| P0.1 | `/claw @gtm /cold-email …` fails with "Unknown agent: gtm". The parser uses the token as-is, but registry keys are `gtm-agent`. | `slack/handlers/slash-command.ts` `parseSlashText`, `agent-runner.ts` | Resolve aliases (`gtm` → `gtm-agent`, case-insensitive). On an unknown agent, reply with the list of valid agents instead of a generic error. |
| P0.2 | Automatic routing is advertised but **`routeIntent` is never called**. `/claw draft a cold email` treats `draft` as the agent name. | `runtime/router/intent-router.ts`, slash handler | If the first token isn't an agent, call `routeIntent` with `ROUTER_MODEL`. On `clarify`, ask the user to pick an agent. |
| P0.3 | **Gates are never shown in Slack.** `formatGateBlock` is never called, and `runAgent` doesn't return gate IDs. | `agent-runner.ts`, `slack/formatters/agent-response.ts`, slash handler | Return `gateIds` in `AgentRunResult` and post a gate block for each gate. After approval, update the message and say who approved it. |
| P0.4 | Gates can be resolved more than once. `resolveGate` doesn't check `status = 'pending'`. | `runtime/gates/gate-manager.ts` | Use a conditional update (`WHERE status='pending'`) and fail if no row changed. |
| P0.5 | **No code creates bootstrap files.** The filesystem source reads `~/.agentclaw/<companyUUID>/`, nothing writes there, and nothing inserts into `bootstrap_files`. `agentclaw init` only installs integrations, although the README says it scaffolds files. | `bootstrap/loader.ts`, `cli/commands/init.ts`, `server/routes/oauth.ts` | Per D3: seed `bootstrap_files` from templates at OAuth install. Make `agentclaw init` scaffold the files locally. Use the company slug for the filesystem path. |
| P0.6 | Every run needs `SKILLS.md`, but there is no `bootstrap/SKILLS.md.example`. | `bootstrap/` | Add the example. Per D2, generate the manifest from `skills/*.md`. |
| P0.7 | **The heartbeat only runs for the last company.** `HeartbeatScheduler.start()` calls `stopAll()`, and the server calls `start()` once per company. | `runtime/heartbeat/scheduler.ts` | Stop only that company's tasks, keyed by `companyId`. |
| P0.8 | Heartbeat posts use `slack.client`, which has no token in a multi-workspace `authorize` setup, so posting fails. | `server/src/index.ts` | Look up the company's `slackInstallations.botToken` and use a `WebClient` with it. |
| P0.9 | **The fallback chain doesn't fall back when a provider key is missing.** The adapter constructor throws a plain error, which counts as non-retryable, so `runWithFallback` gives up. An unknown or removed model ID (404) is also non-retryable. | `llm/runner.ts`, `llm/providers/*` | Treat configuration errors, auth errors and 404s as "skip to the next provider". Validate keys lazily. |
| P0.10 | **Every slash command makes a second, separate LLM call.** `streamAgent` runs its own call with a minimal prompt, so cost doubles, the extra cost isn't recorded or budgeted, and the streamed draft differs from the real answer. | `server/src/index.ts` `streamAgent`, slash handler | Remove it. Later, stream the real run through `adapter.stream()` inside `runAgent` (P2.6). |
| P0.11 | `resolveCompanyIdByTeamId` falls back to the raw Slack team ID. Every query then hits a uuid column with a non-UUID value and errors. | `server/routes/oauth.ts` | Return `null` and reply "AgentClaw isn't installed in this workspace". |
| P0.12 | Errors in team commands (`assertPermission` throws) aren't caught, so the user gets no reply. | slash handler `handleTeamCommand` | Wrap them and reply with an ephemeral error. |
| P0.13 | The root `pnpm dev` runs `node --watch server/src/index.ts`, which probably can't resolve the TypeScript imports. | root `package.json` | Use `pnpm --filter @agentclaw/server dev` (tsx). |

**Exit criteria:** with Postgres, a Slack test workspace and one LLM key, all of these
work: install → `/claw @gtm /cold-email x` → artifact posted → gate posted → approved by
an allowed role → heartbeat posts for two companies.

---

## Phase 1: security (🔴)

| ID | Issue | Where | Fix |
|---|---|---|---|
| P1.1 | **Integration secrets are stored in plain text** in `company_secrets.encrypted_value`, while the install modal says "Stored encrypted". `SECRET_ENCRYPTION_KEY` is unused. | `runtime/skills/registry-service.ts` | AES-256-GCM using `SECRET_ENCRYPTION_KEY` (random IV per value, versioned format), plus a one-off migration script to encrypt existing rows. Refuse to start without the key. |
| P1.2 | Slack **bot tokens are stored in plain text** in `slack_installations`. | `server/routes/oauth.ts`, `authorize` | Encrypt them the same way. |
| P1.3 | **REST auth fails open.** With `AGENTCLAW_API_KEY` unset, every `/api/*` route is public. The key comparison isn't constant-time. | `server/src/index.ts` `requireApiKey` | Require the key unless `NODE_ENV=development`. Use `crypto.timingSafeEqual`. |
| P1.4 | **Impersonation through the REST memory API.** `actorSlackUserId` comes from the request body, so any key holder can act as an owner. `POST /api/costs/budget` has no role check at all. | `server/routes/memory.ts`, `costs.ts` | Treat the API key as a service identity (`actor='api'`) and stop trusting body actor IDs. Add scoped keys later. |
| P1.5 | **Skill install and uninstall have no permission check.** The `install:skills` permission is defined but unused in the modal, the Home Tab remove button and `/claw install`. | `slack/handlers/install-modal.ts`, `home-tab.ts`, slash handler | Call `assertPermission(…, 'install:skills')`. |
| P1.6 | Two separate role systems: `ROLE_PERMISSIONS` in `member-service.ts` and the hard-coded `assertCanResolveGate`. They disagree (admins have no `approve:legal`, yet the gate code allows it). | `team/member-service.ts`, `gates/gate-manager.ts` | Have gate resolution use `ROLE_PERMISSIONS` (`approve:<type>`), and apply D1. |
| P1.7 | **Gates depend on the model choosing to raise them.** An offer letter or NDA with no `HUMAN_GATE` block goes out with no approval, which contradicts "Agents never take critical actions autonomously". | `agent-runner.ts` | Let skills declare `required-gate: hire\|legal`. The runner creates that gate even when the model didn't, and holds back the artifact until approval. |
| P1.8 | Async Express handlers in `/api/skills*` and `/oauth/*` have no try/catch. In Express 4 a rejected promise hangs the request and causes an unhandled rejection. | `server/src/index.ts`, `routes/oauth.ts` | Add an `asyncHandler` wrapper and a central error middleware that returns JSON 500 without the stack trace. Stop returning `String(error)` to clients. |
| P1.9 | Prompt injection: team memory, live integration data and run history go into the **system** prompt verbatim, and agents write memory based on user input. | `llm/prompt-builder.ts` | Move untrusted data into clearly delimited user-turn sections with an instruction to treat it as data. Cap value sizes. |

---

## Phase 2: correctness and data integrity (🟠)

| ID | Issue | Fix |
|---|---|---|
| P2.1 | Concurrent runs can claim each other's artifacts. Artifacts are inserted with `runId=null` and then backfilled by matching agent and skill. | Insert the `skill_runs` row first, then insert the artifacts with its `runId`, all in one `db.transaction`. |
| P2.2 | Saving a run's results isn't atomic. Memory, gates, artifacts and run rows are written separately. | Wrap them in a transaction. Keep the activity-feed writes after the commit. |
| P2.3 | **The cost table is outdated.** Unknown models cost $0, so budgets are silently bypassed, and the Haiku entry is likely wrong. Pricing exists for only 7 models. | Refresh prices using the `claude-api` skill. Log a warning for unpriced models and optionally block them when a budget is set. Move pricing into a config file. |
| P2.4 | `checkBudget` loads every run of the month into memory. | Use a `SUM(cost_usd)` query, with an index on `(company_id, created_at)`. |
| P2.5 | The budget alert posts to the channel *name* `#founders`, which fails if the bot isn't in that channel. | Use a configured channel ID from COMPANY.md or TEAM.md, falling back to a DM to the owners. |
| P2.6 | No real streaming. | Stream the real run through `adapter.stream()` and update Slack about once a second, using the existing `streamToSlack`. |
| P2.7 | The Anthropic adapter fixes `max_tokens` at 4096 and doesn't use prompt caching, even though the large layered system prompt is cacheable. | Make `max_tokens` configurable per skill. Add `cache_control` on the stable layers (identity, company, OKR, team). |
| P2.8 | The heartbeat sends an empty `userMessage`, and has no lock against overlapping runs or multiple instances. | Use a default task message per entry. Add a per-entry in-flight guard, plus a Postgres advisory lock for multi-instance setups. |
| P2.9 | The Home Tab shows hard-coded placeholders ("Memory panel wiring in progress", 3 fixed agents). | Build the summary from the registry, recent `skill_runs` and pending `human_gates`. |
| P2.10 | `/health` always reports `db: 'ok'` and lists only 3 providers. | Run a real `select 1` with a timeout. Report every configured provider. |
| P2.11 | `pnpm db:migrate` runs `drizzle-kit generate` before migrating, which can create migrations during a deploy. | Split `generate` (developers) from `migrate` (deploys). |
| P2.12 | OAuth only creates default channels for 4 agents (no legal, ops, CS or founder channels). | Derive the channel list from the agent registry. |
| P2.13 | The rate limiter lives in memory, so it resets on restart and is per process. | Fine for one instance. Document that, or move it to a Postgres or Redis backend before scaling out. |

---

## Phase 3: agent and skill content (🟠)

| ID | Task |
|---|---|
| P3.1 | Per D2, wire up loading of `agents/*.md` and `skills/*.md`. Either change `loadSkillsFromDir` to read flat files, or move each skill to `skills/<name>/SKILL.md`. Merge with company overrides. |
| P3.2 | Fix the duplicate frontmatter keys in `agents/gtm-agent.md`. Add a validation script that fails on duplicate keys or missing fields. |
| P3.3 | Add `agents/legal-agent.md`. |
| P3.4 | Add the 13 missing skills. Dev: `spec`, `adr`, `sprint-plan`, `postmortem`, `tech-debt`. Finance: `runway-check`, `investor-update`, `burn-scenario`, `spend-review`. Legal: `nda`, `contractor-agreement`, `saas-terms`, `privacy-policy`. Use the `add-agentclaw-agent-or-skill` project skill. Legal and hiring documents declare `required-gate` (P1.7). |
| P3.5 | `bootstrap/AGENTS.md.example` is missing the customer-success, operations and founder agents. Add them, or generate the file (D2). |
| P3.6 | Update `HELP_TEXT` and the README so they list only agents and skills that exist. Generate the help text from the registry. |

---

## Phase 4: tests and CI (🟡, but start alongside Phase 0)

| ID | Task |
|---|---|
| P4.1 | Add Vitest at the root, with `pnpm test` and per-package `test` scripts. |
| P4.2 | Unit tests for pure logic: `parseSlashText` and alias resolution, `output-parser` (each block type, malformed JSON, cross-category memory rejection), the bootstrap parsers (AGENTS, SKILLS, HEARTBEAT, OKR, RUNWAY), `parseRouteResponse`, the gate and role permission matrix, `estimateCostUsd`, fallback retry classification, the rate limiter, and the heartbeat scheduler (multiple companies, P0.7). |
| P4.3 | Integration tests against real Postgres (CI service container) for `runAgent` with a fake LLM adapter: artifacts, memory, gates, cost and transactions. |
| P4.4 | GitHub Actions: install, typecheck, test, plus the agent and skill frontmatter validation from P3.2. |
| P4.5 | Add ESLint (typescript-eslint) with `no-floating-promises`, which would catch several of the bugs above. |

Write the tests for each Phase 0 or 1 fix alongside the fix (regression tests).

---

## Phase 5: docs and model refresh (🟡)

| ID | Task |
|---|---|
| P5.1 | Refresh the default model IDs and fallbacks (README, `.env.example`, `agents/*.md`, `AGENTS.md.example`, `DEFAULT_MODEL`, router default) using the `claude-api` skill. |
| P5.2 | README accuracy: what `agentclaw init` really does, the HEARTBEAT syntax (bullets), gate roles (D1), and supported integrations (only Brex, Calendly, Notion and Slack ops have code; Stripe, Linear, GitHub and HubSpot don't). Either build or remove the CLI commands `status` and `memory list`. |
| P5.3 | Update `docs/ARCHITECTURE.md` to show the real flow, including routing, gates and the bootstrap source. |
| P5.4 | Add a "Local development" guide: docker Postgres, a Slack app manifest (`manifest.yml`), and Socket Mode versus HTTP. The `SLACK_APP_TOKEN` and Socket Mode mentioned in the README aren't wired; the server uses `ExpressReceiver`. |

---

## Phase 6: features advertised but not built (later)

- Integrations for Stripe, Linear, GitHub and HubSpot. Today only Brex, Calendly,
  Notion and Slack ops exist.
- CLI commands `status` and `memory list`.
- Resuming the gated action after approval (D4).
- Socket Mode for local development.
- Scoped API keys, and a web dashboard for the REST API.

---

## Suggested order and effort

| Step | Contents | Rough effort |
|---|---|---|
| 1 | P4.1 (Vitest) + P0.1, P0.2, P0.12, P0.13, each with tests | 0.5–1 day |
| 2 | P0.3, P0.4, P1.6 + D1 (gates, end to end) | 1 day |
| 3 | P0.5, P0.6, P3.1, P3.5 + D2/D3 (bootstrap and registry) | 1–2 days |
| 4 | P0.7–P0.11 (heartbeat, fallback, streaming, company lookup) | 1 day |
| 5 | Phase 1 security (P1.1–P1.9) | 2 days |
| 6 | Phase 2 correctness | 2 days |
| 7 | P3.2–P3.6 content (Legal agent + 13 skills) | 1–2 days |
| 8 | P4.3–P4.5 CI and lint, Phase 5 docs | 1 day |

Each step is one PR. Update `.claude/knowledge/known-issues.md` as items close.

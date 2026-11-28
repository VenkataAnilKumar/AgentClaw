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

**Phases 0 and 1 make the product work and safe to run.** **Phase M (modernization)**
then rebuilds the agent core on current practice: tool calling, MCP, the Agent Skills
format and enforced approvals. That repositions AgentClaw as *the open-source
governance and memory layer for a startup's AI agents in Slack*. Phases 2–6 harden it,
fill in content and add tests. Items that Phase M replaces are marked ⤴ M.x.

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
| D6 | Can models **without tool calling** (some Ollama or small models) still be used? | Not as the primary model. Allow them only as a degraded fallback, for text-only runs without write actions. |
| D7 | **MCP write tools** that have no gate configured. | Deny them by default. An owner either maps each one to a gate type or explicitly marks it safe. |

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
| P0.10 | **Every slash command makes a second, separate LLM call.** `streamAgent` runs its own call with a minimal prompt, so cost doubles, the extra cost isn't recorded or budgeted, and the streamed draft differs from the real answer. | `server/src/index.ts` `streamAgent`, slash handler | Remove it now. Real streaming comes with the agent loop (⤴ M.7). |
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
| P1.7 | **Gates depend on the model choosing to raise them.** An offer letter or NDA with no `HUMAN_GATE` block goes out with no approval, which contradicts "Agents never take critical actions autonomously". | `agent-runner.ts` | Short term: let skills declare `required-gate: hire\|legal`. The runner creates that gate even when the model didn't, and holds back the artifact until approval. Long term: ⤴ M.3, where gates are enforced around tool calls. |
| P1.8 | Async Express handlers in `/api/skills*` and `/oauth/*` have no try/catch. In Express 4 a rejected promise hangs the request and causes an unhandled rejection. | `server/src/index.ts`, `routes/oauth.ts` | Add an `asyncHandler` wrapper and a central error middleware that returns JSON 500 without the stack trace. Stop returning `String(error)` to clients. |
| P1.9 | Prompt injection: team memory, live integration data and run history go into the **system** prompt verbatim, and agents write memory based on user input. | `llm/prompt-builder.ts` | Move untrusted data into clearly delimited user-turn sections with an instruction to treat it as data. Cap value sizes. |

---

## Phase M: modernization (after Phases 0–1)

**Why:** drafting documents in Slack is now a commodity. Built-in assistants, skill
plugins and MCP connectors already do it. AgentClaw's lasting value is **governance
(approvals, audit, budgets), structured shared memory, self-hosting and model
choice**. Today the agent core is a single prompt in and text out, with markers
parsed by regex. Phase M rebuilds it on tool calling, so that governance is
*enforced by the system* rather than requested from the model.

**Target architecture**

```
Slack ─▶ router ─▶ agent loop ──▶ model (tool calling, streaming, cached prompt)
                     │   ▲
                     ▼   │ tool results
               tool dispatcher ──▶ built-in tools (artifact, memory, OKR, runway)
                     │          ──▶ MCP servers (Stripe, Linear, GitHub, HubSpot, …)
                     │          ──▶ skills (Agent Skills SKILL.md, loaded on demand)
                     ▼
               gate policy ──(needs approval)──▶ pause run ▶ Slack gate ▶ resume or reject
                     │
                     ▼
               run trace, audit log, budget meter (Postgres)
```

| ID | Work item | Details | Replaces |
|---|---|---|---|
| M.1 | **Agent loop with tool calling** | Extend `LLMAdapter` with `runTools(system, messages, tools)`, which returns text and/or tool calls in one normalised shape for Anthropic, OpenAI, Azure, Groq, Google, Mistral, Bedrock and Ollama. Add a capability registry per model (tools, caching, context window, pricing). The runner loops until the model stops calling tools. It enforces a maximum number of steps, a per-run token and cost cap, and a timeout. The fallback chain only includes models with tool support (D6). | Single-shot `runWithFallback` |
| M.2 | **Built-in tools instead of text markers** | `create_artifact`, `remember` (the category scope is enforced in the handler), `recall`, `request_approval`, `update_okr`, `update_runway`, `search_artifacts`. Each tool's input is validated against a schema (zod). The run is saved in one transaction (P2.1, P2.2). Keep `output-parser.ts` as a fallback for text-only models for one release, then remove it. | `ARTIFACT_START` and the other markers, P2.1, P2.2 |
| M.3 | **Approvals enforced on tools, with pause and resume** | Each tool declares a gate policy, for example `send_contract` → legal, `send_offer` → hire, spend over a threshold → spend. When a gated tool is called, the dispatcher **doesn't run it**. It saves the run state (messages plus the pending call) to a new `agent_run_states` table, posts the gate, and ends the turn. On approval by an allowed role, it runs the tool and continues the loop. On rejection, it returns the rejection to the model. Gates are posted to the thread with live status. | P1.7, D4 |
| M.4 | **MCP client** | Use the official `@modelcontextprotocol/sdk`. Each company configures its MCP servers in a new `company_mcp_servers` table, with credentials encrypted (needs P1.1). A per-agent allowlist (`- Tools:` in AGENTS.md) controls which agents see which tools. Read tools are allowed. Write tools need a gate mapping or are denied (D7). Keep Brex, Calendly and Notion as built-in tools until each has an MCP equivalent, then remove them. Add `agentclaw mcp add/list/test` to the CLI and an MCP section to the Home Tab. | Phase 6 integrations, `resolveLiveData` |
| M.5 | **Agent Skills format** | Move to `skills/<name>/SKILL.md` folders with `name` and `description` frontmatter, plus optional `references/` and `scripts/`. Add AgentClaw fields (`agents`, `args`, `required-gate`) under an `agentclaw:` key. Use progressive disclosure: only skill names and descriptions go into the prompt, and a `load_skill` tool fetches the full body. Wire up `loadSkillsFromDir`, with company `SKILLS.md` overrides (D2). Include a migration script for the 24 existing skills. | P3.1 |
| M.6 | **Model, pricing and caching refresh** | Use current model IDs (check with the `claude-api` skill). Move pricing into the capability registry, warn on unpriced models, and block them when a budget is set. Add prompt caching on the stable layers (agent identity, company, OKR, team, skills list). Make `max_tokens` configurable per skill. | P2.3, P2.7, P5.1 |
| M.7 | **Streaming and progress in Slack** | Stream text deltas from the loop into the Slack message about once a second, and show tool progress ("🔎 Reading runway…", "⏸ Waiting for approval"). | P0.10 (part 2), P2.6 |
| M.8 | **Run trace and observability** | Add a new `agent_run_steps` table: each model call and tool call, with inputs (secrets redacted), outputs, tokens, cost and latency. Show it in `GET /api/runs/:id`, in a "View trace" button in Slack and on the Home Tab. This underpins the audit pitch. | — |
| M.9 | **Evals** | A golden-set harness (`evals/`) of prompt, expected tools and expected gates per skill. In CI it runs against a scripted fake model. Real models run on demand. It checks, for example, that `/offer-letter` always triggers a `hire` gate, that memory stays in its category, and that unknown MCP write tools are denied. | — |
| M.10 | **Positioning and docs** | Rewrite the README around "governance and memory layer for your AI agents in Slack". Explain how AgentClaw relates to built-in assistants, and document the MCP setup, tool gate policies and the skill format. Update `docs/ARCHITECTURE.md` with the diagram above. | P5.2, P5.3 |

**New database tables:** `agent_run_states`, `agent_run_steps` and
`company_mcp_servers`, in migrations `0008_modernization_*`.

**Dependencies:**
- M.1 → M.2 → M.3.
- M.4 needs M.1 and P1.1.
- M.5 is independent and should land before the P3.4 content work.
- M.6 can start any time.
- M.7 and M.8 need M.1.
- M.9 grows with each item.

**Risks:**
- Tool-calling quality differs between providers. M.9 evals help catch this, and D6
  limits the impact.
- Long pauses for approval mean runs must be resumable after a server restart, which
  is why run state is saved in Postgres.
- Untrusted MCP servers. Mitigations: per-company allowlists, deny-by-default for
  write tools, output size caps, and treating tool output as data (P1.9).

**Exit criteria:**
- `/claw @legal /nda acme` drafts the NDA. Calling `send_contract` pauses the run,
  and only an owner can approve it.
- After approval, the run resumes and posts the result.
- A Linear MCP server, once configured, works for `@dev` without any custom
  integration code.
- Every step is visible in the run trace.

---

## Phase 2: correctness and data integrity (🟠)

| ID | Issue | Fix |
|---|---|---|
| P2.1 | Concurrent runs can claim each other's artifacts. Artifacts are inserted with `runId=null` and then backfilled by matching agent and skill. | Insert the `skill_runs` row first, then insert the artifacts with its `runId`, all in one `db.transaction`. Fold this into M.2, where the `create_artifact` tool knows its run ID. |
| P2.2 | Saving a run's results isn't atomic. Memory, gates, artifacts and run rows are written separately. | Wrap them in a transaction. Keep the activity-feed writes after the commit. Fold this into M.2. |
| P2.3 | ⤴ M.6. **The cost table is outdated.** Unknown models cost $0, so budgets are silently bypassed, and the Haiku entry is likely wrong. Pricing exists for only 7 models. | Refresh prices using the `claude-api` skill. Log a warning for unpriced models and optionally block them when a budget is set. Move pricing into a config file. |
| P2.4 | `checkBudget` loads every run of the month into memory. | Use a `SUM(cost_usd)` query, with an index on `(company_id, created_at)`. |
| P2.5 | The budget alert posts to the channel *name* `#founders`, which fails if the bot isn't in that channel. | Use a configured channel ID from COMPANY.md or TEAM.md, falling back to a DM to the owners. |
| P2.6 | ⤴ M.7. No real streaming. | Stream the real run through `adapter.stream()` and update Slack about once a second, using the existing `streamToSlack`. |
| P2.7 | ⤴ M.6. The Anthropic adapter fixes `max_tokens` at 4096 and doesn't use prompt caching, even though the large layered system prompt is cacheable. | Make `max_tokens` configurable per skill. Add `cache_control` on the stable layers (identity, company, OKR, team). |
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
| P3.1 | ⤴ M.5. Per D2, wire up loading of `agents/*.md` and `skills/*.md`, using the `skills/<name>/SKILL.md` layout (Agent Skills format). Merge with company overrides. |
| P3.2 | Fix the duplicate frontmatter keys in `agents/gtm-agent.md`. Add a validation script that fails on duplicate keys or missing fields. |
| P3.3 | Add `agents/legal-agent.md`. |
| P3.4 | Do this **after M.5**, so the skills are written once, in the new format. Add the 13 missing skills. Dev: `spec`, `adr`, `sprint-plan`, `postmortem`, `tech-debt`. Finance: `runway-check`, `investor-update`, `burn-scenario`, `spend-review`. Legal: `nda`, `contractor-agreement`, `saas-terms`, `privacy-policy`. Use the `add-agentclaw-agent-or-skill` project skill. Legal and hiring documents declare `required-gate` (P1.7). |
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
| P5.1 | ⤴ M.6. Refresh the default model IDs and fallbacks (README, `.env.example`, `agents/*.md`, `AGENTS.md.example`, `DEFAULT_MODEL`, router default) using the `claude-api` skill. |
| P5.2 | README accuracy: what `agentclaw init` really does, the HEARTBEAT syntax (bullets), gate roles (D1), and supported integrations (only Brex, Calendly, Notion and Slack ops have code; Stripe, Linear, GitHub and HubSpot don't). Either build or remove the CLI commands `status` and `memory list`. |
| P5.3 | Update `docs/ARCHITECTURE.md` to show the real flow, including routing, gates and the bootstrap source. |
| P5.4 | Add a "Local development" guide: docker Postgres, a Slack app manifest (`manifest.yml`), and Socket Mode versus HTTP. The `SLACK_APP_TOKEN` and Socket Mode mentioned in the README aren't wired; the server uses `ExpressReceiver`. |

---

## Phase 6: features advertised but not built (later)

- ~~Integrations for Stripe, Linear, GitHub and HubSpot~~ ⤴ M.4: use their MCP
  servers instead of writing custom integrations.
- CLI commands `status` and `memory list`.
- ~~Resuming the gated action after approval (D4)~~ ⤴ M.3.
- Socket Mode for local development.
- Scoped API keys, and a web dashboard for the REST API.

---

## Suggested order and effort

| Step | Contents | Rough effort |
|---|---|---|
| 1 | P4.1 (Vitest) + P0.1, P0.2, P0.12, P0.13, each with tests | 0.5–1 day |
| 2 | P0.3, P0.4, P1.6 + D1 (gates, end to end) | 1 day |
| 3 | P0.5, P0.6, P3.5 + D2/D3 (bootstrap and registry) | 1–2 days |
| 4 | P0.7–P0.11 (heartbeat, fallback, remove the double call, company lookup) | 1 day |
| 5 | Phase 1 security (P1.1–P1.9) + P4.4 CI | 2 days |
| 6 | M.5 Agent Skills format + M.6 models, pricing and caching | 1–2 days |
| 7 | M.1 agent loop + M.2 built-in tools (includes P2.1, P2.2) + M.9 eval harness | 3–4 days |
| 8 | M.3 enforced gates with pause and resume | 2 days |
| 9 | M.4 MCP client (CLI, Home Tab, policies) | 2–3 days |
| 10 | M.7 streaming + M.8 run trace | 1–2 days |
| 11 | Remaining Phase 2 correctness work | 1–2 days |
| 12 | P3.2–P3.6 content (Legal agent + 13 skills in SKILL.md format, using tools) | 1–2 days |
| 13 | P4.5 lint + M.10 / Phase 5 docs and positioning | 1 day |

Total: about 4 weeks for one developer. Steps 1–5 are the "works and safe" milestone,
and steps 6–10 the "modern agent platform" milestone.

Each step is one PR. Update `.claude/knowledge/known-issues.md` as items close.

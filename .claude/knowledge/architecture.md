# Architecture knowledge (verified against the code, 2026-11-28)

## Request lifecycle
1. `packages/slack/src/handlers/slash-command.ts` runs `parseSlashText()` and gets
   `{ agentName, skillName, userMessage }`. `team …`, `install …` and `help` are
   handled separately.
2. If no `@agent` is given, `runtime/src/router/intent-router.ts` (`routeIntent`)
   asks a cheap model (`ROUTER_MODEL`) to pick an agent from each agent's skills
   and route keywords.
3. `runtime/src/agent-runner.ts` (`runAgent`) does the following:
   - `loadBootstrap(source)` loads COMPANY, TEAM, OKR, RUNWAY, AGENTS, SKILLS and HEARTBEAT.
   - `resolveSkill()` picks the skill from `bootstrap.skills`.
   - It loads team memory, agent memory and the last 5 `skill_run_context` rows.
   - `buildPrompt()` (`llm/prompt-builder.ts`) builds a layered system prompt.
   - `runWithFallback()` (`packages/llm`) tries the model, then each fallback.
   - `parseModelOutput()` (`llm/output-parser.ts`) extracts structured blocks.
   - It persists artifacts, memory, gates, `skill_runs` (tokens, `cost_usd`) and the activity feed.
4. The Slack formatter (`slack/src/formatters/agent-response.ts`) renders Block Kit.

## Where agent and skill config comes from at runtime
- `BootstrapSource` (`runtime/src/bootstrap/loader.ts`) has two implementations:
  - `FileSystemBootstrapSource({ companySlug })` reads Markdown files from disk.
  - `DatabaseBootstrapSource(companyId)` reads the `bootstrap_files` table.
  - `BOOTSTRAP_SOURCE=filesystem|database` selects one (default: filesystem).
- **The runtime registry comes from the bootstrap `AGENTS.md` and `SKILLS.md` files,
  not from `agents/*.md` or `skills/*.md`.**
- `AGENTS.md` format: one `## <agent-name>` section per agent, with bullets
  `- Channel:`, `- Model:`, `- Fallback:` (CSV), `- Skills:` (CSV),
  `- Memory category:`, `- Route when:` (CSV), `- Gates:` (only the words
  strategy|spend|hire|legal are recognised), and `- Status: inactive` to disable.
- `SKILLS.md` format: one `## <skill-name>` section per skill, with bullets
  `- Description:`, `- Args:` and `- Agents:` (CSV).
- `HEARTBEAT.md` format: one `## <title>` section per schedule, with bullets
  `- agent:`, `- skill:`, `- schedule: "<cron>"`, `- channel:`. (The README shows
  this without the leading `- `; the example file and parser use bullets.)
- `runtime/src/skills/loader.ts` `loadSkillsFromDir()` expects
  `<dir>/<skill>/SKILL.md` with `name` and `description` frontmatter. **Nothing
  calls it yet.**

## Model output protocol (parsed by output-parser.ts)
| Block | Delimiters | Body |
|---|---|---|
| Artifact | `ARTIFACT_START` … `ARTIFACT_END` | JSON `{title,type,content,format}` or raw Markdown |
| Memory | `MEMORY_UPDATE` … `END_MEMORY_UPDATE` | JSON object, or `key: value` lines; keys must start with `<memoryCategory>.` |
| Gate | `HUMAN_GATE` … `END_HUMAN_GATE` | JSON `{type,title,description}`; anything else defaults to a `strategy` gate |
| OKR | `OKR_UPDATE` … `END_OKR_UPDATE` | JSON (`keyResultId` or `key_result_id`, …) |
| Runway | `RUNWAY_UPDATE` … `END_RUNWAY_UPDATE` | JSON |

## Gates and roles
Gate types are `strategy`, `spend`, `hire` and `legal`. Approval roles are enforced in
`runtime/src/gates/gate-manager.ts` (`assertCanResolveGate`):
- strategy: owner, admin or member
- spend, hire and legal: owner or admin. The README claims hire and legal are
  owner only; see known-issues.

## Budgets and limits
- `runtime/src/costs/cost-service.ts`: founders are alerted at 80% of the monthly
  budget, and non-heartbeat runs are blocked at 100%.
- `server/src/middleware/rate-limit.ts`: in-memory per-company buckets for slash
  commands, installs and concurrent runs. They are lost on restart and are not
  shared across server instances.

## Database (packages/db)
Main tables: `companies`, `company_members`, `team_memory`, `agent_memory`,
`skill_runs`, `skill_run_context`, `artifacts`, `human_gates`, `heartbeat_runs`,
`company_secrets` and `bootstrap_files`. Phase 4 added Slack installations, OAuth
state, a memory audit log, the activity feed and company budgets. The schema is in
`packages/db/src/schema/index.ts`.

## Server (server/src/index.ts)
Express on `PORT` (default 3000), with Bolt mounted. Routes: `/health`, OAuth,
`/memory`, `/activity` and `/costs`. Heartbeat runs for the companies listed in
`HEARTBEAT_COMPANY_IDS`.

## Environment variables
`.env.example` is the reference list. A minimal run needs `SLACK_BOT_TOKEN`,
`SLACK_SIGNING_SECRET`, `SLACK_APP_TOKEN` (Socket Mode), `DATABASE_URL`,
`SECRET_ENCRYPTION_KEY`, and one provider key (or a local Ollama).

# AgentClaw — Instructions for Claude

AgentClaw is an open-source TypeScript framework of AI agents that live in Slack.
Founders call agents with `/claw @<agent> /<skill> <args>`; agents share company
memory in Postgres and request human approval ("gates") before critical actions.

Detailed knowledge lives in two files that are loaded with this one:

@.claude/knowledge/architecture.md
@.claude/knowledge/known-issues.md

## Commands

```bash
pnpm install                         # install (the SessionStart hook does this)
pnpm -r typecheck                    # type-check every workspace package (main verification step)
pnpm --filter @agentclaw/<pkg> typecheck
pnpm --filter @agentclaw/server dev  # run the server with tsx (needs Postgres + Slack + an LLM key)
pnpm db:migrate                      # drizzle generate + migrate (needs DATABASE_URL)
docker-compose up -d postgres        # local Postgres 16
```

There is no test runner and no linter yet. Until one exists, `pnpm -r typecheck`
must pass before every commit.

## Layout

- `packages/shared`: shared types (`AgentConfig`, `SkillDefinition`, `AgentRunResult`, …)
- `packages/runtime`: the core engine (router, agent runner, prompt builder, output parser, gates, memory, heartbeat, costs, activity, team)
- `packages/llm`: provider adapters, registry, `runWithFallback`, `estimateCostUsd`
- `packages/db`: Drizzle schema (`src/schema/index.ts`) and SQL migrations
- `packages/slack`: Bolt handlers (slash command, gate actions, Home Tab, install modal)
- `packages/integrations`: Brex, Calendly, Notion, Slack ops
- `packages/skills-registry`: catalog of installable skills
- `server/`: Express + Bolt entry point (`src/index.ts`), routes, rate limiting
- `cli/`: `agentclaw init | install | doctor` (commander)
- `agents/*.md`, `skills/*.md`: agent and skill definitions (Markdown + YAML frontmatter)
- `bootstrap/*.md.example`: per-company source-of-truth files
- `docs/`: ARCHITECTURE, HOW_IT_WORKS, AGENT_SPECS, IMPLEMENTATION_GUIDE

## Conventions

- ESM everywhere (`"type": "module"`). Relative imports use the `.js` extension
  (`import { x } from './foo.js'`) even though the source file is `.ts`.
- `tsconfig.base.json` is strict, with `noUncheckedIndexedAccess` and
  `verbatimModuleSyntax`. Use `import type` for type-only imports, and handle
  `undefined` from index access.
- Workspace packages are imported as `@agentclaw/<name>` and export `src/index.ts`
  directly (no build step). Run code with `tsx`, not plain `node`.
- Logging uses `pino`. Don't add `console.log` in packages.
- DB changes: edit `packages/db/src/schema/index.ts`, then add a migration named
  `NNNN_<phase>_<topic>.sql` in `packages/db/migrations`. Never edit applied migrations.
- Model references always use the `provider/model` format (for example `anthropic/claude-sonnet-4-6`).
- Memory keys are namespaced by the agent's memory category (`gtm.icp`, `finance.burn`).
  The output parser drops writes outside the agent's own category.
- New agents and skills: use the `add-agentclaw-agent-or-skill` project skill.

## Working rules

- Keep the README, `bootstrap/AGENTS.md.example` and `agents/*.md` consistent when
  adding or renaming agents or skills.
- Never commit `.env` or real tokens. `.env.example` lists every variable.
- When you fix something listed in `.claude/knowledge/known-issues.md`, update that
  file in the same commit. When you discover a new issue or make a design decision,
  add it there. That file is the project's persistent memory across sessions.

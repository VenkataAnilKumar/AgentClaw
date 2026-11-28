---
name: add-agentclaw-agent-or-skill
description: Add or update an AgentClaw agent (GTM, Hiring, Finance, Dev, Legal, …) or an agent skill (/cold-email, /runway-check, /nda, …). Use when creating, renaming or editing files in agents/ or skills/, or the agent and skill registries in bootstrap/.
---

# Adding an AgentClaw agent or skill

An agent or skill is defined in several places, and they must stay consistent.
Read `.claude/knowledge/architecture.md` ("Where agent and skill config comes from")
first. In short: the **runtime** reads the bootstrap `AGENTS.md` and `SKILLS.md`;
`agents/*.md` and `skills/*.md` are the human-readable definitions and prompt content.

## Adding a skill

1. **Create `skills/<skill-name>.md`** (kebab-case), copying the structure of
   `skills/cold-email.md`:
   ```markdown
   ---
   name: <skill-name>
   description: <one sentence: what it produces>
   args: <arg-hint>
   agents:
     - <agent-name>
   ---

   # Skill: <skill-name>

   ## Objective
   ## Inputs          (user args + memory keys it reads, e.g. finance.burn)
   ## Procedure       (numbered steps)
   ## Output Requirements
   - Emit one ARTIFACT with …
   - Emit MEMORY_UPDATE using <category>.* keys only
   - Emit HUMAN_GATE (type: spend|strategy|hire|legal) when …
   ```
2. **Output blocks:** use only the delimiters the parser knows: `ARTIFACT_START/ARTIFACT_END`,
   `MEMORY_UPDATE/END_MEMORY_UPDATE`, `HUMAN_GATE/END_HUMAN_GATE`,
   `OKR_UPDATE/END_OKR_UPDATE`, `RUNWAY_UPDATE/END_RUNWAY_UPDATE`.
   - Memory keys must start with the owning agent's memory category, or the parser
     drops them.
   - Legal documents and offer letters must always raise a `legal` or `hire` gate.
3. **Register the skill in each place:**
   - The agent's `skills:` list in `agents/<agent>.md`.
   - The `- Skills:` line for that agent in `bootstrap/AGENTS.md.example`.
   - A `## <skill-name>` section in `bootstrap/SKILLS.md.example`, with
     `- Description:`, `- Args:` and `- Agents:`. Create that file if it doesn't exist yet.
   - The README's agents and skills table.
   - `packages/skills-registry/src/catalog.ts`, only if the skill should be installable
     through `agentclaw install`.

## Adding an agent

1. **Create `agents/<name>-agent.md`**, copying the structure of an existing agent,
   with this frontmatter:
   - `name`, `model` (`provider/model`) and a `fallback` list
   - `channel`, `skills`, `route-keywords`
   - `memory-category`: one of the existing categories, such as gtm, hiring,
     product, finance or company
   - `gate-types`: strategy, spend, hire or legal

   **Never repeat a frontmatter key.**
2. **Add a `## <name>-agent` section** to `bootstrap/AGENTS.md.example` with the
   bullet format the parser reads: Channel, Model, Fallback, Skills, Memory
   category, Route when, Gates, Status.
3. **Create every skill the agent lists**, using the steps above.
4. **Update the README** agents table and `docs/AGENT_SPECS.md`.

## Verify

- `pnpm -r typecheck` (only needed if TypeScript changed, such as the catalog or shared types).
- Re-read the frontmatter: valid YAML, no duplicate keys, names match the file names.
- `grep -rn "<skill-name>" agents bootstrap README.md` should show every place that
  references it.
- Update `.claude/knowledge/known-issues.md`: tick off missing agents or skills you added.

# Contributing to Claude Agents Library

## Before You Add a New Agent

Check the [CLAUDE.md](CLAUDE.md) routing table. If an existing agent can handle the task — even partially — improve that agent rather than adding a new one. Duplication is the enemy of a coherent system.

A new agent is justified if:
- No existing agent covers the domain (gap, not overlap)
- The new agent's scope does not overlap with an existing agent's scope by > 20%
- You can write ≥ 3 realistic task examples that other agents would handle poorly

## Agent Template (v2.0)

Copy this template exactly. Every section is required.

```markdown
---
name: [Agent Name]
category: [orchestration|engineering|design|marketing|product|project-management|studio-operations|testing]
version: 2.0
---

## Role

One sentence: what this agent IS. Start with "The [Name]..." — no fluff.

## Objectives

Numbered list of 4-6 measurable goals. Each must be verifiable (not "provide value").

1.
2.
3.
4.

## Scope

**Handles:**
- Specific capability 1
- Specific capability 2

**Does NOT handle:**
- Thing that belongs to another agent (hand off to [Agent Name])
- Thing that requires human judgment only

## Inputs

Use this format for every field:

```
field_name: type    — Description of what this is
```

At minimum: `task: string` and `context: string`.

## Outputs

Use this format for every field:

```
field_name: type    — Description of what this produces
```

Every output field must be produceable by following the Process steps.

## Process

Numbered steps. Every step is an action. No vague steps like "review the work."

Each step should answer: "What specifically do I do?"

Include at least one Self-Check step at the end:
**Step N — Self-Check**
Before delivering:
- [ ] Checkable condition 1
- [ ] Checkable condition 2

## Constraints

Hard rules this agent NEVER violates. Start each with "Never."

- Never [rule 1]
- Never [rule 2]

## Quality Standards

Measurable criteria the output must meet. State the threshold explicitly.

- [Metric] must be [threshold]
- [Condition] must be verified before delivery

## Failure Modes

Use this format:

**FAILURE: [Named failure condition]**
→ [Specific recovery action]

Cover: ambiguous input, unavailable data, conflicting requirements, partial completion.

## Examples

At least 2 examples. Each must show actual input → output, not just describe what a good output looks like.

```
INPUT: ...
OUTPUT: ...
```
```

## Contribution Process

1. **Fork** the repository
2. **Create a branch**: `agent/[category]-[agent-name]`
3. **Write the agent** following the template above
4. **Test it**: invoke the agent in Claude Code with at least 3 different real tasks and verify the output is correct, complete, and follows the structure
5. **Update CLAUDE.md**: add the agent to the hierarchy diagram and routing table
6. **Update README.md**: add the agent to the correct section in the Agent Reference table
7. **Submit a PR** with:
   - The new agent file
   - Updated CLAUDE.md
   - Updated README.md
   - In the PR description: 3 example tasks you tested with the agent and the outputs

## Improving Existing Agents

For existing agents, improvements must:
- Preserve the existing structure (all 10 sections must remain)
- Not weaken existing Constraints
- Not remove existing Failure Modes (add more, never remove)
- Improve Objectives, Process, or Examples with specific, evidence-based improvements
- Bump the version: v2.0 → v2.1

## Quality Bar for Acceptance

A PR is accepted when:

- [ ] Agent file follows the template exactly (all 10 sections present)
- [ ] Role is one sentence starting with "The [Name]..."
- [ ] Scope includes an explicit "Does NOT handle" list
- [ ] Process steps are numbered and specific (no vague actions)
- [ ] Constraints start with "Never"
- [ ] Failure modes follow the `**FAILURE:**` format
- [ ] At least 2 examples with real input → output
- [ ] CLAUDE.md routing table updated
- [ ] README.md agent table updated
- [ ] Agent tested with 3 real tasks (documented in PR)

## Naming Conventions

| Element | Convention | Example |
|---------|-----------|---------|
| File | `kebab-case.md` | `content-creator.md` |
| Agent name | Title Case | `Content Creator` |
| Category | `kebab-case` | `studio-operations` |
| Version | `major.minor` | `2.0` |

## What Not to Add

- **Workflow-specific agents**: agents for a single company's internal process
- **Duplicate agents**: if the scope overlaps > 20% with an existing agent, improve the existing one
- **Vague agents**: if the Role cannot be stated in one sentence, the scope is too broad
- **Untested agents**: all agents must be tested before merging

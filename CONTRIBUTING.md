# Contributing to Claude Agents

## Before You Add a New Agent

Check the routing table in `CLAUDE.md` and agent specs. If any existing agent can handle the task — even partially — improve that agent rather than add a new one. Duplication is the enemy of a coherent system.

A new agent is justified if:
- No existing agent covers the domain (gap, not overlap)
- The new agent's scope does not overlap with an existing agent's scope by > 20%
- You can write ≥ 3 realistic task examples that other agents would handle poorly

## v3 Agent Template

Every new agent must follow this structure. Sections marked (advanced) apply to orchestration-layer agents and any domain agent that performs gated actions.

```markdown
---
name: [Agent Name]                   # Title Case
category: [orchestration|engineering|design|marketing|product|project-management|studio-operations|testing]
version: 3.0                         # agent version
protocol: "3.0"                      # protocol version it speaks
layer: [control|execution|memory]    # (orchestration only — optional)
authority:
  may_read: [list of scopes]
  may_write: [list of scopes]
  may_publish: boolean
  may_spend: number                  # (if applicable)
  may_delegate_to: [agent names]
---

## Role
One sentence: what this agent IS.

## Objectives
Numbered list. Each measurable.

## Scope
**Handles:** ...
**Does NOT handle:** ... (with hand-off reference)

## Inputs
Typed fields. Use schema refs where applicable.

## Outputs
Typed fields. Must conform to protocol schemas where required.

## Process
Numbered, deterministic steps. Final step is a Self-Check.

## Constraints
Hard rules. Start each with "Never."

## Quality Standards
Measurable thresholds.

## Failure Modes
**FAILURE: Name** → recovery procedure.

## Examples
At least 2. Real input → real output.

# (advanced sections for orchestration / gated-action agents)

## Decision Policy
Explicit rule table for deterministic decisions.

## Delegation Rules
When to hand off to whom.

## Escalation Rules
When to stop and ask for authority above.

## Collaboration Contract
How this agent interacts with other specific agents.

## Anti-Patterns
Explicitly forbidden behaviors, with examples.
```

## v3 Requirements (Must-Have)

Before merging a new or modified agent, verify:

1. **Frontmatter**: contains `name`, `category`, `version`, `protocol: "3.0"`, and `authority:` block.
2. **Protocol conformance**: outputs conform to `schemas/task-response.schema.json`. Specifically, TaskResponse includes `status`, `summary`, `success_criteria_met`, `confidence {level, basis}`, `assumptions_made`, `unresolved_questions`.
3. **Authority coherence**: the agent's `authority` block lists only what it genuinely needs; no over-granting.
4. **Failure Modes**: ≥ 3 named failure modes with specific recovery procedures.
5. **Evals**: at least 3 cases in `evals/<agent-name>.eval.md`: happy path, scope boundary, one failure mode.
6. **Governance check (if gated actions)**: if the agent performs any gated action class (see `GOVERNANCE.md`), the Approval Matrix in `orchestration/governor.md` has a row for it, OR the PR updates the matrix.
7. **Routing table updated**: `CLAUDE.md` reflects the agent in the routing table and hierarchy.
8. **README updated**: agent appears in the Agent Reference section.

## PR Review Checklist

Reviewer must confirm:

- [ ] Agent name is unique and Title Case
- [ ] `protocol: "3.0"` declared
- [ ] `authority:` block present and minimal
- [ ] Scope includes explicit `Does NOT handle`
- [ ] Process steps are numbered and specific
- [ ] Constraints start with "Never"
- [ ] Failure Modes follow `**FAILURE:** → ...` format
- [ ] At least 2 examples with concrete input/output
- [ ] Evals present in `evals/`
- [ ] Schema conformance verified against a sample output
- [ ] CLAUDE.md and README.md updated
- [ ] CHANGELOG.md entry added if this is a significant change

## Improving an Existing Agent

Modifications must:
- Preserve the structure (all sections remain)
- Not weaken existing Constraints
- Not remove Failure Modes (additions allowed)
- Update Examples if behavior changed
- Add an eval case if a new behavior is introduced
- Bump the agent's minor version: v3.0 → v3.1

## Naming Conventions

| Element | Convention | Example |
|---------|-----------|---------|
| File | `kebab-case.md` | `content-creator.md` |
| Agent name | Title Case | `Content Creator` |
| Category | `kebab-case` | `studio-operations` |
| Agent version | `major.minor` | `3.1` |
| Protocol version | `major.minor` | `"3.0"` (string, quoted) |
| Task ID | `TASK-YYYYMMDD-XXXX` | `TASK-20260422-A3B9` |
| Memory ID | `MEM-{WM,EM,SM,DL}-*` | `MEM-DL-20260422-AUTH01` |
| Plan ID | `PLAN-YYYYMMDD-XXXX` | `PLAN-20260422-F1A2` |
| Trace ID | `TR-YYYYMMDD-XXXX` | `TR-20260422-8C3D` |
| Incident ID | `INC-YYYYMMDD-NNN` | `INC-20260422-003` |

## What Not to Add

- **Company-specific workflow agents** — internal process agents belong in your org's fork, not here.
- **Overlapping agents** — if scope overlaps > 20% with an existing agent, improve the existing one.
- **Scope-broad agents** — if the Role cannot be one sentence, the scope is too wide.
- **Untested agents** — evals are required.
- **Non-v3 agents** — all new contributions must speak protocol v3.0.

## Governance Changes

Changing the Approval Matrix or Anti-Hallucination rules:

1. PR updates `orchestration/governor.md` and `GOVERNANCE.md`.
2. At least 2 reviewers: (a) system maintainer, (b) domain authority for the affected class.
3. If the change is triggered by an Incident Reviewer finding, link the post-mortem.
4. Add an eval case in `evals/governor-matrix.eval.md` for the new or changed row.

## Schema Changes

Breaking schema changes bump the protocol major version (3.0 → 4.0). Non-breaking additions (new optional fields, new enum values that default safely) are minor bumps (3.0 → 3.1).

Any schema change requires:
- Migration notes in CHANGELOG
- Updated Validator tests
- Updated protocol documentation in PROTOCOL.md
- All agents declaring compatibility with the new version

## Quality Bar

Good contributions are:
- **Specific**: concrete behaviors, not vague aspirations
- **Testable**: eval cases that a human reviewer can evaluate
- **Minimal**: no speculative features; do one thing well
- **Composable**: respects the protocol so it can be used with other agents
- **Auditable**: declares what it does and what it doesn't

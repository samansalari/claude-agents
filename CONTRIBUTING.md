# Contributing to Claude Agents

## Before You Add

Check the routing table in `CLAUDE.md` and the existing agent specs. If any existing agent can handle the task — even partially — improve that agent. Duplication is the enemy of a coherent system.

A new agent is justified only if:
- No existing agent covers the domain (gap, not overlap)
- Scope overlap with every existing agent < 20%
- You can write ≥ 3 realistic eval cases that other agents would handle poorly

---

## v4 Agent Template (required)

Every new agent MUST conform to this structure. Domain agents should include the v4 Exemplar Sections (Decision Policy, Confidence Model, etc.).

```markdown
---
name: [Agent Name]                     # Title Case
category: [orchestration|engineering|design|marketing|product|project-management|studio-operations|testing]
version: 4.0                           # agent version
protocol: "4.0"                        # protocol version spoken
layer: [control|execution|memory]      # for orchestration agents only
capabilities:                          # REQUIRED — see CAPABILITIES.md
  - CAP-read:memory:...
  - CAP-write:memory:...
  # etc
forbidden:                             # explicit negatives
  - ...
max_concurrent: 5                      # scheduler cap
model_preferences:                     # per ECONOMICS.md mode routing
  fast: claude-haiku-4-5
  standard: claude-sonnet-4-6
  deep: claude-sonnet-4-6
  critical: claude-opus-4-7
compensation:                          # REQUIRED for E-tier actions
  - kind: reversible | forward-fix | documented-only | not-applicable
    procedure_ref: <named procedure>
---

## Role
One sentence: what this agent IS.

## Objectives
Numbered list. Each measurable.

## Scope
**Handles:** ...
**Does NOT handle:** ... (with hand-off references)

## Inputs
Typed fields conforming to schemas where applicable.

## Outputs
Typed fields. MUST conform to schemas/task-response.schema.json (or equivalent).

## Process
Numbered deterministic steps. Final step is a Self-Check.

## v4 Decision Policy                  # REQUIRED for domain + all control agents
Explicit rules for internal decisions. Table-format preferred.

## v4 Confidence Model                 # REQUIRED when agent produces claims
Rules for assigning confidence.level.

## v4 Evidence Requirements            # REQUIRED for claim-making agents
What must be cited for each claim type.

## v4 Partial Completion Behavior      # REQUIRED
What the agent returns when can't finish everything.

## v4 Escalation Triggers              # REQUIRED
Explicit conditions for stopping and escalating.

## Constraints
Hard rules. Start with "Never."

## Quality Standards
Measurable thresholds.

## Failure Modes
**FAILURE: named** → recovery procedure. Reference FAILURES.md type where applicable.

## v4 Anti-Patterns                    # REQUIRED
Explicitly forbidden behaviors with examples.

## Collaboration Contract              # for control agents
Specific other agents this one interacts with.

## Examples
At least 2. Concrete input → output.
```

---

## v4 Must-Haves (block merge without these)

1. **Capability block** — list of CAP-* identifiers conforming to `schemas/capability.schema.json`. No prose `authority:`.
2. **Forbidden list** — explicit actions the agent MUST NOT take.
3. **Model preferences** — per-mode model selection.
4. **Compensation declaration** — for any agent that commits E-tier effects.
5. **Decision Policy section** — for agents that make decisions.
6. **Confidence Model** — for agents that produce claims or outputs with confidence.
7. **Evidence Requirements** — for agents producing claims in any gated category.
8. **Escalation Triggers** — explicit list.
9. **Anti-Patterns** — explicit list.
10. **Evals** — at minimum 3 cases in `evals/<agent>.eval.md`: happy path, scope boundary, one failure mode.

---

## Process

1. **Fork** the repository.
2. **Branch**: `agent/[category]-[agent-name]`.
3. **Write the spec** following v4 template.
4. **Write the capabilities** conforming to `schemas/capability.schema.json`.
5. **Write the evals** in `evals/<agent>.eval.md`.
6. **Register**: add the agent to `CLAUDE.md` hierarchy and routing table, and to `README.md`.
7. **Test locally**: invoke the agent with each eval case; verify outputs.
8. **Submit PR** with:
   - The agent file
   - Updated CLAUDE.md, README.md
   - New eval file
   - In PR description: 3 realistic task examples tested with the agent

## PR Review Checklist (reviewer confirms)

- [ ] Frontmatter has all v4 required fields (`capabilities:`, `forbidden:`, `model_preferences:`, `compensation:`)
- [ ] Capability identifiers exist in `CAPABILITIES.md` Action Registry
- [ ] No `authority:` block (v3 legacy, now replaced)
- [ ] Decision Policy, Confidence Model, Evidence Requirements, Escalation Triggers, Anti-Patterns present
- [ ] Failure Modes reference FAILURES.md types where applicable
- [ ] At least 3 eval cases
- [ ] Schema conformance verified on a sample output
- [ ] CLAUDE.md and README.md updated
- [ ] CHANGELOG.md entry added

## Naming Conventions

| Element | Convention | Example |
|---------|-----------|---------|
| File | `kebab-case.md` | `feedback-synthesizer.md` |
| Agent name | Title Case | `Feedback Synthesizer` |
| Category | `kebab-case` | `studio-operations` |
| Agent version | `major.minor` | `4.0` |
| Protocol version | string-quoted | `"4.0"` |
| Capability ID | `CAP-action:scope` | `CAP-read:memory:semantic` |
| Task ID | `TASK-YYYYMMDD-XXXX` | `TASK-20260422-A3B9` |
| Memory ID | `MEM-{WM,EM,SM,DL}-*` | `MEM-DL-20260422-AUTH01` |
| Plan ID | `PLAN-YYYYMMDD-XXXX` | `PLAN-20260422-F1A2` |
| Provenance ID | `PRV-*` | `PRV-CLAIM001` |
| Failure ID | `FAIL-*` | `FAIL-DEADLOCK01` |
| Compensation ID | `COMP-*` | `COMP-RETRACT01` |

## Adding a New Capability

Adding to `CAPABILITIES.md` Action Registry requires:
1. PR updates `CAPABILITIES.md` with the new row (effect, evidence, conditions).
2. PR updates `orchestration/governor.md` Approval Matrix with corresponding row.
3. PR updates `schemas/capability.schema.json` to include the new enum value.
4. Eval case in `evals/capability-enforcement.eval.md` for both allow and deny paths.
5. 2 reviewer approvals (one system maintainer, one domain authority).

## Governance Changes

Changes to Approval Matrix or Anti-Hallucination rules:
1. PR updates `orchestration/governor.md` and `GOVERNANCE.md`.
2. Governor eval case added covering the new rule.
3. If change is triggered by an Incident Reviewer finding, link the post-mortem.
4. 2 reviewer approvals.

## Schema Changes

- Non-breaking additions (new optional fields, new enum values) → minor protocol bump (4.0 → 4.1).
- Breaking changes (removed fields, type changes) → major protocol bump (4.x → 5.0) with migration plan.
- Any schema change requires:
  - Validator updated
  - All agents declaring compatibility updated
  - Migration notes in CHANGELOG.md
  - Backwards-compat matrix in MIGRATION.md

## Deprecating an Agent

1. Add `deprecated: true` to frontmatter; `deprecated_since:` date.
2. Update routing tables to point to the replacement.
3. Grace period: 30 days minimum.
4. Migrate any MEM-DL-* entries referencing the agent's outputs to the successor's namespace.
5. Final removal: file delete + CHANGELOG entry.

Never remove an agent without checking for paused workflows referencing it.

## What Not to Add

- **Company-specific workflow agents** — belong in org forks.
- **Overlapping agents** — improve existing, don't duplicate.
- **Scope-broad agents** — if Role cannot be one sentence, scope is too wide.
- **Untested agents** — evals are mandatory.
- **Non-v4 agents** — new contributions must speak protocol v4.0.
- **Agents without compensation declarations** — E-tier action agents must declare.

## Quality Bar

Good contributions are:
- **Precise**: concrete behaviors, not vague aspirations.
- **Testable**: eval cases that a human reviewer can evaluate.
- **Minimal**: do one thing well; no speculative features.
- **Composable**: protocol-conformant so other agents can orchestrate.
- **Auditable**: declares what it does and what it doesn't.
- **Safe**: explicit capabilities, explicit compensation, explicit anti-patterns.

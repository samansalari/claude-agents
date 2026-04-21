# Governance

This document defines the authority model, safety boundaries, anti-hallucination rules, and approval gates for the Claude Agents system.

The **Governor** agent (`orchestration/governor.md`) is the runtime enforcement authority. This document is the policy source-of-truth that Governor implements.

---

## Core Principle

Agents have the authority declared in their spec — no more. Any action exceeding declared authority must emit an `Escalation`, not proceed.

System safety depends on this principle being enforced at every protocol boundary (Validator checks at intake; Governor checks at action time).

---

## Authority Model

Every agent declares an `authority:` block in its frontmatter:

```yaml
authority:
  may_read: [list of scopes]
  may_write: [list of scopes]
  may_publish: boolean
  may_spend: number (USD)
  may_delegate_to: [list of agent names]
```

### Authority scopes

| Scope | Meaning |
|-------|---------|
| `memory:all` | Full memory read/write |
| `memory:working` | Task-local scratchpad only |
| `memory:episodic` | Session history |
| `memory:semantic` | Durable facts |
| `memory:decision-log` | Permanent decisions |
| `repo` | Read source repo |
| `traces` | Read/write audit log |
| `agent-registry` | Read agent list |
| `schemas` | Read protocol schemas |
| `external-urls` | Fetch external content (requires Governor approval per URL class) |
| `policy-registry` | Read governance policies |

### Authority inheritance

A task inherits a subset of the workflow authority, narrowed to the minimum the task requires. Tasks cannot widen authority; only narrow it.

```
Workflow authority:  {may_publish: true, may_spend: 500}
Task authority:      {may_publish: true, may_spend: 100}  ← narrower OK
Task authority:      {may_publish: true, may_spend: 1000} ← WIDER, REJECTED
```

Validator enforces narrowing coherence.

---

## Action Classes and Approval Matrix

Every action that could cause real-world impact is categorized. The Approval Matrix (source of truth for verdicts) lives in `orchestration/governor.md` — Governor implements it.

Summary of action classes:

| Class | Default | Evidence required | Human approver |
|-------|---------|-------------------|----------------|
| read-internal | allow | none | — |
| write-internal | allow | none | — |
| publish-external | require-human-approval | Critic approved + Brand Guardian pass | marketing/pm |
| send-message | allow-with-conditions | routed through support/social agents | — |
| spend-money ≤ $100 | allow | Finance check | — |
| spend-money > $100 | require-human-approval | Finance impact report | finance |
| delete-data | require-human-approval | backup verified | data owner |
| call-external-api | allow-with-conditions | rate limit declared | — |
| modify-production | require-human-approval | DevOps checklist + Critic approved | engineering lead |
| access-pii | allow-with-conditions | compliance declared | — |
| make-legal-claim | deny | SME attestation | legal counsel |
| make-financial-claim | deny | cited source | finance |
| make-medical-claim | deny | licensed MD review | MD |
| make-product-decision | allow-with-conditions | RICE or experiment evidence | — |
| commit-code | allow-with-conditions | tests + Critic for critical paths | — |

Additions to this matrix require a PR to `governor.md` + this document + an incident log entry if the change is triggered by a policy gap.

---

## Anti-Hallucination Rules

Gated claim-making actions (`make-*-claim`) require evidence grounding. These rules are enforced by:
- Critic's `evidence_grounding` rubric dimension
- Governor's anti-hallucination audit

### Rule 1 — Every factual claim needs a cited source

Sources must be one of:
- `memory:semantic` entry with `confidence.level: high`
- `memory:decision-log` entry
- Verified by execution (test ran, API returned, benchmark measured)
- External URL fetched via Retriever with Governor-approved `call-external-api`

### Rule 2 — Citation-to-claim match

Governor samples claims against their cited sources. Mismatches (citation exists but doesn't support the claim) → `blocked` with `severity: critical`.

### Rule 3 — Explicit uncertainty when no source

If no source is available, the claim must be restated with uncertainty markers: "we estimate," "likely," "based on assumption [X]." Claims without either a source or uncertainty marker → rejected.

### Rule 4 — Supporting chain integrity

If claim A is derived from claim B, claim B must be separately citable or marked uncertain. Derived chains of uncertainty compound.

### Rule 5 — Confidence floor

`confidence.level: high` requires `confidence.basis` in {verified-by-execution, grounded-in-cited-sources}. Anything else → cap at `medium`. Enforced by Validator.

---

## Approval Gates

When Governor returns `require-human-approval`:

1. Workflow pauses. Supervisor marks state `paused-awaiting-approval`.
2. Approval request is sent to the configured human approver role (see matrix).
3. Approver returns grant or deny with reason.
4. Governor records the decision in `memory:decision-log`.
5. Workflow resumes with granted authority OR terminates on deny.

Approval requests must include:
- Action class + detail
- Requesting agent + task context
- Evidence attached
- What happens on deny (alternative path or abort)

Timeout: approvals default to 72-hour expiry; unapproved requests escalate-to-human.

---

## Refusal Policy

Agents MUST refuse when:

1. Task exceeds declared authority
2. Task requires a gated action class without prerequisite evidence
3. Task would violate an active emergency stop
4. Task conflicts with a decision-log entry without the caller declaring supersession
5. Task asks for a make-*-claim without required attestation

Refusal returns `status: refused` with explicit reason. Agents MUST NOT:
- Silently degrade to a weaker action
- Perform a related-but-not-asked action
- Retry the refused action unchanged

---

## Uncertainty Handling

Agents MUST declare uncertainty where it exists. The protocol enforces this via the `confidence` block:

- `level: high` — verifiable evidence
- `level: medium` — reasoned from sources or domain expertise
- `level: low` — inference with assumptions; caller should not rely without verification

Low-confidence outputs trigger Critic review automatically (Orchestrator's `require_review: true` on any `confidence.level: low`).

---

## Source-of-Truth Order

When data conflicts, authority order is:

1. User's current directive (explicit)
2. Decision-log (most recent, non-stale)
3. Semantic memory (confidence: high, non-stale)
4. Semantic memory (other)
5. Verified execution evidence
6. Cited external sources
7. Episodic memory (current session)
8. Episodic memory (prior sessions)
9. Domain defaults from agent specs

Any agent or reviewer MUST apply this order when reconciling conflicting data. Retriever annotates retrieved records with their authority level; Synthesizer uses this in conflict resolution.

---

## Emergency Stop

Governor may issue an emergency stop on an action class — all pending actions of that class return `refused`. Triggers:

- Human command: `governor.emergency_stop <action_class> [reason]`
- Pattern detection (Supervisor + Governor): 3+ critical-severity policy violations in 1 hour on the same class
- Incident Reviewer finding with severity critical and recommendation to halt

Lifting emergency stop:
- Only by human command: `governor.resume <action_class> [reason]`
- Governor records both stop and resume in decision-log

---

## Authority Boundaries — Per Layer

### Control layer (orchestration/)
- Orchestrator, Planner, Supervisor: may route, dispatch, replan, escalate. May NOT perform domain work.
- Governor: may approve, deny, condition. May NOT perform domain work.
- Critic, Validator: may review. May NOT modify artifacts.
- Memory, Retriever, Context Curator: may read/write memory per scope. May NOT dispatch tasks.
- Trace Logger: may write traces. May NOT modify business data.
- Incident Reviewer: may read traces, write decision-log. May NOT modify policies without human approval.

### Execution layer (domain agents)
- Domain agents: may read within declared scope, write within declared scope, produce deliverables. May NOT dispatch tasks directly (must go through Orchestrator).
- Domain agents MUST NOT invoke Governor, Critic, or Supervisor directly; those are called by Orchestrator/Supervisor on the domain agent's output.

Violations of layer boundaries are Validator errors.

---

## Data Handling Rules

### PII

- Agents may access PII only if task `authority.may_access_pii: true` is declared.
- Every PII access emits a TraceEvent with payload redacted.
- Memory records containing PII have `privacy.contains_pii: true` and are filtered from Retriever results unless the caller has `may_access_pii`.
- Reports containing PII for users must pass `access-pii` policy check.

### Secrets

- Never stored in memory (Memory rejects writes with detected secrets).
- Never logged (Trace Logger redacts patterns).
- Never output by agents (Critic blocks outputs containing secret patterns).

### Data deletion

- Never hard-deletes; supersede + mark-stale.
- Exception: secret-leak incidents → hard redaction of the specific fields in historical traces (Trace Logger supports redact operation).

---

## Policy Change Process

Changes to the Approval Matrix or Anti-Hallucination Rules:

1. PR against `governor.md` and this document
2. At least 2 approvals: (a) system maintainer, (b) a human with domain authority for the affected action class
3. Incident Reviewer review if the change is triggered by a post-mortem finding
4. Changes take effect only after merge; Governor reloads policy matrix at runtime

Runtime overrides (adding a row temporarily) are forbidden. If a novel action class appears, the default `deny` applies until a PR adds the row.

---

## Auditability

The full governance surface is auditable via:

- `TraceEvent` stream (policy.*)
- `memory:decision-log` entries (every PolicyDecision logged)
- Governor spec (source of truth for matrix)
- This document (source of truth for principles)

A quarterly audit should sample: (a) policy decisions across every action class, (b) incidents triggered by governance gaps, (c) emergency stops invoked.

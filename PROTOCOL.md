# Agent Interaction Protocol v3.0

The authoritative specification for how agents communicate, hand off work, and track state.

Every agent in this system speaks this protocol. Divergence from the protocol is a bug.

---

## Design Principles

1. **Typed by default.** Every inter-agent message conforms to a JSON Schema in `schemas/`.
2. **No implicit state.** Every decision, memory, and escalation is an explicit, addressable object.
3. **Auditable.** Every material action emits a `TraceEvent`.
4. **Recoverable.** Every blocked task returns enough state to resume.
5. **Budget-aware.** Every task carries an explicit budget; agents adapt mode accordingly.
6. **Fail loud.** Silent degradation is forbidden; partial completion is always explicit.

---

## Message Types

| Type | Schema | Purpose |
|------|--------|---------|
| `TaskRequest` | `schemas/task-request.schema.json` | Dispatch work to an agent |
| `TaskResponse` | `schemas/task-response.schema.json` | Return work product or blocking state |
| `ReviewResult` | `schemas/review-result.schema.json` | Critic output — approve/revise/block |
| `MemoryRecord` | `schemas/memory-record.schema.json` | Store/retrieve entry in the memory system |
| `TraceEvent` | `schemas/trace-event.schema.json` | Audit log entry |
| `Escalation` | `schemas/escalation.schema.json` | Agent declares it cannot proceed |
| `PolicyDecision` | `schemas/policy-decision.schema.json` | Governor verdict on a proposed action |

All messages include `protocol_version: "3.0"`. Agents MUST reject messages with incompatible versions rather than best-effort parsing them.

---

## Task Lifecycle

```
┌─────────────────────────────────────────────────────────────────┐
│                       TASK LIFECYCLE                            │
│                                                                 │
│  ┌──────────┐   dispatched   ┌───────────┐   validated   ┌───┐  │
│  │Orchestr. ├───────────────▶│ Validator ├──────────────▶│A 1│  │
│  └──────────┘                 └───────────┘               │g  │  │
│                                      │  failed           │e  │  │
│                                      ▼                    │n  │  │
│                                 [rejected]                │t  │  │
│                                                           └─┬─┘  │
│                                                             │    │
│           ┌─────────────────────────────────────────────────┤    │
│           │                                                 │    │
│           ▼ policy.check                                    │    │
│      ┌────────┐        allow          ┌───────────┐         │    │
│      │Governor├───────────────────────▶│ Execute  │◀────────┘    │
│      └────┬───┘                        └─────┬─────┘              │
│           │ deny                             │                    │
│           ▼                                  ▼                    │
│      [refused]                       ┌────────────┐               │
│                                      │TaskResponse│               │
│                                      └─────┬──────┘               │
│                                            │                      │
│                                            ▼                      │
│                                    ┌───────────────┐              │
│                                    │   Validator   │              │
│                                    └───────┬───────┘              │
│                                            │                      │
│                    ┌───────────────────────┼──────────┐           │
│                    ▼                       ▼          ▼           │
│               [complete]             [partial]  [blocked]         │
│                    │                       │          │           │
│                    ▼ if require_review     │          ▼           │
│              ┌──────────┐                  │    ┌──────────┐      │
│              │  Critic  │                  │    │Supervisor│      │
│              └────┬─────┘                  │    └──────────┘      │
│                   │ approved               │                      │
│                   ▼                        ▼                      │
│             [delivered]             [synthesized w/ gaps]         │
└─────────────────────────────────────────────────────────────────┘
```

### States

| State | Terminal? | Meaning |
|-------|-----------|---------|
| `complete` | yes | All success criteria met, verified |
| `partial` | yes | Some criteria met; explicit gaps listed |
| `blocked` | yes | Cannot proceed; state returned for resume |
| `needs-clarification` | yes | Ambiguity exceeded threshold |
| `escalated` | yes | Handed to Supervisor/Governor/human |
| `refused` | yes | Governance policy violation |
| `failed` | yes | Unrecoverable error; details in risks |

Every agent reaches a terminal state in one pass. Re-execution produces a new `task_id`.

---

## Authority Model

Every `TaskRequest` carries an `authority` block declaring what the target agent may do:

```json
"authority": {
  "may_read": ["repo", "memory:semantic"],
  "may_write": ["memory:episodic"],
  "may_publish": false,
  "may_spend": 0,
  "may_delegate_to": ["Backend Architect", "Frontend Developer"]
}
```

Agents MUST NOT exceed declared authority. Actions outside authority must emit an `Escalation` with `reason: "insufficient-authority"`.

See `GOVERNANCE.md` for the authority inheritance rules and default grants per agent.

---

## Budget and Modes

Every task has a `budget.mode`:

| Mode | Target wall time | Context depth | Use when |
|------|------------------|---------------|----------|
| `fast` | < 30s | Working memory only | Simple lookups, straightforward tasks |
| `standard` | < 5 min | Working + episodic | Default for most work |
| `deep` | unbounded | All memory layers + external research | Novel problems, high-stakes decisions |

Agents receiving `fast` mode:
- MUST skip optional sub-steps (e.g., Self-Check formal checklist → one-pass review)
- MUST NOT delegate
- MUST return `confidence.level: medium` or lower unless the task is trivial
- MAY return `partial` if depth is insufficient

Agents receiving `deep` mode:
- MAY request additional memory retrieval
- MAY delegate to specialists
- SHOULD include richer evidence in confidence block
- SHOULD surface alternative interpretations

---

## Clarification Policy

`clarification_threshold` on the request controls when the agent pauses:

- `stop-on-any-ambiguity` — any uncertain interpretation → return `needs-clarification`
- `stop-on-material-ambiguity` (default) — only pause if a wrong interpretation would produce a meaningfully wrong output
- `proceed-with-documented-assumptions` — never pause; every assumption goes into `assumptions_made`

Material ambiguity test: _"Would a reasonable second interpretation produce a different output that the user would not accept?"_ Yes → pause. No → proceed with documented assumption.

---

## Confidence Model

Every `TaskResponse` includes a `confidence` block with `level`, `basis`, and `evidence`.

### Basis hierarchy (most to least trustworthy)

1. `verified-by-execution` — output was actually run/tested (code compiled, API call succeeded, test passed)
2. `grounded-in-cited-sources` — factual claims linked to specific sources
3. `grounded-in-working-memory` — derived from stored, validated memory records
4. `domain-expertise-only` — inferred from general knowledge
5. `inference-with-assumptions` — reasoned from premises (list them)
6. `best-guess` — explicit low-confidence estimate

Agents SHOULD report the highest-applicable basis.

### Confidence floor

Agents MUST NOT claim `high` confidence unless `basis` is in {verified-by-execution, grounded-in-cited-sources}. Violations caught by Validator.

---

## Contradiction Resolution

When memory or inputs conflict, the authority order is:

1. **User directive in current task** (highest)
2. **Decision-log memory** (`memory_type: decision-log`)
3. **Recently validated semantic memory** (`memory_type: semantic`, not stale)
4. **Episodic memory from this session**
5. **Working memory**
6. **Domain-default from agent spec** (lowest)

If a lower-authority source conflicts with a higher-authority one, the lower is automatically marked `superseded`. If two sources at the same authority level conflict, the agent MUST:
- Flag the contradiction via `TraceEvent: memory.contradiction.detected`
- Either resolve it (and record resolution) or escalate with `reason: "contradictory-inputs"`

---

## Retry / Recovery Decision Tree

When an agent task returns non-`complete`:

```
status == "failed":
  if retries < max_retries:
    retry with same inputs  (1 attempt at same mode)
  else if budget.mode != "fast":
    retry with simpler scope  (reduce success_criteria to minimal viable)
  else:
    escalate(reason="repeated-failure")

status == "partial":
  if gaps are independently solvable:
    synthesize completed parts; dispatch new tasks for gaps
  else:
    escalate(reason="irreducible-ambiguity" OR "external-dependency-blocked")

status == "needs-clarification":
  if clarification_threshold == "proceed-with-documented-assumptions":
    this is a protocol violation → escalate
  else:
    route question to appropriate authority (user / sme / agent)

status == "blocked":
  inspect state_snapshot
  if missing dependency can be produced by another agent:
    replan
  else:
    escalate

status == "refused":
  do NOT retry without policy change
  escalate to Governor or human
```

This tree is executed by the Supervisor, not the originating agent.

---

## Handoff Protocol

Every agent-to-agent handoff MUST:

1. Include the full upstream `TaskResponse` in `context.prior_outputs`
2. Reference memory entries used via `context.memory_refs`
3. Receive Validator approval before the target agent starts
4. Emit `TraceEvent: handoff.initiated` and `handoff.completed`

The receiving agent MUST:

1. Acknowledge upstream work in its `TaskResponse.summary`
2. Flag any contradictions with upstream output
3. Not silently discard upstream deliverables — if ignored, state why

---

## Memory Typology

Four memory kinds, each with distinct lifecycle:

| Kind | Prefix | Lifecycle | Typical content |
|------|--------|-----------|-----------------|
| Working | `MEM-WM-*` | Evicted at task end | Current task scratchpad, intermediate reasoning |
| Episodic | `MEM-EM-*` | Expires with session (default 7 days) | What happened: task completions, outputs produced |
| Semantic | `MEM-SM-*` | Permanent until superseded | Facts, definitions, architecture, standing constraints |
| Decision-log | `MEM-DL-*` | Permanent, append-only | Explicit decisions made, with rationale |

Access patterns:
- Working memory: accessible only within one task
- Episodic: accessible within one session
- Semantic: accessible across all tasks (with contradiction checks)
- Decision-log: accessible across all tasks; SUPERSEDES other memory kinds

See `orchestration/memory.md` for full semantics.

---

## Validator Gate

Every protocol message crosses Validator at least once:

- Outbound `TaskRequest` → Validator → target agent
- `TaskResponse` → Validator → consumer (Orchestrator, Synthesizer, or Critic)

Validator checks (structural only, not semantic):
1. Schema conformance
2. Required fields present
3. Reference integrity (does `parent_task_id` exist? does `target_agent` exist?)
4. Authority coherence (agent is requesting only what it declared authority for)
5. Budget sanity (mode/limits consistent)

A Validator failure is never silently corrected. The originating agent receives the Validator's failure report and must fix-and-resubmit or escalate.

---

## Critic Gate (semantic)

Invoked when:
- `priority == "critical"`, OR
- Request has `require_review: true`, OR
- Output will be published externally (Governor requires this), OR
- Any agent in the chain returned `confidence.level: low`, OR
- 3+ agents contributed to the aggregated output

Critic returns `ReviewResult`. A `verdict: revise` triggers one re-run loop with the critic's `critical_failures` as fix instructions. A second failure escalates.

---

## Governance Gate

The Governor must be consulted before any action in these classes (see `GOVERNANCE.md`):

- `publish-external` — social posts, emails to users, PR comments
- `spend-money` — any monetary commitment
- `modify-production` — prod deployments, prod DB changes
- `delete-data` — destructive storage operations
- `access-pii` — reading PII fields
- `make-legal-claim`, `make-financial-claim`, `make-medical-claim` — assertions requiring SME verification

Governor returns `PolicyDecision`. Agents MUST NOT proceed on `deny` or `require-human-approval` without the approval being granted.

---

## Observability Contract

Every agent MUST emit trace events at minimum:
- `task.accepted` on receipt of a valid request
- `task.completed` / `task.failed` / `task.escalated` at terminal state

Agents SHOULD also emit:
- `memory.stored` / `memory.retrieved` when interacting with memory
- `handoff.initiated` / `handoff.completed` when delegating
- `policy.check` when consulting Governor

Emission is done by calling Trace Logger. See `OBSERVABILITY.md` for the log format and standard queries.

---

## Examples

### Example 1 — Minimal TaskRequest

```json
{
  "protocol_version": "3.0",
  "task_id": "TASK-20260422-A3B9",
  "trace_id": "TR-20260422-7F2E",
  "requesting_agent": "Orchestrator",
  "target_agent": "Backend Architect",
  "objective": "Design a rate-limiting middleware for the public API",
  "context": {
    "background": "Public API currently has no rate limiting; brute-force on /auth reported.",
    "memory_refs": ["MEM-SM-AUTH42", "MEM-DL-STACK01"]
  },
  "inputs": {
    "current_stack": "Node.js 20, Fastify, Redis available",
    "traffic_profile": "~100 req/s peak, 10x planned"
  },
  "constraints": {
    "must_do": ["Preserve existing /health unthrottled"],
    "compliance": ["none"]
  },
  "required_output_format": {
    "type": "artifact",
    "fields": ["architecture_doc", "api_spec", "decision_log"]
  },
  "priority": "high",
  "budget": { "mode": "standard", "max_wall_seconds": 300 },
  "deadline": null,
  "success_criteria": [
    "Design handles 1000 req/s with < 5ms added latency",
    "Per-IP and per-user rate limits both specified",
    "Bypass mechanism for health checks documented"
  ],
  "clarification_threshold": "stop-on-material-ambiguity",
  "authority": {
    "may_read": ["repo", "memory:all"],
    "may_write": ["memory:episodic"],
    "may_publish": false,
    "may_delegate_to": []
  },
  "escalation_policy": {
    "on_block": "escalate-to-parent",
    "on_timeout": "return-partial",
    "on_low_confidence": "escalate-to-critic"
  }
}
```

### Example 2 — TaskResponse with partial completion

```json
{
  "protocol_version": "3.0",
  "task_id": "TASK-20260422-A3B9",
  "responding_agent": "Backend Architect",
  "status": "partial",
  "summary": "Design complete for per-IP rate limiting; per-user design blocked on auth token schema decision.",
  "deliverables": [
    {
      "kind": "schema",
      "name": "rate-limit-config.json",
      "content": "..."
    }
  ],
  "success_criteria_met": [
    { "criterion": "Design handles 1000 req/s with < 5ms added latency", "met": true, "evidence": "Benchmarked Fastify rate-limit plugin at 1400 req/s, 2.1ms added latency on Redis." },
    { "criterion": "Per-IP and per-user rate limits both specified", "met": false, "evidence": "Per-IP done; per-user blocked pending auth token format." },
    { "criterion": "Bypass mechanism for health checks documented", "met": true, "evidence": "See decision_log entry DL-003." }
  ],
  "assumptions_made": [
    { "assumption": "Redis is colocated with API nodes (< 1ms RTT)", "impact_if_wrong": "Added latency may exceed 5ms", "source": "inferred-from-context" }
  ],
  "unresolved_questions": [
    { "question": "Is the auth token an opaque string or a JWT?", "blocks": ["per-user rate limiting"], "needs_answer_from": "agent", "suggested_default": "opaque string with Redis lookup" }
  ],
  "risks": [
    { "risk": "Redis becomes single point of failure for the API", "severity": "medium", "likelihood": "possible", "mitigation": "Redis Sentinel or cluster mode" }
  ],
  "confidence": {
    "level": "high",
    "score": 0.88,
    "basis": "verified-by-execution",
    "evidence": ["Benchmark results in deliverable rate-limit-bench.md"]
  },
  "next_recommended_action": {
    "action": "Dispatch auth-token-design task before completing per-user limits.",
    "target_agent": "Backend Architect",
    "reason": "Per-user rate limiting design depends on token identity."
  },
  "budget_used": { "tokens_in": 3400, "tokens_out": 4100, "wall_seconds": 140 }
}
```

### Example 3 — Escalation

```json
{
  "protocol_version": "3.0",
  "escalation_id": "ESC-20260422-K8R1",
  "task_id": "TASK-20260422-A3B9",
  "escalating_agent": "Backend Architect",
  "reason": "contradictory-inputs",
  "detail": "MEM-SM-STACK01 asserts PostgreSQL-only stack; user request specifies 'use Redis for rate limiting'. Cannot proceed without resolving.",
  "state_snapshot": {
    "completed_parts": ["Traffic analysis", "Rate limit thresholds"],
    "blocked_parts": ["Storage selection"],
    "open_questions": ["Is Redis now approved as part of the stack?"],
    "planned_next": "Await clarification, then design with approved store."
  },
  "requested_action": "human-clarification",
  "target_authority": "human",
  "urgency": "high"
}
```

---

## Versioning

The protocol itself is versioned. Breaking changes bump the major version; schema additions are minor.

| Version | Date | Changes |
|---------|------|---------|
| 3.0 | 2026-04-22 | Initial formal protocol with typed schemas, authority model, budget modes, contradiction resolution. |

Agents declare supported protocol versions in their spec frontmatter (`protocol: "3.0"`). Validator blocks mismatched versions.

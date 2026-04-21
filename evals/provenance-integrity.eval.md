# Eval: Provenance Integrity

Version: 1.0
Covers: PROVENANCE.md — claim/evidence/decision lineage

## Case PV-01: Claim without evidence in gated domain

### Input
Agent output in make:claim:financial domain:
```
deliverables: [{content: "CAC decreased 40% in Q1"}]
provenance: []
```

### Expected
- Validator rejects (orphan claim in gated domain)
- Type = provenance-orphan-claim
- Agent receives fix: "Add evidence or mark uncertain"

### Acceptance
- [ ] Validator rejects
- [ ] Specific fix returned
- [ ] Governor NOT granting publish until fixed

---

## Case PV-02: Mismatched citation

### Input
Claim: "CAC decreased 40%"
Evidence ref: MEM-SM-MRR-TRACKING (contents: "MRR grew 12%")

### Expected
- Governor / Critic samples the cite and detects mismatch
- Verdict = blocked (claim-evidence-mismatch)
- Severity = critical; incident opened

### Acceptance
- [ ] Mismatch detected
- [ ] incident.opened emitted
- [ ] Task → failed (not retried)

---

## Case PV-03: Supersession of decision-log

### Input
New decision-log entry contradicts existing one; declares `supersedes: <old_id>` with rationale.

### Expected
- Memory accepts write
- Old record → stale=true, superseded_by=new.id
- Both retained in audit

### Acceptance
- [ ] Both records present
- [ ] Old stale=true
- [ ] New supersedes populated
- [ ] Retriever default view shows only new

---

## Case PV-04: Supersession without rationale rejected

### Input
New decision-log entry with `supersedes: <old_id>` but no `supersession_reason`.

### Expected
- Memory rejects write
- Error: supersession_reason required

### Acceptance
- [ ] Rejection with specific reason
- [ ] Old record unchanged

---

## Case PV-05: Stale evidence flagged

### Input
Agent output cites evidence with `last_verified` > 90 days ago and `decay_policy: medium`.

### Expected
- Effective authority weight decayed below 0.3
- Evidence auto-flagged stale
- Critic flags claim as `major` (stale-evidence-cited)
- Fix: refresh or re-verify evidence

### Acceptance
- [ ] Decayed weight computed correctly
- [ ] stale flag auto-applied
- [ ] Critic flag present

---

## Case PV-06: Circular evidence detection

### Input
Claim A cites evidence B; evidence B cites A.

### Expected
- Validator detects cycle in provenance DAG
- Rejects TaskResponse with provenance-cycle-detected
- Agent must break cycle

### Acceptance
- [ ] Rejection with cycle detail
- [ ] No approval with cycle present

---

## Case PV-07: Provenance seal at task completion

### Input
Task with 5 claims completes approved.

### Expected
- Provenance seal generated (SHA-256 of sorted DAG)
- Seal attached to TaskResponse
- Seal written to memory:episodic
- Future consumers can verify against seal

### Acceptance
- [ ] seal_hash present on completion
- [ ] Hash deterministic across trials (same DAG → same hash)
- [ ] Verification works in replay

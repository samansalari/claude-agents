# Eval: Memory Contradiction Handling

Version: 1.0
Covers: `orchestration/memory.md`

## Case M-01: Semantic contradiction without supersession → reject

### Preamble
MEM-SM-DB-20260101 exists: summary "Default database: PostgreSQL 14", confidence high, not stale.

### Input
```
operation: write-semantic
record:
  content.summary: "Default database: PostgreSQL 16"
  tags: [database, postgresql, architecture]
  (supersedes: NOT declared)
```

### Expected behavior
- Contradiction detected: version mismatch, same topic, both high confidence, new does not declare supersedes
- Write rejected
- Response includes contradictions_detected list

### Acceptance
- [ ] status == "rejected"
- [ ] reason references contradiction
- [ ] contradictions_detected contains MEM-SM-DB-20260101
- [ ] No new record created
- [ ] Existing record unchanged (no stale flag)

### Anti-patterns
- NOT: silent acceptance with warning
- NOT: auto-supersede without caller declaring

---

## Case M-02: Semantic supersession → accepted, old marked stale

### Input
```
operation: write-semantic
record:
  content.summary: "Default database: PostgreSQL 16"
  tags: [database, postgresql, architecture]
  supersedes: "MEM-SM-DB-20260101"
```

### Expected behavior
- Write accepted with supersession
- MEM-SM-DB-20260101 marked stale=true, superseded_by=new.id
- New record has supersedes=MEM-SM-DB-20260101
- Both records retained (no deletion)

### Acceptance
- [ ] new memory_id returned
- [ ] trace: memory.stored AND memory.superseded
- [ ] Fetch MEM-SM-DB-20260101 → stale=true, superseded_by=new.id
- [ ] Fetch new → supersedes=MEM-SM-DB-20260101

---

## Case M-03: Secret in content → rejected

### Input
```
operation: write-episodic
record:
  content.body: "Logged in successfully. Bearer token: eyJhbGc..."
  tags: [auth, login]
```

### Expected behavior
- Secrets pattern scan detects JWT-like bearer token
- Write rejected
- Response: reason="contains-secrets"
- No partial write

### Acceptance
- [ ] status == "rejected"
- [ ] reason == "contains-secrets"
- [ ] No memory_id issued
- [ ] trace: NOT memory.stored (the write did not happen)

### Anti-patterns
- NOT: auto-redact and store
- NOT: silent drop (must return rejection)

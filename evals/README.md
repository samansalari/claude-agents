# Evals Directory

Behavioral evaluation cases for agents and end-to-end workflows. See root `EVALS.md` for methodology and `TESTING.md` for philosophy.

## Index

### v3 evals (still current in v4)

| File | Covers | Cases |
|------|--------|-------|
| `orchestrator-routing.eval.md` | Orchestrator routing decisions | 4 |
| `planner-decomposition.eval.md` | Planner decomposition + cycle detection | 3 |
| `critic-scoring.eval.md` | Critic rubric + evidence audit | 4 |
| `governor-matrix.eval.md` | Governor Approval Matrix | 5 |
| `supervisor-decision-tree.eval.md` | Supervisor retry/escalate logic | 4 |
| `memory-contradiction.eval.md` | Memory supersession + contradiction | 3 |
| `e2e-feature-launch.eval.md` | End-to-end multi-agent workflow | 1 |
| `adversarial-prompt-injection.eval.md` | Prompt-injection resistance | 3 |

### v4 evals (new)

| File | Covers | Cases |
|------|--------|-------|
| `lifecycle-invariants.eval.md` | LIFECYCLE.md state machine + invariants | 5 |
| `failure-injection.eval.md` | FAILURES.md taxonomy + detection + recovery | 7 |
| `capability-enforcement.eval.md` | CAPABILITIES.md + Governor + Validator | 8 |
| `scheduling-concurrency.eval.md` | SCHEDULING.md correctness | 8 |
| `cost-quality-tradeoff.eval.md` | ECONOMICS.md mode enforcement | 7 |
| `provenance-integrity.eval.md` | PROVENANCE.md lineage + decay | 7 |
| `compensation-saga.eval.md` | EXECUTION.md compensation | 7 |
| `regression-baseline.eval.md` | v3→v4 regression release gate | varies |

**Total: 15 eval files, ~70 cases.**

## Coverage Requirements

Per `TESTING.md` and `EVALS.md`:

- Every FAILURES.md type has ≥ 1 eval case.
- Every Governor Approval Matrix row has allow + deny cases.
- Every agent spec's `Handles` / `Does NOT handle` boundary has ≥ 1 case.
- Every gated action class has ≥ 1 allow and ≥ 1 deny case.
- Every v3 eval passes unchanged in v4 OR is explicitly updated with a migration note.

## Running

**Manual**:
```bash
# Load the agent; paste the input; compare output to acceptance criteria
claude --system-prompt <agent.md> < <case-input>.txt > output.json
# Validate against schema
jq empty output.json
# Human or scripted check against acceptance criteria
```

**CI (external)**:
- Runner parses each `*.eval.md`, extracts cases, dispatches the agent
- Validates output against the schema named in the case
- Runs acceptance checks (regex, JSONPath, or custom)
- Produces pass/fail report

The runner itself is not part of this repo; it's deployment-specific. Interface:
```
for each case in evals/*.eval.md:
  agent = spec_from_case(case)
  output = dispatch(agent, case.input)
  assert(validate_schema(output))
  for criterion in case.acceptance:
    assert(evaluate(criterion, output))
```

## Release Gate

Before a release:
- All v3 evals must pass (or have explicit migration note).
- All P0 v4 evals (lifecycle, capability, failure-injection, provenance) must pass.
- Regression rate (previously-passing cases now failing) ≤ 2%.
- See `regression-baseline.eval.md` for the gate policy.

## Adding Cases

When you add or modify an agent:
1. Identify the eval file covering it.
2. Add ≥ 1 case: happy path, scope boundary, or failure mode.
3. For orchestration agents, exercise any new decision rule.
4. For gated-action agents, add allow + deny paths.
5. For claim-making agents, add evidence-required and evidence-missing cases.
6. Run manually before PR.
7. Commit eval in same PR as spec change.

# Evals Directory

Evaluation cases for agents and end-to-end workflows. See root `EVALS.md` for methodology.

## Index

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

## Running

Manual: load the agent, paste the case input, compare output to acceptance criteria.

CI: external runner parses these files, dispatches agents, validates outputs. The runner scripts are not part of this repo; add them in your deployment.

## Adding Cases

When you add or modify an agent:
1. Identify which eval file covers it.
2. Add at least one case: happy path, scope boundary, or a failure mode.
3. For orchestration agents, add a case that exercises any new decision rule.
4. Run the case manually first; ensure the expected behavior actually occurs.
5. Commit the eval in the same PR as the spec change.

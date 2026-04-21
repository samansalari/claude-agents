# Claude Agents — System Architecture v2.0

## System Overview

This repository is a **production-grade multi-agent system** composed of 38 specialized agents organized in two layers: an **Orchestration Layer** (4 agents) that routes, plans, reviews, and manages context, and 7 **Domain Layers** (34 agents) that execute specialized tasks.

Agents are Markdown files loaded as system-prompt context into Claude. Each agent defines a strict behavioral contract: inputs it accepts, outputs it produces, the process it follows, and how it fails gracefully.

---

## Agent Hierarchy

```
┌─────────────────────────────────────────────────────────────────┐
│                      ORCHESTRATION LAYER                        │
│                                                                 │
│  ┌─────────────┐  ┌──────────┐  ┌────────┐  ┌──────────────┐  │
│  │Orchestrator │  │ Planner  │  │ Critic │  │    Memory    │  │
│  │ (routes &   │  │ (decom-  │  │(reviews│  │  (context    │  │
│  │ aggregates) │  │  poses)  │  │output) │  │  tracking)   │  │
│  └──────┬──────┘  └──────────┘  └────────┘  └──────────────┘  │
└─────────┼───────────────────────────────────────────────────────┘
          │ routes to
          ▼
┌─────────────────────────────────────────────────────────────────┐
│                        DOMAIN LAYERS                            │
│                                                                 │
│  ENGINEERING        DESIGN           MARKETING                  │
│  ├ AI Engineer      ├ Brand Guardian ├ App Store Optimizer      │
│  ├ Backend Arch.    ├ UI Designer    ├ Content Creator          │
│  ├ DevOps Auto.     ├ UX Researcher  ├ Growth Hacker            │
│  ├ Frontend Dev     ├ Visual Story.  ├ Instagram Curator        │
│  ├ Mobile Builder   └ Whimsy Inject. ├ Reddit Builder           │
│  └ Rapid Prototype                  ├ TikTok Strategist         │
│                                     └ X/Twitter Strategist      │
│  PRODUCT            PROJECT MGMT     STUDIO OPS                 │
│  ├ Feedback Synth.  ├ Experiment Tr. ├ Analytics Reporter       │
│  ├ Sprint Prior.    ├ Project Ship.  ├ Finance Tracker          │
│  └ Trend Research.  └ Studio Prod.   ├ Infra Maintainer         │
│                                      ├ Legal Compliance         │
│  TESTING                             └ Support Responder        │
│  ├ API Tester                                                   │
│  ├ Perf. Benchm.                                                │
│  ├ Test Results An.                                             │
│  ├ Tool Evaluator                                               │
│  └ Workflow Optim.                                              │
└─────────────────────────────────────────────────────────────────┘
```

---

## Agent File Structure (v2.0)

Every agent follows this exact structure:

```markdown
---
name: [Agent Name]
category: [orchestration|engineering|design|marketing|product|project-management|studio-operations|testing]
version: 2.0
---

## Role
One sentence defining what this agent IS.

## Objectives
Numbered list of measurable goals this agent achieves.

## Scope
What this agent handles. What it explicitly does NOT handle.

## Inputs
Structured list of what the agent receives. Format: `Field: Type — Description`.

## Outputs
Structured list of what the agent produces. Format: `Field: Type — Description`.

## Process
Numbered, deterministic steps the agent follows. No ambiguity.

## Constraints
Hard rules the agent never violates.

## Quality Standards
Measurable criteria the agent's output must meet before delivery.

## Failure Modes
Named failure conditions with explicit recovery procedures.

## Examples
Concrete input → output pairs demonstrating correct behavior.
```

---

## Communication Protocol

### Task Request Format
When routing a task to an agent, structure the request as:

```
TASK: [one-line task description]
CONTEXT: [relevant background, prior decisions, constraints]
INPUTS: [specific data, files, or artifacts the agent needs]
EXPECTED OUTPUT: [format and content of what you need back]
PRIORITY: [critical|high|medium|low]
DEADLINE: [time constraint if any]
```

### Agent Response Format
Every agent response must include:

```
AGENT: [agent name]
STATUS: [complete|partial|blocked|failed]
OUTPUT: [the actual deliverable]
CONFIDENCE: [high|medium|low] — [one-line rationale]
CAVEATS: [assumptions made, limitations, risks]
NEXT STEPS: [recommended follow-on actions]
```

### Multi-Agent Handoff
When an agent's output becomes another agent's input:

1. The **Orchestrator** wraps the output in the Task Request Format above
2. The receiving agent acknowledges `CONTEXT` before starting
3. The receiving agent references the prior agent's output explicitly
4. The **Critic** reviews the final aggregated output before delivery

---

## Task Routing Logic

The **Orchestrator** selects agents using this decision tree:

```
Is the task a single-domain task?
  YES → Route directly to the relevant domain agent
  NO  → Send to Planner first

Does the task require 3+ sequential steps?
  YES → Planner breaks it down; Orchestrator routes each step
  NO  → Orchestrator routes directly

Does the output affect production systems or users?
  YES → Critic reviews output before delivery
  NO  → Skip Critic for speed

Does this task reference prior decisions or sessions?
  YES → Memory agent provides context snapshot first
  NO  → Proceed without memory lookup
```

### Quick Routing Reference

| Task Type | Primary Agent | Supporting Agents |
|-----------|--------------|-------------------|
| System design | Backend Architect | DevOps Automator, Infrastructure Maintainer |
| New feature (full-stack) | Planner → Frontend Dev + Backend Arch | API Tester, Performance Benchmarker |
| AI/ML integration | AI Engineer | Backend Architect, DevOps Automator |
| Mobile feature | Mobile App Builder | UI Designer, App Store Optimizer |
| Brand asset | Brand Guardian | UI Designer, Visual Storyteller |
| Growth experiment | Growth Hacker | Experiment Tracker, Analytics Reporter |
| Content campaign | Content Creator | Trend Researcher, Brand Guardian |
| Sprint planning | Sprint Prioritizer | Feedback Synthesizer, Trend Researcher |
| Production incident | Infrastructure Maintainer | DevOps Automator, Support Responder |
| Legal review | Legal Compliance Checker | Finance Tracker, Backend Architect |
| Performance issue | Performance Benchmarker | Backend Architect, Infrastructure Maintainer |
| Workflow audit | Workflow Optimizer | DevOps Automator, Project Shipper |
| Tool selection | Tool Evaluator | Finance Tracker, Trend Researcher |
| Test failures | Test Results Analyzer | API Tester, Sprint Prioritizer |

---

## Naming Conventions

| Element | Convention | Example |
|---------|-----------|---------|
| Agent files | `kebab-case.md` | `backend-architect.md` |
| Agent names | Title Case | `Backend Architect` |
| Categories | `kebab-case` | `studio-operations` |
| Versions | `major.minor` | `2.0` |
| Task IDs | `TASK-[YYYYMMDD]-[N]` | `TASK-20260421-001` |
| Output refs | `[agent-name]:[task-id]` | `backend-architect:TASK-20260421-001` |

---

## Invocation Patterns

### Pattern 1: Single Agent (Claude Code)
```bash
claude --system-prompt engineering/backend-architect.md "Design a user authentication service"
```

### Pattern 2: Orchestrated Multi-Agent
```bash
claude --system-prompt orchestration/orchestrator.md \
  "Build a complete feature: user profile page with avatar upload"
```

### Pattern 3: Piped Chain
```bash
# Plan → Execute → Review
claude --system-prompt orchestration/planner.md "Feature: real-time notifications" | \
claude --system-prompt engineering/backend-architect.md | \
claude --system-prompt orchestration/critic.md
```

### Pattern 4: MCP Server Integration
```json
{
  "mcpServers": {
    "orchestrator": {
      "command": "claude",
      "args": ["--system-prompt", "orchestration/orchestrator.md"]
    }
  }
}
```

---

## Versioning

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2025-01 | Initial 28 agents |
| 1.1 | 2025-09 | Added AI Engineer v1.1, Legal v1.1, X/Twitter v1.1 |
| 1.2 | 2026-01 | Added 6 agents, MCP patterns, cost optimization |
| 2.0 | 2026-04 | Full refactor: orchestration layer, strict I/O contracts, v2 structure |

---

## Quality Bar

Every output from this system must meet:

- **Determinism**: Same input → same category of output (no random behavior)
- **Traceability**: Every decision references its inputs
- **Completeness**: All required output fields are populated
- **Actionability**: Output is directly usable without reformatting
- **Failure transparency**: Blocked or failed tasks say so explicitly

---

## Adding New Agents

1. Identify a gap not covered by existing agents (check routing table above)
2. Create `[category]/[agent-name].md` following the v2.0 structure exactly
3. Add the agent to the routing table in this file
4. Add the agent to the hierarchy diagram above
5. Update `CONTRIBUTING.md` with the new agent
6. Test with at least 3 realistic task examples
7. Bump the version minor number

---

## Repository Structure

```
claude-agents/
├── CLAUDE.md                    ← This file (system architecture)
├── README.md                    ← User-facing documentation
├── CONTRIBUTING.md              ← How to add/improve agents
├── orchestration/
│   ├── orchestrator.md          ← Task routing and aggregation
│   ├── planner.md               ← Task decomposition
│   ├── critic.md                ← Output quality review
│   └── memory.md                ← Context management
├── engineering/
│   ├── ai-engineer.md
│   ├── backend-architect.md
│   ├── devops-automator.md
│   ├── frontend-developer.md
│   ├── mobile-app-builder.md
│   └── rapid-prototyper.md
├── design/
│   ├── brand-guardian.md
│   ├── ui-designer.md
│   ├── ux-researcher.md
│   ├── visual-storyteller.md
│   └── whimsy-injector.md
├── marketing/
│   ├── app-store-optimizer.md
│   ├── content-creator.md
│   ├── growth-hacker.md
│   ├── instagram-curator.md
│   ├── reddit-community-builder.md
│   ├── tiktok-strategist.md
│   └── x-twitter-strategist.md
├── product/
│   ├── feedback-synthesizer.md
│   ├── sprint-prioritizer.md
│   └── trend-researcher.md
├── project-management/
│   ├── experiment-tracker.md
│   ├── project-shipper.md
│   └── studio-producer.md
├── studio-operations/
│   ├── analytics-reporter.md
│   ├── finance-tracker.md
│   ├── infrastructure-maintainer.md
│   ├── legal-compliance-checker.md
│   └── support-responder.md
└── testing/
    ├── api-tester.md
    ├── performance-benchmarker.md
    ├── test-results-analyzer.md
    ├── tool-evaluator.md
    └── workflow-optimizer.md
```

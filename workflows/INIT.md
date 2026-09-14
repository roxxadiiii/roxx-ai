---
name: roadmap-planning
argument-hint: "[project and planning horizon]"
description: Plan a build-ready project roadmap across scoping, deliverable definition, prioritization, sequencing, and guardrail lock-in. Use at the start of any project to turn an idea into a phased, executable plan with exit criteria, dependencies, and review gates.
intent: >-
  Guide the planning of any software project by orchestrating scoping, deliverable definition, prioritization, sequencing, and guardrail setup into a structured process. Use this to move from a vague idea or a pile of feature requests to a cohesive, outcome-driven roadmap that a coding agent or human team can execute phase by phase—with hard exit criteria, explicit dependencies, rollback plans, and review gates at every step. Avoids "feature factory" roadmaps that list tasks without outcomes, or "big bang" roadmaps that try to build everything at once.
type: workflow
theme: project-planning
best_for:
  - "Starting a new project and needing a build-ready plan"
  - "Turning an idea into phases with hard exit criteria"
  - "Planning work a coding agent will execute, not a slide deck"
scenarios:
  - "I have a project idea and need a phased roadmap with test gates before I write any code"
  - "I'm starting a 3-month build and need to sequence work across multiple components"
estimated_time: "45-90 min"
---

## Purpose
Guide the planning of any software project by orchestrating scoping, deliverable definition, prioritization, sequencing, and guardrail setup into a structured process. Use this to move from a vague idea or a pile of feature requests to a cohesive, outcome-driven roadmap that a coding agent or human team can execute phase by phase—with hard exit criteria, explicit dependencies, rollback plans, and review gates at every step.

This is not a Gantt chart and not a slide deck. It is an executable plan that produces a `roadmap.md` file: what you're building, why it matters, how you'll know each phase is done, and what blocks what.

The output of this skill is the starting point of the project. It exists to make the project **ready to build**. If the roadmap can't tell an agent exactly when a phase is complete and what to touch, it isn't detailed enough.

## Input

**Works best with:** The project and planning horizon (next quarter, next 3 months).
**Also useful:** Goals/OKRs, the candidate deliverable list, team or agent capacity, stack/version constraints, and known pressures (deadlines, dependencies, external blockers).

Anything supplied with the invocation itself — text after the skill name, a pasted context dump, or an appended `ARGUMENTS:` line — counts as answers already given. Use it and skip whatever it covers; don't re-ask.

**Arriving empty-handed? That works too.** The workflow starts by establishing project context, then moves through deliverable definition, prioritization, sequencing, and guardrail lock-in.

**Example invocation:** `Plan a 2-quarter roadmap for a CLI tool: goal is X, stack is Rust, 12 candidate features.`

## Key Concepts

### What is Build-Ready Roadmap Planning?

Roadmap planning is the process of:
1. **Gathering inputs** — Goals, user problems, technical constraints, external pressures
2. **Defining deliverables** — Epics with clear hypotheses and success metrics
3. **Prioritizing** — Rank deliverables by impact, effort, strategic fit
4. **Sequencing** — Organize into phases with logical dependencies and exit criteria
5. **Locking guardrails** — Spec, tests, CI, review gates before building

### Types of Roadmaps

**Now/Next/Later Roadmap:**
- **Now:** Current phase (committed)
- **Next:** Following phase (high confidence)
- **Later:** Future exploration (low confidence)
- **Best for:** Agile work, uncertainty, continuous discovery

**Theme-Based Roadmap:**
- Organize by strategic themes (e.g., "Core," "Integrations," "Performance")
- **Best for:** Communicating strategic intent

**Timeline Roadmap (Phases/Quarters) — DEFAULT:**
- Phase 1: Epics A, B; Phase 2: Epics C, D; Phase 3: Epics E, F
- **Best for:** Build execution, dependency planning, agent handoff

**Feature-Based Roadmap (Anti-Pattern):**
- Lists features without context (e.g., "Dark mode," "SSO," "Advanced reporting")
- **Why it fails:** No strategic narrative, no exit criteria, no dependencies

### Granularity Contract (READ THIS FIRST)

A roadmap is only useful if each phase is **specific enough to execute without guessing**. This skill enforces a "needle in a haystack" standard:

For every phase and epic, the generated `roadmap.md` MUST include:
- **Exit criteria** — observable, testable conditions that prove the phase is done
- **Touch points** — exact files, modules, schemas, configs that will be created or changed
- **Commands** — exact commands to build, test, lint, and verify
- **Dependencies** — what must exist before this phase starts
- **Blocks** — what cannot start until this phase completes
- **Rollback** — how to undo the phase if it fails
- **Risk/unknown** — open questions that must be resolved before the phase starts
- **Review gate** — diff size limit, reviewer count, CI requirements
- **Compute note** — expected review/validation effort

If any of these are missing or vague ("build the thing"), the roadmap is not done. Rewrite that phase.

### Why This Works
- **Outcome-driven:** Ties deliverables to outcomes
- **Build-ready:** Every phase has an exit gate
- **Agent-friendly:** Coding agents get exact touch points and commands
- **Reviewable:** Small phases, small diffs, small blast radius
- **Honest:** Pressure, risks, and unknowns are named, not hidden

### Anti-Patterns (What This Is NOT)
- **Not a commitment:** Roadmaps are strategic plans, not contracts
- **Not a feature list:** Roadmaps frame problems and outcomes, not just solutions
- **Not waterfall:** Roadmaps evolve as you learn
- **Not vague:** "Improve performance" is not a phase. "Reduce p95 from 800ms to 200ms on /search, tested by X" is.

### When to Use This
- Starting a new project
- Reframing an existing plan that lacks exit criteria
- Handing work to a coding agent (the roadmap IS the brief)
- Any time a project is about to enter build and the plan is hand-wavy

### When NOT to Use This
- For tactical sprint planning (use a backlog instead)
- When strategy is unclear (define goals first)
- When the project is a one-file script (overkill)

---

### Facilitation Source of Truth

When running this workflow as a guided conversation, use [`workshop-facilitation`](../workshop-facilitation/SKILL.md) as the interaction protocol.

It defines:
- session heads-up + entry mode (Guided, Context dump, Best guess)
- one-question turns with plain-language prompts
- progress labels (for example, Context Qx/8 and Scoring Qx/5)
- interruption handling and pause/resume behavior
- numbered recommendations at decision points
- quick-select numbered response options for regular questions (include `Other (specify)` when useful)

This file defines the workflow sequence and domain-specific outputs. If there is a conflict, follow this file's workflow logic.

## Application

Use `template.md` for the full fill-in structure.

This workflow orchestrates **5 phases** over **1-2 weeks**, using multiple component and interactive skills.

---

## Phase 1: Define the Project (Day 1-2)

**Goal:** Collect goals, user problems, technical constraints, and external pressures.

### Activities

**1. Review Goals (OKRs, Objectives)**
- **Source:** Project brief, personal objectives, business goals
- **Questions:**
  - What are the top 3 priorities for this project?
  - What outcomes must we move? (revenue, retention, activation, efficiency, learning)
  - Are there strategic bets? (new markets, new capabilities)
- **Output:** 3-5 outcomes to optimize for

**2. Review User Problems**
- **Source:** User interviews, support tickets, NPS feedback, churn surveys, your own pain
- **Questions:**
  - What are the top 3-5 user pain points?
  - Which problems affect the most users?
  - Which problems have the highest intensity?
- **Output:** 3-5 validated problems

**3. Review Technical Constraints & Opportunities**
- **Source:** Stack decisions, version constraints, tech debt
- **Questions:**
  - Are there technical blockers? (scaling, performance, security)
  - Are there enabling investments? (platform upgrades, API rewrites)
  - What versions are pinned? (do not let an LLM pick stale versions)
- **Output:** List of technical investments required

**4. Review External Pressures**
- **Source:** Deadlines, dependencies on other teams, compliance, external commitments
- **Questions:**
  - What has a hard date? What slips if we're late?
  - What depends on us? What do we depend on?
  - What will block merge or release? (CI, security review, legal)
- **Output:** List of pressures that constrain sequencing

### Outputs from Phase 1

- **Goals:** 3-5 outcomes
- **User problems:** 3-5 validated pain points
- **Technical investments:** Stack/tech debt items
- **Pressures:** Hard dates, dependencies, blockers

---

## Phase 2: Define Deliverables (Day 3-4)

**Goal:** Turn inputs into epics with hypotheses, success metrics, and effort estimates.

### Activities

**1. Define Epic Hypotheses**
- **Use:** `skills/epic-hypothesis/SKILL.md` (component)
- **For each deliverable:** Write hypothesis statement
- **Format:** "We believe that [building X] for [persona] will achieve [outcome] because [assumption]."
- **Participants:** Planner
- **Duration:** 60 minutes per epic
- **Output:** 10-15 epic hypotheses

**Example Epics (CLI Tool):**

```
Epic 1: Guided Init
Hypothesis: We believe that adding an interactive `tool init` wizard for first-time users will increase successful setup from 40% to 80% because users currently drop off due to missing config.

Success Metric: % of users who complete setup within 10 min
Target: 40% → 80%

Epic 2: Plugin System
Hypothesis: We believe that a plugin API will increase third-party extensions from 0 to 5 within a quarter because power users want to extend without forking.

Success Metric: Third-party plugins published
Target: 0 → 5

Epic 3: Performance on Large Repos
Hypothesis: We believe that incremental indexing will reduce p95 scan time from 30s to 3s on 100k-file repos because full re-scan is the current bottleneck.

Success Metric: p95 scan time on 100k-file repo
Target: 30s → 3s
```

**2. Estimate Effort (T-Shirt Sizing)**
- **Participants:** Planner + engineering lead (or agent)
- **Duration:** 90 minutes
- **Method:**
  - **Small (S):** 1-2 weeks (1-2 engineers)
  - **Medium (M):** 3-4 weeks (2-3 engineers)
  - **Large (L):** 2-3 months (3-5 engineers)
  - **Extra Large (XL):** 3+ months (5+ engineers)
- **Output:** Effort estimate per epic

**3. Map to Outcomes**
- **For each epic:** Tag with primary outcome
- **Example:**
  - Epic 1 (Guided Init) → Activation
  - Epic 2 (Plugin System) → Ecosystem
  - Epic 3 (Performance) → Retention

### Outputs from Phase 2

- **10-15 epics:** Each with hypothesis, success metric, effort estimate
- **Outcome mapping:** Which epics drive which goals

---

## Phase 3: Prioritize Deliverables (Day 5)

**Goal:** Rank epics by impact, effort, and strategic fit.

### Activities

**1. Choose Prioritization Framework**
- **Use:** `skills/prioritization-advisor/SKILL.md` (interactive)
- **Default:** RICE
- **Participants:** Planner
- **Duration:** 30 minutes
- **Output:** Recommended framework (RICE, ICE, Value/Effort, etc.)

**2. Score Epics**
- **Participants:** Planner, engineering lead
- **Duration:** 120 minutes
- **Method:** Apply framework to all epics
- **Example (RICE scoring):**

| Epic | Reach | Impact | Confidence | Effort | RICE Score |
|------|-------|--------|------------|--------|------------|
| Guided Init | 10,000 users | 3 (massive) | 80% | 1 month | 24,000 |
| Plugin System | 500 users | 3 (massive) | 90% | 2 months | 675 |
| Performance | 5,000 users | 2 (high) | 60% | 3 months | 2,000 |
| Advanced Reporting | 2,000 users | 2 (high) | 50% | 2 months | 1,000 |

**3. Adjust for Strategic Fit**
- **Review scores:** Do they align with goals?
- **Strategic overrides:** Promote epics that align with strategic bets (even if score is lower)
- **Example:** Plugin System scores lower, but it's critical for the ecosystem bet → boost priority

### Outputs from Phase 3

- **Ranked backlog:** Epics sorted by priority (RICE score + strategic adjustments)
- **Top 10 epics:** Highest-priority deliverables for roadmap

---

## Phase 4: Sequence into Build Phases (Day 6-7)

**Goal:** Organize epics into phases with logical dependencies, exit criteria, and rollback plans.

### Activities

**1. Map Dependencies**
- **Questions:**
  - Does Epic B depend on Epic A? (e.g., "Advanced Reporting" requires "Data Pipeline")
  - Are there technical blockers? (e.g., "Mobile App" requires "API Redesign")
- **Output:** Dependency graph (Epic A → Epic B → Epic C)

**2. Sequence by Phase (Timeline)**
- **Phase 1:** Top 3-5 epics, no dependencies
- **Phase 2:** Next 3-5 epics, may depend on Phase 1 completion
- **Phase 3+:** Remaining epics, lower confidence

**Example Roadmap (Timeline-Based) — DEFAULT:**

```
Phase 1 (Month 1) — Foundation:
├─ Guided Init (Activation)
├─ Config Schema (Enabler)
└─ Test Harness Setup (Enabler)

Phase 2 (Month 2) — Core:
├─ Plugin System (Ecosystem) [depends on Config Schema]
├─ CLI UX Refresh (Activation)
└─ CI Security Scans (Guardrail)

Phase 3 (Month 3) — Scale:
├─ Performance on Large Repos (Retention) [depends on Test Harness]
├─ Docs Site (Ecosystem)
└─ Telemetry Opt-In (Learning)

Phase 4 (Month 4+) — Exploration:
├─ Marketplace
└─ Enterprise SSO
```

**Alternative: Now/Next/Later Roadmap**

```
NOW (Current Phase):
- Guided Init
- Config Schema
- Test Harness Setup

NEXT (Following Phase):
- Plugin System
- CLI UX Refresh
- CI Security Scans

LATER (Future):
- Performance
- Docs Site
- Marketplace
```

**3. Write Exit Criteria + Build Details Per Phase**
For every phase, write the Granularity Contract block (see Key Concepts). If you can't fill a field, the phase isn't ready.

**4. Validate with Engineering (or Agent)**
- **Participants:** Planner + engineering lead
- **Questions:**
  - Is sequencing realistic? (capacity, dependencies)
  - Are there hidden technical blockers?
  - Do we need to adjust scope?
- **Output:** Validated roadmap sequence

### Outputs from Phase 4

- **Sequenced roadmap:** Epics organized by Phase 1, Phase 2, Phase 3
- **Dependency map:** What depends on what
- **Exit criteria:** Per phase, observable and testable
- **Capacity check:** Engineering agrees sequence is feasible

---

## Phase 5: Lock Guardrails (Week 2)

**Goal:** Before build starts, lock spec, tests, CI, and review gates. The roadmap is not done until guardrails exist.

### Activities

**1. Write the Guardrails Block**
- **Contents:**
  - Pinned versions (language, deps, tools)
  - Required commands (build, test, lint, format)
  - Non-goals (explicit)
  - Pointer to `AGENTS.md` or equivalent global instructions
- **Participants:** Planner
- **Duration:** 1-2 hours
- **Output:** Guardrails block at top of `roadmap.md`

**2. Write or Link the Spec**
- **Contents:**
  - Problem, users, required behavior, architecture, security/privacy, supported versions, non-goals, acceptance criteria
- **File:** `SPEC.md`
- **Output:** Spec file exists and is referenced from `roadmap.md`

**3. Define the Test Harness**
- **Contents:**
  - Unit tests, integration tests, smoke tests, build checks, screenshots/manual checks
  - Exact commands
- **File:** section in `roadmap.md` + repo scripts
- **Output:** Every phase has a "how we know it worked" section

**4. Define Review Gates**
- **Contents:**
  - Diff size limit per phase
  - Reviewer requirements (human + independent AI, fresh context)
  - CI checks required before merge
- **Output:** Review gate checklist per phase

**5. Define Rollback Per Phase**
- **Contents:**
  - How to undo the phase (revert commit, migration rollback, feature flag)
- **Output:** Rollback note per phase

**6. Sign Off**
- **Participants:** Planner
- **Output:** Roadmap v1.0 locked; build can start

### Outputs from Phase 5

- **Guardrails block:** Versions, commands, non-goals
- **Spec:** `SPEC.md` written or linked
- **Test harness plan:** Commands per phase
- **Review gates:** Per phase
- **Rollback plan:** Per phase
- **Published roadmap:** `roadmap.md` accessible to team/agent

---

## Complete Workflow: End-to-End Summary

```
Week 1:
├─ Day 1-2: Define the Project
│  ├─ Review goals
│  ├─ Review user problems
│  ├─ Review technical constraints
│  └─ Review external pressures
│
├─ Day 3-4: Define Deliverables
│  ├─ skills/epic-hypothesis/SKILL.md (60 min per epic)
│  ├─ Estimate effort (90 min)
│  └─ Map to outcomes
│
├─ Day 5: Prioritize Deliverables
│  ├─ skills/prioritization-advisor/SKILL.md (30 min)
│  ├─ Score epics (120 min)
│  └─ Adjust for strategic fit
│
└─ Day 6-7: Sequence into Build Phases
   ├─ Map dependencies
   ├─ Sequence by phase
   ├─ Write exit criteria + touch points
   └─ Validate with engineering

Week 2:
└─ Lock Guardrails
   ├─ Guardrails block (versions, commands, non-goals)
   ├─ SPEC.md
   ├─ Test harness plan
   ├─ Review gates
   ├─ Rollback plans
   └─ Publish roadmap.md
```

**Total Time Investment:**
- **Fast track:** 1 week (existing epics, quick alignment)
- **Typical:** 1.5-2 weeks (define epics, review)

---

## Examples

See `examples/sample.md` for full roadmap examples.

Mini example excerpt:

```markdown
Now: Guided init (activation +40%)
Next: Plugin system (ecosystem)
Later: Performance (p95 30s → 3s)
```

## Common Pitfalls

### Pitfall 1: Feature-Driven Roadmap (No Outcomes)
**Symptom:** Roadmap lists features ("Dark mode," "SSO," "Advanced filters") with no context

**Consequence:** No strategic clarity, no way to know if it worked

**Fix:** Frame epics as hypotheses with success metrics (not just feature names)

---

### Pitfall 2: Prioritizing by HiPPO (Highest Paid Person's Opinion)
**Symptom:** One person dictates roadmap, no data-driven prioritization

**Consequence:** Build wrong things, ignore real problems

**Fix:** Use prioritization framework (RICE, ICE) to transparently score epics

---

### Pitfall 3: Roadmap as Commitment (Waterfall Thinking)
**Symptom:** Roadmap treated as contract, no flexibility to adjust

**Consequence:** Can't pivot when you learn new information

**Fix:** Communicate roadmap as "strategic plan, subject to change based on learning"

---

### Pitfall 4: No Dependencies Mapped
**Symptom:** Sequence epics without checking technical dependencies

**Consequence:** Phase 2 blocked because Phase 1 dependency didn't finish

**Fix:** Map dependencies explicitly in Phase 4, validate with engineering

---

### Pitfall 5: No Exit Criteria (Vague Phases)
**Symptom:** Phase says "build authentication" with no test or definition of done

**Consequence:** Agent declares victory early; you discover gaps late

**Fix:** Apply the Granularity Contract. Every phase gets exit criteria, touch points, commands, rollback.

---

### Pitfall 6: Giant Phase (Big Bang)
**Symptom:** One phase covers a whole subsystem

**Consequence:** Diff too big to review; bugs hide; rollback is impossible

**Fix:** Split into small phases, each producing a runnable/testable increment

---

### Pitfall 7: No Test Harness Before Build
**Symptom:** Start writing features before tests exist

**Consequence:** Can't tell whether a change worked; uncertainty compounds

**Fix:** Build the test harness in Phase 1 (as an enabler epic)

---

### Pitfall 8: Agent Grades Its Own Work
**Symptom:** Same session that wrote the code reviews it

**Consequence:** Missed edge cases, false confidence

**Fix:** Independent review with fresh context; human merge gate

---

### Pitfall 9: No Pressure Named
**Symptom:** Roadmap hides deadlines, external dependencies, and blockers

**Consequence:** Surprises mid-build; sequencing breaks

**Fix:** Name pressures in Phase 1 and reflect them in Phase 4 sequencing

---

## References

### Related Skills (Orchestrated by This Workflow)

**Phase 2:**
- `skills/epic-hypothesis/SKILL.md` (component)

**Phase 3:**
- `skills/prioritization-advisor/SKILL.md` (interactive)

**Phase 4:**
- (Dependencies mapped manually, no specific skill)

**Phase 5:**
- (Guardrails and spec written manually, no specific skill)

**Optional/Related:**
- `skills/product-strategy-session/SKILL.md` (workflow) — Run before roadmap planning to establish strategy
- `skills/discovery-process/SKILL.md` (workflow) — Provides user problem inputs for Phase 1

### External Frameworks
- Bruce McCarthy, *Product Roadmaps Relaunched* (2017) — Outcome-driven roadmaps
- C. Todd Lombardo, *Product Roadmaps Relaunched* (2017) — Now/Next/Later framework
- Intercom, "RICE Prioritization" (2016) — Prioritization framework
- The article "My AI Coding Workflow That Actually Works" — guardrails, small phases, manual gates

---

**Skill type:** Workflow
**Suggested filename:** `init.md`
**Suggested placement:** project root
**Dependencies:** Orchestrates `skills/epic-hypothesis/SKILL.md`, `skills/prioritization-advisor/SKILL.md`, plus manual activities

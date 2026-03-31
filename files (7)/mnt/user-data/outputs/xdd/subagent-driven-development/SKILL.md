# Subagent-Driven Development

> Use when executing BDD implementation plans with independent scenario tasks.
> Dispatches fresh subagent per scenario task, with two-stage review:
> scenario compliance first, then code quality.
> If you were dispatched as a subagent, skip this skill — you ARE the subagent.

---

## Core Principle

**Fresh subagent per scenario task + two-stage review (scenario compliance then quality) = high quality, fast iteration.**

You are the COORDINATOR. You do not implement. You dispatch, review, and manage.

---

## Activation

Announce: "I'm using subagent-driven-development to execute this plan."

This skill activates when:
- A BDD implementation plan exists with pending tasks
- A Ralph Loop iteration enters the WORK phase
- A human says "implement the scenarios" or "execute the plan"

---

## Process Flow

```dot
digraph process {
    rankdir=TB;

    "Read plan, extract all tasks, create TodoWrite" [shape=box];
    "Read plan, extract all tasks, create TodoWrite" ->
        "Dispatch implementer subagent (./implementer-prompt.md)" ;

    subgraph cluster_per_task {
        label="Per Scenario Task";

        "Dispatch implementer subagent (./implementer-prompt.md)" [shape=box];
        "Implementer subagent asks questions?" [shape=diamond];
        "Answer questions, provide context" [shape=box];
        "Implementer runs BDD cycle: RED → GREEN → REFACTOR → commit" [shape=box];

        "Dispatch scenario reviewer subagent (./scenario-reviewer-prompt.md)" [shape=box];
        "Scenario reviewer: scenario matches spec?" [shape=diamond];
        "Implementer fixes scenario gaps" [shape=box];

        "Dispatch code quality reviewer subagent (./quality-reviewer-prompt.md)" [shape=box];
        "Code quality reviewer approves?" [shape=diamond];
        "Implementer fixes quality issues" [shape=box];

        "Mark task complete, tag @status-done in .feature" [shape=box];

        "Dispatch implementer subagent (./implementer-prompt.md)" ->
            "Implementer subagent asks questions?";
        "Implementer subagent asks questions?" ->
            "Answer questions, provide context" [label="yes"];
        "Answer questions, provide context" ->
            "Implementer runs BDD cycle: RED → GREEN → REFACTOR → commit";
        "Implementer subagent asks questions?" ->
            "Implementer runs BDD cycle: RED → GREEN → REFACTOR → commit" [label="no"];

        "Implementer runs BDD cycle: RED → GREEN → REFACTOR → commit" ->
            "Dispatch scenario reviewer subagent (./scenario-reviewer-prompt.md)";

        "Dispatch scenario reviewer subagent (./scenario-reviewer-prompt.md)" ->
            "Scenario reviewer: scenario matches spec?" ;
        "Scenario reviewer: scenario matches spec?" ->
            "Implementer fixes scenario gaps" [label="no"];
        "Implementer fixes scenario gaps" ->
            "Dispatch scenario reviewer subagent (./scenario-reviewer-prompt.md)" [label="re-review"];
        "Scenario reviewer: scenario matches spec?" ->
            "Dispatch code quality reviewer subagent (./quality-reviewer-prompt.md)" [label="yes"];

        "Dispatch code quality reviewer subagent (./quality-reviewer-prompt.md)" ->
            "Code quality reviewer approves?";
        "Code quality reviewer approves?" ->
            "Implementer fixes quality issues" [label="no"];
        "Implementer fixes quality issues" ->
            "Dispatch code quality reviewer subagent (./quality-reviewer-prompt.md)" [label="re-review"];
        "Code quality reviewer approves?" ->
            "Mark task complete, tag @status-done in .feature" [label="yes"];
    }

    "Mark task complete, tag @status-done in .feature" -> "More tasks remain?";
    "More tasks remain?" ->
        "Dispatch implementer subagent (./implementer-prompt.md)" [label="yes"];
    "More tasks remain?" ->
        "Run full scenario suite, check for regressions" [label="no"];
    "Run full scenario suite, check for regressions" ->
        "Report RALPH_STATUS" ;
}
```

---

## Coordinator Responsibilities

### Before Dispatching

1. **Read the plan file ONCE** — Extract all tasks with full text and context
2. **Create TodoWrite** — One entry per scenario task
3. **Pre-extract context** — For each task, gather:
   - The Gherkin scenario text
   - Relevant existing step definitions
   - File paths that will be created/modified
   - How to run the specific scenario
   - How to run the full suite

### Per-Task Dispatch

For each task in order:

#### 1. Dispatch Implementer Subagent

Construct the subagent prompt from `./implementer-prompt.md` template.
Include ONLY:
- The task description from the plan
- The Gherkin scenario (copied in full)
- Existing step definitions they can reuse
- Project conventions (from AGENTS.md/CLAUDE.md)
- The BDD cycle they must follow

Do NOT include:
- Your coordinator conversation history
- Other tasks' details
- Previous subagents' reasoning
- The full plan (only their task)

#### 2. Handle Implementer Response

The implementer reports one of four statuses:

| Status | Action |
|--------|--------|
| `DONE` | Process signals (see below), then proceed to scenario review |
| `DONE_WITH_CONCERNS` | Read concerns. If about correctness → address before review. If observations → note and proceed. |
| `NEEDS_CONTEXT` | Provide missing context and re-dispatch |
| `BLOCKED` | Assess blocker. If context problem → re-dispatch. If fundamental → tag @status-blocked, move to next task. |

**Process implementer signals**: Extract `signals` from response.
Route BLOCKING signals immediately (may require pausing to amend design/feature/plan).
Log ADVISORY signals to `signal_backlog`.
Typical implementer signals: `DESIGN_GAP`, `MISSING_SCENARIO`, `NFR_CONCERN`.

#### 3. Dispatch Scenario Reviewer Subagent

Construct from `./scenario-reviewer-prompt.md`. Provide:
- The original Gherkin scenario
- The implemented step definitions
- The production code changes
- Test run output (scenario results)

The reviewer checks:
- ✅ Every Given/When/Then step has a working step definition
- ✅ Step definitions match scenario intent (not just syntax)
- ✅ The scenario passes for the right reasons
- ✅ No over-implementation (nothing beyond what the scenario requires)
- ✅ No under-implementation (all steps actually verified)
- ❌ Reviewer does NOT see implementer's reasoning (prevents bias)

**Process reviewer signals**: Extract `signals` from response.
Typical scenario reviewer signals: `MISSING_SCENARIO`, `SCENARIO_CONTRADICTS`,
`SCENARIO_INCOMPLETE`, `OVER_IMPLEMENTATION`.
Route BLOCKING signals. Log ADVISORY signals.

#### 4. Dispatch Code Quality Reviewer Subagent

Only after scenario review passes. Construct from `./quality-reviewer-prompt.md`. Provide:
- The code diff (git diff of this task)
- Existing code patterns in the project
- The technical design document (for design adherence check)
- Step definition quality guidelines

The reviewer checks:
- Step definitions are thin (delegation, not logic)
- Steps are reusable across scenarios
- Production code follows project conventions and technical design
- No duplication
- Error handling appropriate
- Test isolation (scenarios don't depend on each other's state)

**Process reviewer signals**: Extract `signals` from response.
Typical quality reviewer signals: `DESIGN_VIOLATION`, `NFR_VIOLATION`,
`PATTERN_MISMATCH`, `TECH_DEBT`, `DESIGN_GAP`.
Route BLOCKING signals. Log ADVISORY signals.

#### 5. Mark Complete

After both reviews pass:
1. Update the .feature file: change `@status-active` → `@status-done`
2. Commit with message: `feat: implement [scenario name]`
3. Mark task done in TodoWrite
4. Move to next task

---

## Model Selection for Subagents

| Role | Recommended Model | Rationale |
|------|-------------------|-----------|
| Implementer (simple scenario, reuses steps) | Fast/cheap model | Mechanical work |
| Implementer (complex scenario, new infrastructure) | Standard model | Needs judgment |
| Scenario reviewer | Standard model | Needs to understand intent |
| Code quality reviewer | Standard model | Needs to evaluate patterns |
| Coordinator (you) | Most capable | Orchestration and judgment |

---

## Error Recovery

### Scenario Reviewer Rejects

If the scenario reviewer rejects the implementation:
1. Pass the reviewer's feedback to the implementer subagent
2. Implementer fixes (same subagent instance if possible, otherwise fresh)
3. Re-run scenario review
4. **Max 3 review cycles** — if still failing, escalate to coordinator judgment

### Regression Detected

If after completing a task, previously @status-done scenarios fail:
1. **STOP** — Do not proceed to next task
2. Run the full suite to identify which scenarios regressed
3. Dispatch a debugging subagent with:
   - The failing scenario(s)
   - The git diff from this task
   - Instructions to fix WITHOUT breaking the newly completed scenario
4. Re-run full suite after fix

### Subagent Timeout

If a subagent takes too long (platform-dependent threshold):
1. Abort the subagent
2. Log what was attempted
3. Re-dispatch with simplified instructions
4. If still stuck, mark @status-blocked

---

## Signal Processing (Change Protocol)

Every subagent response may include `signals`. Process them according to
the change-protocol.

### Per-Task Signal Handling

```
Receive subagent response
    │
    ▼
Extract signals (if any)
    │
    ├── BLOCKING signals:
    │   │
    │   ├── affects: feature
    │   │   → Patch .feature file (add scenario, fix text)
    │   │   → Add new task to plan if new scenario
    │   │   → Re-dispatch implementer with updated context
    │   │
    │   ├── affects: design
    │   │   → Amend technical design doc
    │   │   → Update affected plan tasks
    │   │   → Re-dispatch implementer with updated design
    │   │
    │   ├── affects: plan
    │   │   → Reorder tasks or add dependency
    │   │   → Resume from corrected position
    │   │
    │   └── affects: code (existing code, not current task)
    │       → Create refactoring task, add to plan
    │       → Continue current task if not blocked by it
    │
    └── ADVISORY signals:
        → Log to signal_backlog for this iteration
        → Continue with current task
        → Process backlog after all tasks complete
```

### Advisory Signal Batching

At the end of all tasks in this iteration:

```
Review signal_backlog:
  Group related signals:
    e.g., 3 implementers flagged performance concerns on same table
    → Consolidate into SECTION-scope design amendment

  For each group:
    → Amend design document
    → Add improvement tasks to plan (for next iteration)
    → Tag as @status-todo with lower priority

  Report in RALPH_STATUS:
    signals_emitted: N
    blocking_resolved: N
    advisory_batched: N
    design_amendments: N
    new_tasks_created: N
```

### Design Amendment (Coordinator Action)

When a signal requires a design PATCH, the coordinator does it directly:

```markdown
## In the technical design doc:

> **Amendment [date] (iteration N, task M)**
> Signal: [type] from [source] — "[description]"
> Change: [what was changed]
> Impact: [which plan tasks affected]

[amended content]
```

For SECTION-scope changes, dispatch tech-design for that section only,
with the signal as input context.

---

## Context Budget Management

Each subagent starts fresh. Budget their context carefully:

```
┌─ Subagent Context Budget ─────────────────────────┐
│                                                     │
│  System prompt + skill instructions    ~2,000 tokens│
│  Task description + scenario           ~1,000 tokens│
│  Existing step definitions (relevant)  ~1,500 tokens│
│  File contents to modify               ~3,000 tokens│
│  Project conventions                     ~500 tokens│
│  ─────────────────────────────────────              │
│  Available for reasoning + output     ~remaining    │
│                                                     │
└─────────────────────────────────────────────────────┘
```

Rules:
- Include ONLY step definitions relevant to this scenario (not all project steps)
- Include ONLY the files that need modification (not the whole codebase)
- Summarize project conventions, don't dump the full AGENTS.md
- If a task needs more context than fits, **split the task**

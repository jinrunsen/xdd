# Change Protocol

> **This is a HUMAN REFERENCE DOCUMENT, not an agent-loaded skill.**
>
> It defines the complete signal system: types, routing rules, and amendment process.
> Agents do NOT load this file at runtime. Instead:
>
> - **Signal definitions** are embedded in each subagent prompt
>   (implementer-prompt.md, scenario-reviewer-prompt.md, quality-reviewer-prompt.md)
> - **Signal routing** is embedded in subagent-driven-development/SKILL.md (coordinator)
> - **Signal persistence** uses `signals.md` file in project root
>   (written by coordinator at iteration end, read at next iteration start)
> - **Cross-iteration transfer** is handled by ralph-loop/SKILL.md (Phase 0d + Phase 6)
>
> Edit this document when you need to change the signal system.
> Then propagate changes to the relevant skill/prompt files.

---

## The Problem This Solves

The skills form a pipeline: spec → design → plan → implement.
Real projects don't flow in one direction:

- Implementer discovers the API contract doesn't handle pagination
- Scenario reviewer finds the .feature is missing an error case
- Quality reviewer notices the data model can't support concurrent writes
- Human realizes a requirement was misunderstood halfway through
- Performance testing reveals the design needs caching
- A dependency update breaks an assumption in the technical design

**Without a change protocol**: subagent gets stuck, reports BLOCKED, loop stalls.
**With a change protocol**: subagent emits a signal, coordinator routes it,
affected artifact gets patched, work resumes.

---

## Core Concept: Signals

A **signal** is a structured message from any agent that says:
"I found something that requires a change to an upstream artifact."

```
<CHANGE_SIGNAL>
source: [who emitted — implementer / scenario-reviewer / quality-reviewer / human / coordinator]
type: [signal type — see catalog below]
severity: BLOCKING | ADVISORY
affects: [which artifact — feature / design / plan / code]
scope: PATCH | SECTION | FULL
description: "[what was discovered]"
evidence: "[concrete example — test output, code snippet, scenario that fails]"
suggestion: "[proposed fix, if any]"
</CHANGE_SIGNAL>
```

### Signal Fields

**type** — What kind of change is needed (see catalog below)

**severity**:
- `BLOCKING` — Cannot continue current task until resolved
- `ADVISORY` — Can continue, but should be addressed before feature is complete

**affects** — Which upstream artifact needs to change:
- `feature` — .feature file needs new/modified scenarios
- `design` — Technical design document needs update
- `plan` — Implementation plan needs reordering or new tasks
- `code` — Existing code (not current task) needs refactoring

**scope** — How much of the artifact needs to change:
- `PATCH` — One specific item (add a field, fix a response code)
- `SECTION` — One section of the artifact (redesign the data model, not the whole design)
- `FULL` — Artifact fundamentally wrong, needs major rework

---

## Signal Catalog

### From Implementer Subagent

| Signal Type | Example | Typical Severity | Typical Scope |
|-------------|---------|-----------------|---------------|
| `MISSING_SCENARIO` | "Happy path works but there's no scenario for empty input" | ADVISORY | PATCH to feature |
| `DESIGN_GAP` | "Technical design doesn't specify how to handle concurrent lockouts" | BLOCKING | PATCH to design |
| `DESIGN_CONFLICT` | "Design says use REST but existing code uses GraphQL here" | BLOCKING | SECTION of design |
| `PLAN_DEPENDENCY` | "Task 3 actually needs Task 5's model, can't proceed" | BLOCKING | PATCH to plan |
| `INFRA_MISSING` | "Design assumes Redis exists but it's not in the stack" | BLOCKING | SECTION of design |
| `SCOPE_CREEP` | "To make this scenario work, I need to build X which is a whole other feature" | BLOCKING | flag for human |
| `NFR_CONCERN` | "This approach will be O(n²) with many login attempts" | ADVISORY | SECTION of design |

### From Scenario Reviewer Subagent

| Signal Type | Example | Typical Severity | Typical Scope |
|-------------|---------|-----------------|---------------|
| `SCENARIO_INCOMPLETE` | "Scenario says 'should fail' but doesn't specify the error message" | BLOCKING | PATCH to feature |
| `SCENARIO_CONTRADICTS` | "This implementation passes but contradicts scenario X in another feature" | BLOCKING | PATCH to feature |
| `OVER_IMPLEMENTATION` | "Code handles pagination but no scenario requires it" | ADVISORY | check design |

### From Quality Reviewer Subagent

| Signal Type | Example | Typical Severity | Typical Scope |
|-------------|---------|-----------------|---------------|
| `DESIGN_VIOLATION` | "Implementation doesn't follow the interface defined in technical design" | BLOCKING | fix code or amend design |
| `NFR_VIOLATION` | "No index on query that will be called per-request" | ADVISORY | PATCH to design + plan |
| `PATTERN_MISMATCH` | "This doesn't match how the rest of the codebase does auth" | ADVISORY | SECTION of design |
| `TECH_DEBT` | "This works but will be hard to extend for the next feature" | ADVISORY | note in design |

### From Human

| Signal Type | Example | Typical Severity | Typical Scope |
|-------------|---------|-----------------|---------------|
| `REQUIREMENT_CHANGE` | "Actually, lockout should be 30 minutes, not 15" | depends | PATCH to feature |
| `REQUIREMENT_ADD` | "We also need password reset" | depends | NEW feature file |
| `DESIGN_OVERRIDE` | "Use event sourcing instead of direct DB writes" | BLOCKING | SECTION of design |
| `PRIORITY_CHANGE` | "Stop auth, do checkout first" | BLOCKING | reorder plan |
| `NFR_REQUIREMENT` | "This must handle 1000 concurrent logins" | depends | SECTION of design |

### From Coordinator / Ralph Loop

| Signal Type | Example | Typical Severity | Typical Scope |
|-------------|---------|-----------------|---------------|
| `REGRESSION_DETECTED` | "Previously passing scenario now fails after Task 3" | BLOCKING | investigate |
| `STUCK_LOOP` | "3 iterations, no progress on same scenario" | BLOCKING | re-evaluate |
| `DESIGN_DRIFT` | "Accumulated patches to design have made it inconsistent" | ADVISORY | consolidate |

---

## Signal Routing

When a signal is emitted, the coordinator routes it based on `affects` + `scope`:

```
Signal received
    │
    ▼
Is it BLOCKING?
    │
    ├── YES → Pause current task
    │         Route to affected artifact
    │         Fix before resuming
    │
    └── NO (ADVISORY) → Log it
                         Continue current task
                         Address after current batch
                         │
                         └── Accumulate ADVISORY signals
                             Review at end of iteration
                             Batch-fix if multiple related
```

### Routing by Artifact

```
affects: feature
    │
    ├── scope: PATCH
    │   → Coordinator directly patches the .feature file
    │   → Add/modify scenario, update @status tags
    │   → Re-run feature-reviewer on changed section only
    │   → Update plan if new task needed
    │
    ├── scope: SECTION
    │   → Re-enter brainstorming (interactive) or auto-feature (autonomous)
    │   → But ONLY for the affected feature, not all features
    │   → Downstream: patch technical design if API/model implications
    │
    └── scope: FULL
        → Major requirement change
        → Re-enter brainstorming for this feature from scratch
        → Downstream: likely full technical design redo for this feature

affects: design
    │
    ├── scope: PATCH
    │   → Coordinator amends the technical design doc directly
    │   → e.g., add a field, fix a response code, add an index
    │   → Mark amendment with date and reason
    │   → Update plan tasks that reference changed section
    │   → NO re-review needed for patches
    │
    ├── scope: SECTION
    │   → Re-enter tech-design for the affected section ONLY
    │   → e.g., redesign data model, keep API contracts
    │   → tech-design-reviewer reviews changed section
    │   → Update plan tasks that reference changed section
    │
    └── scope: FULL
        → Fundamental design flaw
        → Re-enter tech-design from Phase 1
        → Likely needs human input (PAUSE if autonomous)

affects: plan
    │
    ├── scope: PATCH
    │   → Reorder tasks, add a task, modify task dependencies
    │   → Coordinator does this directly
    │
    ├── scope: SECTION
    │   → Re-enter writing-plans for a batch of tasks
    │   → Using updated feature + design artifacts
    │
    └── scope: FULL
        → Plan fundamentally wrong (rare — usually means design was wrong)
        → Check if design needs change first
        → Then re-plan

affects: code
    │
    → This is a refactoring signal
    → Create a new task in the plan: "Refactor X to support Y"
    → Tag as @status-todo, prioritize based on severity
    → Implement in normal BDD cycle (write scenario for new behavior first)
```

---

## Amendment Protocol for Design Documents

Technical design is a **living document**. Amendments are tracked inline:

```markdown
## API Contracts

### POST /api/auth/login

[... original design ...]

> **Amendment 2026-03-30 (iteration 4)**
> Signal: DESIGN_GAP from implementer — "no specification for rate limiting response"
> Change: Added 429 response for rate-limited requests
> Impact: Task 6 needs update, new scenario added to auth.feature

**Response 429** (rate limited):
```json
{
  "error": "rate_limited",
  "retry_after_seconds": 60
}
```
```

### When to Amend vs Rewrite

| Condition | Action |
|-----------|--------|
| ≤3 PATCH amendments to one section | Amend inline |
| 4+ PATCH amendments to one section | Consolidate: rewrite that section |
| SECTION-scope change | Rewrite that section, keep others |
| Amendments contradict each other | Rewrite that section |
| >30% of design has amendments | Flag DESIGN_DRIFT, consider full rewrite |

---

## How Subagents Emit Signals

### Implementer

The implementer prompt already has 4 status codes (DONE, DONE_WITH_CONCERNS,
NEEDS_CONTEXT, BLOCKED). Extend with signal emission:

```
<IMPLEMENTER_STATUS>
status: DONE_WITH_CONCERNS
scenario: "Account lockout"
...
signals:
  - type: NFR_CONCERN
    severity: ADVISORY
    affects: design
    scope: PATCH
    description: "Login attempt counting uses SELECT + UPDATE, not atomic.
                  Under concurrent requests, count can be wrong."
    suggestion: "Use database atomic increment or optimistic locking.
                 Add to technical design §Data Model: use UPDATE users
                 SET failed_count = failed_count + 1 RETURNING failed_count"
</IMPLEMENTER_STATUS>
```

### Scenario Reviewer

```
<SCENARIO_REVIEW>
verdict: APPROVED
...
signals:
  - type: MISSING_SCENARIO
    severity: ADVISORY
    affects: feature
    scope: PATCH
    description: "No scenario covers what happens when a locked user
                  tries to log in with CORRECT credentials.
                  Current behavior: returns 423 regardless.
                  Is that intended?"
    suggestion: "Add scenario: 'Locked user cannot login even with correct password'"
</SCENARIO_REVIEW>
```

### Quality Reviewer

```
<QUALITY_REVIEW>
verdict: APPROVED
...
signals:
  - type: TECH_DEBT
    severity: ADVISORY
    affects: code
    scope: PATCH
    description: "AuthService.authenticate() is now 80 lines with lockout logic.
                  Should extract LockoutPolicy as separate domain service
                  per existing codebase pattern."
    suggestion: "Create refactoring task after current batch completes."
</QUALITY_REVIEW>
```

---

## Coordinator's Signal Processing

The coordinator (ralph-loop or SDD coordinator) processes signals in batches:

### During Task Execution (SDD level)

```
For each task:
  1. Dispatch implementer
  2. Receive response with signals
  3. For each BLOCKING signal:
     → Pause remaining tasks
     → Route signal (see routing above)
     → Fix affected artifact
     → Re-dispatch if implementer needs to see the fix
  4. For each ADVISORY signal:
     → Log to signal_backlog
  5. Continue to reviewers
  6. Reviewers may emit more signals
  7. Process reviewer signals same way
  8. Mark task complete
```

### Between Iterations (Ralph Loop level)

```
At end of iteration:
  1. Process accumulated ADVISORY signals
  2. Group related signals:
     "3 implementers flagged NFR concerns about the same query pattern"
     → Escalate to SECTION-scope design change
  3. For grouped signals:
     → Run affected skill (design patch, feature patch, etc.)
  4. Update plan with any new tasks
  5. Report in RALPH_STATUS:
     signals_processed: 5
     design_amendments: 2
     new_scenarios_added: 1
     plan_tasks_added: 1
```

---

## Non-Functional Requirement (NFR) Handling

NFRs are the most common source of mid-flight design changes.
They deserve special attention because they cut across scenarios.

### NFR Categories

| Category | Example Signal | Typical Impact |
|----------|---------------|----------------|
| **Performance** | "O(n²) on login attempts table" | Data model (indexes), design (caching layer) |
| **Concurrency** | "Race condition on failed count" | Design (locking strategy), code (atomic ops) |
| **Security** | "Password hash comparison is timing-vulnerable" | Design (constant-time comparison), code |
| **Scalability** | "Single-table approach won't work at 10M users" | Design (partitioning/sharding), data model |
| **Observability** | "No way to monitor lockout rate" | Design (add events), code (add logging) |
| **Resilience** | "What if Redis is down during lockout check?" | Design (fallback strategy), new scenarios |

### NFR Signal → Action

```
NFR signal received
    │
    ▼
Does existing scenario cover this?
    │
    ├── YES → Fix is within current task (code-level fix)
    │
    └── NO → Should there be a scenario for this?
              │
              ├── YES (behavioral NFR: "system returns 503 when overloaded")
              │   → Emit MISSING_SCENARIO to add .feature scenario
              │   → Amend technical design
              │   → New task in plan
              │
              └── NO (implementation NFR: "use bcrypt not MD5")
                  → Amend technical design directly
                  → Fix in current or next task
                  → No new scenario needed (invisible to user)
```

---

## Human Intervention Points

The system should make it EASY for humans to intervene at any point,
not just at designated "approval gates."

### How a Human Injects a Change

```bash
# Option 1: Edit .feature file directly
# Add a scenario, change a value, add @status-todo
# Next Ralph Loop iteration picks it up automatically

# Option 2: Edit technical design doc directly
# Coordinator detects design changed since last iteration
# Re-plans affected tasks

# Option 3: Create a CHANGE_REQUEST.md file
# Structured signal that the coordinator reads at start of iteration
```

### CHANGE_REQUEST.md Format

```markdown
# Change Request

## Type
REQUIREMENT_CHANGE | REQUIREMENT_ADD | DESIGN_OVERRIDE | PRIORITY_CHANGE | NFR_REQUIREMENT

## Description
Lockout duration should be configurable per organization, not fixed at 15 minutes.

## Impact Assessment (human's view)
- Need new scenario: "Org admin sets custom lockout duration"
- Technical design: lockout_duration moves from constant to org_settings table
- Affects: auth.feature, technical design §Data Model, probably 2-3 existing scenarios

## Priority
HIGH | MEDIUM | LOW

## Notes
This came from the security review meeting.
```

The coordinator reads this at iteration start and routes it:
- Patches .feature files
- Amends technical design
- Adjusts plan
- Resumes execution

---

## Anti-Fragility: Accumulated Change Management

### Design Drift Detection

After N amendments, the technical design may become inconsistent.
The coordinator watches for drift:

```
design_amendments_this_feature > 5
    OR
contradictory_amendments_detected
    OR
implementer_signals_referencing_design > 3_in_one_iteration
    │
    ▼
Emit DESIGN_DRIFT signal
    → Schedule design consolidation
    → Re-run tech-design-reviewer on full document
    → Produces clean version incorporating all amendments
```

### Plan Obsolescence Detection

Plans reference specific file paths and interfaces from the design.
If design changes, plans may be stale:

```
design_amended_since_plan_created
    AND
plan_tasks_reference_amended_sections
    │
    ▼
Mark affected plan tasks as NEEDS_REPLAN
    → Re-run writing-plans for those tasks only
    → Using updated design
```

### Feature Retroactive Consistency

When new scenarios are added mid-implementation:

```
New scenario added to features/auth.feature
    │
    ▼
Does technical design cover this scenario's needs?
    ├── YES → Just add task to plan
    └── NO → Amend design first, then add task
```

---

## Summary: What This Protocol Enables

| Without Change Protocol | With Change Protocol |
|------------------------|---------------------|
| Pipeline: spec → design → plan → build | Feedback system: any stage can trigger upstream changes |
| Subagent reports BLOCKED, loop stalls | Subagent emits signal, coordinator routes fix |
| Design is written once, assumed correct | Design is living document with tracked amendments |
| NFRs discovered late cause major rework | NFRs emit signals, handled incrementally |
| Human must wait for "approval gate" to intervene | Human can inject changes at any time via file edits |
| 3 iterations stuck = STUCK exit | 3 iterations stuck = coordinator analyzes signal patterns |
| Plan is generated once from design | Plan is updated as design evolves |

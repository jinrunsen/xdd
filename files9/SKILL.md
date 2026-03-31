# Ralph Loop

> Use as the outermost orchestration layer.
> Drives continuous iterations until all @status-todo scenarios become @status-done.
> Each iteration gets a fresh context. State persists through .feature files and git history.

---

## Core Principle

**Feature files are the contract. Status tags are the progress tracker. Git is the memory.**

The Ralph Loop reads .feature files, identifies what needs doing, dispatches work,
and loops until the contract is fulfilled. Nothing more.

```
┌──────────────────────────────────────────────────────────────┐
│                      RALPH LOOP                              │
│                                                              │
│  for each iteration:                                         │
│      0a. DESIGN  — If no .feature, run auto-feature          │
│      0b. ARCH    — If no tech design, run auto-tech-design   │
│      0c. WORKTREE— If not in worktree, run git-worktree      │
│      0d. SIGNALS — Read signals.md, process unresolved       │
│      1. SCAN     — Read .feature files, count statuses       │
│      2. PLAN     — Pick next scenario(s) to implement        │
│      3. WORK     — Dispatch via subagent-driven-dev          │
│      4. VERIFY   — Run full scenario suite                   │
│      5. REPORT   — Output RALPH_STATUS block                 │
│      6. PERSIST  — Write signals.md + git commit             │
│      7. SLEEP    — Fresh context for next iteration          │
│                                                              │
│  exit when: all @status-done → finishing-branch              │
│         or: max iterations / stuck / NEEDS_HUMAN_DESIGN      │
└──────────────────────────────────────────────────────────────┘
```

---

## Iteration Protocol

### Phase 0: DESIGN CHECK

Before scanning for implementation work, check if design is needed.

```
.feature files exist for current requirement?
    │
    ├── YES → Skip to Phase 1 (SCAN)
    │
    └── NO → Requirement document available?
              │
              ├── YES → Scope check: small and concrete?
              │           │
              │           ├── YES → auto-feature
              │           │           │
              │           │           ├── COMPLETE → .feature files created
              │           │           │              continue to Phase 1
              │           │           │
              │           │           └── NEEDS_HUMAN_DESIGN
              │           │                 → PAUSE loop
              │           │                 → Output draft for human
              │           │                 → Exit with PAUSED_FOR_DESIGN
              │           │
              │           └── NO (large/vague) → PAUSE loop
              │                                  → Exit with NEEDS_HUMAN_DESIGN
              │
              └── NO → Exit with NEEDS_REQUIREMENT
```

**Critical rule**: The Ralph Loop NEVER autonomously designs large features.
It either auto-designs small ones or pauses for human input.

The auto-design includes two subagent reviews (design fidelity + Gherkin quality)
before any .feature files are committed. See `auto-feature` for details.

### Phase 0b: ARCHITECTURE CHECK

After .feature files exist, check if technical design is needed.

```
Technical design doc exists for these .feature files?
    │
    ├── YES → Skip to Phase 1 (SCAN)
    │
    └── NO → tech-design (autonomous mode)
              │
              ├── APPROVED by tech-design-reviewer
              │     → technical design committed
              │     → continue to Phase 1
              │
              └── NEEDS_HUMAN_DESIGN
                    → PAUSE loop
                    → Output draft design for human review
                    → Exit with PAUSED_FOR_DESIGN
```

Technical design runs ONCE per feature set, not every iteration.
Once the design doc exists, subsequent iterations skip directly to SCAN.

If the design needs to be updated mid-implementation (e.g., a subagent discovers
the design doesn't cover an edge case), it reports back to the coordinator who
may re-run technical design for the affected section.

### Phase 0c: WORKTREE CHECK

After design exists, check if we're working in an isolated worktree.

```
Currently in a git worktree for this feature?
    │
    ├── YES → Skip to Phase 1 (SCAN)
    │
    └── NO → git-worktree
              → Create worktree + branch
              → Install dependencies
              → Verify baseline tests pass
                  │
                  ├── Baseline GREEN → continue to Phase 1
                  └── Baseline RED → PAUSE loop
                      "Existing tests fail. Fix main branch first."
```

Worktree check runs ONCE (first iteration only).
Subsequent iterations detect they're already in a worktree and skip.

### Phase 0d: READ SIGNALS

Read `signals.md` from project root. If it exists, extract the Unresolved list.

```
signals.md exists?
    │
    ├── NO → First iteration or no signals yet. Continue to Phase 1.
    │
    └── YES → Read Unresolved signals.
              │
              ├── Any BLOCKING unresolved? (rare — usually handled same iteration)
              │   → Process before continuing
              │   → Amend affected artifact (feature / design / plan)
              │
              └── ADVISORY unresolved?
                  → Carry into this iteration's planning context
                  → Phase 2 (PLAN) will create tasks to address them
```

This is how signals survive context resets between iterations.
Signal content is in `signals.md`; RALPH_STATUS only has counts.

### Phase 1: SCAN

Read every `.feature` file in the project. Build a status report:

```markdown
## Feature Status Report — Iteration N

| Feature File              | @todo | @active | @done | @blocked | Total |
|---------------------------|-------|---------|-------|----------|-------|
| features/auth.feature     |   2   |    0    |   3   |    0     |   5   |
| features/checkout.feature |   4   |    0    |   0   |    0     |   4   |
| features/cart.feature     |   0   |    0    |   5   |    0     |   5   |
| **TOTAL**                 | **6** |  **0**  | **8** |  **0**   |**14** |

Progress: 8/14 scenarios done (57%)
```

If any scenario is `@status-active` from a previous iteration that didn't complete:
- Check if it actually passes now (previous iteration may have committed working code)
- If passes: tag @status-done
- If fails: keep @status-active, this is the priority for this iteration

### Phase 2: PLAN

Select the next batch of work based on priority:

1. **@status-active scenarios first** — finish what was started
2. **@status-blocked scenarios** — re-evaluate if blocker resolved
3. **@status-todo scenarios** — in feature file order (top to bottom)

**Batch size rule**: Pick scenarios that can be completed within ONE iteration's context budget.
Typical batch: 1-3 scenarios from the same feature.

Generate or update the implementation plan using `writing-plans`.

### Phase 3: WORK

Dispatch work via `subagent-driven-development`:
- One subagent per scenario (or per small scenario group if tightly coupled)
- Each subagent follows `behavior-driven-development` skill
- Two-stage review: scenario compliance, then code quality

### Phase 4: VERIFY

Run the FULL scenario suite (not just the ones worked on):

```bash
# Python/behave
behave --no-capture --format progress

# JavaScript/Cucumber
npx cucumber-js --format progress

# Ruby/Cucumber
cucumber --format progress

# Java/Cucumber
mvn test -Dcucumber.filter.tags="not @status-blocked"
```

Check for regressions:
- Any @status-done scenario that now fails = CRITICAL regression
- Must fix before proceeding

### Phase 5: REPORT

Output a structured status block that persists between iterations:

```
<RALPH_STATUS>
iteration: 4
timestamp: 2026-03-26T14:30:00Z
progress: 10/14 scenarios done (71%)
this_iteration:
  completed:
    - "auth.feature: Account lockout after 5 failed attempts"
    - "auth.feature: Password reset via email"
  failed: []
  blocked: []
  regressions: []
signals:
  emitted: 3
  blocking_resolved: 1
  advisory_resolved: 1
  advisory_unresolved: 1
  design_amendments: 1
next_priority:
  - "checkout.feature: Apply discount code"
exit_condition: continue
</RALPH_STATUS>
```

### Phase 6: PERSIST

Write signals and commit all progress.

```bash
# 1. Write signals.md (coordinator updates Unresolved/Resolved lists)
#    See subagent-driven-development/SKILL.md for signals.md format

# 2. Write progress.md (append RALPH_STATUS block)

# 3. Commit everything
git add -A
git commit -m "ralph iteration N: completed M scenarios

Scenarios done:
- [scenario names]

Progress: X/Y (Z%)
Signals: N emitted, M unresolved"
```

### Phase 7: CONTEXT RESET

The loop controller (bash script or session manager) kills this context
and starts a fresh one. The new context reads the .feature files and
git history to pick up where we left off.

---

## Exit Conditions

| Condition | Action |
|-----------|--------|
| All scenarios `@status-done` | Exit with `<promise>COMPLETE</promise>` |
| Max iterations reached | Exit with status report |
| 3 iterations with zero progress | Exit with `STUCK` status, list blockers |
| All remaining scenarios `@status-blocked` | Exit with `BLOCKED` status |
| Critical regression that can't be fixed in 2 attempts | Exit with `REGRESSION` status |
| auto-feature returns `NEEDS_HUMAN_DESIGN` | Exit with `PAUSED_FOR_DESIGN`, include draft |
| No requirement document and no .feature files | Exit with `NEEDS_REQUIREMENT` |

---

## Stuck Detection

Track progress across iterations. If for 3 consecutive iterations:
- No new scenario transitions to @status-done
- The same scenario remains @status-active

Then:
1. Tag the problem scenario `@status-blocked` with explanation
2. Attempt the next @status-todo scenario
3. If still stuck, exit the loop

---

## Fresh Context Engineering

Each iteration starts with zero memory. The agent rebuilds context from:

1. **Feature files** — Source of truth for WHAT to build and current progress
2. **signals.md** — Unresolved signals from previous iterations (process first)
3. **Git log** — WHAT was done in previous iterations
4. **RALPH_STATUS in progress.md** — Machine-readable progress tracker
5. **AGENTS.md / CLAUDE.md** — Project conventions (persistent across iterations)
6. **Implementation plan** — HOW to build each scenario (if plan exists)
7. **Technical design** — Architecture constraints

### What NOT to inherit
- Previous iteration's reasoning or debugging attempts
- Failed approaches (unless committed as comments)
- Partial/uncommitted code

This is the power of the Ralph Loop: **each iteration gets fresh judgment**
on the same problem, avoiding context rot.

---

## Bash Loop Script (Reference Implementation)

```bash
#!/bin/bash
# ralph-loop.sh — Outer loop controller
# Usage: ./ralph-loop.sh [--max-iterations N] [--interactive]

MAX_ITERATIONS=${MAX_ITERATIONS:-20}
ITERATION=0
FEATURE_DIR="${FEATURE_DIR:-features}"

while [ $ITERATION -lt $MAX_ITERATIONS ]; do
    ITERATION=$((ITERATION + 1))
    echo "=== BDD Ralph Loop — Iteration $ITERATION / $MAX_ITERATIONS ==="

    # Count remaining scenarios
    TODO_COUNT=$(grep -r "@status-todo" "$FEATURE_DIR" --include="*.feature" | wc -l)
    ACTIVE_COUNT=$(grep -r "@status-active" "$FEATURE_DIR" --include="*.feature" | wc -l)
    DONE_COUNT=$(grep -r "@status-done" "$FEATURE_DIR" --include="*.feature" | wc -l)
    BLOCKED_COUNT=$(grep -r "@status-blocked" "$FEATURE_DIR" --include="*.feature" | wc -l)
    TOTAL=$((TODO_COUNT + ACTIVE_COUNT + DONE_COUNT + BLOCKED_COUNT))

    echo "Progress: $DONE_COUNT/$TOTAL done, $TODO_COUNT todo, $BLOCKED_COUNT blocked"

    # Exit if all done
    if [ "$TODO_COUNT" -eq 0 ] && [ "$ACTIVE_COUNT" -eq 0 ]; then
        echo "ALL SCENARIOS COMPLETE"
        exit 0
    fi

    # Dispatch to agent with fresh context
    PROMPT="You are in a BDD Ralph Loop, iteration $ITERATION of $MAX_ITERATIONS.

Read all .feature files in $FEATURE_DIR to understand current progress.
Read git log --oneline -10 for recent history.
Read progress.md for RALPH_STATUS from previous iterations.

Your mission for this iteration:
1. Use writing-plans to plan work for the next batch of @status-todo scenarios
2. Use subagent-driven-development to implement them
3. Each implementation follows the behavior-driven-development skill
4. Run full suite, fix regressions
5. Output RALPH_STATUS block
6. Commit progress

Current status: $DONE_COUNT/$TOTAL done ($TODO_COUNT todo, $BLOCKED_COUNT blocked)"

    # Run agent (adapt for your platform)
    claude --print "$PROMPT" 2>&1 | tee "logs/iteration-$ITERATION.log"

    # Brief pause before next iteration
    sleep 10
done

echo "MAX ITERATIONS REACHED"
```

---

## Interaction with Other Skills

- **auto-feature**: Called in Phase 0a when .feature files don't exist and scope is small
- **brainstorming**: Used when auto-design escalates to NEEDS_HUMAN_DESIGN (requires human)
- **tech-design**: Called in Phase 0b when technical design doesn't exist
- **git-worktree**: Called in Phase 0c to create isolated workspace before implementation
- **writing-plans**: Called in Phase 2 to create/update task plans FROM feature scenarios
- **subagent-driven-development**: Called in Phase 3 to dispatch implementation subagents
- **behavior-driven-development**: Used by each subagent during implementation
- **runner**: Used for behave execution (progress3 format, context-optimized)
- **step-writer**: Referenced by implementer subagents for step definition writing
- **systematic-debugging**: Triggered if regressions appear in Phase 4
- **finishing-branch**: Triggered when ALL scenarios @status-done — merge/PR/cleanup

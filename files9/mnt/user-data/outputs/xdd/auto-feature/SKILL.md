# Auto-Design

> Use for small/well-defined requirements where AI autonomously produces .feature files
> WITHOUT human-interactive brainstorming. A design-reviewer subagent replaces human approval.
> For large, ambiguous, or high-stakes requirements, use brainstorming instead.

---

## When to Use This vs brainstorming

```
┌──────────────────────────────────────────────────────────────┐
│  Requirement arrives                                         │
│      │                                                       │
│      ▼                                                       │
│  SCOPE CHECK:                                                │
│                                                              │
│  Use auto-feature when ALL of:                            │
│    ✅ Scope is small (1 feature, ≤ 8 scenarios)              │
│    ✅ Requirements are concrete (not "make it good")         │
│    ✅ Domain is well-understood by existing codebase context  │
│    ✅ No product/business decisions needed (no 🔴 questions) │
│    ✅ Running inside a Ralph Loop (no human to ask)          │
│                                                              │
│  Use brainstorming when ANY of:                          │
│    ⚠️  Scope is large or unclear                             │
│    ⚠️  Requirements are vague ("build auth system")          │
│    ⚠️  Domain is unfamiliar (no existing patterns to follow) │
│    ⚠️  Key product decisions are unresolved                  │
│    ⚠️  Human is present and available for dialogue           │
│                                                              │
│  When in doubt: choose brainstorming.                    │
│  Autonomous design cannot fix bad requirements.              │
└──────────────────────────────────────────────────────────────┘
```

---

## Activation

Announce: "I'm using auto-feature to autonomously produce feature specifications for this requirement."

This skill activates when:
- A Ralph Loop iteration encounters a requirement with no .feature files
- A task/issue/ticket needs design but human is not in the loop
- The coordinator determines scope qualifies for autonomous design

---

## Core Principle

**Autonomous design is NOT brainstorming without a human.
It is ENGINEERING a specification from a well-defined requirement.**

The requirement must provide enough information to derive scenarios without guessing.
If you find yourself guessing, STOP — tag the requirement as needing human brainstorming.

---

## Process Flow

```
┌──────────────────────────────────────────────────────────────────────┐
│                     BDD Auto-Design                                  │
│                                                                      │
│  1. INGEST     — Read requirement + project context                  │
│  2. ANALYZE    — Extract rules and examples (mini Example Map)       │
│  3. DRAFT      — Write .feature files                                │
│  4. SELF-CHECK — Apply anti-pattern checklist                        │
│  5. REVIEW     — Dispatch design-reviewer subagent (requirement fit) │
│  6. VALIDATE   — Dispatch feature-reviewer subagent (Gherkin quality)│
│  7. ITERATE    — Fix issues from either reviewer (max 2 rounds)      │
│  8. COMMIT     — Save and transition to writing-plans            │
│                                                                      │
│  ESCAPE HATCH: At any point, if requirements are too ambiguous,      │
│  STOP and output: NEEDS_HUMAN_DESIGN with explanation.               │
│                                                                      │
└──────────────────────────────────────────────────────────────────────┘
```

---

## Phase 1: INGEST

Read ALL available context about the requirement:

**Primary sources** (in priority order):
1. **Requirement document** — REQUIREMENT.md, issue body, ticket description, task text
2. **Existing .feature files** — Understand what the system already does
3. **Existing codebase** — Domain models, API patterns, naming conventions
4. **AGENTS.md / CLAUDE.md** — Project conventions and constraints
5. **Git log** — Recent changes for context

**Build a Requirement Understanding**:

```markdown
## Requirement Understanding

**What is being asked**: [one sentence]
**Who benefits**: [role/persona]
**Why it matters**: [business value]
**What already exists**: [relevant existing features/code]
**Constraints I can infer**: [from codebase patterns, AGENTS.md]
**What I'm uncertain about**: [list — if this list is long, ESCAPE]
```

### Escape Check #1

If "What I'm uncertain about" contains ANY of:
- Business rule ambiguity ("should it lock after 3 or 5 attempts?")
- Scope ambiguity ("does 'user management' include roles?")
- Architectural choice ("should this be a separate service?")
- User experience decision ("show error or redirect?")

Then: **STOP. Output `NEEDS_HUMAN_DESIGN`.** These decisions need a human.

---

## Phase 2: ANALYZE

Perform a compressed Example Mapping — same structure as interactive brainstorming,
but derived from the requirement text instead of dialogue.

### Extract Rules

Read the requirement and identify every business rule.

```markdown
## Rules Extracted

1. **[Rule name]**: [description]
   Source: [which sentence/section of the requirement]
   Confidence: HIGH | MEDIUM
```

**Confidence levels**:
- **HIGH**: Requirement explicitly states this rule
- **MEDIUM**: Strongly implied but not explicit

If confidence is LOW for any rule → that's a guess → ESCAPE to human design.

### Derive Examples per Rule

For each rule, derive concrete scenarios:

| Pattern | What to generate |
|---------|-----------------|
| **Happy path** | Straightforward success case |
| **Boundary** | Edge of valid/invalid (N, N+1, N-1) |
| **Error case** | What goes wrong |
| **State-dependent** | Different starting states affect outcome |

Not every rule needs all four. Simple boolean rule → happy + error is enough.

### Completeness Scan

After deriving standard scenarios, check against these categories.
**Only generate scenarios for categories the requirement text explicitly mentions or strongly implies.**
Do NOT invent scenarios for categories the requirement is silent on.

```
对照需求文本检查：
□ 异常场景 — 需求是否提到了以下情况？
    □ 并发/重复操作 → 如提到，生成场景
    □ 数据不一致 → 如提到，生成场景
    □ 资源异常（不存在/已删除）→ 如提到，生成场景
□ 约束 — 需求是否指定了以下限制？
    □ 字段长度/格式 → 如指定，生成验证场景
    □ 权限限制 → 如提到角色，生成权限场景
    □ 唯一性 → 如提到"必须唯一"，生成重复场景
```

### Escape Check #2

If total scenarios > 8 or rules > 5: too large for autonomous design.
Split or escalate.

---

## Phase 3: DRAFT

Translate examples into Gherkin.

### Drafting Rules

1. **Declarative, not imperative** — behavior, not clicks
2. **Domain vocabulary** — terms from existing codebase
3. **Consistent steps** — check existing .feature files for wording to reuse
4. **Concrete values** — real-looking data
5. **Tag @status-todo** — nothing is implemented yet
6. **Group by rule** — Gherkin comments show rule structure

### Step Reuse Check (CRITICAL)

Before writing ANY new step, search existing .feature files and step definitions.
Draft new steps to follow existing naming patterns.

---

## Phase 4: SELF-CHECK

Before dispatching reviewers, verify:

```markdown
## Self-Check

### Format
- [ ] Every scenario has @status-todo tag
- [ ] Feature has As a / I want / So that
- [ ] Rules captured as Gherkin comments

### BDD Quality
- [ ] One scenario = one behavior
- [ ] Declarative language (no UI/SQL/API paths)
- [ ] Each scenario is independent
- [ ] No contradictions
- [ ] Step wording consistent with existing .feature files

### Requirement Fidelity
- [ ] Every extracted rule has at least one scenario
- [ ] No rules INVENTED beyond what requirement states
- [ ] No MEDIUM-confidence rules passed off as certain
- [ ] Scope matches requirement (not larger, not smaller)
```

Fix any failures before proceeding. If scope/ambiguity check fails, escalate.

---

## Phase 5: REVIEW — Design Reviewer Subagent

Dispatch a **design-reviewer subagent** using `./design-reviewer-prompt.md`.

The design reviewer receives:
1. The original requirement text
2. The drafted .feature file(s)
3. The extracted rules + examples analysis
4. List of existing .feature files (for consistency)

The design reviewer answers the question the feature reviewer CANNOT:
**"Does this design faithfully represent the requirement?"**

| Design Reviewer (this step) | Feature Reviewer (next step) |
|-----------------------------|------------------------------|
| Does design MATCH requirement? | Is Gherkin well-formed? |
| Any requirements MISSED? | Scenarios independent? |
| Any requirements INVENTED? | Language declarative? |
| Scope correct? | Steps consistent? |
| Hidden assumptions? | Contradictions? |
| Should this have been human-designed? | — |

---

## Phase 6: VALIDATE — Feature Reviewer Subagent

After design review passes, dispatch the **feature-reviewer subagent**
(from brainstorming/feature-reviewer-prompt.md) to check Gherkin quality.

**Two gates, not one.** Both must approve before proceeding.

---

## Phase 7: ITERATE

If either reviewer rejects:

**Round 1**: Fix specific issues. Re-submit to rejecting reviewer only.
**Round 2**: Fix again. Re-submit.
**Round 3 (max)**: Requirement too complex for autonomous design.
Output `NEEDS_HUMAN_DESIGN` with:
- The draft .feature file (human doesn't start from zero)
- Reviewer feedback
- Assessment of why auto-design struggled

---

## Phase 8: COMMIT and Transition

### Write Files

```
features/<domain>.feature
docs/superpowers/specs/YYYY-MM-DD-<topic>-auto-design.md
```

### Design Record

```markdown
# [Topic] — Auto-Design Record

## Requirement Source
[Copy or reference original requirement]

## Design Method
Autonomous (auto-feature) — no human interaction

## Rules Extracted
1. [Rule]: [source] — confidence HIGH
2. [Rule]: [source] — confidence HIGH

## Scenarios Generated
- features/<domain>.feature: N scenarios

## Review Results
- Design review: APPROVED (round [1|2])
- Feature review: APPROVED (round [1|2])

## Assumptions Made
- [MEDIUM-confidence interpretations — should be validated by human]

## Not Covered (explicitly out of scope)
- [Things the requirement didn't ask for]
```

### Commit

```bash
git add features/ docs/superpowers/specs/
git commit -m "spec(auto): feature specification for [topic]

Autonomous design from [requirement source].
Rules: N, Scenarios: M.
Design review: APPROVED, Feature review: APPROVED."
```

### Output

```
<AUTO_DESIGN_STATUS>
status: COMPLETE | NEEDS_HUMAN_DESIGN
feature_files:
  - features/<domain>.feature (N scenarios @status-todo)
design_record: docs/superpowers/specs/YYYY-MM-DD-<topic>-auto-design.md
assumptions: [list or "none"]
next_step: writing-plans
</AUTO_DESIGN_STATUS>
```

---

## Guardrails

### Hard Limits

| Guardrail | Limit | Why |
|-----------|-------|-----|
| Max scenarios | 8 | Larger scope needs human |
| Max rules | 5 | More rules = more risk |
| Max review rounds | 2 | Can't pass 2 rounds = escalate |
| Confidence threshold | All HIGH or MEDIUM | LOW = guessing = escalate |
| Max assumptions | 2 MEDIUM-confidence | More = too much guessing |

### Red Flags → Immediate Escalation to NEEDS_HUMAN_DESIGN

- Requirement contains "or" between different approaches
- Requirement references undefined terms
- Requirement contradicts existing .feature files
- Multiple user roles with different permissions
- Requirement says "similar to X" where X is not in codebase
- Any sentence you need to read 3 times to understand
- Requirement is a single vague sentence with no specifics

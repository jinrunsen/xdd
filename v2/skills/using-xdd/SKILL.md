# Using XDD

> Use when starting any conversation — establishes how to find and use XDD skills.
> If you were dispatched as a subagent to execute a specific task, SKIP this skill.

---

## Non-Negotiable Rule

**If you think there is even a 1% chance a BDD skill might apply to what you are doing,
you ABSOLUTELY MUST invoke the skill.**

This is not optional. You cannot rationalize your way out of this.
"It's a small change" — use the skill.
"I already know what to do" — use the skill.
"It would be faster without it" — use the skill.

---

## Full Workflow: Two Paths from Idea to Done

```
┌──────────────────────────────────────────────────────────────────────┐
│                                                                      │
│   0. DESIGN ROUTING                                                  │
│   ┌────────────────────────────────────────────────────────────┐     │
│   │   Requirement arrives, no .feature files yet               │     │
│   │       │                                                    │     │
│   │   Human present?  ──YES→ PATH A (brainstorming)        │     │
│   │       │NO                                                  │     │
│   │   Small & concrete? ──YES→ PATH B (auto-feature)        │     │
│   │       │NO                                                  │     │
│   │   PAUSE → request human brainstorming                      │     │
│   └────────────────────────────────────────────────────────────┘     │
│   Output: .feature files (@status-todo)                              │
│                                                                      │
│   ═══════════════════════════════════════════════════════════════     │
│                                                                      │
│   1. TECHNICAL DESIGN PHASE                                          │
│   ┌────────────────────────────────────────────────────────────┐     │
│   │  tech-design                                      │     │
│   │  或: 人类已提供的设计文档 (@docs/design.md, openapi.json)   │     │
│   │  Output: technical design document (HOW)                   │     │
│   └────────────────────────────────────────────────────────────┘     │
│                                                                      │
│   2. WORKTREE ISOLATION                                              │
│   ┌────────────────────────────────────────────────────────────┐     │
│   │  git-worktree                                          │     │
│   │  创建隔离分支 + worktree → 安装依赖 → 验证测试基线         │     │
│   │  Output: 干净的隔离工作环境，基线全绿                       │     │
│   └────────────────────────────────────────────────────────────┘     │
│                                                                      │
│   3. PLANNING PHASE                                                  │
│   ┌────────────────────────────────────────────────────────────┐     │
│   │  writing-plans                                         │     │
│   │  .feature files (WHAT) + technical design (HOW)            │     │
│   │    → Task per scenario, with exact files, interfaces,      │     │
│   │      data models FROM the technical design                 │     │
│   └────────────────────────────────────────────────────────────┘     │
│                                                                      │
│   4. EXECUTION PHASE                                                 │
│   ┌────────────────────────────────────────────────────────────┐     │
│   │  ralph-loop (outer)                                    │     │
│   │    subagent-driven-development (middle)                │     │
│   │      behavior-driven-development (inner)                   │     │
│   │    Loop until all @status-todo → @status-done              │     │
│   └────────────────────────────────────────────────────────────┘     │
│                                                                      │
│   5. FINISHING                                                       │
│   ┌────────────────────────────────────────────────────────────┐     │
│   │  finishing-branch                                      │     │
│   │  最终验证 → 完成摘要 → merge / PR / keep / discard         │     │
│   │  → 清理 worktree                                           │     │
│   └────────────────────────────────────────────────────────────┘     │
│                                                                      │
└──────────────────────────────────────────────────────────────────────┘
```

---

## Design Path Decision Tree

```
Requirement arrives, no .feature files
    │
    ▼
Is a human present and available?
    │
    ├── YES → always PATH A (brainstorming)
    │         Human input is higher quality than autonomous design.
    │         Even for small tasks, use the human when available.
    │
    └── NO (autonomous / Ralph Loop mode)
            │
            ▼
        Is the requirement concrete and small?
        (≤8 scenarios, ≤5 rules, explicit details)
            │
            ├── YES → PATH B (auto-feature)
            │           │
            │           ├── Reviewers APPROVE → continue to planning
            │           └── NEEDS_HUMAN_DESIGN → PAUSE loop for human
            │
            └── NO → PAUSE Ralph Loop, request human brainstorming
```

---

## Complete Skill Activation Map

| Situation | Skill | Phase |
|-----------|-------|-------|
| Raw idea, human present | **brainstorming** | 0 |
| Raw idea, autonomous, small scope | **auto-feature** | 0 |
| Raw idea, autonomous, large scope | PAUSE → **brainstorming** | 0 |
| .feature files exist, no technical design | **tech-design** | 1 |
| 人类已提供设计文档 | 跳过 technical-design，直接引用 | 1 |
| 设计完成，准备开始实现 | **git-worktree** | 2 |
| 在 worktree 中，需要计划 | **writing-plans** | 3 |
| 计划存在，开始实现 | **subagent-driven-development** | 4 |
| 持续自主执行 | **ralph-loop** | 4 |
| 实现单个场景 (subagent) | **behavior-driven-development** | 4 |
| 需要写 step definitions | **step-writer** (参考) | 4 |
| 需要运行 behave | **runner** (参考) | 4 |
| 所有场景 @status-done | **finishing-branch** | 5 |
| 上线后发现 Bug | systematic-debugging | — |
| 中途需求/设计变更 | **change-protocol** | — |

---

## Priority Order

User's explicit instructions (CLAUDE.md, AGENTS.md) — highest priority.
XDD skills — override default system behavior.
Default system behavior — lowest priority.

---

## Feature File as Source of Truth

`.feature` files are the single source of truth for WHAT to build.

**Before ANY implementation:**
1. Verify .feature files exist
2. If not, trigger design path A or B
3. If yes, read ALL of them

**@status tags:**
- @status-todo → Needs implementation
- @status-active → In progress (finish first)
- @status-done → Complete and tested
- @status-blocked → Needs human decision

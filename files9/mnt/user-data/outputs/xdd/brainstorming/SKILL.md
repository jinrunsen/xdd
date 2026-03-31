# Brainstorming

> Use before ANY implementation. Refines raw ideas into well-structured .feature files
> through collaborative dialogue. The output of this skill IS the specification.
> Every project goes through this process — even "simple" ones.
> If you were dispatched as a subagent, skip this skill.

---

## Core Principle

**In BDD, the design artifact IS the .feature file.**

Superpowers brainstorming produces a design document.
BDD brainstorming produces Gherkin scenarios — executable specifications
that are simultaneously the design, the acceptance criteria, and the test suite.

But we don't jump straight to Gherkin. We use **Example Mapping** — a structured
discovery technique from the BDD community — to explore the problem space BEFORE
writing scenarios.

---

## Activation

Announce: "I'm using the brainstorming skill to explore requirements
and produce feature specifications."

This skill activates when:
- A human describes something they want to build
- A human says "let's plan this feature" or "help me design this"
- No .feature files exist for the work being discussed
- Existing .feature files need new scenarios added

---

## Process Flow

```
digraph bdd_brainstorming {
    rankdir=TB;

    "Explore project context" [shape=box];
    "Identify user stories" [shape=box];
    "Example Mapping per story" [shape=box];

    subgraph cluster_example_mapping {
        label="Example Mapping (per story)";
        "Discover RULES (acceptance criteria)" [shape=box];
        "Discover EXAMPLES (concrete scenarios)" [shape=box];
        "Surface QUESTIONS (unknowns)" [shape=box];
        "Resolve questions or defer" [shape=box];

        "Discover RULES (acceptance criteria)" ->
            "Discover EXAMPLES (concrete scenarios)";
        "Discover EXAMPLES (concrete scenarios)" ->
            "Surface QUESTIONS (unknowns)";
        "Surface QUESTIONS (unknowns)" ->
            "Resolve questions or defer";
    }

    "Translate examples to Gherkin" [shape=box];
    "Present .feature file section by section" [shape=box];
    "User approves scenarios?" [shape=diamond];
    "Revise based on feedback" [shape=box];
    "Write .feature files + design notes" [shape=box];
    "Dispatch feature reviewer subagent" [shape=box];
    "Feature review passes?" [shape=diamond];
    "Fix review issues" [shape=box];
    "Commit and transition to writing-plans" [shape=box];

    "Explore project context" -> "Identify user stories";
    "Identify user stories" -> "Example Mapping per story";
    "Example Mapping per story" -> "Discover RULES (acceptance criteria)";
    "Resolve questions or defer" -> "Translate examples to Gherkin";
    "Translate examples to Gherkin" -> "Present .feature file section by section";
    "Present .feature file section by section" -> "User approves scenarios?";
    "User approves scenarios?" -> "Revise based on feedback" [label="no"];
    "Revise based on feedback" -> "Present .feature file section by section";
    "User approves scenarios?" -> "Write .feature files + design notes" [label="yes"];
    "Write .feature files + design notes" -> "Dispatch feature reviewer subagent";
    "Dispatch feature reviewer subagent" -> "Feature review passes?";
    "Feature review passes?" -> "Fix review issues" [label="no"];
    "Fix review issues" -> "Dispatch feature reviewer subagent";
    "Feature review passes?" -> "Commit and transition to writing-plans" [label="yes"];
}
```

---

## Phase 1: Explore Project Context

Before asking a single question, understand what exists:

1. **Read project files**: AGENTS.md, CLAUDE.md, README, package.json, etc.
2. **Check for existing .feature files**: Are we extending an existing BDD project?
3. **Check for existing tests**: Are there tests that should become scenarios?
4. **Understand the tech stack**: What BDD framework should we use?

Summarize your understanding and confirm with the human:

> "Based on what I see, this is a [Python/Node/Ruby] project using [framework].
> [There are / There are no] existing feature files. You want to build [X].
> Is that right?"

---

## Phase 2: Identify User Stories

Through conversation, extract user stories. Ask one question at a time.
Prefer multiple-choice when possible.

A user story follows:

```
As a [role]
I want [capability]
So that [benefit]
```

Guide the human toward stories that are:
- **Independent** — can be built and tested alone
- **Negotiable** — details can be refined
- **Valuable** — delivers user or business value
- **Estimable** — can scope the work
- **Small** — completable in one iteration
- **Testable** — can verify with concrete examples

If the request is large, suggest decomposition:

> "This seems like it involves [auth, profiles, permissions] which are
> fairly independent. Should we treat each as a separate story and
> brainstorm them one at a time? I'd suggest starting with [X] since
> [Y and Z] depend on it."

---

## Phase 3: Example Mapping (Per Story)

This is the heart of BDD design. For each user story, we build an Example Map
using four types of information:

```
┌─────────────────────────────────────────────────────────┐
│  🟡 STORY                                               │
│  As a registered user, I want to log in                 │
│  so that I can access my protected resources            │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  🔵 RULE: Valid credentials grant access                │
│  ├── 🟢 EXAMPLE: Alice logs in with correct password    │
│  └── 🟢 EXAMPLE: Bob logs in with correct password      │
│                                                         │
│  🔵 RULE: Invalid credentials are rejected              │
│  ├── 🟢 EXAMPLE: Wrong password → error message         │
│  ├── 🟢 EXAMPLE: Unknown username → same error          │
│  └── 🟢 EXAMPLE: Empty password → validation error      │
│                                                         │
│  🔵 RULE: Account locks after repeated failures         │
│  ├── 🟢 EXAMPLE: 5 failures → 15 min lockout           │
│  ├── 🟢 EXAMPLE: 4 failures then success → counter     │
│  │                resets                                │
│  └── 🔴 QUESTION: What happens after lockout expires?   │
│                                                         │
│  🔴 QUESTION: Do we need rate limiting per IP too?      │
│  🟡 NEW STORY: Password reset (deferred)                │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### How to Facilitate

**Discovering RULES (blue):**

Ask the human about constraints and acceptance criteria. One at a time.

> "What should happen when someone tries to log in with the right credentials?"
> "What about wrong credentials?"
> "Are there any limits on failed attempts?"
> "Are there different types of users with different login flows?"

Each answer becomes a **rule** — a business constraint that governs behavior.

**Discovering EXAMPLES (green):**

For each rule, ask for concrete cases.
Use the **"Friends episode naming convention"**: "The one where..."

> For the rule 'Invalid credentials are rejected':
> - The one where Alice enters the wrong password
> - The one where someone tries a username that doesn't exist
> - The one where the password field is empty
>
> Are there other cases you care about?

Each example is a future Gherkin scenario.

**Surfacing QUESTIONS (red):**

When something is unclear, capture it rather than assume.

> "I notice we haven't discussed what happens after a lockout expires.
> Does the counter reset? Or does the next failure immediately re-lock?
> If you're not sure yet, I'll mark it as a question and we can
> decide before implementation."

**Detecting NEW STORIES (yellow):**

If a rule or example belongs to a different capability, split it:

> "Password reset seems like its own story — it has different actors,
> different rules. Let me capture it as a separate story and we can
> brainstorm it after we finish authentication."

### Healthy Map Signals

| Signal | Meaning |
|--------|---------|
| Many 🔴 questions | Story not ready. Resolve questions first. |
| Many 🔵 rules | Story too big. Slice it. |
| Many 🟢 examples under one rule | Rule might be too complex. Tease apart. |
| Few 🟢 examples | Simple story. That's fine! |
| Rules with zero examples | If everyone understands the rule, no example needed. |

---

## Phase 3.5: 需求完整性检查

Example Mapping 擅长发现行为场景，但不会自动引导你去想异常、约束、NFR。
在翻译为 Gherkin 之前，用以下检查清单扫描遗漏。

**不是每一类都必须有场景。** 只在发现空白时问人类。

```
□ 1. 主场景 — 最小可验证价值路径是否已覆盖？
□ 2. 正常场景 — 不同合法输入组合是否已覆盖？
□ 3. 异常场景：
     □ 重复提交 / 并发操作
     □ 数据不一致
     □ 资源异常（不存在、已删除、已过期）
     □ 时序异常（操作顺序错误）
     □ 网络异常（超时、中断）
□ 4. 约束：
     □ 字段输入约束（长度、特殊字符、空值）
     □ 权限约束（角色 / 权限矩阵）
     □ 限额约束（授权使用 / 系统上限）
     □ 唯一性约束
□ 5. UI 需求（如涉及前端）
□ 6. 技术需求（可靠性 / 可扩展性 / 可维护性 — 标记 @technical）
□ 7. 测试需求（可测试性、模拟工具需求）
```

对每个发现的空白，问人类（一次一个）：
> "异常场景中，我没看到并发操作的情况。两个人同时提交同一个表单会怎样？需要覆盖吗？"

如果人类说不需要 → 跳过。如果需要 → 加到 Example Map 的绿色卡片中。

---

## Phase 4: Translate Examples to Gherkin

Once the Example Map is complete (or at least the questions are resolved/deferred),
translate green examples into Gherkin scenarios.

### Translation Rules

1. **One example = one scenario** (usually)
2. **纯业务语言 — 绝不使用技术术语**（如果领域专家看不懂，重写）
3. **声明式 — 描述 WHAT，不是 HOW**
4. **Use domain vocabulary** — the human's words, not technical jargon
5. **Parameterize** — use concrete values, not abstractions
6. **Tag @status-todo** — nothing is implemented yet
7. **多数据组合用 Scenario Outline + Examples** — 避免重复场景
8. **公共前提用 Background** — 不要在每个场景重复
9. **When 描述用户行为，Then 描述用户观测结果** — 不要在 Then 后写新的用户行为
10. **场景名称必须具体** — ✅ "创建长度超过50字符的分组被拒绝" ❌ "创建超长名称分组被拒绝"

### 业务语言检查

**❌ 技术语言（禁止）**:
```gherkin
When 我 POST 到 "/api/auth/login" 端点
Then HTTP 状态码应该是 200
And JWT 令牌应该在响应头中
```

**✅ 业务语言（使用）**:
```gherkin
When 我输入我的凭证并提交
Then 我应该看到 "欢迎回来"
And 我应该已登录到我的账户
```

**❌ 命令式（太过细节）**:
```gherkin
When 我在邮箱字段输入 "user@example.com"
And 我在密码字段输入 "password123"
And 我点击登录按钮
```

**✅ 声明式**:
```gherkin
When 我使用有效凭证登录
```

### Translation Example

**Green card**: "The one where Alice enters the wrong password"

```gherkin
@status-todo
Scenario: Login fails with incorrect password
  Given a user "alice" with password "secure123" exists
  When "alice" attempts to log in with password "wrongpass"
  Then the login should fail
  And the error message should say "Invalid credentials"
```

**Not this (too technical):**
```gherkin
# BAD
Scenario: POST /api/auth returns 401
  Given a record in users table with username="alice"
  When POST /api/auth with body {"user":"alice","pass":"wrong"}
  Then response status should be 401
```

**Not this (too vague):**
```gherkin
# BAD
Scenario: Bad login
  Given a user
  When they log in wrong
  Then it fails
```

---

## Phase 5: Present and Get Approval

Present the .feature file to the human **section by section** (not all at once).

For each Feature block:
1. Show the Feature description (As a / I want / So that)
2. Show the scenarios under it
3. Ask: "Does this capture what you had in mind? Anything missing or wrong?"
4. Revise if needed before moving to the next Feature

After all Features are reviewed:

> "Here's the complete set of scenarios I've drafted:
> - features/auth.feature: 6 scenarios
> - features/session.feature: 4 scenarios
>
> I'll also save a brief design notes file covering the technical
> approach and any deferred questions. Want to review the full
> files before I commit them?"

---

## Phase 6: Write Output Files

### Feature Files

Save to: `features/<domain>.feature` (or project convention)

```gherkin
# features/auth.feature
Feature: User Authentication
  As a registered user
  I want to log into the system
  So that I can access protected resources

  # --- Rule: Valid credentials grant access ---

  @status-todo
  Scenario: Successful login with valid credentials
    Given a user "alice" with password "secure123" exists
    When "alice" logs in with password "secure123"
    Then the login should succeed
    And an access token should be returned

  # --- Rule: Invalid credentials are rejected ---

  @status-todo
  Scenario: Login fails with incorrect password
    ...

  @status-todo
  Scenario: Login fails with unknown username
    ...
```

Note: **Rules become Gherkin comments** that group related scenarios.
This preserves the structure from Example Mapping.

### Design Notes

Save to: `docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md`

This is a LIGHTWEIGHT document (not a full design doc). It captures:

```markdown
# Auth Feature — Design Notes

## Technical Approach
- BDD framework: behave (Python)
- Auth method: JWT tokens
- Password hashing: bcrypt

## Example Map Summary
- 3 rules, 6 scenarios, 0 open questions
- See features/auth.feature for full spec

## Deferred
- Password reset (separate story)
- Rate limiting per IP (question — decide before v2)

## Architecture Notes
- Login endpoint: POST /api/auth/login
- Token storage: httpOnly cookie
- User model: extends existing User in src/models/
```

This file is for HUMAN reference and architectural context.
The .feature files are the actual specification.

### Questions File (if any unresolved)

If there are unresolved questions, save them:

```markdown
# docs/superpowers/specs/YYYY-MM-DD-<topic>-questions.md

## Open Questions

1. **What happens after lockout expires?**
   Context: Rule "Account locks after repeated failures"
   Options: (a) counter resets to 0, (b) next failure re-locks immediately
   Impact: Affects scenario "Lockout duration" in auth.feature
   Owner: [needs product decision]

2. **Do we need IP-based rate limiting?**
   Context: Security concern raised during Example Mapping
   Impact: May add new Feature file or new rule to auth.feature
   Owner: [needs security team input]
```

Scenarios that depend on unresolved questions get tagged `@status-blocked`
with a comment referencing the question.

---

## Phase 7: Feature Review (Subagent)

Dispatch a feature-reviewer subagent to check the .feature files.
Use `./feature-reviewer-prompt.md`.

The reviewer checks:
- ✅ Scenarios use declarative business language (not implementation details)
- ✅ Each scenario tests one behavior (Cardinal Rule of BDD)
- ✅ Given/When/Then steps are reusable across scenarios
- ✅ No contradictions between scenarios
- ✅ No gaps — rules from Example Map all have scenarios
- ✅ No @status-blocked without a matching question in the questions file
- ✅ Step wording is consistent (same action = same words)
- ❌ No over-specification (implementation details in scenarios)
- ❌ No under-specification (vague assertions like "it should work")

If the reviewer finds issues, fix them and re-review.

---

## Phase 8: Commit and Transition

```bash
git add features/ docs/superpowers/specs/
git commit -m "spec(bdd): feature specification for [topic]

Example Mapping complete:
- X rules discovered
- Y scenarios written
- Z questions [resolved/deferred]

Feature files:
- features/auth.feature (N scenarios)
- features/session.feature (M scenarios)"
```

Then transition:

> "Feature specification is complete. Next step: I'll use
> writing-plans to create the implementation plan from these
> scenarios, then subagent-driven-development to implement them.
> Ready to proceed?"

---

## Scope Assessment

If the request involves multiple independent subsystems:

1. **Flag it immediately**:
   > "This involves [auth, billing, notifications] which are fairly
   > independent subsystems. I recommend we brainstorm each separately
   > so each gets its own .feature file, plan, and implementation cycle."

2. **Help decompose**: Identify dependencies between subsystems
3. **Suggest order**: Build foundations first
4. **Each subsystem**: Gets its own brainstorming session → .feature file → plan → Ralph Loop

---

## Existing Project Adaptation

If the project already has code but no .feature files:

1. **Read the codebase** to understand existing behavior
2. **Propose "retrofit" scenarios** that describe what already works
3. **Tag existing behavior as @status-done** (we'll verify in implementation)
4. **Add new behavior as @status-todo**
5. **Note**: First Ralph Loop iteration should verify @status-done scenarios
   actually pass — this catches assumptions

---

## Interaction with Other Skills

| Next Skill | When |
|------------|------|
| writing-plans | After .feature files are approved and committed |
| behavior-driven-development | NOT directly — brainstorming produces specs, not code |
| ralph-loop | After plans are created, to drive implementation |
| systematic-debugging | If existing code contradicts expected behavior during retrofit |

---
name: bdd
description: Use when implementing any feature or bugfix, before writing implementation code, must writing scenario in feature file first
---

# Behave-Driven Development (BDD)

## Overview

Write the test feature first. Watch it fail. Write minimal code to pass.

**Core principle:** If you didn't watch the test fail, you don't know if it tests the right thing.

**Violating the letter of the rules is violating the spirit of the rules.**

## 执行输出与上下文优化（重要）

behave 默认 pretty 格式会输出每个场景的每一步详情，已通过的场景也会全量输出。这些冗余内容进入 AI 上下文会浪费大量 token，必须严格控制。

**执行 behave 时必须遵守以下规则：**

1. **日常执行用 `progress3` 格式**：只输出点号和失败详情，不输出通过的步骤
   ```bash
   behave -f progress3 --no-capture --stop features/
   ```

2. **查看失败详情时限制输出**：用 `tail` 截取尾部
   ```bash
   behave -f plain --no-capture --stop features/ 2>&1 | tail -50
   ```

3. **检查 undefined steps 用 dry-run + grep**：不执行，只提取未定义的 step
   ```bash
   behave --dry-run --no-snippets=false features/ 2>&1 | grep -A2 "undefined\|You can implement"
   ```

4. **禁止使用默认 pretty 格式执行全量测试**

5. **排除 pending 场景**：始终加 `--tags="not @pending"`

## BDD 主流程

收到用户需求或 bug 描述后，按以下流程判断和执行：

```dot
digraph bdd_flow {
    rankdir=TB;
    node [shape=box, style=filled];

    start [label="收到需求/Bug", shape=doublecircle, fillcolor="#ffffcc"];
    check_feature [label="需求/Bug 是否已有\n对应的 feature 场景？", shape=diamond, fillcolor="#fff0cc"];
    write_feature [label="使用 bdd-feature-writer\n补充 feature 场景", fillcolor="#ffcccc"];
    run_test [label="使用 bdd-runner\n执行用例测试", fillcolor="#cce5ff"];
    check_result [label="测试结果？", shape=diamond, fillcolor="#fff0cc"];
    check_undefined [label="是否有\nundefined steps？", shape=diamond, fillcolor="#fff0cc"];
    write_steps [label="使用 bdd-step-writer\n补充 step definitions", fillcolor="#ffcccc"];
    write_code [label="编写/修改\n最小实现代码", fillcolor="#ccffcc"];
    check_stuck [label="该场景累计是否\n超过30分钟或5轮？", shape=diamond, fillcolor="#fff0cc"];
    mark_pending [label="给场景打上\n@pending @hard 标签\n跳过该场景", fillcolor="#ffccff"];
    all_pass [label="全部场景通过\nCOMPLETE", shape=doublecircle, fillcolor="#ccffcc"];

    start -> check_feature;
    check_feature -> run_test [label="是"];
    check_feature -> write_feature [label="否"];
    write_feature -> run_test;
    run_test -> check_result;
    check_result -> all_pass [label="全部通过"];
    check_result -> check_undefined [label="有失败"];
    check_undefined -> write_steps [label="是，有 undefined"];
    check_undefined -> check_stuck [label="否，是代码逻辑失败"];
    write_steps -> run_test;
    check_stuck -> mark_pending [label="是，超限"];
    check_stuck -> write_code [label="否，继续"];
    write_code -> run_test;
    mark_pending -> run_test;
}
```

### 流程说明

1. **检查用例覆盖**：收到需求或 bug 后，先检查现有 feature 文件中是否已有对应场景
   - 已有 → 直接执行测试
   - 没有 → 使用 `bdd-feature-writer` skill 补充 feature 场景

2. **执行测试**：使用 `bdd-runner` skill 执行 behave 测试

3. **分析失败原因**：
   - **undefined steps** → 使用 `bdd-step-writer` skill 补充 step definitions，然后重新执行测试
   - **代码逻辑失败** → 编写/修改最小实现代码，然后重新执行测试

4. **卡住保护**：如果某个场景累计超过 30 分钟或 5 轮代码改动仍未通过：
   - 给该场景打上 `@pending` 和 `@hard` 标签
   - 跳过该场景，继续处理其他场景

5. **文档约束**：如果用户指定了 API 文档或设计文档，编码时必须遵守文档约束

## When to Use

**Always:**
- New features
- Bug fixes
- Refactoring
- Behavior changes

**Exceptions (ask your human partner):**
- Throwaway prototypes
- Generated code
- Configuration files

Thinking "skip BDD just this once"? Stop. That's rationalization.

## The Iron Law

```
NO PRODUCTION CODE WITHOUT A FAILING TEST FIRST
```

Write code before the test? Delete it. Start over.

**No exceptions:**
- Don't keep it as "reference"
- Don't "adapt" it while writing tests
- Don't look at it
- Delete means delete

Implement fresh from tests. Period.

## Red-Green-Refactor

```dot
digraph tdd_cycle {
    rankdir=LR;
    red [label="RED\nWrite failing feature", shape=box, style=filled, fillcolor="#ffcccc"];
    verify_red [label="Verify fails\ncorrectly", shape=diamond];
    green [label="GREEN\nMinimal code", shape=box, style=filled, fillcolor="#ccffcc"];
    verify_green [label="Verify passes\nAll green", shape=diamond];
    refactor [label="REFACTOR\nClean up", shape=box, style=filled, fillcolor="#ccccff"];
    next [label="Next", shape=ellipse];

    red -> verify_red;
    verify_red -> green [label="yes"];
    verify_red -> red [label="wrong\nfailure"];
    green -> verify_green;
    verify_green -> refactor [label="yes"];
    verify_green -> green [label="no"];
    refactor -> verify_green [label="stay\ngreen"];
    verify_green -> next;
    next -> red;
}
```

### RED - Write Failing Feature

使用 `bdd-feature-writer` skill 编写场景，描述期望行为。

<Good>
```gherkin
Scenario: 空邮箱被拒绝
  Given 用户在注册页面
  When 用户提交空邮箱
  Then 应该看到错误信息 "邮箱不能为空"
```
一个行为，清晰命名，具体示例
</Good>

<Bad>
```gherkin
Scenario: 表单验证
  Given 用户在注册页面
  When 用户提交各种无效数据
  Then 应该看到错误信息
```
模糊，测试多个行为
</Bad>

**Requirements:**
- One behavior per scenario
- Clear scenario name
- Concrete examples (not abstract placeholders)

### Verify RED - Watch It Fail

**MANDATORY. Never skip.**

使用 `bdd-runner` skill 执行测试（用 progress3 减少输出）：

```bash
behave -f progress3 --no-capture --stop features/xxx.feature
```

如果需要看失败详情：
```bash
behave -f plain --no-capture --stop features/xxx.feature 2>&1 | tail -30
```

Confirm:
- Test fails (not errors)
- Failure message is expected
- Fails because feature missing (not typos)

**Test passes?** You're testing existing behavior. Fix scenario.

**Test errors with undefined steps?** 使用 `bdd-step-writer` skill 补充 step definitions，再重新验证。

### GREEN - Minimal Code

Write simplest code to pass the test.

如果用户提供了 API 文档或设计文档，编码时必须遵守文档中的接口定义、数据结构和业务规则。

Don't add features, refactor other code, or "improve" beyond the test.

### Verify GREEN - Watch It Pass

**MANDATORY.**

```bash
behave -f progress3 --no-capture --stop features/xxx.feature
```

如果需要确认全量回归：
```bash
behave -f progress3 --tags="not @pending" features/ 2>&1 | tail -5
```

Confirm:
- Test passes
- Other tests still pass
- Output pristine (no errors, warnings)

**Test fails?** Fix code, not test.

**Other tests fail?** Fix now.

### REFACTOR - Clean Up

After green only:
- Remove duplication
- Improve names
- Extract helpers

Keep tests green. Don't add behavior.

### Repeat

Next failing scenario for next feature.

## 卡住保护机制

当某个场景持续失败时：

**触发条件（满足任一）：**
- 该场景累计处理时间超过 30 分钟
- 该场景累计代码改动超过 5 轮仍未通过

**处理方式：**
1. 在该场景上方添加 `@pending @hard` 标签
2. 跳过该场景继续处理其他场景
3. 告知用户哪些场景被标记为 hard

```gherkin
@pending @hard
Scenario: 某个复杂场景
  Given ...
  When ...
  Then ...
```

执行时排除这些场景：
```bash
behave -f progress3 --tags="not @pending" --no-capture --stop features/
```

## Good Scenarios

| Quality | Good | Bad |
|---------|------|-----|
| **Minimal** | One behavior per scenario | Scenario tests login, validation, and redirect |
| **Clear** | Scenario name describes behavior | `Scenario: test1` |
| **Business language** | `Given I am logged in as admin` | `Given I POST {"user":"admin"} to /api/auth` |
| **Concrete** | Use realistic names/values | "User A", "Item 1" |

## Common Rationalizations

| Excuse | Reality |
|--------|---------|
| "Too simple to test" | Simple code breaks. Scenario takes 30 seconds. |
| "I'll test after" | Tests passing immediately prove nothing. |
| "Need to explore first" | Fine. Throw away exploration, start with BDD. |
| "Test hard = design unclear" | Listen to test. Hard to test = hard to use. |
| "BDD will slow me down" | BDD faster than debugging. Pragmatic = test-first. |
| "Existing code has no tests" | You're improving it. Add scenarios for existing code. |

## Red Flags - STOP and Start Over

- Code before scenario
- Scenario after implementation
- Test passes immediately
- Can't explain why test failed
- Scenarios added "later"
- Rationalizing "just this once"

**All of these mean: Delete code. Start over with BDD.**

## Verification Checklist

Before marking work complete:

- [ ] Every new behavior has a feature scenario
- [ ] Watched each scenario fail before implementing
- [ ] Each scenario failed for expected reason (feature missing, not typo)
- [ ] Wrote minimal code to pass each scenario
- [ ] All scenarios pass (excluding @pending)
- [ ] Output pristine (no errors, warnings)
- [ ] Edge cases and errors covered
- [ ] Hard scenarios properly tagged with @pending @hard

Can't check all boxes? You skipped BDD. Start over.

## Final Rule

```
Production code → scenario exists and failed first
Otherwise → not BDD
```

No exceptions without your human partner's permission.

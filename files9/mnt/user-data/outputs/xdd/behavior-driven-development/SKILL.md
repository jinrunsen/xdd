# Behavior-Driven Development (BDD)

> Use when implementing features — the core inner loop.
> Enforces SCENARIO-RED-GREEN-REFACTOR: write Gherkin scenario, watch it fail, write minimal code, watch it pass.
> If you were dispatched as a subagent, skip the activation announcement.

---

## Iron Law

**NO PRODUCTION CODE WITHOUT A FAILING SCENARIO STEP FIRST.**

Write code before the scenario step fails? Delete it. Start over. No exceptions.
This is not a suggestion. This is a system constraint.

**Violating the letter of the rules is violating the spirit of the rules.**

---

## 激活

宣告: "I'm using the behavior-driven-development skill for this implementation."

Always use for: new features, bug fixes, refactoring, behavior changes.
Exceptions (ask human): throwaway prototypes, generated code, config files.

Thinking "skip BDD just this once"? Stop. That's rationalization.

---

## behave 执行规则（AI 上下文优化——严格遵守）

behave 默认 pretty 格式会输出所有场景的每一步详情，包括已通过的场景。
这些冗余输出会大量占用 AI 上下文窗口。**必须控制输出量。**

### 推荐执行方式

| 场景 | 命令 | 理由 |
|------|------|------|
| 日常执行 | `behave -f progress3 --no-capture --stop features/` | 点号输出，失败即停 |
| 查看失败详情 | `behave -f plain --no-capture --stop features/ 2>&1 \| tail -50` | 只看尾部 |
| 检查 undefined | `behave --dry-run --no-snippets=false features/ 2>&1 \| grep -A2 "undefined\|You can implement"` | 只提取未定义 |
| 全量回归 | `behave -f progress3 --tags="not @pending" features/` | 排除 pending |
| 调试单个场景 | `behave -f plain --no-capture features/x.feature:行号` | 单场景可用 plain |

### 禁止的执行方式

```bash
# 禁止：pretty 格式输出所有步骤详情，浪费上下文
behave features/
behave -f pretty features/

# 禁止：不加 --stop 会跑完所有场景，大量失败输出
behave -f plain features/
```

---

## BDD 主流程

```
收到场景任务
    │
    ▼
场景是否已有对应的 step definitions？
    │
    ├── 有 → 直接执行 RED
    │
    └── 没有或不确定 → 用 dry-run 检查
         behave --dry-run --no-snippets=false features/x.feature
         │
         ├── 有 undefined steps → 写 step definition 骨架
         │   （只写骨架：raise NotImplementedError）
         │   → 重新执行 RED
         │
         └── 全部 defined → 执行 RED
                │
    ┌───────────┘
    ▼
RED: 运行场景 → 必须失败
    │
    ├── 场景失败（预期的失败原因）→ 继续 GREEN ✓
    ├── 场景失败（非预期原因：import error, env issue）→ 修环境，不是写代码
    └── 场景通过 → 你测的是已有行为，修改场景
    │
    ▼
GREEN: 写最小代码让场景通过
    │ 如果有外部文档（API doc / design doc），编码必须遵守
    │ 如果有技术设计文档，实现必须遵守接口和数据模型定义
    │
    ▼
验证 GREEN:
    behave -f progress3 --no-capture --stop features/x.feature
    │
    ├── 通过 → 全量回归
    │   behave -f progress3 --tags="not @pending" features/ 2>&1 | tail -5
    │   │
    │   ├── 全通过 → REFACTOR
    │   └── 有回归 → 先修回归，再继续
    │
    └── 不通过 → 修代码（不是改测试），重跑
    │
    ▼
REFACTOR: 全绿后才清理代码
    │ 不增加行为，只改结构
    │ 改完重跑确认仍全绿
    │
    ▼
COMMIT:
    git add -A
    git commit -m "feat: [场景名称]"
    │
    ▼
更新标签: @status-active → @status-done
    │
    ▼
下一个场景
```

---

## RED — 写失败场景

场景由 brainstorming / auto-feature / feature-writer 产出。
此阶段的职责是让场景从"规格"变成"可执行的失败测试"。

### undefined steps 处理（关键微循环）

RED 阶段最常见的情况不是 assertion failure，而是 undefined step error。

```
执行场景 → undefined steps?
    │
    ├── 是 → 写 step definition 骨架
    │        只写装饰器 + raise NotImplementedError
    │        不写任何实现逻辑
    │        → 重新执行 → 确认失败原因是 NotImplementedError
    │                       （而非 undefined）
    │        → 这才是正确的 RED
    │
    └── 否 → 失败原因是什么？
              ├── 预期的 assertion failure → 正确的 RED ✓
              ├── import error / env issue → 修环境
              └── 场景直接通过 → 测的是已有行为，修场景
```

### Step Definition 骨架编写规则

```python
# features/steps/auth_steps.py
from behave import given, when, then

@given('a user "{username}" with password "{password}" exists')
def step_impl(context, username, password):
    raise NotImplementedError('STEP: Given a user exists')

@when('"{username}" logs in with password "{password}"')
def step_impl(context, username, password):
    raise NotImplementedError('STEP: When user logs in')

@then('the login should succeed')
def step_impl(context):
    raise NotImplementedError('STEP: Then login should succeed')
```

### RED 验证

```bash
behave -f progress3 --no-capture --stop features/auth.feature
# 预期：F（失败）
# 如果需要详情：
behave -f plain --no-capture --stop features/auth.feature 2>&1 | tail -30
```

确认：
- 场景失败（不是 error）
- 失败消息是预期的（NotImplementedError 或 assertion failure）
- 失败是因为功能缺失（不是因为 typo 或环境问题）

**场景直接通过？** 你在测试已有行为。修改场景。

---

## GREEN — 最小实现

写最简单的代码让场景通过。

### 约束

- 如果有**技术设计文档**：遵守其中的接口定义、数据模型、API 合约
- 如果有**外部文档**（openapi.json, design.md）：编码必须遵守文档约束
- 不要添加场景没要求的功能
- 不要重构其他代码
- 不要"改进"超出场景范围的东西

### Step Definition 实现规则

将骨架中的 `raise NotImplementedError` 替换为实际实现：

```python
@given('a user "{username}" with password "{password}" exists')
def step_impl(context, username, password):
    context.user = create_user(username=username, password=password)

@when('"{username}" logs in with password "{password}"')
def step_impl(context, username, password):
    context.response = login(username=username, password=password)

@then('the login should succeed')
def step_impl(context):
    assert context.response.status_code == 200, \
        f"Expected 200 but got {context.response.status_code}"
```

**Step definition 编写要点**：
- **Thin steps**: step 调用 helper/service，不放业务逻辑
- **可复用措辞**: 用参数化 step，同样的动作用同样的文字
- **有意义的失败信息**: `assert cond, f"Expected X but got {actual!r}"`
- **context 对象**: 在 step 间传递状态（context.response, context.user）
- **Table data**: `context.table` 获取表格数据
- **不用 sleep()**: 用 wait/polling helper

### GREEN 验证

```bash
# 单场景
behave -f progress3 --no-capture --stop features/auth.feature

# 全量回归（确认没破坏其他场景）
behave -f progress3 --tags="not @pending" features/ 2>&1 | tail -5
```

**场景不通过？** 修代码，不是改测试。
**其他场景失败了？** 现在就修，不要留到后面。

---

## REFACTOR — 清理

全绿之后才能重构。

- 消除重复
- 改善命名
- 提取 helper
- 保持全绿，不增加行为

```bash
# 重构后验证
behave -f progress3 --tags="not @pending" features/ 2>&1 | tail -5
```

---

## 卡住保护机制（@pending @hard）

当某个场景持续失败时，不能无限循环。

**触发条件（满足任一）**：
- 该场景累计处理时间超过 30 分钟
- 该场景累计代码改动超过 5 轮仍未通过

**处理方式**：

1. 在场景上方添加 `@pending @hard` 标签
2. 跳过该场景，继续下一个
3. 报告哪些场景被标记为 hard

```gherkin
@pending @hard
@status-todo
Scenario: 某个复杂场景
  Given ...
  When ...
  Then ...
```

4. 执行时排除：
```bash
behave -f progress3 --tags="not @pending" --no-capture --stop features/
```

**@pending @hard 不是 @status-blocked**：
- `@pending @hard` = 技术上暂时搞不定，跳过继续（behave 原生标签）
- `@status-blocked` = 需要人类做产品/业务决策才能继续

两者可以共存在同一个场景上。

---

## 标签体系

### 进度追踪标签（我们的）

- `@status-todo` — 未实现
- `@status-active` — 正在实现（同时只有一个）
- `@status-done` — 已实现且通过
- `@status-blocked` — 需要人类决定

### behave 原生标签

- `@pending` — behave 会跳过此场景
- `@hard` — 我们的标记，表示"技术上暂时搞不定"
- `@wip` — Work in progress

### 共存规则

```gherkin
# 正常实现中的场景
@status-active
Scenario: ...

# 搞不定暂时跳过的场景
@pending @hard
@status-todo
Scenario: ...

# 需要人类做决定的场景
@status-blocked
Scenario: ...
# 如果同时也搞不定：
@pending @hard
@status-blocked
Scenario: ...
```

---

## 信号发射

在 BDD 循环中如果发现**上游问题**（不是当前任务的代码问题），发信号给 coordinator。

**什么时候发信号**：
- RED 阶段发现场景描述不完整 → `SCENARIO_INCOMPLETE`
- GREEN 阶段发现技术设计有空白 → `DESIGN_GAP`
- GREEN 阶段发现 API 文档和实际行为矛盾 → `DESIGN_CONFLICT`
- REFACTOR 阶段发现性能隐患 → `NFR_CONCERN`

**什么时候不发信号**：
- 代码 bug（自己修）
- 测试不通过（修代码或改 step）
- 环境问题（修环境）

---

## 验证清单

标记任务完成前：

- [ ] 每个新行为都有对应的 feature 场景
- [ ] 看着每个场景先失败再实现
- [ ] 每个场景的失败原因是预期的（功能缺失，不是 typo）
- [ ] 写了最小代码让每个场景通过
- [ ] 所有场景通过（不含 @pending）
- [ ] 输出干净（无 error, warning）
- [ ] 边界情况和错误情况已覆盖
- [ ] 被卡住的场景已标记 @pending @hard
- [ ] 遵守了技术设计文档中的接口和数据模型
- [ ] 遵守了外部文档约束（如有）

Cannot check all boxes? You skipped BDD. Start over.

---

## Anti-Patterns

| 红旗 | 含义 |
|------|------|
| 先写代码后写场景 | 不是 BDD。删除代码，从场景开始 |
| 场景直接通过 | 测的是已有行为。修改场景 |
| 说不清为什么场景失败了 | 你不理解测试。停下来搞清楚 |
| "这次先跳过 BDD" | 合理化。不允许。 |
| 改测试让它通过 | 修代码，不是改测试 |
| 一个场景测多个行为 | 拆成多个场景 |
| 场景用技术语言 | 重写成业务语言 |

---

## 与其他 Skills 的交互

| Skill | 关系 |
|-------|------|
| brainstorming / auto-feature | UPSTREAM — 产出 .feature 文件 |
| feature-writer | 参考 — feature 编写的业务语言规范 |
| step-writer | 参考 — step definition 编写的技术细节 |
| runner | 参考 — behave 执行的配置和命令 |
| tech-design / auto-tech-design | 参考 — 实现时遵守的技术约束 |
| subagent-driven-development | 上层 — coordinator 用本 skill 指导 implementer |
| change-protocol | 反馈 — 发现上游问题时发信号 |
| systematic-debugging | 伙伴 — 场景意外失败时切换到排查 |

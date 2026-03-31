# XDD 用户手册

---

## 目录

1. [快速入门：5 种常见场景](#1-快速入门)
2. [入口 Skill 速查表](#2-入口-skill-速查表)
3. [场景 A：从零开始做一个新功能](#3-场景-a从零开始做一个新功能)
4. [场景 B：在现有项目上加功能](#4-场景-b在现有项目上加功能)
5. [场景 C：修 Bug](#5-场景-c修-bug)
6. [场景 D：让 AI 自主跑一整夜](#6-场景-d让-ai-自主跑一整夜ralph-loop)
7. [场景 E：中途改需求](#7-场景-e中途改需求)
8. [观察进度](#8-观察进度)
9. [观察信号](#9-观察信号)
10. [何时干预](#10-何时干预干预决策树)
11. [异常排查手册](#11-异常排查手册)
12. [制品文件一览](#12-制品文件一览)

---

## 1. 快速入门

### 你需要先准备什么

开始之前，检查这几项：

```bash
# 1. BDD 框架已安装
#    Python: pip install behave
#    Node:   npm install --save-dev @cucumber/cucumber
#    Ruby:   gem install cucumber

# 2. 项目有 AGENTS.md 或 CLAUDE.md（推荐）
#    写明：语言、框架、代码规范、测试约定

# 3. Skills 已安装（具体取决于你的 agent 平台）
```

### 30 秒判断：我该用哪个入口？

```
你有 .feature 文件吗？
  │
  ├── 没有 → 你在电脑前吗？
  │           ├── 是 → 场景 A 或 B（交互式设计）
  │           └── 否 → 场景 D（自主 Ralph Loop）
  │
  └── 有 → 都实现了吗（@status-done）？
            ├── 有 @status-todo → 继续实现（场景 B 的实现阶段）
            ├── 全部 @status-done → 你在加新功能？→ 场景 B
            └── 有 @status-blocked → 先解决 blocked，再继续
```

---

## 2. 入口 Skill 速查表

| 你想做的事 | 入口提示词 | 触发的 Skill |
|-----------|-----------|-------------|
| 从零设计一个新功能 | "帮我设计 [功能]" | `xdd:brainstorming` |
| 给已有代码补 .feature | "帮我为现有代码补充行为规格" | `xdd:brainstorming`（retrofit 模式） |
| 已有 .feature，做技术设计 | "为这些场景做技术设计" | `xdd:tech-design` |
| 已有设计，创建隔离环境 | "创建 worktree 准备开发" | `xdd:git-worktree` |
| 已有设计，写实现计划 | "根据设计写实现计划" | `xdd:writing-plans` |
| 已有计划，开始实现 | "按计划实现这些场景" | `xdd:subagent-driven-development` |
| 一条龙自主跑完 | "用 Ralph Loop 完成 REQUIREMENT.md 中的功能" | `xdd:ralph-loop` |
| 修 Bug | "这个场景失败了，帮我排查" | `systematic-debugging` + `xdd:behavior-driven-development` |
| 需求变了 | 直接编辑 .feature 或创建 CHANGE_REQUEST.md | 下次迭代自动检测 |
| 所有场景完成，准备合并 | "功能完成了，准备合并" | `xdd:finishing-branch` |

---

## 3. 场景 A：从零开始做一个新功能

### 适用：全新项目，或项目上一个全新的独立功能模块

### 阶段 1：行为设计（你 + AI 对话）

**入口提示词**：
```
我想做一个 [功能描述]。帮我用 Example Mapping 来梳理需求，
然后输出 .feature 文件。
```

**你需要先检视的内容**：
- 你对需求的理解（准备好回答 AI 的问题）
- 项目的 README / AGENTS.md（AI 会读这些来理解技术栈）

**AI 会做什么**：
1. 问你确认性问题（一次一个，不会一次全问）
2. 建 Example Map：Story → Rules → Examples → Questions
3. 把 Examples 翻译成 Gherkin 场景
4. 分段给你看，你逐段确认
5. 派 feature-reviewer subagent 检查 Gherkin 质量
6. 提交 .feature 文件

**你要注意的**：
- AI 问你 "还有其他情况吗？" 时，认真想想边界情况
- 红色卡片（Questions）必须解决或明确标记 @status-blocked
- 确认时仔细看每个 Then 步骤——断言太宽松后面会出问题

**阶段 1 完成标志**：
```
features/xxx.feature 已提交
所有场景标记 @status-todo（或部分 @status-blocked）
docs/superpowers/specs/ 下有设计笔记
```

### 阶段 2：技术设计（你 + AI 协作 或 AI 自主）

**入口提示词**：
```
.feature 文件已经就绪，为这些场景做技术设计。
需要包括：领域模型、API 定义、数据模型、接口抽象、变更影响分析。
```

**你需要先检视的内容**：
- .feature 文件（确认阶段 1 的产出你满意）
- 现有代码的架构（AI 会读，但你可以提前指出关键文件）

**AI 会做什么**：
1. 分析代码库（架构风格、现有模式、命名约定）
2. 提取领域模型（实体、值对象、聚合、领域事件）
3. 设计 API 合约（端点、请求响应格式）
4. 设计数据模型（表结构、迁移计划）
5. 设计接口抽象（层间合约）
6. 做变更影响分析（新建/修改哪些文件）
7. 画数据流（每个场景的数据怎么流）
8. 逐节给你看，你确认

**你要重点审查的**：
- **API 合约**：URL 结构、请求响应格式是否和你现有 API 风格一致
- **数据模型**：字段类型、索引、外键是否合理
- **接口设计**：抽象层级是否合适（不过度也不不足）
- **变更影响**：有没有漏掉的文件

**阶段 2 完成标志**：
```
docs/superpowers/designs/xxx-technical-design.md 已提交
文档中每个章节都经过你的确认
```

### 阶段 2.5：创建 Worktree（自动）

**入口提示词**：
```
设计完成，创建隔离工作环境准备开发。
```

**AI 会做什么**：
1. 从 feature 名称派生分支名（`feature/2026-03-31-xxx`）
2. 创建 git worktree + 新分支
3. 在 worktree 中安装依赖
4. 运行已有测试/场景验证基线干净

**你要注意的**：
- 如果基线测试有失败 → AI 会 PAUSE → 先在主分支修复再继续
- 绝不在红色基线上开始新功能开发

**阶段 2.5 完成标志**：
```
Worktree ready at .worktrees/xxx/
Branch: feature/2026-03-31-xxx
Baseline: all green
```

### 阶段 3：写计划（AI 自动）

**入口提示词**：
```
.feature 和技术设计都好了，写实现计划。
```

**AI 会做什么**：
1. 读 .feature 文件 + 技术设计文档
2. 分析步骤定义复用情况
3. 按架构层级+场景依赖确定顺序
4. 为每个场景生成自包含的任务描述
5. 每个任务包含：场景文本、要实现的接口、要创建/修改的文件、BDD 循环步骤

**你要检视的**：
- 任务顺序是否合理（基础先做）
- 每个任务是否自包含（subagent 不需要额外信息就能完成）
- 批量大小是否合理

**阶段 3 完成标志**：
```
docs/superpowers/plans/xxx-plan.md 已提交
```

### 阶段 4：执行（AI 自主，你监控）

**入口提示词**：
```
按计划开始实现。每完成一个场景告诉我进度。
```

或者全自主：
```
用 Ralph Loop 执行计划，直到所有场景完成。
```

**详见**：[场景 D](#6-场景-d让-ai-自主跑一整夜ralph-loop) 和 [观察进度](#8-观察进度)。

---

## 4. 场景 B：在现有项目上加功能

### 适用：项目已有代码，要加新功能或扩展已有功能

### 第一步：检视现有状态

**入口提示词**：
```
这个项目已有代码但没有 .feature 文件。
帮我先了解现有行为，然后我们再加新功能。
```

**AI 会做什么**：
1. 读代码库，理解已有行为
2. 提议"回补场景"——描述已有行为的 .feature 文件
3. 已有行为标记 @status-done（后续验证）
4. 与你讨论新功能的场景

**你要注意的**：
- 回补场景要准确——如果 AI 对已有行为的理解有误，这里就纠正
- 回补场景跑通后（下一步验证），它们就是回归测试的基线

### 后续步骤

和场景 A 的阶段 2-4 相同，只是技术设计阶段会特别关注"如何在现有代码上改动"（变更影响分析更重要）。

---

## 5. 场景 C：修 Bug

### 适用：某个已有场景突然失败，或发现一个行为 Bug

### 情况 1：已有场景失败了

**入口提示词**：
```
features/auth.feature 中的 "Account lockout after 5 failures" 场景
之前是 @status-done 但现在运行失败了。帮我排查。
```

**AI 会做什么**：
1. 用 `systematic-debugging` skill：根因调查 → 假设形成 → 定向修复 → 验证
2. 不是上来就改代码——先找到根因
3. 修完后重新跑全部场景确认无回归

### 情况 2：发现一个新 Bug（没有场景覆盖）

**入口提示词**：
```
我发现了一个 bug：[描述行为]。
但当前没有场景覆盖这个情况。帮我先补场景，再修复。
```

**AI 会做什么**：
1. 用 `brainstorming` 补一个场景（@status-todo）
2. 用 `behavior-driven-development` 走 BDD 循环：
   - RED：新场景确认失败（证明 bug 存在）
   - GREEN：修复代码使场景通过
   - REFACTOR：清理
3. 标记 @status-done

**关键**：先有场景再修复，不是先修复再补场景。这保证修复是验证过的。

---

## 6. 场景 D：让 AI 自主跑一整夜（Ralph Loop）

### 适用：需求明确，想让 AI 自主完成，你去睡觉/做别的

### 准备工作清单

在启动 Ralph Loop 之前，确保以下制品已就绪：

```
□ REQUIREMENT.md      — 需求描述（如果没有 .feature 文件）
□ features/*.feature  — 行为规格（如果已有）
□ 技术设计文档        — 技术方案（如果已有）
□ AGENTS.md           — 项目约定和规范
□ BDD 框架安装好       — behave / cucumber 能正常运行
□ 测试数据库/环境      — 场景能实际执行
```

### 启动

**入口提示词**（完整形态——什么都没有，从零开始）：
```
用 BDD Ralph Loop 实现 REQUIREMENT.md 中描述的功能。
最多迭代 15 次。每次迭代完成后输出 RALPH_STATUS。
```

**入口提示词**（已有 .feature，没有设计和计划）：
```
用 BDD Ralph Loop 实现 features/ 下所有 @status-todo 场景。
先做技术设计，再写计划，然后逐场景实现。
最多迭代 10 次。
```

**入口提示词**（全部就绪，只需执行）：
```
用 BDD Ralph Loop 执行 docs/superpowers/plans/xxx-plan.md。
.feature 文件和技术设计已就绪。
最多迭代 10 次。
```

### Ralph Loop 自主运行时的迭代流

```
迭代 1:
  Phase 0a: 检查 .feature 是否存在
            → 不存在：auto-feature（小需求）或 PAUSE（大需求）
  Phase 0b: 检查技术设计是否存在
            → 不存在：auto-tech-design（自主）或 PAUSE 等人（复杂）
  Phase 0c: 检查是否在 worktree 中
            → 不在：git-worktree 创建隔离环境 + 基线验证
  Phase 1:  SCAN .feature 文件，统计 @status 标签
  Phase 2:  writing-plans 生成任务
  Phase 3:  subagent-driven-development 逐场景实现
  Phase 4:  运行全部场景验证
  Phase 5:  输出 RALPH_STATUS
  Phase 6:  git commit
  → 上下文重置 → 迭代 2

迭代 2-N:
  Phase 0a/0b/0c: 跳过（制品和 worktree 已存在）
  Phase 1:  重新 SCAN（从 git 读取最新状态）
  Phase 2:  如需要则更新计划
  Phase 3:  继续实现剩余场景
  ...

退出时:
  所有 @status-done → finishing-branch（merge/PR/keep/discard + 清理 worktree）
```

### 你醒来后怎么检查

```bash
# 1. 看整体进度
echo "TODO:$(grep -rc '@status-todo' features/ | awk -F: '{s+=$2}END{print s}') \
DONE:$(grep -rc '@status-done' features/ | awk -F: '{s+=$2}END{print s}') \
PENDING:$(grep -rc '@pending' features/ | awk -F: '{s+=$2}END{print s}') \
BLOCKED:$(grep -rc '@status-blocked' features/ | awk -F: '{s+=$2}END{print s}')"

# 2. 看 RALPH_STATUS 报告
cat progress.md

# 3. 看 git 历史
git log --oneline -20

# 4. 跑一遍全部场景确认（用 progress3，不要 pretty）
behave -f progress3 --tags="not @pending" features/

# 5. 看有没有信号或暂停需要处理
grep -r "CHANGE_SIGNAL\|NEEDS_HUMAN\|PAUSED" progress.md logs/

# 6. 看有没有被卡住跳过的场景
grep -r "@pending @hard" features/ --include="*.feature"

# 7. 看 worktree 状态
git worktree list
```

---

## 7. 场景 E：中途改需求

### 情况 1：改一个场景的细节（最小变更）

**操作**：直接编辑 .feature 文件。

```gherkin
# 之前
@status-done
Scenario: Account lockout after 5 failed attempts
  ...
  Then the account should be locked for 15 minutes

# 改成（修改值 + 改回 @status-todo 让系统重新实现）
@status-todo
Scenario: Account lockout after 5 failed attempts
  ...
  Then the account should be locked for 30 minutes
```

下次 Ralph Loop 迭代会检测到这个 @status-todo，重新实现。

### 情况 2：加新场景

**操作**：在 .feature 文件中加新场景，标记 @status-todo。

```gherkin
@status-todo
Scenario: Lockout duration is configurable per organization
  Given organization "acme" has lockout duration set to 60 minutes
  And a user "alice" belongs to organization "acme"
  When "alice" fails login 5 times consecutively
  Then the account should be locked for 60 minutes
```

如果新场景需要技术设计变更（新表、新接口），也直接在技术设计文档中添加 amendment：

```markdown
> **Amendment 2026-03-30 (human)**
> Change: lockout_duration moved from constant to org_settings table
> New scenario: "Lockout duration is configurable per organization"
> Impact: need new org_settings table, modify lockout logic
```

### 情况 3：大改方向

**操作**：创建 CHANGE_REQUEST.md。

```markdown
# Change Request

## Type
REQUIREMENT_CHANGE

## Description
我们决定把登录系统从用户名密码改成 OAuth2。
所有现有的密码相关场景都不要了。

## Impact Assessment
- 删除现有 auth.feature 中所有密码相关场景
- 新增 OAuth2 相关场景
- 技术设计需要完全重新做
- 现有实现代码大部分需要替换

## Priority
HIGH
```

Ralph Loop 读到这个文件后会 PAUSE 并等你用 `brainstorming` 重新设计。

---

## 8. 观察进度

### 方法 1：看 .feature 文件状态标签

这是最直接的进度指示器。

```bash
# 一行命令看全局进度
echo "TODO:$(grep -rc '@status-todo' features/ | awk -F: '{s+=$2}END{print s}') \
ACTIVE:$(grep -rc '@status-active' features/ | awk -F: '{s+=$2}END{print s}') \
DONE:$(grep -rc '@status-done' features/ | awk -F: '{s+=$2}END{print s}') \
BLOCKED:$(grep -rc '@status-blocked' features/ | awk -F: '{s+=$2}END{print s}')"
```

输出示例：`TODO:3 ACTIVE:1 DONE:8 BLOCKED:0`

**解读**：

| 状态分布 | 含义 | 你该做什么 |
|---------|------|-----------|
| TODO 递减, DONE 递增 | 正常推进 | 不用管 |
| 连续多次迭代 TODO 不变 | 卡住了 | 看 RALPH_STATUS 找原因 |
| ACTIVE 一直是 1 不变 | 有个场景反复失败 | 检查那个场景的实现 |
| BLOCKED > 0 | 需要你做决定 | 看 @status-blocked 的注释 |
| ACTIVE > 1 | 异常！应该只有 1 个 active | 检查是否上次迭代没清理 |

### 方法 2：看 RALPH_STATUS 报告

每次迭代结束，Ralph Loop 输出这个报告到 `progress.md`：

```yaml
<RALPH_STATUS>
iteration: 4
timestamp: 2026-03-30T14:30:00Z
progress: 10/14 scenarios done (71%)
this_iteration:
  completed:
    - "auth.feature: Account lockout after 5 failed attempts"
    - "auth.feature: Password reset via email"
  failed: []
  blocked: []
  regressions: []
signals_emitted: 2
signals_blocking_resolved: 0
signals_advisory_logged: 2
design_amendments: 1
methodology:
  methodology_compliance: true
  all_scenarios_tagged: true
next_priority:
  - "checkout.feature: Apply discount code"
exit_condition: continue
</RALPH_STATUS>
```

**关键字段解读**：

| 字段 | 正常值 | 告警值 |
|------|-------|-------|
| `progress` | 每次迭代有增长 | 连续 2 次不增长 |
| `failed` | `[]` | 任何非空值 |
| `regressions` | `[]` | 任何非空值 → **立即关注** |
| `signals_emitted` | 0-3 每次迭代 | >5 → 设计可能有问题 |
| `design_amendments` | 0-1 每次迭代 | >3 → 设计可能需要整合 |
| `exit_condition` | `continue` | `STUCK` / `PAUSED_FOR_DESIGN` / `BLOCKED` |

### 方法 3：看 git 历史

```bash
# 看最近的实现提交
git log --oneline --grep="feat" -10

# 看最近的设计/规格提交
git log --oneline --grep="spec\|design" -5

# 看每次迭代做了什么
git log --oneline --grep="ralph-bdd iteration" -10
```

正常的 git 历史看起来像：
```
abc1234 ralph-bdd iteration 4: completed 2 scenarios (10/14, 71%)
def5678 feat: implement "Password reset via email"
ghi9012 feat: implement "Account lockout after 5 failures"
jkl3456 ralph-bdd iteration 3: completed 3 scenarios (8/14, 57%)
...
```

### 方法 4：直接跑场景套件

```bash
# 最直接的验证——跑一遍看结果
behave --format progress --no-capture
```

输出：
```
features/auth.feature ......F..
features/checkout.feature ....

Failing scenarios:
  features/auth.feature:42  Account lockout after 5 failed attempts

1 feature passed, 1 feature failed
10 scenarios passed, 1 scenario failed
```

---

## 9. 观察信号

### 信号在哪里？

信号出现在四个地方：

**1. Subagent 的响应中**（实时，在 agent 对话中可见）：
```yaml
<IMPLEMENTER_STATUS>
status: DONE_WITH_CONCERNS
signals:
  - type: NFR_CONCERN
    severity: ADVISORY
    affects: design
    description: "Login attempt counting is not atomic"
</IMPLEMENTER_STATUS>
```

**2. signals.md 文件中**（跨迭代持久化，最重要的检查点）：
```bash
# 查看未解决的信号
cat signals.md | grep -A5 "status: unresolved"

# 统计
echo "Unresolved: $(grep -c 'status: unresolved' signals.md)"
echo "Resolved: $(grep -c 'status: resolved' signals.md 2>/dev/null || echo 0)"
```
这是信号跨迭代传递的机制。每次迭代结束 coordinator 写入，下次迭代开始读取。

**3. RALPH_STATUS 报告中**（每次迭代末尾，在 progress.md 中）：
```yaml
signals:
  emitted: 3
  blocking_resolved: 1
  advisory_resolved: 1
  advisory_unresolved: 1
```

**4. 技术设计文档的 Amendment 中**（被处理过的信号留下的痕迹）：
```markdown
> **Amendment 2026-03-30 (iteration 4)**
> Signal: DESIGN_GAP from implementer
> Change: Added atomic increment specification
```

### 信号类型速查

**来自 Implementer（最了解代码细节）**：

| 信号 | 含义 | 你要做什么 |
|------|------|-----------|
| `DESIGN_GAP` | 技术设计有空白，代码不知道怎么写 | 看描述，确认是否需要补充设计 |
| `MISSING_SCENARIO` | 发现了一个没有场景覆盖的行为 | 决定是否加场景 |
| `NFR_CONCERN` | 性能/并发/安全隐患 | 评估是否需要改设计 |

**来自 Scenario Reviewer（最了解规格完整性）**：

| 信号 | 含义 | 你要做什么 |
|------|------|-----------|
| `MISSING_SCENARIO` | 行为覆盖有空洞 | 决定是否补场景 |
| `SCENARIO_CONTRADICTS` | 两个场景矛盾 | 必须解决——哪个对？ |
| `SCENARIO_INCOMPLETE` | 场景描述太模糊 | 细化场景的断言 |
| `OVER_IMPLEMENTATION` | 代码做了场景没要求的事 | 是多余代码还是漏了场景？ |

**来自 Quality Reviewer（最了解架构质量）**：

| 信号 | 含义 | 你要做什么 |
|------|------|-----------|
| `DESIGN_VIOLATION` | 代码没按技术设计来 | 改代码还是改设计？ |
| `NFR_VIOLATION` | 非功能问题（索引、并发、安全） | 评估严重程度，决定是否改设计 |
| `PATTERN_MISMATCH` | 代码风格和项目不一致 | 通常 ADVISORY，批量处理 |
| `TECH_DEBT` | 技术债务 | 记录，规划后续处理 |
| `DESIGN_GAP` | 设计缺少实现需要的信息 | 补充技术设计 |

### BLOCKING vs ADVISORY 的处理区别

```
BLOCKING 信号:
  → AI 已经暂停了当前任务
  → 等待你的决定（如果是自主模式，AI 会尝试自己修正）
  → 你需要：
    1. 看信号描述和证据
    2. 决定修正方案
    3. 修改对应制品（.feature / 设计 / 计划）
    4. 告诉 AI 继续

ADVISORY 信号:
  → AI 没有停下来，继续执行了
  → 积累到迭代末尾批量处理
  → 你需要：
    1. 在迭代结束后检查 advisory 列表
    2. 相关的信号合并处理
    3. 决定哪些值得现在处理，哪些记录为 tech debt
```

---

## 10. 何时干预（干预决策树）

### 必须立即干预

```
🔴 回归出现
   症状: 之前 @status-done 的场景现在失败了
   看到: RALPH_STATUS 中 regressions 非空
   行动: 
     1. 停止 Ralph Loop
     2. git diff 找到是哪个提交引入的
     3. 用 systematic-debugging 排查
     4. 修复后重新跑全部场景
     5. 确认绿灯再恢复

🔴 PAUSED_FOR_DESIGN
   症状: Ralph Loop 输出 PAUSED_FOR_DESIGN 或 NEEDS_HUMAN_DESIGN
   看到: exit_condition 不是 continue
   行动:
     1. 读 AI 提供的草稿 .feature 或技术设计草稿
     2. 用 brainstorming 交互式完成设计
     3. 提交 .feature 文件
     4. 恢复 Ralph Loop

🔴 SCENARIO_CONTRADICTS 信号
   症状: 两个场景对同一行为的期望矛盾
   看到: signals 中出现 SCENARIO_CONTRADICTS
   行动:
     1. 打开两个冲突的场景
     2. 确定哪个是正确的行为
     3. 修改错误的那个
     4. 如果已实现，把它改回 @status-todo
```

### 建议尽快干预

```
🟡 连续 2 次迭代无进展
   症状: RALPH_STATUS 中 progress 不增长
   看到: 同一个场景反复 @status-active
   行动:
     1. 看那个场景的最近几次实现尝试（git log）
     2. 可能是场景写得太模糊 → 细化
     3. 可能是技术设计不对 → 修正
     4. 可能是基础设施问题（数据库连不上）→ 修环境

🟡 单次迭代 >5 个信号
   症状: signals_emitted 很高
   看到: RALPH_STATUS 中信号计数
   行动:
     1. 读信号列表，看是否指向同一个根因
     2. 通常意味着技术设计有系统性问题
     3. 考虑暂停实现，先修正技术设计

🟡 设计文档 amendment >5 个
   症状: 技术设计文档中有很多补丁
   看到: 文档中多个 Amendment 块
   行动:
     1. 技术设计可能已经不自洽
     2. 安排一次技术设计整合（重写受影响章节）
     3. 重新跑 tech-design-reviewer

🟡 DESIGN_VIOLATION 信号
   症状: 实现没按技术设计来
   看到: quality reviewer 报告
   行动:
     1. 是实现者的问题 → 让它重做
     2. 还是设计本身不可行 → 修改设计
     3. 这个判断只有你能做
```

### 可以稍后处理

```
🟢 ADVISORY 信号（NFR_CONCERN, TECH_DEBT, PATTERN_MISMATCH）
   行动: 在一个合适的时机批量处理
   例如: 一个 feature 全部 @status-done 后，做一轮重构

🟢 MISSING_SCENARIO（ADVISORY 级别的）
   行动: 评估后决定是否加入下一个迭代

🟢 OVER_IMPLEMENTATION
   行动: 如果不影响功能，可以在 code review 时处理
```

---

## 11. 异常排查手册

### 症状：场景一直是 @status-active，不变成 done

**可能原因**：

```
原因 1: 场景本身写得有问题
  检查: 手动跑 behave features/xxx.feature --name "场景名"
  看:   报错信息是什么？
  修:   修改场景文本或步骤定义

原因 2: step definition 和场景文本不匹配
  检查: 步骤文本和 @given/@when/@then 装饰器的正则/表达式
  看:   是不是参数格式不对？字符串引号不匹配？
  修:   统一步骤措辞

原因 3: 技术设计方案不可行
  检查: 看 implementer 的信号
  看:   是否有 DESIGN_GAP 或 BLOCKED 状态
  修:   修正技术设计的对应章节

原因 4: 环境问题（数据库、依赖、配置）
  检查: 在你本地手动跑场景
  看:   是不是连接错误、包缺失
  修:   修环境，不是修代码
```

### 症状：大量回归（好几个 @status-done 的场景突然失败）

```
原因 1: 某个新场景的实现改了共享代码
  检查: git log -p 看最近改了什么共享文件
  修:   回滚那个提交，让 AI 用更小的变更重新实现

原因 2: 数据库迁移破坏了已有数据
  检查: 看迁移脚本是否有破坏性变更
  修:   改写为向后兼容的迁移

原因 3: 测试不隔离（场景之间共享状态）
  检查: 单独运行每个失败场景 → 如果单独跑通，说明是隔离问题
  修:   检查 environment.py / hooks，确保每个场景前重置状态
```

### 症状：Ralph Loop 退出了，说 STUCK

```
原因 1: 同一个场景反复失败
  检查: 看 RALPH_STATUS 中 this_iteration.failed
  行动: 手动排查那个场景（见上面的排查流程）

原因 2: 所有剩余场景都 @status-blocked
  检查: grep "@status-blocked" features/*.feature
  行动: 逐个解决 blocked 原因（通常是未解决的产品问题）

原因 3: 信号循环——修正 A 引入新信号 B，修正 B 又引入信号 A
  检查: 看最近几次迭代的信号模式
  行动: 暂停 Loop，人工审查信号链，做一次性修正
```

### 症状：AI 设计的方案和我想的不一样

```
行动 1: 如果还没开始实现
  → 直接修改技术设计文档
  → 修改 .feature 文件（如果行为也变了）
  → 继续正常流程

行动 2: 如果已经实现了一部分
  → 评估：已实现的部分还能用吗？
  → 能用：只修改设计文档中未实现的部分
  → 不能用：把受影响的场景改回 @status-todo
    → 修改技术设计
    → 下次迭代会重新实现
```

### 症状：全部场景都 @status-done 但功能不对

```
这意味着场景写得有问题——通过了但没验证正确的行为。

检查:
  1. Then 步骤的断言是否太宽松？
     坏: "Then the response should not be empty"
     好: "Then the response should contain access_token with expiry 3600"

  2. Given 步骤是否真的设置了正确的前置状态？
     坏: "Given a user exists" (什么用户？什么状态？)
     好: "Given a user 'alice' with password 'secure123' exists"

  3. When 步骤是否真的调用了正确的功能？
     坏: "When the action is performed"
     好: "When 'alice' logs in with password 'wrong'"

修:
  → 回到 brainstorming
  → 重新审视场景，加强断言
  → 改回 @status-todo 重新实现
```

---

## 12. 制品文件一览

### 一个完整功能的文件结构

```
project/
├── .worktrees/                          ← worktree 隔离目录（gitignore）
│   └── user-authentication/             ← 当前功能的工作环境
│       ├── features/                    ← .feature 文件（和主分支相同结构）
│       ├── src/                         ← 代码修改在这里
│       └── progress.md                  ← Ralph Loop 进度
│
├── features/
│   ├── auth/
│   │   └── authentication.feature       ← 行为规格（WHAT）
│   ├── checkout/
│   │   └── checkout.feature
│   └── steps/
│       ├── auth_steps.py                ← 步骤定义（胶水层）
│       └── checkout_steps.py
│
├── docs/superpowers/
│   ├── specs/
│   │   ├── 2026-03-30-auth-design.md            ← 设计笔记
│   │   └── 2026-03-30-auth-auto-design.md       ← 自主设计记录
│   ├── designs/
│   │   └── 2026-03-30-auth-technical-design.md  ← 技术设计（HOW）
│   └── plans/
│       └── 2026-03-30-auth-plan.md              ← 实现计划（WHAT ORDER）
│
├── progress.md                          ← RALPH_STATUS 报告
├── signals.md                           ← 信号持久化（跨迭代传递未解决信号）
├── CHANGE_REQUEST.md                    ← 人类变更请求（可选）
├── AGENTS.md                            ← 项目约定（含 auto-tech-design: allowed 等授权）
│
└── src/
    ├── models/
    ├── services/
    ├── routes/
    └── repositories/
```

### 每个制品的生命周期

```
.feature 文件:
  创建 → @status-todo → @status-active → @status-done
  可以回退: @status-done → @status-todo（需求变更时）
  可以暂停: @status-todo → @status-blocked（需要人类决定时）
  可以跳过: @status-todo + @pending @hard（技术上暂时搞不定）

技术设计文档:
  创建 → 审查通过 → 被实现引用 → 收到 amendment → 累积 → 整合
  是活文档，不是一次性产物
  标注来源: "人类提供" / "AI 交互设计" / "AI 自主设计"

实现计划:
  创建 → 任务逐个完成 → 可能中途被信号触发更新
  任务状态: pending → in_progress → done / replan_needed

progress.md:
  每次迭代追加一个 RALPH_STATUS 块
  是最好的"历史记录"——可以回溯每次迭代做了什么

signals.md:
  Phase 6 (PERSIST) 写入 → Phase 0d (SIGNALS) 读取
  Unresolved 信号跨迭代传递，直到被处理移入 Resolved
  人类也可以直接编辑：删除不关心的信号，或手动添加信号

worktree:
  创建(Phase 0c) → 开发中 → 全部完成 → merge/PR/discard → 清理
  主分支始终干净，所有开发在 worktree 中

CHANGE_REQUEST.md:
  人类创建 → Coordinator 读取并路由 → 处理完后可删除或归档
```

# Auto Tech Design

> Use for autonomous technical design when human is NOT available.
> AI independently produces technical design document, reviewed by auto-tech-reviewer subagent.
> For interactive design with human approval, use tech-design instead.

---

## When to Use This vs tech-design

```
技术设计需要做，人在吗？
    │
    ├── 在 → tech-design（交互式，人逐节审批）
    │
    └── 不在（Ralph Loop 自主模式）
            │
            ▼
        适合自主设计？（全部满足才行）
            ✅ .feature 文件已通过审查
            ✅ 场景数量 ≤ 15
            ✅ 项目已有代码（有模式可参考）
            ✅ 不涉及新基础设施引入
            ✅ AGENTS.md 中允许自主设计
            │
            ├── 全部满足 → auto-tech-design（本 skill）
            └── 任一不满足 → PAUSE，等人做 tech-design
```

---

## 激活

宣告: "I'm using auto-tech-design to autonomously produce the technical design."

**激活条件**：
- Ralph Loop Phase 0b：.feature 存在但无技术设计
- AGENTS.md 中有 `auto-tech-design: allowed` 或等效授权
- 护栏检查全部通过

---

## 核心原则

**自主技术设计的原则是"匹配已有模式"，而非"创新设计"。**

AI 从已有代码库中提取架构模式、命名约定、抽象层级，然后把新功能的设计"嵌入"到现有模式中。这不是从零开始做架构决策——那需要人类。

如果设计过程中发现需要做现有代码库中没有先例的架构决策，**立即升级到 NEEDS_HUMAN_DESIGN**。

---

## 流程

```
1. GUARD     — 护栏检查（是否适合自主设计）
2. ANALYZE   — 代码库分析（复用 tech-design Phase 1）
3. DESIGN    — 按六个维度产出设计（匹配已有模式）
4. SELF-CHECK— 自检覆盖度、一致性、复杂度
5. REVIEW    — 派 auto-tech-reviewer subagent
6. ITERATE   — 最多 2 轮修改
7. COMMIT    — 保存设计文档，标注"自主设计"
```

---

## Phase 1: GUARD — 护栏检查

逐项检查，任一失败即 NEEDS_HUMAN_DESIGN：

```markdown
## 自主设计适用性检查

- [ ] .feature 文件已通过 feature-reviewer 审查
- [ ] 场景数量: ___（必须 ≤ 15）
- [ ] 项目已有代码: [是/否]（必须是）
- [ ] AGENTS.md 中允许自主设计: [是/否]（必须是）
- [ ] 是否引入新基础设施？
      □ 新数据库类型 → 不适合
      □ 新消息队列 → 不适合
      □ 新缓存层 → 不适合
      □ 新语言/框架 → 不适合
      □ 都不是 → 适合
- [ ] 是否涉及跨系统/跨服务设计？[是→不适合 / 否→适合]
- [ ] 是否涉及已有数据的 schema 迁移？[是→不适合 / 否→适合]
- [ ] 是否涉及安全关键决策（认证方案、加密方式）？[是→不适合 / 否→适合]
```

**任一检查失败**：
```
<AUTO_TECH_DESIGN_STATUS>
status: NEEDS_HUMAN_DESIGN
reason: "[具体哪个检查失败]"
feature_files: [列出]
suggestion: "需要人类用 tech-design 交互式完成技术设计"
</AUTO_TECH_DESIGN_STATUS>
```

---

## Phase 2: ANALYZE — 代码库分析

**完全复用 tech-design 的 Phase 1。** 读项目结构、现有模型、路由、服务层、ORM、测试模式。

产出代码库上下文摘要（同 tech-design 格式）。

额外关注：**识别可复用的模式**。

```markdown
## 可复用模式清单

| 模式 | 已有示例 | 新功能可复用？ |
|------|---------|--------------|
| Repository pattern | user_repo.py, order_repo.py | 是 → 新实体也用这个模式 |
| Service layer | auth_service.py, order_service.py | 是 → 新服务也用这个模式 |
| Error handling | AppError 基类 + HTTP handler | 是 → 新错误也继承这个类 |
| Migration pattern | alembic, 顺序编号 | 是 → 新迁移延续这个约定 |
| API response format | { data, error, message } | 是 → 新接口也用这个格式 |
| Test fixtures | conftest.py, factory_boy | 是 → 新测试也用这个方式 |
```

**如果清单中大部分是"否"** → 说明项目模式不成熟，自主设计风险高 → 考虑升级。

---

## Phase 3: DESIGN — 按六个维度产出

和 tech-design 的 Phase 2-7 相同的六个维度，但每个维度的设计策略不同：

### 设计策略：匹配而非创新

| 维度 | tech-design (交互) | auto-tech-design (自主) |
|------|----------------------|---------------------------|
| 领域建模 | 可以提出新的架构概念 | 只从场景提取 + 匹配已有实体模式 |
| API 合约 | 可以设计新的 API 风格 | 严格遵循已有 URL/响应格式约定 |
| 数据模型 | 可以引入新的存储策略 | 沿用已有 ORM 模式 + 字段命名约定 |
| 接口抽象 | 可以引入新的抽象层级 | 匹配已有代码的抽象层级 |
| 变更影响 | 可以建议重构 | 只分析新增和最小修改，不建议重构 |
| 数据流 | 可以引入新的交互模式 | 沿用已有的请求处理链路模式 |

### 设计决策记录

每当 AI 在多个方案之间做选择时，必须记录：

```markdown
## 设计决策记录

### 决策 1: LoginAttempt 存储方式
**选项**:
  A. 独立表 login_attempts（已有模式：audit_logs 表是类似用途）
  B. User 模型上加 JSON 字段
  C. Redis 计数器
**选择**: A — 独立表
**理由**: 项目中已有 audit_logs 表用于类似的事件记录模式
**风险**: 低 — 完全匹配已有模式
```

**如果任何决策的"理由"不能引用已有模式** → 这是一个创新性决策 → 标记为风险，reviewer 会重点审查。

---

## Phase 4: SELF-CHECK

```markdown
## 自检清单

### 场景覆盖
- [ ] 每个 @status-todo 场景都能找到支撑它的设计元素
- [ ] 无设计元素无法追溯到任何场景（无 over-design）

### 已有模式一致性
- [ ] API 响应格式与已有端点一致
- [ ] 错误码/错误格式与已有模式一致
- [ ] 数据模型命名约定与已有表一致
- [ ] 文件组织与已有目录结构一致

### 复杂度控制
- [ ] 新增文件数和场景复杂度匹配
      3 个 CRUD 场景 ≠ 15 个新文件
- [ ] 接口/抽象数量合理
      不为只有一个实现的接口创建 protocol
- [ ] 没有引入项目中不存在的新架构模式

### 设计决策
- [ ] 所有决策都有"匹配已有模式"的理由
- [ ] 无决策标记为"高风险"
- [ ] 如果有"中风险"决策 ≤ 2 个

### 可实现性
- [ ] subagent 只凭此设计文档 + 代码库能完成每个任务
- [ ] 不需要 subagent 做任何架构决策
```

**自检失败**：如果复杂度或风险超标 → NEEDS_HUMAN_DESIGN。

---

## Phase 5: REVIEW — 派 auto-tech-reviewer

dispatch `./auto-tech-reviewer-prompt.md`。

reviewer 收到：
1. .feature 文件
2. 技术设计文档
3. 代码库关键文件
4. 设计决策记录
5. 可复用模式清单

reviewer 比交互式的 tech-design-reviewer 额外检查：
- 设计决策合理性审计
- 过度设计检测
- 已有模式遵从度
- 自主设计适用性复核

**两轮否决后 → NEEDS_HUMAN_DESIGN**（附带 AI 的设计草稿供人参考）。

---

## Phase 6: ITERATE

```
Reviewer APPROVED → Phase 7
Reviewer NEEDS_REVISION → 修改后重新提交（最多 2 轮）
Reviewer NEEDS_HUMAN_DESIGN → PAUSE，输出草稿
```

---

## Phase 7: COMMIT

设计文档路径: `docs/superpowers/designs/YYYY-MM-DD-<topic>-technical-design.md`

**文档必须标注设计来源**：

```markdown
# [Topic] — Technical Design

> **Design method**: Autonomous (auto-tech-design)
> **Reviewed by**: auto-tech-reviewer subagent
> **Human reviewed**: No — pending human validation
>
> This design follows existing codebase patterns.
> Design decisions are documented with rationale below.
> Human review is recommended before merging to main.
```

```bash
git add docs/superpowers/designs/
git commit -m "design(auto): technical design for [topic]

Autonomous design — follows existing codebase patterns.
Decisions: N recorded, all matching existing patterns.
Auto-tech-reviewer: APPROVED.
Human validation recommended."
```

### Output

```
<AUTO_TECH_DESIGN_STATUS>
status: COMPLETE | NEEDS_HUMAN_DESIGN
design_file: docs/superpowers/designs/YYYY-MM-DD-xxx.md
decisions: N (all low-risk | M medium-risk)
pattern_match_score: HIGH | ACCEPTABLE
reviewer_rounds: 1 | 2
next_step: git-worktree → writing-plans
</AUTO_TECH_DESIGN_STATUS>
```

---

## 与其他 Skill 的交互

| Skill | 关系 |
|-------|------|
| auto-feature / brainstorming | UPSTREAM — 产出 .feature 文件 |
| tech-design | 交互式对等 — 人在场时用它，不在场时用本 skill |
| git-worktree | DOWNSTREAM — 设计完成后创建 worktree |
| writing-plans | DOWNSTREAM — 消费设计文档 |
| change-protocol | 如果实现中发现设计不足 → DESIGN_GAP 信号回到本 skill 做 amendment |

# XDD Architecture

## 核心范式：不是管道，是反馈系统

```
四类制品 + 信号协议 = 反馈网络

  行为规格 ⇄ 技术设计 ⇄ 实现计划 ⇄ 代码
      ↑                              │
      └──── 发现、变化、修正 ─────────┘
```

任何 subagent 在任何时刻都可以触发上游制品的修改。

---

## 六阶段流程

```
Phase 0: 行为设计 (WHAT)
  ├── 交互: xdd:brainstorming      — 人+AI 对话 → .feature
  └── 自主: xdd:auto-feature       — AI → .feature → 双审查 (≤8场景)

Phase 1: 技术设计 (HOW)
  ├── 交互: xdd:tech-design        — 人逐节审批
  ├── 自主: xdd:auto-tech-design   — AI 设计 → 审查 (≤15场景,有代码参考)
  └── 外部: 人类已提供文档 → gap analysis 只补缺口

Phase 2: 环境隔离
  └── xdd:git-worktree             — 创建 worktree + 分支 + 基线验证

Phase 3: 任务计划 (WHAT ORDER)
  └── xdd:writing-plans            — .feature + 技术设计 → 任务列表

Phase 4: 执行 (DO)
  ├── xdd:ralph-loop               — 外循环: 迭代 + 信号处理
  ├── xdd:subagent-driven-development — 中循环: 派发 + 两阶段审查
  └── xdd:behavior-driven-development — 内循环: Scenario→RED→GREEN→REFACTOR

Phase 5: 收尾
  └── xdd:finishing-branch         — 验证 → merge/PR/keep/discard → 清理

贯穿全程: xdd:change-protocol     — 信号定义 + 路由规则
入口路由: xdd:using-xdd           — 决策树
```

---

## Skill 文件清单

```
xdd/
├── using-xdd/SKILL.md                         # 路由入口
│
│  ── 行为规格层 ──
├── brainstorming/
│   ├── SKILL.md                                # 交互式: Example Mapping + 8类需求检查
│   └── feature-reviewer-prompt.md              # Gherkin 质量 + 纯业务语言审查
├── auto-feature/
│   ├── SKILL.md                                # 自主式 (≤8场景)
│   └── design-reviewer-prompt.md               # 需求保真度审查
│
│  ── 技术设计层 ──
├── tech-design/
│   ├── SKILL.md                                # 交互式 + 外部文档 gap analysis
│   └── tech-design-reviewer-prompt.md          # 查漏补缺审查
├── auto-tech-design/
│   ├── SKILL.md                                # 自主式 (≤15场景,匹配已有模式)
│   └── auto-tech-reviewer-prompt.md            # 全面审计 + 设计决策合理性
│
│  ── 环境隔离 ──
├── git-worktree/SKILL.md                       # worktree + 基线验证
│
│  ── 任务计划层 ──
├── writing-plans/SKILL.md                      # .feature + 设计 → 任务
│
│  ── 执行层 ──
├── ralph-loop/SKILL.md                         # 外循环
├── subagent-driven-development/
│   ├── SKILL.md                                # 中循环 + 信号路由
│   ├── implementer-prompt.md                   # 实现者 (含 behave 知识)
│   ├── scenario-reviewer-prompt.md             # 场景合规审查
│   └── quality-reviewer-prompt.md              # 代码质量审查
├── behavior-driven-development/SKILL.md        # 内循环 (BDD 方法论)
│
│  ── 收尾 ──
├── finishing-branch/SKILL.md                   # merge/PR/cleanup
│
│  ── 协调协议 ──
├── change-protocol/PROTOCOL.md                 # 信号定义 + 路由
│
├── ARCHITECTURE.md                             # 本文件
└── USER-MANUAL.md                              # 用户手册
```

**13 个 skill 目录, 21 个 markdown 文件**

---

## 对称双路径

```
                    交互式(人在场)         自主式(无人值守)
                    ─────────────         ──────────────
行为规格层:    xdd:brainstorming    ←→   xdd:auto-feature
技术设计层:    xdd:tech-design      ←→   xdd:auto-tech-design
```

自主路径有严格护栏：

| 路径 | 护栏 | 逃逸 |
|------|------|------|
| auto-feature | ≤8场景, ≤5规则, ≤2假设 | NEEDS_HUMAN_DESIGN |
| auto-tech-design | ≤15场景, 有代码参考, AGENTS.md 授权, 无新基础设施 | NEEDS_HUMAN_DESIGN |

---

## Subagent 角色 (8 种)

| # | 角色 | 所属层 | 产出信号 | 核心问题 |
|---|------|--------|---------|---------|
| 1 | Design Reviewer | 行为层(自主) | 否 | AI 理解对了需求吗？ |
| 2 | Feature Reviewer | 行为层(双路径) | 否 | Gherkin 质量 + 纯业务语言？ |
| 3 | Tech Design Reviewer | 技术层(交互) | 否 | 设计覆盖场景且一致？ |
| 4 | Auto Tech Reviewer | 技术层(自主) | 否 | 设计决策合理 + 匹配模式？ |
| 5 | **Implementer** | 执行层 | **是** | 按设计实现场景 |
| 6 | **Scenario Reviewer** | 执行层 | **是** | 实现让场景正确通过了？ |
| 7 | **Quality Reviewer** | 执行层 | **是** | 代码质量和架构一致？ |
| 8 | **Coordinator** | 全局 | **是+处理** | 调度+信号路由+制品修正 |

---

## 信号流

```
Implementer 发现:             Scenario Reviewer 发现:     Quality Reviewer 发现:
  DESIGN_GAP                    MISSING_SCENARIO            DESIGN_VIOLATION
  MISSING_SCENARIO              SCENARIO_CONTRADICTS        NFR_VIOLATION
  NFR_CONCERN                   SCENARIO_INCOMPLETE         PATTERN_MISMATCH
                                OVER_IMPLEMENTATION         TECH_DEBT, DESIGN_GAP
        │                              │                           │
        └──────────── 全部上报 ────────┘───────────────────────────┘
                           │
                    Coordinator 路由:
                           │
              ┌────────────┼────────────┐
              ▼            ▼            ▼
         修 .feature    修技术设计    修计划
         (PATCH/SECTION) (PATCH/SECTION) (PATCH)

    BLOCKING → 立即处理
    ADVISORY → 迭代末尾批量处理
```

### 信号持久化

信号通过 `signals.md` 文件跨迭代传递（和 `progress.md` 同级）。

```
迭代内:  subagent 响应文本中的 signals: 字段
           ↓ coordinator 提取
         signal_backlog（内存）
           ↓ Phase 6 PERSIST
跨迭代: signals.md 文件（Unresolved / Resolved 两段）
           ↓ Phase 0d 下次迭代读取
         coordinator 规划上下文
```

`change-protocol/PROTOCOL.md` 是信号体系的完整参考文档（给人看）。
Agent 运行时用到的信号定义已嵌入各 subagent prompt 和 coordinator skill 中。

---

## 参考知识 Skills

以下不是 workflow skills，而是被其他 skills 引用的参考知识（类似库 vs 主程序）：

| 参考 Skill | 内容 | 被谁引用 |
|------------|------|---------|
| runner | behave 执行命令、格式、输出控制 | behavior-driven-development, implementer-prompt |
| step-writer | Python behave step definition 编写知识 | implementer-prompt |
| feature-writer | Gherkin 编写规范、8类需求分区、业务语言规则 | brainstorming, auto-feature, feature-reviewer |

这些参考 skills 不在 xdd/ 目录中，而是用户已有的独立 skills。
xdd skills 中已经融入了它们的关键规则，不需要运行时加载。

---

## 进入方式

| 项目状态 | 从哪里开始 |
|---------|-----------|
| 零代码 + 需求文档 | brainstorming / auto-feature |
| 有 .feature，无技术设计 | tech-design / auto-tech-design |
| 有 .feature + 设计，无计划 | git-worktree → writing-plans |
| 有计划，部分实现 | ralph-loop (继续) |
| 有代码，无 .feature | brainstorming (retrofit) |
| 中途需求变更 | 编辑 .feature / CHANGE_REQUEST.md |
| 人类已提供设计文档 | tech-design (gap analysis 模式) |

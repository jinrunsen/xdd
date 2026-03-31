# Git Worktree

> Use AFTER .feature 文件和技术设计批准，BEFORE writing-plans。
> 创建隔离的 git worktree 工作空间，在新分支上开发，运行项目初始化，
> 验证测试基线干净。确保新需求的开发不污染主分支。
> 如果是 subagent，跳过此 skill。

---

## 激活

宣告: "I'm using git-worktree to set up an isolated workspace for this feature."

**此 skill 在以下时机激活**:
- .feature 文件已批准（brainstorming 或 auto-design 完成）
- 技术设计已批准（tech-design 完成）
- 即将开始 writing-plans
- 人类说"开始实现这个功能"

**不激活**:
- 修 Bug（在当前分支修）
- 已经在 worktree 中工作
- 微小改动（单场景补充）

---

## 核心原则

**每个新需求/功能在独立的 worktree + 分支上开发。**

这保证:
- 主分支始终干净可部署
- 多个需求可以并行开发（不同 worktree）
- 如果需求被废弃，直接删除 worktree，零残留
- Ralph Loop 在独立环境中运行，不影响其他人

---

## 流程

```
1. LOCATE   — 确定 worktree 目录位置
2. BRANCH   — 确定分支命名
3. CREATE   — 创建 worktree + 分支
4. SETUP    — 运行项目初始化（依赖安装）
5. BASELINE — 验证已有测试/场景全部通过
6. REPORT   — 报告就绪状态
```

---

## Phase 1: LOCATE — 确定 worktree 目录

按优先级检查:

```bash
# 1. 检查项目中是否已有 worktree 目录
ls -d .worktrees 2>/dev/null     # 优先（隐藏目录）
ls -d worktrees 2>/dev/null      # 备选

# 2. 检查 AGENTS.md / CLAUDE.md 中是否有偏好设置
grep -i "worktree.*director" CLAUDE.md AGENTS.md 2>/dev/null

# 3. 检查全局位置
ls -d ~/.config/superpowers/worktrees 2>/dev/null
```

如果找到: 使用该目录。
如果 AGENTS.md 中有指定: 按指定使用。
如果都没有: 询问人类（交互模式）或使用 `.worktrees/`（自主模式）。

**必须验证目录被 gitignore**:

```bash
# 检查是否被忽略（避免 worktree 内容被意外提交）
git check-ignore -q .worktrees 2>/dev/null
if [ $? -ne 0 ]; then
    echo ".worktrees" >> .gitignore
    git add .gitignore
    git commit -m "chore: add .worktrees to gitignore"
fi
```

---

## Phase 2: BRANCH — 确定分支命名

分支名从 feature 名称派生:

```bash
# 命名规则: feature/<date>-<feature-name>
# 示例:
#   feature/2026-03-31-user-authentication
#   feature/2026-03-31-password-strength

# 从 .feature 文件名或 Feature 描述中提取
FEATURE_NAME=$(head -5 features/auth/authentication.feature \
    | grep "Feature:" \
    | sed 's/Feature: //' \
    | tr '[:upper:]' '[:lower:]' \
    | tr ' ' '-' \
    | tr -cd '[:alnum:]-')

DATE=$(date +%Y-%m-%d)
BRANCH_NAME="feature/${DATE}-${FEATURE_NAME}"
```

如果分支已存在: 询问是继续（切换到已有 worktree）还是创建新的。

---

## Phase 3: CREATE — 创建 worktree

```bash
# 确定完整路径
WORKTREE_PATH=".worktrees/${BRANCH_NAME##*/}"

# 从当前 HEAD 创建 worktree + 新分支
git worktree add "$WORKTREE_PATH" -b "$BRANCH_NAME"

# 切换到 worktree 目录
cd "$WORKTREE_PATH"
```

**如果创建失败**:

| 错误 | 原因 | 修复 |
|------|------|------|
| `already checked out` | 分支已被另一个 worktree 使用 | 换一个分支名或用已有 worktree |
| `is not a valid branch name` | 分支名含非法字符 | 清理分支名 |
| `already exists` | 目录已存在 | 检查是否是之前的 worktree，删除或复用 |

---

## Phase 4: SETUP — 项目初始化

在 worktree 目录中，根据项目类型运行依赖安装:

```bash
# Python
if [ -f requirements.txt ]; then
    pip install -r requirements.txt
fi
if [ -f pyproject.toml ]; then
    pip install -e ".[dev]" 2>/dev/null || poetry install 2>/dev/null
fi
if [ -f Pipfile ]; then
    pipenv install --dev
fi

# Node.js
if [ -f package.json ]; then
    npm install
fi

# Go
if [ -f go.mod ]; then
    go mod download
fi

# Rust
if [ -f Cargo.toml ]; then
    cargo build
fi
```

如果项目有自定义初始化脚本: 检查 `Makefile`、`scripts/setup.sh` 或 AGENTS.md 中的说明。

---

## Phase 5: BASELINE — 验证测试基线

**关键: 在写任何新代码之前，确认所有已有测试通过。**

```bash
# 运行已有的 BDD 场景（排除 @pending）
behave -f progress3 --tags="not @pending" --no-capture features/ 2>&1 | tail -10

# 如果有其他测试框架（pytest, jest 等），也运行
pytest --tb=short -q 2>&1 | tail -10      # Python
npm test 2>&1 | tail -20                   # Node.js
go test ./... 2>&1 | tail -10             # Go
```

### 基线结果处理

| 结果 | 行动 |
|------|------|
| 全部通过 | 继续，报告就绪 |
| 有失败（与新功能无关） | **停下来**——不要在已经红的基线上开始开发。报告给人类，先修复主分支。 |
| 有 @pending 场景 | 正常——这些是之前标记的待处理场景 |
| 环境问题（导入错误、连接失败） | 修复环境问题，不要开始开发 |

**铁律: 绝不在红色基线上开始新功能开发。**

如果基线有问题:
```
⚠️  Worktree 已创建但基线测试未通过。
失败: 3 scenarios, 2 errors
建议: 先在主分支修复这些问题，然后重新创建 worktree。
或者: 如果这些失败与你的新功能无关且可以接受，确认后继续。
```

---

## Phase 6: REPORT — 报告就绪

```
✅ Worktree ready

Location:   .worktrees/user-authentication/
Branch:     feature/2026-03-31-user-authentication
Base:       main (commit abc1234)

Setup:      pip install completed
Baseline:   12 scenarios passed, 0 failed, 2 pending
            All behave tests green ✓

Feature files in scope:
  - features/auth/authentication.feature (6 scenarios @status-todo)

Technical design:
  - docs/superpowers/designs/2026-03-31-auth-technical-design.md

Ready to proceed with writing-plans.
```

---

## 与其他 Skill 的交互

| Skill | 关系 |
|-------|------|
| brainstorming / auto-feature | UPSTREAM — 产出 .feature 文件 |
| tech-design | UPSTREAM — 产出技术设计文档 |
| **git-worktree (this)** | **在设计完成后、计划之前创建隔离环境** |
| writing-plans | DOWNSTREAM — 在 worktree 中写计划 |
| subagent-driven-development | DOWNSTREAM — 在 worktree 中实现 |
| ralph-loop | 在 worktree 中执行所有迭代 |
| finishing-branch | 结束时处理 worktree（merge/PR/discard） |

---

## 并行开发

多个需求可以在不同 worktree 中并行进行:

```
project/
├── .worktrees/
│   ├── user-authentication/    ← Ralph Loop A 在这里跑
│   ├── checkout-flow/          ← Ralph Loop B 在这里跑
│   └── password-strength/      ← 人工开发在这里
├── src/                        ← 主分支（不直接改）
└── features/
```

**每个 worktree 有自己的**:
- Git 分支
- 工作目录
- Ralph Loop 进度（progress.md）
- 但共享同一个 Git 仓库（提交历史互相可见）

**并行风险**:
- 两个 worktree 改了同一个文件 → merge 时冲突
- 技术设计中的变更影响分析可以预警这种情况
- 建议: 高耦合的功能不要并行，低耦合的可以

---

## Ralph Loop 中的自动 Worktree

当 Ralph Loop 启动时，如果还没有 worktree:

```
Ralph Loop 迭代 1:
  Phase 0a: 检查 .feature 文件 → 存在
  Phase 0b: 检查技术设计 → 存在
  Phase 0c: 检查是否在 worktree 中？
    → 否 → git-worktree（自动创建）
    → 是 → 跳过，继续
  Phase 1: SCAN ...
```

如果是自主模式（无人）:
- 自动使用 `.worktrees/` 目录
- 分支名从 .feature 文件自动派生
- 基线必须通过才继续
- 基线失败 → PAUSE loop，等人处理

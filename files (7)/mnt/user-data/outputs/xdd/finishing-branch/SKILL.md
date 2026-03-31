# Finishing Branch

> Use when ALL @status-todo 场景都变成 @status-done。
> 验证最终状态，提供 merge/PR/keep/discard 选项，清理 worktree。

---

## 激活

宣告: "All scenarios are done. I'm using finishing-branch to wrap up."

**此 skill 在以下时机激活**:
- subagent-driven-development 或 ralph-loop 报告所有场景 @status-done
- 人类说"功能完成了，准备合并"

---

## 流程

```
1. VERIFY    — 最终全量验证
2. SUMMARY   — 输出完成摘要
3. CHOOSE    — 人类选择处理方式
4. EXECUTE   — 执行选择的操作
5. CLEANUP   — 清理 worktree（如适用）
```

---

## Phase 1: VERIFY — 最终全量验证

```bash
# 1. 运行全部 BDD 场景（包括之前 @status-done 的回归）
behave -f progress3 --tags="not @pending" --no-capture features/ 2>&1 | tail -10

# 2. 检查是否有 @status-todo 或 @status-active 残留
TODO=$(grep -rc "@status-todo" features/ 2>/dev/null | awk -F: '{s+=$2}END{print s}')
ACTIVE=$(grep -rc "@status-active" features/ 2>/dev/null | awk -F: '{s+=$2}END{print s}')

# 3. 如果有其他测试框架
pytest --tb=short -q 2>&1 | tail -10

# 4. 检查未提交的变更
git status --porcelain
```

### 验证结果处理

| 结果 | 行动 |
|------|------|
| 全部通过，无残留 @todo/@active，无未提交变更 | 继续到 Phase 2 |
| 有场景失败 | **不能完成**——先修复 |
| 有 @status-todo 残留 | 确认是否遗漏——如果故意跳过，标记 @pending |
| 有未提交变更 | 先 commit |
| 有 @pending @hard 场景 | 提醒人类，列出哪些场景被跳过了 |

---

## Phase 2: SUMMARY — 完成摘要

```markdown
## Feature Complete: [Feature Name]

**Branch**: feature/2026-03-31-user-authentication
**Base**: main (commit abc1234)
**Worktree**: .worktrees/user-authentication/

### Scenarios
- ✅ Done: 6
- ⏭️ Pending (@hard): 1 — "Concurrent login session limit"
- Total: 7

### Implementation
- Files created: 8
- Files modified: 3
- Commits: 12
- Design amendments: 2

### Signals Processed
- BLOCKING resolved: 2
- ADVISORY addressed: 3
- Tech debt logged: 1

### Test Results
- BDD scenarios: 6 passed, 1 pending
- Unit tests: 45 passed
- Coverage: 82%

### Pending Items
- @pending @hard: "Concurrent login session limit"
  Reason: Requires Redis setup, deferred to next sprint
```

---

## Phase 3: CHOOSE — 人类选择处理方式

**交互模式**:

```
Feature implementation is complete. What would you like to do?

1. Create Pull Request (推荐 — 让团队 review)
2. Merge to main locally (直接合并，适合个人项目)
3. Keep branch (保留分支和 worktree，稍后处理)
4. Discard (放弃这个实现，删除分支和 worktree)
```

**自主模式（Ralph Loop）**:

默认行为: 创建 PR。如果 AGENTS.md 中有指定默认行为，按指定执行。

---

## Phase 4: EXECUTE — 执行选择的操作

### Option 1: Create Pull Request

```bash
# 确保所有变更已提交
git add -A
git commit -m "feat: [feature name] — all BDD scenarios passing" --allow-empty

# 推送分支
git push -u origin "$BRANCH_NAME"

# 创建 PR（使用 gh CLI）
gh pr create \
    --title "feat: [Feature Name]" \
    --body "$(cat <<'EOF'
## Summary
[Feature description from .feature file]

## BDD Scenarios
- ✅ 6 scenarios passing
- ⏭️ 1 scenario @pending @hard

## Technical Design
See docs/superpowers/designs/xxx-technical-design.md

## Test Results
All BDD scenarios green. Full regression passed.

## Pending Items
- "Concurrent login session limit" — deferred, requires Redis
EOF
)"
```

### Option 2: Merge to main locally

```bash
# 切回主分支
cd "$(git worktree list | head -1 | awk '{print $1}')"
git checkout main

# 合并（使用 --no-ff 保留分支历史）
git merge --no-ff "$BRANCH_NAME" -m "feat: [Feature Name]

BDD scenarios: 6 passed, 1 pending
Design: docs/superpowers/designs/xxx-technical-design.md"

# 验证合并后测试仍通过
behave -f progress3 --tags="not @pending" --no-capture features/ 2>&1 | tail -10
```

### Option 3: Keep branch

```
Branch and worktree preserved:
  Branch:   feature/2026-03-31-user-authentication
  Worktree: .worktrees/user-authentication/

To resume later:
  cd .worktrees/user-authentication/
```

### Option 4: Discard

```bash
# 回到主分支
cd "$(git worktree list | head -1 | awk '{print $1}')"

# 删除 worktree
git worktree remove ".worktrees/${BRANCH_NAME##*/}" --force

# 删除分支
git branch -D "$BRANCH_NAME"
```

---

## Phase 5: CLEANUP — 清理 worktree

在 merge 或 discard 后清理:

```bash
# 删除 worktree
git worktree remove ".worktrees/${BRANCH_NAME##*/}"

# 清理已被删除但未 prune 的 worktree 引用
git worktree prune

# 如果是 merge，可选删除远程分支
git push origin --delete "$BRANCH_NAME" 2>/dev/null
```

**Keep 和 PR 不清理** — worktree 保留直到 PR 被合并/关闭后再手动清理。

---

## 与其他 Skill 的交互

| Skill | 关系 |
|-------|------|
| git-worktree | UPSTREAM — 创建了 worktree，此 skill 收尾 |
| subagent-driven-development | UPSTREAM — 实现完成后触发此 skill |
| ralph-loop | 当所有场景 @status-done 时调用此 skill |
| requesting-code-review | 可选——在 PR 创建前做一次最终审查 |

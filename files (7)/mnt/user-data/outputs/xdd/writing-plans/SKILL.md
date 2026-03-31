# Writing Plans

> Use when creating implementation plans from .feature files + technical design.
> Plans are derived FROM scenarios (WHAT) and technical design (HOW).
> Each plan task maps to one or more Gherkin scenarios,
> with exact file paths and interfaces FROM the technical design.

---

## Activation

Announce: "I'm using the writing-plans skill to create the implementation plan."

This skill activates when:
- Feature files exist with @status-todo scenarios
- Technical design document exists (from tech-design)
- A BDD Ralph Loop iteration enters the PLAN phase
- A human asks to plan implementation for a set of features

**Prerequisites**: Both .feature files AND technical design doc must exist.
If technical design is missing, invoke tech-design first.

---

## Core Principle

**Scenarios define WHAT. Technical design defines HOW. This plan defines WHAT ORDER and WHAT EACH STEP CONTAINS.**

This skill does NOT make architectural decisions — those are locked in the technical design.
This skill breaks the design into tasks that a subagent with zero context can execute.

Each task includes:
- Which scenario(s) it implements
- Which files to create/modify (FROM technical design change impact)
- Which interfaces to implement (FROM technical design interfaces)
- Which data model changes to make (FROM technical design data model)
- How to run the scenario to verify

---

## Planning Process

### Step 0: Load Technical Design

Read the technical design document. Extract:

```yaml
design:
  domain_model:
    entities: [User, LoginAttempt, AccountLock]
    services: [AuthenticationService]
    interfaces: [UserRepository, LoginAttemptRepository]
  api_contracts:
    - endpoint: POST /api/auth/login
      scenarios: [Successful login, Failed login, Account lockout]
  data_model:
    new_tables: [login_attempts, account_locks]
    modified_tables: [users: add failed_login_count]
    migrations: [003_add_login_tracking.py]
  change_impact:
    new_files: [auth_service.py, login_attempt.py, ...]
    modified_files: [user.py, auth.py, ...]
  interfaces:
    - name: AuthenticationService
      methods: [authenticate, is_account_locked]
    - name: UserRepository
      methods: [find_by_username, increment_failed_login, reset_failed_login]
```

This is the architectural blueprint. The plan must FOLLOW it, not reinvent it.

### Step 1: Load Feature Context

Read all relevant .feature files. For each @status-todo scenario, extract:

```yaml
scenario:
  file: features/auth.feature
  name: "Account lockout after 5 failed attempts"
  tag: "@status-todo"
  steps:
    - "Given a user exists with username 'alice' and password 'secure123'"
    - "When the user fails login 5 times consecutively"
    - "Then the account should be locked"
    - "And the lockout duration should be 15 minutes"
  dependencies:
    - "Successful login" (@status-done — step definitions reusable)
    - "Failed login" (@status-done — step definitions reusable)
```

### Step 2: Identify Step Definition Reuse

Check existing step definitions (from @status-done scenarios):

```markdown
## Existing Steps Available
- ✅ `Given a user exists with username {string} and password {string}` → auth_steps.py:12
- ✅ `When the user logs in with username {string} and password {string}` → auth_steps.py:24
- ✅ `Then the login should be successful` → auth_steps.py:35
- ❌ `When the user fails login {int} times consecutively` → NEEDS IMPLEMENTATION
- ❌ `Then the account should be locked` → NEEDS IMPLEMENTATION
- ❌ `And the lockout duration should be {int} minutes` → NEEDS IMPLEMENTATION
```

### Step 3: Determine Implementation Order

Order tasks by BOTH scenario dependency AND architecture layer:

**Architecture-first ordering** (from technical design):
1. **Data model tasks** — migrations, new model files (foundation)
2. **Domain layer tasks** — entities, value objects, domain services
3. **Repository/data access tasks** — implement repository interfaces
4. **Service layer tasks** — implement service interfaces
5. **API/route tasks** — implement endpoints using services
6. **Integration tasks** — wire everything together, end-to-end scenarios

**Within each layer**, order by scenario dependency:
1. Scenarios whose steps are ALL already implemented (just need production code)
2. Scenarios that share steps with already-done scenarios (partial reuse)
3. Scenarios that need entirely new step definitions
4. Scenarios that depend on other @status-todo scenarios

**Practical grouping**: A single task often spans layers but for ONE scenario.
The ordering ensures: if Task 2 depends on a model from Task 1, Task 1 comes first.

### Step 4: Generate Task Plan

Each task follows this template:

```markdown
## Task N: [Scenario Name]

**Feature file**: features/auth.feature
**Scenario**: Account lockout after 5 failed attempts
**Status**: @status-todo → @status-active

### Context for Implementer

**What this scenario requires**:
Users who fail login 5 times consecutively should have their account locked
for 15 minutes. This builds on the existing login infrastructure.

**Technical design reference**: docs/superpowers/designs/YYYY-MM-DD-auth-technical-design.md

### Architecture (from technical design)

**Domain objects involved**:
- User entity: add failed_login_count field (see design §Domain Model)
- AccountLock entity: NEW — id, user_id, locked_until, reason (see design §Domain Model)
- LoginAttempt entity: NEW — id, user_id, success, attempted_at (see design §Domain Model)

**Interfaces to implement**:
- AuthenticationService.authenticate() — add lockout check branch (see design §Interfaces)
- LoginAttemptRepository.record() — NEW (see design §Interfaces)
- UserRepository.increment_failed_login() — NEW method (see design §Interfaces)

**API contract**:
- POST /api/auth/login — add 423 response for locked accounts (see design §API Contracts)
- Response body: `{ error: "account_locked", locked_until: ISO8601, retry_after_seconds: int }`

**Data model changes**:
- Migration: add failed_login_count to users table (see design §Data Model)
- Migration: create login_attempts table (see design §Data Model)
- Migration: create account_locks table (see design §Data Model)

### Files (from change impact analysis)

**Create**:
- src/models/login_attempt.py — follow existing User model pattern
- src/models/account_lock.py — follow existing User model pattern
- src/repositories/login_attempt_repo.py — implement LoginAttemptRepository interface
- migrations/003_add_login_tracking.py

**Modify**:
- src/models/user.py — add failed_login_count field
- src/services/auth_service.py — add lockout check to authenticate()
- src/routes/auth.py — handle AuthResult.locked → 423 response

**Existing infrastructure** (do not rebuild):
- User model with username/password (src/models/user.py)
- Login endpoint (src/routes/auth.py:login)
- Existing step: `Given a user exists with username {string} and password {string}`

### New Step Definitions Needed
1. `When the user fails login {int} times consecutively`
   - Calls login endpoint N times with wrong password
   - Location: features/steps/auth_steps.py

2. `Then the account should be locked`
   - Verify user.locked_until is set
   - Verify login returns 423 Locked status
   - Location: features/steps/auth_steps.py

3. `And the lockout duration should be {int} minutes`
   - Verify user.locked_until == now + N minutes
   - Location: features/steps/auth_steps.py

### BDD Cycle
1. RED: `behave -f progress3 --no-capture --stop features/auth.feature --name "Account lockout"`
   → 如果 undefined steps → 先补 step definition 骨架 → 重跑确认正确的 RED
2. GREEN: 实现最小代码，遵守技术设计中的接口和数据模型
   → 如果有外部文档，也必须遵守
3. REFACTOR: `behave -f progress3 --tags="not @pending" features/` 确认全绿后再清理
4. VERIFY: `behave -f progress3 --tags="not @pending" features/ 2>&1 | tail -5` 全量回归

### External Docs (if applicable)
- API spec: {{API_DOC_PATH}}
- Design doc: {{DESIGN_DOC_PATH}}
- 编码时必须遵守以上文档中的接口定义和数据结构

### Acceptance
- [ ] Scenario runs RED before implementation
- [ ] Scenario runs GREEN after implementation
- [ ] Implementation follows technical design (correct interfaces, data model)
- [ ] Implementation follows external docs (if any)
- [ ] No regressions in other scenarios
- [ ] Tag updated to @status-done
- [ ] Changes committed
```

---

## Plan Document Structure

Save plan to: `docs/plans/YYYY-MM-DD-<feature-name>.md`

```markdown
# [Feature Name] Implementation Plan

> **For agentic workers:** REQUIRED SKILL: Use subagent-driven-development
> to implement this plan task-by-task. Each task uses behavior-driven-development.

## Source Features
- features/auth.feature (5 scenarios: 3 done, 2 todo)
- features/session.feature (3 scenarios: 0 done, 3 todo)

## Implementation Order

### Batch 1 (this iteration)
- [ ] Task 1: Account lockout after 5 failed attempts (auth.feature)
- [ ] Task 2: Session expires after inactivity (session.feature)
- [ ] Task 3: Remember me extends session (session.feature)

### Batch 2 (next iteration)
- [ ] Task 4: Password reset via email (auth.feature)
- [ ] Task 5: Concurrent session limit (session.feature)

## Shared Infrastructure Needed
- [ ] Redis for session/lockout tracking (if not already present)

## Task Details

### Task 1: Account lockout after 5 failed attempts
[... full task template as above ...]

### Task 2: Session expires after inactivity
[... full task template ...]
```

---

## Batch Size Guidelines

| Scenario Complexity | Max per Batch | Rationale |
|---------------------|---------------|-----------|
| Trivial (reuses all steps, needs only production code) | 5 | Fast, mechanical |
| Simple (1-2 new steps, small code change) | 3 | Straightforward |
| Medium (new step definitions + moderate code) | 2 | Needs focus |
| Complex (new infrastructure, multi-file changes) | 1 | Deserves full attention |

If in doubt, **smaller batches**. It's better to complete 1 scenario cleanly
than half-finish 3.

---

## Context Budget for Subagent

Each task description must be **self-contained** enough for a fresh subagent
with zero conversation history. Include:

1. The Gherkin scenario text (copy it in full)
2. Which step definitions already exist (with file paths)
3. Which step definitions need to be created
4. What production code needs to change (with file paths)
5. How to run the scenario
6. How to run the full suite
7. What the RED/GREEN cycle looks like for THIS task

Do NOT include: conversation history, reasoning from planning phase,
alternative approaches that were rejected.

---

## Scope Check

If the feature files describe multiple independent subsystems:
- Split into separate plans, one per subsystem
- Each plan produces working, testable software on its own
- Suggest to the human that these can run as parallel Ralph Loops on separate worktrees

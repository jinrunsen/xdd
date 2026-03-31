# Technical Design

> Use AFTER .feature files are approved, BEFORE writing-plans.
> Produces the technical design: domain model, API contracts, data model,
> interface definitions, change analysis against existing codebase.
> .feature files define WHAT the system does. This skill defines HOW it's built.

---

## Core Principle

**Scenarios are the WHAT. Technical design is the HOW.
No implementation plan should exist without a technical design.**

Without this step, writing-plans would be guessing about file structure,
data models, and API shapes. The subagent implementers would each make
their own incompatible architectural decisions.

---

## Activation

Announce: "I'm using tech-design to produce the technical architecture for these scenarios."

This skill activates when:
- .feature files are approved (from brainstorming or auto-design)
- BEFORE writing-plans runs
- The coordinator or Ralph Loop transitions from design to planning

It does NOT activate:
- If a technical design doc already exists for these scenarios
- During implementation (too late — design decisions are locked)

---

## Two Modes

```
┌──────────────────────────────────────────────────────────────┐
│                                                              │
│  Human present?                                              │
│      │                                                       │
│      ├── YES → INTERACTIVE MODE                              │
│      │         Present design section by section             │
│      │         Human approves/revises each section           │
│      │         Particularly: API contracts, domain model     │
│      │                                                       │
│      └── NO → AUTONOMOUS MODE                                │
│               AI produces full design                        │
│               Dispatch tech-design-reviewer subagent         │
│               Max 2 revision rounds, then escalate           │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

---

## Process Flow

```
0. EXTERNAL DOC CHECK
   Check if human-provided design docs already exist
       │
       ├── Found → GAP ANALYSIS mode (only design what's missing)
       └── Not found → FULL DESIGN mode (Phase 1-9)
       │
       ▼
1. CODEBASE ANALYSIS
   Read existing code → identify patterns, conventions, architecture
       │
       ▼
2. DOMAIN MODELING
   .feature files → extract domain concepts → entities, value objects, aggregates
       │
       ▼
3. API CONTRACT DESIGN
   Scenarios → derive endpoints/interfaces → request/response schemas
       │
       ▼
4. DATA MODEL DESIGN
   Domain model → tables/collections → relationships → migrations needed
       │
       ▼
5. INTERFACE & ABSTRACTION DESIGN
   Identify boundaries → define contracts between layers → dependency direction
       │
       ▼
6. CHANGE IMPACT ANALYSIS
   Design vs existing code → what to create, modify, refactor
       │
       ▼
7. DATA FLOW MAPPING
   For each scenario → trace data through the system → identify gaps
       │
       ▼
8. REVIEW
   Interactive: human approves
   Autonomous: tech-design-reviewer subagent
       │
       ▼
9. COMMIT → transition to writing-plans
```

---

## Phase 0: External Doc Check

Before doing any design work, check if human-provided design documents already exist.

### What to look for

```bash
# API specifications
ls docs/openapi.json docs/openapi.yaml docs/swagger.json 2>/dev/null

# Design documents
ls docs/plans/*.md docs/design*.md docs/architecture*.md 2>/dev/null

# AGENTS.md references to external docs
grep -i "design\|api.*doc\|openapi\|swagger" AGENTS.md CLAUDE.md 2>/dev/null
```

### If external docs found → GAP ANALYSIS mode

不要从零设计。以已有文档为基线，只补缺口。

```markdown
## Gap Analysis Report

### Documents Found
- docs/openapi.json — API specification (covers 12 endpoints)
- docs/plans/auth-design.md — Auth system design (by human)

### Scenario Coverage Analysis
| Scenario | Covered by Existing Docs? | Gap |
|----------|--------------------------|-----|
| "Successful login" | ✅ openapi.json: POST /auth/login | — |
| "Account lockout" | ❌ Not in any doc | Need: lockout data model, API response for 423 |
| "Password reset" | ⚠️ Partial: endpoint defined but no email flow | Need: email service interface |

### Design Actions
- Full coverage (no design needed): 3 scenarios
- Gap (need supplemental design): 2 scenarios
- Partial (need to extend existing design): 1 scenario
```

For gaps, produce supplemental design (only for the missing parts).
Clearly mark which parts come from human docs vs AI supplement:

```markdown
## API Contracts

### POST /api/auth/login
> Source: docs/openapi.json (human-provided, no changes)

### POST /api/auth/login — 423 Response
> Source: AI supplement (not in original API spec)
> Gap: Account lockout response not specified in openapi.json
```

### If no external docs → FULL DESIGN mode

Proceed to Phase 1 (normal flow).

---

## Phase 1: Codebase Analysis

Before designing ANYTHING, understand what exists. This is non-negotiable.

### What to Read

```
Priority 1 — Architecture:
  - Project structure (directory layout)
  - AGENTS.md / CLAUDE.md / README (conventions)
  - Existing dependency injection / module wiring
  - Config files (database, API framework, ORM)

Priority 2 — Existing Domain:
  - Model/entity files → current domain model
  - Repository/DAO files → current data access patterns
  - Service files → current business logic patterns
  - Existing API routes → current endpoint conventions

Priority 3 — Patterns:
  - How are errors handled? (error types, HTTP status codes, response format)
  - How is authentication/authorization done?
  - How are validations structured?
  - What logging/observability patterns exist?
  - What testing patterns exist? (mocks, fixtures, factories)
```

### Produce Codebase Context Summary

```markdown
## Codebase Context

**Architecture style**: [layered / hexagonal / MVC / microservice / monolith]
**Language & framework**: [Python/FastAPI, Node/Express, Go/Gin, etc.]
**ORM / data access**: [SQLAlchemy, Prisma, GORM, TypeORM, etc.]
**API style**: [REST / GraphQL / gRPC]
**Response format convention**: [e.g., { data: T, error?: string }]
**Error handling pattern**: [e.g., custom exception classes → error handler middleware]
**Auth pattern**: [e.g., JWT in httpOnly cookie, middleware extracts user]
**Existing domain entities**: [User, Order, Product, etc. with key fields]
**Test patterns**: [pytest fixtures, jest mocks, factory_boy, etc.]

**Conventions detected**:
- File naming: [e.g., snake_case, kebab-case]
- Import style: [e.g., absolute imports from src/]
- Layer boundaries: [e.g., routes → services → repositories → models]
- Validation: [e.g., Pydantic models, Zod schemas, class-validator]
```

**CRITICAL: If you skip this phase, your design will clash with existing code.**
The implementer subagents will waste time reconciling your design with actual patterns.

---

## Phase 2: Domain Modeling

Read the .feature files. Extract every domain concept mentioned.

### Process

1. **Extract nouns** from scenarios (Given/When/Then steps)
   - "a user 'alice' with password" → User entity
   - "an access token" → Token value object
   - "the account should be locked" → AccountLockout concept

2. **Classify each concept**:

| Concept | Classification | Rationale |
|---------|---------------|-----------|
| **Entity** | Has identity, lifecycle, mutable state | User, Order, Product |
| **Value Object** | No identity, immutable, defined by attributes | Email, Money, Address, Token |
| **Aggregate** | Entity cluster with consistency boundary | User (root) + LoginAttempts + AccountLock |
| **Domain Event** | Something that happened, past tense | LoginFailed, AccountLocked, PasswordChanged |
| **Domain Service** | Operation that doesn't belong to one entity | AuthenticationService, PasswordStrengthChecker |

3. **Map relationships**:

```markdown
## Domain Model

### Entities
- **User**: id, username, email, password_hash, created_at, updated_at
  - Has many: LoginAttempt
  - Has one: AccountLock (optional)

### Value Objects
- **Email**: address (validated format)
- **Password**: hash, salt (never stored as plaintext)
- **AccessToken**: token_string, expires_at, user_id

### Aggregates
- **User Aggregate** (root: User)
  - User
  - LoginAttempt[] (recent attempts, for lockout logic)
  - AccountLock? (if currently locked)
  - Invariant: cannot login when AccountLock exists and not expired

### Domain Events
- **LoginSucceeded**: user_id, timestamp, ip_address
- **LoginFailed**: user_id, timestamp, ip_address, reason
- **AccountLocked**: user_id, locked_until, trigger (5th failed attempt)

### Domain Services
- **AuthenticationService**: validate_credentials(username, password) → Result<User, AuthError>
  - Checks lockout → verifies password → records attempt → issues token
```

### Validation Against Scenarios

Every scenario concept MUST appear in the domain model.
Every domain concept MUST trace back to at least one scenario.

```markdown
## Scenario-to-Domain Tracing

| Scenario | Domain Concepts Used |
|----------|---------------------|
| Successful login | User, Password, AccessToken, AuthenticationService, LoginSucceeded |
| Failed login | User, Password, AuthenticationService, LoginFailed |
| Account lockout | User, LoginAttempt, AccountLock, AccountLocked |
```

If a concept appears in your model but NOT in any scenario → you're over-designing. Remove it.

---

## Phase 3: API Contract Design

Derive API contracts from the scenarios. Each scenario implies an interaction.

### Process

1. **Read each When step** — this is the action, it implies an API call or interface method
2. **Read each Given step** — this may imply setup/prerequisite APIs
3. **Read each Then step** — this defines response expectations

### Output Format

For REST APIs:

```markdown
## API Contracts

### POST /api/auth/login
**Scenario coverage**: Successful login, Failed login, Account lockout

**Request**:
```json
{
  "username": "string (required, 1-50 chars)",
  "password": "string (required, 8-128 chars)"
}
```

**Response 200** (success):
```json
{
  "access_token": "string (JWT)",
  "expires_in": 3600,
  "user": {
    "id": "uuid",
    "username": "string"
  }
}
```

**Response 401** (invalid credentials):
```json
{
  "error": "invalid_credentials",
  "message": "Invalid username or password"
}
```

**Response 423** (account locked):
```json
{
  "error": "account_locked",
  "message": "Account locked due to repeated failures",
  "locked_until": "2026-03-30T15:00:00Z",
  "retry_after_seconds": 900
}
```

**Behavior**:
- Validates input format
- Checks if account is locked → 423
- Verifies credentials → 401 if wrong
- Records login attempt (success or failure)
- If failure count reaches threshold → locks account
- If success → resets failure count, issues JWT

**Follows existing patterns**:
- Response envelope matches existing `{ data?, error?, message? }` convention
- Error codes follow existing `snake_case` convention
- Auth header convention: `Authorization: Bearer <token>`
```

For non-REST interfaces (internal services, message queues, etc.), use the same
principle: derive the contract from scenario steps.

### Consistency Check

- Do response formats match existing API conventions in the codebase?
- Do error codes follow existing patterns?
- Is the URL structure consistent with existing routes?
- Are request validation rules derivable from scenario values?

---

## Phase 4: Data Model Design

Translate domain model into the project's specific data storage.

### Process

1. **Map entities/value objects to storage** (tables, collections, key-value entries)
2. **Define schemas** with types matching the ORM/database
3. **Identify relationships** (foreign keys, embedded documents, etc.)
4. **Plan migrations** if modifying existing tables

### Output Format

```markdown
## Data Model

### New Tables/Collections

#### login_attempts
| Column | Type | Constraints | Notes |
|--------|------|-------------|-------|
| id | UUID | PK, default gen | |
| user_id | UUID | FK → users.id, NOT NULL, INDEX | |
| success | BOOLEAN | NOT NULL | |
| ip_address | VARCHAR(45) | NULLABLE | IPv4 or IPv6 |
| attempted_at | TIMESTAMP | NOT NULL, default NOW | |

#### account_locks
| Column | Type | Constraints | Notes |
|--------|------|-------------|-------|
| id | UUID | PK | |
| user_id | UUID | FK → users.id, UNIQUE, NOT NULL | One lock per user |
| locked_until | TIMESTAMP | NOT NULL | |
| reason | VARCHAR(100) | NOT NULL | e.g., "5_failed_attempts" |
| created_at | TIMESTAMP | NOT NULL, default NOW | |

### Modified Tables

#### users
| Change | Column | Type | Notes |
|--------|--------|------|-------|
| ADD | failed_login_count | INTEGER | default 0, reset on success |

### Indexes
- login_attempts(user_id, attempted_at DESC) — for recent attempt queries
- account_locks(user_id) — UNIQUE, for lockout check

### Migration Plan
1. Add `failed_login_count` to users (backward compatible, default 0)
2. Create `login_attempts` table
3. Create `account_locks` table
4. Migration is additive — no breaking changes to existing queries
```

### Compatibility Check

- Does the schema follow existing naming conventions (snake_case? camelCase?)?
- Are column types consistent with existing tables?
- Is the migration additive (no breaking changes)?
- Does the ORM need new model files or modifications to existing ones?

---

## Phase 5: Interface & Abstraction Design

Define the contracts between layers. This is what makes the code maintainable.

### Process

1. **Identify layer boundaries** from codebase analysis
2. **Define interfaces/protocols/abstract classes** for each boundary crossing
3. **Specify dependency direction** (always inward — clean architecture)

### Output Format

```markdown
## Interface Design

### Layer Architecture (for this feature)

```
Routes/Controllers
    │ uses
    ▼
AuthenticationService (interface)
    │ uses
    ▼
UserRepository (interface)    LoginAttemptRepository (interface)
    │ implements                   │ implements
    ▼                              ▼
SQLAlchemyUserRepo             SQLAlchemyLoginAttemptRepo
```

### Interfaces

#### AuthenticationService (Protocol/Interface)
```python
class AuthenticationService(Protocol):
    def authenticate(self, username: str, password: str) -> AuthResult:
        """
        Returns:
          AuthResult.success(user, token) — on valid credentials
          AuthResult.failed(reason) — on invalid credentials
          AuthResult.locked(until) — on locked account
        """
        ...

    def is_account_locked(self, user_id: UUID) -> Optional[datetime]:
        """Returns locked_until if locked, None if not."""
        ...
```

#### UserRepository (Protocol/Interface)
```python
class UserRepository(Protocol):
    def find_by_username(self, username: str) -> Optional[User]: ...
    def increment_failed_login(self, user_id: UUID) -> int: ...
    def reset_failed_login(self, user_id: UUID) -> None: ...
```

#### LoginAttemptRepository (Protocol/Interface)
```python
class LoginAttemptRepository(Protocol):
    def record(self, attempt: LoginAttempt) -> None: ...
    def recent_failures(self, user_id: UUID, since: datetime) -> int: ...
```

### Design Decisions
- **Why interfaces for repositories?** Existing codebase uses repository pattern.
  Keeps service layer testable without database.
- **Why AuthResult instead of exceptions?** Existing codebase uses result types
  for expected failures (login failure is expected, not exceptional).
  Exceptions reserved for unexpected errors (database down).
- **Where does lockout logic live?** In AuthenticationService, not in the route
  handler. Route handler only translates AuthResult → HTTP response.
```

### Consistency Check

- Do interfaces follow existing abstraction patterns in the codebase?
- Is the dependency direction consistent (no circular deps)?
- Are the abstractions at the right level? (not over-abstracted, not under-abstracted)
- Can step definitions in BDD tests interact through these interfaces?

---

## Phase 6: Change Impact Analysis

This is the bridge between design and existing code. The most critical phase
for established codebases.

### Process

1. **Map each design element to existing files**
2. **Classify changes**: New file, Modify existing, Refactor
3. **Identify risks**: Breaking changes, migration needs, test updates

### Output Format

```markdown
## Change Impact Analysis

### New Files
| File | Purpose | Template |
|------|---------|----------|
| src/models/login_attempt.py | LoginAttempt entity + ORM model | Follow User model pattern |
| src/models/account_lock.py | AccountLock entity + ORM model | Follow User model pattern |
| src/repositories/login_attempt_repo.py | LoginAttemptRepository impl | Follow user_repo.py pattern |
| src/services/auth_service.py | AuthenticationService impl | Follow existing service pattern |
| migrations/003_add_login_tracking.py | DB migration | Follow existing migration pattern |

### Modified Files
| File | Current State | Change Required | Risk |
|------|--------------|-----------------|------|
| src/models/user.py | User entity with basic fields | Add failed_login_count field | LOW — additive |
| src/routes/auth.py | Login route, returns token | Inject AuthService, handle lockout response | MEDIUM — behavior change |
| src/repositories/user_repo.py | Basic CRUD | Add increment/reset failed login methods | LOW — additive |
| tests/conftest.py | Test fixtures | Add LoginAttempt and AccountLock fixtures | LOW — additive |

### NOT Modified (explicitly)
| File | Reason |
|------|--------|
| src/models/base.py | Base model class — no changes needed |
| src/middleware/auth.py | Token validation middleware — unrelated to login flow |
| src/routes/user.py | User profile routes — unrelated |

### Risk Assessment
- **Breaking changes**: None. All changes are additive.
- **Migration**: Required. New tables + new column on existing table.
- **Existing tests**: Should continue passing. Login route behavior changes
  need test updates only if existing tests assert specific response shapes.
```

---

## Phase 7: Data Flow Mapping

For each key scenario, trace data through the designed system.

### Output Format

```markdown
## Data Flows

### Scenario: Account lockout after 5 failed attempts

```
Client                Route Handler          AuthService              Repos            DB
  │                       │                      │                      │              │
  ├─ POST /auth/login ──→│                      │                      │              │
  │  {user,pass}         │                      │                      │              │
  │                      ├─ authenticate() ────→│                      │              │
  │                      │                      ├─ is_locked?(user) ──→│──query──────→│
  │                      │                      │◄─ not locked ────────│◄─────────────│
  │                      │                      │                      │              │
  │                      │                      ├─ verify_password() ──→│──query──────→│
  │                      │                      │◄─ INVALID ───────────│◄─────────────│
  │                      │                      │                      │              │
  │                      │                      ├─ record_attempt() ──→│──insert─────→│
  │                      │                      ├─ incr_failed() ─────→│──update─────→│
  │                      │                      │◄─ count = 5 ─────────│◄─────────────│
  │                      │                      │                      │              │
  │                      │                      ├─ lock_account() ────→│──insert─────→│
  │                      │                      │                      │              │
  │                      │◄─ AuthResult.locked ─│                      │              │
  │◄─ 423 {locked_until}│                      │                      │              │
```

### Scenario: Successful login (happy path)

[... similar trace ...]
```

This makes it explicit how each scenario's Given/When/Then maps to actual system calls.

---

## Phase 8: Review

### Interactive Mode (human present)

Present the design **section by section**, in this order:

1. Codebase context summary → "Does this match your understanding?"
2. Domain model → "Are these the right entities and relationships?"
3. API contracts → "Do these endpoints and response shapes make sense?"
4. Data model → "Any concerns about the schema design?"
5. Interface design → "Is this the right level of abstraction?"
6. Change impact → "Anything I missed or misidentified?"

Each section: present, get feedback, revise if needed before moving to next.

### Autonomous Mode (Ralph Loop)

Dispatch **tech-design-reviewer subagent** using `./tech-design-reviewer-prompt.md`.

The reviewer receives:
1. The .feature files (WHAT)
2. The full technical design document (HOW)
3. Relevant existing codebase files (CONTEXT)

The reviewer checks:
- Design supports ALL scenarios (coverage)
- Design doesn't contradict existing patterns (consistency)
- Abstractions are appropriate (not over/under-engineered)
- Data model handles all scenario data needs (completeness)
- Change impact is accurate (no missed files)
- API contracts match existing conventions (coherence)

Max 2 revision rounds. If still failing → NEEDS_HUMAN_DESIGN.

---

## Phase 9: Commit and Transition

### Design Document

Save to: `docs/superpowers/designs/YYYY-MM-DD-<topic>-technical-design.md`

This is a LIVING DOCUMENT during implementation. Subagent implementers reference it.
If an implementer discovers the design needs adjustment, they report back to coordinator.

### Commit

```bash
git add docs/superpowers/designs/
git commit -m "design(bdd): technical design for [topic]

Domain model: N entities, M value objects
API contracts: N endpoints
Data model: N new tables, M modified
Interfaces: N defined
Change impact: N new files, M modified"
```

### Transition to writing-plans

The technical design document becomes a PRIMARY INPUT to writing-plans,
alongside the .feature files.

```
writing-plans now receives:
  1. .feature files → WHAT to build (scenarios)
  2. Technical design → HOW to build it (architecture)

  The plan task template includes:
  - Which domain entities this task creates/modifies
  - Which API endpoint(s) this task implements
  - Which interfaces this task implements
  - Which data model changes this task includes
  - Exact file paths FROM the change impact analysis
```

---

## Interaction with Other Skills

| Skill | Relationship |
|-------|-------------|
| brainstorming / auto-feature | UPSTREAM — produces .feature files that are input to this skill |
| writing-plans | DOWNSTREAM — consumes the technical design to produce task plans |
| subagent-driven-development | INDIRECT — implementer subagents reference the design document |
| behavior-driven-development | INDIRECT — BDD cycle implements the designed interfaces |
| systematic-debugging | REFERENCE — design doc helps trace bugs through data flows |

---

## Anti-Patterns

### 1. Designing Without Reading the Codebase
The #1 failure mode. If you design a REST API but the project uses GraphQL,
or you design SQL tables but the project uses MongoDB, the entire design is waste.
**Phase 1 (codebase analysis) is non-negotiable.**

### 2. Over-Abstraction
If the scenarios describe 3 simple CRUD operations, don't design a hexagonal
architecture with 5 layers of indirection. Match the complexity of the design
to the complexity of the scenarios.

### 3. Under-Abstraction
If the scenarios imply complex business logic (lockout rules, pricing calculations),
don't dump everything in the route handler. Extract a domain service.

### 4. Designing Beyond Scenario Scope
If no scenario mentions "admin can unlock accounts", don't design an admin API.
Design for the scenarios that exist. YAGNI.

### 5. Ignoring Existing Patterns
The codebase uses repository pattern → your design uses repositories.
The codebase uses service layer → your design uses services.
Don't introduce new architectural patterns without explicit justification.

---
name: bdd-runner
description: >
  Runs behave BDD tests and interprets results. Use when the user wants to execute behave,
  run specific feature files or scenarios, filter by tags, configure output formats, or
  diagnose test failures. Triggers include "run behave", "run tests", "execute feature
  files", "run scenarios tagged with...", "behave --tags", "why is this test failing",
  or any request to execute or configure BDD tests with the behave framework.
---

# BDD Runner

## Overview

Runs behave BDD tests, configures execution options, and interprets results. Behave discovers feature files in `features/` (or the path configured in `behave.ini`).

## AI 上下文优化（重要）

behave 默认 pretty 格式会输出所有场景的每一步详情，包括已通过的场景。这些冗余输出会大量占用 AI 上下文窗口。**AI 执行 behave 时必须控制输出量。**

### 推荐执行方式

```bash
# 标准执行：progress3 只输出点号，失败时才显示详情
behave -f progress3 --no-capture --stop features/

# 需要看失败详情时：用 plain 格式但只保留失败和摘要
behave -f plain --no-capture --stop features/ 2>&1 | tail -50

# 检查 undefined steps：dry-run 只输出未定义的，不执行
behave --dry-run --no-snippets=false features/ 2>&1 | grep -A2 "undefined\|You can implement"

# 只看摘要行（通过/失败/跳过计数）
behave -f progress3 features/ 2>&1 | tail -5
```

### 禁止的执行方式

```bash
# 禁止：pretty 格式会输出所有步骤详情，浪费上下文
behave features/
behave -f pretty features/

# 禁止：不加 --stop 会跑完所有场景，大量失败输出
behave -f plain features/
```

### 输出控制原则

| 场景 | 推荐格式 | 理由 |
|------|----------|------|
| 日常执行 | `-f progress3 --stop` | 点号输出，失败即停 |
| 查看失败详情 | `-f plain --stop 2>&1 \| tail -50` | 只看最后的失败信息 |
| 检查 undefined | `--dry-run --no-snippets=false \| grep` | 只提取未定义的 step |
| 全量回归 | `-f progress3 --tags="not @pending"` | 点号 + 排除 pending |
| 调试单个场景 | `-f plain --no-capture features/x.feature:行号` | 单场景可用 plain |

## Basic Execution

```bash
# Run all features
behave

# Run a specific feature file
behave features/login.feature

# Run a specific scenario by line number
behave features/login.feature:25

# Dry run — parse and validate without executing steps
behave --dry-run

# Verbose — shows file loading and discovery details
behave -v
```

## Tag Filtering

```bash
# Run only @smoke scenarios
behave --tags=smoke

# Run @smoke but exclude @slow
behave --tags="smoke and not slow"

# Run either @smoke or @wip
behave --tags="smoke or wip"

# Exclude @wip scenarios
behave --tags="not wip"

# Work-in-progress mode: only @wip, no capture, stops on first error
behave -w
```

## Scenario Selection

```bash
# By name pattern (regex)
behave --name "login"
behave --name "user can.*"

# By file pattern
behave --include "login.*"
behave --exclude "slow.*"

# Stop at first failure
behave --stop

# Re-run previously failed scenarios (requires rerun formatter)
behave @rerun_failing.features
```

## Output Formats

```bash
# Default pretty output (colored)
behave

# Plain text (no ANSI colors)
behave -f plain

# Progress dots
behave -f progress3

# JSON output to file
behave -f json -o results.json

# JUnit XML for CI systems
behave --junit --junit-directory reports/

# Multiple formatters at once
behave -f pretty -f json -o results.json

# Step catalog (lists all available steps)
behave --steps-catalog

# Show snippets for undefined steps
behave --no-snippets=false
```

## Capture Control

```bash
# Disable stdout capture (see print output live)
behave --no-capture

# Disable log capture
behave --no-capture-log

# Set logging level
behave --logging-level DEBUG
```

## Interpreting Output

### All passing:
```
Feature: Login
  Scenario: Valid login
    Given I am on the login page     # passed
    When I enter valid credentials   # passed
    Then I should be logged in       # passed

1 feature passed, 0 failed, 0 skipped
1 scenario passed, 0 failed, 0 skipped
3 steps passed, 0 failed, 0 skipped, 0 undefined
```

### Step failure:
```
  Scenario: Invalid login shows error
    Given I am on the login page     # passed
    When I enter wrong password      # passed
    Then I should see "Login failed" # failed
      AssertionError: "Login failed" not found in response
```

### Undefined steps — behave prints implementation snippets:
```
You can implement step definitions for undefined steps with these snippets:

@given(u'some undefined step')
def step_impl(context):
    raise NotImplementedError(u'STEP: Given some undefined step')
```

Copy these snippets into a steps file and implement them.

## Configuration File

Create `behave.ini` (or `setup.cfg` `[behave]` section, or `.behaverc`) in the project root:

```ini
[behave]
# Default paths to look for features
paths = features

# Default tags to exclude
tags = not @wip

# Output format
format = pretty

# Capture settings
stdout_capture = false
log_capture = false
logging_level = WARNING

# Stop on first failure
stop = false

# JUnit reports directory
junit = false
junit_directory = reports
```

## Common Issues and Fixes

| Problem | Cause | Fix |
|---------|-------|-----|
| `ConfigError: No steps directory` | Missing `features/steps/` | Create the directory with at least one `.py` file |
| Step shows as `undefined` | Step text doesn't match any decorator | Run `behave --dry-run --no-snippets=false` to see generated snippets |
| `ImportError` in steps | Missing dependency or bad import | Check `features/environment.py`; run `behave -v` for details |
| `AmbiguousStep` error | Two patterns match the same step text | Make step patterns more specific |
| Flaky tests | Shared mutable state between scenarios | Use `context` for per-scenario state; reset in `after_scenario` |
| Steps skipped after failure | Default behavior | Use `behave --no-skipped` to show skipped; `--stop` to halt early |

## Useful Combinations

```bash
# Debug a specific failing scenario
behave --no-capture --no-capture-log features/login.feature:25

# CI pipeline run with JUnit output
behave --junit --junit-directory reports/ --tags="not @wip" -f plain

# Find all undefined steps across the project
behave --dry-run --no-snippets=false 2>&1 | grep "undefined"

# Run only fast smoke tests
behave --tags="smoke and not slow" --stop

# Generate step catalog for documentation
behave --steps-catalog -f plain
```

## Parallel Execution

```bash
# Built-in parallel (behave >= 1.2.7 with supporting runner)
behave --parallel --jobs 4

# Using behavex (external tool)
pip install behavex
behavex --parallel-processes 4 --parallel-scheme scenario
```

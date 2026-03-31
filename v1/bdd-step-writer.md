---
name: bdd-step-writer
description: >
  Creates Python step definition files for the behave BDD framework. Use when the user
  needs to implement Given/When/Then steps in features/steps/*.py files, write
  environment.py hooks, or set up fixtures. Triggers include "write step definitions",
  "implement steps for feature", "add step implementation", "write behave steps",
  "implement this scenario", or any request to create Python code mapping to Gherkin steps.
---

# BDD Step Creator

## Overview

Creates Python step definition files (`.py`) in `features/steps/` that implement the Given/When/Then steps from feature files. All `.py` files in the `steps/` directory are auto-loaded by behave.

## Basic Structure

```python
# features/steps/my_steps.py
from behave import given, when, then

@given('some precondition exists')
def step_impl(context):
    # Setup state
    context.value = setup_something()

@when('an action is performed')
def step_impl(context):
    # Perform action, store result
    context.result = perform_action(context.value)

@then('the outcome should be correct')
def step_impl(context):
    assert context.result == expected, f"Got {context.result!r}"
```

## Step Parameters

### Parse (default) — readable syntax:
```python
@then('I should see "{message}"')
def step_impl(context, message):
    assert message in context.response.text

@given('there are {count:d} items in the basket')
def step_impl(context, count):
    context.basket = create_basket(count)
```

Type codes: `{name:d}` = int, `{name:f}` = float, `{name}` = string (quoted with `""`).

### Regex matcher:
```python
from behave import use_step_matcher
use_step_matcher("re")

@when('I (?:search|look) for "(?P<term>[^"]+)"')
def step_impl(context, term):
    context.results = search(term)

use_step_matcher("parse")  # switch back
```

### cfparse — cardinality fields:
```python
use_step_matcher("cfparse")

@given('{count:d} users are registered')
def step_impl(context, count):
    ...
```

## Context Object

Shared state across steps in a scenario. Behave manages three scopes automatically (feature > scenario > step):

```python
@when('I call the API')
def step_impl(context):
    context.response = api_client.get('/endpoint')

@then('I get a 200 status')
def step_impl(context):
    assert context.response.status_code == 200

# Built-in context attributes:
# context.table  — table data from step
# context.text   — multi-line text from step
# context.failed — True if any step has failed
```

## Table Data

```python
@given('the following users exist')
def step_impl(context):
    for row in context.table:
        User.create(name=row['name'], role=row['role'])

@then('I should see these results')
def step_impl(context):
    for row in context.table:
        assert row['name'] in context.results
```

## Multi-line Text

```python
@given('the request body is')
def step_impl(context):
    context.request_body = context.text

@then('the response contains')
def step_impl(context):
    assert context.text in context.response.text
```

## Decorator Variants

```python
from behave import given, when, then, step, Given, When, Then

@step('a step that works as given, when, or then')
def step_impl(context):
    pass
```

`@step` matches any keyword. Title-case variants (`@Given`, `@When`, `@Then`) also work.

## Invoking Other Steps

```python
@when('I complete the full registration flow')
def step_impl(context):
    context.execute_steps('''
        when I fill in the registration form
         and I accept the terms
         and I click submit
    ''')
```

## environment.py Hooks

```python
# features/environment.py
from behave import fixture, use_fixture

def before_all(context):
    context.base_url = 'http://localhost:8000'

def before_scenario(context, scenario):
    context.db = setup_test_db()

def after_scenario(context, scenario):
    context.db.rollback()
    context.db.close()

def before_tag(context, tag):
    if tag == 'browser':
        context.browser = start_browser()

def after_tag(context, tag):
    if tag == 'browser':
        context.browser.quit()
```

## Fixtures

```python
from behave import fixture, use_fixture

@fixture
def db_connection(context):
    context.db = connect_to_db()
    yield context.db
    context.db.close()       # cleanup runs automatically

def before_all(context):
    use_fixture(db_connection, context)
```

## Reusing Steps from Libraries

```python
# features/steps/use_common_steps.py
from common_step_library import *   # imports all step registrations
```

## File Organization

```
features/steps/
  common_steps.py     # Shared steps (auth, navigation)
  api_steps.py        # API-specific steps
  db_steps.py         # Database setup steps
  ui_steps.py         # UI interaction steps
```

## Complete Example

```python
# features/steps/auth_steps.py
from behave import given, when, then
from myapp import create_user, login, get_dashboard


@given('a user "{username}" with password "{password}" exists')
def step_impl(context, username, password):
    context.user = create_user(username=username, password=password)


@given('I am on the login page')
def step_impl(context):
    context.page = 'login'


@when('I enter username "{username}" and password "{password}"')
def step_impl(context, username, password):
    context.response = login(username=username, password=password)


@then('I should be redirected to the dashboard')
def step_impl(context):
    assert context.response.status_code == 200
    assert context.response.url.endswith('/dashboard')


@then('I should see "{text}"')
def step_impl(context, text):
    assert text in context.response.text, (
        f"Expected to find {text!r} but got: {context.response.text[:200]}"
    )
```

## Best Practices

- **Thin steps** — steps call helpers/services, not raw implementation details
- **Reusable phrasing** — generic step text enables reuse across features
- **Meaningful failure messages** — `assert cond, f"Expected X but got {actual!r}"`
- **No sleep()** — use wait/polling helpers or framework waiters
- **Step function names don't matter** — `step_impl` is conventional; behave uses decorator matching

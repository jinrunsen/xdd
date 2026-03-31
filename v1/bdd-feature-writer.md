---
name: bdd-feature-writer
description: 使用Gherkin语法编写纯业务语言的BDD场景。在添加需求来表达用户故事、业务逻辑、异常处理、约束限制时使用。
---

你的目标是使用Gherkin格式和**纯业务语言**，在用户视角下通过场景描述与验收条件来编写需求。使其成为可执行的规范（Executable Specifications）,达成实例化需求的团队目标。

IMPORTANT: **绝不**使用技术术语、技术视角，深度思考场景的角色，配合合理的交互行为来编写用例。

---
### 步骤 1: 确认需求类型

添加的需求按照如下的类别与结构进行分类识别，添加到feature文件中对应的分区中
```
#### 1 功能描述

#### 2 主场景
描述最小化的实现价值的主场景，需要包含明确需要用户输入的信息，列表形式展示

#### 3 正常场景
描述更多输入、关键字段的不同输入下的正常场景，需要包含明确需要用户输入的信息，列表形式展示

#### 4 异常场景

描述以下场景:
1. 重复提交、并发操作导致的异常
2. 数据不一致
3. 资源异常
4. 时序异常
5. 网络异常

#### 5 约束

##### 5.1 字段输入约束
用户可以输入的每个字段的输入约束，包括但不限于，表格形式展示：
* 长度
* 特殊字符规则
* 空

##### 5.2 权限约束
用户角色和权限的对于当前需求场景的限制

##### 5.3 限额约束
用户在当前需求场景下的各个资源的:
1. 授权使用限制
2. 系统上限限制

##### 5.4 唯一性约束
数据的唯一性约束

#### 6 UI需求
1. 前端交互效果的需求描述
2. 明确对于后端的输入输出的要求

#### 7 技术需求
1. 可靠性 (Reliability)：即使在硬件、软件故障或人为操作失误的情况下，系统仍能持续正常工作，提供正确服务。
2. 可扩展性 (Scalability)：当系统的数据量、流量或处理复杂度增加时，系统有相应的策略（如水平扩展）来应对增长，保持性能。
3. 可维护性 (Maintainability)：提高工程效率，使系统易于理解、维护、Debug和演进，降低技术债务。

#### 8 测试需求
1. 可测试性需求
2. 需要模拟的场景工具需求
```


---

### 步骤 2: 用 Gherkin 编写 Feature 文件

文件路径: `features/<domain>/<feature_name>.feature`

**模板**:

```gherkin
# features/auth/authentication.feature

Feature: 用户登录
  作为一名注册用户
  我想要用我的邮箱和密码登录
  以便我可以访问我的账户

  Background:
    Given 应用程序正在运行
    And 我在登录页面
    Given 我是一名注册用户
      | 字段  | 值    |
      | 邮箱   | user@example.com |
      | 密码   | pwd123!Long |

  Scenario: 使用有效凭证成功登录
    # Validates: happy path
    When 我登录控制台
      | 字段  | 值    |
      | 邮箱   | user@example.com |
      | 密码   | pwd123!Long |
    Then 我收到通知"欢迎回来"

  Scenario: 因邮箱错误导致登录失败
    # Validates: email error
    When 我登录控制台
      | 字段  | 值    |
      | 邮箱   | invalid-email |
      | 密码   | pwd123!Long |
    Then 我收到通知"账号密码错误"
```

**关键要素**:
- ✅ 带有用户故事的 Feature 描述 (As a... I want... So that...)
- ✅ Background 部分 (公共前提条件)
- ✅ 每个 Scenario 标记了它验证的内容
- ✅ 纯业务语言 (无代码术语)
- ✅ 清晰、描述性的场景名称
- ✅ 需要传递多个数据时使用json格式

<important>
**用具体示例说明Feature**

示例使用通用的词汇，用户与开发成员都能轻松理解。它们通常使用Given... When... Then格式来表达。
example that illustrates the “Transfer funds between a client’s accounts” feature might look like this:
  <example>
  Scenario: Transferring money to a savings account
  Given Tess has a current account with $1000
  And she has savings account with $2000
  When she transfers $500 from her current account to her savings account
  Then she should have $500 in her current account
  And she should have $2500 in her savings account
  </example>
</important>

---

### 步骤 3: 验证业务语言 (Validate Business Language)

**检查每个场景**:

**❌ 技术语言 (禁止)**:
```gherkin
When 我 POST 到 "/api/auth/login" 端点
Then HTTP 状态码应该是 200
And JWT 令牌应该在响应头中
```

**✅ 业务语言 (使用)**:
```gherkin
When 我输入我的凭证并提交
Then 我应该看到 "欢迎回来"
And 我应该已登录到我的账户
```

**❌ 错误顺序 (避免）**:
在When之后编写Then做检查，如果需要执行新的用户操作，重新使用When编写新的用户行为
```gherkin
When 我请求风险分支列表
Then 我应该看到所有存在安全风险的分支
Then 我应该能够按"低风险"等级过滤分支  (应该使用When来编写用户的新行为)
Then 我应该看到"低风险"等级的分支
```

**规则**: 如果领域专家、业务专家、利益相关者看不懂，就重写它。

-----

## Gherkin Best Practices
### 场景名称规范

#### 场景名称避免使用模糊词汇
**✅ 好的示例**:
```gherkin
场景: 创建长度超过50个字符的分组被拒绝
```

**❌ 不好的示例**:
```gherkin
场景: 创建超长名称分组被拒绝
```

### 良好的场景编写

**✅ 声明式 (Declarative - 是什么，而非怎么做)**:

```gherkin
When 我使用有效凭证登录
Then 我应该看到我的仪表盘
```

**❌ 命令式 (Imperative - 太过细节)**:
```gherkin
When 我在邮箱字段输入 "user@example.com"
And 我在密码字段输入 "password123"
And 我移动鼠标到登录按钮
And 我点击登录按钮
Then 我应该看到一个 class 为 "dashboard" 的 div
```

### 良好的步骤编写

**✅ 可复用**:
```gherkin
Given 我已登录为 "user@example.com"
```

**❌ 太具体**:
```gherkin
Given 数据库中有一个用户 "user@example.com" 密码为 "pass123"
And 我导航到 "/login"
And 我在 "#email-input" 中输入 "user@example.com"
And 我在 "#password-input" 中输入 "pass123"
And 我点击 "#login-button"
```

### 擅用 Scenario Outline与Data Table来消除冗余

当大量场景的步骤与验收逻辑一样，只有数据不同时，使用Secenario Outline与Data Table来减少重复的场景

#### Scenario Outline

The `Scenario Outline` keyword can be used to run the same `Scenario` multiple times,
with different combinations of values.

The keyword `Scenario Template` is a synonym of the keyword `Scenario Outline`.

Copying and pasting scenarios to use different values quickly becomes tedious and repetitive:

```gherkin
Scenario: eat 5 out of 12
  Given there are 12 cucumbers
  When I eat 5 cucumbers
  Then I should have 7 cucumbers

Scenario: eat 5 out of 20
  Given there are 20 cucumbers
  When I eat 5 cucumbers
  Then I should have 15 cucumbers
```

We can collapse these two similar scenarios into a `Scenario Outline`.

Scenario outlines allow us to more concisely express these scenarios through the use
of a template with `< >`-delimited parameters:

```gherkin
Scenario Outline: eating
  Given there are <start> cucumbers
  When I eat <eat> cucumbers
  Then I should have <left> cucumbers

  Examples:
    | start | eat | left |
    |    12 |   5 |    7 |
    |    20 |   5 |   15 |
```

##### Examples

A `Scenario Outline` must contain one or more `Examples` (or `Scenarios`) section(s). Its steps are interpreted as a
template
which is never directly run. Instead, the `Scenario Outline` is run *once for each row* in
the `Examples` section beneath it (not counting the first header row).

The steps can use `<>` delimited *parameters* that reference headers in the examples table.
Cucumber will replace these parameters with values from the table *before* it tries
to match the step against a step definition.

You can use parameters in `Scenario Outline` descriptions as well.

You can also use parameters in [multiline step arguments](#step-arguments).使用

### Background vs Scenario

**使用 Background** 处理公共前提条件:
```gherkin
Background:
  Given 我在登录页面

Scenario: ...
  # 不要重复 "Given 我在登录页面"
```

#### Data Tables

`Data Tables` are handy for passing a list of values to a step definition:

```gherkin
Given the following users exist:
  | name   | email              | twitter         |
  | Aslak  | aslak@cucumber.io  | @aslak_hellesoy |
  | Julien | julien@cucumber.io | @jbpros         |
  | Matt   | matt@cucumber.io   | @mattwynne      |
```
Just like `Doc Strings`, `Data Tables` will be passed to the step definition as the last argument.

##### Table Cell Escaping

If you want to use a newline character in a table cell, you can write this
as `\n`. If you need a `|` as part of the cell, you can escape it as `\|`. And
finally, if you need a `\`, you can escape that with `\\`.


### When vs Then

**使用 When** 描述用户主动发起的行为
**使用 Then** 描述用户预期观测到的结果

```gherkin
When 我请求风险分支列表
Then 我应该看到所有存在安全风险的分支
```

---

## 备注

**示例的作用流程**
定义一组具体示例，用以说明该功能的关键结果:
Business goal -> Features -> Examples -> Executable specifications
Features: You only want to build features that help contribute to your business goals
Examples: Features are illustrated with concrete examples
Executable specifications: guide development and testing

**为什么要用业务语言？**
- 利益相关者可以验证需求
- 非技术产品负责人可以审查
- 每个人都能理解的活文档
- 测试成为沟通工具

**Gherkin 关键字**:
- `Feature`: 高层级能力
- `Background`: 公共前提条件
- `Scenario`: 具体测试用例
- `Given`: 描述先决条件和环境的初始状态
- `When`: 描述行动或事件（即待测试的行为）
- `Then`: 描述预期的、可验证的结果（即验收标准）
- `And`/`But`: 用于连接多个同类型步骤，提高可读性

**"Excellence or nothing"** 🔥

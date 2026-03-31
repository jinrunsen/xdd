# AI-Native 开发平台 — 产品需求文档（PRD）

> **文档版本**: v1.1
> **创建日期**: 2026-03-29
> **最后更新**: 2026-03-31
> **状态**: 初稿
> **技术栈**: Go生态为主 / React+TypeScript前端 / gRPC+HTTP REST混用

---

## 一、产品愿景

构建一条**从业务需求到可运行代码的完整AI驱动流水线**。以BDD（行为驱动开发）为核心方法论，以DDD（领域驱动设计）为架构理论基础，让AI承担绝大部分编码和设计推导工作，人在关键节点上保留审核控制权。

**核心设计哲学：每一步的产出都是下一步的输入协议，每一步都有验证机制，feature → code单向派生。**

---

## 二、目标用户与使用场景

**目标用户**: 内部团队（产品、开发、QA）

**核心使用场景**:
- 产品经理用业务语言编写和评审Feature需求
- 架构师审核AI推导的DDD设计和API契约
- 开发者通过AI完成BDD驱动的编码，不直接手写业务代码
- QA通过同一套Feature驱动多层级测试验证
- AI Agent自主完成编码→测试→修复的闭环，人按需介入

---

## 三、整体流程架构

整条流水线分为18个模块，分4个大的Phase。每个Phase有明确的交付物和审核门禁。

### Phase 0：项目初始化（存量项目适用）

```
[0] 存量项目逆向 → 生成Feature文件 + DDD设计文件 → 进入标准流程
```

Phase 0 的交付物：从存量代码逆向生成的Feature文件集合、DDD设计文件、API契约文件。经人工审核后进入标准Phase 1流程。

### Phase 1：需求定义（人主导，AI辅助）

```
[1] Feature编写 → [2] 需求评审 → [3] 技术约束输入 → [11] 敏捷管理（评估拆分）
```

Phase 1 的交付物：经过评审和定稿的Feature文件集合（含技术约束Feature），状态标记为`approved`，并完成工作量评估和迭代拆分。

### Phase 2：设计推导（AI主导，人审核，多模型对抗）

```
[4] DDD领域设计（战略→战术，逐层拆分）→ [5] API契约定义 → [13] 多模型对抗验证
```

Phase 2 的交付物：锁定的DDD设计文件（YAML）+ API契约文件（protobuf/OpenAPI），经过多模型交叉审查。

### Phase 3：实现与验证（AI自主，人审核）

```
[6] BDD驱动编码 → [7] 契约测试解耦 → [8] 前端用例测试 → [9] E2E测试 → [10] 代码质量保障
```

Phase 3 的交付物：通过全部BDD场景验证、契约测试、E2E测试、代码审查的可部署代码。

### 贯穿全流程的基础设施

```
[12] 上下文管理（状态持久化）
[14] 任务驱动的AI异步长时运行（Ralph-Loop）
[15] 通信软件集成（人机协作通道）
[16] 基于Ansible+CLI-Anything+Electron的E2E测试
```

---

## 四、详细需求规格

### 4.1 Feature需求编写

#### 4.1.1 问题定义

传统BDD实践中，Feature文件常退化为三种不良模式：UI操作级（"点击按钮→页面跳转"）、单服务API级（"POST /orders → 返回201"）、技术实现级（"数据库插入一条记录"）。这些写法让Feature丧失了业务可读性和跨服务验证能力。

#### 4.1.2 Feature语言规范

平台需要强制一种**业务域行为语言**，定义明确的"可以/不可以"边界。

**语言层次要求**:

| 维度 | 要求 | 正确示例 | 错误示例 |
|------|------|----------|----------|
| 角色 | 使用业务角色，非技术角色 | "买家"、"卖家"、"管理员" | "用户"、"client"、"前端" |
| 动作 | 使用业务动词，非技术动词 | "提交订单"、"确认收货" | "点击按钮"、"发送POST请求" |
| 状态 | 使用业务状态，非系统状态 | "订单已创建"、"库存已预扣" | "返回200"、"数据库新增一行" |
| 边界 | 不暴露服务划分 | "库存被预扣" | "InventoryService扣减库存" |
| 数据 | 使用业务概念，非字段名 | "收货地址"、"订单金额" | "address字段"、"total_amount列" |

**Feature文件标准模板**:

```gherkin
@domain:order @priority:P0 @status:draft
Feature: 买家下单

  作为买家
  我希望能够提交订单
  以便购买我选中的商品

  Background:
    Given 系统中存在可购买的商品"Go语言圣经"，单价 89.00 元，库存 100 件

  Scenario: 正常下单
    Given 买家已将"Go语言圣经" x2 加入购物车
    And 买家已确认收货地址为"北京市朝阳区xx路"
    When 买家提交订单
    Then 订单被成功创建
    And 订单总金额为 178.00 元
    And 商品"Go语言圣经"的库存变为 98 件

  Scenario: 库存不足时下单
    Given 商品"Go语言圣经"的库存仅剩 1 件
    And 买家已将"Go语言圣经" x2 加入购物车
    When 买家提交订单
    Then 下单失败
    And 买家收到提示"商品库存不足"
    And 商品"Go语言圣经"的库存仍为 1 件

  Scenario: 未登录用户下单
    Given 访客未登录
    When 访客尝试提交订单
    Then 操作被拒绝
    And 访客被引导至登录流程
```

#### 4.1.3 Feature文件组织结构

按业务域组织，与后续DDD领域划分自然对齐。

```
features/
├── order/                    # 订单域
│   ├── place_order.feature
│   ├── cancel_order.feature
│   └── order_query.feature
├── inventory/                # 库存域
│   ├── stock_check.feature
│   └── stock_adjustment.feature
├── payment/                  # 支付域
│   ├── pay_order.feature
│   └── refund.feature
├── user/                     # 用户域
│   ├── registration.feature
│   └── authentication.feature
└── _constraints/             # 技术约束（特殊目录）
    ├── performance.feature
    ├── security.feature
    └── compliance.feature
```

#### 4.1.4 AI辅助能力

| 能力 | 输入 | 输出 | 人的职责 |
|------|------|------|----------|
| Feature生成 | 自然语言需求描述/需求文档 | 符合语言规范的Feature文件 | 审核业务逻辑正确性 |
| Feature补全 | 已有Feature文件 | 补充边界场景和异常场景 | 审核场景覆盖度 |
| Feature重构 | 不符合语言规范的Feature | 重写为业务域行为语言 | 确认语义未失真 |
| Feature冲突检测 | 多个Feature文件 | 识别矛盾的业务规则 | 决策哪个规则优先 |

#### 4.1.5 Tag体系

Feature文件通过标准化Tag承载元数据，驱动后续所有流程。

| Tag | 用途 | 取值示例 |
|-----|------|----------|
| `@domain` | 所属业务域 | `order`, `payment`, `inventory` |
| `@priority` | 业务优先级 | `P0`, `P1`, `P2` |
| `@status` | 生命周期状态 | `draft`, `reviewing`, `approved`, `locked` |
| `@type` | Feature类型 | `functional`(默认), `constraint` |
| `@reviewer` | 评审人 | 人名 |
| `@review-date` | 评审日期 | ISO日期 |
| `@depends-on` | 依赖的其他Feature | Feature文件路径 |
| `@context` | 关联的限界上下文（Phase 2后回填） | `order-context` |

只有`@status:approved`的Feature才允许进入Phase 2。

---

### 4.2 需求评审

#### 4.2.1 XMind可视化

平台提供Feature → XMind的自动转换能力，用于评审会议的全局展示。

**转换规则**:

```
根节点: 产品名称
├── 业务域: 订单域 (@domain:order)
│   ├── Feature: 买家下单 [P0] [draft]
│   │   ├── Scenario: 正常下单
│   │   │   ├── Given: 买家已将商品加入购物车
│   │   │   ├── When: 买家提交订单
│   │   │   └── Then: 订单被成功创建 + 库存预扣
│   │   ├── Scenario: 库存不足时下单
│   │   └── Scenario: 未登录用户下单
│   ├── Feature: 取消订单 [P1] [draft]
│   └── Feature: 订单查询 [P2] [draft]
├── 业务域: 支付域 (@domain:payment)
└── 技术约束 (_constraints)
    ├── 性能约束
    └── 安全约束
```

**输出格式**: .xmind文件（ZIP包裹的JSON，可用XMind/百度脑图打开）。

**交互需求**: 思维导图中每个Scenario节点可折叠展开，Feature节点显示状态标签（颜色区分draft/reviewing/approved）。

#### 4.2.2 在线评审记录

每个Feature文件关联一个评审记录文件，存储在同目录下。

```
features/order/
├── place_order.feature
└── place_order.review.yaml
```

**评审记录结构**:

```yaml
# place_order.review.yaml
feature: place_order.feature
reviews:
  - round: 1
    date: "2026-03-28"
    reviewer: "张三"
    status: "request_changes"
    comments:
      - scenario: "正常下单"
        comment: "需要补充运费计算的场景"
        resolved: false
      - scenario: "库存不足时下单"
        comment: "需要明确是整单失败还是部分商品可下单"
        resolved: true
        resolution: "明确为整单失败"
  - round: 2
    date: "2026-03-29"
    reviewer: "张三"
    status: "approved"
    comments: []
```

**评审工作流**:

```
draft → reviewing → request_changes → reviewing → approved → locked
```

`locked`状态在进入Phase 2后自动设置，锁定后Feature文件不可修改，如需变更需走变更评审流程（新建review round）。

---

### 4.3 技术约束Feature

#### 4.3.1 约束分类

技术约束统一收纳在`features/_constraints/`目录下，用`@type:constraint`标记，按类型分为以下几类。

**性能约束**:

```gherkin
@type:constraint @category:performance @domain:order
Feature: 订单服务性能要求

  Scenario: 下单接口响应时间
    Given 系统处于日常负载（QPS < 500）
    When 买家提交订单
    Then 订单创建在 200ms 内完成（P95）

  Scenario: 下单接口高峰扛压
    Given 系统处于大促高峰（QPS = 5000）
    When 买家提交订单
    Then 订单创建在 500ms 内完成（P95）
    And 无订单数据丢失
    And 错误率低于 0.1%
```

**安全约束**:

```gherkin
@type:constraint @category:security
Feature: 数据安全要求

  Scenario: 用户敏感信息脱敏存储
    Given 订单包含用户手机号和收货地址
    When 订单数据被持久化到数据库
    Then 手机号以脱敏形式存储（保留前3后4）
    And 收货地址的详细门牌号加密存储

  Scenario: API认证要求
    Given 调用方未携带有效的认证凭证
    When 调用方请求任何业务接口
    Then 请求被拒绝，返回认证失败
    And 不泄露任何业务数据
```

**架构约束**:

```gherkin
@type:constraint @category:architecture
Feature: 代码分层约束

  Scenario: 领域层纯净性
    Given 开发者修改了domain层的代码
    When 代码提交时进行依赖检查
    Then domain层不存在对infrastructure层的import
    And domain层不存在对任何外部SDK的import

  Scenario: 禁止跨域直接调用
    Given 订单服务需要查询库存信息
    When 订单服务的代码被审查
    Then 订单服务通过API契约调用库存服务
    And 订单服务不直接访问库存服务的数据库
```

#### 4.3.2 约束的消费方式

| 约束类型 | 消费阶段 | 消费方式 |
|----------|----------|----------|
| 性能约束 | E2E测试（阶段9） | 压测场景自动生成 |
| 安全约束 | 编码（阶段6）+ Code Review（阶段10） | AI编码时遵守 + Agent审查 |
| 架构约束 | DDD设计（阶段4）+ Code Review（阶段10） | 影响设计决策 + lint规则 + Agent审查 |

---

### 4.4 DDD设计推导

#### 4.4.1 战略设计

**触发条件**: 所有Feature文件状态为`approved`。

**AI输入**:
- 全部`@status:approved`的Feature文件
- 全部技术约束Feature
- 团队提供的上下文（已有系统边界、组织架构等，可选）

**AI输出**: `design/strategic_design.yaml` + `design/strategic_design.md`（人类可读版本）

**strategic_design.yaml 结构**:

```yaml
version: "1.0"
generated_at: "2026-03-29T10:00:00Z"
status: draft  # draft → reviewing → approved → locked

domains:
  - name: order
    chinese_name: 订单域
    type: core  # core | supporting | generic
    description: "管理订单的完整生命周期，从创建到完成或取消"
    bounded_contexts:
      - name: order-context
        chinese_name: 订单上下文
        responsibility: "订单的创建、状态管理、查询"
        features:
          - order/place_order.feature
          - order/cancel_order.feature
          - order/order_query.feature
        owns_data:
          - "订单（Order）"
          - "订单项（OrderItem）"

  - name: inventory
    chinese_name: 库存域
    type: core
    bounded_contexts:
      - name: inventory-context
        chinese_name: 库存上下文
        responsibility: "商品库存的查询与变更"
        features:
          - inventory/stock_check.feature
          - inventory/stock_adjustment.feature
        owns_data:
          - "库存记录（Stock）"

  - name: payment
    chinese_name: 支付域
    type: core
    bounded_contexts:
      - name: payment-context
        chinese_name: 支付上下文
        responsibility: "支付发起、回调处理、退款"
        features:
          - payment/pay_order.feature
          - payment/refund.feature

  - name: user
    chinese_name: 用户域
    type: supporting
    bounded_contexts:
      - name: user-context
        chinese_name: 用户上下文
        responsibility: "用户注册、认证、信息管理"

context_map:
  - upstream: inventory-context
    downstream: order-context
    relationship: partnership
    description: "下单时需要检查和预扣库存，库存域提供同步查询接口"
    integration_pattern: synchronous_api

  - upstream: order-context
    downstream: payment-context
    relationship: customer-supplier
    description: "订单创建后触发支付流程，订单域发布领域事件"
    integration_pattern: domain_event

  - upstream: user-context
    downstream: order-context
    relationship: conformist
    description: "订单域使用用户域定义的用户标识，不做转译"
    integration_pattern: synchronous_api
```

**审核要点**: 人需要重点审核限界上下文的划分边界和上下文映射关系，这直接决定了后续的服务拆分和团队协作模式。

#### 4.4.2 战术设计

**触发条件**: 战略设计状态为`approved`。

**AI输入**:
- 锁定的战略设计文件
- 对应限界上下文关联的Feature文件
- 技术约束Feature

**AI输出**: 每个限界上下文一个战术设计文件。

**文件位置**: `design/contexts/{context-name}/tactical_design.yaml`

**tactical_design.yaml 结构**（以order-context为例）:

```yaml
version: "1.0"
context: order-context
status: draft

aggregates:
  - name: Order
    chinese_name: 订单聚合
    root_entity: Order
    description: "订单聚合根，管理订单及其明细的完整生命周期"

    entities:
      - name: Order
        type: aggregate_root
        fields:
          - name: id
            type: OrderID
            description: "订单唯一标识"
          - name: buyer_id
            type: UserID
            description: "买家标识"
          - name: items
            type: "[]OrderItem"
            description: "订单明细列表"
          - name: shipping_address
            type: ShippingAddress
            description: "收货地址"
          - name: total_amount
            type: Money
            description: "订单总金额"
          - name: status
            type: OrderStatus
            description: "订单状态"
          - name: created_at
            type: time.Time
          - name: updated_at
            type: time.Time

      - name: OrderItem
        type: entity
        fields:
          - name: id
            type: OrderItemID
          - name: product_id
            type: ProductID
          - name: product_name
            type: string
          - name: unit_price
            type: Money
          - name: quantity
            type: int
          - name: subtotal
            type: Money

    value_objects:
      - name: ShippingAddress
        fields:
          - { name: province, type: string }
          - { name: city, type: string }
          - { name: district, type: string }
          - { name: detail, type: string }
          - { name: receiver_name, type: string }
          - { name: receiver_phone, type: string }

      - name: Money
        fields:
          - { name: amount, type: "decimal.Decimal" }
          - { name: currency, type: string }

      - name: OrderStatus
        type: enum
        values: [Created, Paid, Shipped, Completed, Cancelled]

    domain_events:
      - name: OrderCreated
        description: "订单创建成功后发布"
        payload:
          - { name: order_id, type: OrderID }
          - { name: buyer_id, type: UserID }
          - { name: items, type: "[]OrderItemSnapshot" }
          - { name: total_amount, type: Money }

      - name: OrderCancelled
        description: "订单取消后发布，触发库存回补"
        payload:
          - { name: order_id, type: OrderID }
          - { name: reason, type: string }
          - { name: items, type: "[]OrderItemSnapshot" }

    repository:
      name: OrderRepository
      methods:
        - { name: Save, input: "*Order", output: "error" }
        - { name: FindByID, input: "OrderID", output: "*Order, error" }
        - { name: FindByBuyerID, input: "UserID, PageQuery", output: "[]Order, error" }

domain_services:
  - name: OrderPlacementService
    description: "编排下单流程：校验→库存预扣→创建订单→发布事件"
    dependencies:
      - OrderRepository
      - InventoryChecker  # 防腐层接口，不直接依赖库存域
    methods:
      - name: PlaceOrder
        input: "PlaceOrderCommand"
        output: "*Order, error"
        feature_ref: "order/place_order.feature::正常下单"

anti_corruption_layers:
  - name: InventoryChecker
    description: "库存域的防腐层接口，隔离订单域对库存域的直接依赖"
    interface_methods:
      - { name: CheckAndReserve, input: "[]ReserveItem", output: "ReservationResult, error" }
      - { name: ReleaseReservation, input: "ReservationID", output: "error" }
    implemented_by: "infrastructure/inventory_client.go（通过API契约调用库存服务）"
```

#### 4.4.3 Go项目结构生成

战术设计确认后，AI自动生成Go项目骨架。

```
services/
└── order-service/
    ├── cmd/
    │   └── server/
    │       └── main.go
    ├── internal/
    │   ├── domain/                    # 聚合、实体、值对象、领域事件
    │   │   ├── order.go               # Order聚合根
    │   │   ├── order_item.go          # OrderItem实体
    │   │   ├── value_objects.go       # ShippingAddress, Money, OrderStatus
    │   │   ├── events.go              # OrderCreated, OrderCancelled
    │   │   ├── repository.go          # OrderRepository接口
    │   │   └── services.go            # OrderPlacementService接口
    │   ├── application/               # 应用服务（编排Use Case）
    │   │   ├── place_order.go
    │   │   └── cancel_order.go
    │   ├── infrastructure/            # 接口实现、外部依赖适配
    │   │   ├── persistence/
    │   │   │   └── order_repo_pg.go   # PostgreSQL实现
    │   │   ├── messaging/
    │   │   │   └── event_publisher.go # 事件发布实现
    │   │   └── clients/
    │   │       └── inventory_client.go # 库存服务客户端（防腐层实现）
    │   └── interfaces/                # 入口层（HTTP/gRPC handler）
    │       ├── grpc/
    │       │   └── order_handler.go
    │       └── http/
    │           └── order_handler.go
    ├── api/                           # API契约定义
    │   ├── proto/
    │   │   └── order_service.proto
    │   └── openapi/
    │       └── order_api.yaml
    ├── features/                      # 本服务关联的BDD场景（软链接或复制）
    │   └── place_order.feature
    └── tests/
        ├── bdd/                       # godog step definitions
        │   └── place_order_steps_test.go
        ├── contract/                  # 契约测试
        │   └── inventory_consumer_test.go
        └── e2e/                       # E2E测试（集成环境）
```

---

### 4.5 API契约定义

#### 4.5.1 契约来源

API契约从DDD的上下文映射（context_map）中自动派生。两个限界上下文之间有交互关系，就需要一个契约。

**派生规则**:

| 上下文映射关系 | 契约类型 | 说明 |
|----------------|----------|------|
| synchronous_api | gRPC proto 或 OpenAPI | 同步调用，需定义请求/响应结构 |
| domain_event | 事件契约（AsyncAPI 或自定义YAML） | 异步通信，需定义事件Payload结构 |

#### 4.5.2 gRPC契约（服务间同步通信）

```protobuf
// api/proto/order_service.proto
// 自动生成自: design/contexts/order-context/tactical_design.yaml

syntax = "proto3";
package order.v1;
option go_package = "order-service/api/proto/orderv1";

service OrderService {
  // Feature ref: order/place_order.feature
  rpc PlaceOrder(PlaceOrderRequest) returns (PlaceOrderResponse);
  // Feature ref: order/cancel_order.feature
  rpc CancelOrder(CancelOrderRequest) returns (CancelOrderResponse);
  // Feature ref: order/order_query.feature
  rpc GetOrder(GetOrderRequest) returns (GetOrderResponse);
}

message PlaceOrderRequest {
  string buyer_id = 1;
  repeated OrderItemInput items = 2;
  ShippingAddressInput shipping_address = 3;
}

message PlaceOrderResponse {
  string order_id = 1;
  string status = 2;
  string total_amount = 3;  // decimal string
}

// ... 其余message定义
```

#### 4.5.3 HTTP REST契约（前端到后端通信）

```yaml
# api/openapi/order_api.yaml
openapi: 3.0.3
info:
  title: Order Service API
  version: 1.0.0

paths:
  /api/v1/orders:
    post:
      operationId: placeOrder
      summary: 买家下单
      # Feature ref: order/place_order.feature
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/PlaceOrderRequest'
      responses:
        '201':
          description: 订单创建成功
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/PlaceOrderResponse'
        '400':
          description: 下单失败（如库存不足）
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorResponse'
```

#### 4.5.4 事件契约（服务间异步通信）

```yaml
# api/events/order_created.yaml
event: OrderCreated
version: 1
source_context: order-context
consumers:
  - payment-context   # 收到事件后发起支付
  - notification-context  # 收到事件后发送通知
payload:
  order_id:
    type: string
    format: uuid
  buyer_id:
    type: string
  items:
    type: array
    items:
      type: object
      properties:
        product_id: { type: string }
        quantity: { type: integer }
        unit_price: { type: string, format: decimal }
  total_amount:
    type: string
    format: decimal
```

#### 4.5.5 契约变更管理

API契约变更需要走变更评审流程。契约文件纳入版本控制，任何变更需要确认所有Consumer已适配。平台提供契约兼容性检查工具：`aidev contract check`检测破坏性变更（如删除字段、改变字段类型）。

---

### 4.6 BDD驱动编码

#### 4.6.1 核心流程

```
Feature场景 → godog step定义（AI生成）→ 逐场景实现代码（AI编写）→ 运行godog验证 → 场景通过则继续下一个
```

**关键原则**: AI每次只聚焦于实现一个Scenario，运行通过后再进入下一个。不做一次性全部实现。

#### 4.6.2 godog集成

**Step Definition示例**:

```go
// tests/bdd/place_order_steps_test.go

func InitializeScenario(ctx *godog.ScenarioContext) {
    s := &placeOrderSuite{}

    ctx.Given(`^系统中存在可购买的商品"([^"]*)"，单价 ([\\d.]+) 元，库存 (\\d+) 件$`, s.productExists)
    ctx.Given(`^买家已将"([^"]*)" x(\\d+) 加入购物车$`, s.addToCart)
    ctx.Given(`^买家已确认收货地址为"([^"]*)"$`, s.setAddress)
    ctx.When(`^买家提交订单$`, s.placeOrder)
    ctx.Then(`^订单被成功创建$`, s.orderCreated)
    ctx.Then(`^订单总金额为 ([\\d.]+) 元$`, s.checkTotalAmount)
    ctx.Then(`^商品"([^"]*)"的库存变为 (\\d+) 件$`, s.checkStock)
}
```

#### 4.6.3 编码规范输入

编码规范以结构化文件形式提供给AI，作为代码生成的约束条件。

```yaml
# .aidev/coding_standards.yaml
go_version: "1.22"

rules:
  error_handling:
    - "所有error必须wrap上下文信息，使用fmt.Errorf(\"%w\", err)"
    - "禁止忽略error（_ = func()），必须显式处理"
    - "domain层返回领域错误类型，不返回基础设施错误"

  naming:
    - "接口命名使用-er后缀或动词（Reader, Saver, PlaceOrder）"
    - "私有函数首字母小写，公开函数首字母大写"
    - "禁止使用缩写命名（用customer不用cust）"

  architecture:
    - "domain层不import infrastructure层（单向依赖）"
    - "domain层不import任何外部SDK（保持纯净）"
    - "application层通过接口依赖domain层，不依赖具体实现"
    - "interfaces层只做协议转换（HTTP/gRPC → Application Command）"

  testing:
    - "domain层的单元测试不使用mock，直接测试纯逻辑"
    - "application层测试通过mock repository和外部服务接口"

  code_style:
    - "禁止魔数，常量必须命名"
    - "函数不超过50行，超过则拆分"
    - "struct字段按语义分组，组间空行分隔"
```

#### 4.6.4 AI编码的幂等启动提示词

每次AI开启新会话时，使用统一的幂等提示词，使AI可以异步持续工作：

```
请在 {service-name} 服务中执行以下操作：
1. 运行全部BDD场景：cd services/{service-name} && go test ./tests/bdd/ -v
2. 识别未实现的场景（step定义返回pending）
3. 实现第一个未实现的场景
4. 运行全部BDD场景验证，确保新实现不破坏已通过的场景
5. 如果有失败的场景，修复后重新验证
6. 重复以上步骤直到所有场景通过
```

---

### 4.7 服务间契约测试

#### 4.7.1 问题定义

大型系统中多个服务并行开发，服务A依赖服务B的接口。如果每次都需要服务B真实运行，开发效率极低。契约测试解决的是：**服务A基于契约生成mock独立开发和测试，同时保证服务B的真实实现不会违背这个契约。**

#### 4.7.2 gRPC契约测试方案

**Consumer端（调用方，如order-service调用inventory-service）**:

```go
// services/order-service/tests/contract/inventory_consumer_test.go

func TestInventoryConsumerContract(t *testing.T) {
    // 基于proto定义的契约，生成mock server
    mockInventory := contracttest.NewMockFromProto(
        "api/proto/inventory_service.proto",
    )

    // 定义期望的交互
    mockInventory.
        OnCall("CheckAndReserve").
        WithRequest(&inventoryv1.ReserveRequest{
            Items: []*inventoryv1.ReserveItem{
                {ProductId: "prod-001", Quantity: 2},
            },
        }).
        WillReturn(&inventoryv1.ReserveResponse{
            ReservationId: "rsv-001",
            Success: true,
        })

    // 启动mock server
    mockInventory.Start(t)
    defer mockInventory.Stop()

    // 运行order-service的BDD场景，此时inventory调用会命中mock
    // ...

    // 输出契约文件：contracts/order-service__inventory-service.contract.json
    mockInventory.WritePact("contracts/")
}
```

**Provider端（提供方，如inventory-service）**:

```go
// services/inventory-service/tests/contract/provider_test.go

func TestProviderContract(t *testing.T) {
    // 读取所有consumer对我的契约期望
    pacts := contracttest.LoadPacts("contracts/", "inventory-service")

    // 启动真实的inventory-service（使用测试数据库）
    server := startTestServer(t)

    // 逐条验证：我的真实实现是否满足所有consumer的期望
    for _, pact := range pacts {
        contracttest.VerifyProvider(t, server, pact)
    }
}
```

#### 4.7.3 HTTP REST契约测试方案

对于前端到后端的HTTP接口，使用OpenAPI契约 + 请求录制方式。

前端在测试中发出的HTTP请求被录制为契约文件，后端的Provider测试验证这些请求在真实服务上能得到预期响应。

#### 4.7.4 契约文件管理

```
contracts/
├── order-service__inventory-service.contract.json    # gRPC
├── order-service__payment-service.contract.json      # 事件
└── frontend__order-service.contract.json             # HTTP
```

契约文件纳入版本控制。CI流水线中，Provider的契约验证测试失败时阻断部署。

---

### 4.8 前端用例测试

#### 4.8.1 技术方案

前端使用Cucumber.js + Playwright驱动浏览器，执行同一套Feature文件。

**Feature文件共享**: 前端和后端使用同一套`features/`目录下的Feature文件，但各自实现不同的step definitions。

**后端step**: 直接操作domain/application层对象，验证业务逻辑。

**前端step**: 通过Playwright操作浏览器UI，验证用户交互流程。

#### 4.8.2 前端Step Definition示例

```typescript
// frontend/tests/bdd/steps/place_order.steps.ts
import { Given, When, Then } from '@cucumber/cucumber';
import { expect } from '@playwright/test';

Given('买家已将{string} x{int} 加入购物车', async function(productName, qty) {
  await this.page.goto('/products');
  await this.page.getByText(productName).click();
  await this.page.getByLabel('数量').fill(String(qty));
  await this.page.getByRole('button', { name: '加入购物车' }).click();
});

When('买家提交订单', async function() {
  await this.page.goto('/checkout');
  await this.page.getByRole('button', { name: '提交订单' }).click();
});

Then('订单被成功创建', async function() {
  await expect(this.page.getByText('下单成功')).toBeVisible();
});
```

#### 4.8.3 前端测试的mock策略

前端测试有两种模式：

| 模式 | 后端依赖 | 数据来源 | 使用场景 |
|------|----------|----------|----------|
| Mock模式 | 不需要真实后端 | 基于OpenAPI契约的mock server | 前端独立开发验证 |
| 联调模式 | 需要真实后端 | 真实后端服务 | 前后端联调验证 |

Mock模式使用契约生成的mock server（如Prism），前端step definitions指向mock server地址。联调模式指向真实后端服务地址（通过E2E测试环境提供）。

---

### 4.9 E2E测试环境

#### 4.9.1 环境架构

E2E测试需要一个完整的、隔离的运行环境，包含所有服务及其依赖。

**环境组成**:

```
┌─────────────────────────────────────────────────┐
│  E2E Test Environment                           │
│                                                 │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐           │
│  │ order   │ │inventory│ │ payment │  ...       │
│  │ service │ │ service │ │ service │           │
│  └────┬────┘ └────┬────┘ └────┬────┘           │
│       │           │           │                 │
│  ┌────┴────┐ ┌────┴────┐ ┌────┴────┐           │
│  │   PG    │ │  Redis  │ │  Kafka  │  ...      │
│  └─────────┘ └─────────┘ └─────────┘           │
│                                                 │
│  ┌─────────────────────────────────┐            │
│  │  Frontend (React Dev Server)    │            │
│  └─────────────────────────────────┘            │
└─────────────────────────────────────────────────┘
```

**环境编排方式**: Docker Compose（单机开发环境），文件自动生成自DDD战略设计（每个限界上下文对应一个服务容器）。

#### 4.9.2 CLI工具：aidev

`aidev`是平台的命令行控制中心，同时服务于人类开发者和AI Agent。

**环境管理命令**:

```bash
# 环境生命周期
aidev env up                          # 拉起全部服务和依赖
aidev env up --only order,inventory   # 只拉起指定服务
aidev env down                        # 销毁环境
aidev env status                      # 查看所有服务状态
aidev env logs order-service          # 查看指定服务日志
aidev env logs order-service --follow # 实时跟踪日志

# 数据管理
aidev env seed                        # 注入全部场景的基础数据
aidev env seed order/place_order      # 只注入指定Feature的数据
aidev env reset                       # 清空所有数据，恢复初始状态
```

**测试执行命令**:

```bash
# BDD测试（单服务，godog）
aidev test bdd order-service                    # 跑order-service的全部BDD场景
aidev test bdd order-service -f place_order     # 只跑指定Feature

# 契约测试
aidev test contract order-service               # 跑order-service的契约测试（consumer端）
aidev test contract inventory-service --provider # 跑inventory-service的Provider验证

# 前端测试
aidev test frontend                             # 跑前端BDD测试（Playwright）
aidev test frontend -f place_order --mock       # Mock模式
aidev test frontend -f place_order --live       # 联调模式（依赖真实后端）

# E2E测试（完整环境）
aidev test e2e                                  # 全部E2E场景
aidev test e2e order/                           # 只跑订单域
aidev test e2e --parallel 4                     # 并行执行

# 全量验证
aidev test all                                  # BDD + 契约 + 前端 + E2E
```

**设计与生成命令**:

```bash
# DDD设计
aidev design strategic                          # AI推导战略设计
aidev design tactical order-context             # AI推导指定上下文的战术设计
aidev design validate                           # 校验设计文件一致性

# 契约管理
aidev contract generate                         # 从DDD设计生成API契约
aidev contract check                            # 检测契约破坏性变更
aidev contract mock inventory-service           # 基于契约启动mock server

# 代码生成
aidev codegen scaffold order-service            # 生成项目骨架
aidev codegen steps order/place_order           # 生成godog step定义
```

**代码质量命令**:

```bash
aidev lint order-service                        # 运行lint
aidev review order-service                      # AI Code Review
aidev review order-service --fix                # AI Code Review并自动修复
```

#### 4.9.3 数据Seed机制

每个Feature的Background段描述的前置数据条件，需要转化为可执行的数据Seed脚本。

**Seed文件结构**:

```yaml
# seeds/order/place_order.seed.yaml
# 自动生成自: features/order/place_order.feature 的 Background

steps:
  - target: inventory-service
    action: create_product
    data:
      product_id: "prod-go-bible"
      name: "Go语言圣经"
      unit_price: "89.00"
      stock: 100

  - target: user-service
    action: create_user
    data:
      user_id: "buyer-001"
      name: "测试买家"
      role: "buyer"
```

`aidev env seed`命令读取seed文件，通过各服务的管理API或直接操作数据库注入数据。

#### 4.9.4 AI Agent的E2E闭环

AI Agent在编码完成后，自动执行以下闭环：

```
aidev env up →
aidev env seed →
aidev test e2e →
（如果失败）aidev env logs {failed-service} →
分析日志，修复代码 →
aidev test e2e →
（重复直到全部通过）→
aidev env down
```

---

### 4.10 代码质量保障

#### 4.10.1 Lint配置

基于golangci-lint，平台提供统一的lint配置。

```yaml
# .golangci.yml
linters:
  enable:
    - errcheck         # 检查未处理的error
    - govet            # 静态分析
    - staticcheck      # 高级静态分析
    - revive           # 替代golint
    - gosec            # 安全检查
    - depguard         # 依赖守卫（限制domain层的import）
    - goconst          # 检测魔数
    - funlen           # 函数长度限制
    - gocyclo          # 圈复杂度

linters-settings:
  depguard:
    rules:
      domain-purity:
        files:
          - "**/internal/domain/**"
        deny:
          - pkg: "database/sql"
            desc: "domain层禁止直接使用数据库包"
          - pkg: "net/http"
            desc: "domain层禁止直接使用HTTP包"
          - pkg: "**/infrastructure/**"
            desc: "domain层禁止依赖infrastructure层"

  funlen:
    lines: 50

  goconst:
    min-len: 2
    min-occurrences: 2
```

#### 4.10.2 Git Hooks

```yaml
# .aidev/hooks.yaml
pre-commit:
  - name: lint
    command: "aidev lint {staged-services}"
    blocking: true

  - name: unit-test
    command: "aidev test bdd {staged-services} --quick"
    blocking: true

  - name: feature-linkage
    command: "aidev check feature-link {staged-files}"
    description: "检查代码变更是否关联了Feature变更（单向派生原则）"
    blocking: true

pre-push:
  - name: contract-test
    command: "aidev test contract {affected-services}"
    blocking: true

  - name: full-bdd
    command: "aidev test bdd {affected-services}"
    blocking: true
```

#### 4.10.3 AI Code Review Agent

AI Code Review作为独立的审查步骤，在代码生成后、提交前执行。

**审查维度**:

| 维度 | 审查内容 | 数据来源 |
|------|----------|----------|
| 编码规范 | 命名、错误处理、代码风格 | `.aidev/coding_standards.yaml` |
| DDD分层 | domain层纯净性、依赖方向 | 战术设计文件 + 架构约束Feature |
| 安全合规 | 敏感数据处理、认证授权 | 安全约束Feature |
| 业务一致性 | 代码逻辑是否匹配Feature描述 | Feature文件 |
| 代码异味 | 过长函数、重复代码、过度耦合 | 通用最佳实践 |

**审查输出格式**:

```yaml
# review_report.yaml
service: order-service
reviewed_files:
  - file: internal/domain/order.go
    issues: []
    status: pass

  - file: internal/application/place_order.go
    issues:
      - line: 42
        severity: error
        category: architecture
        message: "application层直接import了database/sql，违反分层约束"
        suggestion: "通过domain层的Repository接口操作数据，不直接使用数据库包"
      - line: 78
        severity: warning
        category: code_style
        message: "函数PlaceOrder长度为67行，超过50行限制"
        suggestion: "将库存检查逻辑提取为独立的私有方法"
    status: fail

summary:
  total_files: 12
  passed: 10
  failed: 2
  errors: 1
  warnings: 1
```

#### 4.10.4 单向派生检查

平台强制执行"feature → code单向派生"原则。在Git Hook中实现以下检查：

**规则**: 如果本次提交只有代码变更（`internal/`目录下的文件），没有Feature变更（`features/`目录下的文件），且代码变更影响了业务逻辑（非纯重构），则提交被拒绝。

**判定逻辑**:
- 纯重构（不改变外部行为，BDD场景仍然全部通过）：允许只提交代码
- 功能变更（新增、修改、删除业务行为）：必须先提交对应的Feature变更
- 技术性变更（依赖升级、配置调整、性能优化）：允许只提交代码，但需在commit message中标注`[tech]`

---

### 4.11 敏捷管理

#### 4.11.1 问题定义

Feature文件描述了"要做什么"，但没有回答"多大"、"先做哪个"、"怎么拆进迭代"。团队需要在Feature定稿后、进入设计阶段前，完成工作量评估和迭代规划。

#### 4.11.2 需求规模评估

AI基于Feature的场景数量、业务复杂度、跨域依赖关系自动生成规模评估。

**评估维度**:

| 维度 | 权重因子 | 说明 |
|------|----------|------|
| 场景数量 | 基础 | 每个Scenario对应一个实现单元 |
| 业务规则复杂度 | 1x-3x | Given/Then中的条件分支越多越复杂 |
| 跨域依赖 | 1.5x | 涉及多个`@domain`的Feature额外加权 |
| 技术约束 | 1.2x | 关联`@type:constraint`的Feature额外加权 |
| 数据模型新增 | 1.3x | 需要新建聚合/实体的Feature额外加权 |

**评估输出**:

```yaml
# estimates/sprint_2026_q2_s1.yaml
features:
  - feature: order/place_order.feature
    scenarios: 3
    complexity: high
    cross_domain: [inventory, payment]
    story_points: 8
    breakdown:
      - "正常下单: 3 points（跨域编排）"
      - "库存不足下单: 2 points（异常分支）"
      - "未登录下单: 3 points（认证流程）"

  - feature: order/cancel_order.feature
    scenarios: 4
    complexity: medium
    cross_domain: [inventory, payment]
    story_points: 5

sprint_total: 13 story_points
team_velocity: 15 story_points/sprint
fit: true
```

#### 4.11.3 Feature拆分

当单个Feature的story points超过团队单Sprint承载量时，AI辅助将Feature拆分为多个可独立交付的子Feature。

**拆分策略**:

- **按场景拆分**: 将一个Feature的多个Scenario拆成独立Feature文件，标记`@depends-on`关系
- **按业务阶段拆分**: 如"下单"拆为"基础下单"（MVP）+ "优惠券下单"（增强）
- **按角色拆分**: 如"订单管理"拆为"买家视角"和"卖家视角"

**拆分输出保持Feature文件格式**，拆分后的子Feature自动继承父Feature的`@domain`和`@priority`标签，并添加`@parent`标签指向原Feature。

#### 4.11.4 迭代看板

平台维护一个轻量的迭代管理状态文件：

```yaml
# .aidev/sprints/current.yaml
sprint: "2026-Q2-S3"
start_date: "2026-03-25"
end_date: "2026-04-05"
velocity_target: 15

items:
  - feature: order/place_order.feature
    points: 8
    status: in_progress  # backlog | in_progress | in_review | done
    assignee: ai-agent-1
    phase: coding  # feature_writing | reviewing | designing | coding | testing

  - feature: order/order_query.feature
    points: 3
    status: backlog
```

可通过`aidev sprint status`查看当前迭代进度，通过`aidev sprint plan`触发AI辅助规划下一个迭代。

---

### 4.12 上下文管理

#### 4.12.1 问题定义

AI Agent在执行多步骤任务时（如从设计到编码到测试的完整流程），需要在多次会话之间保持一致的工作状态。传统做法依赖AI的上下文窗口，但长流程必然超出窗口限制。需要一个**外部化的上下文管理机制**，类似get-shit-done的状态持久化能力。

#### 4.12.2 上下文状态文件

每个AI Agent的工作会话对应一个本地状态文件，记录当前任务进度、已完成的步骤、待处理的项。

**状态文件位置**: `.aidev/context/{task-id}.context.yaml`

**状态文件结构**:

```yaml
# .aidev/context/task-order-service-coding.context.yaml
task_id: "task-order-service-coding"
task_type: bdd_coding
service: order-service
created_at: "2026-03-29T10:00:00Z"
updated_at: "2026-03-29T14:32:00Z"
status: in_progress  # pending | in_progress | blocked | completed | failed

# 当前工作进度
progress:
  total_scenarios: 12
  passed: 8
  failed: 1
  pending: 3
  current_focus: "order/cancel_order.feature::买家在发货前取消订单"

# 已完成的步骤记录
completed_steps:
  - step: "scaffold_project"
    completed_at: "2026-03-29T10:05:00Z"
    output: "services/order-service/ 骨架已生成"

  - step: "implement_scenario"
    scenario: "order/place_order.feature::正常下单"
    completed_at: "2026-03-29T11:20:00Z"
    attempts: 2
    final_result: pass

  - step: "implement_scenario"
    scenario: "order/place_order.feature::库存不足时下单"
    completed_at: "2026-03-29T12:45:00Z"
    attempts: 1
    final_result: pass

# 当前失败信息（供下一次会话恢复用）
current_failures:
  - scenario: "order/cancel_order.feature::已发货订单不允许取消"
    error: "expected status 400, got 200"
    last_attempt_at: "2026-03-29T14:30:00Z"
    attempts: 3
    ai_diagnosis: "CancelOrder方法未检查订单的shipping状态"

# 阻塞信息
blockers: []

# 依赖的外部资源状态
dependencies:
  inventory_service_mock: available
  payment_service_mock: available
  database: running
```

#### 4.12.3 上下文恢复机制

当AI Agent启动新会话时，首先读取上下文状态文件，恢复工作现场：

```bash
aidev agent resume task-order-service-coding
```

Agent的恢复流程：

1. 读取`.aidev/context/task-order-service-coding.context.yaml`
2. 根据`progress`判断当前进度
3. 根据`current_failures`了解上一轮的失败原因
4. 根据`completed_steps`跳过已完成的工作
5. 继续执行，执行结果实时写回状态文件

**关键设计**：状态文件是Agent唯一的记忆来源。Agent不需要也不应该依赖LLM的上下文记忆。每次会话都是从状态文件"冷启动"。

#### 4.12.4 多Agent协调

多个Agent可能同时在不同服务上工作。上下文管理层需要处理协调：

```
.aidev/context/
├── task-order-service-coding.context.yaml
├── task-inventory-service-coding.context.yaml
├── task-payment-service-coding.context.yaml
└── coordinator.yaml   # 全局协调状态
```

```yaml
# .aidev/context/coordinator.yaml
active_tasks:
  - task_id: task-order-service-coding
    agent: agent-1
    status: in_progress
    blocks: []
    blocked_by: []

  - task_id: task-inventory-service-coding
    agent: agent-2
    status: in_progress
    blocks: [task-order-service-coding]  # order依赖inventory的契约
    blocked_by: []

  - task_id: task-payment-service-coding
    agent: agent-3
    status: blocked
    blocked_by: [task-order-service-coding]  # 等待order发布OrderCreated事件契约
```

---

### 4.13 多模型对抗

#### 4.13.1 问题定义

单个AI模型生成的设计和代码可能存在盲区。通过多个模型的交叉审查和对抗生成，可以显著提升产出质量，尤其在DDD设计推导和Code Review这两个高判断力环节。

#### 4.13.2 对抗模式

平台支持三种多模型对抗模式：

**模式一：生成-审查（Generator-Reviewer）**

一个模型负责生成，另一个模型负责审查。审查模型不知道生成模型的推理过程，只看产出物和输入要求，独立判断是否合理。

适用场景：DDD战略设计、代码生成

```yaml
# .aidev/config.yaml
multi_model:
  ddd_design:
    mode: generator_reviewer
    generator: claude-opus
    reviewer: gpt-4o
    consensus_required: true  # 两个模型都同意才通过
```

**模式二：独立生成-择优（Independent-BestOf）**

多个模型独立生成同一个产出物，人或第三个模型选择最优方案，或融合多个方案。

适用场景：DDD战略设计（限界上下文划分方案）、Feature场景补全

```yaml
multi_model:
  strategic_design:
    mode: independent_bestof
    models: [claude-opus, gpt-4o, gemini-pro]
    selector: human  # human | ai_judge
    output: "每个模型输出一份方案，人选择或融合"
```

**模式三：红蓝对抗（Red-Blue Team）**

蓝方模型生成实现代码，红方模型尝试找出代码中的缺陷（不运行，纯静态审查）。红方发现的问题反馈给蓝方修复。

适用场景：Code Review、安全审查

```yaml
multi_model:
  code_review:
    mode: red_blue
    blue_team: claude-opus   # 编码
    red_team: gpt-4o         # 审查攻击
    rounds: 2                # 对抗轮数
```

#### 4.13.3 对抗在流程中的嵌入点

| 阶段 | 对抗模式 | 说明 |
|------|----------|------|
| DDD战略设计 | Independent-BestOf | 多模型各出一份限界上下文方案，人择优 |
| DDD战术设计 | Generator-Reviewer | 一个模型生成聚合设计，另一个审查是否符合DDD原则 |
| BDD编码 | Red-Blue | 蓝方编码，红方找bug |
| Code Review | Generator-Reviewer | 编码模型之外的模型做独立Code Review |
| Feature场景补全 | Independent-BestOf | 多模型各补充边界场景，取并集 |

#### 4.13.4 对抗记录

每次对抗的过程和结果记录在本地文件中，供人审核和后续优化模型选择策略。

```yaml
# .aidev/adversarial/ddd-strategic-2026-03-29.yaml
round: 1
task: strategic_design
mode: independent_bestof

proposals:
  - model: claude-opus
    bounded_contexts: 5
    summary: "将支付和退款拆为两个独立上下文"
    file: design/proposals/claude_strategic.yaml

  - model: gpt-4o
    bounded_contexts: 4
    summary: "支付和退款合并为一个结算上下文"
    file: design/proposals/gpt4o_strategic.yaml

  - model: gemini-pro
    bounded_contexts: 5
    summary: "与claude方案类似，但将通知域独立为通用域"
    file: design/proposals/gemini_strategic.yaml

decision:
  selected: claude-opus
  merged_from: [gemini-pro]  # 采纳了gemini的通知域独立建议
  decided_by: "架构师-李四"
  reason: "支付和退款业务周期不同，拆分更有利于独立演进"
```

---

### 4.14 任务驱动的AI异步长时运行（Ralph-Loop）

#### 4.14.1 问题定义

AI编码不应该是"人坐在旁边盯着"的同步过程。BDD的逐场景驱动模式天然支持一种幂等的、可无人值守运行的自动化循环——Ralph-Loop。

#### 4.14.2 Ralph-Loop核心机制

```
┌──────────────────────────────────────┐
│         Ralph-Loop 幂等循环           │
│                                      │
│   ① 运行所有BDD场景测试               │
│            ↓                         │
│   ② AI读取失败场景和错误信息            │
│            ↓                         │
│   ③ AI修复实现代码（或实现pending场景）  │
│            ↓                         │
│   ④ 回到 ①                           │
│                                      │
│   循环终止条件：所有场景全绿            │
└──────────────────────────────────────┘
```

**核心特性**：

- **幂等提示词**：无论第1轮还是第100轮，指令永远一样——"运行所有场景测试。实现未实现的场景。修复失败的场景。"
- **测试结果即状态**：AI不需要记住上一轮做了什么，红/绿就是全部信息。
- **每轮收敛**：只关心"当前什么是红的"，然后把它变绿。
- **可中断可恢复**：结合4.12上下文管理，任意时刻中断，下次从状态文件恢复。

#### 4.14.3 任务定义文件

每个异步长时任务由一个任务定义文件驱动：

```yaml
# .aidev/tasks/task-order-service-impl.yaml
task_id: task-order-service-impl
type: ralph_loop
service: order-service
features:
  - order/place_order.feature
  - order/cancel_order.feature
  - order/order_query.feature

config:
  max_rounds: 50                    # 最大循环轮数（安全阀）
  max_attempts_per_scenario: 5      # 单个场景最大修复次数
  timeout_per_round: 600            # 每轮最长时间（秒）
  model: claude-opus
  reviewer_model: gpt-4o            # 可选：每轮编码后的红蓝对抗

notifications:
  on_scenario_pass: silent           # 场景通过时不通知
  on_scenario_stuck: notify          # 场景连续失败3次时通知人
  on_all_green: notify               # 全绿时通知
  on_max_rounds: alert               # 达到最大轮数时告警
  channel: feishu                    # 通知渠道

schedule:
  start: "2026-03-29T22:00:00+08:00"  # 晚上10点启动
  priority: normal
```

#### 4.14.4 执行与监控

```bash
# 启动异步任务
aidev task start task-order-service-impl

# 查看任务状态
aidev task status task-order-service-impl

# 实时查看任务日志
aidev task logs task-order-service-impl --follow

# 列出所有运行中的任务
aidev task list --running

# 中断任务（可恢复）
aidev task pause task-order-service-impl

# 恢复任务
aidev task resume task-order-service-impl
```

**任务执行报告**:

每轮循环结束后，自动更新上下文状态文件（4.12）并生成轮次报告：

```yaml
# .aidev/tasks/reports/task-order-service-impl/round-007.yaml
round: 7
started_at: "2026-03-30T02:15:00Z"
ended_at: "2026-03-30T02:23:00Z"
duration: 480s

before:
  passed: 9
  failed: 2
  pending: 1

actions:
  - scenario: "cancel_order::已发货订单不允许取消"
    action: fix
    result: pass
    attempts: 1
  - scenario: "order_query::分页查询历史订单"
    action: implement
    result: pass
    attempts: 2
  - scenario: "cancel_order::买家取消后库存回补"
    action: fix
    result: fail  # 仍然失败
    attempts: 1
    error: "inventory mock未正确返回回补确认"

after:
  passed: 11
  failed: 1
  pending: 0

convergence: "+2 scenarios passed this round"
```

#### 4.14.5 卡死检测与人类介入

当Ralph-Loop陷入僵局时（同一个场景连续N次修复仍失败），自动触发升级：

1. **自动降级**：切换为多模型对抗模式（让另一个模型尝试修复）
2. **通知人类**：通过通信软件（4.15）发送具体的失败信息和AI的诊断
3. **暂停等待**：任务进入`blocked`状态，等待人类指导后恢复

---

### 4.15 通信软件集成

#### 4.15.1 问题定义

AI Agent需要在关键节点与人沟通：需要审核决策时、遇到阻塞时、完成重要里程碑时。团队成员也需要随时了解AI的工作进展。这些沟通不应该发生在命令行里，而应该在团队日常使用的通信工具中。

#### 4.15.2 集成通道

| 通信软件 | 集成方式 | 支持的交互 |
|----------|----------|------------|
| 飞书 | 飞书机器人 + Webhook | 通知推送、交互式审核卡片、群组讨论 |
| 企业微信 | 企业微信机器人 | 通知推送、简单交互 |
| Slack | Slack Bot + API | 通知推送、交互式审核、线程讨论 |
| 钉钉 | 钉钉机器人 | 通知推送 |

**配置**:

```yaml
# .aidev/config.yaml
communication:
  primary: feishu
  feishu:
    webhook_url: "https://open.feishu.cn/open-apis/bot/v2/hook/xxx"
    app_id: "cli_xxx"
    app_secret: "xxx"
    channels:
      team: "开发团队群"        # 团队级通知
      tech_lead: "架构师-李四"  # 个人级通知（审核请求）
      product: "产品团队群"     # 需求相关通知
```

#### 4.15.3 通知场景

**AI → 人（通知与请求）**:

| 触发事件 | 通知对象 | 消息内容 | 交互方式 |
|----------|----------|----------|----------|
| Feature生成完成待审核 | 产品群 | Feature摘要 + 场景列表 | 交互卡片：通过/驳回/讨论 |
| DDD设计方案待选择 | 架构师 | 多模型方案对比摘要 | 交互卡片：选择方案A/B/C |
| 场景连续失败卡死 | 开发者 | 失败场景 + 错误信息 + AI诊断 | 交互卡片：给出指导/跳过/暂停 |
| Sprint所有任务完成 | 团队群 | 完成摘要 + 全部通过报告 | 纯通知 |
| E2E测试全绿 | 团队群 | 测试报告摘要 | 纯通知 |
| 契约破坏性变更 | 相关服务开发者 | 变更详情 + 影响范围 | 交互卡片：确认/拒绝 |

**人 → AI（指令与反馈）**:

| 交互场景 | 人的操作 | AI的响应 |
|----------|----------|----------|
| 在群里@AI查询进度 | "@aidev 订单服务进度" | 返回当前BDD通过率、正在处理的场景 |
| 在群里@AI给出指导 | "@aidev order/cancel 这个场景需要先检查物流状态" | AI记录指导信息到上下文文件，恢复任务 |
| 在审核卡片上操作 | 点击"通过"/"驳回" | AI更新Feature/设计状态，推进或回退流程 |
| 在群里@AI启动任务 | "@aidev 开始跑订单服务" | AI启动Ralph-Loop任务 |

#### 4.15.4 飞书交互卡片示例

```json
{
  "msg_type": "interactive",
  "card": {
    "header": {
      "title": { "tag": "plain_text", "content": "DDD战略设计 — 待审核" },
      "template": "blue"
    },
    "elements": [
      {
        "tag": "div",
        "text": {
          "tag": "lark_md",
          "content": "**AI已生成3份限界上下文方案**\n\n方案A (Claude): 5个上下文，支付与退款分离\n方案B (GPT-4o): 4个上下文，支付与退款合并\n方案C (Gemini): 5个上下文，通知域独立\n\n[查看详细对比](/design/proposals/)"
        }
      },
      {
        "tag": "action",
        "actions": [
          { "tag": "button", "text": { "tag": "plain_text", "content": "选择方案A" }, "type": "primary", "value": {"action": "select_proposal", "proposal": "A"} },
          { "tag": "button", "text": { "tag": "plain_text", "content": "选择方案B" }, "value": {"action": "select_proposal", "proposal": "B"} },
          { "tag": "button", "text": { "tag": "plain_text", "content": "选择方案C" }, "value": {"action": "select_proposal", "proposal": "C"} },
          { "tag": "button", "text": { "tag": "plain_text", "content": "需要讨论" }, "type": "danger", "value": {"action": "need_discussion"} }
        ]
      }
    ]
  }
}
```

---

### 4.16 基于Ansible + CLI-Anything + Electron的E2E测试

#### 4.16.1 问题定义

原4.9章节的Docker Compose方案适用于后端服务的E2E测试，但企业级产品的E2E测试还需要覆盖：真实桌面/Web端的UI操作、跨网络的服务部署、复杂的环境编排（数据库初始化、证书配置、第三方服务模拟）。需要一个更强大的E2E测试基础设施。

#### 4.16.2 三层架构

**Ansible层（环境编排）**：负责测试环境的全生命周期管理——创建、配置、启动、销毁。Ansible Playbook定义环境的完整拓扑。

**CLI-Anything层（操作抽象）**：将所有环境操作、测试操作、数据操作封装为统一的CLI命令。AI Agent通过CLI-Anything与整个测试基础设施交互，不需要了解底层实现细节。

**Electron层（UI自动化）**：通过Electron封装的桌面端应用进行真实UI测试。BDD场景中的前端步骤通过Electron窗口内的Playwright驱动执行，模拟真实用户操作。

```
┌──────────────────────────────────────────────┐
│  BDD Feature场景                              │
│  Given/When/Then                              │
└──────────────┬───────────────────────────────┘
               │
     ┌─────────┴─────────┐
     ↓                   ↓
┌──────────┐      ┌──────────────┐
│CLI-Anything│      │   Electron    │
│（操作抽象）│      │（UI自动化）  │
└─────┬────┘      └──────┬───────┘
      │                  │
      ↓                  ↓
┌──────────┐      ┌──────────────┐
│  Ansible  │      │  Playwright  │
│（环境编排）│      │ （浏览器驱动）│
└─────┬────┘      └──────────────┘
      │
      ↓
┌──────────────────────────────────────────────┐
│  真实测试环境                                 │
│  Services + DB + MQ + 第三方Mock              │
└──────────────────────────────────────────────┘
```

#### 4.16.3 Ansible Playbook

```yaml
# ansible/playbooks/e2e_env.yml
---
- name: Setup E2E Test Environment
  hosts: test_servers
  roles:
    - role: common
      tags: [base]

    - role: database
      vars:
        pg_version: "16"
        databases:
          - name: order_db
            migrations: "services/order-service/migrations/"
          - name: inventory_db
            migrations: "services/inventory-service/migrations/"
      tags: [db]

    - role: messaging
      vars:
        kafka_topics:
          - name: order.events
            partitions: 3
          - name: inventory.events
            partitions: 3
      tags: [mq]

    - role: services
      vars:
        services:
          - name: order-service
            image: "registry/order-service:{{git_sha}}"
            env_file: "config/order-service.e2e.env"
            health_check: "/health"
          - name: inventory-service
            image: "registry/inventory-service:{{git_sha}}"
            env_file: "config/inventory-service.e2e.env"
            health_check: "/health"
      tags: [services]

    - role: seed_data
      vars:
        seed_files: "seeds/"
      tags: [seed]
```

#### 4.16.4 CLI-Anything封装

CLI-Anything将所有操作统一为AI可调用的命令接口：

```bash
# 环境管理（底层调用Ansible）
aidev e2e env provision              # 创建并配置环境
aidev e2e env deploy --sha abc123    # 部署指定版本
aidev e2e env health                 # 健康检查
aidev e2e env teardown               # 销毁环境

# 数据管理
aidev e2e data seed order/place_order   # 注入场景数据
aidev e2e data reset                    # 重置所有数据
aidev e2e data snapshot save pre_test   # 保存数据快照
aidev e2e data snapshot restore pre_test # 恢复数据快照

# 测试执行
aidev e2e test run --feature order/     # 运行订单域E2E
aidev e2e test run --tag @P0            # 只运行P0级别
aidev e2e test run --ui                 # 包含UI测试（Electron）

# 调试
aidev e2e service logs order-service --tail 100
aidev e2e service restart order-service
aidev e2e service exec order-service "curl localhost:8080/debug/vars"
```

#### 4.16.5 Electron UI测试

Electron作为E2E测试的UI载体，将前端应用嵌入桌面窗口，Playwright在Electron窗口内执行BDD的前端步骤。

**优势**：
- 完全模拟真实桌面端用户操作（不是headless浏览器）
- 可以截图/录屏作为测试证据
- 可以测试浏览器无法覆盖的桌面端特性（文件上传、系统通知等）
- AI Agent可以通过截图理解UI状态，做视觉断言

**配置**:

```yaml
# .aidev/e2e.yaml
electron:
  app_entry: "frontend/dist/index.html"
  window_size: [1920, 1080]
  screenshot_on_failure: true
  video_recording: true
  video_output: ".aidev/e2e-videos/"
```

---

### 4.17 存量项目逆向工具

#### 4.17.1 问题定义

团队不可能只做全新项目。已有的存量Go项目需要一条路径逐步迁入AI-Native开发模式。核心挑战是：存量项目有代码但没有Feature文件，有API但没有正式的契约文件，有隐含的领域模型但没有DDD设计文件。

#### 4.17.2 逆向流程

```
存量代码 → 逆向分析 → 生成Feature草稿 + DDD设计草稿 + 契约草稿
                              ↓
                      人工审核修正
                              ↓
                      进入标准AI-Native流程
```

#### 4.17.3 逆向分析能力

**代码结构分析**:

```bash
aidev reverse scan ./existing-project/
```

AI扫描Go项目，自动识别：
- 目录结构和分层模式（是否已有DDD分层/分层方式是什么）
- 已有的数据模型（struct定义 → 实体/值对象候选）
- API端点（HTTP handler/gRPC service → API契约候选）
- 数据库操作（SQL/ORM → 资源库和聚合边界候选）
- 服务间调用（HTTP client/gRPC client → 上下文映射候选）
- 已有的测试（unit test/integration test → Feature场景候选）

**输出**:

```
.aidev/reverse/
├── scan_report.md                  # 人类可读的分析报告
├── feature_drafts/                 # 逆向生成的Feature草稿
│   ├── order/
│   │   ├── place_order.feature     # @status:reverse_draft
│   │   └── cancel_order.feature
│   └── inventory/
├── design_drafts/                  # 逆向生成的DDD设计草稿
│   ├── strategic_design.yaml
│   └── contexts/
│       └── order-context/
│           └── tactical_design.yaml
├── contract_drafts/                # 逆向生成的API契约草稿
│   ├── proto/
│   └── openapi/
└── migration_plan.md               # 迁移计划建议
```

#### 4.17.4 Feature逆向生成

AI从已有代码中提取业务行为，转化为BDD Feature文件。

**提取策略**:

| 代码来源 | 提取逻辑 | Feature对应 |
|----------|----------|-------------|
| HTTP handler/路由定义 | 每个端点 → 一个或多个Scenario | 主流程场景 |
| 错误处理分支 | 每个error return → 一个异常Scenario | 异常场景 |
| 已有测试用例 | 每个test case → 一个Scenario | 已验证的行为 |
| 业务校验逻辑 | if/validate → Given前置条件 | 边界条件 |
| 数据库事务 | 一个事务 → 一个Then断言群 | 数据一致性 |

**逆向Feature标记**:

```gherkin
@status:reverse_draft @confidence:high @source:handler/order_handler.go:45
Feature: 买家下单

  @source:TestPlaceOrder_Success
  Scenario: 正常下单
    Given 买家已选择商品并确认收货地址
    When 买家提交订单
    Then 订单被成功创建
    # REVIEW_NOTE: 从TestPlaceOrder_Success逆向生成，置信度高

  @source:order_handler.go:78-85 @confidence:medium
  Scenario: 库存不足时下单
    Given 商品库存不足
    When 买家提交订单
    Then 下单失败并提示库存不足
    # REVIEW_NOTE: 从error处理分支推断，需人工确认业务规则
```

`@confidence`标签指示逆向结果的可信度，帮助人类审核时优先关注低置信度的Feature。

#### 4.17.5 渐进式迁移策略

存量项目不需要一次性全部逆向，支持渐进式迁移：

**阶段一：BDD外壳**
- 逆向生成Feature文件，为已有代码包上BDD测试外壳
- 已有代码不改动，只新增godog step definitions调用已有逻辑
- 目标：建立Feature → Code的映射关系，所有场景全绿

**阶段二：契约补齐**
- 逆向生成API契约文件，为已有接口补上正式契约
- 新增契约测试，验证已有接口符合契约
- 目标：建立服务间的契约保障

**阶段三：逐域重构**
- 选择一个限界上下文，按AI-Native模式重写
- 已有Feature保障重构不破坏行为
- 其他上下文通过契约测试隔离影响
- 目标：逐步将存量代码转为feature → code单向派生模式

```bash
# 渐进式迁移命令
aidev reverse scan ./existing-project/                 # 扫描分析
aidev reverse generate features ./existing-project/    # 生成Feature草稿
aidev reverse generate design ./existing-project/      # 生成DDD设计草稿
aidev reverse generate contracts ./existing-project/   # 生成契约草稿
aidev reverse wrap ./existing-project/ order-context    # 为指定上下文包BDD外壳
aidev reverse migrate ./existing-project/ order-context # 启动指定上下文的AI-Native重写
```

---

## 五、数据流总览

```
features/*.feature          ──→  design/strategic_design.yaml
(@status:approved)                      │
                                        ↓
                              design/contexts/*/tactical_design.yaml
                                        │
                              ┌─────────┼─────────┐
                              ↓         ↓         ↓
                          api/proto/  api/openapi/  api/events/
                              │         │         │
                              ↓         ↓         ↓
                        services/*/internal/    frontend/src/
                              │                     │
                              ↓                     ↓
                    tests/bdd/ (godog)    tests/bdd/ (cucumber.js)
                    tests/contract/       tests/bdd/ (playwright)
                              │                     │
                              └──────────┬──────────┘
                                         ↓
                                    E2E测试环境
                                   (docker-compose)
                                         │
                                         ↓
                                   全量验证通过
                                         │
                                         ↓
                                    可部署代码
```

---

## 六、文件结构总览

```
project-root/
├── .aidev/                              # 平台配置与状态
│   ├── config.yaml                      # 平台全局配置（模型、通信、对抗策略）
│   ├── coding_standards.yaml            # 编码规范
│   ├── hooks.yaml                       # Git Hooks配置
│   ├── e2e.yaml                         # E2E测试配置（Ansible/Electron）
│   ├── context/                         # AI Agent上下文状态（4.12）
│   │   ├── task-order-service-coding.context.yaml
│   │   ├── task-inventory-service-coding.context.yaml
│   │   └── coordinator.yaml             # 多Agent协调状态
│   ├── tasks/                           # 异步长时任务定义与报告（4.14）
│   │   ├── task-order-service-impl.yaml
│   │   └── reports/
│   │       └── task-order-service-impl/
│   │           ├── round-001.yaml
│   │           └── round-007.yaml
│   ├── adversarial/                     # 多模型对抗记录（4.13）
│   │   └── ddd-strategic-2026-03-29.yaml
│   ├── sprints/                         # 敏捷迭代管理（4.11）
│   │   └── current.yaml
│   └── reverse/                         # 存量项目逆向产出（4.17）
│       ├── scan_report.md
│       ├── feature_drafts/
│       ├── design_drafts/
│       ├── contract_drafts/
│       └── migration_plan.md
│
├── features/                            # Feature文件（Single Source of Truth）
│   ├── order/
│   │   ├── place_order.feature
│   │   ├── place_order.review.yaml
│   │   ├── cancel_order.feature
│   │   └── cancel_order.review.yaml
│   ├── inventory/
│   ├── payment/
│   ├── user/
│   └── _constraints/
│       ├── performance.feature
│       ├── security.feature
│       └── architecture.feature
│
├── estimates/                           # 需求规模评估（4.11）
│   └── sprint_2026_q2_s1.yaml
│
├── design/                              # DDD设计文件
│   ├── strategic_design.yaml
│   ├── strategic_design.md
│   ├── proposals/                       # 多模型对抗方案（4.13）
│   │   ├── claude_strategic.yaml
│   │   ├── gpt4o_strategic.yaml
│   │   └── gemini_strategic.yaml
│   └── contexts/
│       ├── order-context/
│       │   ├── tactical_design.yaml
│       │   └── tactical_design.md
│       ├── inventory-context/
│       └── payment-context/
│
├── contracts/                           # 契约测试文件
│   ├── order__inventory.contract.json
│   └── frontend__order.contract.json
│
├── seeds/                               # 测试数据Seed
│   ├── order/
│   │   └── place_order.seed.yaml
│   └── inventory/
│
├── ansible/                             # E2E环境编排（4.16）
│   ├── playbooks/
│   │   └── e2e_env.yml
│   ├── roles/
│   │   ├── common/
│   │   ├── database/
│   │   ├── messaging/
│   │   ├── services/
│   │   └── seed_data/
│   └── inventory/
│       └── e2e_hosts.yml
│
├── services/                            # 后端服务（Go）
│   ├── order-service/
│   │   ├── cmd/server/main.go
│   │   ├── internal/
│   │   │   ├── domain/
│   │   │   ├── application/
│   │   │   ├── infrastructure/
│   │   │   └── interfaces/
│   │   ├── api/
│   │   │   ├── proto/
│   │   │   └── openapi/
│   │   └── tests/
│   │       ├── bdd/
│   │       ├── contract/
│   │       └── e2e/
│   ├── inventory-service/
│   └── payment-service/
│
├── frontend/                            # 前端（React + TypeScript）
│   ├── src/
│   └── tests/
│       └── bdd/
│           └── steps/
│
├── docker-compose.e2e.yaml              # E2E测试环境编排（基础版）
├── .golangci.yml                        # Lint配置
└── aidev                                # CLI工具入口
```

---

## 七、MVP范围建议

完整平台涉及18个模块，建议分4期交付。

### 第一期（单服务核心闭环）

聚焦**单个服务**的"Feature → DDD设计 → 编码 → BDD验证"闭环 + 上下文管理 + 异步运行。

包含模块：
- 4.1 Feature编写规范 + AI辅助生成
- 4.4 DDD设计推导（战略+战术）
- 4.6 BDD驱动编码（godog）
- 4.10 代码质量保障（lint + 基础hooks）
- 4.12 上下文管理（状态持久化，Agent可恢复）
- 4.14 Ralph-Loop异步任务（单服务内的BDD驱动循环）
- aidev CLI基础命令（test bdd, lint, design, task, agent）

不含：需求评审、契约测试、前端测试、E2E环境、多模型对抗、通信集成

### 第二期（多服务协作 + AI增强）

聚焦**多个服务**间的协作开发，引入多模型对抗和通信集成。

新增模块：
- 4.5 API契约定义（gRPC + OpenAPI + 事件）
- 4.7 服务间契约测试
- 4.9 E2E测试环境（Docker Compose基础版）
- 4.13 多模型对抗（Generator-Reviewer模式先行）
- 4.15 通信软件集成（飞书通知 + 基础交互卡片）
- 4.11 敏捷管理（规模评估 + 迭代规划）

### 第三期（全链路 + 高级E2E）

聚焦**前后端全链路**和企业级E2E能力。

新增模块：
- 4.2 需求评审（XMind + 在线评审记录）
- 4.3 技术约束Feature
- 4.8 前端用例测试（Cucumber.js + Playwright）
- 4.16 Ansible + CLI-Anything + Electron E2E测试
- 4.13 多模型对抗（补充Red-Blue和Independent-BestOf模式）
- 单向派生检查完善

### 第四期（存量迁移 + 生态完善）

聚焦**存量项目迁入**和整体生态打磨。

新增模块：
- 4.17 存量项目逆向工具（扫描 + Feature逆向 + 渐进式迁移）
- 全部模块的深度打磨和自动化串联
- AI Agent的自主决策能力提升（减少人类干预频率）

---

## 八、关键风险与缓解

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| AI推导的DDD设计质量不稳定 | 错误的限界上下文划分导致后续全部返工 | 战略设计必须人工审核；多模型对抗出多方案供人择优 |
| Feature语言规范推行困难 | 团队成员写出不合规的Feature | AI自动检测并重构不合规写法；提供示例库 |
| 契约测试维护成本高 | Consumer/Provider契约不同步 | 契约文件纳入CI，破坏性变更自动阻断 |
| E2E环境不稳定 | 环境问题导致测试失败，误判为代码bug | Ansible编排保证环境一致性；健康检查前置；失败自动区分环境问题和代码问题 |
| AI生成代码偏离编码规范 | 代码质量不达标 | lint + AI Code Review + 多模型Red-Blue对抗三重保障 |
| Ralph-Loop陷入死循环 | AI反复修复同一个场景无法收敛 | 单场景最大尝试次数限制；卡死自动降级为多模型对抗；超限自动通知人类 |
| 多模型对抗成本高 | API调用费用和时间成倍增长 | 仅在高判断力环节（DDD设计、Code Review）启用对抗；编码环节默认单模型 |
| 上下文状态文件损坏 | Agent丢失工作进度 | 状态文件每轮写入前备份；支持从任意历史轮次恢复 |
| 通信集成的信息过载 | 团队被大量AI通知淹没 | 分级通知策略（仅卡死和里程碑推送）；支持按域/按角色过滤 |
| 存量项目逆向质量低 | 生成的Feature不能反映真实业务行为 | 置信度标签引导人工审核优先级；渐进式迁移降低风险 |
| Electron E2E测试脆弱 | UI变动导致大量测试失败 | BDD场景用业务语义（非CSS选择器）定位元素；AI辅助修复失败的step |
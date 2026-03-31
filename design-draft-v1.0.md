# AI-Native 开发平台 — 总设分层架构图

> 基于 PRD v1.0 生成 | 2026-03-30
>
> 核心模式：**总→分→合** 菱形架构 — 顶层收敛需求与设计，中间按领域层层拆分实现，底层归并验证与质量保障。

---

## 1. 全局菱形架构（总→分→合）

展示从总体需求到领域拆分、再到归并验证的完整生命周期。

```mermaid
graph TB
    subgraph convergence_top["收敛：总体需求与总体设计"]
        REQ["总体需求<br/>全量Feature文件 + 技术约束"]
        REVIEW["需求评审<br/>XMind全景 + 评审记录"]
        DESIGN["总体设计<br/>DDD战略设计：域划分·上下文映射"]
        REQ --> REVIEW --> DESIGN
    end

    DESIGN ==>|"按域拆分<br/>≤7个大领域"| SPLIT

    subgraph SPLIT["发散：大领域拆分"]
        direction LR
        D1["大领域①<br/>如：交易域"]
        D2["大领域②<br/>如：用户域"]
        D3["大领域③<br/>如：履约域"]
        DN["... ≤7个"]
    end

    D1 ==> SUB1
    D2 ==> SUB2
    D3 ==> SUB3

    subgraph SUB1["交易域 → 子领域拆分 ≤7"]
        direction LR
        S1A["订单子域"]
        S1B["支付子域"]
        S1C["结算子域"]
    end

    subgraph SUB2["用户域 → 子领域拆分 ≤7"]
        direction LR
        S2A["认证子域"]
        S2B["会员子域"]
    end

    subgraph SUB3["履约域 → 子领域拆分 ≤7"]
        direction LR
        S3A["库存子域"]
        S3B["物流子域"]
    end

    SUB1 ==>|"各子域独立"| IMPL["实现：领域设计→契约→编码→单域BDD"]
    SUB2 ==> IMPL
    SUB3 ==> IMPL

    IMPL ==>|"归并"| MERGE

    subgraph MERGE["收敛：归并验证与质量保障"]
        CT["契约测试<br/>Consumer/Provider跨域验证"]
        E2E["E2E全链路测试<br/>Docker Compose全环境"]
        QA["质量门禁<br/>Lint + AI Review + 派生检查"]
        CT --> E2E --> QA
    end

    QA ==> DEPLOY["可部署代码"]

    style convergence_top fill:#e7f5ff,stroke:#1971c2,stroke-width:2px
    style SPLIT fill:#e5dbff,stroke:#5f3dc4,stroke-width:2px
    style SUB1 fill:#f3d9fa,stroke:#862e9c,stroke-width:1px
    style SUB2 fill:#f3d9fa,stroke:#862e9c,stroke-width:1px
    style SUB3 fill:#f3d9fa,stroke:#862e9c,stroke-width:1px
    style IMPL fill:#d3f9d8,stroke:#2f9e44,stroke-width:2px
    style MERGE fill:#ffe3e3,stroke:#c92a2a,stroke-width:2px
    style DEPLOY fill:#fff4e6,stroke:#e67700,stroke-width:3px
```

---

## 2. 数据流与产物分层架构（含领域拆分）

展示每一层产物的派生关系：总体层产出驱动领域拆分，拆分后各子域独立流水线，最终归并验证。

```mermaid
graph TB
    subgraph L1["总体需求层"]
        FEAT_ALL["features/**/*.feature<br/>全量业务Feature"]
        CONS["features/_constraints/<br/>性能·安全·架构约束"]
        REV_ALL["*.review.yaml<br/>评审记录"]
    end

    subgraph L2["总体设计层"]
        STRATEGIC["design/strategic_design.yaml<br/>战略设计：≤7大领域划分<br/>限界上下文·上下文映射"]
        DOMAIN_MAP["design/domain_map.yaml<br/>大领域→子领域拆分清单"]
    end

    L1 ==>|"approved"| L2
    FEAT_ALL ==> STRATEGIC
    CONS -.-> STRATEGIC
    STRATEGIC ==> DOMAIN_MAP

    DOMAIN_MAP ==>|"按子领域分发"| L3A
    DOMAIN_MAP ==>|"按子领域分发"| L3B
    DOMAIN_MAP ==>|"按子领域分发"| L3C

    subgraph L3A["子领域：订单"]
        direction TB
        F_A["features/order/*.feature<br/>本域Feature子集"]
        TD_A["design/contexts/order-context/<br/>tactical_design.yaml"]
        C_A["api/proto/order_service.proto<br/>api/openapi/order_api.yaml<br/>api/events/order_*.yaml"]
        I_A["services/order-service/<br/>domain→app→infra→interfaces"]
        B_A["tests/bdd/ 单域BDD验证"]
        F_A --> TD_A --> C_A --> I_A --> B_A
    end

    subgraph L3B["子领域：支付"]
        direction TB
        F_B["features/payment/*.feature"]
        TD_B["design/contexts/payment-context/<br/>tactical_design.yaml"]
        C_B["api/proto/payment_service.proto<br/>api/events/payment_*.yaml"]
        I_B["services/payment-service/<br/>domain→app→infra→interfaces"]
        B_B["tests/bdd/ 单域BDD验证"]
        F_B --> TD_B --> C_B --> I_B --> B_B
    end

    subgraph L3C["子领域：库存"]
        direction TB
        F_C["features/inventory/*.feature"]
        TD_C["design/contexts/inventory-context/<br/>tactical_design.yaml"]
        C_C["api/proto/inventory_service.proto"]
        I_C["services/inventory-service/<br/>domain→app→infra→interfaces"]
        B_C["tests/bdd/ 单域BDD验证"]
        F_C --> TD_C --> C_C --> I_C --> B_C
    end

    subgraph L4["归并验证层"]
        CT["contracts/**<br/>跨域契约测试"]
        FET["frontend/tests/bdd/<br/>前端用例测试"]
        E2E["docker-compose.e2e.yaml<br/>E2E全链路测试"]
        SEED["seeds/**<br/>测试数据Seed"]
    end

    B_A ==> CT
    B_B ==> CT
    B_C ==> CT
    C_A -.-> CT
    C_B -.-> CT
    C_C -.-> CT
    CT --> E2E
    FET --> E2E
    SEED --> E2E

    subgraph L5["质量保障层"]
        LINT["golangci-lint<br/>静态分析 + depguard"]
        REVIEW_AI["AI Code Review Agent<br/>编码规范·DDD分层·安全·业务一致性"]
        HOOK["Git Hooks 门禁<br/>lint + BDD + 契约 + 派生检查"]
        STD[".aidev/coding_standards.yaml"]
    end

    E2E ==> L5
    STD -.-> REVIEW_AI
    LINT --> HOOK
    REVIEW_AI --> HOOK
    HOOK ==> DEPLOY["可部署代码"]

    style L1 fill:#fff4e6,stroke:#e67700,stroke-width:2px
    style L2 fill:#e5dbff,stroke:#5f3dc4,stroke-width:2px
    style L3A fill:#d3f9d8,stroke:#2f9e44,stroke-width:1px
    style L3B fill:#d3f9d8,stroke:#2f9e44,stroke-width:1px
    style L3C fill:#d3f9d8,stroke:#2f9e44,stroke-width:1px
    style L4 fill:#ffe3e3,stroke:#c92a2a,stroke-width:2px
    style L5 fill:#f8f9fa,stroke:#868e96,stroke-width:2px
    style DEPLOY fill:#fff4e6,stroke:#e67700,stroke-width:3px
```

---

## 3. 单子域完整流水线（以订单子域为例）

每个子域内部拥有完整且独立的 **领域设计→契约→编码→验证** 流水线。

```mermaid
graph TB
    subgraph req["① 本域需求"]
        F["features/order/*.feature<br/>place_order · cancel_order · order_query"]
        FR["*.review.yaml 评审记录"]
    end

    subgraph design["② 本域设计"]
        TD["tactical_design.yaml<br/>Order聚合·OrderItem实体<br/>Money·ShippingAddress值对象<br/>OrderCreated·OrderCancelled事件"]
    end

    subgraph contract["③ 本域契约"]
        PROTO["order_service.proto<br/>gRPC: PlaceOrder · CancelOrder · GetOrder"]
        OAS["order_api.yaml<br/>OpenAPI: POST /api/v1/orders"]
        EVENT["order_created.yaml<br/>领域事件: OrderCreated · OrderCancelled"]
    end

    subgraph impl["④ 本域实现 — DDD四层"]
        subgraph dom["Domain层「零外部依赖」"]
            AGG["Order聚合根 + OrderItem"]
            VO["Money · ShippingAddress · OrderStatus"]
            EVT_D["OrderCreated · OrderCancelled"]
            REPO_I["OrderRepository接口"]
            SVC_I["OrderPlacementService"]
            ACL_I["InventoryChecker防腐层接口"]
        end
        subgraph app["Application层"]
            PO["place_order.go"]
            CO["cancel_order.go"]
        end
        subgraph infra["Infrastructure层"]
            PG["order_repo_pg.go<br/>PostgreSQL"]
            EP["event_publisher.go<br/>Kafka"]
            IC["inventory_client.go<br/>gRPC客户端"]
        end
        subgraph iface["Interfaces层"]
            HH["http/order_handler.go"]
            GH["grpc/order_handler.go"]
        end
    end

    subgraph verify["⑤ 本域验证"]
        BDD["godog BDD测试<br/>逐Scenario验证"]
    end

    F --> TD
    TD --> PROTO
    TD --> OAS
    TD --> EVENT
    PROTO --> GH
    OAS --> HH
    TD --> AGG
    AGG --> VO
    AGG --> EVT_D
    PO --> SVC_I
    PO --> REPO_I
    PO --> ACL_I
    REPO_I -.->|"实现"| PG
    ACL_I -.->|"实现"| IC
    EVT_D -.->|"发布"| EP
    HH --> PO
    GH --> PO
    HH --> CO
    GH --> CO
    impl --> BDD
    F -.->|"同一Feature驱动"| BDD

    BDD ==>|"通过后归并至<br/>跨域契约测试 + E2E"| MERGE["归并验证层"]

    style req fill:#fff4e6,stroke:#e67700,stroke-width:2px
    style design fill:#e5dbff,stroke:#5f3dc4,stroke-width:2px
    style contract fill:#c5f6fa,stroke:#0c8599,stroke-width:2px
    style dom fill:#d3f9d8,stroke:#2f9e44,stroke-width:3px
    style app fill:#ffe8cc,stroke:#d9480f,stroke-width:1px
    style infra fill:#f8f9fa,stroke:#868e96,stroke-width:1px
    style iface fill:#c5f6fa,stroke:#0c8599,stroke-width:1px
    style verify fill:#ffe3e3,stroke:#c92a2a,stroke-width:2px
    style MERGE fill:#ffe3e3,stroke:#c92a2a,stroke-width:3px
```

---

## 架构要点总结

### 总→分→合 三段式

| 阶段 | 层次 | 粒度 | 职责 |
|------|------|------|------|
| **总（收敛）** | 总体需求层 | 全产品 | 全量 Feature 编写·评审·技术约束，产出 approved Feature 集 |
| **总（收敛）** | 总体设计层 | 全产品 | DDD 战略设计，划分 ≤7 大领域，定义上下文映射关系 |
| **分（发散）** | 大领域拆分 | ≤7 大领域 | 每个大领域再拆分 ≤7 子领域（限界上下文） |
| **分（发散）** | 子域设计层 | 子领域 | 各子域独立战术设计：聚合·实体·值对象·领域事件 |
| **分（发散）** | 子域契约层 | 子领域 | 各子域独立 API 契约：gRPC / OpenAPI / 事件契约 |
| **分（发散）** | 子域实现层 | 子领域 | 各子域独立编码：DDD 四层架构，BDD 逐场景实现 |
| **分（发散）** | 子域验证层 | 子领域 | 各子域独立 BDD 测试，验证本域业务逻辑 |
| **合（收敛）** | 归并验证层 | 跨域 | 契约测试（跨域接口）· 前端用例测试 · E2E 全链路测试 |
| **合（收敛）** | 质量保障层 | 全产品 | Lint · AI Code Review · Git Hooks · 单向派生检查 |

### 拆分约束

```
总体需求 ──→ 总体设计（战略）
                │
                ├── 大领域① ──→ 子域A / 子域B / ... (≤7)
                ├── 大领域② ──→ 子域C / 子域D / ... (≤7)
                ├── ...
                └── 大领域N (≤7)
                         │
                         ↓ 每个子域独立拥有：
                    ┌─ 战术设计（tactical_design.yaml）
                    ├─ API契约（proto / openapi / event）
                    ├─ 服务实现（DDD四层）
                    └─ BDD验证（godog单域测试）
                         │
                         ↓ 归并
                    跨域契约测试 → E2E → 质量门禁 → 可部署
```

### 关键设计原则

- **7±2 法则**：每层拆分不超过 7 个，确保人可认知和管控
- **独立流水线**：每个子域拥有完整的 设计→契约→实现→验证 闭环
- **Feature 单向派生**：总体 Feature 是唯一需求源，拆分后的子域 Feature 是其子集
- **归并验证**：子域通过后才进入跨域验证，契约测试保证接口一致性
- **门禁逐级**：子域 BDD → 跨域契约 → E2E 全链路 → 质量门禁，逐级递进

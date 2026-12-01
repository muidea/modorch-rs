# 组合多个业务库（Business Library Composition）

> Applies to: modorch 0.0.4 开发树，按框架指纹匹配
> Capability status: Verified（基于 modorch 0.0.4 现有公共 API；任何未来提议接口均显式标为 Proposed / Pseudocode）
> Last validated: 2026-11-30；Linux x86_64 / Rust 1.94（见[本轮验收追踪](../validation/2026-11-30/release-0.0.3-ready/README.md)）

## Goal

在同一个由宿主进程拥有的 `modorch::Application` 中，安全组合多个独立业务库（例如多个领域服务或协议库），确保组件注册、依赖身份、ID/Topic 命名空间、共享资源所有权、执行与消息预算、入口激活以及故障/关停边界清晰可控且无隐式接管。

## Prerequisites

- Rust >= 1.85（本轮验证使用 Rust 1.94 / MSRV 1.85 check）与 Cargo，工作在独立宿主应用仓库。
- 宿主显式引入同一精确版本的 `modorch` Facade（含同一 Git revision / 源码指纹，避免多库解析出不同 `modorch` 包）。
- 各业务库各自通过无副作用的 `InitiatorFactory` / `ModuleFactory` 暴露组件，在独立 contract crate（或约定模块）中维护 Topic 与 DTO，不反向依赖宿主或其他业务库未声明的内部实现。
- 阅读前置：[独立应用接入](../integration-guide.md)、[装配和运行应用](application.md)。

## When to use / When not to use

- **适用**：单进程后端需要装配两个或以上独立业务库的组件，共用宿主 Tokio Runtime、配置入口、进程信号处理与观测策略；需要按实例统一启停顺序、依赖拓扑、资源租约或共享预算治理。
- **不适用**：跨进程分布式通信、持久化消息队列、或允许业务库各自私建 Runtime / 注册进程信号 / 调用 `process::exit` 的场景；对于强隔离多租户边界，应在宿主同一 Runtime 下建立多个独立的 `Application` 实例而非混在同一应用内部（见 [LIFE-001](../../contracts/lifecycle-contract.md)）。

## Relevant contracts

- [COMP-001 / COMP-002](../../contracts/component-contract.md)：两类角色边界及“注册、启用、实例化分离”。
- [DEP-001..004](../../contracts/dependency-contract.md)：组件身份（`ComponentKind` + `id`）、跨角色依赖约束、`RequireSelected` / `IncludeRequired` 与无环校验。
- [LIFE-001..006 / LIFE-INGRESS-001..003](../../contracts/lifecycle-contract.md)：宿主唯一所有权、启动失败补偿、关停超时与 `StopIncomplete` 重试、重建代际屏障、统一 `activate_ingress` 屏障与激活失败补偿。
- [RES-001..003](../../contracts/resource-contract.md)：`ServiceRegistry` 类型键隔离、`ServiceLease` 释放顺序、`Borrowed` 宿主资源所有权。
- [MESSAGING-CONTRACT](../../contracts/messaging-contract.md) 与 [SCHEDULER-CONTRACT](../../contracts/scheduler-contract.md)：`EventHub` 入队语义、`ExternalEventHub` 边界、受管任务池与 owner 配额。

## Steps

### 1. Bundle 纯注册约定（现有 API 与提议扩展）

在 `modorch 0.0.4` 中，**框架尚未提供内置统一 `ComponentBundle` trait**；当前合规做法是每个业务库提供一个**纯注册函数**，接收 `&mut ApplicationBuilder` 与显式配置对象，只调用 `register_initiator` / `register_module`（可返回其默认的 `ComponentSelection` 建议清单供宿主合并）：

- **禁止副作用**：业务库注册函数与 `Factory::descriptor` / `Factory::validate_config` 必须纯内存无业务副作用；连接池、端口 `bind` 放入 `Lifecycle::setup`，外部流量接入放入 `activate_ingress`。
- **宿主边界**：业务库不得自建 Tokio Runtime、不得注册 `ctrl_c`/信号处理器、不得读取环境变量、不得安装全局 `tracing` subscriber，也不得调用 `std::process::exit`。

```text
Pseudocode / Non-compilable / Proposed：未来可能统一的显式 Bundle 注册接口（0.0.4 中不存在该 trait）

pub trait ComponentBundle {
    fn register(&self, builder: &mut modorch::ApplicationBuilder) -> modorch::FrameworkResult<()>;
    fn default_selection(&self) -> modorch::ComponentSelection;
}
```

### 2. 宿主唯一所有权与依赖身份一致

- 宿主应在联合工程中用 `cargo metadata --format-version=1 --locked` 核对所有业务库只解析到**唯一** `modorch` Package ID 与源修订（`rev` / 指纹），防止因跨库版本漂移产生双份 `ComponentDescriptor` 或隐藏不兼容。
- 宿主聚合各库注册后，显式构造 `ComponentSelection`（可按需设置 `DependencyResolution::IncludeRequired` 自动补齐强依赖）；未选中的工厂不会创建实例，重复注册相同 `(ComponentKind, id)` 在注册阶段即被拒绝（[DEP-003](../../contracts/dependency-contract.md)）。
- 如宿主通过 `ApplicationBuilder::build` 将外部资源注入多个组件，使用 `publish_borrowed` 声明宿主所有权，保证撤销应用内可用性后仍由宿主负责最终释放（[RES-003](../../contracts/resource-contract.md)）。

### 3. 跨业务库 ID、Topic 与 ServiceRegistry 隔离

在同一 `Application` 内组合多个业务库时，框架提供应用级 `EventHub` / `ServiceRegistry` / `TaskScheduler`，按组件名称与 Rust `TypeId` 做键隔离：

- **组件 ID 前缀**：为每个业务库的 `ComponentRef::initiator(...)` / `ComponentRef::module(...)` 采用显式命名空间前缀（如 `mqtt.broker`、`fedengine.query`），避免 `(ComponentKind, id)` 冲突（[DEP-003](../../contracts/dependency-contract.md)）。
- **Topic 与 DTO 约定**：以独立 contract crate 或版本化常量定义 Topic（例如 `"<domain>/<event>/v1"`），明确标注发布者与订阅者；“同处一个 `EventHub`”不等于业务库之间自动转发或隐式桥接，任何跨库消息联动必须由显式声明的桥接组件完成并经过订阅与 DTO 契约约束。
- **ServiceRegistry 窄接口**：仅让拥有共享资源的 `Initiator` 发布窄接口，消费方 `Module` 在 `descriptor.requires` / `optional` 中显式声明依赖后再 `acquire`；`ServiceLease` 必须在真正完成异步或阻塞任务之后释放（[RES-001 / RES-002](../../contracts/resource-contract.md)）。

### 4. 配置混合负载执行资源与消息预算

不同业务库共享同一宿主进程时，宿主必须根据混合负载特征显式配置 `ApplicationBuilder::execution_resources(...)`、`task_limits(...)` 与 `message_limits(...)`：

- 为 CPU 密集型业务库（使用 `TaskScheduler::spawn_cpu` / `spawn_cpu_wait`）和同步阻塞/存储业务库（使用 `spawn_blocking_io` / `spawn_blocking_io_wait`）分配合理的 `cpu_threads`、`cpu_capacity`、`blocking_io_threads`、`blocking_io_capacity` 与 `max_tasks_per_owner`，防止单一业务库耗尽其他组件的任务额度。
- 为不同处理域显式选择 `HandlerRegistration`（`Serial`、`Partitioned`、`Concurrent`、`Dynamic`）与队列容量；若启用消息字节预算，发方须为 `MessageOptions::payload_bytes` 提供可信大小估计。

### 5. 局部入口激活与故障 / 关停协同

- **预绑定与统一激活屏障**：各库中带网络/外部入口的组件应在 `Lifecycle::setup` 仅完成地址校验与 `TcpSocket::bind` 等受控预准备，**严禁在 `ready` 之前开始 `listen`/对外接单**；框架在全体选中组件 `ready` 通过后才统一按顺序调用 `activate_ingress`，全数成功后应用才进入 `Ready`（[LIFE-INGRESS-001](../../contracts/lifecycle-contract.md)）。
- **激活失败补偿**：若某个业务库入口 `activate_ingress` 返回错误或 panic，框架停止此前已激活入口的任务、排空处理并执行 `teardown`，保留原始错误原因与可重试句柄（[LIFE-INGRESS-002](../../contracts/lifecycle-contract.md)）。
- **重建与停机边界**：在 `FailurePolicy::Restart` 下，受影响依赖闭包在重建激活失败时会执行排空补偿并消耗累计重建预算（不因短暂恢复而清零）；应用级 `EventHub` / `ExternalEventHub` 句柄保持有效，而旧代际的 `TaskScheduler` 与服务句柄全部失效（[LIFE-005 / LIFE-INGRESS-003](../../contracts/lifecycle-contract.md)）。宿主关停收到 `StopIncomplete` 时，必须保留同一个 `ApplicationHandle` 与 Tokio Runtime 重试 `shutdown_checked`，仅调用 `force_shutdown` 不算正常回收（[LIFE-003 / LIFE-004](../../contracts/lifecycle-contract.md)）。

## Complete runnable example

当前 0.0.4 仓库尚未内嵌跨外置业务库的双库真实 fixture（外部双库联调在宿主应用工程中验证）；本仓库内可直接运行的组合基线包括：

1. 多模块注册、依赖顺序与请求/响应组合：[examples/multi-module/src/main.rs](../../examples/multi-module/src/main.rs)
2. 入口预绑定、`activate_ingress` 与优雅退出示例：[examples/graceful-http/src/main.rs](../../examples/graceful-http/src/main.rs)
3. 独立外部消费者配置、执行资源/owner 配额与观测采集示例：[tests/fixtures/external-app/src/main.rs](../../tests/fixtures/external-app/src/main.rs)（配置：[Cargo.toml](../../tests/fixtures/external-app/Cargo.toml)）

## Expected observable behavior

- `examples/multi-module` 构建并完成有序启动、消息路由与优雅退出（退出码 0）。
- `examples/graceful-http -- --once` 在所有组件 `ready` 并完成 `activate_ingress` 后监听本地回环端口，成功完成一次自测 HTTP 请求并清理关闭。
- `external-app` 验证受控 CPU/Blocking I/O 任务完成计数与空闲后 `owner_resources` 清理归零，并通过 `shutdown_checked` 正常退出。

## Failure cases and limitations

- 重复 `(ComponentKind, id)`、缺失强依赖或跨层循环依赖会在 `ApplicationBuilder::build` 前拒绝，不延迟到运行期部分启动（[DEP-001..003](../../contracts/dependency-contract.md)）。
- 若某一业务库擅自在 `setup`/`ready` 内部直接对外部端口开始接流或脱离 `TaskScheduler` 使用裸 `tokio::spawn`，框架无法拦截或回收其孤儿任务与端口。
- 本文说明的多业务库组合规范基于 `modorch 0.0.4` 已有公共 API；统一 `ComponentBundle` trait 与框架内双业务库联调示例仍属于后续计划边界，未宣称已内置。

## Validation commands

```bash
cargo check -p multi-module -p graceful-http --locked
cargo run -p multi-module --locked
cargo run -p graceful-http --locked -- --once
cargo run --manifest-path tests/fixtures/external-app/Cargo.toml --locked
cargo test --workspace --all-features --locked
```

任一命令返回非零或断言失败即判定未通过；跨真实外部业务库（如 MQTT + FedEngine）联合验证须另行在宿主工程中使用 `cargo metadata` 检查唯一 `modorch` 包身份后执行端到端测试。

## Related API / Examples / Tests

- 源码入口：[modorch Facade](../../crates/modorch/src/lib.rs)、[独立应用接入](../integration-guide.md)
- 行为与契约测试：[应用生命周期测试](../../crates/modorch/tests/application.rs)、[入口激活与补偿测试](../../crates/modorch/tests/ingress.rs)、[监督与代际屏障测试](../../crates/modorch/tests/supervision.rs)
- 范围与兼容：[能力与限制](../reference/limitations.md)、[兼容性说明](../reference/compatibility.md)、[公共 API 导航](../public-api.md)

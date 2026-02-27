# Systemd Architecture & Concepts

## 1. Core Architecture (核心架构)

### Unit System & Resource Abstraction
Systemd 将系统资源抽象为 **Units**，并利用内核特性进行统一管理。

*   **Unit Types**:
    *   **.service**: 管理后台服务进程。
    *   **.socket**: 封装网络或 IPC Socket（Socket Activation 的基础）。
    *   **.target**: 逻辑分组（类似 Runlevel），用于组织启动目标。
    *   **.timer**: 基于时间的触发器，替代 cron。
*   **Cgroups Integration (控制组)**:
    *   每个 Service Unit 对应一个独立的 Cgroup 节点。
    *   **优势**: 无论进程如何 fork/double-fork，所有子孙进程都被锁定在同一 Cgroup 中。这解决了传统 PID 文件不可靠的问题，实现了精准的进程追踪、统一资源限制（CPU/Memory）和无残留的进程清理。

### Dependency Management
Systemd 实现了并行化启动，依赖关系与启动顺序是正交的。

*   **Dependency**: `Wants=` (弱依赖), `Requires=` (强依赖)。
*   **Ordering**: `After=`, `Before=` (仅控制顺序，不隐含依赖)。
*   **优势**: 结合 Socket Activation，打破了服务间的启动顺序强约束，最大化并行度。

---

## 2. Key Mechanisms (关键机制)

### Socket Activation
将 Socket 的生命周期与服务进程的生命周期解耦。

*   **工作原理**: Systemd (PID 1) 创建并监听 Socket (FD 3, 4...)，仅在有流量时启动服务进程（Lazy Loading），或将 Socket 传递给已启动的进程。
*   **核心价值**:
    1.  **按需启动**: 节省资源。
    2.  **依赖解耦**: 服务 A 连接服务 B 的 Socket 时无需等待 B 进程就绪。
    3.  **零停机重启 (Zero Downtime)**: 服务重启期间，Systemd 保持 Socket 打开，连接请求暂存在内核队列中，不会被拒绝 (`ECONNREFUSED`)。

### Stateful Process Management (FD Store)
Systemd 不仅管理进程，还管理进程的状态（文件描述符）。

*   **File Descriptor Store**:
    *   服务可以通过 `sd_pid_notify_with_fds()` 将打开的 FD（如已建立的连接、eBPF Map）“寄存”给 Systemd。
    *   重启后，新进程可以取回这些 FD。
*   **Systemd vs Alternatives (Why Systemd?)**:
    *   **资源所有权**: 传统工具（Supervisord, SysVinit）只管理进程，进程死则 Socket 亡。Systemd 作为 PID 1 拥有资源所有权，能跨进程生命周期维持资源。
    *   **Cgroup 追踪**: 彻底解决了僵尸进程和“双重 Fork”逃逸问题，使得“新旧进程并存”的热升级场景安全可靠。

---

## 3. Configuration & Operations (配置与实践)

### Service Configuration
*   **Type=notify**:
    *   服务启动就绪后显式发送 `sd_notify("READY=1")`。
    *   比 `Type=simple` 更健壮，确保依赖服务在真正就绪后才启动。
*   **FileDescriptorStoreMax**:
    *   启用 FD Store 功能，设置允许寄存的 FD 数量（默认较小，高并发需调大）。
*   **ExecStartPre**:
    *   主进程启动前的钩子，常用于环境检查或 Socket 预热。必须返回 0 否则启动失败。

### Knowledge Context
*   **Domain**: Linux System Programming / DevOps
*   **Related**: `systemd.unit(5)`, `systemd.service(5)`, `cgroups(7)`

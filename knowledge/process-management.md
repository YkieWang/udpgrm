# Process Management & Graceful Restart

## Process Wrapping & Decoy Pattern

### 问题
如何实现 Systemd 托管服务的零停机优雅重启（Zero-downtime Graceful Restart）？mmdecoy 的工作原理是什么？

### 问题类型
原理理解 / 架构设计

### 问题背景
在 Systemd 管理下，服务重启通常意味着停止旧进程并启动新进程，这会导致现有连接中断。为了实现无缝升级，需要一种机制让新旧进程并存，且让 Systemd 认为旧服务已停止从而启动新服务。

### 核心知识点

1.  **Decoy Process (诱饵进程模式)**:
    - **角色**: `mmdecoy` 充当母进程（Wrapper），负责启动实际业务子进程。
    - **信号代理**: 母进程拦截并转发所有信号给子进程。
    - **欺骗机制**: 当子进程决定进行“优雅关闭”（如收到 SIGURG 信号）时，母进程会立即以成功状态 (exit 0) 退出。
    - **结果**: Systemd 监控的是母进程，因此认为服务已停止（或准备好重启），从而立即启动新版本的服务实例。

2.  **Process Detachment (进程脱离)**:
    - **存活**: 旧的子进程在母进程退出后，通过 `setsid` 或类似机制脱离控制终端，继续在后台运行。
    - **连接保持**: 旧进程继续处理已有的连接（如长连接或未完成的 UDP 流），直到连接自然结束或超时。
    - **资源回收**: 旧进程最终自行退出，由 init 进程（PID 1）回收僵尸进程。

3.  **Systemd Socket Activation 集成**:
    - 利用 `LISTEN_PID` 环境变量，将监听的 Socket 文件描述符从 Systemd 传递给 `mmdecoy`，再由 `mmdecoy` 传递给子进程。
    - 确保新旧进程共享同一个监听端口，且在重启期间端口不关闭。

### 知识体系位置
Linux
    Process Management
        Daemonization (setsid, fork)
        Signal Handling (SIGURG)
    Systemd Integration
        Socket Activation
        Service Lifecycle

### 延伸学习
- Linux `setsid(2)` 系统调用
- Systemd `KillMode=process` vs `KillMode=control-group`
- Nginx/HAProxy 的平滑重启机制对比

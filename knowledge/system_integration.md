# System Integration Knowledge Base

## Systemd Socket Activation

### mmdecoy 的作用与原理

#### 问题
`tools/mmdecoy.c` 在项目中的作用是什么？它解决了什么问题？

#### 问题类型
架构设计 / 原理理解

#### 问题背景
在 Systemd Socket Activation 场景下，Systemd 会通过 `LISTEN_PID` 环境变量将 Socket 传递给服务进程。但是，如果服务进程（如 `udpgrm` 启动的应用）实际上是由一个中间父进程启动的子进程，那么 Systemd 设置的 `LISTEN_PID`（指向父进程）与实际使用 Socket 的子进程 PID 不一致，导致子进程无法识别和接管这些 Socket。

#### 核心知识点
1.  **PID 欺骗 (PID Spoofing)**：
    - `mmdecoy` 作为一个中间层包装器运行。
    - 它启动实际的业务子进程。
    - 在子进程执行 `execve` 之前，`mmdecoy` 修改环境变量 `LISTEN_PID`，将其值设为子进程的 PID。
    - 这样，应用程序启动后检查 `LISTEN_PID` 时，会发现它与自己的 PID 一致，从而成功调用 `sd_listen_fds` 接管 Socket。

2.  **信号转发 (Signal Forwarding)**：
    - `mmdecoy` 负责接收来自 Systemd 的信号（如 `SIGTERM`）。
    - 它将这些信号转发给子进程，确保业务进程能够优雅退出。

3.  **生命周期绑定**：
    - `mmdecoy` 监控子进程状态。当子进程退出时，`mmdecoy` 也会退出并返回相同的退出码，确保 Systemd 正确感知服务状态。

#### 延伸学习
- `sd_listen_fds(3)` man page
- Systemd Socket Activation Protocol
- Linux `execve` 和环境变量继承机制

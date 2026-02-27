# Linux & OS Concepts

## Process Management & Isolation

### Environment Variables & Process Memory
#### 问题
为什么 Systemd 需要 `LISTEN_PID` 检查？为什么一个进程修改环境变量不会影响其他进程？这反映了什么底层机制？

#### 问题类型
原理理解 / 系统编程

#### 核心知识点
1.  **私有地址空间 (Private Address Space)**:
    - 环境变量（Environment Variables）存储在进程栈底的私有内存区域。
    - **误区纠正**: 环境变量不是全局共享的配置中心（如注册表），而是进程私有的数据。一个进程无法直接修改另一个进程的环境变量（除非使用调试器 ptrace）。

2.  **静态继承 (Copy-on-Exec)**:
    - 环境变量仅在进程创建时刻 (`fork` 后紧接着 `execve`) 从父进程**复制**给子进程。
    - 一旦子进程开始运行，父子进程的环境变量即完全解耦，互不影响。父进程随后的修改对已运行的子进程无效。

3.  **Systemd 协议设计原理 (Defensive Design)**:
    - **防止污染**: 由于环境变量会被子进程及其子孙进程递归继承（除非显式清理），一个服务启动的辅助脚本（如日志切割）也会继承 `LISTEN_FDS`。
    - **防御性检查**: `LISTEN_PID` 强制要求接收方校验 PID。只有 PID 匹配，才说明这些 FD 是专门为此进程准备的，从而防止误操作继承来的文件描述符。

#### 延伸学习
- Linux 进程内存布局 (Stack, Heap, Env)
- `execve(2)` 系统调用行为
- `FD_CLOEXEC` 标志位的作用

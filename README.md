# 卡密验证系统 (Kami Verification System)

一个完整的卡密生成、销售与验证解决方案，包含服务端、用户前端和客户端验证程序。

## 项目结构

```
├── Server/          # 服务端 (Go) - 卡密管理与验证核心
├── User/            # 用户前端 (Go) - 卡密购买系统 + 客服系统
├── Client/          # 客户端 (C++) - Windows 验证程序
└── Rlient/          # 客户端 (Rust) - 跨平台验证程序 (Windows/Linux)
```

## 系统架构

```
┌─────────────────────────────────────────────────────────────────┐
│                         用户/代理商                              │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    User (用户前端)                               │
│  • 卡密购买页面      • 订单管理        • 在线客服系统             │
│  • 支付集成          • 代理商对接      • 客服工作台               │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Server (服务端)                               │
│  • 卡密生成/管理     • 验证 API        • 在线状态监控             │
│  • 代理商系统        • ECC 加密通信    • 配置热重载               │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│              Client / Rlient (客户端验证程序)                     │
│  • 卡密验证          • 主程序启动/保护  • 跨平台 IPC 通信         │
│  • 机器码绑定        • 防调试检测       • 双向心跳保活            │
└─────────────────────────────────────────────────────────────────┘
```

---

## Server - 服务端

**技术栈：** Go + Gin + GORM + Next.js

### 功能特性

- **卡密管理** - 批量生成、导入导出、状态管理
- **代理商系统** - 多级代理、独立密钥、权限控制
- **安全通信** - ECC 非对称加密、API 签名验证
- **在线监控** - 实时在线状态、心跳检测、强制下线
- **配置热重载** - 无需重启即可更新配置
- **多数据库支持** - MySQL / PostgreSQL / SQLite

### 构建与运行

```bash
# Windows
.\build_windows.ps1

# Linux
./build_linux.sh

# 运行
./dist/linux/KamiServer    # Linux
dist\windows\KamiServer.exe # Windows
```

### 默认配置

- 端口: `5000`
- 管理后台: `https://localhost:5000/?admin=admins`
- 默认账号: `admin` / `admin`

---

## User - 用户前端

**技术栈：** Go + Gin + GORM + Next.js + WebSocket

### 功能特性

- **商品展示** - 分类管理、商品详情
- **支付集成** - 支付宝、微信、易支付、PayPal
- **邮箱验证** - 注册验证、找回密码
- **优惠券系统** - 折扣券、满减券
- **代理商对接** - 自动从服务端同步卡密
- **在线客服** - WebSocket 实时聊天、客服工作台、2FA 认证
- **响应式设计** - 支持移动端访问

### 构建与运行

```bash
# Windows
.\build_windows.ps1

# Linux
.\build_linux.ps1

# 运行
./dist/linux/UserFrontend    # Linux
dist\windows\UserFrontend.exe # Windows
```

### 默认配置

- 端口: `8080`
- 管理后台: `http://localhost:8080/manage`
- 客服工作台: `http://localhost:8080/staff/login`
- 默认账号: `admin` / `admin123`

---

## Client - C++ 客户端 (仅 Windows)

**技术栈：** C++ + Qt6 + WebView2 + OpenSSL

### 功能特性

- **卡密验证** - 与服务端安全通信验证
- **GUI 界面** - Qt6 + WebView2 现代界面
- **IPC 通信** - Named Pipe 安全进程间通信
- **安全保护** - 防调试、进程完整性校验
- **配置持久化** - 自动保存登录状态

### 构建要求

- Qt 6.x
- OpenSSL 3.x
- CMake 3.16+
- MSVC 2019+

### 构建命令

```powershell
.\build_release.ps1
```

---

## Rlient - Rust 客户端 (跨平台)

**技术栈：** Rust + Tokio + Wry/Tao + Axum + Next.js

### 功能特性

- **卡密验证** - ECC P-256 加密安全通信
- **多运行模式**
  - GUI 模式 (WebView2/WebKitGTK)
  - 控制台模式
  - 静默模式
- **跨平台 IPC 通信**
  - Windows: Named Pipe
  - Linux: Unix Domain Socket (0o600 权限)
- **多层安全保护**
  - 防调试检测 (多种检测方式)
  - 进程完整性校验 (SHA-256)
  - 令牌一次性使用 (防重放)
  - 双向身份验证 (ECDSA 签名)
  - 心跳 HMAC-SHA256 签名 (128 位)
- **高性能** - 异步运行时、低资源占用

### 目录结构

```
Rlient/
├── src/
│   ├── main.rs               # 程序入口
│   ├── config.rs             # 硬编码配置
│   ├── platform/             # 跨平台抽象 (Windows/Unix)
│   ├── crypto/               # 加密模块 (ECC, AES, Token)
│   ├── ipc/                  # IPC 通信 (Named Pipe/Unix Socket)
│   ├── verifier_core/        # 验证核心
│   └── web_server/           # 内置 Web 服务器
├── web/                      # 前端界面 (Next.js)
└── TestApp/                  # 测试主程序 (Rust, 跨平台)
```

### 构建命令

```powershell
# Windows - GUI 模式
.\build_release.ps1

# Windows - Web 模式 (控制台/静默)
.\build_release.ps1 -Mode web
```

```bash
# Linux - Web 模式
./build_linux.sh release

# Linux - GUI 模式 (需要 WebKitGTK)
./build_linux.sh gui
```

### 运行模式配置

修改 `src/config.rs`:
```rust
pub const RUN_MODE: i32 = 0;  // 0=GUI, 1=控制台, 2=静默
```

### Linux 依赖

```bash
# Debian/Ubuntu - GUI 模式
sudo apt install libwebkit2gtk-4.1-dev libgtk-3-dev

# Fedora - GUI 模式
sudo dnf install webkit2gtk4.1-devel gtk3-devel

# Web 模式无需额外依赖
```

---

## 安全特性

### 通信安全

| 层级 | 技术 | 说明 |
|------|------|------|
| 传输层 | HTTPS/TLS | 防止中间人攻击 |
| 应用层 | ECC P-256 | 非对称加密密钥交换 |
| 数据层 | AES-256-GCM | 对称加密数据传输 |
| 验证层 | HMAC-SHA256 | 请求签名防篡改 |

### 客户端 IPC 安全 (Rlient)

| 安全特性 | 说明 |
|----------|------|
| 随机管道/Socket 名称 | 每次启动使用不同名称，防止预测 |
| ECC 加密握手 | 使用 ECIES 方案安全传递令牌 |
| 双向身份验证 | ECDSA 签名验证双方身份 |
| 令牌一次性使用 | 防止重放攻击 |
| 令牌时效性 | 默认 30 秒有效期 |
| AES-256-GCM 通信 | 验证后所有消息加密 |
| 心跳 HMAC 签名 | 128 位 HMAC-SHA256 防篡改 |
| 序列号递增检查 | 防止心跳消息重放 |
| Unix Socket 权限 | Linux 下 0o600 仅所有者可访问 |
| 环境变量传递 | 启动数据不暴露在命令行 |
| 令牌记录自动清理 | 防止内存无限增长 |

### 防调试检测

| 平台 | 检测方式 |
|------|----------|
| Windows | IsDebuggerPresent, CheckRemoteDebuggerPresent, 时间检测 |
| Linux | TracerPid, 父进程检查, ptrace 自我追踪, 时间检测 |

---

## 跨平台支持

### 兼容性总览

| 组件 | Windows x64 | Linux x64 | Linux ARM64 | macOS |
|------|-------------|-----------|-------------|-------|
| Server | ✅ 完全支持 | ✅ 完全支持 | ✅ 完全支持 | ✅ 完全支持 |
| User | ✅ 完全支持 | ✅ 完全支持 | ✅ 完全支持 | ✅ 完全支持 |
| Client (C++) | ✅ 完全支持 | ❌ 不支持 | ❌ 不支持 | ❌ 不支持 |
| Rlient (Rust) | ✅ 完全支持 | ✅ 完全支持 | ⚠️ 部分支持 | ⚠️ 部分支持 |
| TestApp (Rust) | ✅ 完全支持 | ✅ 完全支持 | ⚠️ 部分支持 | ⚠️ 部分支持 |

### Rlient 跨平台实现对照

| 功能 | Windows | Linux x64 | 说明 |
|------|---------|-----------|------|
| IPC 通信 | Named Pipe | Unix Domain Socket | 完全兼容 |
| 防调试检测 | Win32 API | /proc + ptrace | 完全兼容 |
| 机器码生成 | 注册表 + WMIC | /proc + /sys + dmidecode | 完全兼容 |
| 进程启动 | CREATE_NEW_CONSOLE | setsid() | 完全兼容 |
| GUI 模式 | WebView2 (内置) | WebKitGTK (需安装) | 需要依赖 |
| 控制台管理 | AllocConsole/FreeConsole | 无需特殊处理 | 完全兼容 |

---

### Linux ARM64 / macOS 兼容性详解

#### 已兼容功能

| 功能 | 状态 | 说明 |
|------|------|------|
| 核心验证逻辑 | ✅ | 纯 Rust 实现，完全跨平台 |
| 加密算法 (ECC/AES) | ✅ | 纯 Rust 实现，无平台依赖 |
| IPC 通信 | ✅ | Unix Domain Socket 通用 |
| Web 服务器 | ✅ | Axum 完全跨平台 |
| 网络通信 | ✅ | Reqwest 完全跨平台 |
| 防调试检测 | ✅ | /proc + ptrace 通用 |
| 文件锁 (单实例) | ✅ | fs2 库跨平台支持 |

#### 需要适配的功能

| 功能 | 问题 | 影响程度 | 说明 |
|------|------|----------|------|
| **机器码 - CPU 信息** | ARM64 的 `/proc/cpuinfo` 格式不同 | 中 | x86 使用 `model name`，ARM64 使用 `CPU implementer/part` |
| **机器码 - DMI 信息** | ARM64 设备通常没有 DMI/SMBIOS | 中 | `/sys/class/dmi/id/*` 可能不存在 |
| **机器码 - dmidecode** | ARM64 上 dmidecode 可能无输出 | 中 | 需要使用设备树信息替代 |
| **GUI 模式** | WebKitGTK ARM64 可用性 | 高 | 某些发行版可能没有预编译包 |

#### ARM64 机器码生成问题详解

**问题 1: CPU 信息格式差异**

```bash
# x86_64 /proc/cpuinfo
model name : Intel(R) Core(TM) i7-8700 CPU @ 3.20GHz
cpu family : 6
model      : 158

# ARM64 /proc/cpuinfo (无 model name 字段)
CPU implementer : 0x41
CPU architecture: 8
CPU variant     : 0x0
CPU part        : 0xd08
```

当前代码查找 `model name` 字段，在 ARM64 上会返回空字符串。

**问题 2: DMI 信息缺失**

ARM64 设备（如树莓派、ARM 服务器）通常没有传统 BIOS/UEFI：
- `/sys/class/dmi/id/product_uuid` - 不存在
- `/sys/class/dmi/id/product_serial` - 不存在
- `dmidecode` 命令 - 无输出或不可用

**影响**：机器码组件减少，可能影响唯一性，但 `/etc/machine-id` 和 MAC 地址仍可用。

#### macOS 特定问题

| 功能 | 问题 | 说明 |
|------|------|------|
| 机器码 - 系统 UUID | 需要使用 `ioreg` 命令 | 当前代码已有 macOS 分支 |
| 机器码 - 硬盘序列号 | 需要使用 `diskutil` 命令 | 当前代码已有 macOS 分支 |
| GUI 模式 | 需要 WebKit (系统内置) | 理论上支持 |
| 代码签名 | macOS 要求应用签名 | 未签名应用可能被阻止运行 |

#### 建议的部署策略

| 平台 | 推荐模式 | 说明 |
|------|----------|------|
| Windows x64 | GUI 模式 | 完全支持，推荐使用 |
| Linux x64 | Web 模式 | 无需额外依赖，稳定可靠 |
| Linux x64 | GUI 模式 | 需要安装 WebKitGTK |
| Linux ARM64 | Web 模式 | 推荐，避免 GUI 依赖问题 |
| macOS | Web 模式 | 推荐，避免签名问题 |

#### ARM64 构建说明

```bash
# 添加 ARM64 目标
rustup target add aarch64-unknown-linux-gnu

# 安装交叉编译工具链
sudo apt install gcc-aarch64-linux-gnu

# 交叉编译
cargo build --release --target aarch64-unknown-linux-gnu --features web
```

#### ARM64 测试建议

1. **推荐测试设备**：
   - 树莓派 4/5 (Raspberry Pi OS 64-bit)
   - ARM 云服务器 (AWS Graviton, 阿里云倚天)
   - QEMU ARM64 模拟器

2. **重点测试项**：
   - 机器码生成的稳定性和唯一性
   - IPC 通信功能
   - 防调试检测功能

---

## 数据库支持

| 数据库 | Server | User | 说明 |
|--------|--------|------|------|
| SQLite | ✅ | ✅ | 默认，无需配置 |
| MySQL | ✅ | ✅ | 生产环境推荐 |
| PostgreSQL | ✅ | ✅ | 高并发场景 |

---

## 快速开始

### 1. 部署服务端

```bash
cd Server
./build_linux.sh
./dist/linux/KamiServer
```

### 2. 配置用户前端 (可选)

```bash
cd User
./build_linux.ps1
# 配置 user_config/ 中的代理商信息
./dist/linux/UserFrontend
```

### 3. 构建客户端

```bash
cd Rlient

# 修改 src/config.rs 中的服务器地址
# pub const SERVER_IP: &str = "your-server-ip";

# Windows
.\build_release.ps1

# Linux
./build_linux.sh release
```

---

## 配置说明

### 服务端关键配置 (server_config/)

| 配置项 | 说明 | 默认值 |
|--------|------|--------|
| `port` | 服务端口 | 5000 |
| `use_https` | 启用 HTTPS | false |
| `admin_suffix` | 管理后台路径 | admins |
| `heartbeat_interval` | 心跳间隔(秒) | 30 |
| `api_security_enabled` | API 加密 | false |

### 客户端关键配置 (src/config.rs)

| 配置项 | 说明 | 默认值 |
|--------|------|--------|
| `SERVER_IP` | 服务器地址 | - |
| `SERVER_PORT` | 服务器端口 | 5000 |
| `RUN_MODE` | 运行模式 (0/1/2) | 0 |
| `MAIN_PROGRAM_NAME` | 主程序名称 | - |
| `IPC_HEARTBEAT_INTERVAL_SEC` | IPC 心跳间隔 | 5 |
| `IPC_TOKEN_EXPIRE_SECONDS` | 令牌有效期 | 30 |

---

## 技术文档

| 组件 | 中文文档 | English |
|------|----------|---------|
| Server | [Technical_Documentation_CN.md](Server/Technical_Documentation_CN.md) | [Technical_Documentation_EN.md](Server/Technical_Documentation_EN.md) |
| User | [Technical_Documentation_CN.md](User/Technical_Documentation_CN.md) | [Technical_Documentation_EN.md](User/Technical_Documentation_EN.md) |
| Client (C++) | [Technical_Documentation_CN.md](Client/Technical_Documentation_CN.md) | [Technical_Documentation_EN.md](Client/Technical_Documentation_EN.md) |
| Rlient (Rust) | [Technical_Documentation_CN.md](Rlient/Technical_Documentation_CN.md) | [Technical_Documentation_EN.md](Rlient/Technical_Documentation_EN.md) |

### README 文档

| 组件 | 中文 | English |
|------|------|---------|
| Server | [README.md](Server/README.md) | [README_EN.md](Server/README_EN.md) |
| User | [README.md](User/README.md) | [README_EN.md](User/README_EN.md) |
| Client (C++) | [README.md](Client/README.md) | [README_EN.md](Client/README_EN.md) |
| Rlient (Rust) | [README.md](Rlient/README.md) | [README_EN.md](Rlient/README_EN.md) |

---

## 版本历史

### v1.2.0 (2025-12)
- Rlient 完整跨平台支持 (Windows/Linux)
- IPC 安全机制增强 (HMAC 128位, 令牌清理, ptrace 检测)
- User 新增在线客服系统
- 完善技术文档和对接指南

### v1.1.0
- Rlient Rust 客户端初版
- ECC P-256 加密通信
- 多运行模式支持

### v1.0.0
- 初始版本发布
- Server + User + Client (C++)

---

## 许可证

MIT License

---

## 贡献

主要贡献者：CareCheng、海绵

欢迎提交 Issue 和 Pull Request！

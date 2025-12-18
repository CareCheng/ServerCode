# Rlient - 卡密验证客户端 (Rust 版本)

跨平台卡密验证客户端，支持 Windows 和 Linux。

## 功能特性

- 三种运行模式：GUI (WebView2/WebKitGTK)、控制台、静默
- 跨平台支持：Windows x64、Linux x64、Linux ARM64 (部分)
- ECC P-256 加密安全通信
- 跨平台 IPC 通信 (Named Pipe / Unix Domain Socket)
- 多层安全保护：防调试、进程完整性校验、令牌一次性使用
- 内置 React + Next.js Web 前端

## 系统要求

### Windows
- Windows 10/11 (64-bit)
- WebView2 Runtime (Windows 10/11 已内置)

### Linux
- Ubuntu 20.04+, Debian 11+, Fedora 35+ 等主流发行版
- GUI 模式需要：libwebkit2gtk-4.1-dev, libgtk-3-dev

### 构建要求
- Rust 1.70+
- Node.js 18+ (前端构建)

## 快速开始

### 构建

```powershell
# Windows - GUI 模式
.\build_release.ps1

# Windows - Web 模式
.\build_release.ps1 -Mode web
```

```bash
# Linux - Web 模式
./build_linux.sh release

# Linux - GUI 模式
./build_linux.sh gui
```

### 运行

```bash
# 运行程序
./dist/Release/kami-verifier      # Linux
.\dist\Release\kami-verifier.exe  # Windows

# 控制台/静默模式访问
# http://127.0.0.1:8080
```

## 项目结构

```
Rlient/
├── src/
│   ├── main.rs              # 程序入口
│   ├── config.rs            # 硬编码配置
│   ├── platform/            # 跨平台抽象 (Windows/Unix)
│   ├── crypto/              # 加密模块 (ECC, AES, Token)
│   ├── ipc/                 # IPC 通信
│   ├── verifier_core/       # 验证核心
│   └── web_server/          # 内置 Web 服务器
├── web/                     # 前端界面 (Next.js)
├── TestApp/                 # 测试主程序
└── dist/                    # 构建输出
```

## 配置说明

修改 `src/config.rs`：

```rust
// 运行模式
pub const RUN_MODE: i32 = 0;  // 0=GUI, 1=控制台, 2=静默

// 服务器配置
pub const SERVER_IP: &str = "your-server-ip";
pub const SERVER_PORT: u16 = 5000;

// 主程序配置
pub const MAIN_PROGRAM_NAME: &str = "YourMainProgram.exe";
```

## 跨平台实现

| 功能 | Windows | Linux |
|------|---------|-------|
| IPC 通信 | Named Pipe | Unix Domain Socket |
| 防调试检测 | Win32 API | /proc + ptrace |
| 机器码生成 | 注册表 + WMIC | /proc + /sys + dmidecode |
| GUI 模式 | WebView2 (内置) | WebKitGTK (需安装) |

## 安全特性

- ECC P-256 非对称加密
- AES-256-GCM 对称加密
- HMAC-SHA256 签名 (128位截断)
- 令牌一次性使用 + 时效性
- 双向身份验证 (ECDSA)
- 防调试检测 (多种方式)
- 进程完整性校验 (SHA-256)

## 文档

详细技术文档请参阅：
- 中文版：[Technical_Documentation_CN.md](Technical_Documentation_CN.md)
- English: [Technical_Documentation_EN.md](Technical_Documentation_EN.md)

README 英文版：[README_EN.md](README_EN.md)

## 许可证

MIT License

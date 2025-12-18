# Client - 卡密验证客户端 (C++ 版本)

基于 C++ 和 Qt6 的 Windows 卡密验证客户端。

## 功能特性

- 卡密验证：与服务端安全通信验证
- GUI 界面：Qt6 + WebView2 现代界面
- IPC 通信：Named Pipe 安全进程间通信
- 安全保护：防调试、进程完整性校验
- 配置持久化：自动保存登录状态

## 技术栈

| 组件 | 技术 |
|------|------|
| 编程语言 | C++ |
| GUI 框架 | Qt 6.x |
| Web 视图 | WebView2 |
| 加密库 | OpenSSL 3.x |
| 构建系统 | CMake 3.16+ |
| 编译器 | MSVC 2019+ |

## 系统要求

- Windows 10/11 (64-bit)
- Qt 6.x
- OpenSSL 3.x
- CMake 3.16+
- MSVC 2019+

## 快速开始

### 构建

```powershell
# 发布版本
.\build_release.ps1

# 调试版本
.\build_debug.ps1
```

### 运行

```powershell
.\dist\Release\KamiVerifier.exe
```

## 项目结构

```
Client/
├── src/
│   ├── main.cpp             # 程序入口
│   ├── verifier/            # 验证核心
│   ├── crypto/              # 加密模块
│   ├── ipc/                 # IPC 通信
│   └── ui/                  # 界面组件
├── web/                     # 前端界面
├── TestApp/                 # 测试主程序
└── CMakeLists.txt           # CMake 配置
```

## 平台支持

| 平台 | 支持状态 |
|------|----------|
| Windows x64 | ✅ 完全支持 |
| Linux | ❌ 不支持 |
| macOS | ❌ 不支持 |

> 注意：如需跨平台支持，请使用 [Rlient](../Rlient/) (Rust 版本)

## 安全特性

- ECC P-256 非对称加密
- AES-256-GCM 对称加密
- Named Pipe 安全通信
- 防调试检测
- 进程完整性校验

## 与 Rlient 的对比

| 特性 | Client (C++) | Rlient (Rust) |
|------|--------------|---------------|
| 跨平台 | 仅 Windows | Windows + Linux |
| GUI 框架 | Qt6 + WebView2 | wry + tao |
| 依赖 | Qt6, OpenSSL | 纯 Rust |
| 构建复杂度 | 高 | 低 |
| 二进制大小 | 较大 | 较小 |

## 文档

详细技术文档请参阅：
- 中文版：[Technical_Documentation_CN.md](Technical_Documentation_CN.md)
- English: [Technical_Documentation_EN.md](Technical_Documentation_EN.md)

README 英文版：[README_EN.md](README_EN.md)

## 许可证

MIT License

# Server - 卡密管理系统服务端

卡密生成、管理与验证的核心服务端程序。

## 功能特性

- 卡密管理：批量生成、导入导出、状态管理
- 代理商系统：多级代理、独立密钥、权限控制
- 安全通信：ECC 非对称加密、API 签名验证
- 在线监控：实时在线状态、心跳检测、强制下线
- 配置热重载：无需重启即可更新配置
- 多数据库支持：MySQL / PostgreSQL / SQLite

## 技术栈

| 组件 | 技术 |
|------|------|
| Web 框架 | Gin |
| ORM | GORM |
| 数据库 | MySQL / PostgreSQL / SQLite |
| 加密 | ECC (ECDSA) |
| API 安全 | AES-256-GCM + HMAC-SHA256 |
| 前端 | React + Next.js |

## 系统要求

- Go 1.21+
- Node.js 18+ (前端构建)

## 快速开始

### 构建

```powershell
# Windows
.\build_windows.ps1

# Linux
./build_linux.sh

# 全平台
.\build_all.ps1
```

### 运行

```bash
# Linux
./dist/linux/KamiServer

# Windows
.\dist\windows\KamiServer.exe
```

### 默认配置

- 端口: `5000`
- 管理后台: `https://localhost:5000/?admin=admins`
- 默认账号: `admin` / `admin`

## 项目结构

```
Server/
├── cmd/server/main.go       # 程序入口
├── internal/
│   ├── api/                 # HTTP API 处理层
│   ├── config/              # 配置定义
│   ├── model/               # 数据模型
│   ├── repository/          # 数据访问层
│   ├── service/             # 业务逻辑层
│   └── utils/               # 工具函数
├── web/                     # 前端源码 (React + Next.js)
├── server_config/           # 配置目录
└── configs/                 # 配置文件
```

## API 分类

| 前缀 | 说明 | 认证方式 |
|------|------|----------|
| `public_*` | 公共 API | 无需验证 |
| `client_*` | 客户端程序 API | API 安全验证 |
| `admin_*` | 后台管理 API | Session Cookie |
| `user_*` | 代理商 API | ECC 签名 |

## 安全特性

- 密码哈希：bcrypt
- API 加密：AES-256-GCM + HMAC-SHA256
- ECC 签名：ECDSA P-256
- 请求限流：50 req/s/IP
- CSRF 保护：Token 验证
- IP 登录管理：白名单/黑名单模式
- 登录失败锁定：10次失败后封禁30分钟
- TOTP 两步验证

## 配置说明

### 服务器配置

| 配置项 | 说明 | 默认值 |
|--------|------|--------|
| port | 服务端口 | 5000 |
| use_https | 启用 HTTPS | false |
| admin_suffix | 管理后台路径 | admins |
| enable_login | 启用登录验证 | true |
| enable_2fa | 启用两步验证 | false |

### 客户端配置

| 配置项 | 说明 | 默认值 |
|--------|------|--------|
| heartbeat_interval | 心跳间隔(秒) | 300 |
| heartbeat_tolerance | 心跳容差(秒) | 30 |
| offline_threshold | 离线阈值(秒) | 30 |

## 文档

详细技术文档请参阅：
- 中文版：[Technical_Documentation_CN.md](Technical_Documentation_CN.md)
- English: [Technical_Documentation_EN.md](Technical_Documentation_EN.md)

README 英文版：[README_EN.md](README_EN.md)

## 许可证

MIT License

# User - 用户前端系统

面向终端用户的卡密购买系统，包含在线客服功能。

## 功能特性

- 商品展示：分类管理、商品详情
- 支付集成：支付宝、微信、易支付、PayPal
- 邮箱验证：注册验证、找回密码
- 优惠券系统：折扣券、满减券
- 代理商对接：自动从服务端同步卡密
- 在线客服：WebSocket 实时聊天、客服工作台、2FA 认证
- 响应式设计：支持移动端访问

## 技术栈

| 组件 | 技术 |
|------|------|
| 后端框架 | Gin |
| ORM | GORM |
| 数据库 | MySQL / PostgreSQL / SQLite |
| 认证 | Session + Cookie |
| 两步验证 | TOTP |
| 加密 | ECC (ECDSA P-256) |
| 实时通信 | WebSocket |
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
.\build_linux.ps1
```

### 运行

```bash
# Linux
./dist/linux/UserFrontend

# Windows
.\dist\windows\UserFrontend.exe
```

### 默认配置

- 端口: `8080`
- 管理后台: `http://localhost:8080/manage`
- 客服工作台: `http://localhost:8080/staff/login`
- 默认账号: `admin` / `admin123`

## 项目结构

```
User/
├── cmd/server/main.go       # 程序入口
├── internal/
│   ├── api/                 # HTTP API 处理层
│   │   ├── handler.go       # 路由注册
│   │   ├── user_handler.go  # 用户 API
│   │   ├── order_handler.go # 订单 API
│   │   ├── support_handler.go      # 用户端客服 API
│   │   └── support_staff_handler.go # 客服后台 API
│   ├── config/              # 配置定义
│   ├── model/               # 数据模型
│   ├── repository/          # 数据访问层
│   └── service/             # 业务逻辑层
├── web/                     # 前端源码 (React + Next.js)
├── Product/                 # 商品图片存储
└── user_config/             # 配置目录
```

## 客服系统

### 功能特性

- 工单系统：用户提交工单、客服处理
- 实时聊天：WebSocket 双向通信
- 客服工作台：独立登录、工单管理
- 游客支持：无需登录即可咨询
- 2FA 认证：客服账号安全保护

### 访问地址

| 页面 | 地址 |
|------|------|
| 用户聊天 | `/message` |
| 客服登录 | `/staff/login` |
| 客服工作台 | `/staff` |

## 安全特性

- 登录失败锁定：5次失败后锁定15分钟
- 自动黑名单：10次失败后IP封禁30分钟
- 分级速率限制：登录10次/分，注册5次/分
- CSRF 保护：Token 验证
- 安全响应头：XSS、点击劫持防护
- 密码哈希：bcrypt
- 会话持久化：数据库存储

## 支付配置

| 支付方式 | 说明 |
|----------|------|
| 支付宝 | 当面付/网页支付 |
| 微信支付 | Native/JSAPI |
| 易支付 | 第三方聚合支付 |
| PayPal | 国际支付 |

## 文档

详细技术文档请参阅：
- 中文版：[Technical_Documentation_CN.md](Technical_Documentation_CN.md)
- English: [Technical_Documentation_EN.md](Technical_Documentation_EN.md)

README 英文版：[README_EN.md](README_EN.md)

## 许可证

MIT License

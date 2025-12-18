# User - Card Key Purchase Client Portal

## Overview

User is a client-facing card key purchase system, developed in Go using the Gin framework. It provides user registration/login, product browsing, order management, multiple payment methods, and a complete customer support system.

## Features

- **User System**: Registration, login, profile management, 2FA
- **Product Display**: Categories, images, detailed descriptions
- **Order Management**: Create, pay, track, cancel orders
- **Payment Integration**: PayPal, Alipay, WeChat Pay support
- **Customer Support**: Ticket system, live chat, WebSocket real-time communication
- **Admin Panel**: Dashboard, product/order/user management
- **Security**: CSRF protection, rate limiting, session management

## Technology Stack

| Component | Technology |
|-----------|------------|
| Language | Go 1.21+ |
| Web Framework | Gin v1.9.1 |
| ORM | GORM v1.25.5 |
| Database | MySQL / PostgreSQL / SQLite |
| Frontend | React + Next.js + TypeScript |
| Styling | Tailwind CSS |
| Real-time | WebSocket (gorilla/websocket) |
| 2FA | TOTP |

## Project Structure

```
User/
├── cmd/server/main.go          # Entry point
├── internal/
│   ├── api/                    # HTTP API handlers
│   ├── config/                 # Configuration
│   ├── model/                  # Data models
│   ├── repository/             # Data access layer
│   ├── service/                # Business logic
│   └── utils/                  # Utilities
├── web/                        # Frontend (React + Next.js)
├── Product/                    # Product images
├── user_config/                # Config directory
├── build_windows.ps1           # Windows build
└── build_linux.ps1             # Linux build
```

## Quick Start

### Build

```powershell
# Windows
.\build_windows.ps1

# Linux
.\build_linux.ps1
```

### Run

```bash
# Windows
.\dist\windows\user.exe

# Linux
./dist/linux/user
```

### Access

- User Portal: `http://localhost:8080/`
- Admin Panel: `http://localhost:8080/manage`
- Staff Portal: `http://localhost:8080/staff`

### Default Credentials

- Admin: `admin` / `admin123`

**Important**: Change default password after deployment!

## Key Features

### Order Status

| Status | Description |
|--------|-------------|
| 0 | Pending Payment |
| 1 | Paid |
| 2 | Completed |
| 3 | Cancelled |
| 4 | Refunded |
| 5 | Expired |

### Support System

- **Ticket System**: Create, track, reply to support tickets
- **Live Chat**: Real-time customer service
- **WebSocket**: Real-time message push, typing indicators, read receipts
- **Guest Support**: Token-based access for non-registered users

### Security Features

- CSRF protection with token verification
- Tiered rate limiting
- Login failure lockout
- Session persistence
- bcrypt password hashing
- TOTP 2FA support

## API Overview

| Prefix | Description | Authentication |
|--------|-------------|----------------|
| `/api/user/*` | User APIs | Session |
| `/api/order/*` | Order APIs | Session |
| `/api/support/*` | Support APIs | Optional |
| `/api/admin/*` | Admin APIs | Admin Session |
| `/api/staff/*` | Staff APIs | Staff Session |
| `/ws/*` | WebSocket | Token |

## Documentation

- [Technical Documentation (Chinese)](Technical_Documentation_CN.md)
- [Technical Documentation (English)](Technical_Documentation_EN.md)

## Cross-Platform Support

| Platform | Architecture | Status |
|----------|--------------|--------|
| Windows | x64 | ✅ Full Support |
| Linux | x64 | ✅ Full Support |
| Linux | ARM64 | ✅ Full Support |

## License

Private Project

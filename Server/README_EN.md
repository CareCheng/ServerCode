# Server - Card Key Management Server

## Overview

Server is the backend service for the card key management system, developed in Go using the Gin framework. It provides card key generation, verification, agent management, and admin panel functionality.

## Features

- **Card Key Management**: Generate, verify, unbind, delete card keys
- **Agent System**: Multi-agent support with quota management and ECC signature authentication
- **Admin Panel**: React + Next.js modern frontend with complete management features
- **Security Features**: AES-256-GCM encryption, HMAC-SHA256 signature, CSRF protection, rate limiting
- **Multi-Database Support**: MySQL, PostgreSQL, SQLite
- **Hot Reload**: Configuration updates without restart

## Technology Stack

| Component | Technology |
|-----------|------------|
| Language | Go 1.21+ |
| Web Framework | Gin |
| ORM | GORM |
| Database | MySQL / PostgreSQL / SQLite |
| Frontend | React + Next.js + TypeScript |
| Styling | Tailwind CSS |
| Encryption | ECC (P-256), AES-256-GCM |

## Project Structure

```
Server/
├── cmd/server/main.go          # Entry point
├── internal/
│   ├── api/                    # HTTP API handlers
│   ├── config/                 # Configuration
│   ├── model/                  # Data models
│   ├── repository/             # Data access layer
│   ├── service/                # Business logic
│   └── utils/                  # Utilities
├── web/                        # Frontend (React + Next.js)
├── server_config/              # Config directory
├── build_windows.ps1           # Windows build
├── build_linux.ps1             # Linux build (PowerShell)
├── build_linux.sh              # Linux build (Shell)
└── build_all.ps1               # All platforms build
```

## Quick Start

### Build

```powershell
# Windows
.\build_windows.ps1

# Linux (PowerShell)
.\build_linux.ps1

# Linux (Shell)
chmod +x build_linux.sh
./build_linux.sh

# All platforms
.\build_all.ps1
```

### Run

```bash
# Windows
.\dist\windows\KamiServer.exe

# Linux
./dist/linux/KamiServer
```

### Access

- Admin Panel: `http://localhost:5000/?admin=<suffix>`
- Health Check: `http://localhost:5000/health`

## Configuration

Configuration is stored in `server_config/db-server.db` (SQLite).

### Key Configurations

| Config | Default | Description |
|--------|---------|-------------|
| port | 5000 | Server port |
| enable_login | false | Enable login verification |
| enable_2fa | false | Enable 2FA |
| use_https | false | Enable HTTPS |

## API Overview

| Prefix | Description | Authentication |
|--------|-------------|----------------|
| `public_*` | Public APIs | None |
| `client_*` | Client APIs | AES + HMAC |
| `admin_*` | Admin APIs | Session |
| `user_*` | Agent APIs | ECC Signature |

## Security Features

- AES-256-GCM encrypted communication
- HMAC-SHA256 request signing
- CSRF protection
- Tiered rate limiting
- IP whitelist/blacklist
- Login failure lockout
- bcrypt password hashing
- TOTP 2FA support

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

# Client - Card Key Verification Client (C++ Version)

## Overview

Client is a card key verification client developed with Qt6 and C++17. It provides card key verification, machine binding, main program management, and secure communication features.

## Features

- **Card Key Verification**: Verify card keys with the server
- **Machine Binding**: Bind card keys to specific machines
- **Main Program Management**: Launch, monitor, and manage protected programs
- **Secure Communication**: ECC + AES-256-GCM encrypted IPC
- **Multiple Run Modes**: GUI, Console, and Silent modes
- **Web Frontend**: React + Next.js for Console/Silent modes

## Technology Stack

| Component | Technology |
|-----------|------------|
| Language | C++ 17 |
| Framework | Qt 6.x |
| Encryption | OpenSSL 3.x |
| Asymmetric | ECC P-256 (secp256r1) |
| Symmetric | AES-256-GCM |
| Frontend | React + Next.js |

## Project Structure

```
Client/
├── src/
│   ├── main.cpp                # Entry point
│   ├── AppConfig.h             # Configuration
│   ├── VerifierCore.h/cpp      # Core verification logic
│   ├── MainWindow.h/cpp        # GUI window
│   ├── WebServer.h/cpp         # HTTP API server
│   ├── CryptoManager.h/cpp     # Encryption manager
│   ├── IpcManager.h/cpp        # IPC communication
│   ├── NetworkManager.h/cpp    # Network manager
│   └── ApiSecurity.h/cpp       # API security
├── web/                        # Frontend (React + Next.js)
├── TestApp/                    # Test main program
├── CMakeLists.txt
├── build_debug.ps1
└── build_release.ps1
```

## Run Modes

| Mode | RUN_MODE | Description |
|------|----------|-------------|
| GUI Mode | 0 | Default, displays Qt GUI window |
| Console Mode | 1 | Shows console, starts Web server |
| Silent Mode | 2 | Background only, Web frontend interaction |

## Quick Start

### Build

```powershell
# Release build (auto-detects RUN_MODE)
.\build_release.ps1

# Debug build
.\build_debug.ps1

# Force rebuild
.\build_release.ps1 -Force
```

### Run

```bash
# GUI Mode
.\dist\Release\KamiVerifier.exe

# Console/Silent Mode - access via browser
# http://127.0.0.1:8080
```

## Configuration

All configurations are in `src/AppConfig.h`:

| Config | Default | Description |
|--------|---------|-------------|
| RUN_MODE | 0 | Run mode (0/1/2) |
| WEB_SERVER_PORT | 8080 | Web server port |
| SERVER_IP | - | Verification server IP |
| SERVER_PORT | 5001 | Verification server port |
| MAIN_PROGRAM_FOLDER | MainApp | Main program directory |
| MAIN_PROGRAM_NAME | - | Main program filename |

## IPC Security

- **ECC P-256**: Dynamic key pair per session
- **AES-256-GCM**: All IPC communication encrypted
- **Random Pipe Name**: Different name each startup
- **Token Validity**: 30 seconds default
- **Bidirectional Heartbeat**: Mutual status detection
- **HMAC Signature**: Heartbeat message signing
- **Process Integrity**: Main program hash verification
- **Anti-Debug**: Debugger detection

## Web API

| Endpoint | Method | Description |
|----------|--------|-------------|
| /api/web_state | GET | Get verifier state |
| /api/web_verify | POST | Verify card key |
| /api/web_unbind | POST | Unbind card key |
| /api/web_start | POST | Start main program |
| /api/web_stop | POST | Stop main program |
| /api/web_logout | POST | Logout |
| /api/web_exit | POST | Exit program |

## Build Requirements

| Component | Version |
|-----------|---------|
| Qt | 6.5.0+ |
| CMake | 3.16+ |
| MSVC | 2019/2022 |
| OpenSSL | 3.x |
| Node.js | 18+ (Web mode) |

## Documentation

- [Technical Documentation (Chinese)](Technical_Documentation_CN.md)
- [Technical Documentation (English)](Technical_Documentation_EN.md)

## Platform Support

| Platform | Status |
|----------|--------|
| Windows 10/11 x64 | ✅ Full Support |

## License

Private Project

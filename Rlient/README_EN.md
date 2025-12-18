# Rlient - License Verification Client (Rust Version)

Cross-platform license verification client supporting Windows and Linux.

## Features

- Three running modes: GUI (WebView2/WebKitGTK), Console, Silent
- Cross-platform support: Windows x64, Linux x64, Linux ARM64 (partial)
- ECC P-256 encrypted secure communication
- Cross-platform IPC communication (Named Pipe / Unix Domain Socket)
- Multi-layer security protection: anti-debug, process integrity check, one-time token use
- Built-in React + Next.js Web frontend

## System Requirements

### Windows
- Windows 10/11 (64-bit)
- WebView2 Runtime (built-in on Windows 10/11)

### Linux
- Ubuntu 20.04+, Debian 11+, Fedora 35+ and other major distributions
- GUI mode requires: libwebkit2gtk-4.1-dev, libgtk-3-dev

### Build Requirements
- Rust 1.70+
- Node.js 18+ (frontend build)

## Quick Start

### Build

```powershell
# Windows - GUI mode
.\build_release.ps1

# Windows - Web mode
.\build_release.ps1 -Mode web
```

```bash
# Linux - Web mode
./build_linux.sh release

# Linux - GUI mode
./build_linux.sh gui
```

### Run

```bash
# Run program
./dist/Release/kami-verifier      # Linux
.\dist\Release\kami-verifier.exe  # Windows

# Console/Silent mode access
# http://127.0.0.1:8080
```

## Project Structure

```
Rlient/
├── src/
│   ├── main.rs              # Program entry
│   ├── config.rs            # Hardcoded configuration
│   ├── platform/            # Cross-platform abstraction (Windows/Unix)
│   ├── crypto/              # Cryptography module (ECC, AES, Token)
│   ├── ipc/                 # IPC communication
│   ├── verifier_core/       # Verification core
│   └── web_server/          # Built-in Web server
├── web/                     # Frontend interface (Next.js)
├── TestApp/                 # Test main program
└── dist/                    # Build output
```

## Configuration

Modify `src/config.rs`:

```rust
// Running mode
pub const RUN_MODE: i32 = 0;  // 0=GUI, 1=Console, 2=Silent

// Server configuration
pub const SERVER_IP: &str = "your-server-ip";
pub const SERVER_PORT: u16 = 5000;

// Main program configuration
pub const MAIN_PROGRAM_NAME: &str = "YourMainProgram.exe";
```

## Cross-Platform Implementation

| Feature | Windows | Linux |
|---------|---------|-------|
| IPC Communication | Named Pipe | Unix Domain Socket |
| Anti-Debug Detection | Win32 API | /proc + ptrace |
| Machine ID Generation | Registry + WMIC | /proc + /sys + dmidecode |
| GUI Mode | WebView2 (built-in) | WebKitGTK (requires installation) |

## Security Features

- ECC P-256 asymmetric encryption
- AES-256-GCM symmetric encryption
- HMAC-SHA256 signature (128-bit truncation)
- One-time token use + expiration
- Bidirectional authentication (ECDSA)
- Anti-debug detection (multiple methods)
- Process integrity check (SHA-256)

## Documentation

For detailed technical documentation, see:
- Chinese: [Technical_Documentation_CN.md](Technical_Documentation_CN.md)
- English: [Technical_Documentation_EN.md](Technical_Documentation_EN.md)

## License

MIT License


# 🔍 PortPeek — Official Documentation

Welcome to the official documentation for **PortPeek**, a lightweight, cross-platform command-line utility for inspecting local TCP ports and identifying the processes using them.

> Know your ports. Identify your processes. Debug faster.

---

## 📖 Overview

PortPeek helps developers troubleshoot port conflicts, identify running services, and diagnose `EADDRINUSE` errors without manually inspecting system processes.

Built with TypeScript, PortPeek provides a simple, fast, and dependency-free runtime experience.

## ✨ Key Features

- Inspect individual or multiple TCP ports.
- Identify process names and process IDs (PIDs).
- Detect busy and available ports.
- Display IPv4 and IPv6 listener addresses.
- Export structured JSON output.
- Use exit codes for automation.
- Support Windows, Linux, and macOS.
- Zero runtime npm dependencies.
- Non-destructive, read-only inspection.

## 🚀 Getting Started

### Prerequisites

- Node.js 22 or newer
- npm
- Git

### Installation

```bash
git clone https://github.com/B1ruu/PortPeek.git
cd PortPeek
npm ci
npm run build
```

### Global CLI Setup

```bash
npm link
```

Verify the installation:

```bash
portpeek --version
```

## 💻 Usage

Inspect default development ports:

```bash
portpeek
```

Inspect a specific port:

```bash
portpeek 3000
```

Inspect multiple ports:

```bash
portpeek 3000 5173 8080
```

Generate JSON output:

```bash
portpeek 3000 --json
```

Check port availability before starting a server:

```bash
portpeek 5173 --check && npm run dev
```

## 📊 Example Output

```text
PORT  STATUS  PID   PROCESS   ADDRESS
3000  free    -     -         -
5173  busy    6248  node.exe  127.0.0.1
8080  busy    7312  java.exe  0.0.0.0
```

## ⚙️ CLI Reference

| Argument | Description |
| --- | --- |
| `<port>` | Inspect a specific TCP port |
| `<port1> <port2>` | Inspect multiple ports |
| `--json` | Return structured JSON output |
| `--check` | Check port availability |
| `--help` | Display available commands |
| `--version` | Display the installed version |

Default ports: `3000`, `4173`, `5173`, `8000`, `8080`.

## 🔄 Exit Codes

| Code | Description |
| --- | --- |
| `0` | Successful inspection |
| `1` | Busy port detected in check mode |
| `2` | Invalid arguments or system error |

## 🖥️ Platform Support

| Operating System | System Utilities |
| --- | --- |
| Windows | netstat, tasklist |
| Linux | ss, lsof |
| macOS | lsof |

## 🛠️ Technology Stack

- TypeScript
- Node.js
- npm
- Native operating system utilities
- GitHub Actions

## ⚠️ Limitations

- Supports TCP listeners only.
- Does not terminate running processes.
- Process information may be restricted by system permissions.
- Port availability can change after inspection.
- Does not guarantee that an application can bind to a port.

## 🧪 Development and Testing

```bash
npm test
npm run format:check
npm run check
```

Contributors should run the project checks before submitting a pull request.

## 🤝 Contributing

Contributions, bug reports, and feature suggestions are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Implement and test your changes.
4. Commit your changes.
5. Submit a pull request.

## 🔗 Useful Links

- [Source Code](https://github.com/B1ruu/PortPeek)
- [Report an Issue](https://github.com/B1ruu/PortPeek/issues)
- [Pull Requests](https://github.com/B1ruu/PortPeek/pulls)
- [GitHub Actions](https://github.com/B1ruu/PortPeek/actions)
- [Developer Profile](https://github.com/B1ruu)

---

**PortPeek** — Simplifying port inspection for developers.

Developed and maintained by [B1ruu](https://github.com/B1ruu).

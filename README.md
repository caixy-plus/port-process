<div align="center">

<h1>PortProcess</h1>

<p><strong>Clean, Cross-Platform Desktop Port &amp; Process Manager Built with Flutter</strong></p>

<p>Inspect every local listening port in real time, search by port number, PID, or process name, and terminate stale processes in one click across macOS, Windows, and Linux.</p>

<p>
  <a href="https://github.com/caixy-plus/port-process/releases/latest"><img src="https://img.shields.io/github/v/release/caixy-plus/port-process?style=flat-square&label=Release&color=blue" alt="Latest Release" /></a>
  <img src="https://img.shields.io/badge/Platforms-macOS%20%7C%20Windows%20%7C%20Linux-555555?style=flat-square" alt="Platforms" />
  <img src="https://img.shields.io/badge/Stack-Flutter_Desktop-02569B?style=flat-square" alt="Flutter Desktop" />
  <a href="LICENSE"><img src="https://img.shields.io/github/license/caixy-plus/port-process?style=flat-square&label=License" alt="MIT License" /></a>
</p>

<p>
  <strong>English</strong> ·
  <a href="README.zh-CN.md">简体中文</a>
</p>

<p>
  <a href="#highlights">Highlights</a> ·
  <a href="#download--install">Download</a> ·
  <a href="#quick-start">Quick Start</a> ·
  <a href="#for-developers">For Developers</a>
</p>

<br />

<img src="screenshot.png" width="880" alt="PortProcess Desktop Interface" />

</div>

---

## Highlights

- **Real-Time Bound Port Monitoring** — Automatically discovers local processes with active bound ports and refreshes every 5 seconds.
- **Instant Multi-Field Search** — Filter running entries live by port number, PID, or process name.
- **One-Click Safe Termination** — Kill runaway dev servers or occupied ports immediately with a confirmation safeguard.
- **Native Accent & Window Chrome** — Adapts seamlessly to your OS accent color via `system_theme` with a custom desktop title bar (`window_manager`).
- **True Native CLI Integration** — Runs zero-dependency OS diagnostics (`lsof` on macOS, `ss`/`netstat` on Linux, `netstat`/`taskkill` on Windows).

---

## Download & Install

Prebuilt desktop installers are published on [GitHub Releases](https://github.com/caixy-plus/port-process/releases):

| Platform | Package | Download |
| :--- | :--- | :--- |
| **macOS** | `.dmg` (`PortProcess-macos.dmg`) | [Latest Release](https://github.com/caixy-plus/port-process/releases/latest) |
| **Windows** (x64) | `.msi` (`PortProcess-windows.msi`) | [Latest Release](https://github.com/caixy-plus/port-process/releases/latest) |
| **Linux** (x64) | Build from source | [Quick Start](#quick-start) |

---

## Quick Start

### Run or Build from Source (`Flutter`, `Dart >= 3.0.0`)

```bash
# 1. Clone the repository and install dependencies
git clone https://github.com/caixy-plus/port-process.git
cd port-process
flutter pub get

# 2. Launch in development mode
flutter run

# 3. Build native release binaries
flutter build macos --release
flutter build windows --release
flutter build linux --release
```

> [!TIP]
> Building from source requires Xcode on macOS, Visual Studio 2022 (C++ Desktop workload) on Windows, or GCC + GTK development libraries on Linux.

---

## For Developers

<details>
<summary><b>Platform Command Matrix &amp; Architecture</b></summary>

| Platform | List Listening Ports | Terminate Process |
| :--- | :--- | :--- |
| **macOS** | `lsof` | `kill -9` |
| **Linux** | `ss` / `netstat` | `kill -9` |
| **Windows** | `netstat` | `taskkill` |

```text
lib/
├── main.dart                     # Application entry point & window setup
├── models/process_info.dart      # Listening port & PID domain model
├── services/process_service.dart # Cross-platform OS port inspection & kill service
├── screens/home_screen.dart      # Search bar, auto-refresh loop & process list
└── widgets/                      # Custom window chrome & list items
```

</details>

<details>
<summary><b>Verification &amp; Release Tagging</b></summary>

```bash
# Run static checks and widget tests
flutter analyze
flutter test

# Push a version tag to trigger .github/workflows/release.yml
git tag v1.1.4
git push origin v1.1.4
```

</details>

---

## Community & License

- Feedback, bug reports, and ideas: [GitHub Issues](https://github.com/caixy-plus/port-process/issues) · [Releases](https://github.com/caixy-plus/port-process/releases)
- Pull requests are welcome! Please run `flutter analyze` and `flutter test` before submitting.

Licensed under the [MIT License](LICENSE).

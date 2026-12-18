<div align="center">

<h1>PortProcess</h1>

<p><strong>基于 Flutter 构建的跨平台桌面端端口与进程管理工具</strong></p>

<p>实时查看本机所有占用端口的进程，支持按端口号、PID 或进程名瞬时检索，并在 macOS、Windows 与 Linux 上一键安全终止占用进程。</p>

<p>
  <a href="https://github.com/caixy-plus/port-process/releases/latest"><img src="https://img.shields.io/github/v/release/caixy-plus/port-process?style=flat-square&label=Release&color=blue" alt="Latest Release" /></a>
  <img src="https://img.shields.io/badge/Platforms-macOS%20%7C%20Windows%20%7C%20Linux-555555?style=flat-square" alt="Platforms" />
  <img src="https://img.shields.io/badge/Stack-Flutter_Desktop-02569B?style=flat-square" alt="Flutter Desktop" />
  <a href="LICENSE"><img src="https://img.shields.io/github/license/caixy-plus/port-process?style=flat-square&label=License" alt="MIT License" /></a>
</p>

<p>
  <a href="README.md">English</a> ·
  <strong>简体中文</strong>
</p>

<p>
  <a href="#核心亮点">核心亮点</a> ·
  <a href="#下载与安装">下载与安装</a> ·
  <a href="#快速上手">快速上手</a> ·
  <a href="#开发者参考">开发者参考</a>
</p>

<br />

<img src="screenshot.png" width="880" alt="PortProcess 桌面端界面" />

</div>

---

## 核心亮点

- **实时监听端口监控** — 自动扫描本机所有绑定端口的活跃进程，并每 5 秒自动刷新列表状态。
- **多维度即时检索** — 支持按端口号、PID 或进程名实时过滤，快速定位冲突端口。
- **一键确认终止进程** — 内置二次确认保护，快速清理失控开发服务器或端口占用进程。
- **系统主题色融合与定制标题栏** — 通过 `system_theme` 跟随系统强调色，并结合 `window_manager` 呈现简洁现代的桌面窗口栏。
- **原生系统命令集成** — 直接调用系统原生工具（macOS `lsof`、Linux `ss`/`netstat`、Windows `netstat`/`taskkill`），无需额外后台服务。

---

## 下载与安装

预编译桌面安装包发布在 [GitHub Releases](https://github.com/caixy-plus/port-process/releases)：

| 平台 | 安装包格式 | 下载入口 |
| :--- | :--- | :--- |
| **macOS** | `.dmg`（`PortProcess-macos.dmg`） | [Latest Release](https://github.com/caixy-plus/port-process/releases/latest) |
| **Windows**（x64） | `.msi`（`PortProcess-windows.msi`） | [Latest Release](https://github.com/caixy-plus/port-process/releases/latest) |
| **Linux**（x64） | 从源码构建 | [快速上手](#快速上手) |

---

## 快速上手

### 从源码运行与构建（`Flutter`、`Dart >= 3.0.0`）

```bash
# 1. 克隆仓库并安装依赖
git clone https://github.com/caixy-plus/port-process.git
cd port-process
flutter pub get

# 2. 开发模式运行
flutter run

# 3. 构建各平台发布产物
flutter build macos --release
flutter build windows --release
flutter build linux --release
```

> [!TIP]
> 从源码构建需要：macOS 配备 Xcode；Windows 配备 Visual Studio 2022（C++ 桌面开发）；Linux 配备 GCC 与 GTK 开发库。

---

## 开发者参考

<details>
<summary><b>各平台系统命令与目录结构</b></summary>

| 平台 | 端口列表命令 | 进程终止命令 |
| :--- | :--- | :--- |
| **macOS** | `lsof` | `kill -9` |
| **Linux** | `ss` / `netstat` | `kill -9` |
| **Windows** | `netstat` | `taskkill` |

```text
lib/
├── main.dart                     # 应用入口与桌面窗口初始化
├── models/process_info.dart      # 端口与进程信息模型
├── services/process_service.dart # 跨平台端口查询与终止服务
├── screens/home_screen.dart      # 搜索栏、定时刷新与进程列表界面
└── widgets/                      # 定制标题栏与列表组件
```

</details>

<details>
<summary><b>测试与发版流水线</b></summary>

```bash
# 静态分析与 Widget 测试
flutter analyze
flutter test

# 推送版本标签触发 .github/workflows/release.yml 自动打包发布
git tag v1.1.4
git push origin v1.1.4
```

</details>

---

## 社区与开源协议

- 问题反馈与功能建议：[GitHub Issues](https://github.com/caixy-plus/port-process/issues) · [Releases](https://github.com/caixy-plus/port-process/releases)
- 欢迎通过 Issue 和 Pull Request 参与贡献；提交前请确保 `flutter analyze` 与 `flutter test` 通过。

基于 [MIT License](LICENSE) 开源。

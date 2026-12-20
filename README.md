# Awesome Rust · LYCO Team Curated

> **实测驱动的商业级 Rust 生态精选清单** — 每条收录均核验 `crates.io` 近 90 天下载量、最新版本、商用许可证（优先 MIT / Apache-2.0 / 0BSD）与真实平台坑点。
>
> 深度调研原文见 [`docs/cross-language-system-api.md`](docs/cross-language-system-api.md)。

---

## 1. 跨平台桌面与系统交互（OS / Desktop Interaction）

### 1.1 窗口、悬浮窗与透明特效
| Crate | 版本 | 近 90 天下载 | License | 适用场景与实测笔记 |
|---|---|---:|---|---|
| [`tao`](https://crates.io/crates/tao) | `0.38.0` | 25.9M | Apache-2.0 | Tauri 窗口底座；原生支持无边框、透明、置顶与 `set_ignore_cursor_events(true)`（桌面歌词鼠标穿透） |
| [`winit`](https://crates.io/crates/winit) | `0.31.0-beta.5` | 23.0M | Apache-2.0 | Rust 底层窗口事件循环标准 |
| [`wry`](https://crates.io/crates/wry) | `0.58.2` | 26.5M | Apache-2.0 OR MIT | 跨平台系统 WebView（`lilyco-webview` 底座） |
| [`window-vibrancy`](https://crates.io/crates/window-vibrancy) | `0.8.1` | 17.9M | Apache-2.0 OR MIT | Windows Mica/Acrylic、macOS Vibrancy 毛玻璃特效 |
| [`smithay-client-toolkit`](https://crates.io/crates/smithay-client-toolkit) | `0.21.1` | 33.3M | MIT | Linux Wayland `wlr-layer-shell` 悬浮窗/歌词条底层基石 |
| [`gtk4-layer-shell`](https://crates.io/crates/gtk4-layer-shell) | `0.9.0` | 192k | MIT | GTK4 Wayland Layer-Shell 封装（注意：旧版 `gtk-layer-shell` 已 **UNMAINTAINED**） |

### 1.2 系统托盘、菜单、快捷键与媒体控制
| Crate | 版本 | 近 90 天下载 | License | 适用场景与实测笔记 |
|---|---|---:|---|---|
| [`muda`](https://crates.io/crates/muda) | `0.22.3` | 30.4M | Apache-2.0 OR MIT | 三端原生菜单（常与 `tray-icon` 配套） |
| [`tray-icon`](https://crates.io/crates/tray-icon) | `0.28.0` | 27.1M | MIT OR Apache-2.0 | 三端系统托盘工业标准（macOS 须在 Thread 0 驱动） |
| [`ksni`](https://crates.io/crates/ksni) | `0.3.9` | 2.0M | Unlicense | 纯 Rust Linux `StatusNotifierItem` 托盘 |
| [`global-hotkey`](https://crates.io/crates/global-hotkey) | `0.11.0` | 4.7M | Apache-2.0 OR MIT | 跨平台全局快捷键（Wayland 下需配合 `ashpd` Portal） |
| [`handy-keys`](https://crates.io/crates/handy-keys) | `0.3.6` | 62.8k | MIT | 轻量跨平台全局快捷键新秀 |
| [`souvlaki`](https://crates.io/crates/souvlaki) | `0.9.3` | 255k | MIT | **三端媒体控制唯一成熟解**：Win SMTC + macOS NowPlaying + Linux MPRIS |

### 1.3 通知、弹窗、剪贴板、外观、防休眠与 Linux Portal
| Crate | 版本 | 近 90 天下载 | License | 适用场景与实测笔记 |
|---|---|---:|---|---|
| [`zbus`](https://crates.io/crates/zbus) | `6.8.0` | 58.1M | MIT | 纯 Rust D-Bus 异步栈，Linux 桌面集成核心 |
| [`arboard`](https://crates.io/crates/arboard) | `3.7.0` | 38.3M | MIT OR Apache-2.0 | 跨平台剪贴板（文本 + 图像）事实标准 |
| [`rfd`](https://crates.io/crates/rfd) | `0.18.0` | 27.6M | MIT | 跨平台原生文件选择器与弹窗 |
| [`ashpd`](https://crates.io/crates/ashpd) | `0.14.3` | 10.8M | MIT | Linux XDG Desktop Portal 纯 Rust 封装（Wayland `GlobalShortcuts` / `Settings` / `FileChooser`） |
| [`notify-rust`](https://crates.io/crates/notify-rust) | `4.19.0` | 10.5M | MIT OR Apache-2.0 | 跨平台系统通知 |
| [`dark-light`](https://crates.io/crates/dark-light) | `3.0.0` | 952k | MIT OR Apache-2.0 | 三端深浅色模式探测 |
| [`keepawake`](https://crates.io/crates/keepawake) | `0.6.1` | 342k | MIT | 播放/下载/推理期间防止系统休眠 |

### 1.4 统一多端系统能力合集（新兴观察）
| 项目 | 版本 | 近 90 天下载 | License | 说明 |
|---|---|---:|---|---|
| [`waterkit`](https://github.com/water-rs/waterkit) (`waterkit-*`) | `0.4.0` | 7k–13.6k / crate | MIT OR Apache-2.0 | 覆盖 **iOS / Android / macOS / Windows / Linux** 的 30+ 模块化系统能力合集（含 `waterkit-hotkey`、`waterkit-audio`、`waterkit-permission`、`waterkit-secret`、`waterkit-build` Android 桥接） |
| [`UniDesktop/SDK` (UDA)](https://github.com/UniDesktop/SDK) | `v0.2.1` (Git) | 未上 crates.io | Apache-2.0 | Linux + Windows 统一桌面 API；其 `SupportLevel::Full/Partial/None` 能力探测与级联降级设计极具借鉴价值（暂缺 macOS 与悬浮窗） |
| [`ashlar-native`](https://github.com/Himasnhu-AT/ashlar) | `0.2.0` | 176 | BSD-3-Clause | 聚合 dialogs/menus/clipboard/power/notifications/secrets 的统一接口探索 |
| [`rust-platform-kit`](https://github.com/MasonRhodesDev/rust-platform-kit) | `0.2.0` | 153 | MIT | 桌面守护进程会话状态与 macOS 隐私权限检测 |

---

## 2. 跨语言互操作与本地 IPC（Cross-Language FFI & IPC）

| Crate | 版本 | 近 90 天下载 | License | 定位与避坑提示 |
|---|---|---:|---|---|
| [`diplomat`](https://crates.io/crates/diplomat) | `0.18.1` | 14.8M | MIT OR Apache-2.0 | ICU4X 出品，零开销单向 FFI 生成（C/C++/JS/WASM/Dart 等） |
| [`uniffi`](https://crates.io/crates/uniffi) | `0.33.0` | 9.8M | MPL-2.0 | Mozilla 出品，Rust → Swift/Kotlin/Python 绑定主力 |
| [`interprocess`](https://crates.io/crates/interprocess) | `2.4.11` | 5.8M | 0BSD OR Apache-2.0 | 跨平台 Unix Socket / Windows Named Pipe（**含 GUI/托盘的跨语言方案首选 Sidecar Daemon + 本地 IPC，规避 macOS Thread-0 崩溃**） |
| [`safer-ffi`](https://crates.io/crates/safer-ffi) | `0.2.0-alpha.1` | 717k | MIT | 内存安全的 C-ABI 导出宏 |
| [`interoptopus`](https://crates.io/crates/interoptopus) | `0.16.8` | 52.8k | MIT | Rust → C/C#/Python FFI 绑定生成 |

---

## 3. AI 工具与全文检索

| Crate | 说明 | License | 链接 |
|---|---|---|---|
| `lmfpd` | Dubias 官方 Rust SDK：基于随机整数分布偏差的大模型 API 指纹检测 | MIT | [crates.io/crates/lmfpd](https://crates.io/crates/lmfpd) · [Ikaleio/dubias](https://github.com/Ikaleio/dubias) |
| `lilyco-search` | LYCO 团队自研全文检索内核：中文 1/2-gram 零漏检 + BM25 归一化 + 可解释精排（算法层 `no_std`） | MIT OR Apache-2.0 | [Lyco-team/lilyco](https://github.com/Lyco-team/lilyco/tree/main/crates/lilyco-search) |

---

## 收录准则
1. **数据说话**：优先校验 `crates.io` 近 90 天下载量、最近实质更新与上游活跃度，不盲信旧博客。
2. **协议干净**：默认优先 MIT / Apache-2.0 / 0BSD / Unlicense，明确标注 MPL/LGPL/GPL 风险。
3. **写明真实坑点**：记录 macOS Thread-0、Wayland Layer-Shell/Portal、Windows MSIX 等官方文档常隐去的一线约束。

<div align="center">
  <img src="assets/icon.png" alt="EndfieldDirectLauncher Logo" width="128" height="128" />
  <h1>EndfieldDirectLauncher</h1>
  <p>绕过《明日方舟：终末地》官方启动器，直接启动 Endfield.exe 进入游戏。</p>
  <p>
    <img src="https://img.shields.io/badge/Rust-18181B?style=flat-square&logo=rust&logoColor=white" alt="Rust" />
    <img src="https://img.shields.io/badge/Windows_x64_%7C_ARM64-18181B?style=flat-square" alt="Windows x64 | ARM64" />
    <img src="https://img.shields.io/badge/MIT-18181B?style=flat-square" alt="MIT" />
  </p>
  <p>
    <a href="README.md">English</a> | <strong>简体中文</strong> | <a href="README.ja-JP.md">日本語</a>
  </p>
  <p>
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/epigraph-en-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="assets/epigraph-en-light.svg" />
      <img src="assets/epigraph-en-light.svg" alt="There's no preordained path where one shall walk, nor predestined fate which one shall suffer." width="720" />
    </picture>
    <br />
    <sub>“从来都不存在预设好的道路，也没有无法改变的命运。” —— 远山</sub>
  </p>
</div>

---

把 `EndfieldDirectLauncher.exe` 放到游戏目录（与 `Endfield.exe` 同一层）双击即可，**不需要**先开鹰角启动器，也不会弹出启动器界面。

## 功能特性

- **直接启动**：跳过鹰角启动器界面，双击即进入游戏。
- **参数透传**：未被启动器占用的参数与环境变量会原样传给游戏，可直接使用 Unity 的 `-popupwindow`、`-force-vulkan` 等参数。
- **Steam 友好**：可作为非 Steam 游戏添加，Steam 状态持续到游戏退出；游戏结束后自动清理 `steam_appid.txt`，避免快捷方式追踪错乱。
- **生命周期受控**：通过 Windows Job 对象绑定临时进程，启动器退出或被强制结束时自动清理。
- **零修改**：不读写、不 Patch 游戏二进制文件、DLL 或游戏资产，也不向游戏进程注入代码。
- **可诊断**：`--console` 实时输出执行流程，滚动日志记录参数、PID 与错误信息。

## 系统架构

### 1. 官方启动校验机制

游戏启动并不校验注册表或启动参数，其防护逻辑封装在游戏目录的 `OneChannelLC.dll`（Launch Check 模块）中。在 SDK 初始化阶段，它会通过 Toolhelp 快照获取父进程映像，并执行**严格的双重校验**：

| 校验项 | 校验规则 | 未通过报错 |
| :--- | :--- | :--- |
| **映像名称** | 文件名必须严格为 `Games.exe`（官方启动助手） | `errorCode: 10100` (`Not found matched name`) |
| **数字签名** | 映像必须带有发行商的有效 Authenticode 签名 | `errorCode: 10101` (`TRUST_E_NOSIGNATURE` / `0x800B0100`) |

任一校验未通过，游戏均会阻断加载并提示「请用官方启动器启动」。

### 2. 父进程欺骗（Parent Process Spoofing）

校验模块仅检查父进程的文件名与数字签名，**不限制父进程所在的路径**。因此，本程序通过无损的父进程欺骗机制完成放行：

```mermaid
graph LR
    A["EndfieldDirectLauncher.exe"] -->|1. 复制官方签名 exe 并挂起| B["%TEMP%\\...\\Games.exe<br/>(CREATE_SUSPENDED)"]
    A -->|2. 指定名义父进程| C["Endfield.exe<br/>(游戏本体)"]
    B -.->|3. 内核向游戏报告该父进程| C
    A -->|4. 绑定生命周期| D["Job Object<br/>(KILL_ON_JOB_CLOSE)"]
    D -.->|崩溃/退出自动清理| B
```

1. **借用合法签名**：从游戏目录就地取材，复制带有官方发行商签名的可执行文件（优先使用 `PlatformProcess.exe`）至 `%TEMP%\EndfieldDirectLauncher\<PID>\Games.exe`；每次启动使用独立目录，避免文件占用冲突。
2. **挂起伪父进程**：以 `CREATE_SUSPENDED` 模式启动该临时副本，不执行其任何代码。
3. **设置父进程属性**：通过 Win32 API `UpdateProcThreadAttribute(PROC_THREAD_ATTRIBUTE_PARENT_PROCESS)`，将挂起的 `Games.exe` 指定为游戏的新建父进程。
4. **拉起游戏本体**：以该属性调用 `CreateProcessW` 启动 `Endfield.exe`，内核向游戏报告的父进程即为带合法签名的 `Games.exe`，顺利通过所有检测。
5. **内核级 Job 守护**：游戏拉起后，将临时进程绑定至带有 `KILL_ON_JOB_CLOSE` 的 Windows Job 对象。启动器退出或被强制结束时，内核会终止占位进程；正常退出时启动器还会删除临时文件。

### 3. 对照实验验证

| 启动方式 / 伪造夹具 | 校验结果 | 游戏最终状态 |
| :--- | :--- | :--- |
| 直接双击 `Endfield.exe` | 报 `errorCode: 10100`（父进程名非 `Games.exe`） | 弹窗报错，拒绝进入 |
| 启动器自身伪造为 `Games.exe` | 报 `errorCode: 10101`（无官方数字签名） | 弹窗报错，拒绝进入 |
| 微软已签名的 `notepad.exe` 改名 | 报 `errorCode: 10101`（签名非游戏发行商） | 弹窗报错，拒绝进入 |
| **本程序（提取同目录下官方签名副本）** | **校验通过 (`code: 0`)** | **正常进入渲染 (`HGCreateSwapchain`)** |

## 仓库结构

```text
EndfieldDirectLauncher/
├── src/main.rs           # 主程序：启动校验绕过、参数解析与进程管理
├── assets/
│   ├── icon.png          # README 图标
│   ├── app.ico           # 可执行文件图标资源
│   ├── extract-icon.py   # 图标处理脚本
│   └── epigraph-en-*.svg # README 题注（明/暗）
├── build.rs              # 编译图标资源
├── Cargo.toml
├── Cargo.lock
├── README.md             # English
├── README.zh-CN.md       # 简体中文
├── README.ja-JP.md       # 日本語
└── LICENSE
```

## 快速开始

### 1. 安装

从仓库 [Releases](../../releases) 下载对应架构的可执行文件：
- **常规 PC (x64)**：下载 `EndfieldDirectLauncher.exe`（或 `EndfieldDirectLauncher-x64.exe`）
- **ARM64 设备 (骁龙 X Elite / Surface 等)**：下载 `EndfieldDirectLauncher-arm64.exe`

将下载的程序放入游戏根目录（即与 `Endfield.exe` 同一级）：

```text
Hypergryph Launcher/games/Endfield Game/
├── Endfield.exe                # 游戏本体
├── EndfieldDirectLauncher.exe  # 👈 放在这里
├── PlatformProcess.exe         # 官方签名助手（本程序借用其签名）
└── ...
```

### 2. 双击直接启动

- 直接双击 `EndfieldDirectLauncher.exe`。
- 首次启动会弹出 UAC 管理员提权确认框（因为游戏本体强制要求管理员权限），确认后直接进入游戏。
- 游戏退出后，启动器会自动完成垃圾清理并安全退出。

> [!TIP]
> **关于游戏更新**：直接启动器不具备游戏下载/补丁更新功能。当游戏提示客户端版本落后时，请先启动一次官方启动器完成热更或下载，更新完毕后继续使用本程序启动。

### 3. Steam 集成

1. 打开 Steam，点击左下角 **添加游戏** → **添加非 Steam 游戏...**。
2. 浏览选中游戏目录中的 `EndfieldDirectLauncher.exe` 并添加。
3. 在 Steam 库中直接点击“开始游戏”，Steam 会持续显示「运行中」直到游戏完全关闭。

> [!NOTE]
> **Steam 库闪退排查（`steam_appid.txt` 问题）**：
> 如果在 Steam 点击启动后状态仅闪烁一下就消失，是因为此前启动游戏时生成了包含官方 AppID 的 `steam_appid.txt` 文件，导致 Steam 跟踪错乱。
> 本程序会在游戏退出时自动清理该文件；若首次遇到此问题，**手动删除游戏目录中的 `steam_appid.txt` 后重新通过 Steam 启动一次**即可恢复正常。

## 命令参考

程序支持命令行调用，并支持将所有非专有参数**无缝透传给游戏（Unity 引擎）**：

```text
EndfieldDirectLauncher.exe [启动器选项] [--] [游戏透传参数...]
```

### 1. 启动器选项

| 参数 | 说明 |
| :--- | :--- |
| *(无参数)* | 默认模式，静默启动（不弹出黑框控制台窗口）。 |
| `--console` | 额外附加一个控制台窗口，实时输出详细执行流程与调试日志。 |
| `--game-dir <目录>` | 指定 `Endfield.exe` 所在的目录路径（支持 `--game-dir=<目录>`）。 |
| `--no-reshade` | 仅本次启动通过环境变量禁用 ReShade，适合使用 MaaEnd 等画面识别工具。 |
| `--env NAME=VALUE` | 给游戏进程设置环境变量，可重复使用；也支持 `--env=NAME=VALUE`。 |
| `--dry-run` | 记录准备使用的命令行和环境变量，不启动游戏。 |
| `--no-popup` | 不显示消息框，适合脚本和无人值守运行。 |
| `-h`, `--help` | 输出英文命令行帮助信息、版本号与参数格式说明。 |
| `--` | 选项终止符，其后跟随的所有参数将原封不动透传给游戏。 |

`--no-reshade` 只影响本次游戏进程，不修改 ReShade 或游戏文件。`--env` 中同名变量以最后一次设置为准。
`--dry-run` 仍要求能找到 `Endfield.exe`，启动器也仍会请求管理员权限；可加 `--console` 查看输出。
错误在没有控制台时默认弹窗，有控制台或指定 `--no-popup` 时只写日志/控制台。

> [!WARNING]
> 启动参数和环境变量覆盖值会写入日志；不要用 `--env` 传递密码等敏感信息。

### 2. 游戏参数透传（Unity 常用参数）

任何未被启动器占用的参数（如单个 `-` 开头的 Unity 参数）均会自动拼接到游戏启动命令行中：

```bash
# 无边框窗口全屏模式
EndfieldDirectLauncher.exe -popupwindow

# 强制使用 DirectX 11 后端（游戏官方默认走 Vulkan）
EndfieldDirectLauncher.exe -force-d3d11

# 显式指定 Vulkan 后端
EndfieldDirectLauncher.exe -force-vulkan

# 自定义分辨率与全屏状态
EndfieldDirectLauncher.exe -screen-width 1920 -screen-height 1080 -screen-fullscreen 0

# 启动器控制台调试并透传参数
EndfieldDirectLauncher.exe --console -- -popupwindow -force-d3d11

# 不启动游戏，检查禁用 ReShade 和游戏参数
EndfieldDirectLauncher.exe --console --dry-run --no-reshade -popupwindow

# 本次启动为游戏设置环境变量
EndfieldDirectLauncher.exe --env FMT=1
```

> [!TIP]
> 在 Steam 库中右键快捷方式 → **属性** → **启动选项** 中，直接填入如 `-popupwindow -force-vulkan`，即可在 Steam 启动时自动生效。
>
> 上游在国服客户端测试时发现，`-force-d3d11` 虽可传入，但游戏可能自行退出；其他后端是否可用取决于游戏版本。

## 常见问题 (FAQ)

### 会修改游戏文件吗？有封号风险吗？
- **零修改**：程序不读写、不 Patch 任何游戏二进制文件、DLL 或游戏资产，也不注入任何代码。
- **免扫描**：启动后仅等待游戏进程句柄，不在后台轮询扫描游戏进程，不会与反作弊系统（ACE）发生扫描冲突。
- *注：绕过官方启动器非官方支持行为，请自行了解并承担风险。*

### 为什么必须请求管理员权限？
游戏本体 `Endfield.exe` 在应用清单中声明了 `requireAdministrator`（以高完整性级别运行）。普通权限进程无法直接拉起高完整性进程（会抛出 Win32 740 错误 `ERROR_ELEVATION_REQUIRED`）。本程序在自身清单中声明管理员权限，使系统在启动前完成一次性提权，确保进程生命周期受控且 Steam 状态能正常维持。

### Steam 库里只闪烁一下就显示已停止？
游戏运行时会在目录中留下记录官方 AppID（`457962`）的 `steam_appid.txt`，导致 Steam 快捷方式的追踪错位。本程序在游戏退出时会**自动清理**该文件。若初次遇到此问题，**手动删除游戏目录中的 `steam_appid.txt` 后重新通过 Steam 启动一次**即可恢复正常。

### Steam 覆盖层为什么无法使用？
由于游戏强制以管理员权限（High Integrity）运行，而 Steam 客户端默认以普通权限运行，Windows 内核安全机制禁止低权限进程向高权限进程注入 DLL（`GameOverlayRenderer64.dll`）。此为系统安全机制限制，建议使用显卡驱动覆盖层（如 NVIDIA `Alt+Z`）或游戏内置截图键。

### 游戏出新版本更新时怎么办？
直接启动器不包含游戏下载与热更模块。当游戏提示客户端版本落后时，请先启动一次官方启动器完成更新，更新完成后再继续使用本程序启动。

### 遇到报错或启动异常如何排查？
程序每次运行都会在 exe 同级目录下追加 `EndfieldDirectLauncher.log`，记录版本、实际收到的参数、毫秒级时间戳、进程 PID 和错误信息。日志达到 1 MiB 时轮转为 `EndfieldDirectLauncher.log.old`（覆盖旧文件）。亦可传入 `--console` 查看实时输出。日志包含参数及环境变量覆盖值，分享前请检查并删除敏感信息。

## 构建验证

### 本地构建

- 环境要求：Rust 工具链（MSVC target）与 Windows 10/11 SDK（需要自带的 `rc.exe` 编译图标资源）。
- 构建命令：
  ```bash
  cargo build --release
  ```
- 编译产物位于 `target/release/EndfieldDirectLauncher.exe`。
- 普通权限下运行测试（PowerShell）：
  ```powershell
  $env:EFDL_TEST_NO_MANIFEST = "1"
  cargo test
  Remove-Item Env:EFDL_TEST_NO_MANIFEST
  ```
  测试构建临时关闭管理员清单以避免 Windows 740 错误；正常构建前请确保已移除该环境变量。

### GitHub 构建来源存证验证 (Attestations)

本项目的 Releases 产物在 GitHub Actions 云端编译时已自动签署构建来源存证，可通过 GitHub CLI 检验防篡改：

```bash
gh attestation verify EndfieldDirectLauncher.exe --repo preca-hoshino/EndfieldDirectLauncher
```

## 已知限制

- **不包含游戏更新**：直接启动器不具备游戏下载与热更功能，客户端版本落后时仍需先启动官方启动器完成更新。
- **仅支持 Windows**：当前仅提供 Windows x64 与 ARM64 构建；程序依赖 Win32 API，未提供 macOS 或 Linux 版本。
- **必须管理员权限**：游戏本体要求高完整性级别运行，启动器也必须以管理员权限启动，无法在普通权限下直接拉起游戏。
- **Steam 覆盖层受限**：受 Windows 完整性级别限制，Steam 覆盖层与 F12 截图可能不可用，可改用显卡驱动覆盖层或游戏内置截图。
- **依赖客户端行为**：绕过机制基于当前游戏客户端的启动校验逻辑，游戏更新后可能需要重新验证或调整实现。

## 许可证

- 本项目源码采用 [MIT 许可证](LICENSE) 开源。
- 项目内置提取的图标及游戏相关资产版权归属 **上海鹰角网络科技有限公司**（Shanghai Hypergryph Network Technology Co., Ltd.）所有。

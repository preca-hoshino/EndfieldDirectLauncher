<div align="center">
  <img src="assets/icon.png" alt="EndfieldDirectLauncher Logo" width="128" height="128" />
  <h1>EndfieldDirectLauncher</h1>
  <p>Bypass the official Arknights: Endfield launcher and start Endfield.exe directly to enter the game.</p>
  <p>
    <img src="https://img.shields.io/badge/Rust-18181B?style=flat-square&logo=rust&logoColor=white" alt="Rust" />
    <img src="https://img.shields.io/badge/Windows_x64_%7C_ARM64-18181B?style=flat-square" alt="Windows x64 | ARM64" />
    <img src="https://img.shields.io/badge/MIT-18181B?style=flat-square" alt="MIT" />
  </p>
  <p>
    <strong>English</strong> | <a href="README.zh-CN.md">简体中文</a> | <a href="README.ja-JP.md">日本語</a>
  </p>
  <p>
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/epigraph-en-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="assets/epigraph-en-light.svg" />
      <img src="assets/epigraph-en-light.svg" alt="There's no preordained path where one shall walk, nor predestined fate which one shall suffer." width="720" />
    </picture>
    <br />
    <sub>“There's no preordained path where one shall walk, nor predestined fate which one shall suffer.” — Gitano</sub>
  </p>
</div>

---

Place `EndfieldDirectLauncher.exe` in the game directory, alongside `Endfield.exe`, and double-click it. You do **not** need to open the Hypergryph launcher first, and no launcher window will appear.

## Features

- **Direct launch**: Skip the Hypergryph launcher UI and enter the game with a double-click.
- **Argument forwarding**: Arguments and environment variables not reserved by the launcher are passed to the game unchanged, so Unity options such as `-popupwindow` and `-force-vulkan` can be used directly.
- **Steam-friendly**: Add it as a non-Steam game and Steam reports the game as running until it closes. `steam_appid.txt` is cleaned up after exit to avoid broken shortcut tracking.
- **Controlled lifetime**: A Windows Job object binds the temporary process, so it is cleaned up when the launcher exits or is forcibly terminated.
- **Zero modification**: The launcher does not read, write, or patch game binaries, DLLs, or assets, and does not inject code into the game process.
- **Diagnostics**: `--console` streams execution details, and the rolling log records arguments, PIDs, and errors.

## Architecture

### 1. Official Launch Verification

The game does not verify the registry or launch arguments. Its protection logic lives in `OneChannelLC.dll` (the Launch Check module) in the game directory. During SDK initialization, it obtains the parent process image through a Toolhelp snapshot and performs a **strict two-part check**:

| Check | Rule | Failure error |
| :--- | :--- | :--- |
| **Image name** | The filename must be exactly `Games.exe` (the official launch helper) | `errorCode: 10100` (`Not found matched name`) |
| **Digital signature** | The image must carry a valid Authenticode signature from the publisher | `errorCode: 10101` (`TRUST_E_NOSIGNATURE` / `0x800B0100`) |

If either check fails, the game blocks loading and displays a message asking the player to start it with the official launcher.

### 2. Parent Process Spoofing

The check only inspects the parent process filename and digital signature; it does **not** restrict the parent process path. This launcher therefore passes the check through lossless parent process spoofing:

```mermaid
graph LR
    A["EndfieldDirectLauncher.exe"] -->|1. Copy signed exe and suspend| B["%TEMP%\\...\\Games.exe<br/>(CREATE_SUSPENDED)"]
    A -->|2. Set nominal parent| C["Endfield.exe<br/>(game executable)"]
    B -.->|3. Kernel reports this parent to the game| C
    A -->|4. Bind lifetime| D["Job Object<br/>(KILL_ON_JOB_CLOSE)"]
    D -.->|Cleanup on crash/exit| B
```

1. **Borrow a valid signature**: Copy a publisher-signed executable from the game directory (prefer `PlatformProcess.exe`) to `%TEMP%\EndfieldDirectLauncher\<PID>\Games.exe`; each launch uses a separate directory to avoid file-lock conflicts.
2. **Suspend the fake parent**: Start the temporary copy with `CREATE_SUSPENDED` and do not execute any of its code.
3. **Set the parent attribute**: Use the Win32 API `UpdateProcThreadAttribute(PROC_THREAD_ATTRIBUTE_PARENT_PROCESS)` to designate the suspended `Games.exe` as the new parent for the game.
4. **Start the game**: Call `CreateProcessW` with that attribute to launch `Endfield.exe`. The kernel reports the legitimately signed `Games.exe` as the parent, so all checks pass.
5. **Kernel-level Job guard**: After the game starts, bind the temporary process to a Windows Job object with `KILL_ON_JOB_CLOSE`. If the launcher exits or is forcibly terminated, the kernel terminates the placeholder process; on normal exit, the launcher also deletes the temporary files.

### 3. Controlled Experiment

| Launch method / forged fixture | Check result | Final game state |
| :--- | :--- | :--- |
| Double-click `Endfield.exe` directly | `errorCode: 10100` (parent name is not `Games.exe`) | Error dialog, game refuses to start |
| Launcher spoofs itself as `Games.exe` | `errorCode: 10101` (no official digital signature) | Error dialog, game refuses to start |
| Rename Microsoft-signed `notepad.exe` | `errorCode: 10101` (signature is not from the game publisher) | Error dialog, game refuses to start |
| **This launcher (copies the official signed file from the same directory)** | **Check passes (`code: 0`)** | **Game renders normally (`HGCreateSwapchain`)** |

## Repository Structure

```text
EndfieldDirectLauncher/
├── src/main.rs           # Main program: launch-check bypass, argument parsing, process management
├── assets/
│   ├── icon.png          # README icon
│   ├── app.ico           # Executable icon resource
│   ├── extract-icon.py   # Icon processing script
│   └── epigraph-en-*.svg # README epigraph (light/dark)
├── build.rs              # Compiles the icon resource
├── Cargo.toml
├── Cargo.lock
├── README.md             # English
├── README.zh-CN.md       # 简体中文
├── README.ja-JP.md       # 日本語
└── LICENSE
```

## Quick Start

### 1. Installation

Download the executable for your architecture from the repository [Releases](../../releases):
- **Standard PC (x64)**: Download `EndfieldDirectLauncher.exe` (or `EndfieldDirectLauncher-x64.exe`).
- **ARM64 devices (Snapdragon X Elite / Surface, etc.)**: Download `EndfieldDirectLauncher-arm64.exe`.

Place the downloaded program in the game root directory (the same level as `Endfield.exe`):

```text
Hypergryph Launcher/games/Endfield Game/
├── Endfield.exe                # Game executable
├── EndfieldDirectLauncher.exe  # 👈 Place it here
├── PlatformProcess.exe         # Official signing helper (its signature is borrowed)
└── ...
```

### 2. Double-click to Launch

- Double-click `EndfieldDirectLauncher.exe`.
- The first launch shows a UAC elevation prompt because the game requires administrator privileges. Confirm it to enter the game.
- After the game exits, the launcher cleans up temporary resources and exits safely.

> [!TIP]
> **Game updates**: The direct launcher does not download the game or install patches. If the game reports an outdated client, start the official launcher once to finish the hot update or download, then continue using this launcher.

### 3. Steam Integration

1. Open Steam and click **Add a Game** → **Add a Non-Steam Game...** in the lower-left corner.
2. Browse to `EndfieldDirectLauncher.exe` in the game directory and add it.
3. Click **Play** in your Steam library. Steam shows the game as running until it closes completely.

> [!NOTE]
> **Steam library status disappears (`steam_appid.txt` issue)**:
> If the status flashes and disappears immediately after launching from Steam, an earlier game launch created a `steam_appid.txt` file containing the official AppID, which confuses Steam's tracking.
> This launcher automatically removes that file when the game exits. If this happens on the first launch, **manually delete `steam_appid.txt` from the game directory and start the game through Steam once more** to restore normal behavior.

## Command Reference

The launcher supports command-line invocation and forwards all non-reserved arguments **seamlessly to the game (Unity engine)**:

```text
EndfieldDirectLauncher.exe [launcher options] [--] [game arguments...]
```

### 1. Launcher Options

| Option | Description |
| :--- | :--- |
| *(no arguments)* | Default mode: launch silently without opening a console window. |
| `--console` | Attach an additional console window and stream detailed execution steps and debug logs in real time. |
| `--game-dir <directory>` | Specify the directory containing `Endfield.exe` (also supports `--game-dir=<directory>`). |
| `--no-reshade` | Disable ReShade for this launch only through an environment variable; useful with image-recognition tools such as MaaEnd. |
| `--env NAME=VALUE` | Set an environment variable for the game process; can be repeated, and `--env=NAME=VALUE` is also supported. |
| `--dry-run` | Record the command line and environment variables that would be used without starting the game. |
| `--no-popup` | Do not show message boxes; suitable for scripts and unattended runs. |
| `-h`, `--help` | Print the English command-line help, version, and argument format. |
| `--` | Option terminator; all following arguments are passed through to the game unchanged. |

`--no-reshade` affects only the current game process and does not modify ReShade or game files. If the same variable is set more than once with `--env`, the last value wins.
`--dry-run` still requires `Endfield.exe` to be found, and the launcher still requests administrator privileges; add `--console` to view the output.
Errors are shown in a message box by default when no console is attached; with a console or `--no-popup`, errors are written only to the log/console.

> [!WARNING]
> Launch arguments and environment variable overrides are written to the log; do not pass passwords or other sensitive information with `--env`.

### 2. Game Argument Forwarding (Common Unity Options)

Any argument not reserved by the launcher (such as a Unity option beginning with a single `-`) is automatically appended to the game's launch command line:

```bash
# Borderless fullscreen window mode
EndfieldDirectLauncher.exe -popupwindow

# Force the DirectX 11 backend (the game officially defaults to Vulkan)
EndfieldDirectLauncher.exe -force-d3d11

# Explicitly select the Vulkan backend
EndfieldDirectLauncher.exe -force-vulkan

# Custom resolution and fullscreen state
EndfieldDirectLauncher.exe -screen-width 1920 -screen-height 1080 -screen-fullscreen 0

# Launcher console diagnostics with argument forwarding
EndfieldDirectLauncher.exe --console -- -popupwindow -force-d3d11

# Check ReShade disabling and game arguments without starting the game
EndfieldDirectLauncher.exe --console --dry-run --no-reshade -popupwindow

# Set an environment variable for this launch
EndfieldDirectLauncher.exe --env FMT=1
```

> [!TIP]
> In the Steam library, right-click the shortcut → **Properties** → **Launch Options** and enter something like `-popupwindow -force-vulkan`; it will take effect automatically when Steam launches the game.
>
> Upstream testing on the Chinese client found that `-force-d3d11` is accepted but the game may exit on its own; availability of other backends depends on the game version.

## Frequently Asked Questions (FAQ)

### Does the launcher modify game files? Is there a risk of account suspension?
- **Zero modification**: The program does not read, write, or patch any game binary, DLL, or game asset, and does not inject any code.
- **No scanning**: After launch, it only waits on the game process handle and does not poll or scan the game process in the background, so it does not conflict with the anti-cheat system (ACE).
- *Note: Bypassing the official launcher is not officially supported. Please understand and accept the risks yourself.*

### Why must it request administrator privileges?
The game executable `Endfield.exe` declares `requireAdministrator` in its application manifest (it runs at a high integrity level). A normal-privilege process cannot directly start a high-integrity process (it would raise Win32 error 740, `ERROR_ELEVATION_REQUIRED`). This program declares administrator privileges in its own manifest, so the system performs a one-time elevation before launch, keeping the process lifetime controlled and Steam status working normally.

### Why does the Steam library show the game as stopped after a brief flash?
While running, the game leaves a `steam_appid.txt` file recording the official AppID (`457962`) in the directory, which misaligns Steam shortcut tracking. This program **automatically removes** that file when the game exits. If you encounter this problem for the first time, **manually delete `steam_appid.txt` from the game directory and start the game through Steam once more** to restore normal behavior.

### Why doesn't the Steam overlay work?
Because the game is forced to run with administrator privileges (High Integrity), while the Steam client runs with normal privileges by default, the Windows kernel security mechanism prevents a lower-privilege process from injecting a DLL (`GameOverlayRenderer64.dll`) into a higher-privilege process. This is a system security limitation; use a graphics-driver overlay (such as NVIDIA `Alt+Z`) or the game's built-in screenshot key instead.

### What should I do when the game receives a new version?
The direct launcher does not include game downloading or hot-update modules. If the game reports an outdated client, start the official launcher once to complete the update, then continue using this launcher.

### How do I troubleshoot errors or launch failures?
Each run appends to `EndfieldDirectLauncher.log` next to the exe, recording the version, actual arguments received, millisecond timestamps, process PIDs, and error information. When the log reaches 1 MiB, it rotates to `EndfieldDirectLauncher.log.old` (overwriting the old file). You can also pass `--console` for live output. The log contains arguments and environment variable overrides; check and remove sensitive information before sharing it.

## Build Verification

### Local Build

- Requirements: Rust toolchain (MSVC target) and the Windows 10/11 SDK (`rc.exe` is needed to compile the icon resource).
- Build command:
  ```bash
  cargo build --release
  ```
- The build output is `target/release/EndfieldDirectLauncher.exe`.
- Run tests without administrator privileges (PowerShell):
  ```powershell
  $env:EFDL_TEST_NO_MANIFEST = "1"
  cargo test
  Remove-Item Env:EFDL_TEST_NO_MANIFEST
  ```
  The test build temporarily disables the administrator manifest to avoid Windows error 740; make sure the environment variable is removed before a normal build.

### GitHub Build Provenance Attestations

Release artifacts for this project are built in GitHub Actions and automatically signed with build provenance attestations. Verify them against tampering with the GitHub CLI:

```bash
gh attestation verify EndfieldDirectLauncher.exe --repo preca-hoshino/EndfieldDirectLauncher
```

## Known Limitations

- **No game updates**: The direct launcher does not download the game or apply hot updates. If the client is outdated, use the official launcher to finish the update first.
- **Windows only**: Only Windows x64 and ARM64 builds are provided. The program depends on Win32 APIs; no macOS or Linux builds are available.
- **Administrator privileges required**: The game requires a high integrity level, so the launcher must also run as administrator and cannot start the game from a normal-privilege process.
- **Limited Steam overlay**: Windows integrity-level restrictions may prevent the Steam overlay and F12 screenshots from working. Use a graphics-driver overlay or the game's built-in screenshot feature instead.
- **Depends on client behavior**: The bypass relies on the current game client's launch verification logic. A game update may require re-validation or implementation changes.

## License

- This project's source code is released under the [MIT License](LICENSE).
- The extracted icon and game-related assets bundled with the project are copyrighted by **Shanghai Hypergryph Network Technology Co., Ltd.**

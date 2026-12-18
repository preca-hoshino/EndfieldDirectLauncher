<div align="center">
  <img src="assets/icon.png" alt="EndfieldDirectLauncher Logo" width="128" height="128" />
  <h1>EndfieldDirectLauncher</h1>
  <p>『アークナイツ：エンドフィールド』公式ランチャーを経由せず、Endfield.exe を直接起動してゲームを開始します。</p>
  <p>
    <img src="https://img.shields.io/badge/Rust-18181B?style=flat-square&logo=rust&logoColor=white" alt="Rust" />
    <img src="https://img.shields.io/badge/Windows_x64_%7C_ARM64-18181B?style=flat-square" alt="Windows x64 | ARM64" />
    <img src="https://img.shields.io/badge/MIT-18181B?style=flat-square" alt="MIT" />
  </p>
  <p>
    <a href="README.md">English</a> | <a href="README.zh-CN.md">简体中文</a> | <strong>日本語</strong>
  </p>
  <p>
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/epigraph-en-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="assets/epigraph-en-light.svg" />
      <img src="assets/epigraph-en-light.svg" alt="There's no preordained path where one shall walk, nor predestined fate which one shall suffer." width="720" />
    </picture>
    <br />
    <sub>“全てが想定通りに進むことはないし、変えられぬ運命というのも存在せぬ。” — ギターノ</sub>
  </p>
</div>

---

`EndfieldDirectLauncher.exe` をゲームディレクトリ（`Endfield.exe` と同じ階層）に配置してダブルクリックするだけです。Hypergryph ランチャーを先に開く必要はなく、ランチャー画面も表示されません。

## 機能

- **直接起動**：Hypergryph ランチャーの画面を飛ばし、ダブルクリックだけでゲームに入れます。
- **引数の転送**：ランチャー専用ではない引数と環境変数をそのままゲームへ渡せるため、Unity の `-popupwindow` や `-force-vulkan` などを直接利用できます。
- **Steam との親和性**：非 Steam ゲームとして追加でき、ゲーム終了まで Steam は実行中と表示します。終了後は `steam_appid.txt` を自動削除し、ショートカットの追跡異常を防ぎます。
- **プロセス寿命の管理**：Windows Job オブジェクトで一時プロセスをバインドし、ランチャーの終了や強制終了時に自動でクリーンアップします。
- **ゲームファイルを変更しない**：ゲームのバイナリ、DLL、アセットを読み書き・パッチせず、ゲームプロセスへのコード注入も行いません。
- **診断機能**：`--console` で実行フローをリアルタイム表示し、ローテーションログに引数、PID、エラーを記録します。

## アーキテクチャ

### 1. 公式ランチャーの起動検証

ゲームはレジストリや起動引数を検証しません。保護ロジックはゲームディレクトリ内の `OneChannelLC.dll`（Launch Check モジュール）に実装されています。SDK の初期化時に Toolhelp スナップショットで親プロセスのイメージを取得し、**厳格な二重チェック**を行います：

| 検証項目 | 検証ルール | 失敗時のエラー |
| :--- | :--- | :--- |
| **イメージ名** | ファイル名が厳密に `Games.exe`（公式起動ヘルパー）であること | `errorCode: 10100` (`Not found matched name`) |
| **デジタル署名** | イメージに発行元の有効な Authenticode 署名があること | `errorCode: 10101` (`TRUST_E_NOSIGNATURE` / `0x800B0100`) |

いずれかの検証に失敗すると、ゲームは読み込みを中断し、公式ランチャーから起動するよう求めるメッセージを表示します。

### 2. 親プロセスの偽装（Parent Process Spoofing）

検証モジュールは親プロセスのファイル名とデジタル署名のみを確認し、**親プロセスのパスは制限しません**。そのため、本プログラムは無損失の親プロセス偽装によって検証を通過します：

```mermaid
graph LR
    A["EndfieldDirectLauncher.exe"] -->|1. 署名済み exe をコピーして一時停止| B["%TEMP%\\...\\Games.exe<br/>(CREATE_SUSPENDED)"]
    A -->|2. 名目上の親を指定| C["Endfield.exe<br/>(ゲーム本体)"]
    B -.->|3. カーネルがゲームに親を報告| C
    A -->|4. 寿命をバインド| D["Job Object<br/>(KILL_ON_JOB_CLOSE)"]
    D -.->|異常終了/終了時にクリーンアップ| B
```

1. **有効な署名を借用**：ゲームディレクトリから発行元の署名付き実行ファイル（`PlatformProcess.exe` を優先）を `%TEMP%\EndfieldDirectLauncher\<PID>\Games.exe` にコピーします。起動ごとに独立したディレクトリを使い、ファイル占有の競合を避けます。
2. **偽の親プロセスを一時停止**：一時コピーを `CREATE_SUSPENDED` で起動し、そのコードは一切実行しません。
3. **親プロセス属性を設定**：Win32 API `UpdateProcThreadAttribute(PROC_THREAD_ATTRIBUTE_PARENT_PROCESS)` を使い、一時停止中の `Games.exe` をゲームの新しい親プロセスに指定します。
4. **ゲーム本体を起動**：その属性を付けて `CreateProcessW` を呼び出し、`Endfield.exe` を起動します。カーネルがゲームに報告する親プロセスは正規署名済みの `Games.exe` になるため、すべての検証を通過します。
5. **カーネルレベルの Job ガード**：ゲーム起動後、一時プロセスを `KILL_ON_JOB_CLOSE` 付きの Windows Job オブジェクトにバインドします。ランチャーが終了または強制終了された場合、カーネルがプレースホルダープロセスを終了します。正常終了時にはランチャーが一時ファイルも削除します。

### 3. 対照実験による検証

| 起動方法 / 偽装フィクスチャ | 検証結果 | ゲームの最終状態 |
| :--- | :--- | :--- |
| `Endfield.exe` を直接ダブルクリック | `errorCode: 10100`（親プロセス名が `Games.exe` ではない） | エラーダイアログを表示し、起動を拒否 |
| ランチャー自身を `Games.exe` に偽装 | `errorCode: 10101`（公式デジタル署名なし） | エラーダイアログを表示し、起動を拒否 |
| Microsoft 署名済みの `notepad.exe` を改名 | `errorCode: 10101`（署名がゲーム発行元ではない） | エラーダイアログを表示し、起動を拒否 |
| **本プログラム（同ディレクトリの公式署名コピーを使用）** | **検証通過 (`code: 0`)** | **正常にレンダリングへ移行 (`HGCreateSwapchain`)** |

## リポジトリ構成

```text
EndfieldDirectLauncher/
├── src/main.rs           # メインプログラム：起動検証の回避、引数解析、プロセス管理
├── assets/
│   ├── icon.png          # README アイコン
│   ├── app.ico           # 実行ファイルのアイコンリソース
│   ├── extract-icon.py   # アイコン処理スクリプト
│   └── epigraph-en-*.svg # README 題注（ライト/ダーク）
├── build.rs              # アイコンリソースのコンパイル
├── Cargo.toml
├── Cargo.lock
├── README.md             # English
├── README.zh-CN.md       # 简体中文
├── README.ja-JP.md       # 日本語
└── LICENSE
```

## クイックスタート

### 1. インストール

リポジトリの [Releases](../../releases) から、アーキテクチャに合った実行ファイルをダウンロードします：
- **一般的な PC (x64)**：`EndfieldDirectLauncher.exe`（または `EndfieldDirectLauncher-x64.exe`）をダウンロード。
- **ARM64 デバイス（Snapdragon X Elite / Surface など）**：`EndfieldDirectLauncher-arm64.exe` をダウンロード。

ダウンロードしたプログラムをゲームのルートディレクトリ（`Endfield.exe` と同じ階層）に配置します：

```text
Hypergryph Launcher/games/Endfield Game/
├── Endfield.exe                # ゲーム本体
├── EndfieldDirectLauncher.exe  # 👈 ここに配置
├── PlatformProcess.exe         # 公式署名ヘルパー（署名を借用）
└── ...
```

### 2. ダブルクリックで起動

- `EndfieldDirectLauncher.exe` をダブルクリックします。
- 初回起動時には UAC の管理者昇格確認が表示されます（ゲーム本体が管理者権限を必須としているため）。確認するとそのままゲームに入ります。
- ゲーム終了後、ランチャーは一時リソースのクリーンアップを自動で行い、安全に終了します。

> [!TIP]
> **ゲームのアップデートについて**：直接ランチャーにはゲームのダウンロードやパッチ適用機能はありません。クライアントが古いと表示された場合は、公式ランチャーを一度起動してホットアップデートまたはダウンロードを完了してから、本プログラムで起動を続けてください。

### 3. Steam 連携

1. Steam を開き、左下の **ゲームを追加** → **非 Steam ゲームを追加...** をクリックします。
2. ゲームディレクトリ内の `EndfieldDirectLauncher.exe` を選択して追加します。
3. Steam ライブラリで **プレイ** をクリックします。ゲームが完全に終了するまで、Steam は「実行中」と表示します。

> [!NOTE]
> **Steam ライブラリの状態が消える場合（`steam_appid.txt` の問題）**：
> Steam から起動した直後に状態が一瞬だけ表示されて消える場合、以前のゲーム起動で公式 AppID を含む `steam_appid.txt` が生成され、Steam の追跡が乱れている可能性があります。
> 本プログラムはゲーム終了時にこのファイルを自動削除します。初回起動で問題が発生した場合は、**ゲームディレクトリ内の `steam_appid.txt` を手動で削除し、Steam からもう一度起動**すると正常に戻ります。

## コマンドリファレンス

プログラムはコマンドラインからの起動に対応し、ランチャー専用ではないすべての引数を**そのままゲーム（Unity エンジン）へ転送**します：

```text
EndfieldDirectLauncher.exe [ランチャーオプション] [--] [ゲームへ渡す引数...]
```

### 1. ランチャーオプション

| オプション | 説明 |
| :--- | :--- |
| *(引数なし)* | デフォルトモード。コンソールウィンドウを開かずに静かに起動します。 |
| `--console` | コンソールウィンドウを追加し、詳細な実行フローとデバッグログをリアルタイムで出力します。 |
| `--game-dir <ディレクトリ>` | `Endfield.exe` があるディレクトリを指定します（`--game-dir=<ディレクトリ>` も可）。 |
| `--no-reshade` | 今回の起動に限り、環境変数で ReShade を無効化します。MaaEnd などの画像認識ツールを使う場合に適しています。 |
| `--env NAME=VALUE` | ゲームプロセスに環境変数を設定します。複数回指定でき、`--env=NAME=VALUE` も可。 |
| `--dry-run` | 使用予定のコマンドラインと環境変数を記録し、ゲームは起動しません。 |
| `--no-popup` | メッセージボックスを表示しません。スクリプトや無人実行に適しています。 |
| `-h`, `--help` | 英語のコマンドラインヘルプ、バージョン、引数形式を出力します。 |
| `--` | オプション終端。以降の引数はすべてそのままゲームへ渡されます。 |

`--no-reshade` は今回のゲームプロセスにのみ影響し、ReShade やゲームファイルは変更しません。`--env` で同じ変数を複数回指定した場合、最後の設定が優先されます。
`--dry-run` でも `Endfield.exe` が見つかる必要があり、ランチャーは管理者権限を要求します。`--console` を付けると出力を確認できます。
コンソールがない場合、エラーは既定でメッセージボックスに表示されます。コンソールがある場合、または `--no-popup` を指定した場合は、ログ/コンソールにのみ書き込まれます。

> [!WARNING]
> 起動引数と環境変数の上書き値はログに記録されます。パスワードなどの機密情報を `--env` で渡さないでください。

### 2. ゲーム引数の転送（一般的な Unity 引数）

ランチャーが使用しない引数（先頭が単一の `-` の Unity 引数など）は、自動的にゲームの起動コマンドラインへ追加されます：

```bash
# ボーダーレスウィンドウの全画面モード
EndfieldDirectLauncher.exe -popupwindow

# DirectX 11 バックエンドを強制（ゲーム公式の既定は Vulkan）
EndfieldDirectLauncher.exe -force-d3d11

# Vulkan バックエンドを明示的に指定
EndfieldDirectLauncher.exe -force-vulkan

# 解像度と全画面状態をカスタマイズ
EndfieldDirectLauncher.exe -screen-width 1920 -screen-height 1080 -screen-fullscreen 0

# ランチャーのコンソールでデバッグし、引数も転送
EndfieldDirectLauncher.exe --console -- -popupwindow -force-d3d11

# ゲームを起動せず、ReShade の無効化とゲーム引数を確認
EndfieldDirectLauncher.exe --console --dry-run --no-reshade -popupwindow

# 今回の起動用に環境変数を設定
EndfieldDirectLauncher.exe --env FMT=1
```

> [!TIP]
> Steam ライブラリでショートカットを右クリック → **プロパティ** → **起動オプション** に `-popupwindow -force-vulkan` などを直接入力すると、Steam からの起動時に自動で適用されます。
>
> 上流プロジェクトが中国版クライアントで検証したところ、`-force-d3d11` は渡せますがゲームが勝手に終了する場合があります。他のバックエンドが使えるかどうかはゲームのバージョンによります。

## よくある質問 (FAQ)

### ゲームファイルは変更されますか？アカウント停止のリスクはありますか？
- **変更なし**：プログラムはゲームのバイナリ、DLL、アセットを読み書き・パッチせず、コードの注入も行いません。
- **スキャンなし**：起動後はゲームプロセスのハンドルを待つだけで、バックグラウンドでゲームプロセスをポーリングしたりスキャンしたりしないため、アンチチート（ACE）とのスキャン競合は発生しません。
- *注：公式ランチャーの回避は公式サポート外の行為です。内容を理解したうえで、ご自身の責任でご利用ください。*

### なぜ管理者権限が必要なのですか？
ゲーム本体 `Endfield.exe` はアプリケーションマニフェストで `requireAdministrator` を宣言しています（高整合性レベルで実行されます）。通常権限のプロセスから高整合性プロセスを直接起動することはできません（Win32 エラー 740 `ERROR_ELEVATION_REQUIRED` が発生します）。本プログラムは自身のマニフェストで管理者権限を宣言し、起動前に一度だけ昇格を完了させることで、プロセスの寿命管理と Steam 状態の維持を可能にします。

### Steam ライブラリで一瞬だけ表示されて「停止」になるのはなぜですか？
ゲームの実行中、ディレクトリには公式 AppID（`457962`）を記録した `steam_appid.txt` が残り、Steam ショートカットの追跡がずれます。本プログラムはゲーム終了時にこのファイルを**自動削除**します。初回にこの問題が発生した場合は、**ゲームディレクトリ内の `steam_appid.txt` を手動で削除し、Steam からもう一度起動**すると正常に戻ります。

### Steam オーバーレイが使えないのはなぜですか？
ゲームは管理者権限（High Integrity）で強制的に実行され、Steam クライアントは既定で通常権限で実行されます。Windows カーネルのセキュリティ機構により、低権限プロセスから高権限プロセスへ DLL（`GameOverlayRenderer64.dll`）を注入することはできません。これはシステムのセキュリティ制限によるものです。グラフィックスドライバーのオーバーレイ（NVIDIA の `Alt+Z` など）やゲーム内蔵のスクリーンショットキーをご利用ください。

### ゲームの新バージョンが配信された場合はどうすればよいですか？
直接ランチャーにはゲームのダウンロードやホットアップデート機能はありません。クライアントが古いと表示された場合は、公式ランチャーを一度起動してアップデートを完了してから、本プログラムでの起動を続けてください。

### エラーや起動異常はどのように調査すればよいですか？
実行のたびに、exe と同じディレクトリの `EndfieldDirectLauncher.log` に、バージョン、実際に受け取った引数、ミリ秒単位のタイムスタンプ、プロセス PID、エラー情報が追記されます。ログが 1 MiB に達すると `EndfieldDirectLauncher.log.old` にローテーションされ、古いファイルが上書きされます。`--console` を渡すとリアルタイム出力も確認できます。ログには引数と環境変数の上書き値が含まれるため、共有する前に機密情報を確認して削除してください。

## ビルド検証

### ローカルビルド

- 必要な環境：Rust ツールチェーン（MSVC ターゲット）と Windows 10/11 SDK（アイコンリソースのコンパイルに同梱の `rc.exe` が必要）。
- ビルドコマンド：
  ```bash
  cargo build --release
  ```
- ビルド成果物は `target/release/EndfieldDirectLauncher.exe` にあります。
- 管理者権限なしでテストを実行（PowerShell）：
  ```powershell
  $env:EFDL_TEST_NO_MANIFEST = "1"
  cargo test
  Remove-Item Env:EFDL_TEST_NO_MANIFEST
  ```
  テスト用ビルドでは Windows エラー 740 を避けるため、管理者マニフェストを一時的に無効にします。通常のビルド前に、この環境変数が削除されていることを確認してください。

### GitHub ビルド来歴証明 (Attestations)

本プロジェクトの Releases 成果物は GitHub Actions でクラウドビルドされ、改ざん検証用のビルド来歴証明が自動署名されます。GitHub CLI で検証できます：

```bash
gh attestation verify EndfieldDirectLauncher.exe --repo preca-hoshino/EndfieldDirectLauncher
```

## 既知の制限

- **ゲーム更新は含まない**：直接ランチャーにはゲームのダウンロードやホットアップデート機能がありません。クライアントが古い場合は、先に公式ランチャーでアップデートを完了してください。
- **Windows のみ**：現在は Windows x64 と ARM64 のビルドのみを提供しています。プログラムは Win32 API に依存しており、macOS や Linux 版はありません。
- **管理者権限が必須**：ゲーム本体が高整合性レベルを要求するため、ランチャーも管理者権限で起動する必要があり、通常権限のプロセスからゲームを直接起動することはできません。
- **Steam オーバーレイの制限**：Windows の整合性レベル制限により、Steam オーバーレイや F12 のスクリーンショットが使えない場合があります。グラフィックスドライバーのオーバーレイやゲーム内蔵のスクリーンショット機能をご利用ください。
- **クライアントの動作に依存**：回避機構は現在のゲームクライアントの起動検証ロジックに基づいています。ゲームのアップデート後には再検証や実装の調整が必要になる場合があります。

## ライセンス

- 本プロジェクトのソースコードは [MIT ライセンス](LICENSE) で公開されています。
- プロジェクトに含まれる抽出済みアイコンおよびゲーム関連アセットの著作権は **Shanghai Hypergryph Network Technology Co., Ltd.（上海鹰角网络科技有限公司）** に帰属します。

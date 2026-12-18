---
name: opentouryo-dev-environment
description: "OpenTouryo のアプリを開発する Windows の開発機の、セットアップと利用。入れるソフトウェア（Visual Studio・WSL2・Rancher Desktop・Git・GitHub CLI など）と確かめ方、関連リポジトリの場所の環境変数（OpenTouryo の RepoPaths の Register-RepoPaths.ps1・OT_OTR_PATH・OT_LSOD_PATH など）、開発機で使えるツール（OpenTouryo の root/files/tools の Services の bat・Monitor、LocalServicesOnDocker の tools の Show-Services など）と、止まったサービス・コンテナの起こし方。開発機を用意するとき、環境変数を登録するとき、DB のコンテナ・aspnet_state・Rancher Desktop が止まったとき、開発機の状態を確かめるときに使う。"
license: MIT
metadata:
  author: OpenTouryoProject
  version: "0.1.0"
---
<!-- 2026-12-15 作成（#22 の 35 回目の後・作者の指示）。入れるものは、作者の開発機（Windows Server 2025・VS Community 2026 18.12・.NET SDK 11.0.100・Rancher Desktop 1.25・WSL 3.0.5）の実物と、
     既存のスキル（setup-build の VS Build Tools と .NET SDK、setup-db の Docker、test-e2e-web の Edge・IIS Express、test-e2e-desktop の FlaUI）の前提から書いた。
     winget の ID は、作者の開発機の winget list で確かめたものだけを書いた。ツールは OpenTouryo の develop（d4c714c5）の root/files/tools と、LocalServicesOnDocker の tools の実物から書いた。 -->

# 開発環境のセットアップと利用

OpenTouryo のアプリを作る**開発機（Windows）**を用意し、日々使う。プロジェクトを作る手順（新規立ち上げ）は `opentouryo-project-setup`、
ローカルの DB を立てる手順は `opentouryo-project-setup-db`。ここは、その前提になる**マシンの側**だけを扱う。

- **マシン全体に残る変更**（ソフトウェアの導入・環境変数・サービスの起動の種類・Docker のネットワーク）は、`SETUP-CHANGES.md` に記録する（AGENTS.md）。
- **入れる・設定を変える前に、人に聞く**。管理者の権限が要る操作（サービス・Windows の機能）は、人が行う。

## 1. 入れるソフトウェア

まず、入っているかを**確かめ方**の列で見る。無いものだけを入れる（入れ方は winget か、各製品の配布元）。

### 要るもの

| ソフトウェア | 何に使うか | 確かめ方 | winget の ID |
| --- | --- | --- | --- |
| Visual Studio（作業負荷「ASP.NET と Web 開発」「.NET デスクトップ開発」） | net48 のビルド（msbuild。非 SDK の csproj）・IIS Express・.NET SDK | `vswhere -products * -include packages`（作業負荷 `NetWeb`・`ManagedDesktop`） | `Microsoft.VisualStudio.Community` |
| .NET SDK（net10.0 を組める版） | net10.0 のビルド・テスト（`dotnet build`・`dotnet test`） | `dotnet --list-sdks` | （Visual Studio と一緒に入る） |
| IIS Express | net48 の Web の実行・E2E | `"$env:ProgramFiles\IIS Express\iisexpress.exe"` がある | （Visual Studio と一緒に入る） |
| WSL2 | Rancher Desktop の土台 | `wsl --version`・`wsl -l -v` | — |
| Rancher Desktop | Docker（LocalServicesOnDocker の DB） | `rdctl version`・`docker version` | `SUSE.RancherDesktop` |
| Git | ソースの管理 | `git --version` | `Git.Git` |
| GitHub CLI | PR・Issue・push の資格情報 | `gh --version`・`gh auth status` | `GitHub.cli` |
| Microsoft Edge | Web の E2E（Playwright は Edge のチャネルを使う。`opentouryo-test-e2e-web`） | 入っている（Windows の標準） | `Microsoft.Edge` |
| SQL Server のクライアント（ODBC Driver・`sqlcmd`） | DB の件数・状態の確かめ | `sqlcmd -?` | `Microsoft.msodbcsql.17` |

- **msbuild は PATH に無い**ことがある。`vswhere -latest -find 'MSBuild\**\Bin\MSBuild.exe'` で場所を引く（`vswhere` は `${env:ProgramFiles(x86)}\Microsoft Visual Studio\Installer\`）。
- **Visual Studio を入れない**なら、VS Build Tools と .NET SDK を入れる（`opentouryo-project-setup-build`）。IIS Express は別に要る。
- **ASP.NET State Service（`aspnet_state`）**：net48 の Web で、`Web.config` の `sessionState` が `StateServer` のとき要る（.NET Framework に入っている）。`Get-Service aspnet_state` で確かめる。起動の種類を変えるのは管理者（人）。

### あるとよいもの

| 種類 | 例 | 何に使うか | winget の ID |
| --- | --- | --- | --- |
| エディタ | VS Code・サクラエディタ | 設定・文書の編集 | `Microsoft.VisualStudioCode`・`sakura-editor.sakura` |
| 差分 | WinMerge | 設定・生成物の比べ | （ID は `winget search WinMerge` で確かめる） |
| Git の GUI | TortoiseGit | 履歴・差分を見る | `TortoiseGit.TortoiseGit` |
| Markdown | EZ Markdown・MarkText（VS Code のプレビューでもよい） | 仕様・決定記録・スキルを読む・書く | （`winget search` で確かめる） |
| PowerShell 7 | `pwsh` | 無くてもよい（OpenTouryo のツールは Windows PowerShell 5.1 で動く） | （`winget search PowerShell` で確かめる） |
| クラウド | Azure PowerShell | Azure を使うプロジェクト | — |
| SPA・スクリプト | Node.js（Vite＋React＋TypeScript など）・Flutter・Python | SPA の画面・道具のスクリプトを作るプロジェクト | （`winget search` で確かめる） |
| コーディング エージェント | Claude Code・GitHub Copilot | スキルを使う | `Anthropic.ClaudeCode`（Copilot は VS・VS Code の拡張） |
| 入れ方の道具 | winget | 上の ID で入れる | （Windows の標準） |

- **ID を推測で書かない・打たない。** 表に ID の無いものは、`winget search <名前>` の結果を人に見せて選んでもらう。

## 2. 関連リポジトリの場所（環境変数）

OpenTouryo（本体）・LocalServicesOnDocker・汎用認証サイトなどの場所は、**リポジトリごとのユーザーの環境変数**で引く（OpenTouryo #652）。
ツールとスキルは、**フルパスを書かず、環境変数で引く**（例：`%OT_OTR_PATH%\root\files\tools`）。

| 環境変数 | リポジトリ | 既定の場所（雛形） |
| --- | --- | --- |
| `OT_OTR_PATH` | OpenTouryo | `C:\OpenTouryo` |
| `OT_MPAS_PATH` | MultiPurposeAuthSite | `C:\MultiPurposeAuthSite` |
| `OT_LSOD_PATH` | LocalServicesOnDocker | `C:\LocalServicesOnDocker` |
| `OT_OTRWIKI_PATH`・`OT_OTRDOC_PATH` | OpenTouryo.wiki・OpenTouryoDocuments | `C:\OpenTouryo.wiki`・`C:\OpenTouryoDocuments` |

登録は、OpenTouryo の **`root\files\tools\PowerShell\RepoPaths`** で行う（一覧の一次情報は同じフォルダの `_RepoPaths.csv`）。

```powershell
cd <OpenTouryo>\root\files\tools\PowerShell\RepoPaths
.\Register-RepoPaths.ps1                          # どうなるかを見るだけ（何も変えない）
Copy-Item .\_RepoPaths.csv .\RepoPaths.csv        # 手元の配置が既定と違うときだけ。写して DefaultPath を直す（雛形は直さない）
.\Register-RepoPaths.ps1 -Apply                   # 登録する（フォルダが無い行は登録しない）
```

- **登録した後は、コンソール・Visual Studio・エージェントを開き直す**（開いているプロセスには反映されない）。
- 見る：`[Environment]::GetEnvironmentVariable('OT_OTR_PATH', 'User')`。**環境変数が無いとき、場所を推測で探さない**（人に聞くか、登録してもらう）。
- `RepoPaths` と次節の `Monitor`・`rancher_desktop-reboot.bat` は、**OpenTouryo の develop にだけある**（リリースの版〔03-20 まで〕には無い。要るなら develop を clone する）。

## 3. 開発機で使えるツール

### OpenTouryo の `root\files\tools\Services`（サービスを起こす・止める）

リリースの版（03-20 まで）は `root\files\bat` にある（`aspnet_state`・`sqlsvr-xe` の bat だけ）。develop で `tools\Services` に移った。

| bat | すること | 注意 |
| --- | --- | --- |
| `aspnet_state-stat.bat`・`aspnet_state-stop.bat` | `net start` / `net stop aspnet_state` | 管理者の権限が要る |
| `rancher_desktop-reboot.bat` | Rancher Desktop を終わらせて（`rdctl shutdown`・WSL の終了）起こし直し、バックエンドの準備を待つ | **`Start-Process` で別の窓に起動する**（標準入力を渡すと、中の `timeout` が待たずに抜け、強制終了に進む）。終わりの `pause` で窓が残る |
| `sqlsvr-xe-stat.bat`・`sqlsvr-xe-stop.bat` | ネイティブの SQL Server（`MSSQLSERVER`）を起こす・止める | Docker の DB ではない。管理者の権限が要る |

### OpenTouryo の `root\files\tools\PowerShell\Monitor`（状態を見る。何も変えない）

- `Check-Containers.ps1`：コンテナの一覧（`-All` で停止中も、`-Stats` で CPU・メモリ、`-Watch <秒>` で更新）。
- `SystemMonitor.ps1`：CPU・メモリと上位のプロセス（`-Interval`・`-Top`）。
- 実行ポリシーで止められたら `powershell -ExecutionPolicy Bypass -File .\<名前>.ps1`。使い方は同じ場所の `PowerShell\README.md`。

### LocalServicesOnDocker の `tools`（DB のコンテナ）

| スクリプト | すること | データ |
| --- | --- | --- |
| **`Show-Services.ps1 <サービス> -NoPause`** | 状態・DB の準備・localhost への到達を表示する（**読み取り専用**） | 変えない |
| `Start-Services.ps1` | `docker compose up -d`。準備できないコンテナは**自動で作り直す** | **消えうる** |
| `Reboot-Services.ps1` | 既定は `docker compose restart`。`-Recreate`・`-BufferPoolMB` やコンテナが無いときは作り直す | **消えうる** |
| `Stop-Services.ps1` | `docker compose down` | **消える** |

- **DB は永続のボリュームを使わない**（作り直すと、手で足したデータベース・表が消える）。取得・起動・データの扱いは `opentouryo-project-setup-db`。
- **手で足したデータがある DB では、`Start`・`Reboot`・`Stop` を使わない**。状態は `Show-Services.ps1` で見る。

## 4. 止まったときの起こし方（データを消さない順）

1. **DB に繋がらない**：`Show-Services.ps1 <サービス> -NoPause` → コンテナが止まっていれば **`docker start <コンテナ>`**（作り直さない）→ 件数を確かめる。
   - コンテナの再起動の方針は `restart: "no"`（LocalServicesOnDocker の compose）。**Rancher Desktop・マシンの再起動の後は止まっている**。
2. **Docker の CLI も繋がらない**：Rancher Desktop が動いていなければ、`rancher_desktop-reboot.bat` を `Start-Process` で起動 → `docker version` が通るまで待つ → 1 へ。
3. **net48 の Web がログインの先で落ちる**（`StateServer`）：`aspnet_state` が止まっていれば `aspnet_state-stat.bat`（管理者）。
4. **空きメモリが減った・カーネルのページプールが数 GB ある**：Windows Forms の E2E（UIA）の流しで `ShellExperienceHost` のハンドルが溜まる（実測：E2E の間だけ約 176 個/分、1 日で約 7 万個・約 6 GB）。E2E が流れていないことを確かめて `Stop-Process -Name ShellExperienceHost -Force`（Windows が起こし直し、メモリは戻る）。
5. 10 分で戻らない・コンテナや DB が無い：**人に上げて止まる**（作り直さない）。

## やってはいけないこと

- **場所・ID・パスを推測で書く・打つ**（環境変数・`winget search`・人に聞く）
- **手で足したデータのある DB を、`docker compose` や `Start`・`Reboot`・`Stop-Services.ps1` で作り直す**
- **`rancher_desktop-reboot.bat` に標準入力を渡して流す**（`timeout` が抜けて強制終了に進む）
- **人に聞かずに、ソフトウェアを入れる・環境変数やサービスの設定を変える**（入れたら `SETUP-CHANGES.md` に記録する）

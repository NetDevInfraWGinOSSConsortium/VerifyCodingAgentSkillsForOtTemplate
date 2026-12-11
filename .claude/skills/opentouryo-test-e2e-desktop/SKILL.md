---
name: opentouryo-test-e2e-desktop
description: "OpenTouryo のリッチ クライアント（Windows Forms・net48。3 層 C/S の WSClientWin_sample で実測）の画面の E2E テストを、NUnit と FlaUI（UIA3）で書く。テストのプロジェクト（<クライアントのプロジェクト名>.E2ETests）、ホスト（IIS Express）・要求を数える中継・クライアントの exe の起動と停止、AutomationId での探し方、UIA での操作と読み取り（ComboBox・DataGridView・PostMessage・PrintWindow）、条件の待ち、予期しないダイアログ、揺れの要因、画面の側に要る作り、Red の落ち方を扱う。テスト先行（TESTING.md）で、Windows Forms の画面の振る舞いを確かめるテストを先に書くときに使う。E2E / 画面のテスト / FlaUI / UI オートメーション / Windows Forms の E2ETests を伴う作業のときに使う。"
---

# 画面の E2E テスト（Windows Forms・FlaUI）

画面の振る舞い（トリガー → 画面の状態・メッセージ・ボタンの活性）を、**実際に起動した exe を UI オートメーション（UIA）で外から操作して**確かめる。
Web の E2E（`opentouryo-test-e2e-web`）の Windows Forms 版である。B層の振る舞いは B層のテスト（`opentouryo-test-layer-b`）で確かめ、E2E では繰り返さない。

**実測の範囲：Windows Forms（net48）の 3 層 C/S（`WSClientWin_sample` ＋ ホスト `ASPNETWebService`〔IIS Express〕）。FlaUI 5.0.0・UIA3。**
画面の数・拡大率の違う 2 つの環境（2 画面で拡大率が違うもの／1 画面・100%・リモート デスクトップ）で通した。

## 構成（固定）

| 項目 | 決まり |
| --- | --- |
| テストのプロジェクト | **`<クライアントのプロジェクト名>.E2ETests`**（クライアントのフォルダの隣。**net48・SDK 形式の csproj。sln には加えない**：Web の E2E と同じ理由） |
| パッケージ | `NUnit` 4.6.1・`NUnit3TestAdapter` 6.3.0・`Microsoft.NET.Test.Sdk` 18.10.1・**`FlaUI.Core` 5.0.0・`FlaUI.UIA3` 5.0.0**（実測）。データの準備に `Microsoft.Data.SqlClient`（Web の E2E と同じ版と、足している依存） |
| 参照 | **クライアントのプロジェクトも OpenTouryo の DLL も参照しない**（外から操作するだけ）。csproj は `references/snippets.md` |
| 根拠 | `[Basis("<仕様の ID>")]`。属性は `QualityAttributes.cs`（B層のテストと同じ形。名前空間だけ変える） |
| 組み立て | **テストはクライアントもホストも組まない。** 先に msbuild（`-restore -nr:false`）で組む。テストのプロジェクトも組んでから `dotnet test <csproj> --no-build` |
| クラスの分け方 | 1 件ごとにクライアントを起動するので遅い（実測 89 件で 21〜40 分）。**1 回の流しが 2 分ほどになるよう、クラス・`--filter` で分けられる大きさ**にする |

## アプリの起動と停止

3 つのプロセスを扱う。**止めるのは、テスト自身が起動した `Process`（PID を覚えたもの）だけ。名前（`iisexpress`・クライアントの exe 名）で探して止めない**（ほかの作業のプロセスを止めない）。骨格は `references/snippets.md`。

| プロセス | 起動 | 待ち合わせ | 停止 |
| --- | --- | --- | --- |
| **ホスト**（`ASPNETWebService`） | `[SetUpFixture]` の `[OneTimeSetUp]` で 1 回。`iisexpress.exe /path:"<Web.config のあるフォルダ>" /port:<固定> /clr:v4.0`（`UseShellExecute = false`。**`OT_RESOURCE_ROOT` を `EnvironmentVariables` に明示で入れる**）。**起動の前にポートが使われていたら失敗させる**（古いホストが 200 を返して古いビルドに通る） | **`GET /test`**（基盤の `FxController` の疎通テスト）が 200 を返すまで（上限 3 分） | `[OneTimeTearDown]` で `Kill()` の後に `WaitForExit` |
| **中継**（テストが持つ `HttpListener`） | 同じ `[OneTimeSetUp]`。ホストへ転送し、**受信の件数・応答を返し終えた件数を数える**。応答を止める時間（`HoldMs`）を持つ | ポートが使われていたら失敗 | `[OneTimeTearDown]` |
| **クライアント**（exe） | **各テストの `[SetUp]` で起動**（窓・入力・状態を持ち越さない）。`Process.Start`（`WorkingDirectory` = exe のフォルダ。`OT_RESOURCE_ROOT` を環境変数に入れる）。**FlaUI の `Application.Launch` は使わない**（後始末を自分の PID だけにするため） | 窓を AutomationId で条件の待ち（下） | `[TearDown]`：自分の PID の窓を全部 `Close()` → 5 秒で終わらなければ**その PID だけ `Kill`** |

- **ポート**は固定にし、同じリポジトリの Web の E2E と分ける（実測 8095・8096。Web は 8090・8091）。`HttpListener` は `http://localhost:<port>/` なら管理者権限なしで受けられた。
- **クライアントの通信を中継に通す**：E2E 用のサービス論理名（`protocol="5"`。`TMProtocolDefinition2.xml` の `url` を中継の `/WebAPIControllerForFx` に向けたもの）を足し、
  ホスト側の名前解決（`%OT_RESOURCE_ROOT%\Xml\TMInProcessDefinition.xml`）にも同じ論理名を足す（`opentouryo-transmission`）。**通常の論理名の URL は変えない。**
  クライアントがテストのときだけその論理名を使うよう、**既定の論理名を環境変数で替えられる作り**にする（実装の決定。テストは起動時に環境変数を渡す）。
- **初期画面までの順**（スプラッシュ → ログイン → 画面）で、**窓を出現順で取らず、AutomationId の窓を条件で待って取る**。
  初期表示がサーバを呼ぶ画面は、**起動から初期表示までに中継の完了件数が増えたこと**を確かめて返す
  （クライアントが B層を InProcess でも呼べる構成だと、中継を通らなくても一覧が出てしまう。それを落とす）。

## 要素の探し方

- **AutomationId = コントロールの `Name`**（実測：Form・`Button`・`TextBox`・`Label`・`ComboBox`・`DataGridView`・`Panel` で一致）。
  **名前で探す。表示の文字・位置・順序で探さない。** 画面に要素の名前が無ければ**テスト仕様で決め**、実装（段 4）が付ける。
- 窓：`automation.GetDesktop().FindFirstChild(cf => cf.ByProcessId(pid).And(cf.ByAutomationId("<Form の Name>")))` を条件の待ちで取る。
- **窓が出た後も、子の要素が UIA に出るまで遅れがある。** 子を探す補助は**全体を上限つき（10 秒・100 ms 間隔）で探し直し**、無ければ `Assert.Fail("要素が無い：<名前>")` で落とす（`NullReferenceException` で落とさない）。

## 操作と読み取り（実測）

| すること | 使うもの | 実測で分かったこと |
| --- | --- | --- |
| 文字の入力 | **`ValuePattern.SetValue`**。入れた後に読んで確かめる | `TextChanged` が起きる。キーの模擬で 1 文字ずつ打たない |
| ボタンを押す | **`InvokePattern.Invoke()`** | 同期呼び出しの画面では、**呼び出しの間ブロックし、UIA の読み取り（`IsEnabled` など）も塞がる**。非活性への `Invoke` は `ElementNotEnabledException` |
| ドロップダウンの選択（`DropDownList`） | **ExpandCollapse で開く → 子の `ListItem`（表示の文字が一致）へ `SelectionItem.Select()` → 閉じる** | `AsComboBox().Select`・`Items`・`Value.SetValue`・矢印キーは選択を起こさない。**`Expand()` は間欠的に無視される**（呼んでも Collapsed・ListItem 0 件。2 回目で開く）→ **開くまで呼び直す**（1.5 秒ずつ・上限 10 秒。`ExpandRetry`）。**開閉で、マウスの下の項目が選択として確定しうる** → 選択の読みは開く前にし、開閉の前後で選択が変わらないことを確かめる |
| 一覧（`DataGridView`）を読む | **列見出し**：Table パターンの `ColumnHeaders` の `Name`。**行**：子のうち役割が行（`ROLE_SYSTEM_ROW`・名前「行 N」）の **LegacyIAccessible の `Value`**（`;` 区切りの全セル。NULL は `(Null)`） | `AsDataGridView()` は NullReference、Grid の `GetItem` は ElementNotAvailable で**使えない**。読みは try で囲む（`PropertyNotSupported` を投げる子がある）。セルの `STATE_SYSTEM_READONLY`・`SELECTED` が読める。**列数と `;` の数が合わない行は失敗にする** |
| 列見出しを選ぶ・送信中の 2 回目を押す | **`PostMessage`（`WM_LBUTTONDOWN`・`UP`）でハンドルの窓のクライアント座標を押す** | 見出しの `Invoke` は `ColumnHeaderMouseClick` を起こさない。実マウス（`Mouse.Click`）は**ほかの窓に隠れると届かない**。メッセージは隠れても届き、UI が塞がっていてもキューに積まれ、非活性のコントロールには反応しない |
| Enter（仕様がキー操作を決めているとき） | **`PostMessage`（`WM_KEYDOWN`・`WM_KEYUP`・`VK_RETURN`）** | 前面・フォーカスに頼らない。メッセージ ループを通るので、既定ボタン（`AcceptButton`）の処理も起こる（取られていないことを確かめられる） |
| 描画の色（行の強調など） | **`PrintWindow`（`PW_CLIENTONLY`＋`PW_RENDERFULLCONTENT`）でコントロール自身に描かせ、範囲の最頻の色を比べる**（相対。色は決め打ちしない） | 隠れていても自分の描画が写る。選択行は灰色になる → **選択行が無いこと**と、**点の窓が自分のプロセスのそのコントロールかその子であること**（Win32 の `WindowFromPoint`。**呼ぶ間だけスレッドの DPI を per-monitor にする**）を Assert で確かめてから写す。**UIA の `FromPoint` は使わない**（2 画面・拡大率の違う環境で、どの点でも別プロセス〔csrss〕を返した） |

- **マウス・キーの模擬は、仕様がキー操作・見出しの選択を決めているときだけ**（それも `PostMessage`）。ほかは UIA のパターン。**前面・フォーカスに頼らない操作を第一にする。**

## 待ち

- **`Thread.Sleep` を使わない。** 待ちは `FlaUI.Core.Tools.Retry`（上限つき）か、**`Assert.That(() => …, Is.….After(<ms>, 100))`**（時間切れが Assert の失敗になり、Red の落ち方が読める）。
- **サーバを呼ぶ操作**：操作の前に中継の完了件数 `n` を読む → 操作 → **完了件数が `n + 1`** を待つ → 期待する最終の状態を待つ。
  **サーバを呼ばない操作**（検証エラー・範囲外の入力など）には件数の待ちを当てない。押す前と違う最終の状態（メッセージの行など）を待つ。
- **送信中の 2 回目の操作**：中継で応答を止め（`HoldMs`）、1 回目を `PostMessage` で押す → 受信件数 `n + 1` を待つ → **同じく 2 回目を押す（押す前の `IsEnabled` は読めない：塞がっている）** →
  止めを外す → 最終の状態を待つ → **固定で 1 回だけ 2 秒待つ**（積まれた 2 回目が後で処理されて送られるのを見る）→ 受信・完了が `n + 1` のまま。
  画面の側は「非活性にする → 呼ぶ → 活性に戻す」だけでは足りない（積まれた 2 回目が活性に戻った後に処理される）。
- **「何も起きない」の確かめ**だけ、固定の時間を 1 回だけ待つ（2 秒。前後で受信件数と画面が変わらない）。回数を増やして揺れを隠さない。
- **押す前の表示と期待が同じになる確かめは作らない**（古い画面を見て通る）。押す前を別の状態にしておく。
- 上限：操作の後 10 秒、窓の出現 30 秒、ホストの起動 3 分。**時間切れで 1 件だけ落ちたら、流し直して確かめてから判断する。**

## 予期しないダイアログ・後始末・データ

- **操作の後に、自分のプロセスのモーダルのダイアログ（クラス `#32770`）が出ていないか確かめ、出ていたら本文を読んで失敗させる**
  （基盤のエラー画面が出ると、後続が全部「要素が無い」で落ちて原因が見えない）。`[TearDown]` でも閉じてから終える。
- **データ**：Web の E2E と同じ（`opentouryo-test-e2e-web`「データの準備と後始末」）。接続文字列は**ホストの `Web.config` の `connectionStrings`**（`XDocument`）から読む。
  **`[TearDown]` で、クライアントを終えてからデータを消す。** 日付の範囲は、B層のテスト・Web の E2E と年を分ける。
- 条件なしの一覧を読むケースは、受注などを足すほかのテスト（B層・Web の E2E）と**並行して流さない**（年を分けても先頭ページを押し出し合う）。

## 揺れの要因（環境）

- **流している間、人がデスクトップを操作しない**（窓の前面・フォーカス・マウス・打鍵が重なる。入力欄に余分な文字が入る形の揺れが出た）。流しの前後を人に知らせる。
- **画面のロック・窓の最小化の間は、UIA も写し取りも読めない。** 席を離れてよいがロックしない（リモート デスクトップなら、その窓を最小化・切断しない）。
- 画面の数・拡大率で座標がずれる（上の `WindowFromPoint` の DPI）。環境を移したら、色の比べと点の確かめを測り直す。
- ほかの E2E・組み立て（IIS Express・ポート・CPU の奪い合い）と重ねない。
- 揺れたら、**仕様の期待の行で落ちたか**を先に見る（完了件数の Assert などは期待の流れの中の行）。調べていない失敗を「揺れ」と片付けない（未分類として記録し、流して確かめる）。

## 画面の側に要る作り（テスト仕様で決め、段 4 で作る）

- 要素の名前は接頭辞で：**`btn`・`cbb`・`lbx`・`rbn`・`pbx`・`cbx` は基盤がイベントを自動で結線する**（`opentouryo-layer-p-winforms-event`）。結線させたいボタンだけ `btn` にし、ドロップダウンは `ddl` など結線の対象外の接頭辞にする。
- ドロップダウンは `DropDownList`。一覧は**表示する行が一度に見える高さ**にし、表示の後に `ClearSelection()`・`CurrentCell = null`（選択色が色の比べに混ざる）。
- **列見出しの選択は `ColumnHeaderMouseClick` でなく `DataGridView` の `MouseDown`・`MouseUp` の対で判断し、処理は `BeginInvoke` で回す**
  （ハンドラの中で再束縛すると、次のクリックの `ColumnHeaderMouseClick` が起きないことがあった）。**列の境界の押下（前後 6 px・幅が変わったドラッグ）は選択にしない。**
- Enter で動く入力欄は、既定ボタン（`AcceptButton`）に Enter を取られないようにする。

## Red の落ち方（`TESTING.md` 段 2）

段 2 は、**画面を開ける最小の土台（要素なし）**を置き、ケースが**Assert（要素が無い・期待の値・完了件数）で落ちる**ことを見る。
窓が出ない・ホストが起動しない・予期しないダイアログで落ちるのは Red ではない（先に直す）。

## 実行

```powershell
MSBuild.exe <クライアントの csproj> -restore -nr:false   # ホストの csproj も同じ
MSBuild.exe <クライアント>.E2ETests\<クライアント>.E2ETests.csproj -restore -nr:false
dotnet test <クライアント>.E2ETests\<クライアント>.E2ETests.csproj --no-build --filter "FullyQualifiedName~<クラス名>"
```

- **対話のデスクトップのセッションで流す**（サービス・ロック中・切断中のセッションでは窓を操作できない）。
- クラスごとに別のコマンドで流し、件数の合計を確かめる（1 回で全部を流さない）。

## やってはいけないこと

- **Green の段でテスト（期待値・`[Basis]`・Assert）を書き換えて通す**
- **名前でプロセスを探して止める** — 自分で起動した PID だけ
- **実マウス・キーの模擬（`Mouse.Click`・`Keyboard.Type`）に頼る** — 隠れ・前面・フォーカスで揺れる
- **B層の抽出条件・計算を E2E で網羅する** — B層のテストで確かめる

---
name: opentouryo-test-e2e-desktop
description: "OpenTouryo のリッチ クライアント（Windows Forms・net48。3 層 C/S の WSClientWin_sample で実測）の画面の E2E テストを、NUnit と FlaUI（UIA3）で書く。テストのプロジェクト（<クライアントのプロジェクト名>.E2ETests）、ホスト（IIS Express）・要求を数える中継・クライアントの exe の起動と停止、AutomationId での探し方、UIA での操作と読み取り（ComboBox・DataGridView・PostMessage・PrintWindow）、条件の待ち、確認の MessageBox・予期しないダイアログ、Form の遷移と復帰、揺れの要因、画面の側に要る作り、Red の落ち方を扱う。テスト先行（TESTING.md）で、Windows Forms の画面の振る舞いを確かめるテストを先に書くときに使う。E2E / 画面のテスト / FlaUI / UI オートメーション / Windows Forms の E2ETests を伴う作業のときに使う。"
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
| クラスの分け方 | 1 件ごとに起動するので遅い（実測 132 件で約 36 分）。**1 回の流しが 2 分ほどになるよう、`--filter` で分けられる大きさ**にする |

## アプリの起動と停止

3 つのプロセスを扱う。**止めるのは、テスト自身が起動した `Process`（PID を覚えたもの）だけ。名前（`iisexpress`・クライアントの exe 名）で探して止めない**（ほかの作業のプロセスを止めない）。骨格は `references/snippets.md`。

| プロセス | 起動 | 待ち合わせ | 停止 |
| --- | --- | --- | --- |
| **ホスト**（`ASPNETWebService`） | `[OneTimeSetUp]`（`[SetUpFixture]`）で 1 回。`iisexpress.exe /path:"<Web.config のフォルダ>" /port:<固定> /clr:v4.0`（**`OT_RESOURCE_ROOT` を明示で渡す**）。**ポートが使用中なら失敗させる**（古いホストに通る） | **`GET /test`** が 200（上限 3 分） | `Kill()` → `WaitForExit` |
| **中継**（`HttpListener`） | 同じ所。ホストへ転送し、**受信・B層の応答を受けた（`Responded`）・返し終えた（完了）件数を数える**。応答を止める `HoldMs` を持つ | ポートが使用中なら失敗 | `[OneTimeTearDown]` |
| **クライアント**（exe） | **各テストの `[SetUp]` で `Process.Start`**（`WorkingDirectory` = exe のフォルダ・`OT_RESOURCE_ROOT`）。FlaUI の `Application.Launch` は使わない | 窓を AutomationId で待つ | 窓を `Close()` → 5 秒で終わらなければ**その PID だけ `Kill`** |

- **ポート**は固定にし、同じリポジトリの Web の E2E と分ける（実測 8095・8096。Web は 8090・8091）。`HttpListener` は `http://localhost:<port>/` なら管理者権限なしで受けられた。
- **クライアントの通信を中継に通す**：E2E 用のサービス論理名（`protocol="5"`。`TMProtocolDefinition2.xml` の `url` を中継の `/WebAPIControllerForFx` に向けたもの）を足し、
  ホスト側の名前解決（`%OT_RESOURCE_ROOT%\Xml\TMInProcessDefinition.xml`）にも同じ論理名を足す（`opentouryo-transmission`）。**通常の論理名の URL は変えない。**
  クライアントがテストのときだけその論理名を使うよう、**既定の論理名を環境変数で替えられる作り**にする（実装の決定。テストは起動時に環境変数を渡す）。
- **初期画面までの順**（スプラッシュ → ログイン → 画面）で、**窓を出現順で取らず、AutomationId の窓を条件で待って取る**。
  初期表示がサーバを呼ぶ画面は、**起動から初期表示までに中継の完了件数が増えたこと**を確かめて返す
  （クライアントが B層を InProcess でも呼べる構成だと、中継を通らなくても一覧が出てしまう。それを落とす）。

## 要素の探し方

- **AutomationId = コントロールの `Name`**（Form・各コントロールで一致）。
  **名前で探す。表示の文字・位置・順序で探さない。** 画面に要素の名前が無ければ**テスト仕様で決め**、実装（段 4）が付ける。
- **窓が出た後も、子の要素が UIA に出るまで遅れがある。** 子を探す補助は**上限つき（10 秒）で探し直し**、無ければ「要素が無い：<名前>」で落とす（`snippets.md` の `C(id)`）。

## 操作と読み取り（実測）

| すること | 使うもの | 実測で分かったこと |
| --- | --- | --- |
| 文字の入力 | **`ValuePattern.SetValue`**。入れた後に読んで確かめる | `TextChanged` が起きる。キーの模擬で 1 文字ずつ打たない |
| ボタンを押す | **`InvokePattern.Invoke()`**。窓が閉じるボタンは**別スレッドで出して戻りを待たない**（`InvokeAsync`）。**ダイアログを出すボタンは `PostMessage` で押す** | 同期呼び出しの画面では、**呼び出しの間ブロックし、UIA の読み取り（`IsEnabled` など）も塞がる**。非活性への `Invoke` は `ElementNotEnabledException` |
| ドロップダウンの選択（`DropDownList`） | **ExpandCollapse で開く → 子の `ListItem`（表示の文字が一致）へ `SelectionItem.Select()` → 閉じる** | `AsComboBox().Select`・`Value.SetValue`・矢印キーは選択を起こさない。**`Expand()` は間欠的に無視される → 開くまで呼び直す**（`ExpandRetry`）。開閉でマウスの下の項目が確定しうる → 開閉の前後で選択が変わらないことを確かめる |
| 一覧（`DataGridView`）を読む | **列見出し**：Table パターンの `ColumnHeaders` の `Name`。**行**：役割が行（`ROLE_SYSTEM_ROW`・名前「行 N」）の子の **LegacyIAccessible の `Value`**（`;` 区切り。NULL は `(Null)`） | `AsDataGridView()`・Grid の `GetItem` は使えない。読みは try で囲む。**列数と `;` の数が合わない行は失敗にする** |
| 列見出し・リンクの文字・送信中の 2 回目を押す | **`PostMessage`（`WM_LBUTTONDOWN`・`UP`）でハンドルの窓のクライアント座標を押す** | 見出しの `Invoke` は `ColumnHeaderMouseClick` を起こさない。実マウスは隠れると届かない。メッセージは隠れても届き、塞がっていても積まれ、非活性には反応しない |
| Enter（仕様がキー操作を決めているとき） | **`PostMessage`（`WM_KEYDOWN`・`WM_KEYUP`・`VK_RETURN`）** | 前面・フォーカスに頼らない。既定ボタン（`AcceptButton`）の処理も起こる |
| 描画の色（行の強調など） | **`PrintWindow`（`PW_CLIENTONLY`＋`PW_RENDERFULLCONTENT`）で描かせ、範囲の最頻の色を比べる**（相対） | 隠れていても写る。写す前に**選択行が無いこと**と、**点の窓が自分のそのコントロールであること**（Win32 の `WindowFromPoint`・呼ぶ間だけ per-monitor DPI）を確かめる |

- **マウス・キーの模擬は、仕様がキー操作・見出しの選択を決めているときだけ**（それも `PostMessage`）。ほかは UIA のパターン。**前面・フォーカスに頼らない操作を第一にする。**
- 編集できる `DataGridView`・値の確定・2 回目の選択は `references/inputs-and-grids.md`（読めない所は目で見る確認。作りは変えない）。

## 待ち

- **`Thread.Sleep` を使わない。** 待ちは `FlaUI.Core.Tools.Retry`（上限つき）か、**`Assert.That(() => …, Is.….After(<ms>, 100))`**（時間切れが Assert の失敗になり、Red の落ち方が読める）。
- **サーバを呼ぶ操作**：操作の前に中継の完了件数 `n` を読む → 操作 → **完了件数が `n + 1`** を待つ → 期待する最終の状態を待つ。
  **サーバを呼ばない操作**（検証エラー・範囲外の入力など）には件数の待ちを当てない。押す前と違う最終の状態（メッセージの行など）を待つ。
- **送信中の 2 回目の操作**：`HoldMs` で応答を止め、1 回目を `PostMessage` で押す → 受信 `n + 1` を待つ → **2 回目も押す（`IsEnabled` は読めない）** →
  止めを外す → 最終の状態 → **固定で 1 回だけ 2 秒待つ** → 受信・完了が `n + 1` のまま（「非活性 → 呼ぶ → 活性」だけの画面は、積まれた 2 回目で落ちる）。
  **窓が残る道にだけ当てる**（窓を閉じる遷移では 2 回目が捨てられ、抑止を外しても落ちない）。
- **B層の処理の後・応答の前に DB を変える**：`Responded` が `n + 1` になるのを待ち、完了件数が増えていないことを確かめてから変える。固定の時間で待たない（`references/dialogs-and-navigation.md`）。
- **「何も起きない」の確かめ**だけ、固定の時間を 1 回だけ待つ（2 秒。前後で受信件数と画面が変わらない）。回数を増やして揺れを隠さない。
- **押す前の表示と期待が同じになる確かめは作らない**（古い画面を見て通る）。押す前を別の状態にしておく。
- 上限：操作の後 10 秒、窓の出現 30 秒、ホストの起動 3 分。**時間切れで 1 件だけ落ちたら、流し直して確かめてから判断する。**

## ダイアログ（MessageBox）

コードと実測の表は `references/dialogs-and-navigation.md`。

- **自分のプロセスの最上位の窓ごとに、子孫からクラス `#32770` を探す。** MessageBox は主窓の子孫に出る（**デスクトップ直下だけを探すと拾えず、黙って通る**）。本文は `Text`（`65535`）の `Name`。
- **予期しないダイアログ**：操作の後に毎回確かめ、出ていたら本文で失敗させる（基盤のエラー画面）。**要素が見つからないときも、出ていればその本文で落とす**（出ている間は主窓が無効）。`[TearDown]` は「いいえ」で閉じてから終える。
- **期待するダイアログ**（確認）は、出す操作の補助の中だけ：`PostMessage` で押す → 待つ → 本文を比べる → ボタンを **AutomationId（OK `1`・キャンセル `2`・はい `6`・いいえ `7`。`Close` は除く）** で押す → 閉じるのを待つ。

## 画面の遷移と復帰（Form の切り替え）

- **窓は遷移の後に AutomationId で取り直す**（キャッシュしない）。操作できる窓（`IsOffscreen == false`・`IsEnabled`）だけを見る。
- 待ちは、遷移先の窓 → 完了件数 → **遷移先の読み込みの終わりの印** → 遷移元の窓が無い。復帰は、**遷移の前と違う状態**にしておくか、復帰した一覧にだけ出る知らせを期待に入れる。手順は `references/dialogs-and-navigation.md`。

## 後始末・データ

- **データ**：Web の E2E と同じ（`opentouryo-test-e2e-web`「データの準備と後始末」）。接続文字列は**ホストの `Web.config` の `connectionStrings`**（`XDocument`）から読む。
  **`[TearDown]` で、クライアントを終えてからデータを消す。** 日付の範囲は、B層のテスト・Web の E2E と年を分ける。
- 条件なしの一覧を読むケースは、受注などを足すほかのテスト（B層・Web の E2E）と**並行して流さない**（年を分けても先頭ページを押し出し合う）。

## 揺れの要因（環境）

- **流している間、人がデスクトップを操作しない**（入力欄に余分な文字が入った。RDP の復帰・再接続の直後も遅れた）。流しの前後を人に知らせる。
- **RDP の切断・RDP の窓の最小化では止まらないが、約 2.4 倍遅くなる**（実測：1 件 11.6 秒 → 28 秒）。長い流しは窓を出して待つ。
- 流すと `ShellExperienceHost` のハンドルが溜まり、減らない。空きメモリが減ったら `opentouryo-dev-environment` 4 節。
- 画面の数・拡大率で座標がずれる（上の `WindowFromPoint` の DPI）。環境を移したら、色の比べと点の確かめを測り直す。
- ほかの E2E・組み立て（IIS Express・ポート・CPU の奪い合い）と重ねない。
- 揺れたら、**仕様の期待の行（完了件数の Assert を含む）で落ちたか**を先に見る。調べていない失敗を「揺れ」と片付けない（未分類で記録し、流し直す）。

## 画面の側に要る作り（テスト仕様で決め、段 4 で作る）

- 要素の名前は接頭辞で：**`btn`・`cbb`・`lbx`・`rbn`・`pbx`・`cbx` は基盤がイベントを自動で結線する**（`opentouryo-layer-p-winforms-event`）。結線させたいボタンだけ `btn` にし、ドロップダウンは `ddl` など結線の対象外の接頭辞にする。
- ドロップダウンは `DropDownList`。一覧は**表示する行が一度に見える高さ**にし、表示の後に `ClearSelection()`・`CurrentCell = null`（選択色が色の比べに混ざる）。
- **列見出しの選択は `MouseDown`・`MouseUp` の対で判断し、処理は `BeginInvoke` で回す**（`ColumnHeaderMouseClick` は再束縛の後に起きないことがあった）。列の境界（前後 6 px・幅が変わったドラッグ）は選択にしない。
- Enter で動く入力欄は、既定ボタン（`AcceptButton`）に Enter を取られないようにする。
- **確認の `MessageBox` はボタンの UOC の中で出してよい**（E2E は `PostMessage` で押す。`references/dialogs-and-navigation.md`）。テストの都合で `BeginInvoke` へ遅らせない。
- 一覧から詳細へ行く列は `DataGridViewLinkColumn`（`CellContentClick`）。**E2E はリンクの文字の上を `PostMessage` で押す**（右寄せの列は右端寄り。点は実画面で測る）。

## Red の落ち方（`TESTING.md` 段 2）

段 2 は、**画面を開ける最小の土台（要素なし）**を置き、ケースが**Assert（要素が無い・期待の値・完了件数）で落ちる**ことを見る。
窓が出ない・ホストが起動しない・予期しないダイアログで落ちるのは Red ではない（先に直す）。

## 実行

```powershell
MSBuild.exe <クライアントの csproj> -restore -nr:false   # ホストの csproj も同じ
MSBuild.exe <クライアント>.E2ETests\<クライアント>.E2ETests.csproj -restore -nr:false
dotnet test <クライアント>.E2ETests\<クライアント>.E2ETests.csproj --no-build --filter "FullyQualifiedName~<クラス名>"
```

- **対話のデスクトップのセッションで、窓を出して流す**（サービスのセッションでは操作できない。ロックは未実測なので避ける）。
- クラスごとに別のコマンドで流し、件数の合計を確かめる（1 回で全部を流さない）。

## やってはいけないこと

- **Green の段でテスト（期待値・`[Basis]`・Assert）を書き換えて通す**
- **名前でプロセスを探して止める** — 自分で起動した PID だけ
- **実マウス・キーの模擬（`Mouse.Click`・`Keyboard.Type`）に頼る** — 隠れ・前面・フォーカスで揺れる
- **B層の抽出条件・計算を E2E で網羅する** — B層のテストで確かめる

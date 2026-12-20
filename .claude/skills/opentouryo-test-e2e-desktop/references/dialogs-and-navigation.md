# 期待するダイアログと画面の遷移（Windows Forms の画面の E2E・FlaUI）

`SKILL.md` の「ダイアログ」「画面の遷移と復帰」から参照される。実測（`WSClientWin_sample`・net48・FlaUI 5.0.0〔UIA3〕・
Windows Server 2025 のリモート デスクトップのセッション）で動いた形を、名前だけ一般にしたもの。`<…>` は導入先で置き換える。
骨格（`ClientApp`・`CountingProxy`・`C(id)`）は `snippets.md`。

## MessageBox の UIA での見え方（実測）

| 見るもの | 実測 |
| --- | --- |
| 出る所 | **デスクトップ直下の子に出ない。所有する窓（その時の主窓）の子孫に出る**（`MessageBox.Show` にオーナーを渡しても渡さなくても同じ）。デスクトップ直下を `ByProcessId` ＋ `ByClassName("#32770")` で探すと 0 件 |
| 窓 | クラス `#32770`。`Name` は表題（`MessageBox.Show` の第 2 引数。仕様に無ければ期待にしない） |
| 本文 | 子孫の `ControlType.Text`（AutomationId `65535`）の `Name`。改行・文言はそのまま |
| ボタン | `ControlType.Button`・`Invoke` に対応。**AutomationId：OK = `1`・キャンセル = `2`・はい = `6`・いいえ = `7`**。表示の文字（「はい(Y)」）は言語で変わるので使わない |
| ほかの子孫 | **実クライアントでは、タイトル バーの `Button`（AutomationId `Close`）**・`Image`（`20`。アイコン）・`TitleBar` も出る（別プロセスの PowerShell の MessageBox では `Close` は出なかった）。**ボタンを数えるときは `Close` を除く** |
| 出ている間 | 主窓は `IsEnabled == false`。UIA の読み取りは通る（メッセージ ループが回っている） |
| UIA の Invoke の中で出したとき | **閉じるまで、そのプロセスへの UIA の読みが時間切れ（`Operation timed out`）になる**（ボタンの `Invoke` を、UI スレッドの `MessageBox` が呼び出しの途中のまま塞ぐ）。ダイアログは出ているのに探せない → ボタンを `PostMessage` で押す（下。作りは変えない） |

.NET の `System.Windows.Automation`（UIA2 の管理 API）では、同じボタンが `Pane` 扱いで Invoke に対応しなかった。FlaUI の UIA3 を使う。

## 探す・待つ・押す（`ClientApp` に足す）

```csharp
/// <summary>自分のプロセスの MessageBox（#32770）。最上位の窓ごとに子孫から探す。無ければ null</summary>
public AutomationElement FindDialog()
{
    try
    {
        foreach (var top in Auto.GetDesktop().FindAllChildren(cf => cf.ByProcessId(Pid)))
        {
            try
            {
                if (top.Properties.ClassName.ValueOrDefault == "#32770") return top;
                var d = top.FindFirstDescendant(cf => cf.ByClassName("#32770"));
                if (d != null) return d;
            }
            catch (Exception) { }
        }
    }
    catch (Exception) { }
    return null;
}

public static string DialogText(AutomationElement dlg)
{
    try { return string.Join(" ", dlg.FindAllDescendants(cf => cf.ByControlType(ControlType.Text)).Select(t => t.Properties.Name.ValueOrDefault)); }
    catch (Exception) { return null; }
}

/// <summary>予期しないダイアログの「表題：本文」。無ければ null</summary>
public string UnexpectedDialog()
{ var d = FindDialog(); return d == null ? null : (d.Name ?? "") + "：" + DialogText(d); }

public void AssertNoDialog()
{ string d = UnexpectedDialog(); if (d != null) Assert.Fail("予期しないダイアログが出ている：" + d); }

public AutomationElement WaitDialog(int ms = 10000)
{
    AutomationElement d = null;
    Assert.That(() => (d = FindDialog()) != null, Is.True.After(ms, 100), "期待するダイアログが出ない");
    return d;
}

public static void PressDialogButton(AutomationElement dlg, string buttonId)
{
    var b = dlg.FindFirstDescendant(cf => cf.ByAutomationId(buttonId));
    Assert.That(b, Is.Not.Null, "要素が無い：ダイアログのボタン " + buttonId);
    b.Patterns.Invoke.Pattern.Invoke();
}

/// <summary>操作できる窓（AutomationId が一致し、IsOffscreen でなく IsEnabled）。無ければ null</summary>
public Window UsableWindow(string automationId)
{
    try
    {
        foreach (var e in Auto.GetDesktop().FindAllChildren(cf => cf.ByProcessId(Pid).And(cf.ByAutomationId(automationId))))
        {
            try { if (!e.Properties.IsOffscreen.ValueOrDefault && e.IsEnabled) return e.AsWindow(); } catch (Exception) { }
        }
    }
    catch (Exception) { }
    return null;
}
```

- **`Dispose`（`[TearDown]`）は、`FindDialog()` が出ていれば「いいえ」（`7`。OK だけなら `1`）を押してから窓を閉じる**（モーダルの間は主窓の `Close()` が効かない。閉じなければ 5 秒でその PID だけ `Kill`）。
- **`C(id)` で要素が見つからないときは、`UnexpectedDialog()` を読み、出ていればその本文で失敗にする**（MessageBox の間は主窓が無効で `UsableWindow` が null になり、「要素が無い」で落ちて原因が見えなくなる）。
  状態を待つ間（`Assert.That(() => …).After`）も、待ちの条件の中でダイアログを見て、出ていればそこで失敗にしてよい。

## 期待するダイアログ（確認の MessageBox）を開いて閉じる補助

期待するダイアログを出す操作は、この補助の中だけで扱う。ほかの操作の後は毎回 `AssertNoDialog()`。

```csharp
/// <summary>確認を出すボタンを押し、本文とボタンを確かめ、はい／いいえを押す</summary>
protected void Confirm(string buttonId, string expectedText, bool yes)
{
    int n = Proxy.Completed;
    Ui.InvokeAsync(C(buttonId));                          // 戻りを待たない・読まない（後で窓が閉じて例外になりうる）
    var dlg = App.WaitDialog();
    Assert.That(ClientApp.DialogText(dlg), Is.EqualTo(expectedText), "確認ダイアログの本文");
    var buttons = dlg.FindAllDescendants(cf => cf.ByControlType(ControlType.Button))
        .Select(b => b.Properties.AutomationId.ValueOrDefault ?? "").Where(x => x != "Close").OrderBy(x => x).ToList();
    Assert.That(buttons, Is.EqualTo(new List<string> { "6", "7" }), "確認ダイアログのボタン（はい = 6・いいえ = 7）");   // Close を除いて、ちょうどと比べる
    ClientApp.PressDialogButton(dlg, yes ? "6" : "7");
    Assert.That(() => App.FindDialog() == null, Is.True.After(10000, 100), "確認ダイアログが閉じない");   // 閉じる前に次を読まない
    if (yes) Assert.That(() => Proxy.Completed, Is.GreaterThanOrEqualTo(n + 1).After(15000, 100), "中継の完了件数が増えない");
    else { Thread.Sleep(2000); Assert.That(Proxy.Completed, Is.EqualTo(n), "取り消したのに、サーバが呼ばれた"); }   // 「何も起きない」の確かめ（固定 1 回）
}
```

- **確認が二重に出る不具合**は、補助の後の `AssertNoDialog()` で落ちる（閉じた後にもう 1 つ出た）。
- 数えの確かめ：確認を `YesNoCancel` に壊すと、ボタンが `{2, 6, 7}` になり落ちる。

### 確認を出すボタンは `PostMessage` で押す（作りは変えない）

ボタンの UOC の中で `MessageBox.Show` を呼ぶ画面を UIA の `Invoke` で押すと、`Invoke` が確認を閉じるまで戻らず、ダイアログが読めない（上の表）。
**ボタンの窓へ `WM_LBUTTONDOWN`・`WM_LBUTTONUP` を `PostMessage` して押す**と、確認を読める（実測 85〜96 ms。`references/snippets.md` の `PostMessage`）。
押す前に、ボタンの矩形が空・画面の外でないことを確かめ、分かる文で落とす。

**経緯**：32 回目は、同じ問題を画面の側（確認を `BeginInvoke` でメッセージ ループへ遅らせる）で吸収していた。37 回目に作者の方針
（E2E で読めるかを作りを選ぶ理由にしない）で、作りを UOC の中の確認へ戻し、E2E の側（押し方）で吸収した。`BeginInvoke` で遅らせると、
B層の呼び出しが `UOC_ABEND`・アクセスログの外になり（`opentouryo-layer-p-winforms-event`）、`BeginInvoke` の中で `MessageBox` を出すのは UI 上も問題がある。

## B層の呼び出しが結線を通ったことと、失敗の道（37 回目の実測）

- **アクセスログを読む**：クライアントの exe のフォルダの `ACCESS_2CS.<日付>.log` を `FileShare.ReadWrite` で開いて読むと（アプリが書き込み中でも読める）、
  B層の呼び出しがフレームワークの結線を通ったこと（`----->`・`<-----` の行。失敗なら `[ERROR]` の行）を確かめられる。
  隠しボタンの名前を契約にせず、**その画面の見えるボタンの名前を除いた `btn…` の行を数える**。
- **失敗の注入**：中継で、次の n 件の要求をホストへ送らず HTTP 500 で返す口（既定は無し）を置くと、失敗の道（`UOC_ABEND` の `[ERROR]` 行・
  呼び出しの間に止めた操作の戻し・失敗の後に古い値を残さないこと）を確かめられる。失敗のときのダイアログの文言・形は、仕様が決めていなければ期待にしない（閉じるのは手順）。
- **多重の抑止は、アクセスログの `----->` の数で確かめない**：呼び出しの間に積まれた 2 回目の押下でも、基盤は UOC に入る前に `----->` を出す（その後アプリの抑止で捨てられ、B層は呼ばない）。多重の抑止は中継の受信件数で確かめる（38 回目）。
- **失敗の注入の道では、確認の補助（確認が出たら「はい」で閉じるのを待つ）を使わない**：失敗で出る `ThreadException` の MessageBox を確認と取り違える。確認の本文を確かめてから「はい」を押し、その後に失敗のダイアログを閉じる（38 回目）。
- **失敗の後に多重の抑止が戻ることは、元画面の B層を失敗させて確かめる**：子画面の中の失敗は子画面の結線（`UOC_ABEND`）で受かり、元画面の抑止に届かない。子画面を閉じた後の元画面の B層（再検索・最新化）を失敗させてから、同じボタンをもう一度押す（38 回目）。

## 子画面（`ShowDialog(this)`）の探し方と、元画面の読み方（38 回目の実測）

- 所有された子画面は、UIA では**デスクトップの直下でなく、元画面の窓の子孫**に出る。子画面は元画面の窓の下から探す。
- **元画面の要素を読むときは、子画面の部分木を除く**（祖先の最初の `Window` が元画面のものだけを採る）。子画面も同じ基底フォームなら、同じ名前の要素（`btnMain1`・メッセージ領域など）を持ち、除かないと子画面を読んで誤った期待・空振りで通る（段 4 で誤り 4 件・空振り 2 件）。
- 補助（窓・要素の探し方）を変えたら、Red の段で既存の画面を使って、読む先が正しいことを確かめる（Red では新しいケースが最初の手順で落ち、後ろの読み違いが見えない）。

## 壊す確かめの落とし穴（38 回目の実測）

- **組み直した exe がソースより新しいことを毎回確かめる**（組み直せずに古い exe で流し、「壊しても通った」と記録した）。
- B層の呼び出しを UOC の外へ出す壊し方は、`BeginInvoke` でなく `Timer` で遅らせる（`BeginInvoke` は多重の抑止の中の `DoEvents` で走り、UOC の外にならない）。
- **1 つの補助（例 `ExpectView`：ページの表示 → 件数 → 行の順）が複数の期待を順に確かめるときは、後ろの期待ごとに、手前の行を通したうえでその行だけを落とす壊し方を書く**
  （手前の行で先に落ちると、後ろの期待を落としたことにならない。考え方は `opentouryo-test-e2e-web` の `references/break-checks.md` と同じ。段 1 がこの型で 2 回差し戻された・#22 の 43 回目）。

## 画面の遷移と復帰（Form の切り替え）

- **窓は遷移の後に必ず `UsableWindow(<Form の Name>)` で取り直す。キャッシュしない**（閉じた窓の要素は `ElementNotAvailable`・古い表示を読む）。
  テストの土台の「今の窓」は、AutomationId を覚えて、読むたびに取り直す（`C(id)` の探し元）。
- 閉じた `Form` はデスクトップ直下の子に出ない（実測）。隠す作り（`Visible = false`）は実測していないので、`IsOffscreen`・`IsEnabled` で除く。
- **遷移（一覧 → 詳細）の待ち**：(1) 中継の完了件数 `n` を読む → (2) 押す（下の「リンクの文字の上」）→ (3) **遷移先の窓が `UsableWindow` で出る**
  → (4) 完了件数が `n + 1` 以上 → (5) **遷移先の読み込みの終わりの印**（読み込む前は空のラベル。例：表示した ID）が期待の値になる
  → (6) 遷移元が `UsableWindow` で出ていない → (7) `AssertNoDialog()`。
  (3) を (4) の前に置く：押しても遷移しない失敗と、遷移先がサーバを呼ばない失敗を、落ち方で分ける。
- **復帰（詳細 → 一覧）の待ち**：(1) `n` を読む → (2) 押す（`InvokeAsync`。窓が閉じるので戻りを待たない）→ (3) 完了件数 `n + 1` 以上（一覧の再検索）
  → (4) 一覧が `UsableWindow` で出る → (5) **一覧の最終の状態の形**（件数・ページの表示が決まった形）になってから期待の値を比べる
  → (6) 詳細が `UsableWindow` で出ていない → (7) `AssertNoDialog()`。
- **InProcess の論理名（中継を通らない）で遷移・復帰するときは、完了件数を待たない**（増えない）。
- **復帰の確かめが古い一覧を見て通らないように**：(a) 再検索の完了件数の増加と (b) 詳細の窓が無いことを必ず条件に入れ、
  さらに、遷移の前の一覧と復帰後の一覧を違う状態にする（入力欄を変えてから行く・DB の行を変える）か、復帰した一覧にだけ出る知らせ（削除の完了・エラー）を期待に入れる。
  前と同じ見た目に戻るケースは、復元の処理を 1 つずつ壊して落ちることを確かめる。
- **窓が破棄される遷移の 2 回押しは確かめない**（積まれた 2 回目は破棄された窓宛てで捨てられ、抑止を外しても落ちない）。
  送信中の 2 回目は、**窓が残る道**（例：ぶつかって詳細に留まる削除）にだけ当てる。

### 一覧から詳細へ：リンクの文字の上を押す

`DataGridViewLinkColumn` の `CellContentClick` は、**リンクの文字の上でしか起きない**（セルの空いた所・中心では起きないことがある）。
セルの `BoundingRectangle` から文字の上の 1 点を決め、一覧のハンドルへ `PostClick`（`snippets.md`）で 1 回押す。

| 列の配置 | 押す点（実測。幅 70 px・5 桁の数字） |
| --- | --- |
| 右寄せ（数値の ID） | **セルの右端から 15 px**・行の上下の中央（左端から 12 px は外れて遷移しない。中央は文字の端ぎりぎり） |
| 左寄せ | セルの左端から 20 px |

点は実画面で測って決め、テスト仕様に書く。列の幅・配置・`Padding`・フォントを変えたら測り直す。位置・ハンドルは、サーバの呼び出しの前に読んでおく。

## B層が処理し終えた後・応答を返す前に、DB を変える（`Responded`）

「削除の要求が `ERR-CONFLICT` で止まり、詳細を読み直す前に、受注が消えていた」のような道は、B層の処理と応答の間に DB を変えて作る。
中継に **B層の応答を受け取った件数 `Responded`**（応答を受けた直後、`HoldMs` の待ちの前に増やす）を足す（`snippets.md` の `CountingProxy`）。

```csharp
int responded = Proxy.Responded, completed = Proxy.Completed;
Proxy.HoldMs = 3500;
Ui.InvokeAsync(C("<確認を出すボタン>"));
var dlg = App.WaitDialog();
Task.Run(() => { try { ClientApp.PressDialogButton(dlg, "6"); } catch (Exception) { } });   // はい
Assert.That(() => Proxy.Responded, Is.EqualTo(responded + 1).After(10000, 100), "B層が要求を処理し終えない（Responded が増えない）");
Assert.That(Proxy.Completed, Is.EqualTo(completed), "（前提）応答が止まっていない");   // 仕掛けが働いた印
<DB を変える（例：受注を消す）>;
Proxy.HoldMs = 0;   // 止めた応答が返り、クライアントが読み直す
```

**固定の時間を待って DB を変えない**：B層が遅いと、要求が届く前に DB を変えてしまい、別の道（最初から無い）を通る。
期待が同じになる道だと、意図した道を通らなくても通ってしまう。

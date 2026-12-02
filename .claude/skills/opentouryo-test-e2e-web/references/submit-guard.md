# opentouryo-test-e2e-web：送信を止める・処理中ダイアログが出る操作の確かめ方

MVC_Sample_Core（net10.0・Playwright 1.63.0）で実測した形。

## 何が起きるか（OpenTouryo の `common.js`。配布物なので直さない）
- フォームの送信の処理 `Fx_OnSubmit` は、送信済みの印（`Form_IsSubmitted`）を立て、**2000 ms 後に処理中ダイアログ**（`#AjaxProgressDialog`）と
  マスク（`.dialog-mask`。画面の操作を効かなくする）を出すタイマーを仕掛ける。応答の描画（次の画面）で消える。
  2 回目の呼び出しは `false` を返す（戻り値で送信を止めると二重送信の防止になる）。
- MVC はフォームの onsubmit に付ける。Web Forms は `FxDoubleTransmissionCheck` が on のとき、基底クラスがフォームの onSubmit に `return Fx_OnSubmit();` を付ける。
  `Scripts/touryo/common.js`（net48）・`wwwroot/js/touryo/common.js`（net10.0）とも 2000 ms。
- **画面の script の検証が送信を止めたのに `Fx_OnSubmit` が先に動くと**、応答が来ないので処理中ダイアログとマスクが残り、以後の送信もできない。
  文言を時間の内に確かめるだけのテストは、これを見落とす（実測。人の画面の確認で見つかった）。

## 確かめること
1. 送信を止めたとき：**出るはずの時間を過ぎてから**、処理中ダイアログとマスクが無い。
2. その後の操作：直して（空にして）送ると送信され、結果が出る（送信済みの印が残っていない）。
3. 止めない送信：送信の処理が呼ばれている（処理中ダイアログが出る。二重送信の防止を外していない）。

## 部品（テストのプロジェクトに置く）

```csharp
internal static class SubmitGuard
{
    /// <summary>処理中ダイアログの 2000 ms に余裕を足した待ち</summary>
    public const int WaitPastProgressDelayMs = 3000;
    /// <summary>止めない送信の応答を遅らせる時間（ダイアログの 2000 ms より十分に長い）</summary>
    public const int HoldMs = 3500;

    // 1. 「無い」は待ちの終わりを持たないので、時間を過ぎるまで固定で 1 回だけ待つ（ほかの所で固定の待ちを重ねない）
    public static async Task ExpectNoProgressDialogAsync(IPage page)
    {
        await page.WaitForTimeoutAsync(WaitPastProgressDelayMs);
        await Expect(page.Locator("#AjaxProgressDialog")).ToHaveCountAsync(0);
        await Expect(page.Locator(".dialog-mask")).ToHaveCountAsync(0);
    }

    // 3. POST の応答を遅らせ、ダイアログが出るまでの時間を作る（GET はすぐ通す）
    public static Task HoldPostsAsync(IPage page, int ms) =>
        page.RouteAsync("**/*", async route =>
        {
            try
            {
                if (route.Request.Method == "POST") await Task.Delay(ms);
                await route.ContinueAsync();
            }
            catch (PlaywrightException) { /* 待つ間にページが閉じた */ }
        });

    // 3. 操作の前に見張りを仕掛ける。POST を止めている間は画面の移動が終わらず、ロケータは移動の完了まで待ってしまうので、
    //    画面の中の MutationObserver から ExposeFunction の関数を呼ぶ（画面の移動の間も呼べる）
    public static async Task<Task<bool>> WatchProgressDialogAsync(IPage page)
    {
        var seen = new TaskCompletionSource<bool>(TaskCreationOptions.RunContinuationsAsynchronously);
        await page.ExposeFunctionAsync("__progressDialogSeen", () => { seen.TrySetResult(true); });
        await page.EvaluateAsync(@"() => {
            var o = new MutationObserver(function () {
                if (document.getElementById('AjaxProgressDialog')) { o.disconnect(); window.__progressDialogSeen(); }
            });
            o.observe(document.body, { childList: true });
        }");
        return seen.Task;
    }

    public static async Task ExpectProgressDialogAsync(Task<bool> watch)
    {
        Task done = await Task.WhenAny(watch, Task.Delay(4000));
        Assert.That(done, Is.SameAs(watch), "処理中ダイアログが出ていない（送信の処理が呼ばれていない）");
    }
}
```

止めない送信（3.）の流れ：`HoldPostsAsync` → `WatchProgressDialogAsync` → ボタンを押す（下の `NoWaitAfter`）→ `ExpectProgressDialogAsync` → 応答の後の画面を `Expect` で確かめる。

## 二重送信の防止：2 回目が送られないこと
- POST を遅らせ、**route に入った POST の件数**を数える（`HoldPostsAsync` に件数を足した形。送信の前後で画面の移動が終わらないので、`page.Request` の発火ではなく route の通過で数える）。
- 2 回目の押し方（実測。ここを誤ると、二重送信の防止が無くても通る・押下が届かない）：
  1. 押す前に、ボタンを**画面の中央へ**スクロールして位置を取る（`EvaluateAsync("e => e.scrollIntoView({ block: 'center' })")` → `BoundingBoxAsync()`）。
     `ScrollIntoViewIfNeeded` で下端に出しただけだと、下端の要素（段落など）がボタンに重なり、マウスの押下が届かない（実測 Web Forms）。
  2. 1 回目は `ClickAsync(..., new PageClickOptions { NoWaitAfter = true })`。
  3. **1 回目の POST が route に出る（件数 1）まで待つ**（最大 3 秒の待ち合わせ。固定の待ちではない）。出る前に押すと、ブラウザが予定中の送信を置き換えるだけで、POST は 1 件のまま（何も確かめない）。
  4. 取っておいた位置を **`page.Mouse.ClickAsync`** で押す（`ClickAsync`・`EvaluateAsync` は進行中の画面の移動の完了を待つので、応答の後の新しい画面を押してしまう。マウスの押下は待たない）。
- 確かめ：応答の後の画面が出たとき、POST の件数 = 1。二重送信の防止を外す（`return` を外す・`FxDoubleTransmissionCheck` を off）と 2 になることを、壊して確かめる。

## `NoWaitAfter`
- POST を遅らせている間にボタンを押すと、`ClickAsync` は既定で画面の移動の完了まで待つ。`new PageClickOptions { NoWaitAfter = true }`（Enter は `PagePressOptions`）で待たせない。
- Playwright 1.63.0 では `NoWaitAfter` が非推奨（`CS0612` の警告）。**`#pragma` で消さない**（Playwright を上げたときに、警告と既定の待ちの変化に気付けるように残す）。

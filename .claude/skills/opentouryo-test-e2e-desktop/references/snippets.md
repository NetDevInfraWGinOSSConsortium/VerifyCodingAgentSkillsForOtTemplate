# 骨格（Windows Forms の画面の E2E・FlaUI）

`SKILL.md` から参照される。実測（`WSClientWin_sample`・net48・FlaUI 5.0.0）で動いた形を、名前だけ一般にしたもの。
`<…>` は導入先で置き換える。

## csproj

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net48</TargetFramework>
    <IsPackable>false</IsPackable>
    <LangVersion>latest</LangVersion>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="Microsoft.NET.Test.Sdk" Version="18.10.1" />
    <PackageReference Include="NUnit" Version="4.6.1" />
    <PackageReference Include="NUnit3TestAdapter" Version="6.3.0" />
    <!-- 実際に起動した exe を UI オートメーション（UIA3）で外から操作する -->
    <PackageReference Include="FlaUI.Core" Version="5.0.0" />
    <PackageReference Include="FlaUI.UIA3" Version="5.0.0" />
    <!-- データの準備・後始末（Web の E2E と同じ版。足している依存も同じ） -->
    <PackageReference Include="Microsoft.Data.SqlClient" Version="<Web の E2E と同じ>" />
  </ItemGroup>
  <!-- クライアントのプロジェクトも OpenTouryo の DLL も参照しない -->
</Project>
```

## ホストと中継（`[SetUpFixture]`）

```csharp
[SetUpFixture]
public class E2EFixture
{
    public const int HostPort = 8095, ProxyPort = 8096;   // Web の E2E のポートと分ける
    public static string HostDir, ClientExe, ResourceRoot;
    public static CountingProxy Proxy { get; private set; }
    private static Process host;

    [OneTimeSetUp]
    public void Start()
    {
        // リポジトリのルートをテストの出力から上へ探す
        string dir = TestContext.CurrentContext.TestDirectory;
        while (dir != null && !Directory.Exists(Path.Combine(dir, "<クライアントの親フォルダ>"))) dir = Path.GetDirectoryName(dir);
        HostDir = Path.Combine(dir, "<ASPNETWebService の Web.config のあるフォルダ>");
        ClientExe = Path.Combine(dir, "<クライアント>", "bin", "Debug", "<クライアント>.exe");
        ResourceRoot = Environment.GetEnvironmentVariable("OT_RESOURCE_ROOT") ?? Path.Combine(dir, "resource");

        // 前の回のホストが残っていると、古いビルドに当たったまま 200 で通る
        if (IsPortInUse(HostPort)) throw new InvalidOperationException("ポート " + HostPort + " は使用中");
        if (IsPortInUse(ProxyPort)) throw new InvalidOperationException("ポート " + ProxyPort + " は使用中");

        string iis = Path.Combine(Environment.GetFolderPath(Environment.SpecialFolder.ProgramFiles), "IIS Express", "iisexpress.exe");
        var psi = new ProcessStartInfo(iis, "/path:\"" + HostDir + "\" /port:" + HostPort + " /clr:v4.0")
            { UseShellExecute = false, CreateNoWindow = true };
        psi.EnvironmentVariables["OT_RESOURCE_ROOT"] = ResourceRoot;
        host = Process.Start(psi);

        using (var http = new HttpClient())   // 基盤の FxController の疎通テスト
        {
            var up = Retry.WhileFalse(() =>
            {
                try { return http.GetAsync("http://localhost:" + HostPort + "/test").GetAwaiter().GetResult().IsSuccessStatusCode; }
                catch (HttpRequestException) { return false; }
            }, TimeSpan.FromMinutes(3), TimeSpan.FromMilliseconds(500));
            if (!up.Success) throw new TimeoutException("ホストが起動しない");
        }
        Proxy = new CountingProxy(ProxyPort, "http://localhost:" + HostPort);
        Proxy.Start();
    }

    [OneTimeTearDown]
    public void Stop()
    {
        if (Proxy != null) { Proxy.Dispose(); Proxy = null; }
        try { if (host != null && !host.HasExited) { host.Kill(); host.WaitForExit(10000); } } catch (Exception) { }
    }

    private static bool IsPortInUse(int port)
    {
        try { var l = new TcpListener(IPAddress.Loopback, port); l.Start(); l.Stop(); return false; }
        catch (SocketException) { return true; }
    }
}
```

## 中継（件数を数え、応答を止められる）

```csharp
public sealed class CountingProxy : IDisposable
{
    private readonly HttpListener listener = new HttpListener();
    private readonly HttpClient http = new HttpClient { Timeout = TimeSpan.FromMinutes(2) };
    private readonly string target;
    private int received, responded, completed;
    private volatile bool disposed;
    public volatile int HoldMs;                                   // 応答を止める時間（0 なら止めない）
    public int Received => Volatile.Read(ref received);           // 受信した要求
    public int Responded => Volatile.Read(ref responded);         // B層の応答を受け取った要求（HoldMs で止める前に増える）
    public int Completed => Volatile.Read(ref completed);         // 応答を返し終えた要求

    public CountingProxy(int port, string targetBase)
    { target = targetBase; listener.Prefixes.Add("http://localhost:" + port + "/"); }

    public void Start() { listener.Start(); Task.Run(Loop); }

    private async Task Loop()
    {
        while (!disposed)
        {
            HttpListenerContext ctx;
            try { ctx = await listener.GetContextAsync(); } catch (Exception) { return; }
            _ = Task.Run(() => Handle(ctx));
        }
    }

    private async Task Handle(HttpListenerContext ctx)
    {
        Interlocked.Increment(ref received);
        try
        {
            var req = new HttpRequestMessage(new HttpMethod(ctx.Request.HttpMethod), target + ctx.Request.RawUrl);
            if (ctx.Request.HasEntityBody)
            {
                var ms = new MemoryStream(); ctx.Request.InputStream.CopyTo(ms);
                var c = new ByteArrayContent(ms.ToArray());
                if (ctx.Request.ContentType != null) c.Headers.TryAddWithoutValidation("Content-Type", ctx.Request.ContentType);
                req.Content = c;
            }
            foreach (string h in new[] { "Authorization", "Accept" })
                if (ctx.Request.Headers[h] != null) req.Headers.TryAddWithoutValidation(h, ctx.Request.Headers[h]);
            var res = await http.SendAsync(req);
            byte[] body = await res.Content.ReadAsByteArrayAsync();
            Interlocked.Increment(ref responded);                     // B層が処理し終えた印（dialogs-and-navigation.md）
            int hold = HoldMs; if (hold > 0) await Task.Delay(hold);
            ctx.Response.StatusCode = (int)res.StatusCode;
            if (res.Content.Headers.ContentType != null) ctx.Response.ContentType = res.Content.Headers.ContentType.ToString();
            ctx.Response.ContentLength64 = body.Length;
            ctx.Response.OutputStream.Write(body, 0, body.Length);
            ctx.Response.OutputStream.Close();
        }
        catch (Exception) { try { ctx.Response.StatusCode = 502; ctx.Response.Close(); } catch (Exception) { } }
        finally { Interlocked.Increment(ref completed); }
    }

    public void Dispose() { disposed = true; try { listener.Stop(); listener.Close(); } catch (Exception) { } http.Dispose(); }
}
```

クライアントの `TMProtocolDefinition2.xml` に、E2E 用の論理名を足す（URL だけ中継に向ける。通常の論理名は変えない）。

```xml
<Transmission id="<E2E 用の論理名>" protocol="5" url="http://localhost:8096/WebAPIControllerForFx" />
```

ホストの名前解決（`%OT_RESOURCE_ROOT%\Xml\TMInProcessDefinition.xml`）にも、同じ論理名で業務のクラスを足す（`opentouryo-transmission`）。

```xml
<Transmission id="<E2E 用の論理名>" assemblyName="<B層のアセンブリ>" className="<B層の業務クラスの完全名>" />
```

## クライアント（テストごとに起動・自分の PID だけ止める）

```csharp
public sealed class ClientApp : IDisposable
{
    private readonly Process process;
    public UIA3Automation Auto { get; } = new UIA3Automation();
    public int Pid => process.Id;
    private ClientApp(Process p) { process = p; }

    public static ClientApp Start(string defaultTransmission)
    {
        var psi = new ProcessStartInfo(E2EFixture.ClientExe)
            { UseShellExecute = false, WorkingDirectory = Path.GetDirectoryName(E2EFixture.ClientExe) };
        psi.EnvironmentVariables["OT_RESOURCE_ROOT"] = E2EFixture.ResourceRoot;
        psi.EnvironmentVariables["<既定の論理名の環境変数>"] = defaultTransmission;   // E2E 用の論理名
        return new ClientApp(Process.Start(psi));
    }

    /// <summary>自分のプロセスの最上位の窓（AutomationId）。無ければ null</summary>
    public Window Window(string id)
    {
        try
        {
            var e = Auto.GetDesktop().FindFirstChild(cf => cf.ByProcessId(Pid).And(cf.ByAutomationId(id)));
            return e?.AsWindow();
        }
        catch (Exception) { return null; }
    }

    /// <summary>窓を条件で待つ（スプラッシュ・ログイン・画面が順に出る。出現順で取らない）</summary>
    public Window WaitWindow(string id, int ms = 30000)
    {
        Window w = null;
        Assert.That(() => (w = Window(id)) != null, Is.True.After(ms, 100),
            "窓が出ない：" + id + (process.HasExited ? "（クライアントが終了している：" + process.ExitCode + "）" : ""));
        return w;
    }

    // FindDialog・UnexpectedDialog・AssertNoDialog・WaitDialog・PressDialogButton・UsableWindow は dialogs-and-navigation.md。
    // MessageBox はデスクトップ直下の子に出ない（主窓の子孫に出る）。デスクトップ直下だけを探す検知は MessageBox を拾えない。

    public void Dispose()
    {
        try
        {
            if (!process.HasExited)
            {
                try { var dlg = FindDialog(); if (dlg != null) PressDialogButton(dlg, "7"); } catch (Exception) { }   // モーダルの間は Close が効かない
                foreach (var w in Auto.GetDesktop().FindAllChildren(cf => cf.ByProcessId(Pid)))
                    try { w.AsWindow().Close(); } catch (Exception) { }
                process.WaitForExit(5000);
            }
        }
        catch (Exception) { }
        try { if (!process.HasExited) { process.Kill(); process.WaitForExit(10000); } } catch (Exception) { }
        try { Auto.Dispose(); } catch (Exception) { }
        process.Dispose();
    }
}
```

ログインの画面（配布サンプルは `Login`。利用者名 `textBox1`・ボタン `btnButton1`）は、押すと窓が閉じるので、`Invoke` を別スレッドで出して戻りを待たず、次の窓を条件で待つ。

## 子の要素の探し（上限つきで探し直す）

```csharp
protected AutomationElement C(string id)
{
    AutomationElement e = null;
    Retry.WhileNull(() => e = Ui.Find(Win, id), TimeSpan.FromSeconds(10), TimeSpan.FromMilliseconds(100));   // Win：今の窓（遷移後は読むたびに取り直す）
    if (e == null)
    {
        string dlg = app.UnexpectedDialog();   // MessageBox の間は主窓が無効で、要素が見つからない。原因の本文で落とす
        if (dlg != null) Assert.Fail("予期しないダイアログが出ている：" + dlg + "（探した要素：" + id + "）");
        Assert.Fail("要素が無い：" + id);
    }
    return e;
}
```

## 道具（`Ui`）

```csharp
[DllImport("user32.dll")] static extern bool PostMessage(IntPtr h, uint m, IntPtr w, IntPtr l);
[DllImport("user32.dll")] static extern bool ScreenToClient(IntPtr h, ref Point p);
[DllImport("user32.dll")] static extern bool PrintWindow(IntPtr h, IntPtr hdc, uint flags);
[DllImport("user32.dll")] static extern bool GetClientRect(IntPtr h, out RECT r);
[DllImport("user32.dll")] static extern IntPtr WindowFromPoint(Point p);
[DllImport("user32.dll")] static extern bool IsChild(IntPtr parent, IntPtr h);
[DllImport("user32.dll")] static extern uint GetWindowThreadProcessId(IntPtr h, out uint pid);
[DllImport("user32.dll")] static extern IntPtr SetThreadDpiAwarenessContext(IntPtr ctx);
const uint WM_KEYDOWN = 0x0100, WM_KEYUP = 0x0101, WM_LBUTTONDOWN = 0x0201, WM_LBUTTONUP = 0x0202;

public static AutomationElement Find(AutomationElement root, string id)
{ try { return root.FindFirstDescendant(cf => cf.ByAutomationId(id)); } catch (Exception) { return null; } }

public static IntPtr Hwnd(AutomationElement e) => (IntPtr)e.Properties.NativeWindowHandle.Value;

/// <summary>入力欄・ラベル・コンボの選択の文字（Value があれば Value、無ければ Name）。読めなければ null</summary>
public static string Text(AutomationElement e)
{
    if (e == null) return null;
    try { return e.Patterns.Value.IsSupported ? (e.Patterns.Value.Pattern.Value.ValueOrDefault ?? "") : (e.Properties.Name.ValueOrDefault ?? ""); }
    catch (Exception) { return null; }
}
```

待ちの中で `Text` を `Does.Match` などに渡すときは `Text(e) ?? ""` にする（null で例外になり、待ちを抜ける）。

### ドロップダウン（Expand の呼び直し）

```csharp
static AutomationElement[] ListItems(AutomationElement e)
{ try { return e.FindAllDescendants(cf => cf.ByControlType(ControlType.ListItem)); } catch (Exception) { return new AutomationElement[0]; } }

/// <summary>Expand は間欠的に無視される。1.5 秒で開かなければ呼び直す（上限 10 秒）。呼んだ回数を返す（失敗の文に入れる）</summary>
static int ExpandRetry(AutomationElement e)
{
    var total = Stopwatch.StartNew(); int calls = 0;
    while (true)
    {
        e.Patterns.ExpandCollapse.Pattern.Expand(); calls++;
        bool opened = Retry.WhileFalse(
            () => e.Patterns.ExpandCollapse.Pattern.ExpandCollapseState.Value == ExpandCollapseState.Expanded || ListItems(e).Length > 0,
            TimeSpan.FromMilliseconds(1500), TimeSpan.FromMilliseconds(100)).Success;
        if (opened || total.Elapsed >= TimeSpan.FromSeconds(10)) return calls;
    }
}

public static void ComboSelect(AutomationElement e, string text)
{
    int calls = ExpandRetry(e);
    try
    {
        var r = Retry.WhileNull(() => ListItems(e).FirstOrDefault(li => li.Properties.Name.ValueOrDefault == text),
            TimeSpan.FromSeconds(10), TimeSpan.FromMilliseconds(100));
        Assert.That(r.Success, Is.True, "選択肢が無い：" + text + "（Expand を " + calls + " 回呼んだ）");
        r.Result.Patterns.SelectionItem.Pattern.Select();   // SelectedIndexChanged が起きる
    }
    finally { try { e.Patterns.ExpandCollapse.Pattern.Collapse(); } catch (Exception) { } }
}
```

選択肢を読むだけ（開いて閉じる）ときは、**開く前の選択を読んでおき、閉じた後に同じであること**を確かめる
（違えば「開閉したら選択が変わった」で落とす。開く前が読めなければ「開く前の選択が読めない」で落とし、区別する）。

### 一覧（`DataGridView`）

```csharp
public static List<string> GridHeaders(AutomationElement grid)
{ try { return grid.Patterns.Table.Pattern.ColumnHeaders.Value.Select(h => h.Properties.Name.ValueOrDefault ?? "").ToList(); } catch (Exception) { return new List<string>(); } }

/// <summary>データの行（セルの文字。NULL は ""）。読めなければ null（待ちの中で読み直す）</summary>
public static List<string[]> GridRows(AutomationElement grid, int columnCount)
{
    try
    {
        var rows = new List<string[]>();
        foreach (var k in grid.FindAllChildren())
        {
            var la = k.Patterns.LegacyIAccessible;
            if (!la.IsSupported || la.Pattern.Role.ValueOrDefault != AccessibilityRole.ROLE_SYSTEM_ROW) continue;
            if (!Regex.IsMatch(k.Properties.Name.ValueOrDefault ?? "", @"^(行|Row) \d+$")) continue;   // 見出し・新しい行を除く
            string v = la.Pattern.Value.ValueOrDefault;
            if (v == null) return null;
            string[] cells = v.Split(';');
            Assert.That(cells.Length, Is.EqualTo(columnCount), "行の値の ; の数が列数と合わない：" + v);
            rows.Add(cells.Select(c => c == "(Null)" ? "" : c).ToArray());
        }
        return rows;
    }
    catch (AssertionException) { throw; }
    catch (Exception) { return null; }
}
```

### メッセージで押す・Enter を送る

```csharp
/// <summary>ハンドルの窓の、画面上の点をクリックする（隠れても届く。UI が塞がっていても積まれる。非活性は反応しない）</summary>
public static void PostClick(IntPtr hwnd, Point screenPoint)
{
    Point p = screenPoint; ScreenToClient(hwnd, ref p);
    IntPtr l = (IntPtr)((p.Y << 16) | (p.X & 0xFFFF));
    PostMessage(hwnd, WM_LBUTTONDOWN, (IntPtr)1, l);
    PostMessage(hwnd, WM_LBUTTONUP, IntPtr.Zero, l);
}

public static void PostEnter(IntPtr hwnd)
{
    PostMessage(hwnd, WM_KEYDOWN, (IntPtr)0x0D, (IntPtr)0x001C0001);
    PostMessage(hwnd, WM_KEYUP, (IntPtr)0x0D, (IntPtr)unchecked((int)0xC01C0001));
}
```

列見出しは、`GridHeaders` の要素の `BoundingRectangle` の中心を、**一覧（`DataGridView`）のハンドル**へ `PostClick` する。
ボタンは、ボタン自身のハンドルへ押す（押す位置・ハンドルは、応答を止める前に読んでおく）。

### 色の比べ（`PrintWindow`）と、隠れていないことの確かめ

```csharp
public static Bitmap CaptureControl(AutomationElement control)
{
    IntPtr h = Hwnd(control); GetClientRect(h, out RECT cr);
    var bmp = new Bitmap(cr.Right - cr.Left, cr.Bottom - cr.Top);
    using (var g = Graphics.FromImage(bmp))
    {
        IntPtr hdc = g.GetHdc();
        try { PrintWindow(h, hdc, 0x1 | 0x2); }   // PW_CLIENTONLY | PW_RENDERFULLCONTENT
        finally { g.ReleaseHdc(hdc); }
    }
    return bmp;
}

/// <summary>範囲で最も多い色（背景色。文字の色に引きずられない）</summary>
public static Color MostCommonColor(Bitmap bmp, Rectangle area) { /* 範囲の画素を数え、最多の ARGB を返す */ }

/// <summary>画面上の点の窓が、grid 自身かその子で、クライアントのプロセスのものか（隠れていないか）</summary>
public static bool IsOwnControlAt(Point screenPoint, AutomationElement grid, int pid)
{
    IntPtr old = IntPtr.Zero;
    try
    {
        old = SetThreadDpiAwarenessContext((IntPtr)(-4));   // PER_MONITOR_AWARE_V2（呼ぶ間だけ）
        IntPtr h = WindowFromPoint(screenPoint);
        if (h == IntPtr.Zero) return false;
        GetWindowThreadProcessId(h, out uint owner);
        if (owner != (uint)pid) return false;
        IntPtr g = Hwnd(grid);
        return h == g || IsChild(g, h);
    }
    catch (Exception) { return false; }
    finally { if (old != IntPtr.Zero) SetThreadDpiAwarenessContext(old); }
}
```

写す前に、窓を最前面にし（`SetWindowPos` の `HWND_TOPMOST` と `SetForegroundWindow`）、**選択行が無いこと**（行・セルの `STATE_SYSTEM_SELECTED`）と
**`IsOwnControlAt` が true**であることを Assert で確かめる（前提の失敗と、期待の失敗を分けて書く）。
否定側（別のプロセスの窓を点の上に重ねると false になる）も、環境を移したら探りで確かめる。
UIA の `FromPoint` は使わない（2 画面・拡大率の違う環境で、どの点でも別プロセス〔csrss〕を返した）。

### 完了件数の待ち

```csharp
int n = E2EFixture.Proxy.Completed;
Ui.Invoke(C("btnMain1"));
Assert.That(() => E2EFixture.Proxy.Completed, Is.GreaterThanOrEqualTo(n + 1).After(10000, 100), "中継の完了件数が増えない");
Assert.That(() => Ui.Text(C("lblTotalCount")) ?? "", Is.EqualTo("全 2 件").After(10000, 100));
app.AssertNoDialog();
```

# ASP.NET Core 最佳實踐指南（Context7 官方文件彙整）

> 資料來源：Context7（`/dotnet/aspnetcore.docs` 與 `/davidfowl/aspnetcorediagnosticscenarios`）

## TL;DR 核心原則

1. **HTTP 連線管理**：一律透過 `IHttpClientFactory` 取得 `HttpClient`，絕不頻繁建立與釋放 `HttpClient` 實例，避免 Socket 進入 `TIME_WAIT` 狀態耗盡連線池。
2. **資料存取與 EF Core**：全面使用非同步 API、唯讀查詢啟用 `AsNoTracking()`、在資料庫端完成過濾與聚合，並避免集合投影造成 N+1 SQL 查詢。
3. **DI 生命週期安全**：切勿在背景執行緒（`Task.Run`）捕捉請求範圍（Scoped）的 `DbContext`；Middleware 中使用 Scoped 服務必須注入 `InvokeAsync` 而非建構函式。
4. **Middleware 管線順序**：反向代理後方必須將 `UseForwardedHeaders()` 置於最前；例外處理、HTTPS 重導向、靜態檔案、路由與驗證授權須依序排列。

---

## 1. HTTP 連線池與 `IHttpClientFactory`

雖然 `HttpClient` 實作了 `IDisposable`，但設計上應重複使用。每次關閉 `HttpClient` 時，底層 Socket 會在短時間內停留在 `TIME_WAIT` 狀態；若在高併發路徑頻繁建立並釋放 `HttpClient`，應用程式將面臨 Socket 耗盡風險。

### 實作規範

- **註冊方式**：在服務註冊階段呼叫 `AddHttpClient()` 註冊 `IHttpClientFactory`。
- **正確釋放邊界**：建立並釋放 `HttpRequestMessage` 與 `HttpResponseMessage`，但**絕不釋放**由 `clientFactory.CreateClient()` 取得的 `HttpClient`。
- **大檔案串流**：讀取大型回應時，傳入 `HttpCompletionOption.ResponseHeadersRead`，避免將整個回應主體緩衝到記憶體中。

#### 請求外部資源循序圖（`IHttpClientFactory` 與 `DbContext`）

```mermaid
sequenceDiagram
    autonumber
    participant Client as Client
    participant Ctrl as ASP.NET Core Controller
    participant Factory as IHttpClientFactory
    participant Pool as HttpMessageHandler 連線池
    participant ExtAPI as 外部 API
    participant DB as EF Core DbContext (Scoped)

    Client->>Ctrl: HTTP GET /api/orders
    Ctrl->>Factory: CreateClient("ExternalApi")
    Factory->>Pool: 借用或複用底層 Handler
    Factory-->>Ctrl: 回傳 HttpClient（不可 Dispose）
    Ctrl->>ExtAPI: SendAsync(request, ResponseHeadersRead)
    ExtAPI-->>Ctrl: 串流回傳標頭與資料（釋放 Request/Response）
    Ctrl->>DB: AsNoTracking().Where(...).ToListAsync()
    DB-->>Ctrl: 僅回傳所需欄位結果
    Ctrl-->>Client: 200 OK（請求結束，DI 自動釋放 DbContext）
```

```csharp
using var request = new HttpRequestMessage(HttpMethod.Get, "/weather-forecast");
var client = clientFactory.CreateClient("ExternalApi");
using var response = await client.SendAsync(request, HttpCompletionOption.ResponseHeadersRead);
```

| 項目 | 反模式（錯誤做法） | 最佳實踐（正確做法） |
|---|---|---|
| 實例管理 | `using var client = new HttpClient()` | 透過 DI 注入 `IHttpClientFactory` 並呼叫 `CreateClient` |
| 資源釋放 | 每次呼叫後釋放 `HttpClient` | 僅釋放 `HttpRequestMessage` 與 `HttpResponseMessage` |
| 大型串流 | 預設緩衝整個 Response Body | 指定 `HttpCompletionOption.ResponseHeadersRead` |

---

## 2. 資料存取與 EF Core I/O 最佳化

與資料庫或遠端服務的互動通常是 ASP.NET Core 應用程式中最耗時的環節，高效讀寫資料是維持吞吐量的關鍵。

### 關鍵準則

- **全面非同步**：所有資料存取 API 皆應採用非同步呼叫（`async`/`await`）。
- **精準投影**：僅查詢目前 HTTP 請求所需的欄位與資料量，避免過多欄位傳輸。
- **善用快取**：對高頻讀取且可容忍輕微延遲的資料，依單機或分散式情境採用 `IMemoryCache` 或 `IDistributedCache`。
- **減少往返（Round Trips）**：盡可能透過單次查詢取得所需資料，而非多次細碎呼叫。
- **唯讀不追蹤**：Entity Framework Core 唯讀查詢使用 No-Tracking（`AsNoTracking()`），降低變更追蹤器開銷。
- **資料庫端運算**：使用 `.Where`、`.Select`、`.Sum` 等 LINQ 運算子讓資料庫執行過濾與聚合，避免觸發 EF Core Client Evaluation（用戶端評估）。
- **避免 N+1 查詢**：避免在集合上使用導致相關子查詢逐筆執行的投影。

---

## 3. DI 生命週期與背景執行緒陷阱

### 服務生命週期（Software & DI Lifecycle）

ASP.NET Core 的相依性注入容器依生命週期管理服務實例的建立與釋放：

```mermaid
flowchart TD
    Start["應用程式啟動（Host Build / Run）"] --> Singleton["Singleton：全域單一實例（如 CustomMiddleware 本體、IMemoryCache）"]
    Start --> ReqIn["HTTP 請求進入（建立 Request DI Scope）"]
    ReqIn --> Scoped["Scoped：每次請求建立 1 個實例（如 DbContext、IMyScopedService）"]
    ReqIn --> Transient["Transient：每次被解析/注入時建立新實例"]
    Scoped --> ReqEnd["HTTP 請求結束 → DI 容器自動 Dispose Scoped 實例"]
    Singleton --> AppStop["應用程式關閉 → 釋放 Singleton 實例"]
```

### 禁止在背景執行緒捕捉 Request-Scoped 服務

在 Controller Action 中使用 `Task.Run` 啟動射後不理（Fire-and-Forget）任務並捕捉參數注入的 `DbContext` 是嚴重的反模式。EF Core 的 `DbContext` 預設為 `Scoped`（請求範圍），當 HTTP 請求結束後即被釋放，背景執行緒執行時將拋出 `ObjectDisposedException`。

```mermaid
flowchart LR
    Req["HTTP 請求進入"] --> Action["Controller Action 啟動 Task.Run"]
    Action --> Res["回傳 202 Accepted（請求結束）"]
    Res --> Dispose["DI 容器釋放 Request Scope 與 DbContext"]
    Action --> Bg["背景執行緒執行"]
    Bg -->|錯誤：捕捉 Request DbContext| Err["存取已釋放實例 → ObjectDisposedException"]
    Bg -->|正確：IServiceScopeFactory.CreateScope| Safe["建立獨立 Scope 解析 DbContext → 寫入並安全釋放"]
```

#### 錯誤示範（Fire-and-Forget 捕捉 Scoped DbContext）

```csharp
[HttpGet("/fire-and-forget-1")]
public IActionResult FireAndForget1([FromServices] PokemonDbContext context)
{
    _ = Task.Run(async () =>
    {
        await Task.Delay(1000);
        // 請求可能已結束，context 已被釋放 -> 拋出 ObjectDisposedException
        context.Pokemon.Add(new Pokemon());
        await context.SaveChangesAsync();
    });

    return Accepted();
}
```

#### 正確做法（建立獨立 DI Scope 與例外記錄）

```csharp
using var scope = serviceScopeFactory.CreateScope();
try
{
    var context = scope.ServiceProvider.GetRequiredService<PokemonDbContext>();
    context.Pokemon.Add(new Pokemon());
    await context.SaveChangesAsync();
}
catch (Exception ex)
{
    logger.LogError(ex, "Background task failed.");
}
```

### Middleware 中的 Scoped 服務注入

自訂 Middleware 是在應用程式啟動時建立（本質為 Singleton）。若在建構函式注入 Scoped 服務會導致執行期例外或 Captive Dependency 問題，應改採以下兩種方式之一：

1. **注入 `InvokeAsync` 方法參數**（推薦）：DI 會在每次請求時解析並傳入 Scoped 服務。
2. **使用 Factory-based Middleware**（實作 `IMiddleware`）：每個請求都會重新啟用 Middleware 實例，此時才可在建構函式注入 Scoped 服務。

```csharp
public class CustomMiddleware
{
    private readonly RequestDelegate _next;

    public CustomMiddleware(RequestDelegate next) => _next = next;

    public async Task InvokeAsync(HttpContext httpContext, IMyScopedService svc)
    {
        svc.MyProperty = 1000;
        await _next(httpContext);
    }
}
```

---

## 4. Middleware 管線順序與安全配置

Middleware 的註冊順序決定請求處理路徑與安全防線的生效時機。依據部署架構（直接對外 Edge Server 或位於 Reverse Proxy 後方），順序略有差異：

### 部署拓撲對照

| 順序 | Edge Server（直接對外） | Reverse Proxy 後方（如 Nginx / ALB） | 說明 |
|---|---|---|---|
| 1 | `UseHostFiltering()` | `UseForwardedHeaders()` | Proxy 後方必須最先還原真實 IP、Scheme 與 Host |
| 2 | `UseHttpsRedirection()` | `UseHostFiltering()` | 驗證 Host 標頭（縱深防禦） |
| 3 | `UseHsts()` | `UseHsts()` | 強制 HTTPS 傳輸安全標頭 |
| 4 | `UseRateLimiter()` | `UseRateLimiter()` | 流量限制（亦可於 Proxy 層執行） |
| 5 | `UseCors()` | `UseCors()` | 跨來源資源共用設定 |
| 6 | `UseAuthentication()` | `UseAuthentication()` | 身分驗證 |
| 7 | `UseAuthorization()` | `UseAuthorization()` | 權限授權 |

### 標準 Web 應用程式管線流程

例外處理必須放在最前端以攔截後續 Middleware 拋出的錯誤；靜態檔案（`UseStaticFiles`）應早於驗證與授權，以快速短路靜態資源請求。

```mermaid
flowchart LR
    Proxy["Reverse Proxy"] --> FH["ForwardedHeaders"]
    FH --> HF["HostFiltering"]
    HF --> EX["ExceptionHandler / HSTS"]
    EX --> SF["StaticFiles"]
    SF -->|靜態檔案命中| Short["直接回傳（短路）"]
    SF -->|動態請求| RT["Routing"]
    RT --> RL["RateLimiter / CORS"]
    RL --> AuthN["Authentication"]
    AuthN --> AuthZ["Authorization"]
    AuthZ --> EP["Endpoints（Razor / API）"]
```

```csharp
if (env.IsDevelopment())
{
    app.UseDeveloperExceptionPage();
}
else
{
    app.UseExceptionHandler("/Error");
    app.UseHsts();
}

app.UseHttpsRedirection();
app.UseStaticFiles();
app.UseCookiePolicy();
app.UseRouting();
app.UseAuthentication();
app.UseAuthorization();
app.MapRazorPages();
```

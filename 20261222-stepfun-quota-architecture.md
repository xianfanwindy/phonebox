# StepFun 配额接入 — 架构设计文档

> 日期：2026-12-22 · 配套规划：`20261222-stepfun-quota-plan.md` · 状态：**待审阅**

---

## 1. 架构结论

StepFun 复用项目现有的 **`KeyedQuotaReader` 共享脚手架**：一个 provider 只需提供"差异部分"（解析规则 + key 来源 + 是否启用 + URL + 间隔），调度/退避/拒绝窗口/隐藏停轮/key 指纹全部共享。新增代码集中在 **2 个新文件 + 既有文件的追加式改动**，不改动共享引擎。

这是 Kimi（提交 `ec0475e7`）/ Z.ai / Ollama 已验证的模式，风险最低、与上游风格一致。

## 2. 数据流

```
设置页 stepfun.apiKey  ─┐
环境变量 STEP_API_KEY   ─┴─> StepFunKeySource()
                                   │
                                   v
        RunUsageLoopAsync ──> StepFunTickAsync(now, ct)
                                   │
                                   v
                    KeyedQuotaReader.TickAsync()
                      ├─ 有页面显示? 否 -> 停轮/停放卡片
                      ├─ 有 key? 否 -> "add key" 提示卡
                      ├─ 拒绝窗口内? -> 不再发送
                      └─ GET api.stepfun.com/step_plan/v1/usage
                           (Bearer key) -> 200 JSON
                                   │
                                   v
                    StepFunQuota.Parse(json) -> KeyedReading
                      (Limits + Plan + Extra)
                                   │
                                   v
                    QuotaProvider("stepfun", "StepFun", ...) 
                                   │
                                   v
              Snapshot() core 数组 -> /api/quotas -> 面板组件
              (Quotas / CodexBar / Quota ring / Clock status)
```

## 3. 后端设计

### 3.1 `StepFunQuota.cs`（解析器，纯函数、无网络）

沿用 `ZaiQuota.cs` / `KimiQuota.cs` 结构：

```csharp
internal static class StepFunQuota
{
    internal const string UsageUrl = "https://api.stepfun.com/step_plan/v1/usage";
    internal const string KeyVariable = "STEP_API_KEY";

    internal readonly record struct Reading(IReadOnlyList<QuotaLimit> Limits, string? Plan, string? Extra);

    internal static string? PickKey(string? saved, Func<string?> environment) => ...;
    internal static string? ReadKey() => ...; // 进程 → Windows 用户/机器变量

    internal static Reading? Parse(string json)
    {
        // 1) root.quota.credit_buckets 必须是数组，否则 null（不可识别）
        // 2) 遍历每个 bucket:
        //      pct = used_percent（数值、有限、clamp 0-100）
        //            缺失/非法 -> (total - remaining)/total*100（total/remaining 为整数字符串）
        //            pct 仍不可用 -> 跳过该桶
        //      label = type 首字母大写（无 -> "Credit"）
        //      resetsAt = resets_at_ms (>0)，否则 null
        //      windowSec = null（Credit 池非固定窗口）
        //      severity = pct>=95 critical / >=80 warning / normal
        // 3) limits 为空 -> null（不可识别）
        // 4) plan = root.plan.name（缺省 null）
        // 5) extra = "剩余 {remaining:compact} Credit" + " · 到期 {expires_at_ms:d MMM}"
        //            到期取 bucket.expires_at_ms，其次 plan.subscription.expires_at_ms
        // 6) return new Reading(limits, plan, extra)
    }
}
```

- 容错：任何非法 JSON / 缺字段 → `null`（卡片显示"此版本无法识别的响应"，15 分钟后重试，不崩溃）。
- `quota.allowed=false` 且给出 `reason`：可选地作为卡片的 `Error` 提示（本期可作为增强项，默认不阻塞主流程）。

### 3.2 `QuotaMonitor.StepFun.cs`（注册，薄适配层）

完全对齐 `QuotaMonitor.Kimi.cs`：

```csharp
internal Func<string?> StepFunKeySource { get; init; } =
    () => StepFunQuota.PickKey(config?.Get().StepFun.ApiKey, StepFunQuota.ReadKey);

internal const long StepFunHealthyMs = 180_000; // 3 分钟
internal const string StepFunNoKeyMessage =
    "Add a StepFun API key in Settings › AI quotas & CodexBar, or set STEP_API_KEY";

private static readonly KeyedQuotaSpec StepFunSpec = new()
{
    Id = "stepfun",
    Name = "StepFun",
    DefaultPlan = "StepFun",
    NoKeyMessage = StepFunNoKeyMessage,
    Url = () => StepFunQuota.UsageUrl,
    HealthyMs = StepFunHealthyMs,
    Parse = (body, _) => StepFunQuota.Parse(body) is { } r
        ? new KeyedReading(r.Limits, r.Plan, r.Extra) : null,
};

private KeyedQuotaReader? _stepFunReader;
private KeyedQuotaReader StepFunReader => LazyInitializer.EnsureInitialized(
    ref _stepFunReader, () => new KeyedQuotaReader(
        StepFunSpec, () => Http, () => StepFunKeySource(), IsStepFunEnabled, log));
private QuotaProvider? _stepfun { get => _stepFunReader?.Current; set => StepFunReader.Current = value; }

internal bool IsStepFunEnabled() => config is null || config.Get().ShowStepFunQuota();
internal Task StepFunTickAsync(long nowMs, CancellationToken ct) => StepFunReader.TickAsync(nowMs, ct);
```

- `KeyedQuotaReader` 已提供：1–15 分钟退避、离线重试、429/503 + `Retry-After`、401/403 拒绝窗口（30 分钟，按 key 指纹+URL）、无识别响应 15 分钟、保留上次好读数、隐藏时停放卡片。
- 无 `Decorate`（StepFun 不需要特殊 User-Agent）。

### 3.3 `QuotaMonitor.cs`（接入点，4 处追加）

| 位置 | 改动 |
|---|---|
| 顶部类注释 | 增列 StepFun 数据源说明 |
| `Snapshot()` `core` 数组（:349） | 加入 `"stepfun"` |
| `Snapshot()` switch（:350–372） | `"stepfun" => GrokSelect(IsStepFunEnabled() ? _stepfun : null, external.FirstOrDefault(p => p.Id == id), now),` |
| `Snapshot()` 排除数组（:375） | 加入 `"stepfun"` |
| `RunUsageLoopAsync`（:648 附近） | 加 `try { await StepFunTickAsync(...); } catch ...` |

> `GrokSelect` 语义：StepFun 返回带百分比的读数（有 limits），与普通 provider 一致；若将来扩展为"纯余额"读数，可参照 Ollama 的处理。

### 3.4 `Config.cs`（配置模型）

- `AgentConfig`：在 `Kimi` 附近加 `public StepFunConfig StepFun { get; set; } = new();`（含 XML 注释）。
- `ShowStepFunQuota()`：`=> ShowProviderQuota("stepfun");`（默认不在列表 → false，直到用户勾选）。
- `StepFunConfig` 类（对齐 `KimiConfig`，约 :1784）：

```csharp
public sealed class StepFunConfig
{
    public string? ApiKey { get; set; } // write-only
    public JsonObject ForSettings() { /* apiKey -> apiKeySet */ }
    internal static bool KeepApiKey(AgentConfig? proposed, StepFunConfig stored) => ...;
    internal static void Redact(JsonObject root) { /* apiKey -> apiKeySet */ }
}
```

- `KeepSecretKeys()`（:2042 附近）：加 `kept |= StepFunConfig.KeepApiKey(proposed, current.StepFun);`
- `Normalize()`（:2720 附近）：`c.StepFun ??= new(); c.StepFun.ApiKey = ...Trim()/null;`
- `QuotaAccount.Providers`（:1813）：本期 D1=单账号时不加；若选多账号则加 `"stepfun"` 与 `Names["stepfun"]="StepFun"`。
- `SelectSettings`/白名单（:3627 附近）：确认 `stepfun` 被保留为可写字段。

### 3.5 `Program.cs` / `CodexBar.cs`

- `Program.cs`（:630 附近）：`StepFunConfig.Redact(settings);` —— 保证 GET 设置时 key 永不出本机。
- `CodexBar.cs`（:39 附近）：`Names` 字典加 `["stepfun"] = "StepFun";` —— CodexBar 模块的名称映射。

## 4. 前端设计

### 4.1 `settings.html`（设置页，约 6 处）

- 勾选框：`<label class="check"><input type="checkbox" id="cb_stepfun"> StepFun</label>`（放在 `cb_kimi` 附近）。
- 提示文案（data-i18n `s.quotas.stepfunHint`）：说明默认关闭、需 API key、key 只写、仅 `api.stepfun.com`、可设 `STEP_API_KEY`。
- 输入框 `stepfunKey`（password）+ 移除按钮 `stepfunKeyRemove`，绑定 `renderStepFunKey()`（照抄 `renderKimiKey()` 的 write-only 逻辑）。
- `ALL_PROVIDERS` 数组加 `'stepfun'`；`QUOTA_ACCOUNT_PROVIDERS` 视 D1 决定。
- 底部加载 `<script src="../panel/locale-zz-stepfun.js"></script>`。

### 4.2 `main.js`（面板渲染，1 处）

`Q_STYLE` 增加一条，选一个未被占用的配色（现有已用：claude 橙、zai 绿、kimi 品红、opencodego 青、minimax 粉……）。建议 StepFun 用蓝色系（如 `{ color:'#60a5fa', light:'#1e40af', logo:'跃' }`），最终以不冲突为准。

### 4.3 `index.html` + `locale-zz-stepfun.js`（多语言，2 处）

- `index.html` 在 locale 脚本区加 `<script defer src="locale-zz-stepfun.js"></script>`（放在 kimi 之后）。
- `locale-zz-stepfun.js` 用 `pbNightMerge` 深合并，为 25 种语言提供：
  - `s.quotas.stepfunKey` / `s.quotas.stepfunHint` / `s.quotas.removeSavedKey`（复用已有 key）
  - `catalog.StepFun` = 各语言名称（多数语言直接用 `StepFun`）
  - `s.quotas.accountsMoreHint` 若 D1=多账号需覆盖

### 4.4 `widgets.json`（组件选项，4 处）

在 `quotas`、`codexbar`、`clock.providers`、`quotaring.provider` 的 `choices` 列表各加 `["stepfun","StepFun"]`。（用脚本精确替换，避免破坏 JSON 长行。）

## 5. 测试设计

### 5.1 `StepFunQuotaTests.cs`（新增，假 HTTP、不联网）

照 `KimiQuotaTests.cs` 的 `Script`/`ListLog`/`Agent` 骨架：

| 用例 | 断言 |
|---|---|
| `TheCreditBucketGivesPercentPlanAndRemaining` | 解析示例 JSON：`Percent≈38.5625`、`Plan=Token-Plus...`、`Label=Subscription`、`Extra` 含剩余 Credit 与到期 |
| `FallsBackToTotalAndRemainingWhenPercentMissing` | 去掉 used_percent，用 `total/remaining` 算出百分比 |
| `BadBodiesAreNotReadings` | `not json` / `[]` / `{}` / 空 credit_buckets → null |
| `TheSettingsPageNeverSeesTheKeyAndASaveWithoutItKeepsIt` | KeepApiKey + Redact 行为 |
| `AKeyPublishesTheCardAndNeverTheKey` | 注入 key → tick → Snapshot 有 `stepfun` 卡、无 Error、URL 正确、序列化不含 key |
| `NoKeySaysHowToSetOneAndSendsNothing` | key=null → 不发请求、卡片 Error 含 "API key" |
| `ARefusedKeyIsNotSentAgainForAWhile` | 401 → "did not accept" → 60s 内不再发 |
| `A429WaitsForItsRetryAfter` | 429 + Retry-After → 遵守间隔 |

### 5.2 UI 测试

- `tools/ui-tests/stepfun-quota.spec.js`：设置页勾选、key 输入/移除、write-only 回显。
- `tools/ui-tests/i18n-coverage.spec.js`：名称列表加 `StepFun`，保证多语言 key 覆盖。

## 6. 构建与验证顺序

1. 新增 `StepFunQuota.cs`、`QuotaMonitor.StepFun.cs`、`StepFunQuotaTests.cs`。
2. 改 `Config.cs` → `QuotaMonitor.cs` → `Program.cs` → `CodexBar.cs`。
3. `dotnet build` 确认编译通过。
4. 跑 `StepFunQuotaTests`（过滤）→ 全绿。
5. 改前端（settings.html / main.js / index.html / locale / widgets.json）。
6. 跑 UI 测试 + i18n 覆盖测试。
7. 全量 Agent 测试回归。
8. `git add` 本次改动文件 → commit → push（SSH 443 优先，失败改 22）。

## 7. 与上游的关系

- 所有新增文件为本地定制，改动尽量"追加式"，减少与 upstream 未来合并的冲突面。
- 独立 commit，提交信息标注 `StepFun quota provider`，便于追溯与后续 rebase。

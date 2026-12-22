# StepFun 套餐用量配额接入 — 规划文档（PRD）

> 日期：2026-12-22 · 状态：**待审阅** · 范围：在 PhoneBox 桌面 Agent 中新增 StepFun（阶跃星辰 Step Plan）作为一个 AI 配额 provider

---

## 1. 背景与目标

- 用户在用的 AI 服务是 **StepFun（阶跃星辰 Step Plan）**，当前 PhoneBox 的配额 provider 列表里没有它。
- 目标：像 Z.ai / Kimi / Ollama 一样，在 **设置页可配置 StepFun API Key**，在 **AI 配额组件里显示 StepFun 套餐的 Credit 用量**，支持进度环、重置/到期时间、错误提示与多语言。
- 数据来源：官方 API `GET https://api.stepfun.com/step_plan/v1/usage`，请求头 `Authorization: Bearer <STEP_API_KEY>`。
- 遵守项目既有约定：key 只写不读（write-only）、只在有页面显示该配额时才轮询、key 只发给官方域名、不发到手机/日志。

## 2. StepFun API 分析（来自官方文档）

**请求**：`GET https://api.stepfun.com/step_plan/v1/usage`，Header `Authorization: Bearer $STEP_API_KEY`（无其他参数）。

**响应（教程示例）**：

```json
{
  "schema_version": 1,
  "observed_at_ms": 1767196800000,
  "scope": "personal_account",
  "account": { "id": "123456789012345678" },
  "plan": {
    "state": "known", "family": "token",
    "name": "Token-Plus-月付-官方原价",
    "subscription": { "id": "123456", "expires_at_ms": 1769875200000 }
  },
  "quota": {
    "state": "known", "allowed": true, "reason": null, "windows": [],
    "credit_buckets": [{
      "type": "subscription",
      "total": "1600000000", "remaining": "983000000",
      "used_percent": 38.5625,
      "resets_at_ms": null, "expires_at_ms": 1769875200000
    }]
  }
}
```

**关键字段**：

| 字段 | 含义 | 用途 |
|---|---|---|
| `plan.name` | 套餐名（如 `Token-Plus-月付-官方原价`） | 卡片副标题 Plan |
| `plan.subscription.expires_at_ms` | 订阅到期时间（Unix ms） | 卡片"到期"文案（兜底） |
| `quota.credit_buckets[].used_percent` | 已用百分比（float，0–100） | 进度环百分比（主） |
| `quota.credit_buckets[].total` / `.remaining` | 总额 / 剩余（Credit，整数字符串） | 兜底计算百分比 + "剩余 N Credit"文案 |
| `quota.credit_buckets[].resets_at_ms` | 额度重置时间（可为 null） | 卡片重置时间 |
| `quota.credit_buckets[].expires_at_ms` | 额度桶到期时间 | 卡片到期时间 |
| `quota.allowed` / `quota.reason` | 是否允许调用 / 拒绝原因 | 可用于错误提示 |
| `observed_at_ms` | 观测时间戳 | 数据新鲜度（可选） |

**认证失败**：HTTP 401，`{"error":{"message":"Incorrect API key provided","type":"invalid_api_key"}}` → 归入既有的"key 被拒绝"逻辑（30 分钟不再重试）。

## 3. 设计方案（结论先行）

采用项目已验证的 **`KeyedQuotaReader` + `KeyedQuotaSpec`** 模板（Z.ai / Kimi / Ollama 同款），新增一个 id 为 `stepfun`、名称为 `StepFun` 的 provider：

- **配置**：设置页新增 `stepfun.apiKey`（write-only）+ 环境变量 `STEP_API_KEY` 兜底；默认关闭（不在默认 provider 列表），勾选后才会轮询。
- **数据源**：`KeyedQuotaSpec` 固定 URL `https://api.stepfun.com/step_plan/v1/usage`，Bearer key，无自定义 UA。
- **解析**：`StepFunQuota.Parse()` 把每个 `credit_buckets[]` 映射成一个 `QuotaLimit`；`used_percent` 优先，缺失时用 `(total-remaining)/total` 兜底；`quota.windows` 当前文档为空且结构未公开，本期不解析（作为后续扩展点）。
- **展示**：进度环显示已用百分比，卡片文案显示套餐名 + 剩余 Credit + 到期/重置时间。
- **复用**：退避、429/503、401 拒绝窗口、隐藏时停轮、key 指纹等全部由 `KeyedQuotaReader` 提供，零重复实现。

### 3.1 字段映射表

| StepFun 响应 | PhoneBox 模型 | 说明 |
|---|---|---|
| `quota.credit_buckets[i]` | `QuotaLimit` | 通常一个桶（`subscription`） |
| bucket `.type` | `Label`（首字母大写，如 `Subscription`） | 无 type 时用 `Credit` |
| bucket `.used_percent` | `Percent`（clamp 0–100） | 优先 |
| `(.total-.remaining)/.total*100` | `Percent`（兜底） | 仅当 used_percent 缺失/非法 |
| bucket `.resets_at_ms` | `ResetsAt` | >0 才取，否则 null |
| bucket `.expires_at_ms` | `Extra` 文案（到期） | 也用于 Plan 到期兜底 |
| `plan.name` | `QuotaProvider.Plan` | 缺省 `StepFun` |
| `.remaining` / `.total` | `Extra` 文案（剩余 Credit） | 紧凑数字格式 |
| `Percent` | `Severity` | ≥95 critical，≥80 warning，否则 normal |

### 3.2 关键决策点（请审阅确认）

| # | 决策 | 推荐方案 | 备选 |
|---|---|---|---|
| D1 | 账号范围 | **单账号**（设置页一个 key 字段 + 环境变量），与 Kimi 初次接入一致 | 多账号（`quotaAccounts` 表，额外改动 2 文件） |
| D2 | 进度口径 | **用 `credit_buckets[].used_percent`**，最直观、与官方一致 | 只显示剩余 Credit 数字（无进度环，像 Ollama） |
| D3 | `quota.windows` | **本期不解析**（文档示例为空、结构未公开），留扩展点 | 尝试解析（结构不明，易误判，不建议） |
| D4 | 环境变量名 | `STEP_API_KEY`（官方文档示例） | 自定义（需同步文档与提示文案） |
| D5 | 默认开启 | **默认关闭**，用户在设置里勾选并填 key | 默认开启（无 key 时显示提示卡，体验较差） |

> 若无异议，按"推荐方案"实现；如需调整请直接指出（如 D1 改为多账号）。

## 4. 改动清单（约 20 个文件）

### 4.1 后端 C#（agent/PhoneBox.Agent）

| 文件 | 改动 | 类型 |
|---|---|---|
| `StepFunQuota.cs` | 常量（URL / KeyVariable）、`PickKey`/`ReadKey`（含 Windows 用户/机器变量）、`Parse()` 解析 credit_buckets | 新增 |
| `QuotaMonitor.StepFun.cs` | `StepFunKeySource`、`IsStepFunEnabled`、`StepFunSpec`（KeyedQuotaSpec）、`_stepfun`、`StepFunTickAsync` | 新增 |
| `Config.cs` | `AgentConfig.StepFun` 属性；`ShowStepFunQuota()`；`StepFunConfig`（ApiKey/KeepApiKey/Redact）；白名单、Normalize、SelectSettings | 修改 |
| `QuotaMonitor.cs` | 顶部文档注释；`Snapshot()` core 数组 + switch + 排除数组；`RunUsageLoopAsync` 轮询阶梯 | 修改 |
| `Program.cs` | `StepFunConfig.Redact(settings)`（key 只写不读） | 修改 |
| `CodexBar.cs` | `Names` 字典加 `["stepfun"]="StepFun"` | 修改 |
| `config.default.json` / `.linux.json` / `.macos.json` | `"stepfun": { "apiKey": null }` | 修改 ×3 |
| `settings.html` | `cb_stepfun` 勾选框 + 提示文案 + `stepfunKey` 输入框/移除按钮 + `renderStepFunKey()` + `ALL_PROVIDERS` / `QUOTA_ACCOUNT_PROVIDERS` + locale script | 修改 |

### 4.2 前端资源（android/app/src/main/assets/www）

| 文件 | 改动 | 类型 |
|---|---|---|
| `main.js` | `Q_STYLE` 加 `stepfun` 配色/logo | 修改 |
| `index.html` | 加载 `locale-zz-stepfun.js` | 修改 |
| `locale-zz-stepfun.js` | 25 种语言的 key 字段 / 提示 / 名称翻译 | 新增 |
| `locale-zz-more-accounts.js` | 多账号提示文案加 StepFun（仅 D1=多账号时） | 修改（可选） |

### 4.3 测试与文档

| 文件 | 改动 | 类型 |
|---|---|---|
| `agent/PhoneBox.Agent.Tests/StepFunQuotaTests.cs` | 解析单测 + key 脱敏 + 401/429/无 key 端到端（假 HTTP，不联网） | 新增 |
| `tools/ui-tests/stepfun-quota.spec.js` | 设置页勾选/key 输入 UI 测试 | 新增 |
| `tools/ui-tests/i18n-coverage.spec.js` | catalog 名称列表加 `StepFun` | 修改 |
| `widgets.json` | 4 处 provider 选项列表加 `["stepfun","StepFun"]`（clock / quotas / codexbar / quotaring） | 修改 |
| `docs/GUIDE.md` | StepFun 配额说明段落 | 修改 |
| `PRIVACY.md` | 外联服务清单加 `api.stepfun.com` | 修改 |
| `CHANGELOG.md` | Unreleased 条目 | 修改 |

## 5. 验收标准

1. **设置页**：勾选 `StepFun` 后可见 API key 输入框；保存后 key 只写不读（回显为 `apiKeySet`），可移除；不填 key 时可用 `STEP_API_KEY` 环境变量。
2. **配额卡**：填 key 并勾选后，AI 配额 / CodexBar / 配额环组件能显示 StepFun 卡片，进度环 = `used_percent`，副标题为套餐名，文案含剩余 Credit 与到期时间。
3. **隐私/安全**：key 只发往 `api.stepfun.com`，不进日志、不发手机；无页面显示时停止轮询；401 后 30 分钟内不重复发送；429 遵守 `Retry-After`。
4. **测试**：`StepFunQuotaTests` 全绿（假 HTTP，不联网）；UI 测试通过；i18n 覆盖测试通过。
5. **编译**：`dotnet build` / Agent 测试全套通过，无回归。
6. **多语言**：设置与组件文案在 25 种语言下有翻译（至少 en/zh 完整，其余回退 en）。

## 6. 风险与边界

- **API 结构漂移**：`credit_buckets` / `used_percent` 是官方文档字段，`quota.windows` 未公开结构 → 本期不解析，避免误判；解析失败时卡片显示"无法识别的响应"，不崩溃。
- **Credit 单位**：数字很大（如 16 亿），文案用紧凑格式展示，避免溢出卡片。
- **不支持操作**：只做只读配额查询，不涉及充值、订阅管理等敏感操作。
- **上游同步**：本项目 fork 自 upstream，新增文件为本地定制；后续 upstream 合并可能冲突，建议独立提交以便追溯。

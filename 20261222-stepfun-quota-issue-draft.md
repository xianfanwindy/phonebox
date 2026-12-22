# Issue draft (GitHub) — copy the two parts below

> File: `20261222-stepfun-quota-issue-draft.md` · 2026-12-22
> Target repo: `ersinkoc/phonebox` · Status: **published** — https://github.com/ersinkoc/phonebox/issues/2237
> Part A is the issue title, Part B is the issue body. Both are in English per CONTRIBUTING.md.

---

## Part A — Title

```
Add StepFun (Step Plan) as an AI quota provider
```

---

## Part B — Body

```markdown
## What does this do for the user?

I use StepFun (Step Plan) for my AI coding. PhoneBox already shows quotas for Claude, Codex, Z.ai, Kimi, Ollama and others, but StepFun is missing. I would like to see my Step Plan credit usage on the phone — the same progress ring, plan name, remaining credits and reset/expiry time as the other providers.

## Proposed approach

Add `stepfun` as a keyed quota provider, following the existing `ZaiQuota` / `KimiQuota` pattern on the shared `KeyedQuotaReader` (no new reader, no new widget, no new Settings card):

- **Source:** `GET https://api.stepfun.com/step_plan/v1/usage` with `Authorization: Bearer <STEP_API_KEY>`. This is the documented usage endpoint ([API docs](https://platform.stepfun.com/docs/zh/step-plan/usage)).
- **Reply mapping:** `plan.name` → plan label; `quota.credit_buckets[].used_percent` → progress ring; `remaining` / `total` → "credits left" line; `resets_at_ms` / `expires_at_ms` → reset/expiry time. `quota.windows` is empty in the documented example and its shape is not published, so I would leave it out for now.
- **Config:** a write-only `stepfun.apiKey` in Settings › AI quotas & CodexBar, with `STEP_API_KEY` as an environment fallback. Off by default (not in the default provider list), polled every 3 minutes only while an enabled page shows StepFun quotas.
- **Where it shows:** the existing AI quotas widget, CodexBar, Quota ring and Clock status line — it is a choice on those widgets, not a new widget.
- **Scope:** read-only quota display. No top-up, subscription management or other sensitive operations.

## Privacy and security

- The API key stays on the computer: write-only in Settings, never returned by the settings API, never sent to the phone or written to logs.
- The key is sent only to `api.stepfun.com`, the documented endpoint host.
- A PRIVACY.md row will list the host, what is sent, and how to turn it off (by not enabling the provider).
- The standard `KeyedQuotaReader` safeguards apply: a rejected key (401/403) is not retried for 30 minutes, 429/503 respects `Retry-After`, failures back off, and nothing is polled while the provider is hidden.

## Questions for maintainers

1. Are `stepfun` (card id) and `StepFun` (display name) the right identifiers?
2. Is one spec + parser + registration + tests + docs the expected shape for a provider here (as in the Kimi provider PR), or has the quota registry work changed where this should land?
3. Any preference on `STEP_API_KEY` as the environment variable name?

I am happy to open a pull request once the approach is confirmed. I can keep it to one focused PR with unit tests (fixture JSON, no network) and the UI/i18n coverage, and leave CHANGELOG.md and version numbers to you.
```

---

## Notes for the author (not part of the issue)

- Published at: https://github.com/ersinkoc/phonebox/issues/2237 (2026-12-22, via the logged-in Edge browser session).
- Link the docs in the issue body is a real, public StepFun docs URL — fine to include.
- Keep the discussion going until a maintainer replies; CONTRIBUTING.md requires an issue before a provider PR, and this also saves you from building something that has to be reshaped.
- Once confirmed, go back to `20261222-stepfun-quota-plan.md` for the implementation plan.

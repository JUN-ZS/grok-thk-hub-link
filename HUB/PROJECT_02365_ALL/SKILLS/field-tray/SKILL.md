---
name: field-tray
description: Field Tray (活流庫存) product skill for repo JUN-ZS/zest-cinder-prairie-meadow-start-at-10. Use when editing Field Tray, 活流庫存, QQQ inventory planner, engine.ts walk/todayCall, k lot wmax drift, or that App Builder workspace. Covers the whole product tree — engine, one-page UI, baked QQQ series, auth-off contract, and change rules. Not a live broker and not an Organ.
metadata:
  type: workflow
  version: "1.0"
  repo: JUN-ZS/zest-cinder-prairie-meadow-start-at-10
  asof: "2026-09-15"
---

# Field Tray

Product repo `JUN-ZS/zest-cinder-prairie-meadow-start-at-10`. Brand name **Field Tray** / 活流庫存. One-page QQQ inventory planner. Auth off. No database. No broker.

Platform sandbox rules still live in the repo `AGENTS.md`. This skill is the **product** contract. Domain truth is `src/lib/engine.ts` + `src/routes/index.tsx` + `src/data/qqq.json`.

## What this app is

- Input — baked daily QQQ bars `src/data/qqq.json` as `[date, px][]` (also copied at `public/data/qqq.json`).
- Core — `walk` simulates a path; `todayCall` answers 買 / 不買 for a user-stated held weight.
- Output — one route `/` (`src/routes/index.tsx`). Charts, add-log, multi-origin table, similar-state card.
- Formula shown on the page — 目標權重 = 慢牛漂 + k × |距前高|. 庫存只加唔減. 急插未止跌唔補滿. 每格 5%. 債底 4%.
- Footer already says 非投資建議. Keep that. Do not wire Futu, LIVE, Champion, or broker.

Engine formulas, regimes, action codes — `references/engine.md`.
Tree and do-not-touch surfaces — `references/tree.md`.

## Defaults (`DEFAULTS` in engine.ts)

| Key | Value | Meaning |
| --- | --- | --- |
| w0 | 0.1 | start weight |
| driftCap | 0.3 | slow-bull drift ceiling |
| driftPerYear | 0.05 | yearly drift step if D > -10% |
| k | 1 | crash multiplier |
| lot | 0.05 | one add grid |
| recDays | 5 | recovery window |
| cooldown | 60 | min bars between adds in `walk` |
| wmax | 0.5 | hard cap |
| bond | 0.04 | cash yield |
| nav0 | 500000 | start NAV (HKD display) |
| panicD | -0.25 | panic drawdown vs peak |

UI knobs — held ∈ {0,10,20,30,40,50}%; wmax ∈ {40…70}%; k ∈ {0.7,1,1.33,1.5}; origin presets 2014 / 2021-11 / 2000 plus full `ORIGINS` table.

## Change rules

1. Pull `engine.ts` before changing any number. UI copy must match the function that just ran — do not invent a second formula in JSX.
2. `todayCall` uses **52-week** drawdown `tape.D52`. `walk` / `action` / `regime` use **sample-path peak** `D`. Do not silently swap them.
3. Panic — `D <= -0.25` AND `r5 <= 0` → no add; target crash term is halved. Recovery is D still deep but r5 > 0.
4. Inventory never sells. No trim path. HOLD_RICH is correct when held > target after a bounce.
5. Auth stays OFF (`.grok/app-env.json` `VITE_AUTH_ENABLED=false`, `deploy.database=false`). Do not add login, `user_id`, or `@/lib/db` imports.
6. Do not fetch live market data unless the user explicitly asks to replace the bake. Until then edit `src/data/qqq.json` and keep `public/data/qqq.json` in sync.
7. Keep `__root.tsx` contracts — `<PreviewHostBridge />`, `<AuthProvider>`, no `og:*` meta, do not strip Grok PWA branding.
8. Speak 繁中 / 粵語 in UI strings. Title stays `Field Tray`.
9. This planner is research UI. 買 / 不買 is a grid suggestion, not an order.

## When editing

- Logic / labels / regimes → `src/lib/engine.ts` first, then the page.
- Layout / tokens / chart → `src/routes/index.tsx`, `src/styles.css`, `src/components/ui/*`.
- Display helpers → `src/lib/utils.ts` (`pct`, `hkd`, `cn`).
- Brand card → `src/lib/og/site.json` (title Field Tray, color `0c0d0b`).
- New route only if the user asks for a second surface. Default is the single `/` desk.

## Verify

`startup.sh` must keep `npm run dev` on `0.0.0.0:8080`. After product edits — typecheck + build, and confirm `/` still renders 今日訊號, knobs, chart, log, multi-origin table. Do not ask the user to open localhost.

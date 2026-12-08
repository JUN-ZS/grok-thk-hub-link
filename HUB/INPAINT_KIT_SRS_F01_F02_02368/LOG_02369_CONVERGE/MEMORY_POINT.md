# MEMORY_POINT · write 02369 · 雙人閃 / SRS 洞內升清 → FLF → A.R

> **給下一 AI（任意 chat）**：先讀本檔，再按「新圖對應」分類，再跑 `03_NEXT_AI_RUNBOOK.md`。  
> **Repo**：`JUN-ZS/grok-thk-hub-link` · **path**：`HUB/INPAINT_KIT_SRS_F01_F02_02368/LOG_02369_CONVERGE/`  
> **規格同目錄**：`../README.md` · `../TIMELINE_SET_AR_SPEC.md` · 洞件套與 PART 在同 HUB 樹。

---

## 0 · 一句話記憶

**雙人閃（1 solid 75AE SPIKY + 1 cyan wire）= 連通域分洞 4 件套 → 洞內 Mode1（region_edit + mask 硬閘）→ Mode2 只貼 255 回 WIDE → dual WIDE 當 solid 端 → FLF 五段 forward-only → A.R/DIRBUS。**  
禁：整幅 densify 當 inpaint · 未 gate · wire→solid · 長髮 · 未 peep 自封 0xFF · 未 STEP1 就 Mode1。

---

## 1 · 身份與角色（永遠對）

| 角色 | 標記 | 規則 |
|------|------|------|
| 女主 solid | `T1_SOLID_75AE` | **必附** `00_FACE_REF_75AE_SPIKY`；短刺金髮；禁長髮 |
| 青 wire | `T2_CYAN_WIRE` | **純** cyan 3D wire；**禁** wire 變 solid / flesh |
| 換景硬憲 | `ghost(F_t)≡solid(F_{t+1})` | 跨幀接龍；SET1→SET2 換景時 wire ghost 變下一 solid 語意 |
| 升清 | `格格NO.EXT+3 + PIPI` | 洞內 dens；臉 NCC 目標 ≥0.96（工具近似時 peep 為準） |
| 縮放 | 單次 LANCZOS 鎖 `measured_s` | 禁多次縮放漂 |
| 分洞 | 連通域 | 一洞一套：EXT · DENS · MASK · MIX |

---

## 2 · 檔名語法（新圖如何命名才對得上）

```text
{SET}_{ROLE}_{NN}_{KIND}.{ext}

SET   = SET1_CANYON | SET2_STORM_BRIDGE | SET{k}_{SCENE_SLUG}
ROLE  = T1_SOLID_75AE | T2_CYAN_WIRE | (無 ROLE 的全景鏡)
NN    = 01_MID | 02_CLOSE | 03_WIDE | 00_FULL_MASK | 01_EXT_ROI | 02_GEGE_DENS_REF | 03_EXACT_HOLE_MASK_0_255 | 04_SRS_MIX_INIT
KIND  見下表「新圖對應」
```

**四洞 4 件套（每洞缺一禁跑）**  
`{ID}_01_EXT_ROI` · `{ID}_02_GEGE_DENS_REF` · `{ID}_03_EXACT_HOLE_MASK_0_255` · `{ID}_04_SRS_MIX_INIT`  
其中 `ID = {SET}_{ROLE}`。

**全景三鏡（每 SET）**  
`{SET}_01_MID` · `{SET}_02_CLOSE` · `{SET}_03_WIDE` · 可選 `{SET}_00_FULL_MASK_0_255`

**臉**  
`00_FACE_REF_75AE_SPIKY.jpg`（全專案共用；新女主要新 FACE_REF 並改 ID 尾標）

---

## 3 · 新圖對應（下次丟圖時 AI 怎麼接）

見同目錄 **`NEW_IMAGE_MAP.md`**（決策樹 + 表格）。摘要：

| 你丟來的是… | 對應成… | 下一步 |
|-------------|---------|--------|
| 完整 4 件套洞 | 既有 Mode1→2 | 跑洞內路徑 |
| 只有 WIDE 全景 + 要升清人 | **先開洞**（mask 連通域）再 4 件套 | 勿直接整幅 i2i |
| 新景三鏡 MID/CLOSE/WIDE | 新 `SET{k}_{SLUG}` | 建 INDEX 行 + 可選洞 |
| 只換臉 / 新女主 ref | 新 `00_FACE_REF_*` | 只重跑 T1 Mode1b+gate |
| 只換姿 dens 金圖 | 換 `_02_GEGE_DENS_REF` | 重跑該洞 Mode1a |
| 時間線靜圖序列 | carrier / INDEX | 0.125s I-frame 規格 |
| dual WIDE 已 dens | FLF solid 端 | STEP3 |
| raw FLF PART | A.R 輸入 | STEP4 |
| 不明 | **?** Fail-Closed | 問人，不猜 |

---

## 4 · 管道 SEAL（當前 asof 2026-12-08）

| STEP | 狀態 | 產物關鍵名 |
|------|------|------------|
| 1 PREFLIGHT | `0xFF` | pack + PART00 I-frame |
| 2 洞內×4 + dual | `REVIEW_VISUAL` | `*_MODE2_*` · dual WIDE |
| 3 FLF 五段 stitch | `REVIEW_VISUAL` | `FLF_SET1_SET2_CHAIN_PART00` |
| 4 A.R→DIRBUS7 | **未做** | 下一 AI 優先 |

細節：`04_STATE_SNAPSHOT.json` · 改正史：`01_CORRECTION_CONVERGE_TIMELINE.md`

---

## 5 · 人令縮寫（跨 AI 通用）

| 令 | 義 |
|----|----|
| `GO_BATCH_N` | 同洞內路徑批 N 洞 |
| `GO_STEP3` | dual WIDE → FLF |
| `GO_STEP4` | A.R + DIRBUS |
| `REWORK_MODE1 <ID>` | 重跑真洞內 |
| `MAP_NEW` | 強制走 NEW_IMAGE_MAP |
| `?` | 不明 · Fail-Closed |
| `HOLD` | 停 |

---

## 6 · 下一 AI 開場模板（複製即用）

```text
READ FIRST (GitHub):
  https://github.com/JUN-ZS/grok-thk-hub-link/blob/main/HUB/INPAINT_KIT_SRS_F01_F02_02368/LOG_02369_CONVERGE/MEMORY_POINT.md
  + NEW_IMAGE_MAP.md + 03_NEXT_AI_RUNBOOK.md + 02_ANTI_PATTERNS.md

IF user attaches new images:
  run NEW_IMAGE_MAP decision tree → name files → then RUNBOOK steps.
ELSE continue STATE_SNAPSHOT next_ai_priority (usually STEP4).
MODE: Fail-Closed · 不明用 ?
```

---

## 7 · 硬連結

- 規格 README：`../README.md`
- 時間線 A.R 憲：`../TIMELINE_SET_AR_SPEC.md`
- 成片：`../../PROJECT_02365_ALL/MEM/POST_AR_TO_DIRBUS7_EDIT.md`（若 path 變以 HUB 搜 `POST_AR_TO_DIRBUS7`）
- 二進位 kit commit 參考：`f4eb8f7`

# UPSTREAM CONVERGENCE 02370 · 上游出圖收斂 × 大叫 AR! 接軌 DIRBUS 7 × 10-SET 30 鏡閉環憲

> **對應下游記憶點**：`HUB/MEMORIES/MEMORY_POINT_02369_DUAL_FLASH.md` · `HUB/MEMORIES/NEW_IMAGE_MAP_02369.md`（Commit `4fdef9c`）
>
> **目的**：讓上游出圖／打包端與下游升清／FLF／A.R／DIRBUS 7 端做到 **0 命名誤差、0 退回重做（REWORK）、100% 首尾閉環**。

## 1 · 上游五條自鎖收斂憲（對齊 `NEW_IMAGE_MAP_02369`）

1. **命名協議零誤差**：

   * 1 SET 嚴格 = **1 景 × 1 套服裝 × 3 段距離**：`{SET}_01_MID.jpg`（中景全相）、`{SET}_02_CLOSE.jpg`（迎景／近景）、`{SET}_03_WIDE.jpg`（遠景有影）。

   * 分洞 4 件套嚴格遵循 `{SET}_{ROLE}_{NN}_{KIND}`（`01_EXT_ROI / 02_GEGE_DENS_REF / 03_EXACT_HOLE_MASK_0_255 / 04_SRS_MIX_INIT`）；`ROLE` 只用 `T1_SOLID_75AE` 與 `T2_CYAN_WIRE`，遇第二實人必另立新 ID。

2. **首尾閉環鎖死**：

   * 跨組必守 `ghost(SET_k) ≡ solid(SET_{k+1})`，且第 N 組尾圖（`LOOP_CLOSE`）100% 回到第 1 組頭圖（`SET01_01_MID`），寫入 `TIMELINE_INDEX.json` 的 `loop_close_to`。

3. **上游三道出圖前硬閘（攔截 REWORK 於下游之前）**：

   * **臉鎖**：每次生圖必掛 `75AE SPIKY` 臉原圖，嚴禁 `long` 長髮。

   * **升清審臉**：先跑 `格格NO.EXT+3` + `PIPI`（`NCC >= 0.96`、`Chroma MAE < 1.5`）。

   * **連通域分洞**：`T1_SOLID` 與 `T2_CYAN_WIRE` 必須連通域分離並各自獨立實測 `(s, tx, ty)`，每洞 `match_corr >= 0.95` 才放行。

4. **載體體積雙軌分流（不再重複傳散圖＋MP4）**：

   * **≤ 3 SET**：直接交付 2.7K 滿血靜圖 4 件套（免附多餘 `0.1s` MP4）。

   * **≥ 10 SET（30 鏡以上）**：砍掉散裝 RGB 靜圖，只交 **`1 支 0.100s 強制 I-frame 載體 MP4`（30fps × 3 幀／鏡，CRF 17，禁 `faststart`）+ `~5 KB` 黑白 `0/255` 洞遮罩 + `TIMELINE_INDEX / INPAINT_MANIFEST.json`**，標明 `TYPE=TIMELINE_CARRIER_KIT`。

5. **機器可讀交接標頭**：每次交付必附 6 行標準標頭（`TYPE / SET_RANGE / ROLES_LOCKED / PREFLIGHT_PASSED / LOOP_CLOSE / NEXT_STEP_FOR_DOWNSTREAM`）。

## 2 · 「大叫 AR!」Prompt 的核心作用與 `DIRBUS 7` 接軌優化

在 `POST_AR_TO_DIRBUS7_EDIT.md` 中，FLF 生段核心 Prompt 寫死為：`BE WATER · 0.1s snap · forward-only · 大叫 AR! · 禁 reverse`。**「大叫 AR!」絕非裝飾詞，而是貫穿上游出圖 → A.R 節氣 → DIRBUS 7 鏡層的動力樞紐：**

| 環節 | 沒有「大叫 AR!」的常見死法 | 加上「大叫 AR!」後的收斂優化 |
| ----- | ----- | ----- |
| **上游 `02_CLOSE` 迎景與 FLF 補間** | 模型易出「面癱平推拳」（Poker Face），動作缺乏爆發張力 | 強制驅動口型張合（Kiai 吶喊）、眉眼緊鎖、肩頸發力與氣流迸發，讓迎景特寫與出招頂點具備真實武打動能 |
| **A.R 節氣器（`BE WATER → G50 → SNAP`）** | `0.1s SNAP` 與 `G50` 前向 50 跳切在平緩過渡幀，節奏散掉 | 「大叫 AR!」的瞬間形成明確視聽波峰（喊叫＋擊發＋塵霧／火花爆開），為 `BE WATER 0.4×`（蓄勢）→ `G50`（前向閃跳）→ `SNAP 7–8×`（定格爆破）提供天然硬切拍點 |
| **DIRBUS 7 鏡層（L1–L7 同 bus 共振）** | 推鏡、暗角與銳化各自為政，像硬疊濾鏡 App | **L2 `zoompan (1.0→1.06, pivot 0.48/0.42)`** 精準推向吶喊重心；**L4 `vignette (PI/4.5)` + L5 `eq comic (contrast 1.14 / sat 1.22)` + L6 `unsharp (5:5:0.85)`** 咬出臉部線條、金髮刺尖與青色線框網格的漫畫爆發力；**L7 粒子位（qi / sparks）** 直接鎖定在「大叫 AR!」拍點同步爆開 |

## 3 · 10-SET × 3 距離 = 30 鏡閉環規格（`SET01 → SET10 → LOOP SET01`）

* **總鏡數**：10 組獨立場景與服裝 × 3 段距離（`01_MID`、`02_CLOSE` 含「大叫 AR!」爆發張力、`03_WIDE` 遠景有影）= **30 鏡** + 尾幀閉環鎖回 `SET01_01_MID`（**31 強制 I-frame**）。

* **載體格式**：`1920×1080`、`30fps`、`0.100s`（3 幀／鏡）、總長 **`3.10s`**、`libx264 -crf 17`、禁 `-movflags +faststart`，附 `TIMELINE_INDEX_30SHOT.json`。

* **下一 AI 入口**：讀本檔 + `MEMORY_POINT_02369_DUAL_FLASH.md` + `TIMELINE_INDEX_30SHOT.json` → 抽針 → Mode 1→2 洞內升清 → 帶 `大叫 AR!` 跑 FLF → `A.R tempo → DIRBUS 7` 分 PART 出片。

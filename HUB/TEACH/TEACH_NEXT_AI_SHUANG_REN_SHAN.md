# 如何用 HUB 一切 · 教下一 AI「雙人閃」流程

**write** 02367 · **for** 下一窗 Grok / 任何接棒 AI  
**目的：** 唔靠聊天記憶 · 用 HUB 檔 **可複驗** 地學會並執行 雙人閃縮（SRS）。

---

## 0 · 一句給下一 AI

```text
你不是要「猜武打圖」· 你是要跑 HUB 上 LOCK 的 SRS 流水線：
中景 dens peep → 比例 s 縮（質不降）→ 反GRAB 入 EXT 有影遠景 → 1 solid + 1 cyan wire
→ 目視閘 → 可進 A.R / DIRBUS7。
錯圖進 KILL · 只認 GOLD。SPIKY 刺髮 75AE · 禁 long。
```

---

## 1 · HUB 地圖（先質後象 · 先讀後畫）

| 優先 | 路徑 | 用途 |
|------|------|------|
| **P0** | [`HUB/SKILLS/shuang-ren-shan-suo/`](https://github.com/JUN-ZS/grok-thk-hub-link/tree/main/HUB/SKILLS/shuang-ren-shan-suo) | **主技能** SKILL · CALL · REMEMORY · DEL 底 |
| **P0** | [`HUB/PROJECT_02365_ALL/`](https://github.com/JUN-ZS/grok-thk-hub-link/tree/main/HUB/PROJECT_02365_ALL) | ALL 技能核心 · DIRBUS7 POST · GOLD/KILL · 姿鏈 |
| **P0** | [`HUB/PROJECT_02366_FULL_SCAN/LOG/CONVERSATION_LOG_SEGMENTS_02366.md`](https://github.com/JUN-ZS/grok-thk-hub-link/blob/main/HUB/PROJECT_02366_FULL_SCAN/LOG/CONVERSATION_LOG_SEGMENTS_02366.md) | **S01–S59 逐段** 用戶改的意思 · 錯因 RANK |
| **P1** | [`02366 THUMBS/INDEX.json`](https://github.com/JUN-ZS/grok-thk-hub-link/blob/main/HUB/PROJECT_02366_FULL_SCAN/THUMBS/INDEX.json) + SHEET_00–05 | 全專案圖 **一圖一縮** · 對照教圖 |
| **P1** | `02365/MEM/POST_AR_TO_DIRBUS7_EDIT.md` | 成片後製：A.R tempo → DIRBUS 7 鏡 |
| **P1** | `02365/SKILLS/face-densify-soft-roi/` · `pipi-src-pass-review/` | 臉 dens 格格 · dens 對 SRC 審 |
| **P2** | `shengqing-huiwei` · `tiao-huan-kou` · `byte-hui` · `skill-taxonomy` | 升清 RETURN · FLF · BYTE dens · 定名 |
| **P2** | 既有 `HUB/SKILLS/shuang-ren-shan-suo/grok-*.jpg` | 金 face / EXT 有影 / 教 2D / dens 樣 |

**倉：** `JUN-ZS/grok-thk-hub-link` · branch `main`

---

## 2 · 下一 AI 開場讀序（硬）

```text
① 本文件 TEACH_NEXT_AI_SHUANG_REN_SHAN.md（或本 POST）
② SKILLS/shuang-ren-shan-suo/SRS_CALL.md + SKILL.md + REMEMORY.md + DEL 底
③ LOG S01–S59 的「改的意思」+ 文末 錯誤 RANKING
④ THUMB_SHEET 總板 目視教圖 / FAIL 例（長髮、無影、多 ghost、假 16:9）
⑤ DNA GOLD / KILL · face 現鎖
⑥ 若成片：POST_AR_TO_DIRBUS7_EDIT.md
然後先試 1 幀 TRUE 六步 · 目視過再批 F
```

**禁：** 未讀 CALL 就 text-to-image 亂開雙人；未對 GOLD 就用「最近一張」。

---

## 3 · 雙人閃流程（執行規格 · TRUE 六步）

```text
0  新中景 mid（75AE · SPIKY 刺天短立髮 · 不同 MOVE）
   1 solid 真人 + 1 pure cyan wire  twin（ghost(t)≡solid(t+1) 語意）
1  dens 大 · PIXEL 正源（格格2 soft / 格格3 ROI 臉 · 或 dens only）
2  GRAB/peep 虛邊 · BITE from dens · 完整人 · 禁半截
3  測 s = EXT人框 / peep大框 · resize peep 到 s
   ★ 比例↓ ≠ 質↓ · 禁 peep 再 i2i 當 dens
4  底座 = EXT 有影原圖（腳底塵影 sculou）· 禁無影再生座
5  外力 反GRAB： dens peep 置入 EXT · 虛實無邊界
   → 目視閘（身份/髮/影/人數/比例/seam）
   PASS 才寫 RECEIPT dens_id·ext_id·R_id · 進 GOLD
```

### 工具對照（Imagine）

| 步 | 工具 |
|----|------|
| mid | `imagine_reference_to_image`〔face SRC, style dens 樣〕 |
| dens | `imagine_image_to_image` 升清 only · 或 **face-densify-soft-roi 格格** |
| peep | `imagine_extract_subject` 或 soft grab |
| EXT | OUTPAINT/EXTEND **有影** plate · 可四向擴 ⅓ 比 |
| 反GRAB | `imagine_reference_to_image` **asset_ids=[EXT有影, dens peep]** |
| 審臉 | **pipi-src-pass-review** SRC=face · DEN=dens |
| 成片 | FLF 段 → A.R tempo → 可選 DIRBUS lens |

---

## 4 · 貼給下一 AI 的最短召回塊（REMEMORY）

直接整段貼：

```text
【REMEMORY 雙人閃縮 SRS · HUB 02349/02365/02366/02367】
LOAD:
  HUB/SKILLS/shuang-ren-shan-suo/{SKILL,SRS_CALL,REMEMORY,DEL 底}
  HUB/PROJECT_02366_FULL_SCAN/LOG/CONVERSATION_LOG_SEGMENTS_02366.md
  HUB/PROJECT_02365_ALL/{DNA/GOLD*,DNA/KILL*,MEM/POST_AR_TO_DIRBUS7_EDIT.md}
  face 75AE SPIKY = fd720d20 / hub 75aee949 · 禁 long hair
TRUE: dens大→GRAB虛 peep→s鎖(比例↓≠質↓)→EXT有影→反GRAB虛實無邊界→目視
禁: 無影座|inpaintX|硬ghost|降PIXEL peep|錯s假PASS|假EXTEND舊圖冒16:9|wire變solid|多ghost
律: ghost(t)≡solid(t+1) · 1 solid + 1 cyan wire · GOLD only · KILL 永不用 · Fail-Closed
出片: 遠中近 3 橋全圖 · 其餘縮圖 CANVAS · 先 SAVE 後貼 · ISO+輕dens 才貼
任務: 新雙人閃 MOVE=___ · 鎖75AE · 交 R + 六步板 + 目視 PASS/FAIL 真話
```

---

## 5 · 用「LOG + 縮圖」怎麼教（教學法）

| 教法 | 怎做 |
|------|------|
| **先負面** | 讀 LOG 錯誤 RANKING（降 PIXEL、無影、假 16:9、錯 RATIO PASS、長髮…）· 每條對 SHEET 上 FAIL 縮圖 |
| **再正面** | THUMB 中 TEACH_2D / C656 / SPIKY dens / 有影 R · 對照 TRUE 六步 |
| **逐段對照** | LOG S01–S59 每段「改的意思」= 用戶憲 · 當 test case |
| **一幀畢業考** | 只跑 F 一幀：mid→dens(格格)→peep→反GRAB→目視 · 寫 RECEIPT |
| **再批 F0–n** | 姿鏈 MOVE 不同 · 每幀 RECEIPT · 破表不進 A.R |
| **成片選修** | POST DIRBUS7 · 先 A.R tempo 再 lens · 禁 raw 當 A.R |

**縮圖不是裝飾：** `INDEX.json` 的 `src_name` + `phase` 用來指「這張是教 / FAIL / GOLD」。

---

## 6 · GOLD / KILL（下一 AI 的記憶替代）

```text
A.R / 雙人閃 每一幀源必須：
① id ∈ GOLD_WHITELIST（本 write / DNA 寫死）
② id ∉ KILL_BLACKLIST
③ dens peep 源 = 該幀 dens 原 · 非 R 再 peep · 非舊糊圖
④ EXT = 有影 · 非無影座
⑤ 禁「最近一張失敗再 i2i 清一次」當 PIXEL 源
破任一條 → Fail-Closed · 不生 / 不交
```

**DEL 底：** 見 `HUB/SKILLS/shuang-ren-shan-suo/DEL 底` · 開跑前對表。

---

## 7 · 掛接技能（何時叫誰）

| 技能 | 何時 |
|------|------|
| **shuang-ren-shan-suo** | 主鏈 · 永遠先 |
| **face-densify-soft-roi** | 要臉清、身景少動（格格2/3） |
| **pipi-src-pass-review** | dens 出後對 face SRC 審 |
| **shengqing-huiwei** | 高清人硬貼回風景 RETURN |
| **tiao-huan-kou** | 時間軸 dens pin · FLF 慢動 |
| **POST DIRBUS7** | 已有 AI 段 · 要導演節氣+鏡 |

---

## 8 · 驗收（下一 AI 交卷標準）

- [ ] 讀過 CALL + LOG RANKING  
- [ ] face **SPIKY** 75AE · 非 long  
- [ ] R：1 solid + 1 cyan · 有影 · 比例合理 · 無多 ghost  
- [ ] dens 同幀可 peep · 未二次降質  
- [ ] RECEIPT 有 dens_id · ext_id · R_id  
- [ ] FAIL 說 FAIL · 不明用 **?** · 不假 PASS  
- [ ] 若成片：有 EDIT · 非 raw  

---

## 9 · 用戶側「怎麼餵下一 AI」（你可複製）

```text
1) 開新窗 AI
2) 貼【REMEMORY 雙人閃縮】塊（本文件 §4）
3) 附 3 個 link：
   - HUB/SKILLS/shuang-ren-shan-suo
   - HUB/PROJECT_02366_FULL_SCAN（LOG+THUMBS）
   - HUB/PROJECT_02365_ALL（技能+DIRBUS+DNA）
4) 一句任務：MOVE=___ · 先 1 幀畢業考 · 過目視再批
5) 若偏航：貼 LOG 對應 Sxx「改的意思」+ 對應 FAIL 縮圖
```

---

## 10 · 與「應用」邊界

| 是 | 否 |
|----|-----|
| 可重複的 **影像流水線憲** | 不是即時交易/Quant Organ |
| HUB 檔 = 正源 | 不是聊天裡「我記得」 |
| 教下一 AI **執行+自檢** | 不是只生成一張好看圖 |

---

**SEAL** · TEACH_NEXT_AI · write **02367** · asof 2026-12-08T04:21:29.555224+00:00

主倉路徑（推上後）：
`HUB/TEACH/TEACH_NEXT_AI_SHUANG_REN_SHAN.md`
---

## 11 · PFWY 收斂版可貼召回卡（write 02368 · 收斂分解版）

```text
【REMEMORY 雙人閃縮 SRS × PFWY 收斂版 · HUB 02349/02365/02366/02367】
MODE: Fail-Closed · 字眼≡CapByte(0xFF/0x00)≡量度閘 · 不靠對話記憶 · 不明用 ? 禁假 PASS
LOAD（必讀序 ①→⑥）:
  ① HUB/TEACH/TEACH_NEXT_AI_SHUANG_REN_SHAN.md
  ② HUB/SKILLS/shuang-ren-shan-suo/{SKILL.md,SRS_CALL.md,REMEMORY.md,DEL 底}
  ③ HUB/PROJECT_02366_FULL_SCAN/LOG/CONVERSATION_LOG_SEGMENTS_02366.md（S01–S59 + 錯誤 RANKING 1–10）
  ④ HUB/PROJECT_02366_FULL_SCAN/{THUMBS/INDEX.json,BOARDS/THUMB_SHEET_00..05.jpg}（191 張正/反例）
  ⑤ HUB/PROJECT_02365_ALL/DNA/{GOLD_AR_02362.json,KILL_AR_02362_LONG_HAIR.json}
  ⑥ HUB/PROJECT_02365_ALL/MEM/POST_AR_TO_DIRBUS7_EDIT.md（成片 DIRBUS 7 鏡）
LINKS:
  - 技能：https://github.com/JUN-ZS/grok-thk-hub-link/tree/main/HUB/SKILLS/shuang-ren-shan-suo
  - 全圖+LOG：https://github.com/JUN-ZS/grok-thk-hub-link/tree/main/HUB/PROJECT_02366_FULL_SCAN
  - 技能包+DIRBUS+DNA：https://github.com/JUN-ZS/grok-thk-hub-link/tree/main/HUB/PROJECT_02365_ALL

GOLD / KILL 實鎖（02362–02366 現況）:
  - face_pipi_SRC = fd720d20-9edc-4ac8-a73f-4326b91f4de9（HUB 75aee949 · SPIKY 刺天短立髮 · 嚴禁 long）
  - GOLD EXT 有影 = 25ff8961-6ba3-4571-9a60-194df07dbe3e
  - GOLD F00 = mid:91c32cd3 / dens:81b5d399 / R:d551b748 · F01 = 格格3 dens 已鎖，R 待重抓
  - GOLD only · KILL_AR_02362_LONG_HAIR（12 張長髮）與一切失敗稿永不用

TRUE 六步流水線（不可跳步）:
  0 新中景（75AE SPIKY · 1 solid + 1 cyan wire · ghost(t)≡solid(t+1)）
  1 dens 大（PIXEL 正源 · 臉部用 face-densify-soft-roi 格格2/3 · 過 pipi-src-pass-review）
  2 GRAB/peep 虛邊（BITE from dens · 完整人含靴 · 鎖 dig/peep 一致）
  3 測 s = EXT人框/peep大框（比例↓ ≠ 質↓ · 禁 peep 再 i2i 降 PIXEL）
  4 底座 = EXT 有影原圖（保留原腳底塵影 · 禁無影空景 / 禁假 EXTEND 舊圖冒 16:9）
  5 外力 反GRAB：R = EXT有影·(1−Sp虛) + resize(peep_dens, s)·虛（虛實無邊界）→ 目視閘 → RECEIPT

負面 RANKING Top-10（觸發任一即 0x00 整鏈停機）:
  1.比例縮做成降PIXEL  2.無影底座/再生退影  3.假EXTEND舊圖冒16:9  4.錯RATIO假PASS  5.缺洞/留底/反GRAB循環
  6.長髮亂鎖女主  7.peep冒全片/非外力置入  8.wire↔solid互變/多ghost  9.未ISO+輕dens就貼  10.未EDIT當A.R

出片與糾偏憲:
  - 出片：遠中近 3 橋全圖 · 其餘縮圖 CANVAS · 先 ISO+輕dens → SAVE 後貼
  - 偏航：對號貼 LOG Sxx「改的意思」+ FAIL 縮圖；只準改 ["stage_order", "on_fail", "caps"]
  - 優先防範瓶頸：P2 鎖臉生圖（75AE SPIKY）與 P7 音軌 V83（A.R tempo / DIRBUS7）；殘餘逃逸 escD 未歸零須逐幀目視

任務啟動:
  MOVE=___
  規則：先跑 1 幀畢業考（TRUE 六步）→ 交 [RECEIPT(dens_id·ext_id·R_id) + 六步板 + 目視 PASS/FAIL 真話] → 目視通過再批 F。
```

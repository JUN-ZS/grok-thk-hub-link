# REMEMORY · 雙人閃縮 SRS

## 最小塊（每次可貼）

```text
【技能 REMEMORY · 雙人閃縮 SRS 02349】
TRUE:
  新中景 → dens大(PIXEL源) → GRAB虛 peep大 → 測s=EXT人框/peep
  → peep小 PIXEL鎖(比例↓≠質↓) → 底座=EXT有影原圖
  → 外力/虛邊 反GRAB(虛實無邊界) → 目視閘

公式:
  R = EXT有影·(1−Sp虛) + resize(peep_dens, s)·虛
  影 = EXT原腳底/塵  ¬ 再生
  peep = BITE from dens中景  ¬ 遠景重繪人

AVOID FAIL(?):
  A無影空景當底座  B大inpaint→X板  C硬疊ghost
  D peep再i2i降PIXEL  E手估/全框s  F閘綠假PASS

先解決RANK: 有影底座 > dens peep > 測s > 虛邊 > 目視
? = 未目視勿說死
身份: A75E solid + cyan wire 雙人閃 · 全身含靴 · Zoom no crop
```

## 鍵詞

dens / GRAB / peep / PIXEL鎖 / s / EXT有影 / 反GRAB / 外力 / 無影錯 / X板 / ghost / 目視閘 / c656 / eec / 02347 / SRS / 雙人閃縮

---

## PFWY 收斂版可貼召回卡（write 02368 · 收斂分解版）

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

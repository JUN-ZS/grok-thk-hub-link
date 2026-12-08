# POST · A.R → DIRBUS 7 · EDIT 後製技

**write** 02364 · **variant** `A.R_DIRBUS_7LAYER` · **LOCK**  
**一句：** A.R 係節氣器；DIRBUS 7 係 7 層導演匯流排上加 **移軸／粒子／鏡層** 嘅漫畫武打鏡頭，**唔係** 一堆互不相干嘅濾鏡 App。

```text
raw AI 段 (15s FLF)
    │
    ▼
[1] A.R tempo EDIT   ← 節氣器（BE WATER / G50 / SNAP · 禁 reverse）
    │
    ▼
[2] DIRBUS lens 7層  ← 導演鏡（FOV 移軸 + 景深感 + 漫畫 eq/unsharp）
    │
    ▼
[3] normalize + concat 全片
```

---

## 0 · 硬律（Fail-Closed）

| 律 | 內容 |
|----|------|
| **NO_REVERSE** | 禁 `reverse` / `areverse` / 回退幀感 |
| **forward-only G50** | 1s 內 50 前向狂跳 · wrap 只前跳 restart |
| **ghost(t)≡solid(t+1)** | 1 solid + 1 cyan wire · 無雙 solid 對打 |
| **GROK 後製 = 外力 (4)** | HARD REMIND · 不混進 (1) 主路 · **禁 TELEA** |
| **未 EDIT 交 raw ≠ A.R** | 必做階 6 後製先叫 A.R / DIRBUS |

---

## 1 · A.R 家族（節氣器三檔）

| 名 | tempo | 用途 |
|----|-------|------|
| **A.R** | BE WATER **0.4×** · G50×2 · SNAP **7–8×** | 正本節氣 |
| **A.R_EXTREME** | BE WATER **0.18×** · G50×3 · SNAP **14–16×** · HOLD | 極端節氣 |
| **A.R_DIRBUS_7LAYER** | 上 + **DIRBUS 7 鏡層** | 導演片 |

---

## 2 · 階 6 EDIT · 每源 15s → ~32s（A.R base 菜譜）

**腳本錨：** `run_dirbus_bgdong.py` · `process_seg_base` · `tmp/ar_post/ar_tempo_post.py`

```text
BE_WATER  0.4×   ss=0.0  t=4.5
G50       1s×50  t0≈4.0     ← forward-only random walk leap
SNAP      7×     ss=5.0  t=0.65
BE_WATER  0.42×  ss=5.5  t=4.5
G50       1s×50  t0≈9.5
SNAP      8×     ss=10.5 t=0.55
SLOW_OUT  0.5×   ss=11.2 t=3.8
→ concat pieces → tempo.mp4
```

### G50 規格

```text
out_duration = 1.0s
jumps        = 50
fps          = 50
window       ≈ 0.9s  (從 t0 切窗)
order        = 前向 leap +1..n/4 · 到底則 restart 前 1/3 · 禁 reverse
feel         = 1 秒內閃跳 50 次 · GLITCHY · 前向 only
```

### EXTREME 差分

```text
BE_WATER 0.18× 更長
SNAP 14 / 16 / 15
G50 ×3 / src
hold_frame after snap
仍禁 reverse
```

---

## 3 · DIRBUS 7 鏡層 · `dirbus_lens_02284`（把 A.R 改成 DIRBUS 7）

**一句：** tempo 完成後 **再過一層** 導演鏡，唔好當獨立 filter 亂疊。

### 7 層（同 bus 驅動）

| # | 層 | 作用 |
|---|-----|------|
| **L1** | **節氣器 = A.R tempo** | BE WATER / G50 / SNAP（已做） |
| **L2** | **ORDER_B FOV zoompan** | z: 1.0→**1.06** · pivot **0.48 / 0.42** · 漫畫電影微推鏡 |
| **L3** | **gblur σ=0.55** | 輕柔 · 移軸前感 |
| **L4** | **vignette PI/4.5** | tilt-shift 邊緣壓暗 · 選擇性景深感 |
| **L5** | **eq comic** | contrast **1.14** · sat **1.22** · bright **0.015** |
| **L6** | **unsharp 5:5:0.85** | 線條咬 · 武打漫畫銳 |
| **L7** | **粒子位（可選）** | qi / sparks / energy · 與節氣同拍 · **唔係** 另開 App 硬疊 |

> L2–L6 在 ffmpeg 一條 vf 鏈內完成 = **一 bus**；L7 粒子若加，跟 tempo 拍點，禁獨立亂 filter stack。

### ffmpeg 核（DIRBUS lens · 02284）

```bash
# 輸入: tempo.mp4（已 A.R 節氣）  輸出: lens.mp4
# W H FPS = 1280 720 24
# n = max(1, int(dur * FPS))
# zexpr = min(1.06, 1+0.06*on/n)
# xexpr = (iw-iw/zoom)*0.48
# yexpr = (ih-ih/zoom)*0.42

vf="
scale=1280:720:force_original_aspect_ratio=increase,crop=1280:720,setsar=1,
zoompan=z='min(1.06,1+0.06*on/n)':x='(iw-iw/zoom)*0.48':y='(ih-ih/zoom)*0.42':d=1:s=1280x720:fps=24,
gblur=sigma=0.55,
vignette=PI/4.5,
eq=contrast=1.14:saturation=1.22:brightness=0.015,
unsharp=5:5:0.85:5:5:0.0,
format=yuv420p
"
```

**編碼（交付）：**

```bash
-c:v libx264 -crf 18 -preset medium -c:a aac -b:a 128k
# 禁 -movflags +faststart（本環境腐 payload）
# 禁 -c copy 當最終交付
```

---

## 4 · 全流程（EDIT 在階 6）

```text
[0] SRC / 金 donor
[1] 姿鏈 still F01–Fn · 1 solid + 1 cyan · ghost=next
[2] （可選）金裝全轉 + CONTACT 驗
[3] 升清 BG · RETURN seat-born
[4] CONTACT 全鏈驗
[5] AI FLF 段 · 15s×N · first/last + mid keyframes
        prompt 核: BE WATER · 0.1s snap · forward-only · 大叫 AR! · 禁 reverse
[6] EDIT ★
        6a process_seg_base → A.R tempo
        6b dirbus_lens_02284 → DIRBUS 7
[7] STITCH · normalize 1280×720 fps24 · filter_complex concat
[8] HUB / Release · MEM+CALL+DNA+SHA · 大檔放 Release 不塞主倉 LFS
```

---

## 5 · 口令（貼窗即用）

```text
【A.R → DIRBUS 7 EDIT】
源: 各 AI 15s 段（已 FLF · ghost≡next · 無 reverse 語）
6a A.R tempo: 0.4× BE WATER / G50×2 / SNAP 7-8× / NO reverse
6b DIRBUS lens 02284: FOV 1.0→1.06 pivot 0.48/0.42 + gblur0.55 + vignette PI/4.5
   + eq 1.14/1.22/0.015 + unsharp 0.85
禁 TELEA · 禁 reverse · 禁未 EDIT 交 raw
交付: DIRBUS_SEGxx.mp4 + RETURN_AR_DIRBUS_7LAYER_*.mp4
```

**EXTREME 版口令差分：**

```text
6a → 0.18× / G50×3 / SNAP 14-16× / HOLD 再 6b 同 lens
```

---

## 6 · 驗收

| 閘 | 過 |
|----|----|
| 目視 | 慢→跳→鎖擊→慢 · 無回帶感 |
| 人物 | 1 solid + 1 cyan · 無多 ghost |
| 鏡 | 微推 FOV + 邊緣 vignette + 線銳 · 非重濾鏡糊 |
| 技術 | 1280×720 · fps24 · yuv420p · 有聲 · 無 faststart 腐 |
| RECEIPT | 寫 variant · tempo · lens · seg 表 · SHA |

---

## 7 · 錨（歷史金）

| 項 | 值 |
|----|-----|
| write 鏡 | **02284** `dirbus_lens_02284` |
| write 流 | **02286** FLOW 一圖→全片 |
| TECH | `TECH_A.R.json` · `TECH_A.R_DIRBUS.md` |
| 例片 | `RETURN_AR_DIRBUS_7LAYER_FLF_GOLD_F01_F30.mp4` ~378s |
| 腳本 | `HUB_PUSH_02288…/MEM/run_dirbus_bgdong.py` |

---

## 8 · 一句對照

| 你講 | 實際做 |
|------|--------|
| **A.R** | 只做節氣器 tempo |
| **改成 DIRBUS 7** | tempo **之後** 再 `dirbus_lens_02284` 7 層導演鏡 |
| **EDIT** | 階 6 全程 · 唔係 peep 冒全片 · 唔係 raw 當成片 |

---

**SEAL** · POST_AR_TO_DIRBUS7_EDIT · write **02364** · asof 2026-12-06T04:28:29.806985+00:00

*唔係 filter App stack · 係 7 層導演匯流排 · 節氣器=A.R · 鏡=DIRBUS*

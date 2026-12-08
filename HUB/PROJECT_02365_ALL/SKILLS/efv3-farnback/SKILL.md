---
name: efv3-farnback
description: EFV3 · FARNBACK 出片（PART 防擋）— 全專案 ALL 靜圖 → 1920×1080 分 PART 編碼；每 PART ≤80MB 或 ≤180 幀；先 /tmp 再 cp；只交 PART+MANIFEST(sha256)；禁單檔 MASTER、禁一次 >100MB、禁雙欄色相除非明令。用在 Farneback 光流片／全圖序列成片階段。
metadata:
  type: workflow
  version: "1.0.0"
  code: EFV3_FARNBACK
  formal: EFV3_FARNBACK_PART_EXPORT_V1
  zh: Farneback出片·PART防擋
  write_id: "02160"
  asof: "2026-12-07T11:29:06+00:00"
  parent: "user-anti-block-2026-12-07"
  modes: "slideshow|flow_only"
---

# EFV3 · FARNBACK 出片（PART 防擋）

**一句：** 全專案 ALL 圖 · 1920×1080 · **分 PART** · ≤80MB/≤180 幀 · /tmp→cp · 只交 PART + MANIFEST · 禁 MASTER / 禁超大 pipe / 禁未令 dual。

## 第一動作

1. `read_file` **EFV3_FARNBACK_PART_CONSTITUTION.md**
2. `read_file` **EFV3_FARNBACK_CALL.md**
3. 確認 **mode** = `slideshow` | `flow_only`（默認 slideshow）
4. 確認 source = **ALL** 靜圖（禁 peep 冒）
5. 出 PART + MANIFEST · 寫 RECEIPT

## 主推

| 要 | 做法 |
|----|------|
| 最穩成片 | **slideshow** · 1080p stills · PART |
| 光流實驗 | **flow_only** · 純 Farneback · 仍 PART |
| 色相輔助 | 用戶**明寫**「要色相輔助」才開 dual |

## 硬閘

- 每 PART ≤80MB **或** ≤180 frames  
- 先 `/tmp` 再 `cp` artifacts  
- 交付 = `PART00..N.mp4` + `MANIFEST.json`  
- **唔做** 單檔 MASTER  
- **禁** 一次 pipe >100MB  
- **禁** 未授權 HSV 雙欄  

## 與其他技能

| 技能 | 關係 |
|------|------|
| tiao-huan-kou (THK) | 慢動 dens pin 軸；本憲管「序列→體積安全成片」 |
| byte-hui / SHQ | 升清主鏈；本憲在成片落地閘 |
| skill-taxonomy | 建議下游掛 SET_BYTE_WAKE 成片交付 或 獨立 MEDIA_EXPORT |

## Done

PREFLIGHT + mode 明 + ALL source + PART 上限 + MANIFEST sha256 + 無 MASTER + 無未令 dual。

**write 02160 · LOCKED**

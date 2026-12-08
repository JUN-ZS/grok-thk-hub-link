---
name: tiao-huan-kou
description: 跳環扣 THK — 原片時間軸 dens pin 慢動作成片憲。HALF2X／0.5s grid／LOCK FLF／HOLD／小升清／AB+IC paste／都試成片 A–G；棄用 K01–K14 入憲。用在 fei still-frames、A.mp4 拉長、dens 幾何鎖、禁 peep 冒全片。MEDIA 正源軸（01771）· 30s+ MORPH（01786/01787）· STITCH連接縫算心法（01853 必讀）。
metadata:
  type: workflow
  version: "1.7.0"
  code: THK
  formal: TIAO_HUAN_KOU_V1
  zh: 跳環扣
  write_id: "01765+01774+01779+01787+01853+01859"
  canonical: "TIAO_HUAN_KOU_CANONICAL.md"
  call: "TIAO_HUAN_KOU_CALL.md"
  name_card: "TIAO_HUAN_KOU_NAME.md"
  registry: "REGISTRY.json"
  lock: "CONSTITUTION_LOCK_01853.json"
  asof: "2026-11-18T13:48+08"
  gold_hero: "4cfde85e-d3aa-4187-b21e-a64f40f25835"
  gold_media30: "b1ce1185-7d23-46ca-a3db-8a654285690d"
  dens_parent: "GEGE_NO_EXTPLUS3_HYBRID_V1"
  preflight_required: true
  stitch_lian_required: true
  stitch_lian: "THK_STITCH_LIAN_V1.md"
  source_axis: "MEDIA/fei_A_0-140.mp4 continuous ONLY"
---

# 跳環扣（THK）v1.5.0

**唯一憲本：** `TIAO_HUAN_KOU_CANONICAL.md`  
**立刻卡：** `TIAO_HUAN_KOU_CALL.md`  
**LOCK：** **01787**（含 A13 MEDIA 軸）

## 一句

原片姿 →（MEDIA 抽針）→ dens/soft 環 → **HOLD 真姿** 或 **LOCK FLF MORPH hero** 扣成慢片。

## 記憶點（必背 · 01787）

1. **WRONG 片源：** dens hub still 索引當弧（01770）→ 用戶「你誤會了」  
2. **改正軸：** `MEDIA/fei_A_0-140.mp4` 連續 145 幀抽 PIN（audit **01771**）  
3. **禁再犯：** `hub_gege_hybrid_ext3` 不當片源軸；01785 dens morph **DEL**  
4. **30s+ MORPH 新法：** `THK_MEDIA_MORPH_FLF_30_V1` · K=16 · gap=2 · 3×eng10 · 金 **01786**  
5. **stretch：** 1s 原點 → gap_out 成片（本秒加倍感）；`T=(K−1)×gap`  
6. **N>6：** A7-S de-overlap / A11 角色 / A12 T_natural 禁 setpts 壓

## 第一動作

0. **多窗／stitch／30s+ 必先** `read_file` **THK_STITCH_LIAN_V1.md**（**STITCH連** 算心法 · 禁盲ε）  
1. `read_file` **TIAO_HUAN_KOU_CANONICAL.md**（含 §17 · §18 STITCH連）  
2. `read_file` **TIAO_HUAN_KOU_CALL.md**  
3. 確認片源 = **連續正源**（ffprobe + path）  
4. 選片碼 · 出片 + RECEIPT · 宣稱分級  

## 主推

| 要 | method |
|----|--------|
| 真姿 | A `THK_HALF2X_DENS_HOLD_V1` |
| **hero 10s 級** | **D** soft LOCK FLF（SUB6） |
| **hero 30s+ MEDIA** | **`THK_MEDIA_MORPH_FLF_30_V1`** |
| **hero 30s LOOP 闭针** | **`THK_MEDIA_MORPH_FLF_30_CLOSED_V1`** |
| 真姿 ≥30s | HOLD stretch（非 dens-hub 軸） |
| 身份板 | G peep |

## Done

PREFLIGHT + **source_axis=連續正源** + 映射可核 + 片碼宣稱 + N>6 **STITCH連（k*算）** + 禁 dens-index 冒源 + 禁盲ε + 禁 stitch scale。

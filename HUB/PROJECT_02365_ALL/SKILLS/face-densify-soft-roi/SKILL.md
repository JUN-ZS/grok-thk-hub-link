---
name: face-densify-soft-roi
description: 憲技格格2／格格3／格格NO.2+3／格格NO.EXT+3 — 格格2 soft全幅；格格3 soft→ROI羽化貼SRC；NO.2+3=I2I身+格格3臉；NO.EXT+3=EXT身色鎖+格格3臉（色鎖預設）。peep SRC|格格2|格格3|hybrid。用在 fei still-frames、眼位不亂、禁I2I變衣、身景策略分流。
metadata:
  type: workflow
  version: "1.4.0"
  code: FACE_DENSIFY_SOFT_ROI
  formal: FACE_DENSIFY_SOFT_ROI_V1
  zh: 格格2／格格3／格格NO.2+3／格格NO.EXT+3
  憲名: "格格2,格格3,格格NO.2+3,格格NO.EXT+3,白噪殺重建,線條鎖白殺反扣"
  codes: "GEGE2,GEGE3,GEGE_NO_2PLUS3,GEGE_NO_EXTPLUS3,FACE_WNOISE_KILL,FACE_LINE_WNOISE_REV"
  formal_methods: "GEGE2_SOFT_FULL_V1,GEGE3_SOFT_ROI_PASTE_V1,GEGE_NO_2PLUS3_HYBRID_V1,EXT_Y_UNSHARP_V1,GEGE_NO_EXTPLUS3_HYBRID_V1,FACE_WNOISE_KILL_REBUILD_V1,FACE_LINE_LOCK_WNOISE_REVERSE_V1"
  write_id: "01760"
  write_gege3: "01761"
  write_gege_no_2plus3: "01762"
  write_gege_no_extplus3: "01763"
  write_face_line_wnoise: "01764"
  canonical: "GEGE_CANONICAL.md"
  name_card: "GEGE_NAME.md"
  call_card: "GEGE_CALL.md"
  asof: "2026-11-15T18:25+08"
  peep_cols: "SRC | 格格2 | 格格3 | 格格NO.2+3 | 格格NO.EXT+3"
  gold_range: "A_0019–A_0033; NO.EXT+3 full A_0000–A_0140"
  qa_chain: "PIPI_SRC_PASS_REVIEW"
  no_a8b: true
  preflight_required: true
  default_hybrid_color_lock: "GEGE_NO_EXTPLUS3_HYBRID_V1"
---

# 格格2／格格3／格格NO.2+3／格格NO.EXT+3（已入憲 v1.3）

**憲本：** `GEGE_CANONICAL.md` **v1.2**（唯一）  
**正名／立刻卡：** `GEGE_NAME.md` · `GEGE_CALL.md`  
**鎖：** 01760 格格2 · 01761 格格3 · 01762 格格NO.2+3 · **01763 格格NO.EXT+3**  
**REGISTRY：** `REGISTRY.json`

## 一句

| 憲名 | 一句 |
|------|------|
| **格格2** | soft 全幅極輕 densify · 鎖眼 · NO A8B |
| **格格3** | soft→ROI dens→羽化貼 **純 SRC** · 身景 100% 原像素 |
| **格格NO.2+3** | **各取**：I2I 格格2 身清（不動臉）+ 格格3 臉 · 貼身清底 |
| **格格NO.EXT+3** | **各取**：**EXT Y-unsharp 身清（色=SRC·無 I2I）** + 格格3 臉 · **色鎖預設** |
| **白噪殺重建** | plate 臉去塑皮 · σ=7 · **無 I2I** · PIPI PASS |
| **線條鎖白殺反扣** | I2I peep 反殺 · 線鎖+白殺去底模 · peep 用／plate 不默認 |

## 方法表

| method_id | 憲名 | hub |
|-----------|------|-----|
| `GEGE2_SOFT_FULL_V1` | 格格2 | `hub_face_only_soft/` |
| `GEGE3_SOFT_ROI_PASTE_V1` | 格格3 | `hub_soft_roi_paste/` |
| `GEGE_NO_2PLUS3_HYBRID_V1` | 格格NO.2+3 | `hub_gege_hybrid_23/`（身 `hub_gege2_body_only/`） |
| `EXT_Y_UNSHARP_V1` | EXT 身清 | `hub_gege2_ext_dens/` |
| `GEGE_NO_EXTPLUS3_HYBRID_V1` | **格格NO.EXT+3** | `hub_gege_hybrid_ext3/`（身 `hub_gege2_ext_dens/`） |
| `FACE_WNOISE_KILL_REBUILD_V1` | **白噪殺重建** | face-post / rebuild（plate） |
| `FACE_LINE_LOCK_WNOISE_REVERSE_V1` | **線條鎖白殺反扣** | `trial_face_line_lock/`（peep 反殺） |

## 格格NO.EXT+3 pipeline（LOCK · write 01763）

```
1 SRC → EXT Y-unsharp amount=0.55 radius=1.2（Y-only · 無 I2I）
2 YuNet SRC score-max
3 SRC 臉橢圓硬還原 → hub_gege2_ext_dens
4 臉 dens：soft+COL3 或 face Y-unsharp 0.45
5 blend dens0.30 · SRC_face0.60 · softpath0.40
6 ellipse feather → EXT canvas
7 hub_gege_hybrid_ext3
```

詳見 `GEGE_CALL.md` · `METHOD_EXT_Y_UNSHARP.md` · 混比同格格3。

## 分流

- 只要臉清、身原樣 → **格格3**
- 只要全幅臉微清 → **格格2**
- 要身清+臉清且 **可接受 I2I 身塑** → **格格NO.2+3**
- 要身清+臉清且 **色鎖／禁變衣** → **格格NO.EXT+3（預設 hybrid）**

## peep

- 經典：`SRC | 格格2 | 格格3`
- 各取 I2I：`SRC | I2I身清 | 格格NO.2+3`
- **各取 EXT：`SRC | EXT | 格格NO.EXT+3`** · COVER／RATIO16 · 禁硬拉

## 臉線鎖白殺（write 01764 · v1.4）

- formal: `FACE_LINE_LOCK_WNOISE_V1`  
- ① plate 默認：`FACE_WNOISE_KILL_REBUILD_V1` σ=7  
- ② I2I peep 反殺：`FACE_LINE_LOCK_WNOISE_REVERSE_V1` line+wnoise  
- 詳：`METHOD_FACE_LINE_LOCK_WNOISE.md` · lock `CONSTITUTION_LOCK_01764.json`  
- 硬軌：plate 臉後處理禁 I2I；I2I 反殺不得未審標 PASS  

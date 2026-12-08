---
name: pipi-src-pass-review
description: 皮皮畫 densify 出圖後對原通行審查（全圖分佈+區域掃描+臉A8B骨相閘）。色相/PIXEL/臉骨超限=FAIL，微清可過，改太多才不過審。用在 fei still-frames、HUB_PIPI_ACTIVE、ACTIVE ALL、手袖光點、matte fabric、鎖臉。
metadata:
  type: workflow
  version: "1.1.0"
  code: PIPI_SRC_PASS_REVIEW
  formal: PIPI_SRC_PASS_REVIEW_V1_1
  zh: 對原通行審查
  asof: "2026-11-14T17:05+08"
  write_id: "01751"
  chain_bind: "ACTIVE ALL + 追光 + 通行審查 + 反射生"
---

# 對原通行審查（PIPI_SRC_PASS_REVIEW_V1.1）

## 一句

**出原一圖 → 對照 SRC → 全圖 + 區域 + 臉A8B → 超限=FAIL → 調過再生。**  
純升清相似可過；材質改寫 / **臉改太多** 不過審。

## 三掃描

| 層 | 掃什麼 | FAIL 例 |
|----|--------|---------|
| **全圖分佈** | Lab / hue / residual 發明光點 | 衣料全域 glitter |
| **區域掃描** | 6×6 tiles invented residual | 手袖發明光點 |
| **臉 A8B 風** | YuNet 臉 ROI：NCC / edge / MSE / landmarks vs **本幀 SRC** | 骨相漂、換臉、五官重寫 |

### 臉閘原則（對齊 a8b 精神，本鏈鎖的是 SRC 臉）

- 身份／骨相：**不漂**（NCC、edge、landmarks）
- 微孔／睫毛／清晰：**可過**（不要求 pixel-exact）
- **只有改變太多才 FAIL** — 不是任何 densify 差分都殺
- landmarks 單獨抖動 + 高 NCC ≠ FAIL；須配合 NCC/edge 結構變弱才硬殺（複合閘）
- densify 路徑鎖 **該幀 SRC 臉**（姿／角已鎖）；跨幀統一身份才另走 a8b ref 鏈

## 執行

```bash
python3 SETS/PIPI_SRC_PASS_REVIEW/pipi_src_pass_review.py \
  --src SRC.png --den DEN.jpg --out-json QA.json --overlay QA.jpg
# --no-face 可關臉閘（不建議）
# exit 0 PASS · exit 2 FAIL
```

模型：`SETS/PIPI_SRC_PASS_REVIEW/models/face_detection_yunet_2023mar.onnx`

## FAIL 後

1. 讀 `FACE_A8B:*` / `GLOBAL_*` / `REGIONAL_*`
2. prompt 收緊：matte fabric + **exact face bone / eye shape / iris brown as source**
3. pure i2i 再生 → 再審 → PASS 才 hub

## 上游 densify 路徑（臉 · 不鎖 A8B）

出圖可走技能 **`face-densify-soft-roi`**（`FACE_DENSIFY_SOFT_ROI`）：

| peep 格 | 代碼 | 說明 |
|---------|------|------|
| **格格2** | `GEGE2_SOFT_FULL_V1` | soft 全幅極輕 densify · 鎖眼 · NO A8B |
| **格格3** | `GEGE3_SOFT_ROI_PASTE_V1` | soft→ROI dens→橢圓羽化貼 SRC · 身景 100% 原像素 |
| **格格NO.2+3** | `GEGE_NO_2PLUS3_HYBRID_V1` | 各取：身清(格格2) + 臉改(格格3) · hub_gege_hybrid_23 |

審查時 `--src` = 本幀 SRC，`--den` = soft 或 paste hub。臉閘仍鎖 **SRC 臉**。

## 金例

- A_0008 glitter coat → fabric FAIL（舊）
- A_0008 PASS densify → face_ncc≈0.98 · landmark_err≈0.018 → **PASS**
- 合成臉 warp → face_ncc 0.80 → **FACE FAIL**

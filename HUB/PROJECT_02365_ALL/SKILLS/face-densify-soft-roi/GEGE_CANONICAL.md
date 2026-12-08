# GEGE_CANONICAL · 格格2／格格3／格格NO.2+3／格格NO.EXT+3／臉線鎖白殺 唯一憲本 v1.3
> **唯一權威** · write **01760** · **01761** · **01762** · **01763** · **01764** · asof 2026-11-15T18:25+08  
> 路徑：`/root/.grok/server-skills/face-densify-soft-roi/GEGE_CANONICAL.md`  
> 執行前必讀本檔；未升 version 的「新混比／新 prompt」一律草案，不得標 COMPLETE 成功。

## 一句正典

peep 經典三欄：**SRC | 格格2 | 格格3**。  
**格格NO.2+3** = 各取：格格2 **I2I 全畫面清（不動臉）** + 格格3 **臉改**。  
**格格NO.EXT+3** = 各取：**EXT Y-unsharp 身清（無 I2I · 色鎖）** + 格格3 **臉改** · **色鎖首選身清槽**。  
不鎖 A8B；眼幾何硬鎖；改混比須升憲。

## 憲位四法（每 RUN 凍結）

| method_id | 憲名 | 種類 | 終態 hub | 身景 | 臉 |
|-----------|------|------|----------|------|-----|
| **GEGE2_SOFT_FULL_V1** | 格格2 | densify 全幅 i2i | `hub_face_only_soft/` | 可微改 | soft 微清 |
| **GEGE3_SOFT_ROI_PASTE_V1** | 格格3 | ROI dens+paste | `hub_soft_roi_paste/` | **100% SRC** | soft路徑+SRC重混 |
| **GEGE_NO_2PLUS3_HYBRID_V1** | **格格NO.2+3** | hybrid I2I 身 | `hub_gege_hybrid_23/` | **身清 I2I** | **格格3 貼身清底** |
| **GEGE_NO_EXTPLUS3_HYBRID_V1** | **格格NO.EXT+3** | hybrid **EXT** 身 | `hub_gege_hybrid_ext3/` | **身清 EXT·色=SRC** | **格格3 貼 EXT 底** |

依賴：
- 格格3 經典鏈：`SRC → 格格2 → 格格3`（貼純 SRC）
- 格格NO.2+3：`SRC → I2I 身清 → SRC臉硬還原 → 格格3 臉貼身清底`
- **格格NO.EXT+3：`SRC → EXT Y-unsharp → SRC臉硬還原 → 格格3 臉貼 EXT 底`**（**禁 I2I 身**）

## 硬軌（永不放寬）

1. **NO A8B**  
2. **VERY LOW strength**（I2I 槽）／EXT 槽 **amount 凍結 0.55**  
3. **硬鎖眼**  
4. **格格3 經典** 身景 100% SRC  
5. **YuNet score-max**（禁最大面積）  
6. **混比凍結** dens_over_soft=0.30 · src_face=0.60 · softpath=0.40  
7. **peep ratio** COVER / RATIO16；禁硬拉  
8. **QA** 可選／全段 **PIPI_SRC_PASS_REVIEW** · 臉閘鎖本幀 SRC  
9. **hybrid 專軌**  
   - 身清後必須 **SRC 臉橢圓硬還原**（不動臉）再貼格格3 臉  
   - 貼回 **canvas = 身清底**，不是純 SRC  
   - 臉改步驟／混比／羽化 **同格格3 憲鎖**  
10. **格格NO.EXT+3 專軌**  
    - 身清 **禁止 I2I**（Y-unsharp only · chroma 鎖 SRC）  
    - 解決 I2I 變衣／變色（A_0034 類）  
    - **色鎖／對原通行** 時 **預設用 EXT 身**，不用 NO.2+3 I2I 身  

## 格格2 · LOCK

- tool: `imagine_image_to_image` · prompt `PROMPT_COL2_SOFT_FULL.txt`  
- map status: `COMPLETE_*_GEGE2` / `FACE_ONLY_SOFT`

## 格格3 · LOCK

```
1 soft hub（格格2）
2 YuNet box on SRC (score-max)
3 crop soft @ box → densify crop
4 mid = soft*0.70 + dens*0.30
   face = SRC_face*0.60 + mid*0.40
5 elliptical Gaussian feather → pure SRC
```

## 格格NO.2+3 · LOCK（write 01762）

```
1 SRC → i2i PROMPT_GEGE2_BODY_ONLY（身/大衣/鍵/景 only · 臉宣稱不動）
2 YuNet SRC score-max
3 SRC 臉橢圓硬還原 → hub_gege2_body_only
4 soft 臉 crop → densify PROMPT_COL3
5 blend 同格格3（0.30 / 0.60 / 0.40）
6 ellipse feather → hub_gege2_body_only canvas
7 out hub_gege_hybrid_23
```

- status: `COMPLETE_RANGE_GEGE_NO_2PLUS3`  
- 注意：I2I 身可能改物料色 → 色鎖場景改走 **格格NO.EXT+3**

## 格格NO.EXT+3 · LOCK（write **01763**）

```
1 SRC → EXT Y-unsharp amount=0.55 radius=1.2（Y-only · chroma=SRC）
2 YuNet SRC score-max
3 SRC 臉橢圓硬還原 → hub_gege2_ext_dens     # 不動臉 + 色鎖身
4 臉 dens：
   a) 有 soft+COL3 dens crop → 同格格3
   b) 否則 face Y-unsharp amount=0.45 作 dens 源（仍無 I2I 身）
5 mid = soft*0.70 + dens*0.30
   face = SRC_face*0.60 + mid*0.40
   （無 soft 時 soft:=SRC_face）
6 ellipse feather → hub_gege2_ext_dens canvas
7 out hub_gege_hybrid_ext3
```

- body formal: `EXT_Y_UNSHARP_V1` · 見 `METHOD_EXT_Y_UNSHARP.md`  
- status: `COMPLETE_RANGE_GEGE_NO_EXTPLUS3`  
- 金：trial A_0019–33 · 1–40 · **全段 A_0000–A_0140 PIPI 141/141**  
- reel：`HUB_GEGE_HYBRID_EXT3_0-140_25fps.mp4`


## 臉線鎖白殺 · LOCK（write **01764**）

臉後處理雙槽（**不改身景** · 橢圓臉 only）。詳 `METHOD_FACE_LINE_LOCK_WNOISE.md`。

### ① FACE_WNOISE_KILL_REBUILD_V1 · 白噪殺重建（**plate 臉後處理默認**）

```
1 plate = 格格NO.EXT+3 / densHYB+格 / hub_gege_hybrid_ext3
2 YuNet SRC score-max → ellipse feather40
3 白噪殺: blur + residual×0.15 + N(0,σ)  σ=7（4~11）
4 重建: bilateral → Y dens 0.45 → SRC_face 0.55 + soft dens 0.35
5 ellipse paste → plate
```

- **無 I2I** · PIPI plate **PASS**（金 A_0050/60/70）  
- status: `COMPLETE_FACE_WNOISE_KILL_REBUILD`

### ② FACE_LINE_LOCK_WNOISE_REVERSE_V1 · 線條鎖白殺反扣（**I2I peep 反殺**）

```
1 I2I face peep
2 YuNet 5pt affine warp → SRC peep
3 線條鎖: SRC edge (Sobel+Canny+LoG) inject line_str（默認 0.65）
4 白殺去底模 + 反扣 excess vs SRC（wnoise_dial 默認 0.50）
5 LAB + pixel_src 骨鎖 SRC
6 optional ellipse paste plate（須本幀 PIPI；不默認量產）
```

- peep 太強／改太多 → 反殺收斂  
- plate：**不默認**（freeframe 骨相易 FAIL）  
- recipe 默認 `line+wnoise`；soft/hard 見 METHOD  
- status peep: `COMPLETE_FACE_LINE_LOCK_WNOISE_REVERSE_PEEP`

### 臉後處理硬軌

11. **plate 臉去塑皮** 走 ① · **禁止 I2I**  
12. **I2I 臉 peep 反殺** 走 ② · 不得未審標 plate PASS  
13. σ / line / wnoise / pixel **凍結至升 01764**  
14. 只動橢圓臉 · 身景／環 FX 不碰  

## 非本憲（分流）

| 需求 | 去哪 |
|------|------|
| A8B 身份統一 | ST2 / PATH1E |
| 全身高清硬貼 | SHQ |
| 對原通行審 | PIPI_SRC_PASS_REVIEW |
| 只要臉清、身 100% SRC | **格格3** |
| 只要全幅臉微清 | **格格2** |
| 身清+臉清（I2I 身可接受） | **格格NO.2+3** |
| **身清+臉清 · 色鎖／禁變衣** | **格格NO.EXT+3（預設）** |
| 更強外力升清（可選） | NCNN×4 + PBI luma（③ 選配 · 未入主憲） |

## 金鎖

- 格格2／3：A_0019–A_0033 · hubs soft / soft_roi_paste  
- 格格NO.2+3：`hub_gege2_body_only` · `hub_gege_hybrid_23`  
- **格格NO.EXT+3**：`hub_gege2_ext_dens` · `hub_gege_hybrid_ext3` · peep `COMPARE_TRIAL_A_EXT3_*` · contact `CONTACT_TRIAL_A_EXT3_0-140`  
- RECEIPT：`RECEIPT_GEGE_CONSTITUTION_01760` · `01762` · **`RECEIPT_GEGE_NO_EXTPLUS3_01763`** · **`RECEIPT_FACE_LINE_WNOISE_01764`** · `RECEIPT_TRIAL_A_EXT3_*`
- **臉線鎖白殺**：`trial_face_wnoise_*` · `trial_face_line_lock` · `trial_face_i2i_backlock`

## 進化規則

- 先改本憲 version + write_id，再改 prompt／混比／EXT amount／pipeline  
- 格格NO.2+3／格格NO.EXT+3 名不可改指其他 hybrid  
- 草案不得覆寫金 lock 混比 · EXT amount=0.55 凍結至升憲  
- **色鎖優先：新 RUN 默認 格格NO.EXT+3；NO.2+3 僅明確要 I2I 身塑時**
- **臉後處理：plate 默認 白噪殺重建 σ7；I2I peep 反殺走線+白；改 σ/line/wnoise 須升 01764**

# 格格 · 立刻卡 v1.2

## 格格2
```
method_id = GEGE2_SOFT_FULL_V1
input     = SRC A_XXXX
tool      = imagine_image_to_image
prompt    = PROMPT_COL2_SOFT_FULL.txt
out       = hub_face_only_soft/A_XXXX.jpg
```

## 格格3（先有格格2）
```
method_id = GEGE3_SOFT_ROI_PASTE_V1
1 soft hub
2 YuNet SRC score-max box
3 soft crop → densify crop (PROMPT_COL3)
4 blend dens0.30 · SRC_face0.60 + softpath0.40
5 ellipse feather → pure SRC
out = hub_soft_roi_paste/A_XXXX.jpg
```

## 格格NO.2+3（各取 · write 01762 · I2I 身）
```
method_id = GEGE_NO_2PLUS3_HYBRID_V1
1 SRC → i2i PROMPT_GEGE2_BODY_ONLY（身/大衣/鍵/景 only）
2 YuNet SRC score-max box
3 SRC 臉橢圓硬還原 → hub_gege2_body_only
4 soft 臉 crop → densify PROMPT_COL3
5 mid = soft*0.70 + dens*0.30
   face = SRC_face*0.60 + mid*0.40
6 ellipse feather paste face → onto hub_gege2_body_only
out = hub_gege_hybrid_23/A_XXXX.jpg
```

## 格格NO.EXT+3（各取 · write **01763** · EXT 身 · **色鎖預設**）
```
method_id = GEGE_NO_EXTPLUS3_HYBRID_V1
# 身 · EXT 外力 · 無 I2I
1 SRC → Y-unsharp amount=0.55 radius=1.2（Y-only）
2 YuNet SRC score-max box
3 SRC 臉橢圓硬還原 → hub_gege2_ext_dens
# 臉 · 格格3 法
4 dens 源：soft+COL3 dens crop；否則 face Y-unsharp 0.45
5 mid = soft*0.70 + dens*0.30   # 無 soft 則 soft=SRC_face
   face = SRC_face*0.60 + mid*0.40
6 ellipse feather paste face → onto hub_gege2_ext_dens
out = hub_gege_hybrid_ext3/A_XXXX.jpg
```

## peep
- 經典三欄：`SRC | 格格2 | 格格3`
- 各取 I2I：`SRC | 格格2身清 | 格格NO.2+3`
- **各取 EXT：`SRC | EXT 身清 | 格格NO.EXT+3`** · COVER 或 RATIO16 · 禁硬拉
- 試 A 四欄：`SRC | EXT | 格格3(貼SRC) | EXT+格格3`

## 臉線鎖白殺（write **01764**）

### ① 白噪殺重建（plate 默認）
```
method_id = FACE_WNOISE_KILL_REBUILD_V1
1 plate = hub_gege_hybrid_ext3 / densHYB+格
2 YuNet SRC score-max ellipse
3 白噪殺 σ=7 (4~11) residual_keep=0.15
4 重建 bilateral + Y dens0.45 + SRC0.55 + soft0.35
5 ellipse paste
out = face-post hub / rebuild
QA = PIPI must PASS
```

### ② 線條鎖白殺反扣（I2I peep 反殺）
```
method_id = FACE_LINE_LOCK_WNOISE_REVERSE_V1
1 I2I face peep
2 YuNet 5pt warp → SRC peep
3 線鎖 line_str=0.65 + 白殺反扣 wnoise=0.50 + pixel_src=0.28
4 optional paste plate → **PIPI 本幀**；FAIL 則不入 hub
out peep = trial_face_line_lock/mix
```

### peep 加欄（可選）
- 臉後：`SRC | 格/densHYB | 白噪殺重建 | I2I peep | 線+白反扣`


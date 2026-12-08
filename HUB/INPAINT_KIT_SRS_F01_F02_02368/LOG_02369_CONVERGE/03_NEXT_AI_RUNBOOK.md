# 下一 AI 順生成指示（可複製執行）

MODE: Fail-Closed · 不明用 ? · 禁整幅重繪遠景 · 禁長髮 · 禁 wire→solid · 禁未 EDIT 交 raw · 禁未 peep 自封 0xFF

## 0 · 必讀（只這幾份）
1. `HUB/INPAINT_KIT_SRS_F01_F02_02368/README.md`（四硬憲 + Mode1/2 表）
2. `HUB/.../TIMELINE_SET_AR_SPEC.md`
3. `HUB/PROJECT_02365_ALL/MEM/POST_AR_TO_DIRBUS7_EDIT.md`（STEP4）
4. 本包 `01_CORRECTION_CONVERGE_TIMELINE.md` + `02_ANTI_PATTERNS.md`
5. 包內：`TIMELINE_INDEX.json` · `INPAINT_MANIFEST_02369.json` · `00_FACE_REF_75AE_SPIKY.jpg`

## 1 · 取包
```text
SOURCE = https://raw.githubusercontent.com/JUN-ZS/grok-thk-hub-link/main/HUB/INPAINT_KIT_SRS_F01_F02_02368/
下載：4洞×(01_EXT,02_DENS,03_MASK,04_MIX) + 各SET 01_MID/02_CLOSE/03_WIDE + FULL_MASK
      + SET1_SET2_TIMELINE_CARRIER_PART00.mp4 + TIMELINE_INDEX + INPAINT_MANIFEST_02369
      + 00_FACE_REF_75AE_SPIKY.jpg
若沙箱已有 Mode2 dual / FLF PART，優先續跑，勿無故重挖洞。
```

## 2 · STEP1 PREFLIGHT（未過禁下一步）
```text
□ 4 洞 4 件套存在且 magic 正確
□ mp4 sha256 == TIMELINE_INDEX.mp4_sha256
□ ffprobe I-frame 索引 == [0,3,6,9,12,15]
→ RECEIPT STEP1 SEAL=0xFF 才繼續
```

## 3 · STEP2 洞內升清（Mode1→2）· 每洞獨立
### 輸入表（README 原文映射）
```text
底圖 = {ID}_04_SRS_MIX_INIT.jpg
遮罩 = {ID}_03_EXACT_HOLE_MASK_0_255.png   # 255=准動 0=鎖
參考 = {ID}_02_GEGE_DENS_REF.png
T1_SOLID 另附 00_FACE_REF_75AE_SPIKY.jpg
bbox  = INPAINT_MANIFEST_02369.json
WIDE  = {SET}_03_WIDE.jpg
```

### 執行序（本環境收斂版）
```text
1. mask 連通域最大輪廓 → 正規化 polygon（0–1）
2. Mode1a: region_edit(base=mix, region=mask_poly, ref=dens)
   - SOLID: 升清實人 · ready_guard_low / step_in_jab · 短刺金髮 · 禁長髮
   - WIRE:  純 cyan 3D wire · 禁 flesh · 姿 = step_in_jab / rising_uppercut
3. Mode1b (僅 T1_SOLID): region_edit(face_ROI, ref=face)
4. HARD_GATE (強制):
     gated = mix.copy(); gated[mask>=128] = gen[mask>=128]
     assert L1(gated[~m], mix[~m]) == 0
5. Mode2:
     wide[y0:y1,x0:x1][m] = gated[m]   # 只 255
     assert 洞外像素 bit-exact
6. peep: MIX | DENS | MODE1_GATED | MODE2_CROP
7. dual: 同 SET 的 T1+T2 合貼同一 WIDE → {SET}_MODE2_WIDE_DUAL
SEAL: REVIEW_VISUAL（等人 GO 再 STEP3）
```

### 建議驗收
```text
□ 洞外 L1==0 · Mode2 bg_err==0
□ 無長髮 · wire 未變 solid · 遠景未整幅重繪
□ T1 臉仍 75AE SPIKY 短刺
□ 目視 peep OK → 才 BATCH 下一洞 / STEP3
```

## 4 · STEP3 FLF（dual WIDE = solid 鏈）
```text
幀序:
  S1_MID → S1_CLOSE → S1_WIDE_DUAL → S2_MID → S2_CLOSE → S2_WIDE_DUAL
五段 first/last FLF · duration 6s · 16:9 · 720p
prompt 硬約束: forward-only · BE WATER · 0.1s SNAP · 禁 reverse
              · 1 solid + 1 cyan wire · 跨組段寫 ghost≡solid 換景
stitch: 1280x720 · fps24 · libx264 -crf 18 · aac · 禁 +faststart
PART ≤80MB · 附 MANIFEST sha256
SEAL: REVIEW_VISUAL（raw FLF，非 A.R）
```

## 5 · STEP4 A.R → DIRBUS 7（未在 02369 本輪完成；下一 AI 接）
```text
讀 POST_AR_TO_DIRBUS7_EDIT.md
1. A.R tempo: BE WATER 0.4× → G50 前向 50 跳 → SNAP 7–8×
2. DIRBUS 7: zoompan 1.0→1.06 + gblur 0.55 + vignette PI/4.5 + eq comic + unsharp 5:5:0.85
3. libx264 -crf 18 · 禁 faststart · 分 PART · MANIFEST sha256
4. 禁未 EDIT 交 raw FLF 當成片
```

## 6 · 回報模板（每步必交）
```text
RECEIPT_{write}_{STEP}.json:
  SEAL, 做了什麼, 檔名, sha256, peep/asset, 未做什麼, 下一問人 GO 點
```

## 7 · 人指令縮寫（沿用本輪）
| 人令 | 意義 |
|------|------|
| GO_BATCH_3 | 同洞內路徑批剩餘洞 |
| GO_STEP3 | dual WIDE 進 FLF |
| GO_STEP4 | A.R + DIRBUS |
| REWORK_MODE1 / REWORK \<洞ID\> | 重跑洞內 |
| HOLD | 停 |

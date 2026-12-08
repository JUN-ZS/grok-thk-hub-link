# 三鏡換景連動 SET × 0.1s I-frame 時間線載體憲（全 SET 洞內升清 → 自出 A.R 片 · write 02369）

> **SEAL**：`0xFF`（已實測通過 `SET_1 紅岩峽谷 → SET_2 暴雨古石橋` 兩組 6 鏡 + `0.125s` 強制 I-frame 壓縮回抽）  
> **給下一 AI 的一句話**：本規格打通 **「三鏡換景連動（中景全相→迎景→遠景）× 雙人閃縮跨幀接龍 × 0.1s I-frame 時間線低 MB 載體 × 02224 分洞 i2i 升清 × 自出 A.R / DIRBUS 7 成片」**，可直接整包接棒跑完升清與成片。  
> **二進位包**：因 GitHub／單次上傳 ≤10 MB，完整包在 Google Drive（見 [`DRIVE_PACK_02369.md`](./DRIVE_PACK_02369.md)）。

---

## 1 · 實測驗收成績（write 02369 · `SET_1 → SET_2`）

| 驗收項 | 實測數據 | 狀態 |
| :--- | :--- | :---: |
| **SET_1（紅岩峽谷）分洞對齊** | `T1_SOLID (ready_guard_low)`：`s=0.4550, corr=0.9913` · `T2_WIRE (step_in_jab)`：`s=0.4575, corr=0.9845` | `0xFF` |
| **SET_2（暴雨古石橋）換景接龍** | `T1_SOLID (step_in_jab)`：`s=0.5225, corr=0.9803` · `T2_WIRE (rising_uppercut)`：`s=0.5250, corr=0.9747` | `0xFF` |
| **0.125s I-frame 載體壓縮比** | 6 張靜圖 `8.81 MB` → 單支 `1080p CRF 17` MP4 **`2.79 MB`（體積縮小 `3.2×`）** | `0xFF` |
| **強制 I-frame 精準命中** | `ffprobe` 實測 I-frame 索引 `[0, 3, 6, 9, 12, 15]`（6/6 全中） | `0xFF` |
| **0.125s 回抽畫質保真** | `avg PSNR = 39.74 dB`（最低 `37.97 dB`）· **`avg NCC = 0.99902`**（可直接 GrabCut / 分洞） | `0xFF` |

---

## 2 · 三鏡一組換景連動憲（`SET_k` 結構）

每一組 `SET_k` 固定三鏡，跨組靠 **`ghost(SET_k) ≡ solid(SET_{k+1})`** 接龍並自由切換全新場景：
1. **`01_MID`（中景全相）**：`75AE SPIKY` 實人 `MOVE(t)` + 純青色 3D 線框 `MOVE(t+1)`，經 **`格格NO.EXT+3` + `PIPI`** 升清，作為整組的 I-frame 高密母源。
2. **`02_CLOSE`（迎景／近景）**：鎖死 `75AE SPIKY` 臉部骨相與招式衝擊，供 `SNAP / BE WATER` 節氣切鏡。
3. **`03_WIDE`（遠景有影底座）**：四向擴展新景（保留真實腳底長影／濕地倒影與揚塵）+ 連通域分洞（`T1_SOLID` / `T2_CYAN_WIRE`）單次 `LANCZOS` 鎖縮反扣。

---

## 3 · 0.1s I-frame 時間線載體憲（I/P/B-frame × Farneback 共用紅利）

- **核心原理**：進 H.264/HEVC 時間線後，I-frame 存高密母源，中間幀由 P/B-frame 運動向量與 Farneback 光流共用像素，令實佔 MB 大減而關鍵幀近無損。只要某張高密母圖在時間線上穩定出現 `≥ 0.1s`（24fps 下 3 幀 = `0.125s`）且落點為強制 **I-frame**，即可被下游完整抽回做 GrabCut 與 `02224` 挖洞。
- **編碼硬閘**：`libx264 -crf 17 -pix_fmt yuv420p -force_key_frames <shot_t_list> -sc_threshold 0`；**禁 `-movflags +faststart`**；遵守 `efv3-farnback` PART 上限（≤80MB 或 ≤180 幀）並附 `TIMELINE_INDEX.json`。

---

## 4 · 下一 AI 全 SET 接棒指令（洞內升清 → 自出 A.R / DIRBUS 7）

```text
【NEXT-AI HANDOFF · 全 SET 分洞升清 + 自出 A.R 片 · write 02369】
LOAD:
  - 本檔：HUB/INPAINT_KIT_SRS_F01_F02_02368/TIMELINE_SET_AR_SPEC.md
  - 二進位地圖：HUB/INPAINT_KIT_SRS_F01_F02_02368/DRIVE_PACK_02369.md
  - Drive 總入口：https://drive.google.com/drive/folders/1VolhsNnyFSkscH5xvVr6jrAX5DU0y2Lm
    （下載 4 子 zip + PART00.mp4 + BOARD；解壓歸位 SRS_SET1_SET2_PACK_02369/）
  - 總召回：HUB/TEACH/TEACH_NEXT_AI_SHUANG_REN_SHAN.md
  - 成片憲：HUB/PROJECT_02365_ALL/MEM/POST_AR_TO_DIRBUS7_EDIT.md
  - 載體索引：包內 TIMELINE_INDEX.json + INPAINT_MANIFEST.json + SET1_SET2_TIMELINE_CARRIER_PART00.mp4

STEP A · 時間線抽針與全 SET 洞內 i2i 升清（Mode 1 → Mode 2）:
  1. 依 TIMELINE_INDEX.json 抽取各 SET 的 0.125s 強制 I-frame，或直接讀取包內各目標 4 件套。
  2. 對每個目標洞（T1_SOLID_75AE / T2_CYAN_WIRE）執行外部 Inpaint / i2i：
     - 底圖={ID}_04_SRS_MIX_INIT.jpg + 遮罩={ID}_03_EXACT_HOLE_MASK_0_255.png + 參考={ID}_02_GEGE_DENS_REF.png（實人必附 00_FACE_REF_75AE_SPIKY.jpg）
     - denoise 0.45–0.65 · 255=唯一准動洞 · 0=鎖死新景與腳底長影/倒影 · 禁長髮 · 禁 wire 變 solid
  3. Mode 2 硬回貼：只將 mask==255 像素依 bbox 貼回各 SET 的 03_WIDE 有影底座，過 PIPI（NCC>=0.96）+ 目視閘。

STEP B · 自出 A.R 成片（接龍 FLF → A.R tempo → DIRBUS 7）:
  1. 依 SET_1(MID→CLOSE→WIDE) → SET_2(MID→CLOSE→WIDE) → … 順序進 FLF 生段（ghost(SET_k) 接 solid(SET_{k+1})，forward-only，禁 reverse）。
  2. 跑 A.R tempo：BE WATER 0.4× → G50 前向 50 跳 → SNAP 7–8×（禁未 EDIT 交 raw）。
  3. 過 DIRBUS 7 鏡層（zoompan 1.0→1.06 + gblur 0.55 + vignette PI/4.5 + eq comic + unsharp 5:5:0.85），libx264 -crf 18，禁 -movflags +faststart，分 PART 交付。
```

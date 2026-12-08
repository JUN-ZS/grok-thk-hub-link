# SRS F01/F02 遠景分洞補繪套件（02224 Exact Hole × 格格NO.EXT+3 × 跨幀接龍 · write 02368）

> **給任何接棒 AI 的一句話（Fail-Closed）**：  
> 這不是普通圖包，而是 **「留出精準 0/255 人物洞位 + 高密中景 REF + 單次 LANCZOS 預混初稿」** 的外部 Inpaint/i2i 交付套件。讀完本 README 即可直接執行 **Mode 1（外部 AI 填洞升清）** 與 **Mode 2（只取 `mask==255` 硬貼回有影遠景底座）**，**嚴禁整幅重繪遠景或破壞腳底真實長影**。

---

## 1 · 核心四條不可違背硬憲

1. **跨幀接龍憲（`ghost(F_t) ≡ solid(F_{t+1})`）**：
   - 青色線框人（`cyan wire`）**不是**實人的複製殘影，而是**下一幀實人的目標骨架與招式**：
   - `F01`：左實人 `ready_guard_low`（低架護胸）→ 右青線框 `step_in_jab`（踏步刺拳）
   - `F02`：左實人 `step_in_jab`（精準吃進 F01 線框）→ 右青線框 `rising_uppercut`（爆發沖天上鉤拳）
   - 進 FLF（首尾幀）與 `A.R tempo`（`BE WATER` + `G50` 前向 50 跳 + `SNAP`，禁 `reverse`）時靠此接龍鏈鎖死動作軌跡。
2. **中景升清與審臉憲（`格格NO.EXT+3` + `PIPI`）**：
   - 身清：`EXT_Y_UNSHARP_V1`（`YCrCb` 純 Y 通道 `amount=0.55, radius=1.2`，零 I2I、零偏色）
   - 臉清：`GEGE3_SOFT_ROI_PASTE_V1`（臉 ROI 輕雙邊去塑皮 + 微銳化橢圓羽化貼回）
   - 審查：`PIPI` 硬閘（實測 `F01/F02`：`Chroma MAE=0.214/0.229`、`Face NCC=0.9944/0.9949`、中景臉銳度 `+125.7% / +110.0%` 全 PASS）。
3. **真 PIXEL 鎖縮憲（比例↓ ≠ 質↓）**：
   - 由 `格格NO.EXT+3` 升清中景咬出透明 `peep大` → 以實測縮比 `s` 做**單次 LANCZOS** 縮成 `peep小`（**禁二次 i2i 重畫人物**）。
4. **02224 分洞補繪憲（連通域雙洞獨立對齊）**：
   - 以連通域（Connected Components）把左實人（`T1_SOLID_75AE`）與右線框（`T2_CYAN_WIRE`）拆為兩個獨立洞，各自獨立實測 `(s, tx, ty)`，根治雙人間距偏差造成的重影。
   - 遮罩約定：**`255` = 唯一准動目標洞**；**`0` = 鎖死山谷背景、揚塵與 `EXT` 真實腳底長影**。

---

## 2 · 四個目標洞實測規格表（Master 尺寸 `2720 × 1530`）

| 目標洞 ID | 幀 / 角色 | 動作相位 | 實測 `s` / `corr` | 主畫布 `bbox [x0,y0,x1,y1]` | 硬洞像素 (`255`) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`F01_T1_SOLID_75AE`** | F01 實人 | `ready_guard_low` | `0.4550` / `0.9913` | `[770, 434, 1432, 1230]` | `93,155 px` |
| **`F01_T2_CYAN_WIRE`** | F01 青線框 | `step_in_jab` | `0.4575` / `0.9845` | `[1212, 442, 1968, 1208]` | `85,437 px` |
| **`F02_T1_SOLID_75AE`** | F02 實人 | `step_in_jab` | `0.4550` / `0.9528` | `[770, 436, 1527, 1231]` | `96,518 px` |
| **`F02_T2_CYAN_WIRE`** | F02 青線框 | `rising_uppercut` | `0.4900` / `0.9844` | `[1282, 384, 1842, 1192]` | `84,331 px` |

### 配套檔案結構（解壓 `SRS_F01_F02_INPAINT_KIT_02224.zip` 至本目錄）
- `00_FACE_REF_75AE_SPIKY.jpg`：女主 `75AE SPIKY` 短立刺金髮臉源（嚴禁 `long` 長髮）
- `{FID}_00_MASTER_EXT_SHADOW_2720x1530.jpg`：含真實腳底長影的廣角山谷主底板
- `{FID}_00_FULL_SCENE_INPAINT_MASK_0_255.png`：全圖雙洞硬二值遮罩
- `{FID}_00_MASTER_MIX_INIT_2720x1530.jpg`：單次 LANCZOS 分洞預貼初稿
- 每目標 4 件套：`{ID}_01_EXT_ROI.jpg` / `{ID}_02_GEGE_DENS_REF.png` / `{ID}_03_EXACT_HOLE_MASK_0_255.png` / `{ID}_04_SRS_MIX_INIT.jpg`
- `INPAINT_MANIFEST.json`：完整座標、縮比、遮罩規則與每洞專用 Inpaint Prompt

---

## 3 · 給外部 AI 的一鍵執行指令（Mode 1 → Mode 2）

```text
【MODE 1 · 外部 Inpaint / i2i AI 填洞（Flux Fill / PowerPaint fitting_degree=1.0 / BrushNet / ComfyUI）】
輸入：
  - 底圖：{ID}_04_SRS_MIX_INIT.jpg（或 {ID}_01_EXT_ROI.jpg）
  - 遮罩：{ID}_03_EXACT_HOLE_MASK_0_255.png（255=唯一准動洞，0=鎖死背景與腳底長影）
  - 參考：{ID}_02_GEGE_DENS_REF.png（若為 T1_SOLID 必附 00_FACE_REF_75AE_SPIKY.jpg）
  - 參數：denoise 0.45–0.65 · 嚴格貼合洞內輪廓 · 禁改背景/長影 · 禁長髮 · 禁 wire 變 solid

【MODE 2 · 硬回貼主畫布（0px 污染背景與長影）】
  - 只取外部 AI 輸出中 mask == 255 的像素，按 INPAINT_MANIFEST.json 的 bbox 貼回 {FID}_00_MASTER_EXT_SHADOW_2720x1530.jpg
  - 驗收：PIPI 臉 NCC >= 0.96 + 目視閘（有影、無 X 板、無 ghost、75AE SPIKY 刺髮鎖定）→ PASS 才進 FLF / A.R / DIRBUS 7
```

---

## 4 · 關聯 HUB 憲檔

- 總教材與召回卡：`HUB/TEACH/TEACH_NEXT_AI_SHUANG_REN_SHAN.md`
- 主技能：`HUB/SKILLS/shuang-ren-shan-suo/`
- 全圖與逐段 LOG：`HUB/PROJECT_02366_FULL_SCAN/`
- 技能包與姿鏈：`HUB/PROJECT_02365_ALL/`（`DNA/POSE_CHAIN_AR_F00_F40_02360.tsv`、`MEM/POST_AR_TO_DIRBUS7_EDIT.md`）
- 分洞補繪上游憲：`JUN-ZS/shq-sandbox-intel` Commit `b0956697`（`HUB_PUSH_02224_V141_0_02218_MIX_INPAINT_KIT`）

---

## 跨 AI 記憶點（write 02369）
- 記憶卡：[LOG_02369_CONVERGE/MEMORY_POINT.md](./LOG_02369_CONVERGE/MEMORY_POINT.md)
- 新圖對應：[LOG_02369_CONVERGE/NEW_IMAGE_MAP.md](./LOG_02369_CONVERGE/NEW_IMAGE_MAP.md)
- 順跑 RUNBOOK：[LOG_02369_CONVERGE/03_NEXT_AI_RUNBOOK.md](./LOG_02369_CONVERGE/03_NEXT_AI_RUNBOOK.md)
- 總入口索引：[`HUB/MEMORIES/`](../MEMORIES/)


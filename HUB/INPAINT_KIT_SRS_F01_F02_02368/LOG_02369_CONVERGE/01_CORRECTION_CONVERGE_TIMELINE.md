# 改正收斂時間線（字時點）

時間軸以對話回合為序（HKT 2026-12-08 工作段）。每節格式：**觸發 → 錯誤/缺口 → 人改正 → 收斂成憲**。

---

## T0 · 接棒前狀態（包未落地）
- **觸發**：用戶宣告 Drive 拆包 + 開工指令 STEP1–4；沙箱 `SRS_SET1_SET2_PACK_02369` 空／假 PART。
- **錯誤**：用 curl 抓 Drive 得 HTML；STEP1 只能 `0x00` Fail-Closed。
- **人改正**：（間接）把二進位 **推上 HUB** `f4eb8f7`，不依賴雲端瀏覽器上傳沙箱。
- **收斂憲**：
  1. **二進位權威源 = HUB raw/API**（本回合有效），Drive 僅備份。
  2. STEP1 未過 **禁進 Mode1**（Fail-Closed 硬停）。

---

## T1 · HUB 包解鎖 · STEP1 0xFF
- **觸發**：用戶貼 commit `f4eb8f7`。
- **做法**：raw.githubusercontent 整批下載 4 洞 4 件套 + PART00 + INDEX/MANIFEST。
- **結果**：I-frame `[0,3,6,9,12,15]` 6/6；sha256 與 `TIMELINE_INDEX` 一致 → **STEP1 `0xFF`**。
- **收斂憲**：PREFLIGHT 固定三閘：四洞檔齊 · mp4 sha · ffprobe I-frame 與 INDEX 一致。

---

## T2 · 第一次 Mode1 錯路徑（整 tile 生成式 densify）
- **觸發**：STEP2 只跑 SET1_T1。
- **錯誤**：`imagine_reference_to_image(mix+dens+face)` 整幅重生成 → 輸出 **1280×1536** 脫離 mask 格、姿飄、NCC 對 dens 無意義；違反「洞內 only」。
- **人改正（關鍵問）**：「md 中有說要用原女主和用 i2i 的 inpaint？」
- **讀憲答案**：
  - **T1 必附** `00_FACE_REF_75AE_SPIKY`（原女主短刺金髮）。
  - Mode1 = **外部 Inpaint/i2i 填洞**，不是整幅 i2i 遠景。
  - Mode2 = **只貼 mask==255**；0=鎖背景/長影。
- **收斂憲**：
  1. **身份**：T1_SOLID 必掛 `75AE SPIKY` 臉源；禁 long 髮。
  2. **空間**：255 唯一准動；0 鎖死。
  3. **工具層**：Grok Imagine 無 Flux Fill 時，**必須 post-hoc hard gate** 把 mask0 強制還 MIX。

---

## T3 · 人令：按 README Mode1 重跑真洞內
- **觸發**：`按 README 的 Mode 1 輸入表，重跑 SET1_T1 真洞內路徑（mask 硬閘）再給 peep`
- **改正後做法**：
  1. mask 連通域 → 正規化 polygon  
  2. `region_edit(mix, mask_poly, dens_ref)`  
  3. T1 再 `region_edit(face_ROI, face_ref)`  
  4. **Hard gate**：`out = mix; out[m255]=gen[m255]`  
  5. Mode2：bbox 貼 WIDE  
- **發現**：region_edit **仍會漏改洞外**（gate 前 L1 巨大）→ gate 後 0；**gate 是非可選**。
- **收斂憲**：Mode1 管線固定為  
  `mask_poly region_edit × dens (+ face if SOLID) → hard_gate → Mode2 paste`  
  SEAL 在人眼 peep 前只標 **`REVIEW_VISUAL`**，不自封 0xFF。

---

## T4 · GO_BATCH_3 同路徑批 3 洞
- **觸發**：`GO_BATCH_3 同路徑批 SET1_T2 + SET2 兩洞`
- **收斂做法**：
  - T2_WIRE prompt 硬鎖：**純 cyan wire · 禁 wire→solid**  
  - T1_SOLID：**dens + face**  
  - 四洞 Mode2 可 **dual 合貼** 同 WIDE（SET1 T1+T2；SET2 T1+T2）  
- **技術閘**：四洞 outside_gate L1=0 · Mode2 bg_err=0  
- **收斂憲**：BATCH 不改路徑；只改 role prompt；dual WIDE 作為 STEP3 solid 母板。

---

## T5 · GO_STEP3 dual WIDE → FLF
- **觸發**：`GO_STEP3 — 用 dual WIDE 作 solid 鏈進 FLF`
- **做法**：6 靜圖鏈  
  `S1_MID→CLOSE→WIDE_DUAL → S2_MID→CLOSE→WIDE_DUAL`  
  五段 FLF（first_frame=last_frame 上一端）forward-only · 禁 reverse · BE WATER + SNAP 語  
  → stitch 1280×720 CRF18 · 禁 faststart · PART≤80MB  
- **收斂憲**：
  1. **solid 端點 = Mode2 dual WIDE**（不是未升清 pack 原 WIDE 當唯一真相）。  
  2. MID/CLOSE 可用 pack 原片；WIDE 用 dens 回貼板。  
  3. 跨組段 C 必須寫明 **`ghost(SET1)≡solid(SET2)` 換景**。  
  4. STEP3 產出 = **raw FLF**，**不是** A.R 成片（STEP4 另開）。

---

## T6 · 本回合 meta 收斂（本 LOG）
- **觸發**：用戶問如何補全指令，把改正做成 log 包給下一 AI。
- **收斂產物**：本目錄 `LOG_02369_CONVERGE/` + `03_NEXT_AI_RUNBOOK.md`。

---

## 收斂一句話（給下一 AI 的腦內模型）
> 從 HUB 拉齊包 → STEP1 硬閘 → **洞內 region_edit + mask 硬閘 + Mode2 硬貼**（T1 掛 75AE 臉）→ dual WIDE → FLF 五段 forward-only →（未做）A.R/DIRBUS。  
> **凡整幅 reference densify、未 gate、未 peep 就 0xFF、未 STEP1 就 Mode1，一律 0x00 重來。**

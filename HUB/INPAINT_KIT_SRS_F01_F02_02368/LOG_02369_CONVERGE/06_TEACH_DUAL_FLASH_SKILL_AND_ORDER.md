# 教下一 AI · 雙人閃「升清技能」怎麼造 + 出片順序

> write 02369 · 給任意新 chat 的 AI：本檔 = **技能怎麼來** + **嚴格出片序**。  
> 先讀 [MEMORY_POINT.md](./MEMORY_POINT.md) · 新圖走 [NEW_IMAGE_MAP.md](./NEW_IMAGE_MAP.md) · 逐步 [03_NEXT_AI_RUNBOOK.md](./03_NEXT_AI_RUNBOOK.md)。

---

## 0 · 一句話

**技能不是「一次 i2i 出漂亮圖」**，而是固定管線：

`分洞 4 件套 → Mode1 洞內升清（dens±face）→ mask 硬閘 → Mode2 只貼 255 回 WIDE → dual 合板作 solid → FLF 接龍 →（再）A.R → DIRBUS 7 成片`

任何一步跳過 = 技能失效。

---

## 1 · 「雙人閃」是什麼（技能對象）

同一 WIDE 裡兩個角色：

| 槽 | 身分 | 視覺 | 升清源 |
|----|------|------|--------|
| **T1** | solid 女主 | 實人 · 短刺金 75AE SPIKY · 道服 | dens 金 + **必掛 FACE_REF** |
| **T2** | cyan wire | 純青 3D 網格人 · **無 flesh** | dens 金 wire · **禁** 變 solid |

「閃」= 跨幀硬憲 **`ghost(F_t) ≡ solid(F_{t+1})`**：上一鏡的 wire 語意接到下一鏡 solid，forward-only。

---

## 2 · 技能是怎麼「造」出來的（不要重發明）

### 2.1 錯誤原型（禁止再走）
- 把 MIX + dens + face 丟進 **整幅** `reference_to_image` → 輸出脫 mask 格、姿飄、整幅重畫遠景。  
- 相信模型「不會改洞外」→ 實際 region_edit **會漏改**。  
- 不掛 75AE 臉 · wire 用 solid 邏輯 · 未 peep 就 0xFF。

### 2.2 人改正後收斂的技能本體（真路徑）

```text
INPUTS（每洞）:
  MIX  = {ID}_04_SRS_MIX_INIT.jpg          # 底
  MASK = {ID}_03_EXACT_HOLE_MASK_0_255.png # 255=准動 0=鎖死
  DENS = {ID}_02_GEGE_DENS_REF.png         # 質
  FACE = 00_FACE_REF_75AE_SPIKY.jpg        # 僅 T1
  WIDE = {SET}_03_WIDE.jpg                 # Mode2 貼回母板
  bbox = INPAINT_MANIFEST                  # 貼回座標

SKILL_CORE Mode1→2:
  1) mask 最大連通域 → 正規化 polygon
  2) region_edit(base=MIX, region=poly, ref=DENS, denoise≈0.45–0.65)
       T1 prompt: solid dens · 短刺 · 禁長髮
       T2 prompt: pure cyan wire · 禁 flesh · 禁 wire→solid
  3) 若 T1: region_edit(face_ROI, ref=FACE)
  4) HARD_GATE（技能硬核，非可選）:
       gated = MIX.copy()
       gated[mask>=128] = gen[mask>=128]
       assert outside L1 == 0
  5) Mode2:
       wide[bbox][m] = gated[m]   # 只 255
       assert 洞外 bit-exact
  6) peep: MIX | DENS | GATED | MODE2_CROP → SEAL 最高 REVIEW_VISUAL
  7) 同 SET 的 T1+T2 → dual WIDE（兩個洞都 Mode2 進同一張 WIDE）
```

### 2.3 技能邊界（什麼不算本技能）
| 算 | 不算 |
|----|------|
| 洞內 dens + 硬閘 + 貼回 | 整幅風格化 / 整幅 i2i 遠景 |
| 雙槽 solid+wire 分洞 | 兩個 solid 互洗 |
| 工具近似 + peep | 假 bitexact / 假 0xFF |
| LANCZOS 單次鎖 s | 多次縮放漂 |

### 2.4 技能名（給 taxonomy / 交接）
建議對外稱：

**`SKILL_DUAL_FLASH_HOLE_DENS`（雙人閃 · 洞內升清）**  
組成件：`連通域分洞` + `Mode1 region_edit` + `mask 硬閘` + `Mode2 255 貼` + `T1 FACE` + `T2 wire 鎖`  
下游技能：`SKILL_FLF_GHOST_SOLID_CHAIN` → `SKILL_AR_DIRBUS7_OUT`

---

## 3 · 出片順序（必須這個序，不能倒）

### 總序（產品級）

```text
STEP 0  取包 / 新圖 MAP
   ↓
STEP 1  PREFLIGHT（檔齊 · sha · I-frame）—— 未過禁往下
   ↓
STEP 2  洞內升清（技能本體）
   2a  先 1 洞驗收 peep（建議 SET1_T1）
   2b  GO_BATCH 其餘洞（同路徑）
   2c  dual WIDE 合板
   ↓
STEP 3  FLF 接龍（dual WIDE = solid 端）
   3a  幀序: S1_MID→CLOSE→WIDE_DUAL → S2_MID→CLOSE→WIDE_DUAL
   3b  五段 first/last FLF · forward-only · ghost≡solid 寫在跨組段
   3c  stitch PART ≤80MB · CRF18 · 禁 faststart · MANIFEST sha
   ↓
STEP 4  成片 EDIT（raw FLF 還不是成片）
   4a  A.R tempo: BE WATER 0.4× → G50 → SNAP 7–8×
   4b  DIRBUS 7: zoompan + gblur + vignette + eq comic + unsharp
   4c  分 PART 交付 + sha256
```

### 為什麼這個序
1. **先質後象**：沒有洞內 dens 的 dual，FLF 只是在漂低清。  
2. **先單洞 peep 再 BATCH**：避免 4 洞同錯。  
3. **FLF 在 dual 之後**：solid 端必須是 Mode2 板。  
4. **A.R/DIRBUS 在最後**：禁「未 EDIT 交 raw」；tempo 叠在動作鏈上，不是代替升清。

### 出片物階梯（每一階可 peep）

| 階 | 產物 | 能否當「成片」 |
|----|------|----------------|
| L0 | 4 件套 + MIX | 否 |
| L1 | Mode1_gated 單洞 | 否（驗收用） |
| L2 | Mode2 單洞 / dual WIDE | 否（靜圖 solid） |
| L3 | FLF PART raw | 否（動作鏈） |
| L4 | A.R + DIRBUS PART | **是（正式出片）** |

下一 AI **不得** 把 L1–L3 當 L4 交付。

---

## 4 · 教法：你怎麼「教會」下一個 AI（複製塊）

把這段貼進新 chat 開場：

```text
你要跑的是 SKILL_DUAL_FLASH_HOLE_DENS + 出片序 L0→L4。

必讀 GitHub:
  HUB/MEMORIES/MEMORY_POINT_02369_DUAL_FLASH.md
  HUB/MEMORIES/NEW_IMAGE_MAP_02369.md
  HUB/INPAINT_KIT_SRS_F01_F02_02368/LOG_02369_CONVERGE/06_TEACH_DUAL_FLASH_SKILL_AND_ORDER.md
  HUB/INPAINT_KIT_SRS_F01_F02_02368/LOG_02369_CONVERGE/03_NEXT_AI_RUNBOOK.md
  HUB/INPAINT_KIT_SRS_F01_F02_02368/LOG_02369_CONVERGE/02_ANTI_PATTERNS.md

硬規則:
  - Mode1 = 洞內 only + hard_gate；禁整幅 densify
  - T1 必掛 00_FACE_REF_75AE_SPIKY；T2 禁 wire→solid；禁長髮
  - 出片序不可倒：PREFLIGHT → 單洞 peep → BATCH → dual → FLF → A.R/DIRBUS
  - SEAL: 未 peep 最高 REVIEW_VISUAL；STEP1 未過 = 0x00 停
  - 新圖先 NEW_IMAGE_MAP，不明回 ?

當前進度見 04_STATE_SNAPSHOT.json；未做 STEP4 就從 FLF PART 續，不要重挖已過閘的洞除非 REWORK。
```

---

## 5 · 最小檢查表（下一 AI 每步打勾）

**技能（STEP2）**
- [ ] 四件套齊
- [ ] polygon 來自 mask 255
- [ ] T1 有 face pass
- [ ] hard_gate outside L1=0
- [ ] Mode2 只貼 255 · bg lock
- [ ] peep 已交人

**出片（STEP3–4）**
- [ ] dual WIDE 兩洞都在
- [ ] FLF 五段序正確 · forward-only
- [ ] 跨組段寫 ghost≡solid
- [ ] stitch 規格：1280×720 · crf18 · 禁 faststart · ≤80MB
- [ ] 未做 A.R 不稱成片
- [ ] A.R 後才 DIRBUS · 再 PART+sha

---

## 6 · 與舊 skill 名對照（JUN-ZS 生態）

| 本教法 | 近親 |
|--------|------|
| 洞內 dens + 硬閘 | face-densify-soft-roi / 格格NO.EXT+3 精神 · 但 **強制 mask 硬閘** |
| peep 審 | pipi-src-pass-review（NCC 目標；工具近似則 peep 為準） |
| FLF 時間軸 | tiao-huan-kou / TIMELINE_SET_AR_SPEC |
| PART 出片 | efv3-farnback 體積門 · 禁 master 單包 |
| 總憲 | skill-taxonomy · 先質後象 |

**不要** 用「全幅 soft dens」冒充本技能；本技能 = **分洞 + 硬閘 + dual 閃鏈**。

---

## 7 · 一圖記序

```text
[包/新圖]──MAP──▶[PREFLIGHT]
                    │0xFF
                    ▼
              [SET1_T1 peep]──OK──▶[BATCH 3洞]──▶[dual WIDE]
                                                    │
                                                    ▼
                                         [FLF 5段→PART raw]
                                                    │
                                                    ▼
                                         [A.R tempo→DIRBUS7]
                                                    │
                                                    ▼
                                              【成片 PART+sha】
```

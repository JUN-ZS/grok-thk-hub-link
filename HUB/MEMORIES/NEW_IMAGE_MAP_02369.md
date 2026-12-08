# NEW_IMAGE_MAP · 新圖如何對應進 02368/02369 管線

> 目標：別的 AI 只看 GitHub 本檔，看到用戶新丟的圖，也能 **命名、歸槽、選 STEP**，不重發明流程。

## A · 決策樹（先分類再動）

```text
收到圖/zip
 │
 ├─ 已有 INPAINT_MANIFEST / 四洞 4 件套命名？ ─YES→ 類 = KIT_HOLE → STEP2
 │
 ├─ 檔名含 01_MID / 02_CLOSE / 03_WIDE 或明顯三鏡構圖？ ─YES→ 類 = SET_SHOTS
 │     └─ 有無對應洞遮罩？ 有→可 STEP2；無→只做 FLF 或先開洞
 │
 ├─ 單人臉大頭 / 明確 face ref？ ─YES→ 類 = FACE_REF → 只換 T1 臉源
 │
 ├─ 金圖/高清人裁切（格格 dens 感）？ ─YES→ 類 = DENS_REF → 換 _02
 │
 ├─ 黑白 0/255 人影遮罩？ ─YES→ 類 = HOLE_MASK → 配 MIX/EXT
 │
 ├─ 遠景底板 + 人形「洞」已摳？ ─YES→ 類 = MIX_OR_EXT → 補齊 4 件套
 │
 ├─ 已 dens 的 dual 全景（1 solid + 1 wire）？ ─YES→ 類 = DUAL_WIDE_SOLID → STEP3
 │
 ├─ 影片 PART / 多段動作？ ─YES→ 類 = VIDEO → STEP3 續 or STEP4
 │
 └─ 不明 → 回 ? · 列缺件 · 禁整幅重繪猜洞
```

## B · 類 → 必備件 → 動作

### B1 · KIT_HOLE（完整洞）
**必備**：`01_EXT` `02_DENS` `03_MASK` `04_MIX` + manifest bbox  
**動作**：Mode1 region_edit(dens) [+face if T1] → hard_gate → Mode2 貼 WIDE  
**禁**：reference 整 tile 當 Mode1

### B2 · SET_SHOTS（新景三鏡）
**必備**：至少 `03_WIDE`；建議 MID+CLOSE  
**命名**：`SET{k}_{SCENE_SLUG}_0{1,2,3}_{MID|CLOSE|WIDE}.jpg`  
**動作**：
1. 寫入 `TIMELINE_INDEX` 新 rows（或新 write 號）  
2. 若要升清人：在 WIDE 上 **連通域分洞** 產 4 件套（見 B5）  
3. 若不升清：可直接 FLF 用原片，但 solid 端質量差

### B3 · FACE_REF
**必備**：清晰正臉/3/4 · 短刺金髮若仍 75AE  
**命名**：`00_FACE_REF_{TAG}.jpg`  
**動作**：只重跑 **T1** Mode1b face region + gate + Mode2；T2 不動

### B4 · DENS_REF
**必備**：與 hole 姿/構圖對齊的高清 peep  
**命名**：`{ID}_02_GEGE_DENS_REF.png`  
**動作**：重 Mode1a；`measured_s` 若變需重測 peep vs hole

### B5 · 只有 WIDE（要升清）· 開洞配方
```text
1. 從 WIDE 分離 solid 與 wire 連通域（色相/邊緣；或人給 mask）
2. 每域 → EXACT_HOLE_MASK_0_255（洞內 255）
3. EXT_ROI = WIDE crop 擴 bbox
4. MIX_INIT = WIDE 上洞區可先 low-res 佔位或原像素
5. DENS_REF = 格格 dens / 外源 HD peep（對齊姿）
6. T1 再掛 FACE_REF
7. 填 INPAINT_MANIFEST：id, bbox, measured_s, corr, move_tag
8. 再走 B1
```
**禁**：跳過 mask 直接 i2i 整幅 WIDE。

### B6 · DUAL_WIDE_SOLID
**必備**：同畫幅 1 solid + 1 wire 已 Mode2  
**動作**：當 FLF 鏈的 WIDE 端點（SET 內 CLOSE→WIDE、跨 SET WIDE→下一 MID）

### B7 · VIDEO
| 狀態 | 動作 |
|------|------|
| 5 段 raw FLF 已 stitch | STEP4 A.R→DIRBUS |
| 單段 FLF | 接上下段或 stitch |
| 0.125s carrier | 驗 I-frame；回抽 peep |

## C · 角色對應（新圖裡「誰是誰」）

| 視覺 | 標成 |
|------|------|
| 實人短刺金 · 道服 · 可辨臉 | `T1_SOLID_75AE` |
| 全透 cyan 網格人 | `T2_CYAN_WIRE` |
| 第二個實人 | **新角色 ID**（勿默認 wire 變 solid） |
| 長髮女 | **拒** 或先改 dens/face 為短刺（憲：禁長髮 75AE 線） |

## D · 姿態 move_tag（接龍用）

| 常見姿 | tag |
|--------|-----|
| 低位防禦 | `ready_guard_low` |
| 踏入刺拳 | `step_in_jab` |
| 上勾起 | `rising_uppercut` |

跨 SET：`ghost(上一 wire 姿) ≡ solid(下一 實人姿)` 寫進 FLF prompt。

## E · 最小交接 JSON（新圖進場時寫一筆）

```json
{
  "write": "02xxx",
  "class": "KIT_HOLE|SET_SHOTS|FACE_REF|DENS_REF|DUAL_WIDE|VIDEO|UNKNOWN",
  "set": "SET3_....",
  "role": "T1_SOLID_75AE|T2_CYAN_WIRE|null",
  "files": ["..."],
  "missing": ["..."],
  "next_step": "STEP1|STEP2|STEP3|STEP4|ASK",
  "SEAL": "0x00"
}
```

缺件 → `SEAL=0x00` · `next_step=ASK`。

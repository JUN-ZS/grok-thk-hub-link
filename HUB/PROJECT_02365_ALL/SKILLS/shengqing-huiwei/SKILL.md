---
name: shengqing-huiwei
description: 升清回位（SHQ / SC-H）v1.2 — 高清主體原生像素硬貼回風景。person/unit_scale=1.0；公式先於生成（GENFIT）；COREFIT Face+Torso；多物件 N 次 SOLO+獨立 Donor+MULTI-RETURN；PREFLIGHT 強制；E-SHQ-24 知識–執行斷開必阻。用在遠/中人換高清、峰頂換女主、多機共景、DDXX-AR、PATH1E、不降 PIXEL 拼回。
metadata:
  type: workflow
  version: "1.3"
  code: SHQ
  alias: SC-H
  zh: 升清回位
  section: "0.13.01"
  write_id: "01265"
  priority_method: SHQ-BEST
  asof: "2026-11-03T18:36+08"
  gold: "PROJ_SHQ_MID_LEVEL_RETURN_V1"
  multi_formula_gold: "PROJ_SHQ_GUNDAM6_MULTI_RETURN_V5"
  canonical: "SHQ_CANONICAL.md"
  preflight_required: true
---

# 升清回位（SHQ）v1.2

**唯一憲本：** `SHQ_CANONICAL.md`（L0）— 開任務前必讀。  
**強制入口：** 填 `SHQ_PREFLIGHT` → `preflight_status=PASS` 否則 **BLOCK**（E-SHQ-24）。

**一句正典：** 不是把人縮到風景，而是把風景擴到能容納原生的人；**公式對位是主幹**；**生成尺寸由公式反推（GENFIT）**；硬貼只是最後像素操作。

## 第一動作（不可跳）

1. `read_file` **SHQ_CANONICAL.md**
2. `read_file` **DO_NOT_REPEAT.md**（含 E-SHQ-24..30）
3. 寫本 RUN 的 `PREFLIGHT.json`（自 template），**PASS 後**才 peep/生成/貼
4. 多物件：`task_unit_count=N` · `unit_generation_mode=INDEPENDENT` · `composition_mode=MULTI_RETURN|INDEPENDENT_VM_ONLY`

## SHQ-BEST v1.2

### 單物件

```text
PREFLIGHT → 中距 WITH → PEEP → COREFIT(a; 腳 t)
→（可）GENFIT → DONOR 1.0 → IMAGINE-DEL → EMPTY×S → HARDPASTE → VM
→ ACCEPT_CORE / ACCEPT_FULL 分層
```

### 多物件（N≥2）— 兩件事分開

| 事 | 做法 |
|----|------|
| 幾何 | N× SOLO COREFIT → S* → MULTI-RETURN 腳位公式 |
| 生成 | N× DESIGN_SPEC + GENFIT 尺寸 → N× 不同種 Donor → N× 單體驗收 → 最後才組 |

```text
WITH → N TARGET 契約
→ N SOLO (a_i,S_i,feet_t_i)
→ S*=max S_i · 報 ratio_i
→ N GENFIT H_req=S*·H_T
→ N 生成（禁 Group Plate / 禁改色冒充）
→ N ACCEPT → MULTI-RETURN HARDPASTE
```

## Hard rails

1. unit_scale = 1.0 always（貼時）  
2. 公式優先；GENFIT 在生成前  
3. IMAGINE-DEL 只人  
4. a 只用 Face+Torso（或頭–腳長度代理時須標）  
5. GROUND_LOCK  
6. integer donor_xy · core exact  
7. VM formal 不回縮  
8. ACCEPT_CORE ≠ ACCEPT_FULL；feet/core ≠ 全身完成（E-SHQ-29）  
9. 多物件禁 Group Plate（E-SHQ-25）  
10. 共 S* 必報 slot_ratio（E-SHQ-27）  
11. PREFLIGHT 未 PASS 不得開工（E-SHQ-24）  
12. 無產物不得 SUCCESS（E-SHQ-30）

## 公式

單：`q=a(Rp)+t` · `S=1/a`  
多：`S*=max S_i` · `f_vm=S* f_t` · `xy=round(f_vm−f_d)` · `ratio=S*/S_i`  
GENFIT：`H_D^req=S* H_T` · `|ε_size|` 閘

**定理：** 單一 S 下 ∀i ratio=1 ⟺ 所有 S_i 相等。

## 子技能（新增）

| 碼 | 職 |
|----|-----|
| **SHQ-GENFIT** | 生成前尺寸反推 |
| **SHQ-MULTI** | MULTI-RETURN 共景回拼 |
| **SHQ-PREFLIGHT** | 開工強制檢查 |
| **SHQ-UNITCONTRACT** | UNIT_U* 獨立契約目錄 |
| **SHQ-SOLO** | 自剷只剩目標機再 COREFIT |

詳：`SHQ_SUBSKILLS.md` · `SHQ_GENFIT.md` · `SHQ_MULTI_RETURN.md`

## 勿再犯

`DO_NOT_REPEAT.md` · **E-SHQ-01…30**（24–30 為執行閘）

## 金牌

| 案 | 含義 |
|----|------|
| PROJ_SHQ_MID_LEVEL_RETURN_V1 | 單物件 SHQ-BEST |
| GUNDAM6 V4 | N× 獨立 VM 比例精準 |
| GUNDAM6 V5 | MULTI-RETURN 公式共景（須標 ratio） |

## v1.3 姿態硬閘

- 多機：**POSE 證據 → 姿態閘 → 才 GENFIT/貼**
- V6 作廢：`FAIL_POSE_CONDITIONING`（展示姿 Donor）
- E-31 / E-32 見 DO_NOT_REPEAT

## Done / stop

formal = 產物齊 + PREFLIGHT 曾 PASS + REPORT 分層閘。  
禁：部分通過寫完成；core_exact 代全身；無 GENFIT 的多機 elevate 當 native。

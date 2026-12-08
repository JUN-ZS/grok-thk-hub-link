# 格格 · 正名卡 v1.2
> write **01760**（格格2）· **01761**（格格3）· **01762**（格格NO.2+3）· **01763**（格格NO.EXT+3）  
> asof 2026-11-15T16:22+08  
> 技能樹：`face-densify-soft-roi` · 碼 **FACE_DENSIFY_SOFT_ROI**

| 憲名 | 碼 | formal | 舊碼（同義） | 角色 |
|------|-----|--------|--------------|------|
| **格格2** | **GEGE2** | `GEGE2_SOFT_FULL_V1` | COL2 / soft全幅 | peep 第二格 · 臉 soft 全幅 |
| **格格3** | **GEGE3** | `GEGE3_SOFT_ROI_PASTE_V1` | COL3 / soft→ROI→paste | peep 第三格 · 臉貼回純 SRC |
| **格格NO.2+3** | **GEGE_NO_2PLUS3** | `GEGE_NO_2PLUS3_HYBRID_V1` | hybrid各取 / 格格2+3 | 各取：I2I 身清 + 格格3 臉 |
| **格格NO.EXT+3** | **GEGE_NO_EXTPLUS3** | `GEGE_NO_EXTPLUS3_HYBRID_V1` | EXT+格格3 / hybrid EXT3 | **各取：EXT 身清色鎖 + 格格3 臉** |

## 一句

- **格格2** = soft 全幅極輕 densify · 硬鎖眼 · **不鎖 A8B**
- **格格3** = 格格2 之上 · SRC 臉 ROI 極輕 densify → 橢圓羽化貼回 · **身景 100% SRC 原像素**
- **格格NO.2+3** = 取格格2之 **I2I 全畫面清（不動臉）** + 取格格3之 **臉改貼回**
- **格格NO.EXT+3** = 取 **EXT Y-unsharp 身清（無 I2I · 色=SRC）** + 取格格3之 **臉改貼回** · **色鎖預設**

## 呼叫別名（皆合法）

`格格2` = `GEGE2` = `COL2` = `soft全幅`  
`格格3` = `GEGE3` = `COL3` = `soft→ROI→paste`  
`格格NO.2+3` = `格格2+3` = `GEGE_NO_2PLUS3` = `hybrid各取` = `GEGE23`  
`格格NO.EXT+3` = `EXT+格格3` = `GEGE_NO_EXTPLUS3` = `hybrid EXT3` = `GEGE_EXT3` = `試A`

## 憲位

| 層 | 值 |
|----|-----|
| 技能 | face-densify-soft-roi **v1.3.0** |
| 總碼 | FACE_DENSIFY_SOFT_ROI |
| 憲本 | GEGE_CANONICAL.md **v1.2** |
| 入憲鎖 | LOCK_01760 · 01761 · 01762 · **01763** |
| QA 鏈 | PIPI_SRC_PASS_REVIEW |
| 金 | A_0019–33；**全段 0–140 NO.EXT+3** |

## 臉線鎖白殺（write 01764）

| 憲名 | method_id | 一句 |
|------|-----------|------|
| **白噪殺重建** | `FACE_WNOISE_KILL_REBUILD_V1` | plate 臉去塑皮 · 無 I2I · PIPI PASS |
| **線條鎖白殺反扣** | `FACE_LINE_LOCK_WNOISE_REVERSE_V1` | I2I peep 改了反殺 · 線鎖+白殺去底模 |
| 合稱 | `FACE_LINE_LOCK_WNOISE_V1` | 臉後處理雙槽 formal |


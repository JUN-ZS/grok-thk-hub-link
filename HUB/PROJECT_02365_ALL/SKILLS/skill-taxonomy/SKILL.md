---
name: skill-taxonomy
description: JUN-ZS 升清/疊TILE/BYTE回/憲令解 技能定名與技能集（SET_BYTE_WAKE·SET_DIE_TILE·SET_TRUE_DENS·SET_XIAN_LING·SET_SHQ_RETURN）。總場 WAKE×BYTE V2 鏈掛接；生死數頭鏈自驗；改BUG通用法。write 02152。
metadata:
  type: reference
  version: "1.0.0"
  write_id: "02152"
  asof: "2026-12-02T15:51:59.716775+00:00"
---

# 技能定名與技能集

讀 `SKILLS.json` · `SETS.json` · `MASTER_CHAIN.json` · `DNA_SKILL_TAXONOMY.json`

原子技能 14 · 技能集 5 · 頭鏈新閘 G_PATH_DECLARE / G_NO_CRUSH_OR_LABEL / G_GAIN_SCALE_LABEL / G_SKILL_NAMED_LOAD

# 技能定名 · 技能集 · 總場 WAKE × BYTE V2 · write 02152

## 技能集大名（5）

| 集 | 名 | 一句 |
|----|----|------|
| **SET_BYTE_WAKE** | BYTE回·總場WAKE | 出發→打通→回流 · 自驗 |
| **SET_DIE_TILE** | 疊TILE全幅升清 | 全TILE·疊·急降 · 景可清 |
| **SET_TRUE_DENS** | 真升清倍率 | ×2壓回 legacy · **×4不壓細** 主 |
| **SET_XIAN_LING** | 憲令解·生死數 | 頭鏈閘·生框·角色腳·通用改BUG |
| **SET_SHQ_RETURN** | 升清回位·洞綠 | 洞緣·外力綠·主體洞 PATH |

## 技能定名（原子）

| id | 中文 | 集 |
|----|------|-----|
| `SK_FULL_TILE` | **全TILE** | SET_DIE_TILE |
| `SK_DIE_TILE` | **疊TILE** | SET_DIE_TILE |
| `SK_STEEP_RESID` | **急降殘差** | SET_DIE_TILE |
| `SK_DENS_X2_CRUSH` | **×2壓回 dens** | SET_TRUE_DENS |
| `SK_DENS_X4_NO_CRUSH` | **×4不壓細** | SET_TRUE_DENS |
| `SK_FOOT_LOCK_ROLE` | **角色腳鎖** | SET_XIAN_LING |
| `SK_SHENG_SI` | **生死數** | SET_XIAN_LING |
| `SK_XIAN_LING` | **憲令解** | SET_XIAN_LING |
| `SK_BYTE_HUI` | **BYTE回** | SET_BYTE_WAKE |
| `SK_BYTE_HUI_V2` | **BYTE回V2真升清** | SET_BYTE_WAKE |
| `SK_WAKE_IP` | **總場WAKE IP楔核** | SET_BYTE_WAKE |
| `SK_WAI_LI_GREEN` | **外力綠幕** | SET_SHQ_RETURN |
| `SK_DONG_YUAN` | **洞緣歸真** | SET_SHQ_RETURN |
| `SK_SHQ_RETURN` | **升清回位** | SET_SHQ_RETURN |

## 總場公式（技能掛鏈）

```
Step0  SK_WAKE_IP
  P1   SK_XIAN_LING
  P2–3 SK_SHENG_SI + SK_DIE_TILE
  P5   SK_DENS_X4_NO_CRUSH（主） / SK_BYTE_HUI_V2
  P5–7 SK_STEEP_RESID + SK_FOOT_LOCK_ROLE
  P8   SK_BYTE_HUI SEAL | Cap0x00→回流
```

## 故意調生死 · 新 BUG 頭鏈

| BUG | K | 閘 |
|-----|---|-----|
| PATH 未聲明混用 | K0b/K3 | G_PATH_DECLARE |
| ×2壓回冒真升清 | K6 | G_NO_CRUSH_OR_LABEL |
| gain 尺度混報 | K9 | G_GAIN_SCALE_LABEL |
| 技能未定名 | K0b | G_SKILL_NAMED_LOAD |
| 死 y（已錄） | K3/K6 | G_SHENG_SI_NO_DEAD_PX |

## 自驗跟命令

TAXONOMY SEAL = **True**（本 write 定名+集+頭鏈+通用法 已落地）

歷史跑次缺口見 `historical_fail`（02145/48/50/51）— 回流改 skill/閘 非補像素。

## 改BUG通用

{
  "name": "改BUG通用法（技能集×生死數×BYTE）",
  "steps": [
    "1 症狀 → 落帶 HEAD|TORSO|FOOT|BG|FRAME|SCALE|PATH",
    "2 對技能集 SET_* 與 skill id",
    "3 對頭鏈最近 K（PATH/名→K0b · 框→K3 · dens→K6 · SEAL→K9）",
    "4 升 G_* · 定名入 TAXONOMY · CapByte 對 skill",
    "5 Cap=0x00 → FAIL_CLOSED 回流 Step0 · 禁末端像素補丁",
    "6 DEAD 入冊 · WAKE_NEG"
  ]
}

H0 `a7651e838cf3228c0da7…`


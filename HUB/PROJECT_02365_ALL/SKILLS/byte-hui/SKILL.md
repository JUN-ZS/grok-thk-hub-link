---
name: byte-hui
description: BYTE回 V2 真升清（BYTE_HUI_V2）— §3 鏈上跑真 dens：P5 CORE×2 multi-pass LOCAL dens + ECC；FLOOR 角色腳權（非 canvas y 死貼）；P8 gain/接縫/分帶/禁 bitexact 假腳；CapByte 0x00→Fail-Closed 回流 Step0。掛憲令解·生死數。用在 總場WAKE 真升清成片。
metadata:
  type: workflow
  version: "2.0.0"
  code: BYTE_HUI_V2
  alias: BYTE回V2 · 真升清
  zh: BYTE回真升清
  write_id: "02148"
  theory: "00_MASTER_ARCHITECTURE_AND_ROUNDTRIP_FORMULA.md §3"
  parent: "02147"
  true_dens: true
  asof: "2026-12-02T04:48:07.122863+00:00"
---

# BYTE回 V2 · 真升清

**一句：** 鏈上 **真 dens** 升清 + 角色腳鎖 · 非死 y bitexact。

## V2 相對 V1

| | V1 | **V2** |
|--|----|--------|
| P5 | 抽象 Cap | **×2 peep · multi-pass detail dens · ECC** |
| FOOT | 閘名 | **FLOOR 角色 vertical 權 · 禁全寬 y 硬貼** |
| P8 | 旗標 | **真 gain / band ncc / bitexact<0.98** |
| 產物 | 僅 SEAL JSON | **FULL 成片 + SEAL** |

## 真升清公式（P5–P7）

```
peep → Lanczos×2 → N×(detail residual) → down
     → ECC lock peep → dens
elev = GOLD + w_STEEP · w_ROLE · (dens−GOLD)
FLOOR: w_ROLE = 角色下半降權（非 y>0.72 全寬死數）
```

## CLI

```bash
python3 byte_hui_v2_true_dens.py --l0 L0.png --spec TILE_SPEC.json --out $RUN
python3 byte_hui_roundtrip.py selftest
```

## 金跑

write **02148** · status **ROUNDTRIP_SEAL_COMMIT_PASS** · gain **1.665** · foot **0.9986** · bitexact **0.594**

## 禁

- DEAD_Y_FRAC_FOOT / bitexact 冒 SEAL（02146）
- 無 dens 只改 Cap 裝真升清
- 跳 P5 自足 PASS


## 全TILE法 × 總場 WAKE（write 02149）

**圖：** peep 紫框 → 抽出 → **×2** → dens → PoU 回（ref 0d2cbe04）

**PATH=FULL_TILE**（BYTE V2 默認金跑 02148）
- 景 peep 亦可升清 = 契約內 FEATURE
- 要景不动 → PATH=PEEP_SUBJECT + ~S bitexact · 勿混

**總場：** Step0 B_V108 → P3 全幅 peep → P5 ×2 真 dens → P8 SEAL / Fail-Closed


## 技能集歸屬（write 02152）

本技能 ∈ **SET_BYTE_WAKE**（BYTE回·總場WAKE 技能集）

全場定名見：`DNA_SKILL_TAXONOMY_02152` · `SETS/CONSTITUTION_SKILL_TAXONOMY_02152/`

| 集 | 本鏈角色 |
|----|----------|
| SET_BYTE_WAKE | 殼·回流 |
| SET_DIE_TILE | P3/P7 疊TILE |
| SET_TRUE_DENS | P5 dens 倍率（主 ×4不壓細） |
| SET_XIAN_LING | 生死·腳·憲令解頭鏈 |

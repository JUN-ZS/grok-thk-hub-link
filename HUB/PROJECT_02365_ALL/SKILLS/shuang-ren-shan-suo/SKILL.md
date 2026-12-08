---
name: shuang-ren-shan-suo
description: 雙人閃縮（SRS）— A75E 雙人閃 dens peep 縮比回扣有影遠景。TRUE：dens大→GRAB虛→PIXEL鎖s→EXT有影底座→外力反GRAB虛實無邊界→目視閘。禁無影再生座/inpaint X/硬疊ghost/降PIXEL/假PASS。write 02349。
metadata:
  type: workflow
  version: "1.0.0"
  code: SRS
  formal: SHUANG_REN_SHAN_SUO_V1
  zh: 雙人閃縮
  write_id: "02349"
  asof: "2026-12-06T02:57:46.983348+00:00"
  gold_move: "flying_knee_02348"
  gold_R: "28fff667-8c29-4b34-a4d4-d6c6c7453527"
  teach_multi: "9967310b-3df6-4f9b-a8ce-8639033a14a4"
  teach_mini: "a3462917-f235-40cc-8115-7fe6030b9716"
  set: SET_SHQ_RETURN
  skill_atom: SK_SHUANG_REN_SHAN_SUO
  preflight_required: true
  visual_gate_required: true
---

# 雙人閃縮（SRS）v1.0.0

**立刻卡：** `SRS_CALL.md`  
**憲本：** `SRS_CANONICAL.md`  
**召回塊：** `REMEMORY.md`  
**LOCK write：** **02349**

## 一句

中景 dens 咬 peep → PIXEL 鎖縮 s → 回扣 **EXT 有影遠景**（虛實無邊界）→ 目視閘。

## 何時用

- 山谷武功裝 **A75E 雙人閃**（solid + cyan wire）新 ACTION / 新 MOVE
- 要 **遠景構圖** 且人 **相對變細** 但不降 peep PIXEL 質
- 要 **腳底真影**（sculou）來自 EXT 原圖，非再生假影
- 教圖錨：c656 · eec · 02347 2D · 02348 飛膝金

## 禁（FAIL A–F · 全標 ? 未目視勿說死）

| 碼 | 負面 | 錯因 |
|----|------|------|
| A | 無影空景當底座 | 再生退影＝假影 |
| B | 大 inpaint 清人 | X 板 |
| C | 硬 alpha 未蓋 EXT 人 | ghost |
| D | peep 再 i2i | 降 PIXEL |
| E | 手估 / 全框 s | 比例崩 |
| F | 閘綠就交 | 假 PASS |

## TRUE 六步

```
0 新中景（不同MOVE）
1 dens大 · PIXEL源
2 GRAB虛 peep大 · BITE from dens
3 測 s = EXT人框 / peep大 · peep小 PIXEL鎖（比例↓≠質↓）
4 底座 = EXT有影原圖
5 外力/虛邊 反GRAB → 目視閘
```

## 公式

```
R = EXT_有影 · (1 − Sp_虛) + resize(peep_dens, s)_虛 · Sp
s = box_people(EXT) / box_people(peep)
影 = EXT 原腳底/塵  ¬ 再生
peep = BITE dens中景  ¬ 遠景重繪人
```

## 工具映射（Imagine）

| 步 | tool |
|----|------|
| 0 中景 | `imagine_text_to_image` 或 ref |
| 1 dens | `imagine_image_to_image` 升清 only |
| 2 peep | `imagine_extract_subject` |
| 4 EXT | `imagine_image_to_image` OUTPAINT 四向 · 保影 |
| 5 反GRAB | `imagine_reference_to_image` **[EXT有影, dens]** 外力虛邊 |

## 先解決 RANK

1 底座必須有影  
2 peep 必須 dens GRAB  
3 s 實測  
4 虛邊反GRAB  
5 目視閘  

## Done

PREFLIGHT + dens peep 源正確 + EXT 有影底座 + 無 FAIL-A–F + 六步板 + 目視 PASS 一句真話。

## 金樣（02348 飛膝）

- dens `b4fe8946-612a-4adb-a2d2-99ae96a665b0`
- EXT `5c0e6683-b2eb-415d-9a40-1f3c0fda15d4`
- R `28fff667-8c29-4b34-a4d4-d6c6c7453527`
- 板 teach_multi `9967310b-3df6-4f9b-a8ce-8639033a14a4` · mini `a3462917-f235-40cc-8115-7fe6030b9716`

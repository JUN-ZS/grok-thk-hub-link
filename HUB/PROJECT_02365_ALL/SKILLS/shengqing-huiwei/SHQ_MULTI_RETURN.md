# SHQ-MULTI · MULTI-RETURN（合眾版）
> write **01273** · 合眾 = 本子技能

**定義：** N×SOLO 後，共用 EMPTY×S* 硬貼共景，必報 slot_ratio。

**入口：**
- CLI `shq_eval_pipeline.py --multi [--hd]`
- API `run_multi`
- 手冊 `SHQ_HEZHONG_RUNBOOK.md`

**公式（模組標準）：**
```text
S* = geom|max(S_i)
ratio_i = S_i / S*
feet_vm_i = S* · feet_t_i
xy_i = round(feet_vm_i − feet_d_i)
```

**禁：** Group Plate · N 份 SOLO 底圖疊加 · 不報 ratio · 跳過各機閘

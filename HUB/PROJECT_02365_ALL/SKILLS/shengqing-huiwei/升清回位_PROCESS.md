# 升清回位 · PROCESS v1.7.1 · write 01273

## 合眾（默認多機）

1. 讀 `SHQ_CANONICAL` → `DO_NOT_REPEAT` → **`SHQ_HEZHONG_RUNBOOK`** → 金案  
2. PREFLIGHT PASS  
3. `python3 shq_eval_pipeline.py --run-dir $RUN --multi --hd`  
4. 交付 `FINAL_FULL/*_FULL.png` 原寸  

## 單機

`python3 shq_eval_pipeline.py --run-dir $RUN --solo I [--hd]`

## 詳

`SHQ_HEZHONG_RUNBOOK.md` §0–§8

## PARTMAP 四角（01329）
见 SHQ_PARTMAP_4CORNER_MAT.md · STICK_PARTMAP_4CORNER_MAT_GUIDED


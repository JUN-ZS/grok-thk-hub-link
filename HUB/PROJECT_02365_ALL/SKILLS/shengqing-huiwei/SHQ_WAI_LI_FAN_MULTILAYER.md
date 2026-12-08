# SHQ · 外力反多层（1–N）（01455）

**formal:** `WAI_LI_FAN_MULTILAYER_V1`  
**母:** `SHQ_WAI_LI_FAN.md`（01454）· §19m  
**PY:** `shq_wai_li_fan_multilayer.py`  
**金跑:** `PROJ_SHQ_WLF_MULTI_01455/midshot_run` 中景

## 一句

```text
1–N 层每层完整 [(生,除,洞,扣)×(反)] + 放大加清
X 层 = 父 peep 的 CLIP/CROP → 子 L0
回位：子 RETURN 经 X 的 MARK 虚拟洞 反扣入父，再入根
除/生 = Grok Imagine 外部 EDIT（禁 OpenCV 偷步）
```

## 结构

```text
L0  中景 SRC
    Imagine除 → 扣洞 MARK0 → 真洞 → peep0=CLIP
    Imagine生 → 放大加清 → RETURN0
L1  L0.peep 作 L0'
    Imagine除脸 → MARK1 → …
    RETURN1
STACK  RETURN1 --MARK1--> peep0 槽 --MARK0--> ROOT
```

## 闸

每层：Imagine除/生 · MARK冻 · 真洞 · outside0 · 反板  
栈：每跳 via MARK · elev_remap=false

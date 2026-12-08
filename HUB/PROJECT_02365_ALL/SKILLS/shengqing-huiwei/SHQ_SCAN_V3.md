# EXT_OUTLINE_SCAN_V3 (write 01286)

问题：调用扫描层不够好（bbox 涂、肢缝弱、无关节种子）。

升级：
1. adaptive multi-Canny
2. Scharr + DoG + Meijering ridge
3. skeleton + junction seeds
4. canny-cut WS **真 mask**
5. SLIC superpixels
6. LABEL_HARD + LEAVES_HARDMASK peep（E-57 禁 bbox）

调用：
```bash
python3 shq_call_suite.py --mecha MECHA_RGBA.png --out EXT_CALL_SUITE_V3 --max-depth 3
# 内部调 shq_ext_outline_scan_v3.py
```

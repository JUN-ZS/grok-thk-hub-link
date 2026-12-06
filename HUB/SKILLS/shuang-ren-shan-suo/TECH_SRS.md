# TECH · 雙人閃縮 SRS · write 02349

## 工具鏈

1. text_to_image · 新 MOVE 中景 16:9
2. image_to_image densify only
3. extract_subject peep
4. image_to_image OUTPAINT 四向 EXT · 保完整人+影
5. reference_to_image asset_ids=[EXT有影, dens] · 外力反GRAB 虛邊

## 禁工具用法

- 禁止用無影空景（inpaint 清人後）當 reference 第 0 張
- 禁止 OpenCV 大半徑 inpaint 當 除人主路
- 禁止 peep 再走一輪 i2i dens「再清」

## 交付

R_*.jpg · BOARD 六步 · C656 四格 · UNDERSTAND · SEAL json

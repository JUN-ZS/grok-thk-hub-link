# peep 三欄 ratio

- **COVER**（主推）：每欄 scale-to-cover → center crop → 640×1080，不 stretch
- **RATIO16**：每欄真 16:9 contain，黑邊可接受
- **禁止**：`resize(640,1080)` 硬拉 16:9 源（人物變扁）

欄序固定：`SRC | soft全幅(COL2) | soft→ROI→paste(COL3)`

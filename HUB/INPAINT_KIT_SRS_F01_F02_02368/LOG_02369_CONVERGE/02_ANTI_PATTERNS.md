# 禁止做法（踩坑 → 憲）

| ID | 反模式 | 為何錯 | 正解 |
|----|--------|--------|------|
| AP01 | Drive curl 當二進位 | 回 HTML | HUB raw / 用戶直丟沙箱 |
| AP02 | STEP1 未過就 Mode1 | 洞檔/I-frame 未知 | Fail-Closed 停 |
| AP03 | `reference_to_image` 整 tile 當 Mode1 | 脫 mask 格、整幅重畫 | `region_edit` + mask poly |
| AP04 | 信模型「不會改洞外」 | region_edit 仍漏改 | **hard gate mask0→MIX** |
| AP05 | T1 不掛 `00_FACE_REF` | 身份漂移 | SOLID 必附 75AE SPIKY |
| AP06 | wire 洞用 solid dens 邏輯 | wire→solid | T2 專用 wire prompt · 禁 flesh |
| AP07 | Mode2 貼 dens 裸 resize | 對不齊 hole | 只貼 Mode1_gated 或 measured_s LANCZOS 鎖縮 peep |
| AP08 | 自封 PIPI 0xFF 無 peep | 假 SEAL | 最高 `REVIEW_VISUAL` 等人 |
| AP09 | 整幅 i2i 重繪 WIDE/遠景 | 毀長影/倒影 | 只 255 貼回 EXT 底座 |
| AP10 | FLF reverse / 未 EDIT 交 A.R raw | 違 tempo 憲 | forward-only；STEP4 才 A.R+DIRBUS |
| AP11 | `-movflags +faststart` | 環境腐檔 | 禁止 |
| AP12 | 單 PART >80MB 不拆 | 違 efv3 | 分 PART + MANIFEST sha256 |

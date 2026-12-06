# SRS_CANONICAL · 雙人閃縮 憲本 · write 02349

## 0 名

| | |
|--|--|
| 中文 | 雙人閃縮 |
| code | SRS |
| formal | SHUANG_REN_SHAN_SUO_V1 |
| skill id | shuang-ren-shan-suo |
| atom | SK_SHUANG_REN_SHAN_SUO |
| set | SET_SHQ_RETURN（回位系 · peep 回景） |

## 1 不變量

1. **身份** A75E solid + cyan wire 雙人閃 · 全身含靴 · Zoom no crop  
2. **peep 源** = dens 中景 BITE · 非遠景重繪  
3. **底座** = EXT 有影原像素 · sculou 真  
4. **PIXEL 鎖** = 比例 s↓ · 質/MB 不降 · 單次 LANCZOS  
5. **虛/實無邊界** = GRAB 虛 α + 反GRAB 虛疊/外力  
6. **目視閘** 必過 · 禁假 PASS  

## 2 與 eec / c656 / 1eb 合流

| 教 | 義 |
|----|-----|
| eec | 大 dens→小框 · 洞/座 · 回扣 |
| c656 | peep大→PIXEL鎖小→有影遠 · 無影錯 X |
| 1eb | 4 GRAB 虛 · 5 反GRAB 虛實無邊界 |

## 3 公式

見 SKILL.md · `R = EXT(1-Sp)+peep×s`

## 4 FAIL 冊

A 無影座 · B X板 · C ghost · D 降PIXEL · E 錯s · F 假PASS

## 5 歷史金

| write | MOVE | R |
|-------|------|---|
| 02346 | 旋踢 | 9f4953d5-367d-41c5-a3c0-4a034241280c |
| 02348 | 飛膝 | 28fff667-8c29-4b34-a4d4-d6c6c7453527 |
| 02347 | 2D 教 | multi/mini |

## 6 與 SHQ / 格格 邊界

- 本技能 = **雙人閃遠景 peep 縮回** 專鏈  
- 臉 soft dens 可掛 格格2/3 作 dens 前處理 · 但 peep 回扣仍走 SRS  
- 禁把 SHQ 洞綠 / inpaint 大清人當 SRS 主路  

## 7 SEAL

TAXONOMY 入冊 write 02349 · HUB pack HUB_PUSH_02349_SHUANG_REN_SHAN_SUO

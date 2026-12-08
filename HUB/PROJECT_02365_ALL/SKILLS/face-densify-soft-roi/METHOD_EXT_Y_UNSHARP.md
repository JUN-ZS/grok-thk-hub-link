# METHOD · EXT_Y_UNSHARP_V1（身清外力）
> write **01763** 身清供應 · asof 2026-11-15  
> 取代 I2I 身清當 **色鎖必選** 時的 body canvas

## 一句
全幅 **Y-only unsharp** · chroma/luma 構造鎖 SRC · 臉 SRC 橢圓硬還 · **無 I2I** · 無變衣色。

## LOCK 參數
| 鍵 | 值 |
|----|-----|
| amount | **0.55** |
| radius | **1.2**（Gaussian） |
| space | YCrCb · 只改 Y |
| face | SRC ellipse hard restore after unsharp |
| a8b | false |
| i2i | **禁止**（本槽） |

## hub
`hub_gege2_ext_dens/A_XXXX.jpg`（raw: `*_ext_raw.jpg`）

## 金證
- A_0–40 EXT alone · PIPI 41/41  
- A_0034 coat：I2I mae~25 漂色 → EXT mae~2.1 色穩

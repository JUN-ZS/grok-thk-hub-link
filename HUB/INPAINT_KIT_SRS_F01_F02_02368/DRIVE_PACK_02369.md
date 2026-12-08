# Drive 二進位包地圖 · write 02369（`SRS_SET1_SET2_PACK_02369`）

> **用途**：GitHub 文字層已有 `TIMELINE_SET_AR_SPEC.md` + F01/F02 父套件；**完整 SET_1→SET_2 時間線／四洞／BOARD／PART 二進位** 因單次上傳 ≤10 MB，改存 Google Drive，無損拆 4 子包。  
> **解壓後自動歸位**：同一目錄 `SRS_SET1_SET2_PACK_02369/`  
> **SEAL**：與 `TIMELINE_SET_AR_SPEC.md` 同寫 `0xFF`

---

## 0 · 總入口

| 項 | 連結 |
| :--- | :--- |
| **資料夾總入口** | [SRS_SET1_SET2_PACK_02369](https://drive.google.com/drive/folders/1VolhsNnyFSkscH5xvVr6jrAX5DU0y2Lm) |
| **HUB 規格（本 repo）** | [`TIMELINE_SET_AR_SPEC.md`](./TIMELINE_SET_AR_SPEC.md) |
| **父層四洞 README** | [`README.md`](./README.md) |

---

## 1 · 檔案清單（拆包對照）

| # | 檔名 | 約略大小 | 內容 | Drive |
| :---: | :--- | ---: | :--- | :--- |
| — | `SET1_SET2_TIMELINE_CARRIER_PART00.mp4` | 2.79 MB | 0.125s 強制 I-frame 時間線載體（6 鏡 · 1080p CRF 17） | [open](https://drive.google.com/file/d/1wCEyXDelojTwSU5PQPUEpR2hx7z9muAE/view?usp=drivesdk) |
| — | `BOARD_SET1_SET2_3SHOT_TIMELINE_PROOF.jpg` | 1.45 MB | 兩組三鏡連動 + 實測總覽板 | [open](https://drive.google.com/file/d/1YHOj8D1ETwuLnYL-uf6DgeQMJg4p41Jh/view?usp=drivesdk) |
| 01 | `01_INDEX_FACE_AND_SET1_3SHOTS.zip` | 5.28 MB | `TIMELINE_INDEX.json` · `INPAINT_MANIFEST.json` · `00_FACE_REF_75AE_SPIKY.jpg` + SET_1 三鏡與總洞遮罩 | [open](https://drive.google.com/file/d/1tqYL-ZdcnYuhjwaIuo_WXabZVaTMlCUS/view?usp=drivesdk) |
| 02 | `02_SET1_CANYON_DUAL_HOLES_KIT.zip` | 6.73 MB | SET_1 紅岩峽谷雙洞 4 件套 | [open](https://drive.google.com/file/d/1asrQgyJdGT3vXJvtFG94L-yCD1iEjWpg/view?usp=drivesdk) |
| 03 | `03_SET2_STORM_BRIDGE_3SHOTS.zip` | 4.24 MB | SET_2 暴雨古石橋換景三鏡與總洞遮罩 | [open](https://drive.google.com/file/d/1iV7xrx6p2uoT3S2yLU6q_lKjLP6MMU0d/view?usp=drivesdk) |
| 04 | `04_SET2_STORM_BRIDGE_DUAL_HOLES_KIT.zip` | 6.06 MB | SET_2 暴雨古石橋雙洞 4 件套 | [open](https://drive.google.com/file/d/1PU0iQVFEsvuK_QUCOgLYQaK9t7ZJ3ZQZ/view?usp=drivesdk) |

原單包名 `SRS_SET1_SET2_TIMELINE_INPAINT_AR_PACK_02369.zip`（~25.1 MB）≡ 上表 4 zip + MP4 + BOARD 之合。

---

## 2 · 下一 AI 最短取包步驟

```text
1. 開資料夾總入口 → 下載全部 6 個檔（4 zip + mp4 + board）
2. 解壓 01～04 至同一工作目錄 SRS_SET1_SET2_PACK_02369/
3. 並排放 PART00.mp4 與 BOARD_…PROOF.jpg
4. 讀 HUB TIMELINE_SET_AR_SPEC.md §4 → Mode 1→2 → FLF → A.R → DIRBUS 7
```

**硬閘提醒**：禁 `-movflags +faststart`；I-frame 落點以 `TIMELINE_INDEX.json` 為準；實人必附 `00_FACE_REF_75AE_SPIKY.jpg`；mask 255=唯一准動洞。

---

## 3 · 與 write 02368 關係

- `02368`：F01/F02 遠景分洞父套件（已扁平在本 HUB 目錄 binary）
- `02369`：SET_1→SET_2 三鏡換景 + 0.125s 時間線載體 + 下一 AI 自出 A.R 交接（**binary 在 Drive，憲在本檔 + TIMELINE_SET_AR_SPEC.md**）

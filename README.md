# LaTeX_OCR-part2（LaTeX_OCR，第 2／3 個）

這個 repo 放：`test-00000-of-00001.parquet` part00～part01、`train-00000-of-00001.parquet` part00～part07。

LaTeX_OCR 整份 1.11 GB，分成 3 個 repo，每個約 0.5 GB，給有大小限制的鏡像工具下載。要用某個檔案，放它的 repo 都要下載，對照表在下面。

## 資料集

| 項目 | 說明 |
|---|---|
| 內容 | 公式圖片轉 LaTeX |
| 訓練步驟 | ⑤ SFT |
| 規模 | 94,236 筆 |
| 用到的訓練框架 | ms-swift、Unsloth |
| 授權 | Apache-2.0 |

授權是 2026-12-17 從資料集頁面查的；「頁面沒標示」代表頁面沒寫授權，使用前要先確認。原作者的說明和引用方式在 `LaTeX_OCR/README.md`（Hugging Face 上的 dataset card，原樣保留）。

## 來源

[linxy/LaTeX_OCR](https://huggingface.co/datasets/linxy/LaTeX_OCR)，revision `e4167ee052306f9fa006ea6703161956f8af9f6e`，2026-12-18 下載，收錄 16 個檔案、1,110,015,885 bytes，內容沒有修改。每個檔案都核對了位元組數；Git LFS 檔案的 SHA-256 和 Hugging Face 公布的值相同，其他小檔案的 git blob SHA-1 和 Hugging Face 的值相同。`SHA256SUMS` 是下載時算的。

沒有收錄 Hugging Face 的 `.gitattributes`：它只是 Hugging Face 端的 Git LFS 設定，放進來反而會讓有裝 git-lfs 的電腦誤判檔案。

## 收錄範圍

| 檔案（`LaTeX_OCR/` 底下） | 大小（bytes） | 放在 |
|---|---|---|
| `README.md` | 5,730 | part1 |
| `full/test-00000-of-00001.parquet` | 47,575,275 | part1 |
| `full/train-00000-of-00001.parquet` | 383,401,054 | part1:00-07 |
| `full/validation-00000-of-00001.parquet` | 42,633,842 | part1 |
| `human_handwrite/test-00000-of-00001.parquet` | 905,665 | part1 |
| `human_handwrite/train-00000-of-00001.parquet` | 16,189,089 | part1 |
| `human_handwrite/validation-00000-of-00001.parquet` | 961,275 | part1 |
| `human_handwrite_print/test-00000-of-00001.parquet` | 78,567 | part1 |
| `human_handwrite_print/train-00000-of-00001.parquet` | 1,180,941 | part1 |
| `human_handwrite_print/validation-00000-of-00001.parquet` | 76,544 | part1 |
| `small/test-00000-of-00001.parquet` | 161,866 | part1 |
| `small/train-00000-of-00001.parquet` | 265,175 | part1 |
| `small/validation-00000-of-00001.parquet` | 161,866 | part1 |
| `synthetic_handwrite/test-00000-of-00001.parquet` | 61,759,146 | part2:00-01 |
| `synthetic_handwrite/train-00000-of-00001.parquet` | 492,809,356 | part2:00-07,part3:08-09 |
| `synthetic_handwrite/validation-00000-of-00001.parquet` | 61,850,494 | part3:00-01 |

超過 49 MiB 的檔案切成 49 MiB 的分割檔（`檔名.part00`、`.part01`……）；分割檔超過 100 個的，編號用三位數（`.part000`……）。每個 repo 另外都有：

- `MANIFEST.tsv`：每個檔案的路徑、大小、SHA-256、核對方式、存放位置和 Hugging Face 下載網址。`stored_as` 的 `part2:007-016` 表示 part2 放 `.part007`–`.part016`。
- `SHA256SUMS`：合併後各檔案的 SHA-256。

## 各 repo 內容

| Repo | 內容 | 大小 |
|---|---|---|
| [part1](https://github.com/chihyu-wang-tsmc/LaTeX_OCR-part1) | 13 個檔案（`README.md`～`validation-00000-of-00001.parquet`） | 493.6 MB |
| [part2](https://github.com/chihyu-wang-tsmc/LaTeX_OCR-part2) | `test-00000-of-00001.parquet` part00～part01、`train-00000-of-00001.parquet` part00～part07 | 472.8 MB |
| [part3](https://github.com/chihyu-wang-tsmc/LaTeX_OCR-part3) | `train-00000-of-00001.parquet` part08～part09、`validation-00000-of-00001.parquet` part00～part01 | 143.6 MB |

## 還原

全部 3 個都下載後，疊到同一個資料夾再合併分割檔：

```bash
for i in $(seq 1 3); do git clone --depth 1 https://github.com/chihyu-wang-tsmc/LaTeX_OCR-part$i.git; done
mkdir -p LaTeX_OCR-full
for i in $(seq 1 3); do cp -r LaTeX_OCR-part$i/LaTeX_OCR LaTeX_OCR-full/; done
cp LaTeX_OCR-part1/{MANIFEST.tsv,SHA256SUMS} LaTeX_OCR-full/
cd LaTeX_OCR-full
for p in $(find LaTeX_OCR -name '*.part00' -o -name '*.part000'); do f=${p%.part*}; cat "$f".part* > "$f" && rm "$f".part*; done
sha256sum -c SHA256SUMS
```

合併後的 `LaTeX_OCR/` 和 Hugging Face 上的檔案結構相同，可以用 `datasets.load_dataset("./LaTeX_OCR")` 讀，或直接讀裡面的檔案。

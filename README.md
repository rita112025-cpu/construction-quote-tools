# construction-quote-tools（公開發布包）v0.4.2

台灣機電工程報價單／標單（BOQ）批次清洗與可比較性判定工具組，公開發布版本。

> 本 repository 是**發布包（deliverable release）**，不是完整原始碼開發倉庫。
> 三個 ZIP 均已通過機密性掃描（denylist 0 命中）與 SHA256 完整性驗證，詳見
> [`RELEASE_AUDIT_REPORT.md`](RELEASE_AUDIT_REPORT.md)、
> [`RELEASE_CONFIDENTIALITY_AUDIT.json`](RELEASE_CONFIDENTIALITY_AUDIT.json)、
> [`TEST_REPORT.md`](TEST_REPORT.md)。

## 這不是什麼

這裡**不包含**完整「機電查價系統」——沒有正式報價資料庫、沒有 API、沒有帳號權限或
部署／備份機制。三個 ZIP 是本機批次執行的分析工具，用於清洗與比對你自己準備的
報價單／標單檔案。

## 三個下載選項

三個 ZIP 已改放在 [Release v0.4.2](https://github.com/rita112025-cpu/construction-quote-tools/releases/tag/v0.4.2) 的 assets，目前不再存放於 `main` 分支的根目錄；先前 Git 提交紀錄仍予保留，未進行歷史改寫。

| ZIP | 用途 | 何時選它 |
|---|---|---|
| [`batch_workspace_unified_public.zip`](https://github.com/rita112025-cpu/construction-quote-tools/releases/download/v0.4.2/batch_workspace_unified_public.zip) | 整合包：quote cleaner + BOQ cleaner + parser + 桌面 UI + 整合測試 | 想一次跑三種分析、或想用圖形介面 |
| [`boq_cleaner_batch_workspace_public.zip`](https://github.com/rita112025-cpu/construction-quote-tools/releases/download/v0.4.2/boq_cleaner_batch_workspace_public.zip) | 只有標單（BOQ）清洗工具 | 只需要把多層階層、父子拆列的標單轉成乾淨表格 |
| [`construction_quote_parser_v0.4.2_batch_workspace.zip`](https://github.com/rita112025-cpu/construction-quote-tools/releases/download/v0.4.2/construction_quote_parser_v0.4.2_batch_workspace.zip) | 只有報價「可比較性判定」規則引擎 | 只需要判斷兩筆報價規格是否真的可比價 |

Release 內同時附上 [`SHA256SUMS_PUBLIC.txt`](https://github.com/rita112025-cpu/construction-quote-tools/releases/download/v0.4.2/SHA256SUMS_PUBLIC.txt)，下載後請以此檔驗證雜湊。

> 註：單獨的 quote cleaner ZIP 屬於內部限定發布，未包含在此公開 repo 中。

## 快速開始（以整合包為例）

1. 解壓 `batch_workspace_unified_public.zip`。
2. 確認 `_batch_workspace\input` 已隨 ZIP 建立。
3. 執行 `check_prerequisites.bat`；若提示缺少 Python 套件，依畫面指示執行
   `py -3 -m pip install ...`（或 `python -m pip install ...`）。
4. 執行 `setup_environment.bat`，建立 construction parser 專用 `.venv`。
5. 將待分析檔案放入 `_batch_workspace\input`。
6. 執行 `run_all_batch_tools.bat`，或雙擊 `start_ui.bat` 使用桌面 UI。
7. 到 `_batch_workspace\output` 查看結果。

需求：Windows、Python ≥ 3.10（測試環境為 3.11.9 / 3.14.6）；construction
parser 處理 `.xls`/`.xlsx`/`.xlsm` 時需要 Microsoft Excel（純 CSV 不需要）。

`boq_cleaner`、`construction_quote_parser` 兩個獨立 ZIP 各自附有 README，可單獨解壓、
單獨執行，不依賴整合包。

## 驗證與稽核文件

| 檔案 | 內容 |
|---|---|
| [`RELEASE_AUDIT_REPORT.md`](RELEASE_AUDIT_REPORT.md) | 完整發布稽核報告（測試矩陣、機密掃描、SHA256 比對） |
| [`RELEASE_CONFIDENTIALITY_AUDIT.json`](RELEASE_CONFIDENTIALITY_AUDIT.json) | 機密性掃描機器可讀結果 |
| [`RELEASE_MEMBER_DIFF.json`](RELEASE_MEMBER_DIFF.json) | 新舊發布版 ZIP 內容差異 |
| [`RELEASE_MANIFEST.json`](RELEASE_MANIFEST.json) | 建置中繼資料（版本、雜湊、檔案大小） |
| [`TEST_REPORT.md`](TEST_REPORT.md) | 回歸測試結果 |
| [`SHA256SUMS_PUBLIC.txt`](SHA256SUMS_PUBLIC.txt) | 僅此三個公開 ZIP 的檢查碼（下載後請以此檔驗證，而非 `SHA256SUMS.txt`） |

機密掃描結論為：依目前維護的私人機密詞清單及本輪掃描範圍未發現已知命中，
**不構成對未知機密資訊的絕對保證**。

## License

This project is not open source. All rights are reserved.

The public availability of this repository does not grant permission
to copy, modify, redistribute, sublicense, or commercially use its
proprietary contents.

Third-party components remain subject to their respective licenses.
See [LICENSE](LICENSE).

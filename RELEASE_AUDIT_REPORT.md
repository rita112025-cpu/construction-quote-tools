# Public Release 修正、驗收與正式切換報告

結論：**PASS — 可正式公開**

驗證環境：Windows；Python 3.14.6（驗收器與 parser 專屬 venv）、Python 3.11.9（cleaner、UI、integration 完整相依環境）  
正式交付目錄：`_deliverables`  
正式切換時間：2026-07-23 11:22（Asia/Taipei）  
完整 stdout、stderr、指令、exit code 與耗時：`_public_release_fix_backup_20260723_103041/formal_post_switch_verification/`

## 【確認】修改檔案

| 檔案／範圍 | 修改內容 |
|---|---|
| `build_release.py` | 改為 Public-only 時間戳 staging、私人 denylist、pre-zip 與 ZIP 雙重 Gate、fail-closed candidate rename、Public-specific 多層 checksum、manifest 與外層 metadata。建置程式不硬編碼私人詞彙或資料庫 hash。 |
| `test_public_release.py` | 新增 filename、Markdown、YAML、一般文字、ZIP member、binary skip 與「建置碼不嵌入私人詞彙」測試。 |
| `verify_public_release.py` | 新增 22 項 Windows 驗收矩陣、timeout=exit 124、完整 stdout/stderr/指令/時間保存、正式交付重驗。 |
| `audit_public_artifacts.py` | 新增三個 Public ZIP 的 clean-extract／ZIP 全 denylist 與 legacy hash marker 獨立檢查。 |
| `compare_release_members.py` | 新增新舊 member 與內容 hash 完整分類；unexpected 差異會 exit non-zero。 |
| `boq_cleaner/修復紀錄.md`（來源與整合副本） | 整批真實檔名、專案描述與實際統計改為合成示例。 |
| `entities.yaml`（來源與整合副本） | 真實供應來源名稱及來源統計去識別化；規則欄位與 `must_match` 不變。 |
| `comparison_rules.yaml`（來源與整合副本） | 真實廠商名稱、精確價差情報與來源式證據改為通用說明；判定 action/reason code 不變。 |
| BOQ／quote cleaner 公開文字與測試 | 移除私人資料庫預設檔名與舊測試專案名稱；內部資料庫改由通用名稱或環境變數掛載。 |
| parser `.gitignore` | 來源 repo 保留 `!tests/fixtures/phase3_sample.csv`；整合副本新增 `!phase3_sample.csv`，均位於 `phase3*.csv` 後。 |
| Public documents | 移除絕對保證，改為「依目前私人詞表與本輪掃描範圍未發現已知命中」。 |

## 【確認】22 項正式交付驗收矩陣

以下結果是正式切換後直接對 `_deliverables` 重跑，不沿用 staging 結果。

| name | exit_code | result | duration_seconds |
|---|---:|---|---:|
| compileall | 0 | PASS | 0.971 |
| quote_cleaner_pytest | 0 | PASS | 4.249 |
| boq_cleaner_pytest | 0 | PASS | 5.555 |
| boq_sample_regression | 0 | PASS | 1.006 |
| parser_regression | 0 | PASS | 0.743 |
| parser_edge_cases | 0 | PASS | 0.946 |
| ui_helpers_pytest | 0 | PASS | 1.349 |
| integration_source | 0 | PASS | 103.863 |
| version_gate_positive | 0 | PASS | 0.555 |
| version_gate_negative | 3 | PASS（預期非零） | 0.328 |
| confidentiality_gate_positive | 0 | PASS | 0.520 |
| confidentiality_unit_tests | 0 | PASS | 0.448 |
| negative_filename | 2 | PASS（預期非零） | 0.468 |
| negative_yaml | 2 | PASS（預期非零） | 0.495 |
| negative_markdown | 2 | PASS（預期非零） | 0.261 |
| negative_zip_content | 2 | PASS（預期非零） | 0.287 |
| zip_crc_and_full_member_read | 0 | PASS | 0.385 |
| outer_sha256_and_manifest | 0 | PASS | 0.746 |
| public_inner_sha256 | 0 | PASS | 1.615 |
| setup_environment_bat | 0 | PASS | 44.982 |
| integration_clean_extract | 0 | PASS | 113.318 |
| clean_extract_confidentiality_scan | 0 | PASS | 0.005 |

總計：**22 PASS / 0 FAIL / 0 timeout**。

先前 `parser_edge_cases` 的失敗紀錄為 Python 3.11 環境缺少 `rapidfuzz` 的驗收器配置錯誤；修正為 parser 專屬 Python 3.14 venv 後，候選版及正式版均重新跑滿全部矩陣並 exit 0。未沿用該失敗輪報告。

## 【確認】六組回歸測試數字

| 測試 | 實際指令 | 實際輸出 | Exit code |
|---|---|---|---:|
| quote cleaner | `Python311/python.exe -m pytest tests -q`（cwd: `tools/quote_cleaner`） | `91 passed, 8 skipped` | 0 |
| BOQ cleaner | `Python311/python.exe -m pytest tests -q`（cwd: `tools/boq_cleaner`） | `43 passed, 3 skipped` | 0 |
| parser regression | `parser/.venv/Scripts/python.exe -c "from quote_parser.cli import main_regression; raise SystemExit(main_regression())"` | `16 passed, 0 failed` | 0 |
| parser edge cases | `parser/.venv/Scripts/python.exe scripts/test_phase3_edge_cases.py` | `4 passed, 0 failed` | 0 |
| UI helper | `Python311/python.exe -m pytest tests/test_ui_helpers.py -q` | `15 passed` | 0 |
| integration（來源） | `Python311/python.exe test_integration.py -v --root batch_workspace_unified` | `Ran 13 tests ... OK` | 0 |
| integration（clean extract） | `Python311/python.exe test_integration.py -v --root <clean-extract>/batch_workspace_unified` | `Ran 13 tests ... OK` | 0 |

## 【確認】正式 Public ZIP 機密性 Gate

掃描範圍：每個正式 ZIP 的 clean extract（等同解壓態）及 ZIP member 名稱／內容；私人 denylist 全量載入，但私人詞彙內容不寫入本報告。文字解碼依序嘗試 `utf-8-sig`、`utf-8`、`cp950`。legacy database hash marker 以私人 term ID 獨立掃描。

| ZIP | 解壓態 files | ZIP members | skipped binary（解壓＋ZIP） | denylist matches | legacy hash marker matches |
|---|---:|---:|---:|---:|---:|
| `batch_workspace_unified_public.zip` | 98 | 101 | 38 | 0 | 0 |
| `boq_cleaner_batch_workspace_public.zip` | 34 | 37 | 4 | 0 | 0 |
| `construction_quote_parser_v0.4.2_batch_workspace.zip` | 35 | 38 | 30 | 0 | 0 |

外層 `SHA256SUMS.txt`、`RELEASE_MANIFEST.json`、`TEST_REPORT.md`、`PUBLIC_RELEASE_CONTENTS.txt` 的 legacy hash marker matches：**0**。

完整機器可讀結果：`RELEASE_CONFIDENTIALITY_AUDIT.json`。

## 【確認】新舊 ZIP member diff

`batch_workspace_unified_public.zip` 使用保全的 `public_zip_members_before.txt`；其內容與切換前正式 ZIP 的實際清單完全一致。另兩包使用各自切換前正式 ZIP 作為同名 baseline。

| ZIP | 新增 | 刪除 | 路徑與內容均不變 | 路徑不變、內容預期修改 | unexpected |
|---|---:|---:|---:|---:|---:|
| `batch_workspace_unified_public.zip` | 0 | 0 | 83 | 18 | 0 |
| `boq_cleaner_batch_workspace_public.zip` | 0 | 0 | 28 | 9 | 0 |
| `construction_quote_parser_v0.4.2_batch_workspace.zip` | 0 | 0 | 34 | 4 | 0 |

新增分類：**無**。  
刪除分類：**無**。  
所有 member 路徑集合不變；不存在未歸類差異。

內容預期修改完整清單：

- 整合 Public（18）：`SHA256SUMS.txt`、內附 `TEST_REPORT.md`、BOQ 的 `README.md`／`SHA256SUMS.txt`／`boq_cleaner.py`／`data/README.md`／`history_price.py`／兩份 sample regression 報告／`actual_results.csv`／`修復紀錄.md`、parser 的 `.gitignore`／`SHA256SUMS.txt`／`comparison_rules.yaml`／`entities.yaml`、quote cleaner 的 `README.md`／`SHA256SUMS.txt`／`test_regression.py`。
- BOQ Public（9）：`README.md`、`SHA256SUMS.txt`、`boq_cleaner.py`、`data/README.md`、`history_price.py`、兩份 sample regression 報告、`actual_results.csv`、`修復紀錄.md`。
- parser ZIP（4）：`.gitignore`、`SHA256SUMS.txt`、`comparison_rules.yaml`、`entities.yaml`。

每個 unchanged member 的完整清單及逐項分類保存在 `RELEASE_MEMBER_DIFF.json`。

## 【確認】`.gitignore` negation

整合副本沒有自己的 `.git`，直接 `git -C <integrated-copy>` 會 exit 128；因此使用來源 repo 的唯讀 `.git` 搭配整合副本作為 `--work-tree`，由實際 Git 引擎讀取整合副本的 `.gitignore`。

```text
--- integrated copy ---
command: git -c core.excludesFile=NUL --git-dir=<source-repo>/.git --work-tree=<integrated-copy> check-ignore -v --no-index phase3_sample.csv
.gitignore:35:!phase3_sample.csv    phase3_sample.csv
verbose_exit=0
plain_check_ignore_exit=1
result=PASS (fixture is not ignored)

--- source repo ---
command: git -c core.excludesFile=NUL -c safe.directory=<source-repo> -C <source-repo> check-ignore -v tests/fixtures/phase3_sample.csv
.gitignore:35:!tests/fixtures/phase3_sample.csv    tests/fixtures/phase3_sample.csv
verbose_exit=0
plain_check_ignore_exit=1
result=PASS (fixture is not ignored)
```

兩處的其他 `phase3_private_output.csv` 均由 `phase3*.csv` 規則命中（exit 0）。完整輸出：`RELEASE_CHECK_IGNORE.txt`。

## 【確認】正式 ZIP 切換前後 SHA256

| ZIP | 切換前 SHA256 | 切換後 SHA256 | 是否修改 |
|---|---|---|---|
| `batch_workspace_unified_internal.zip` | `4884e392109f5406357d5fdfe3dcf40a7636051fc8f5f008d3be2f758620a8c1` | 同左 | 否，位元未變 |
| `batch_workspace_unified_public.zip` | `5957115bef701fe923176e0f76152490f6fbace2f063e8bea50a072d0efb8ef8` | `d91a8075de06c4fcb3b4bbd81895ce9c6357721e50fb07b846e3f49d66fae2b5` | 是 |
| `boq_cleaner_batch_workspace_internal.zip` | `424469e3c61a57ac461b1edeec7cfaf0e0d75c125125e4626a48322d7d5d1c6a` | 同左 | 否，位元未變 |
| `boq_cleaner_batch_workspace_public.zip` | `094c11ea3cbce0df9f068902a8f2ad70933adf4f9d78bd4e3e849adcbf72737d` | `20dedcf292497fd17f8f3db561021eddaaf87d3476061c18eb24a0ddb9fa6633` | 是 |
| `construction_quote_parser_v0.4.2_batch_workspace.zip` | `8e0c8904055e9d39197c5a76ec6783a1446a304b24906b4228b321be1a4310a0` | `e0f07263378b900d55f4f0e1da905138d3b0c0f0380b556ed1ec5a2e017b1aa5` | 是 |
| `quote_cleaner_batch_workspace_unified.zip` | `527c4fee9054871ecbb222bb150cb1bc32d68adcac753a1a9cb6a1b642ededb8` | 同左 | 否，位元未變 |

舊三個受影響 ZIP 未刪除，已封存於：`_deliverables_archived_confidential/public_superseded_20260723_112232/`。

## 【確認】正式切換

- 新整合 Public ZIP：`_deliverables/batch_workspace_unified_public.zip`
- 舊受影響 ZIP 封存：`_deliverables_archived_confidential/public_superseded_20260723_112232/`
- Internal ZIP：兩個正式 Internal ZIP SHA256 均完全未修改
- 另一未受影響 ZIP：quote cleaner ZIP SHA256 完全未修改
- 外層 SHA256SUMS：6 個 ZIP，**0 missing / 0 mismatch**
- Public 內層 SHA256SUMS：172 項，**0 missing / 0 mismatch**
- Manifest：**0 missing / 0 hash mismatch / 0 size mismatch**
- ZIP CRC 與 full member read：176 members，PASS
- 正式交付重驗：22/22 PASS
- Public ZIP 正式公開結論：**PASS**

## 【限制與保全】

- 工作根目錄的 `.git` 是空目錄，無法取得根目錄 `git status/diff`；實際錯誤輸出已保存於本輪備份，未宣稱通過。來源 parser repo 的 `git_commit_sha` 與 dirty 狀態已寫入 manifest。
- 機密 Gate 的通過含義限定為：依目前維護的私人機密詞清單及本輪掃描範圍未發現已知命中；不構成對未知機密資訊的絕對保證。
- 私人 denylist 未加入 Git、未進入 staging payload、未進入任何 Public ZIP、manifest 或公開報告。

# Public Release Verification Report

驗證時間（UTC）：2026-07-23T03:28:22.824820+00:00
測試環境：Windows；Python 3.11.9（完整回歸）、Python 3.14.6（建置與 Gate）
支援版本：Python >=3.10

依目前維護的私人機密詞清單及本輪掃描範圍，Public ZIP 經全包檔名、路徑及可解析文字內容掃描，未發現已知命中。此結論不構成對未知機密資訊的絕對保證。

完整 stdout、stderr、指令、exit code 與時間保存在未隨公開包發布的 `_verification` 目錄；私人詞彙內容未寫入本報告。

| Gate | Exit code | 秒 | 結果 |
|---|---:|---:|---|
| compileall | 0 | 0.971 | PASS |
| quote_cleaner_pytest | 0 | 4.249 | PASS |
| boq_cleaner_pytest | 0 | 5.555 | PASS |
| boq_sample_regression | 0 | 1.006 | PASS |
| parser_regression | 0 | 0.743 | PASS |
| parser_edge_cases | 0 | 0.946 | PASS |
| ui_helpers_pytest | 0 | 1.349 | PASS |
| integration_source | 0 | 103.863 | PASS |
| version_gate_positive | 0 | 0.555 | PASS |
| version_gate_negative | 3 | 0.328 | PASS |
| confidentiality_gate_positive | 0 | 0.52 | PASS |
| confidentiality_unit_tests | 0 | 0.448 | PASS |
| negative_filename | 2 | 0.468 | PASS |
| negative_yaml | 2 | 0.495 | PASS |
| negative_markdown | 2 | 0.261 | PASS |
| negative_zip_content | 2 | 0.287 | PASS |
| zip_crc_and_full_member_read | 0 | 0.385 | PASS |
| outer_sha256_and_manifest | 0 | 0.746 | PASS |
| public_inner_sha256 | 0 | 1.615 | PASS |
| setup_environment_bat | 0 | 44.982 | PASS |
| integration_clean_extract | 0 | 113.318 | PASS |
| clean_extract_confidentiality_scan | 0 | 0.005 | PASS |

整體結果：PASS

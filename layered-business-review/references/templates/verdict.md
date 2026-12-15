# 編排裁決回傳契約（模型 1 → Pure Dispatcher）

第一行必須是 `VERDICT`，前面不加開場白。以下是供上層路由的結構化摘要，不是獨立驗收報告；實際驗收依 `layered-business-review` 及[最終報告模板](final-report.md)執行。主程序不讀 Evidence／Final Report 內文，只依路由與回傳路徑推進。

## 路由定義

| VERDICT | 適用情況 | 下一步 |
| --- | --- | --- |
| RECHECK_EVIDENCE | 可合法補足的必要證據缺口、反證、漏驗、矛盾或格式問題 | 派獨立蒐證 → 再裁決 |
| FIX_REQUIRED | 已確認且已授權的問題，需最小修復；已完成不依賴修復的可行驗收，或修復是解鎖後續驗證的必要前提 | 交白名單修復 → 模型 1 建重驗 Brief → 獨立蒐證 → 再裁決 |
| PASS | SCOPE PASS，且本段所有必要驗收充分通過，無未處理的必要授權範圍內問題 | Final Report → UNIT 續作；PLAN 符合整案門檻才提交／歸檔 |
| BLOCKED | 可行驗收及授權修復已完成，剩餘確有客觀障礙、必要授權缺口或依賴缺失 | Final Report → 不提交，依遇鎖方針續推無相依段 |

四種路由互斥；SCOPE 是獨立裁決，不另建第五種路由。邊界先行結果若需後續業務蒐證，以 RECHECK_EVIDENCE 交接剩餘職責；可安全移除且已授權的本次 EXTRA／越權以 FIX_REQUIRED 交修。SCOPE 非 PASS 不得回終端 PASS；必要性疑義無法安全解決時保留在 BLOCKED，繼續其他可行項。個別 AC/R 的 BLOCKED 或 FAIL 不直接等於終端 BLOCKED；仍可驗或可修則繼續。已有充分且有效的 PASS／FAIL 不重跑；必要補驗／修復不限輪次，未充分的舊判定不能用來禁止重驗。

## 共通回傳（所有路由）

```text
VERDICT: PASS | RECHECK_EVIDENCE | FIX_REQUIRED | BLOCKED
REVIEW_ID: <id>
REVIEW_SCOPE: UNIT | PLAN
PLAN_ID: <原始 Plan ID／路徑>
IMPLEMENTATION: COMPLETE | PARTIAL | BLOCKED
REVIEWED_VERSION: <HEAD／工作樹比對終點>
READINESS: READY | READY WITH MINOR ISSUES | NOT READY | UNVERIFIED
SCOPE: PASS | FAIL | UNVERIFIED
SCOPE_COUNTS: <REQUIRED/PRESERVE/NECESSARY/EXTRA/UNVERIFIED、確認越權數、掃描完整性；非缺陷統計>
COVERAGE: <AC/R 主項及必要子項各自 P/F/B；尚未完整時明示暫計>
NEXT_BRIEF_PATH: <RECHECK_EVIDENCE 必填；其餘無>
FINAL_REPORT_PATH: <PASS/BLOCKED 終端必填；其餘無>
SUMMARY: <精簡結論，含實際受阻與未決；不得宣告未驗證結果通過>
```

`READINESS` 與 `COVERAGE` 在非終端路由是當前暫定資訊，不可當最終裁決。若工具或落檔權限使 Final Report 無法產出，明示 `FINAL_REPORT_PATH: UNAVAILABLE` 並回傳 BLOCKED 及客觀原因，不虛構檔案。

### `RECHECK_EVIDENCE` 附加欄位

```text
AC_R_BASIS: <同補驗 Brief：本次必要 ID → 判定缺口 → 合法可行方式 → 取證終點；新增項附 AC 來源或邏輯直接影響鏈。純 SCOPE／工程／格式列缺口及補法；無可行方式者列受阻，不派工>
ASSIGNMENTS: <職責、模型、Evidence 目標路徑及必要順序>
EVIDENCE_PATHS: <原 Brief 與相關有效／相反 Evidence 路徑>
REMAINING_IDS: <待補驗／待修復／跨 Unit 延後的 ID>
```

主程序將 `NEXT_BRIEF_PATH` 與各路徑原封不動交代理。原充分有效證據沿用。

### `FIX_REQUIRED` 附加欄位

```text
FIX_ORDER:
- Finding／AC/R ID: <穩定 ID>
  需求／既有契約依據: <原始來源>
  觸發／預期／實際: <確認的可達斷點>
  根因／位置: <file:line>
  最小正確修法: <只修已授權偏離；本次多餘實作優先安全移除，不加例外維持它>
  必須保留的行為: <權限、成功／失敗、資料、狀態及副作用>
  必要重驗: <受影響 ID、consumer、證據與預期終點>
ALLOWED_FILES_WHITELIST:
- <實際路徑及修改目的>
EVIDENCE_PATHS: <依據及相關報告路徑>
REMAINING_IDS: <其他未完成／受阻／待補驗 ID>
```

保留舊 `FIX_ORDER`／`ALLOWED_FILES_WHITELIST` 名稱。可用定位與既有文件索引精簡，但不以 20 行等篇幅上限截斷必要修復項、依據或白名單。待裁決、計畫授權疑義、需求矛盾、條件性風險與範圍外問題不得自動轉為新業務規則；確有已授權的獨立偏離才可列修復。模型 2 不自行擴白名單；必要直接工程連動由模型 1 核實並更新，不需重問已授權操作。

### `PASS`／`BLOCKED` 終端附加欄位

```text
DEPENDENCY_IMPACT: <已滿足／受阻的具體後續依賴及條件；無則明示>
COMMIT_ELIGIBILITY: ELIGIBLE | NOT_ELIGIBLE <整案資格；如受阻列必要 ID 與未滿足的要求、SCOPE 或工程缺口。觀察與排除不作阻擋理由；UNIT 一律 NOT_ELIGIBLE>
COMMIT_SCOPE: <僅 PLAN PASS 且 ELIGIBLE 時列完整已驗收的計畫累積變更及排除；其他填無>
ARCHIVE_ELIGIBILITY: <工程全部完成與專案治理的核實結果，非自動 READY>
UNRESOLVED: <已確認未修問題、客觀阻礙、待授權與未驗項／續作條件；無則明示>
```

終端必須依[最終報告模板](final-report.md)產出唯一 Final Report，PASS 亦同。包含完整 AC/R 矩陣、各獨立受影響行為、Findings／邊界逐項裁決、有效證據與撤回依據、工程／資料狀態、未驗與範圍外異常，以及已授權／待授權修復區別。整合實作者新增／收緊及其他業務行為變更清單；不另建重複執行或稽核報告。既有完整證據不可在整合時靜默消失。

UNIT `PASS` 不代表其他 Unit 已完成，不得提交。只有 PLAN `PASS`、SCOPE PASS、全部 Unit 實作完成、全部適用必要業務／靜態／實機／工程／回歸驗收充分通過、有效整案 Final Report 對應當前累積 Diff，才可回 `ELIGIBLE`；實際提交仍須授權且能安全分離差異。`BLOCKED` 保留 FAIL 與缺證，一律 NOT_ELIGIBLE，不作部分或 checkpoint commit；歸檔仍依專案治理，不能當作驗收通過。上層負責實際 commit／歸檔，模型 1 只回傳裁決與建議。

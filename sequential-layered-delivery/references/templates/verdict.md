# 階段 3 裁決回傳格式（模型 1 回傳給主程序用，不落檔）

> 主程序僅依第一行 `VERDICT` 狀態碼進行路由，嚴禁在第一行前加任何開場白。

```text
VERDICT: PASS | RECHECK_EVIDENCE | FIX_REQUIRED | BLOCKED
NEXT_BRIEF_PATH: <僅 RECHECK_EVIDENCE 時填寫新 recheck-brief.md 路徑，其餘填無>
SUMMARY: <1~2 行精簡說明，供總結表使用>
```

> 僅當 `VERDICT: FIX_REQUIRED` 時附加以下區塊（限 20 行以內，主程序將原封不動轉交模型 2 執行）：

```text
FIX_ORDER:
- 項目：<AC/R 編號或未授權限制項>
  - 可重現斷點／多加行為：
  - 實際問題層與根因（file:line）：
  - 最小正確修法：
  - 受影響行為（供回歸確認）：
ALLOWED_FILES_WHITELIST:
- <允許修改的檔案路徑清單>

```
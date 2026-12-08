# 分層審查交接檔格式

## `yyyyMMddHHmmss-<slug>-brief.md`（上層產出）

- **建立時間**：`yyyy-MM-dd HH:mm:ss`
- **目標環境／版本／角色**：
- **審查來源**：（計畫檔路徑／Commit SHA／需求摘要）
- **明確不包含項目**：
- **必驗 AC/R 清單**：
  1. `[AC-1]` 正常入口與操作步驟 → 預期結果 → 要求證據（UI / Network / Log）
  2. `[R-1]` 回歸步驟 → 預期結果 → 要求證據
- **重點懷疑區（必做程式碼細節追蹤）**：
  - `[SUS-1]` 懷疑點說明 → 指定追查入口與預期確認的契約／權限／狀態

---

## `yyyyMMddHHmmss-<slug>-evidence.md`（下層產出）

- **建立時間**：`yyyy-MM-dd HH:mm:ss`
- **對應 Brief 檔案**：`<報告目錄>/yyyyMMddHHmmss-<slug>-brief.md`
- **實測環境與帳號狀態**：（確認沿用既有合法會話，未切換雙帳號）
- **AC/R 實測結果**：
  - `[AC-1]` 狀態：`PASS` / `FAIL` / `BLOCKED`
    - 實際執行步驟與觀測結果：
    - Console / Network 原始證據（含 status code / payload 摘要）：
    - 截圖或腳本輸出路徑（若有）：
- **異常與重點懷疑區細節追蹤**：
  - `[SUS-1 / AC-x]`
    - 實際呼叫鏈與精確位置（`file:line`）：
    - 實際資料／權限／狀態值：
    - 斷點發生位置（純事實描述，不寫修法）：
- **未覆蓋或受阻項**：
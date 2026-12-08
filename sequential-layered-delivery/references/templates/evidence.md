# 驗收與蒐證模板（`yyyyMMddHHmmss-<slug>-evidence.md`，嚴格唯讀）

- **建立時間**：`yyyy-MM-dd HH:mm:ss`
- **對應 Brief 檔案**：`<報告目錄>/yyyyMMddHHmmss-<slug>-(brief|recheck-brief).md`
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
- **計畫 vs. Diff 未授權限制與範圍外改動清單**：
  - （逐項列出計畫未要求、但程式碼多加的限制、防呆、狀態鎖或範圍外改動，須附 `file:line`；確無項目必須明寫：`無（已比對原始計畫與 Diff）`）
- **未覆蓋或受阻項**：
- **落檔前格式自檢**：`已逐欄核對所有必填區塊齊備`
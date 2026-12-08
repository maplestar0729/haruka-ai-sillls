# 補查／回歸重驗 Brief 模板（`yyyyMMddHHmmss-<slug>-recheck-brief.md`）

- **建立時間**：`yyyy-MM-dd HH:mm:ss`
- **補查模式**：`純補證據／格式（免重跑已 PASS UI 實測）` ｜ `修碼後回歸重驗`
- **前次對應檔案**：
  - 前次 Brief：`<報告目錄>/yyyyMMddHHmmss-<slug>-brief.md`
  - 前次 Evidence：`<報告目錄>/yyyyMMddHHmmss-<slug>-evidence.md`
- **原始計畫檔路徑**：
- **本次 Diff 基準**：（純補證據沿用前次基準；修碼後填本次修補之 SHA／工作區 Diff）
- **本次必查／重驗項目（僅列缺漏、受影響 AC/R 與回歸項）**：
  1. `[AC-x / R-x / 缺漏項]` 具體要求補充或重驗的步驟與證據
- **本次須覆核之修補或越權限制項**：
  - `[FIX-1]` 對應原斷點或越權項 → 預期已修正／已移除之行為
---
name: sequential-layered-delivery
description: 將多份計畫或單份多 Unit 計畫，以「便宜主程序純做流程路由 → 子代理模型 1 高標準審查裁決 → 子代理模型 2 執行實作與高耗 Token 驗收／修補／提交」的三層分工無人值守方式交付。
---

# 多計畫／分段循序分層交付（三層模型分工版）

先讀[共用工作原則](../_shared/context.md)。
**主程序不需讀取任何審查模板或詳細審查規格**，僅負責於派工時將對應路徑轉交子代理：
- 共用審查規格：`../_shared/review-spec.md`
- 階段 1 模板：`../layered-business-review/references/templates/brief.md`
- 補查／回歸模板：`../layered-business-review/references/templates/recheck-brief.md`
- 階段 2 模板：`../layered-business-review/references/templates/evidence.md`
- 階段 3 裁決格式：`../layered-business-review/references/templates/verdict.md`

## 最高優先級與防中斷紅線（Hard Rules）

1. **兩階段嚴格隔離**：本技能只有 **Phase 1（啟動前唯一確認）** 與 **Phase 2（無人值守迴圈）**。進入 Phase 2 後，**嚴禁中途停下來詢問授權、徵求「繼續」或輸出階段性總結來結束對話**。
2. **一次授權、全程有效**：只要使用者在首則訊息已給足權限與模型指定，或在 Phase 1 回覆確認，即視為對整串計畫的**子代理委派、分層審查、範圍內修補與逐段本機 `/commit`** 全部生效，後續每段直接執行，不再重問。
3. **子代理回傳後必須立刻推進**：每次子代理回傳後，編排者**不得結束當前回合**，必須在同一次推理中直接依回傳狀態觸發下一步，直到整串佇列清空。
4. **主程序極簡路由紅線（Pure Dispatcher）**：主程序僅使用便宜模型負責流程控制、傳遞檔案路徑與判讀子代理回傳的結構化狀態碼（`VERDICT`）。**禁止在主 Session 讀入完整 `git diff`、程式碼全文、`evidence.md` 內文或長篇 Log**，亦**禁止由主程序自行做高標準審查裁決或撰寫修補方案**。
5. **遇鎖預設無損降級**：Phase 2 中途若遇未預見的外部硬鎖或超授權破壞性操作，除非使用者明示「原地停等」，否則標記該項 `BLOCKED`、完成可安全執行的部分後，**直接繼續下一段無相依計畫**。不得繞過安全邊界、2FA 或偽造同意。

---

## Phase 1：啟動前唯一一次盤點與確認

收到任務後，先執行**唯讀盤點**（計畫清單與順序、目標 Git repo、既有變更、是否觸發 DB 同步或沙箱提權等工具硬鎖）：

- **若使用者首則訊息已涵蓋所有必要授權、遇鎖方針與「兩組子代理模型指定」**：不發確認訊息，直接進入 **Phase 2**。
- **若有缺漏（包含未指定模型）**：**集中一次**輸出以下清單請使用者確認，確認後即刻鎖定並進入 Phase 2：
  1. **執行佇列**：列出所有待執行的計畫檔／Work Units 順序。
  2. **子代理模型指定（未指定必問）**：
     - **子代理模型 1（審查／裁決模型）**：負責高標準確認（產出 `brief.md`、稽核 `evidence.md` 挑毛病與未授權限制、下達 `VERDICT`、開立修補白名單與 `recheck-brief.md`）。
     - **子代理模型 2（實作／驗收執行模型）**：負責高耗 Token 執行（`execute-plan` 實作、獨立子代理 UI 實測與完整 Diff 蒐證、依白名單修補、驗後 `commit`）。
  3. **需一次核准的權限**：子代理委派、逐段本機提交、開發環境／服務啟停、DB 或其他必要操作（含預檢到的工具硬鎖）。
  4. **遇鎖方針**：預設「無損降級（標記 `BLOCKED` 後續推）」，或由使用者改為「原地停等」。

---

## Phase 2：無人值守自動迴圈（Loop）

依序對佇列中的每一段（`Plan / Unit i`）執行以下 4 步，**全數跑完前禁止停止**：

### Step 1：呼叫實作子代理（使用「子代理模型 2」）
- 委派子代理載入 `execute-plan`。
- 交接清單：使用者原話、本段 Work Units、repo 與 baseline SHA、已核准權限、遇鎖方針、既有會話／排除項（預設沿用單一會話、不做不必要 A/B 雙帳號實測，owner/UID 隔離採靜態查核）。
- **編排覆寫指令（必傳）**：「本次由編排者呼叫，**不產生獨立執行報告檔、不 commit**；若屬單份多 Unit 計畫的非最後一段，**不歸檔計畫檔**，統一交由編排者於收尾處理。」
- **回傳瘦身指令（必傳）**：「回傳給編排者的內容**限 15 行以內**：僅列變更檔案清單（`git diff --stat` 摘要）、建置／測試通過狀態、適用 G1/G2 結論與未解缺口；**禁止貼出程式碼片段、完整 Diff 或長篇終端機 Log**。」

### Step 2：分層審查與遞迴修復迴圈（載入 `layered-business-review`）
**不設輪次上限，持續修補並重驗直到範圍內問題全數通過為止**。所有交接檔均須**取得本機時間**命名，嚴格依指定模板撰寫，一律不覆寫既有檔案：

1. **階段 1（委派「子代理模型 1」— 產出 Brief）**：
   - 主程序將**「原始計畫路徑 + Step 1 精簡摘要 + `git diff --stat` + Baseline SHA」**交給模型 1，並指示讀取 `../_shared/review-spec.md` 與 `../layered-business-review/references/templates/brief.md`。
   - 模型 1 鎖定本段必驗 AC/R 與重點懷疑區，取得本機時間後依模板寫入 `<報告目錄>/yyyyMMddHHmmss-<kebab-case-slug>-brief.md`。
   - **回傳瘦身指令（必傳）**：「寫入後**僅回傳 3 行以內**：`brief.md` 完整路徑與本次鎖定的 AC/R 總數。」

2. **階段 2（委派「子代理模型 2」全新實例 — 執行驗收與蒐證）**：
   - 委派**未參與 Step 1 的新子代理**，強制要求先讀 `../_shared/review-spec.md` 與 `../layered-business-review/references/templates/evidence.md`，並依指定的 `brief.md`（或 `recheck-brief.md`）鎖定範圍，執行真實 UI 實測、`file:line` 蒐證，以及**對照原始計畫與完整 Diff 專抓未授權限制**。
   - **格式硬性指令與落檔前自檢（必傳）**：「嚴格依照 `templates/evidence.md` 逐欄填寫；必須對照原始計畫與 Diff 標出所有計畫沒要求、但程式碼多加的限制、防呆、狀態鎖或範圍外改動（禁止以『這樣比較安全』合理化略過，確無項目須明寫『無（已比對原始計畫與 Diff）』）；禁止自創格式、禁止省略欄位、嚴格唯讀不提修法、不改 code。**落檔後、回傳編排者前，必須自行逐欄核對所有必填標題與表格皆已齊備；若有缺漏，直接於本次子代理內補齊再回傳。**」
   - 取得本機時間後寫入 `<報告目錄>/yyyyMMddHHmmss-<kebab-case-slug>-evidence.md`（沿用對應 brief 的 slug）。
   - **回傳瘦身指令（必傳）**：「寫入 `evidence.md` 後，**僅回傳 5 行以內摘要**：`evidence.md` 完整路徑、AC/R 的 `PASS / FAIL / BLOCKED` 計數、未授權限制筆數、以及落檔前格式自檢結果；**禁止把 `evidence.md` 全文或原始 Log 貼回對話**。」

3. **階段 3（委派「子代理模型 1」— 高標準稽核與裁決）**：
   - 主程序將本輪的 **`brief.md`（或 `recheck-brief.md`）路徑、本輪 `evidence.md` 路徑與原始計畫路徑**交給模型 1，並指示讀取 `../_shared/review-spec.md` 與 `../layered-business-review/references/templates/verdict.md`（若需建立補查檔，再讀 `../layered-business-review/references/templates/recheck-brief.md`）。
   - 強制要求模型 1 嚴格依 `templates/verdict.md` 輸出，主程序僅依第一行 `VERDICT` 狀態碼分流：
   - **`VERDICT: RECHECK_EVIDENCE`（純證據不足／漏項／格式不符，無需改碼）**：
     - 模型 1 依 `templates/recheck-brief.md` 取得本機時間另建 `<報告目錄>/yyyyMMddHHmmss-<kebab-case-slug>-recheck-brief.md`（補查模式標為「純補證據／格式（免重跑已 PASS UI 實測）」），回傳狀態碼與 `NEXT_BRIEF_PATH`。
     - 主程序立刻派**子代理模型 2** 回到「階段 2」讀取上一份 `evidence.md` 與對應檔案補齊缺漏。
   - **`VERDICT: PASS`（全部通過，且無須移除之越權限制）**：
     - 主程序跳出本迴圈，直接進入 **Step 3**（不另生總結報告檔）。
   - **`VERDICT: FIX_REQUIRED`（存在範圍內問題或須移除之越權限制）**：
     - 主程序將模型 1 回傳的 `FIX_ORDER` 與 `ALLOWED_FILES_WHITELIST` 原封不動交給**子代理模型 2** 執行最小修補與必要工程檢查（**不新增未授權限制、不 commit、不生報告檔，回傳限 15 行以內**）。
     - 模型 2 修補完成後，主程序將修補摘要交給**子代理模型 1**，指示其讀取 `templates/recheck-brief.md`，取得本機時間另建新的 `recheck-brief.md`（補查模式標為「修碼後回歸重驗」，僅針對受影響 AC/R、回歸項與本次修補 Diff 覆核）並回傳路徑（限 3 行以內）。
     - 主程序立刻派**子代理模型 2（新實例）** 回到「階段 2」重驗，**重複此循環直到 `VERDICT: PASS`**。
   - **`VERDICT: BLOCKED`（遇外部硬鎖或超授權阻斷）**：
     - 主程序依遇鎖方針標記 `BLOCKED` 並跳出迴圈（不得繞過安全邊界或擅自擴權）。

### Step 3：驗後提交（委派「子代理模型 2」，若已授權）
- 確認已取得 `VERDICT: PASS`（或依方針標記 `BLOCKED`）後，**委派「子代理模型 2」載入 `commit` 技能**，核對 `staged diff` 並執行提交（不建空 commit）。
- **排除交接檔（硬性規則，必傳子代理）**：本次審查產生的所有交接檔案（`*-brief.md`、`*-evidence.md`、`*-recheck-brief.md`）**嚴禁 stage 或進入 commit**，僅提交產品程式碼與對應計畫／必要文件。
- **回傳瘦身指令（必傳）**：提交子代理**僅回傳 `Commit SHA` 與一行 commit message**（禁止貼出 `git diff --staged` 全文）。
- 主程序拿到本段 SHA 後，以 `git status --short` 確認無誤，**立刻回到 Step 1 執行下一段**（不同段落不並行實作）。

### Step 4：歸檔（僅於對應計畫全數完成時）
- **多份獨立計畫**：該份實裝完成即歸檔至 `plans/已執行/`。
- **單份多 Unit 計畫**：最後一個 Unit 實裝完成才歸檔計畫檔。

---

## 收尾交付（僅在佇列清空或遇全面阻礙時執行）

所有段落跑完後，於對話一次輸出總結表格（子技能被編排時不另生報告檔）：

| 段落 / 計畫 | 實作狀態 | 分層 Review 輪次 / 結果 | Commit SHA | 降級 / BLOCKED 項目 |
| --- | --- | --- | --- | --- |
| ... | ... | ... | ... | ... |
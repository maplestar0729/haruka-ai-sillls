---
name: layered-business-review
description: 將業務驗收與問題調查拆為「前置子代理盤點 Diff → 主程序出審查指令 → 獨立子代理做真實 UI 實測與全量 Diff 蒐證 → 主程序嚴格驗整與裁決」的分層唯讀流程。支援單獨執行或由編排技能呼叫，不直接修改產品程式碼或 Git。
---

# 分層業務驗收與細節調查

先讀[共用工作原則](../_shared/context.md)、[驗收方法](../_shared/business-acceptance.md)、[共用審查規格](../_shared/review-spec.md)及[交接檔格式](references/handoff-templates.md)。

## 路徑與命名規則（跨專案共用）

- **落檔目錄**：依目標專案 `AGENTS.md` 指定的報告／審查目錄（例如 `docs/review/`）或使用者指定路徑；不自建 `.agent/` 等隱藏目錄，也不改動產品 Git 邊界。
- **檔名格式**：取得本機時間，一律不覆寫既有檔案：
  - 審查指令：`yyyyMMddHHmmss-<kebab-case-slug>-brief.md`
  - 細節證據：`yyyyMMddHHmmss-<kebab-case-slug>-evidence.md`
  - 補查指令：`yyyyMMddHHmmss-<kebab-case-slug>-recheck-brief.md`

## 硬性紅線（Hard Rules）

1. **嚴格唯讀**：本技能所有階段（含所有子代理）皆嚴格唯讀，**禁止修改產品程式碼、資料庫、設定或 Git**。確認需修復時，由主程序定案最小修法與允許修改白名單後，另交 `business-flow-review-fix`（或上層編排技能的修復迴圈）執行。
2. **主 Context 防膨脹紅線（Thin Controller）**：主程序僅負責驗整、裁決與產出 Brief／Recheck Brief，**禁止在主 Session 讀入完整 `git diff`、程式碼全文或長篇 Console／Network Log**；高耗 Token 的 Diff 盤點、UI 實測與全量比對一律委派子代理，子代理僅回傳精簡摘要與交接檔路徑。
3. **不設補查輪次上限＋格式嚴格補查**：階段 3 發現證據不足、漏項或未依 `handoff-templates.md` 填寫時，**一律發 `recheck-brief.md` 打回階段 2 補查，不設輪次上限**，直到證據與格式完全符合規格為止。
4. **禁止口頭 PASS**：階段 2 每項回報都必須附**當前有效的實際證據**（UI 實測結果、Console／Network 原始輸出或精確 `file:line`）；未經真實 UI 驗證不得標記 UI 項通過，遇阻斷原樣標記 `BLOCKED`。
5. **單一會話原則**：預設沿用既有合法會話，不做不必要的 A/B 雙帳號實測；owner／UID 隔離以靜態程式碼查核並標明證據層級，不冒稱已實測。
6. **獨立抓「未授權限制」**：階段 2 獨立子代理未參與寫碼、沒有「我覺得這樣比較安全」的作者包袱，必須依[共用審查規格](../_shared/review-spec.md)對照原始計畫與完整 Diff，逐項標出所有計畫沒要求、但程式碼多加的限制、防呆、狀態鎖或範圍外改動；**嚴禁替程式碼合理化或私自略過**。

---

## 階段 0：前置 Diff 盤點子代理（僅單獨使用本技能時執行）

- **跳過條件**：若本技能由上層編排技能（如 `sequential-layered-delivery`）呼叫，且已提供精簡實作摘要、`git diff --stat` 與 Baseline SHA，**直接跳過本階段進入階段 1**。
- **執行方式**：單獨使用本技能且尚未有精簡 Diff 摘要時，主程序先委派一名**唯讀前置子代理**讀取目標 repo 的 `git status`、`git diff --stat` 與完整 `git diff`（依使用者指定 commit、分支或工作區變更）。
- **前置子代理回傳瘦身指令（必傳）**：「嚴格唯讀、不寫檔、不提修法。回傳給主程序的內容**限 20 行以內**，僅包含：
  1. **Diff 基準**：Baseline SHA 或比對範圍（`base..HEAD` / 工作區）。
  2. **變更檔案概覽**：`git diff --stat` 精簡清單。
  3. **受影響範圍**：實際動到的模組、UI 入口、API／資料表或共用元件。
  4. **高風險懷疑點指標**：跨層契約欄位、權限／owner 檢查、狀態流轉，以及肉眼可見的新增條件判斷／防呆／disabled 鎖（僅列 `file:line` 與一句事實描述；**禁止貼出程式碼片段或完整 Diff**）。」

---

## 階段 1：主程序 — 產出審查指令（Brief，不讀完整 Diff）

主程序僅依據**「使用者需求／原始計畫 ＋ 階段 0 摘要（或編排者提供的實作摘要）＋ `git diff --stat` ＋ Diff 基準」**撰寫 Brief：

1. 確認目標環境、版本、合法角色、必驗 `AC/R`（Happy Path、納入的普通失敗與必要回歸）及明確不包含項目。
2. 標出**重點懷疑區**（例如跨層契約欄位、權限／owner 檢查、資料表對映、狀態同步或階段 0 標出的高風險點），指定階段 2 必查的程式區域或行為。
3. 鎖定**計畫 vs. Diff 未授權限制稽核範圍**：於 `brief.md` 明列原始計畫路徑／需求依據與 **Diff 基準**（Baseline SHA 或 `base..HEAD`），將逐行對照原始計畫與完整 Diff 的稽核工作全權交由階段 2 獨立子代理執行。
4. 明確列出每條待查項要求回傳的證據類型（UI 操作結果／Network payload／Console log／精確 `file:line` 追蹤）。
5. 取得本機時間，嚴格依 `handoff-templates.md` 寫入 `<報告目錄>/yyyyMMddHHmmss-<kebab-case-slug>-brief.md`（不覆寫）。
   - **自動委派模式（預設）**：直接將 `brief.md` 路徑委派進入階段 2。
   - **手動跨 Session 交接模式**（若使用者明示要自行切模型／新對話執行階段 2）：回報實際落檔路徑、必驗項數與重點懷疑區後停止。

---

## 階段 2：獨立子代理（或新 Session）— 執行實測與全量 Diff 蒐證（Evidence）

**必須由未參與實作的獨立新子代理（或全新 Session）執行**，強制先讀 `../_shared/review-spec.md` 與 `references/handoff-templates.md`，並僅依指定的 `*-brief.md`（或 `*-recheck-brief.md`）鎖定範圍，嚴格唯讀、不得提修法或改 code：

1. **真實 UI 實測**：從正常 UI 入口依序實測 brief 列出的每條 `AC/R`（保留使用者工作與既有測試資料）；有阻斷記錄無法到達的步驟，繼續其他獨立項。若為 `recheck-brief.md` 且補查模式標明**「純補證據／格式」**，則免重跑已 PASS 的 UI 實測，僅讀上一份 `evidence.md` 與對應檔案／Diff 補齊缺漏。
2. **底層細節追蹤**：針對每項失敗、異常或主程序指定的重點懷疑區，往底層追查到精確的 `file:line`、實際呼叫鏈、請求／回應 payload 與錯誤訊息。
3. **執行「計畫 vs. Diff 未授權限制稽核」**：依[共用審查規格](../_shared/review-spec.md)與 brief 指定的原始計畫和 Diff 基準，自行拉取完整 `git diff` 逐項比對，標出所有計畫沒要求、但程式碼多加的限制、防呆、狀態鎖或範圍外改動，填入 `evidence.md` 的獨立表格（確無項目須保留標題並明寫「無（已比對原始計畫與 Diff）」；禁止以「這樣比較安全」合理化略過）。
4. **落檔與落檔前自檢（Self-Check Gate）**：
   - 取得本機時間，嚴格依 `handoff-templates.md` 寫入 `<報告目錄>/yyyyMMddHHmmss-<kebab-case-slug>-evidence.md`（沿用 brief 的 slug，不覆寫，並於檔頭註明對應的 brief 路徑）。
   - **落檔後、回傳主程序前，必須自行逐欄核對所有必填標題與表格（含未授權限制清單）皆已齊備、無自創格式或省略欄位；若有缺漏，直接於本次子代理內補齊再回傳。**
5. **回傳瘦身指令（必傳）**：**僅回傳 5 行以內摘要**：`evidence.md` 完整路徑、AC/R 的 `PASS / FAIL / BLOCKED` 計數、未授權限制筆數、以及落檔前格式自檢結果；**禁止把 `evidence.md` 全文或原始 Log 貼回主對話**。

---

## 階段 3：主程序 — 證據驗整與裁決（Verdict）

主程序直接讀取本輪產出的 `*-evidence.md` 進行嚴格稽核（必要時僅針對爭議點抽核特定 `file:line` 片段，不讀整份 `git diff`）：

1. **先審證據品質與格式完整性（不設輪次上限）**：
   - 檢查有無漏項、跳步、用靜態閱讀冒充 UI 實測、遺漏重點懷疑區、未依 `handoff-templates.md` 填寫，或漏填／草率略過「未授權限制與範圍外改動清單」。
   - **若有任一缺漏或格式不符**：不覆寫原檔，取得本機時間另建 `<報告目錄>/yyyyMMddHHmmss-<kebab-case-slug>-recheck-brief.md`，將補查模式標為**「純補證據／格式（免重跑已 PASS UI 實測）」**，只列缺漏或格式不符項目，立刻回到「階段 2」補查，**重複直到證據與格式完全合格**。
2. **裁決未授權限制與功能問題**：
   - 逐筆審核 `evidence.md` 列出的「未授權限制與範圍外改動清單」，明確裁定為**既有契約（保留）**或**越權限制（必須移除／調整）**。
   - **全部通過（且無須移除之越權限制）**：在對話宣告驗收通過；除非當次有明確授權，否則不另生總結報告檔。
   - **存在問題或越權限制**：逐條整理為 `AC/R（或未授權限制項） → 可重現斷點／多加行為 → 實際問題層 → 根因／偏離點 → 最小正確修法 → 受影響行為`，明確寫出**允許修改的範圍白名單**，交由使用者另行執行 `business-flow-review-fix`（若由上層編排技能呼叫，則交回上層執行白名單修補並以「修碼後回歸重驗」模式重進階段 2）。
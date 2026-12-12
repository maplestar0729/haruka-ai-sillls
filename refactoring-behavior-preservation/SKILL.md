---
name: refactoring-behavior-preservation
description: 在重構、替換 Provider／Store／Service 或遷移跨模組行為時，建立並查核 G1 基準、G2 逐項遷移與 G3 獨立回歸。用於查舊資料、狀態、入口與副作用是否漏接。
---

# 重構行為保留

若本 Session 尚未讀過，先讀[共用工作原則](../_shared/context.md)。若專案 `AGENTS.md` 已明言無獨立規範檔，直接跳過搜尋；否則讀專案指定的適用重構規範。專案未另訂時依下列 Gate；不為純新功能虛構舊行為，也不因碰到共享模組就擴張到未受影響的功能。保留可觀察行為與契約，不要求保留舊架構；保留行為不能覆蓋使用者已明確否定或授權變更的規則。

一般新功能若直接影響既有業務行為，亦依共用業務行為變更邊界做必要的修改前後比對；非重構任務沿用既有計畫的行為邊界、AC 與 Diff，不強制建立完整 Ledger、Matrix 或新增獨立 Reviewer；已有獨立靜態審查時採 G3 的 base-first 原則，先形成自身基準再看 final 及作者結論。高風險既有流程依[共用驗收方法](../_shared/business-acceptance.md#實測)比對可安全取得的 base/final 實際結果，缺實測標證據層級。若實際涉及行為遷移／替換／重構，仍依以下 Gate，不因任務名稱為新功能而跳過。比對不擴張到無關行為。

## G1 — 修改前基準

- 固定可查核 base SHA／不可變來源、目前工作樹與授權變更。無可信舊版標 `BASELINE UNVERIFIED`，不能拿計畫、報告或另一專案冒充。
- 建立 Coverage Ledger：入口、搜尋查詢／範圍（含零命中）、consumer、動態觸發、檔案行號、未覆蓋項。雙向走查所有實際受影響條件、early return、fallback、錯誤、事件、背景工作、權限、狀態、持久化、排序、重讀和其他副作用。
- 建立 Behavior Preservation Matrix：BP ID、舊位置／觸發／結果、新預期承接位置、保留／遷移／替換／變更／刪除、需求依據、驗證方式。改／刪要回到授權，不以「新架構比較好」補依據。對跨界隱性依賴最多挑最關鍵的 1–3 個可反證假設，記失敗條件、後果與證據層級，不另造平行矩陣。

## G2 — 實作者遷移稽核

- 以 base→final 比對新增／修改／刪除／rename，逐項查新增、消失或替換的邏輯、條件、狀態、例外和副作用，從舊 consumer 反向確認新接線可達。不只看主要成案流程或函式存在。
- 把 BP ID 對到 final 位置和實際測得的證據。無去向標 `GAP／BLOCKED`，僅 source 或 build 標 `STATIC ONLY`；版面與資料層各自區分 `PASS／STATIC ONLY／FAIL／UNVERIFIED／BLOCKED`。不新增越過原授權的驗證或被排除的防護。

## G3 — 獨立回歸審查

- 只由未參與所審版本實作且獲授權的 Reviewer 執行。先給 base、final、明確授權變更和受影響邊界；**不先給實作者 Matrix 結論**。Reviewer 先讀 base 自建入口／consumer／副作用 Ledger，再看 final、diff 與接線；最後才比較兩份 Matrix，列新增漏項與分歧。
- 無獨立 Reviewer 時實作者仍自查，但只標 `SELF_REVIEW_ONLY / INDEPENDENT_REVIEW_UNAVAILABLE`；同一 Agent 看兩遍、修復後檢查自己的部分、不同模型讀同一 Matrix，都不算 G3。發現實際 GAP 回到 G2 修正，重查 final。
- 交付 base/final、受影響範圍、Coverage Ledger、逐項 Matrix、刪改依據、審查獨立性、證據層級與剩餘 GAP。G3 和 UI／runtime 分開回報；有必要缺口不能宣稱完整通過。單獨呼叫只稽核，不修改產品或執行未授權副作用。

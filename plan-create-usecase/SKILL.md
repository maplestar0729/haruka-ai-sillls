---
name: plan-create-usecase
description: 為指定 Backend feature 或 route/action 規劃 Use Case 的建立、遷移、替換或重構；釐清 Controller、業務與資料存取邊界。僅規劃不實作。
---

# Use Case 計畫

先讀[共用工作原則](../_shared/context.md)。沿用 `plan-web` 的[計畫格式](../plan-web/references/plan.md)與[後端邊界](../plan-web/references/backend.md)，不另跑一輪計畫。

1. 從使用者原話定位 feature／route/action，追現行 Controller、服務、caller、consumer、DI、module、權限、交易、副作用及回應。沒有現成 Backend 時，明示是新建或尚無目標，不憑其他專案推定。
2. 標記各層現行責任、預期承接與依據。把公開欄位、既有拒絕／失敗、狀態、重讀、跨平台 caller 對回原契約；適用時依 `refactoring-behavior-preservation` 建立 G1。對新拒絕條件找原始依據，不由現有 DTO 或 schema 自動推出使用資格。
3. 按實際依賴列 Work Units、接線與驗證，特別列明哪個舊入口改由何處接手，移除舊 service 前如何確認 consumer，何處保留既有操作與副作用。
4. 依 `plan-web` 的落檔規則寫到使用者／專案指定位置，回報實際路徑及未證事項；不修改產品程式、DB、設定或測試。

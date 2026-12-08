---
name: web-monolith-spec
description: 提供以 maple-architecture 範本框架為基準的 Vue 3 + NestJS + Firebase + MySQL/Prisma 模組化單體架構規格與接線標準。僅在使用者明確要求採用此架構建置新專案、撰寫架構規格，或將專案對齊此規範（含登入會話、Prisma Schema、PS1/deploy 腳本與邊界檢查）時使用。
---

# Web 模組化單體架構規格（maple-architecture 基準）

先讀 [共用工作原則](../_shared/context.md)。

## 指令優先級與硬性紅線（Hard Boundaries）

- **最高優先級**：使用者當次明確指令優先於本技能規範。
- **基準範本框架**：以 `G:\project\PoC\src\haruka-poc\projects\maple-architecture` 為實作結構與腳本參考基準，不參照個別業務專案。
- **套件標準為 pnpm**：新專案與生成命令一律採 `pnpm`（`pnpm-workspace.yaml`、`pnpm-lock.yaml`），不混用 `npm`。
- **前後端嚴格隔離**：禁止跨端共用 contracts、內部套件、原始碼 alias 或自動同步契約；兩端獨立維護 DTO／Schema／常數與 `check:boundaries`，僅依 HTTP API 對接。
- **成套對齊、不混搭**：Prisma 的 `prisma-client-js`、`packages/database/prisma.config.ts`、惰性單一 Client、pnpm 接線與 `@@map` 命名規範須成套對齊；既有專案未獲授權不自動遷移。
- **禁止未授權副作用**：未獲當次明確授權，不執行 `db:push`、部署腳本、Git 寫入或修改真實 `.env`。

## 附件導覽（按任務需求載入）

| 檔案 | 用途 |
| --- | --- |
| [架構設計](references/web-monolith.md) | 模組化單體定位、後端 6 套件拓撲、Vue 前端、Firebase／JWT 與會話狀態機、MySQL／Prisma、PS1／Linux 部署規則 |
| [Prisma 完整範本](assets/prisma-template.md) | `schema.prisma`、`@@map` 命名規範、`packages/database` 依賴、`prisma.config.ts`、惰性單一 Client 與初始化流程 |

## 執行模式（依使用者當次要求二擇一）

### 模式 A：架構對齊審核／規格撰寫（唯讀優先）
1. 僅讀取目標專案實際檔案與本技能對應附件進行比對，不修改產品程式、不執行 `db:push` 或 build。
2. 進行專案對齊審核時，必須**實際統計與查核**以下四項，不得跳過或口頭帶過：
   - **前後端與套件邊界**：manifests、aliases、imports 是否存在跨端共用，後端是否符合單向依賴與 Controller→單一具名 Use Case。
   - **登入與前端會話**：是否符合「Firebase 驗證 → 本地 User → 無狀態 JWT」及前端狀態分層、不依賴 Firebase `currentUser`、切分頁不清會話與表單。
   - **Prisma 完整接線與 `@@map`**：逐檔統計所有 `model` 數量與缺少小寫蛇形 `@@map("...")` 的清單，核對唯一 config 位置與 generator。
   - **啟動與建置鏈**：內外層 PS1、`pnpm run dev` → `scripts/dev.mjs` → `dist/app/main.js` 與 Linux `deploy*.sh` 接線。
3. 產出具體落差清單與安全修正步驟（涉及現有資料表改名或型別變更時，須明確警告不可直接 `db:push`）。

### 模式 B：獲授權之骨架實作／修正
1. 僅在使用者明確授權修改程式時進入本模式。
2. 依 `maple-architecture` 範本框架與附件逐項接線；所有 `.ps1` 採 UTF-8 with BOM；不以 `tsx watch` 取代 build watcher。
3. 交付前須依附件核對清單執行靜態檢查（含 `check:boundaries`）與必要驗證，未驗證項目如實標示。

## 完成定義（Definition of Done）

- **模式 A**：回覆包含實際查核的檔案路徑、精確統計數字（如 Prisma model 總數與缺 `@@map` 數）及具體差異，且未改動任何未授權檔案。
- **模式 B**：所有範本接線與核對項目皆有具體查核證據，無殘留佔位符與 `npm` 呼叫，且未觸發未授權 DB／部署動作。

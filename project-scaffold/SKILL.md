---
name: project-scaffold
description: 從指定的專案範本複製並建立新專案骨架，替換產品名稱、套件 scope、DB 名稱與部署設定。僅在使用者明確要求「用範本建立新專案」「套用專案範本」時觸發；一般開發或僅初始化 AGENTS.md 時不觸發。
---

# 專案範本建置（Template Scaffolding）

先讀 [共用工作原則](../_shared/context.md)。

## 指令優先級與硬性紅線（Hard Boundaries）

- **最高優先級**：使用者當次明確指令優先於本技能規範。
- **嚴禁修改來源範本**：範本目錄僅供唯讀複製，任何情況下不得修改、寫入或清理來源範本。
- **排除非範本檔案**：複製時一律排除 `.git/`、`node_modules/`、`dist/`、`.env`、`.env.local` 與任何暫存檔。
- **不自行發明架構**：完全以實體範本的目錄、PS1、watcher、Prisma config 與 pnpm 接線為準，不自行重寫或替換工具鏈。
- **禁止未授權副作用**：建置完成後不自動執行 `git init`、`pnpm install`、`db:push` 或部署腳本，除非使用者當次明確要求。

## 範本來源與替換清冊

- **範本位置**：預設 `G:\project\PoC\src\haruka-poc\projects\maple-architecture`（或依使用者指定之本機絕對路徑／Git repo）
- **預設範本**：`maple-architecture` 依既有產品與前端目錄推導舊識別，並非空白佔位符。先核對外層 `prj-rename.ps1` 和 README，記下來源識別與目標值：
  - `-Name` 必填，使用小寫 kebab-case，決定 `src/<Name>/`、套件 scope `@<Name>` 與產品 slug。
  - `-DisplayName`、`-ClientName`、`-DbName`、`-Pm2Name` 依需求傳入。省略時腳本分別由名稱推導顯示名、沿用前端目錄名、以底線化名稱加 `_db`、以名稱加 `-api`。
  - `-BasePort` 選填，指定時依序配置 API、前端 dev、preview 三個連續埠；未指定沿用原值。
- **其他使用佔位符的範本**：依實際範本及使用者要求建立對照，未指定且無既定值時先保留或詢問，不自行臆測。常見欄位如下：

| 佔位符 | 說明 | 範例 |
| --- | --- | --- |
| `<PRODUCT_NAME>` | 產品資料夾與顯示名稱 | `my-app` |
| `<PACKAGE_SCOPE>` | pnpm workspace scope | `@my-app` |
| `<CLIENT_NAME>` | 前端 client 資料夾名稱 | `client` |
| `<DB_NAME>` | `.env.example` 預設資料庫名 | `my_app_db` |
| `<PM2_NAME>` | 部署腳本內的 PM2 程序名 | `my-app-api` |

## 執行步驟

1. **檢查目標路徑**：確認使用者指定的目標目錄不存在或為空；若已有檔案，先回報並停止，不得直接覆蓋。
2. **複製範本**：將來源範本完整複製到目標路徑（排除 `.git/`、`node_modules/`、`dist/`、`.env*` 真實設定檔）。
3. **只在目標副本改名**：
   - `maple-architecture`：在副本外層根目錄執行 `.\prj-rename.ps1 -Name <slug>`，按清冊傳入選填參數。保留 `.env.example`。腳本查找 `docs/architecture/system.md`，另核對副本實際的 `document/architecture/system.md`、README 與 `AGENTS.md`，校正現行路徑與識別，不改歷史紀錄。
   - 其他範本：依其改名機制或實際佔位符，替換設定檔、程式碼、PS1、deploy shell、`.env.example` 與資料夾／檔名中的識別。
   - 確保所有 `.ps1` 檔案維持 **UTF-8 with BOM** 編碼。
4. **對齊專案規範**：
   - 依 `project-init` 原則更新目標根目錄的 `AGENTS.md`，寫明實際路徑與 `plans/未執行/`、`plans/已執行/` 分層。
   - 若本次一併建立 Prisma model，所有 `model` 必須明確加上小寫蛇形 `@@map("...")`。

## 完成定義（Definition of Done）

交付前必須執行以下靜態查核，並在對話中回報實際結果：

1. 對照清冊核實產品與前端目錄、套件 scope、`SERVICE_SLUG`／`APP_SLUG`、品牌、token／locale 儲存鍵、DB 名稱與 PM2 名稱。指定 `-BasePort` 時核對三個埠、Vite proxy 及 CORS 來源。使用佔位符的範本另查所有應替換項，確認殘留數為 **0**。
2. 確認目標目錄內沒有誤複製 `.git/`、`node_modules/`、`dist/` 或真實 `.env`。
3. 確認 `package.json`、`pnpm-workspace.yaml`、`prj-*.ps1`、`deploy*.sh` 內沒有殘留來源範本名稱或 `npm` 指令。
4. 列出已建立的根目錄路徑、實際參數對照及後續手動步驟。`maple-architecture` 首次建置依[建置順序](../web-monolith-spec/references/web-monolith.md#6-本地-powershell-與-linux-部署腳本)說明安裝、前端建置、離線生成 Prisma Client 與後端建置。

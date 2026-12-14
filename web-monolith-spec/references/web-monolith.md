# Web 模組化單體架構設計規範

本規範以可重用專案框架範本 `maple-architecture`（`G:\project\PoC\src\haruka-poc\projects\maple-architecture`）為基準，定義 Vue 3 SPA ＋ NestJS Modular Monolith ＋ Firebase Auth ＋ MySQL／Prisma ＋ pnpm 的通用 Web 專案架構。搭配 [Prisma 完整範本](../assets/prisma-template.md) 使用；新專案可依框架結構複製並以 `prj-rename.ps1` 替換產品識別，未使用的可選模組按需求保留或裁剪。

## 1. 工作區與架構定位

採用 **Modular Monolith（模組化單體）＋前後端實體分離**：

```text
外層工作區（AGENTS.md、document/、轉接 PS1、prj-rename.ps1）
  └─ src/<product>/
       ├─ sources/frontends/client/   Vue 3 SPA（獨立 pnpm、Vite）
       │    ├─ Firebase Web SDK ──▶ Firebase Authentication
       │    └─ HTTP Client (/api) ──▶ NestJS API
       └─ sources/backends/           NestJS API（pnpm workspace）
            ├─ packages/config → ai → database → shared → auth → app（＋業務 packages）
            └─ MySQL（透過 Prisma Client）
```

- **前後端嚴格隔離**：兩端各自獨立維護 `package.json`、`pnpm-lock.yaml`、DTO／型別／Schema／常數與 `scripts/check-boundaries.mjs`；禁止跨端共用 contracts、內部套件、原始碼 alias、symlink 或自動同步程式，僅透過 HTTP API 對接。
- **套件管理標準**：前後端全面使用 `pnpm`（鎖定 `packageManager` 與 `engines`），不混用 `npm`。
- **單一產品邊界**：後端各業務模組於單一 NestJS application 內組裝並共用同產品的 Prisma Schema 與 MySQL；需要背景工作時可從同程式庫提供獨立 Worker，不拆分為微服務或每模組獨立資料庫。

## 2. 後端架構與套件拓撲

基礎套件採單向依賴拓撲：`config → ai → database → shared → auth → app`；新增業務模組置於基礎層之上、`app` 之下，由 `app` 單點組裝。每次子套件 `build` 先清理自身 `dist/` 避免殘留舊檔。

| 套件／層級 | 責任與規格 |
| --- | --- |
| `config` | 載入並快取 typed `BackendEnv` 與服務識別常數（`SERVICE_SLUG`、`API_SERVICE_NAME`）；缺外部憑證時仍允許啟動以提供 `/health`，各邊界按需驗證憑證 |
| `ai`（可選） | 供應商中立結構化呼叫層（`AiModule`、`AI_STRUCTURED_CLIENT`、`createStandaloneAiClient`），僅依賴 `config`、零 Controller；接受 Zod Schema 轉為 provider JSON Schema，處理 timeout／`AbortSignal`／重試與輸出驗證，預設 `AI_PROVIDER="disabled"`，支援切換 `gemini`、`openai`、`opencode-go` |
| `database` | 集中管理 Prisma Schema、惰性單一 `PrismaClient`（`@prisma/adapter-mariadb`）與 `OnApplicationShutdown` 連線釋放 |
| `shared` | 可觀測性模組（`RequestContextMiddleware`／`AsyncLocalStorage` 追蹤 `X-Request-Id`、`X-Client-Surface`、`X-Client-Release`、`StructuredLoggerService`＋敏感欄位遮蔽、`HttpRequestLoggingInterceptor` 對 `/health` 靜音）與 `HealthModule`（`GET /health`） |
| `auth` | Firebase 身分核驗、本地帳號解析與同 Email 安全綁定、純資料存取 Repository、無狀態 Passport JWT 與具名 Use Case |
| `app` | Composition Root（零 Controller）；掛載 `RequestContextMiddleware`、`HttpRequestLoggingInterceptor`、原生 `ValidationPipe({ whitelist: true, transform: true, forbidUnknownValues: true })` 與 `enableCors`（允許並暴露 `X-Request-Id`）；**不自訂全域 `ExceptionFilter`**，保留 NestJS 預設 `{ statusCode, message, error }` 錯誤回應 |

**分層與依賴規則**（由 `pnpm run check:boundaries` AST 強制檢查）：
- **Controller**：每個 HTTP action **恰呼叫一個具名 `UseCase.execute`**，不直接呼叫 Repository 或統包 Service。
- **Use Case**：協調單次動作的權限、資料操作、交易與必要副作用；**禁止 Use Case chaining**，共用邏輯抽出窄能力／Policy。
- **Repository**：純資料存取層，不接收 Request／Response／JWT transport 物件。
- **套件邊界**：跨 package 僅走公開入口，禁止 deep import、跨套件相對路徑 import、反向依賴或 `file:`/`link:` 外部依賴。

## 3. Vue 前端與 HTTP 契約

- **技術棧與組織**：Vue 3、TypeScript、Vite、Pinia、Vue Router、Vue I18n（框架內建 `zh-TW`／`ja`／`en` 切換與持久化，依產品需求增減語系）。
  - `src/shared/app-identity.ts`：集中定義 `APP_SLUG`、`TOKEN_STORAGE_KEY`、`LOCALE_STORAGE_KEY`。
  - `src/features/<feature>/`：按功能組織 API、store 與互動邏輯；`src/views/` 放路由頁面；`src/shared/http/` 提供統一 HTTP Client；`src/shared/ui/` 放共用 UI 元件。
- **HTTP Client 規範**：
  - 自動附帶 `X-Request-Id`、`X-Client-Surface`、`X-Client-Release` 與 `Authorization: Bearer <token>`；支援 query 參數、timeout 與標準 NestJS 錯誤解析（`ApiError`）。
  - 透過 `advanceHttpSessionRevision()` 防護跨會話過期回應；收到 401 或帳號不可用錯誤時即時觸發會話失效。
- **路由與代理**：
  - 本地開發由 Vite `/api` proxy 去除 `/api` 前綴轉發至 API（框架預設 API `43210`、前端 dev `43211`、preview `43212`）；正式環境由 Nginx 提供靜態檔與 `/api/` 反向代理。
  - 登入後導回參數須驗證為站內安全相對路徑，防止 open-redirect。
- **API 慣例與邊界檢查**：
  - 資源局部更新採 `PATCH`；分頁列表採 `{ data, total, page, limit, hasMore }`。
  - `pnpm run check:boundaries` 檢查前端無內部／本地套件依賴、無 symlink、無跨出前端根目錄或引用後端的 import；`build` 前必先執行 `check:boundaries` 與 `typecheck`。

## 4. 身分驗證與前端會話標準

### 後端驗證鏈（外部身分 → 本地帳號 → 無狀態 JWT）

以下為 `maple-architecture` 的契約，列出後端路徑；前端透過 `/api` 代理呼叫，轉送時移除該前綴。其他產品沿用各自已確認的登入方式與註冊條件。

1. 前端透過 Firebase Web SDK 取得 `idToken`。範本採 Email／Password，支援驗信、重寄與忘記密碼。
2. `POST /v1/auth/login`：一般登入只送 `{ idToken }`。後端 `IdentityVerifier` 單次呼叫 Firebase Admin `verifyIdToken(idToken, true)` 並檢查 `email_verified`，不信任前端自報 UID／email；`IdentityUserResolver` 查詢本地 `users`（若已有同 email 且 `firebaseUid: null` 則自動安全綁定），尚無帳號時回傳 `{ requiresRegistration: true }`。
3. `POST /v1/auth/register`：`/welcome` 提供公開的 `/terms` 與 `/privacy-policy` 連結。註冊嚴格只收 `{ idToken, acceptTerms, acceptPrivacyPolicy }`，兩項同意均為布林 `true` 才核驗身分、建立或綁定本地帳號並簽發產品 JWT（`@nestjs/jwt`＋`@nestjs/passport`）。成功後保存 JWT 並以 `/me` 回讀；結果不明須重新登入確認。
4. `GET /v1/auth/me` 與業務 API：透過 `JwtAuthGuard`＋`@CurrentUser()` 驗證無狀態產品 JWT，並確認本地帳號存在、`status === "active"` 且 `!isDeleted`；不以 Firebase token 直接呼叫業務 API。
5. **本機開發自動登入（可選，預設關閉）**：`POST /v1/auth/local-development-login` 僅在後端同時符合 `NODE_ENV="development"`、loopback 連線且設定 `DEV_AUTO_LOGIN_EMAIL`，且前端符合 `DEV`、`localhost`/`127.0.0.1`、`VITE_DEV_AUTO_LOGIN=true` 且無既有 token、無待驗信或待註冊流程時嘗試一次，失敗靜默退回正常未登入流。

### 前端會話狀態機與安全邊界

- **明確狀態分層**：產品會話分 `checking`、`authenticated`、`unauthenticated`、`connectionError`。無產品 JWT 時，只有待驗信 `verification` 與待同意 `registration` 由 Firebase SDK 在同分頁續存身分，應用只存階段。F5 恢復後重新判定，不重寄、不保存勾選、不自動提交註冊。
- **後端為唯一真理**：已有產品 JWT 的啟動與 F5 重整只以 `GET /v1/auth/me` 核驗會話，不以 localStorage 有 token 或 Firebase `currentUser` 判定已登入。
- **錯誤分流**：401 或帳號停權清除本機 token 導回 `/login`；網路、逾時或 5xx **保留 token** 導向 `/session-error` 提供重試。
- **UI 與操作體驗**：未填 Firebase 設定時停用登入表單並顯示提示；已登入時由常駐 `AppHeader` 顯示使用者資訊與登出入口；登出清除本機 token、推進 session revision 並清理 Firebase Web 狀態；普通切換分頁或背景化**不得清空 session、卸載頁面或重置表單**。
- **憑證隔離**：前端僅放公開 `VITE_FIREBASE_*`；後端私鑰（`FIREBASE_*`、`JWT_SECRET`、`DATABASE_*`、AI Key）嚴禁進入 `VITE_*` 或前端建置成品。

## 5. MySQL、Prisma 與設定

詳細設定與維護流程見 [Prisma 完整範本](../assets/prisma-template.md)。

- **集中 Schema 與唯一 Config**：所有 `.prisma` 放於 `sources/backends/packages/database/prisma/`，採 `prisma-client-js`（生成於 `node_modules` 管理樹內，不使用自訂 `src/generated/` output）與 `@prisma/adapter-mariadb`。唯一設定檔位於 `sources/backends/packages/database/prisma.config.ts`，Prisma CLI 宣告於 `database` package，由 backend root 的 `prisma:validate`、`db:generate`、`db:push` 透過 `pnpm --filter` 執行。
- **惰性單一 Client**：`database` 集中匯出 `getPrismaClient()` 與 `disconnectPrismaClient()`，於應用程式關閉時斷線，避免缺 DB 設定時阻斷 `/health` 啟動；業務層統一經 Repository 使用，不各自實例化 Client。
- **`@@map` 命名規範（跨 Windows／Linux）**：每個 MySQL `model` 必須明確設定小寫蛇形 `@@map("...")`（由 `check:boundaries` 檢查），框架基礎 `User` 模型為 `@@map("users")`（`cuid()`、`firebaseUid`、`email`、`role`、`status`、`isDeleted`、`deletedAt`）。禁止以修改雲端 `lower_case_table_names` 遷就大小寫；既有表異動前須先確認資料保留方案，嚴禁直接 `db:push` 造成刪表。
- **設定與同步規則**：
  - 採 `db:generate` → 獨立 `db:push`（不用 Prisma Migrate）；`prisma:validate`／`db:generate` 離線執行不連 DB，`db:push` 須依當次授權。
  - 後端 `.env` 同時保留 `DATABASE_URL`（Prisma CLI 使用）與 `DATABASE_HOST`／`PORT`／`USER`／`PASSWORD`／`NAME` 拆分欄位（runtime adapter 使用，可 fallback 至 `DATABASE_URL`）；`.env.example` 只列實際讀取鍵值，真實 `.env`／`.env.local` 與生成物不進 Git。

## 6. 本地 PowerShell 與 Linux 部署腳本

### 本地 PowerShell（一律 UTF-8 with BOM）

- **外層工作區**：提供 4 支轉接腳本（`prj-all-dev.ps1`、`prj-dev.ps1`、`prj-build.ps1`、`prj-db-sync.ps1`，自動定位 `src/` 下唯一產品目錄）與新專案一鍵改名 `prj-rename.ps1`（替換目錄、套件 scope、DB 名、PM2 名與前端識別常數）。
- **產品層**：
  - `prj-dev.ps1`（`-f`/`-b`，預設兩端）：於各端目錄開啟獨立 PowerShell 視窗執行 `pnpm run dev`。
  - `prj-build.ps1`：`-i` 一律先為兩端執行 `pnpm install --frozen-lockfile --prod=false`，不生成 Prisma Client。`-f`／`-b` 只選擇建置目標，預設建置兩端。
  - `prj-db-sync.ps1`（不接受參數）：於 `sources/backends` 依序執行 `db:generate` 與 `db:push`。

首次建置從外層工作區依序執行（將 `my-app` 換成實際產品目錄名）。先建置前端，離線生成 Prisma Client 後才建置後端：

```powershell
.\prj-build.ps1 -i -f
pnpm --dir src/my-app/sources/backends run db:generate
.\prj-build.ps1 -b
```

### 後端建置與開發監看

- `pnpm run build`：先執行 `pnpm -r --sort run build` 依拓撲編譯所有套件，再以 `node scripts/consolidate-dist.js` 彙整為 `dist/app/main.js`。
- `pnpm run dev`：執行 `node scripts/dev.mjs`，首次啟動與任一 package `.ts` 變更時先完整 build，成功後重啟 `dist/app/main.js`；`.env` 變更僅重啟程序。不使用 `tsx watch` 或 source alias 跳過編譯。

### Linux 部署腳本（`deploy.sh`、`deploy-frontend.sh`、`deploy-backend.sh`）

**範本現況**：三支腳本均採 `#!/bin/bash`、`set -e`。總入口的 `-r` 並非只重啟後端。

| 腳本／參數 | 實際行為 |
| --- | --- |
| `deploy.sh` | 先 `git pull`，再將全部參數依序轉交前端、後端腳本；一般部署連同子腳本共 pull 三次。 |
| `deploy-frontend.sh` | 只辨識 `-i`（建置前執行 `pnpm install --frozen-lockfile --prod=false`）。即使收到 `-r` 仍 pull 並注入 Git short SHA 至 `VITE_APP_RELEASE` 建置。 |
| `deploy-backend.sh` 非 `-r` | pull，`-i` 時安裝依賴，檢查 PDF 字型並視需要安裝。僅 `--db` 時於 build 前執行 `db:generate`。build 成功後 `pm2 stop`，有 `--db` 才接著 `db:push`，最後注入 `APP_RELEASE` 並 `pm2 start ... --update-env`。 |
| `deploy-backend.sh -r` | 後端腳本略過 pull、安裝、生成、建置及 DB 同步，沿用目前 checkout 的 SHA，執行 `pm2 stop` 與 `pm2 start ... --update-env`。 |

**架構設計目標**：`set -euo pipefail`、`[-i] [--db]` 與 `-r` 互斥、總入口只執行一次 `git pull --ff-only`（以 `DEPLOY_SOURCE_READY=1` 避免子腳本重拉）、`-r` 時前端只用現有來源重建而後端只做 `pm2 restart --update-env`。這些目標與上表現況有差異，不據此推定範本已實作或擅改腳本。Git pull、安裝、DB 同步或部署均依當次授權；不可為了單獨生成 Client 而加上 `--db`。

## 7. 工程驗證與安全原則

- **標準檢查命令**：前後端各自維護 `check:boundaries`、`typecheck`、`lint`、`build`。
- **驗證邊界**：靜態檢查、建置成功或 `/health` 回應正常，皆不代表登入、資料庫持久化或業務流程已驗收；只執行當次任務授權的驗證項目。本機禁止新增、修改、維護或執行單元測試，也不得為此建立框架、依賴或接線；不自行建立未要求的 mock 測試基建。
- **日誌與錯誤安全**：操作日誌經 sanitizer 遮蔽敏感資訊並保留實際訊息，禁止輸出 token、私鑰、密碼或敏感業務正文；設定與系統錯誤不回顯秘密值。

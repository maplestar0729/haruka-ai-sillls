# Vue＋NestJS 模組化單體：目錄與生成範本

本檔以可重用範本框架 `maple-architecture`（`G:\project\PoC\src\haruka-poc\projects\maple-architecture`）為基準，整理目錄結構、腳本入口與最小環境設定。詳細架構規則見 [架構設計](../../web-monolith-spec/references/web-monolith.md) 與 [Prisma 完整範本](../../web-monolith-spec/assets/prisma-template.md)。

> 註：完整可執行腳本與設定檔請直接以 `maple-architecture` 範本框架為準；新專案建議直接複製框架並執行 `prj-rename.ps1`（或透過 `project-scaffold` 技能）完成替換。

## 1. 專案目錄結構

```text
<workspace>/                             # 外層工作區（非產品 Git root）
├─ AGENTS.md
├─ README.md
├─ prj-all-dev.ps1                       # 轉接外層 prj-dev.ps1
├─ prj-dev.ps1                           # 自動定位 src/<product>/ 並轉接
├─ prj-build.ps1
├─ prj-db-sync.ps1
├─ prj-rename.ps1                        # 新專案一鍵改名腳本
├─ document/
│  ├─ architecture/
│  ├─ plans/
│  │  ├─ 未執行/
│  │  └─ 已執行/
│  ├─ research/
│  └─ review/
└─ src/<product>/                        # 產品層（產品 Git root）
   ├─ README.md
   ├─ .gitignore
   ├─ prj-dev.ps1                        # -f / -b；預設兩端開獨立視窗
   ├─ prj-build.ps1                      # -f / -b 選建置端；-i 安裝兩端依賴
   ├─ prj-db-sync.ps1                    # 獨立 DB 同步（db:generate → db:push）
   ├─ deploy.sh                          # Linux 部署總入口；總腳本與子腳本各自 pull
   ├─ deploy-frontend.sh
   ├─ deploy-backend.sh
   └─ sources/
      ├─ backends/                       # NestJS Modular Monolith（pnpm workspace）
      │  ├─ package.json
      │  ├─ pnpm-workspace.yaml
      │  ├─ pnpm-lock.yaml
      │  ├─ tsconfig.base.json
      │  ├─ eslint.config.mjs
      │  ├─ .env.example
      │  ├─ scripts/
      │  │  ├─ check-boundaries.mjs      # AST 邊界、依賴方向、UseCase 與 @@map 檢查
      │  │  ├─ consolidate-dist.js       # 彙整輸出至 dist/app/main.js
      │  │  └─ dev.mjs                   # 監看 .ts 完整 build 後重啟；.env 僅重啟
      │  └─ packages/
      │     ├─ config/                   # typed BackendEnv、SERVICE_SLUG
      │     ├─ ai/                       # 可選；供應商中立結構化 AI 呼叫（無 Controller）
      │     ├─ database/                 # Prisma schema/*.prisma、prisma.config.ts、惰性單一 Client
      │     ├─ shared/                   # Observability、RequestContext、StructuredLogger、Health
      │     ├─ auth/                     # Firebase 核驗、User 解析、無狀態 JWT、Use Cases
      │     ├─ <feature>/                # 業務模組（Controller → 單一 UseCase → Repository）
      │     └─ app/                      # Composition Root（零 Controller）
      └─ frontends/
         └─ client/                      # Vue 3 SPA（獨立 pnpm、Vite）
            ├─ package.json
            ├─ pnpm-lock.yaml
            ├─ vite.config.ts            # /api proxy 去前綴轉向後端
            ├─ tsconfig.json
            ├─ eslint.config.mjs
            ├─ .env.example
            ├─ scripts/
            │  └─ check-boundaries.mjs   # 禁止引用後端或外部 workspace/file/link 依賴
            └─ src/
               ├─ main.ts
               ├─ App.vue
               ├─ router/
               ├─ i18n/                  # zh-TW / ja / en（依需求增減）
               ├─ shared/
               │  ├─ app-identity.ts     # APP_SLUG、TOKEN_STORAGE_KEY、LOCALE_STORAGE_KEY
               │  ├─ http/               # 統一 HTTP Client、session revision、ApiError
               │  └─ ui/                 # AppHeader、共用元件
               ├─ features/
               │  └─ auth/               # firebase.ts、api.ts、store.ts、local-development-login.ts
               └─ views/                 # LoginView、WelcomeView、SessionErrorView、AccountView
```

## 2. 標準指令入口

| 工作目錄 | 指令 | 用途 |
| --- | --- | --- |
| 外層工作區 | `.\prj-rename.ps1 -Name <slug> -DisplayName "<name>"` | 只在副本改名；其他選填參數及查核見 [project-scaffold](../../project-scaffold/SKILL.md) |
| 外層／產品層 | `.\prj-build.ps1 [-f] [-b] [-i]` | `-i` 安裝兩端依賴，不生成 Prisma Client；首次建置見[架構設計 §6](../../web-monolith-spec/references/web-monolith.md#6-本地-powershell-與-linux-部署腳本) |
| 外層／產品層 | `.\prj-dev.ps1 [-f] [-b]`／`.\prj-all-dev.ps1` | 分別開啟 PowerShell 視窗啟動前後端 |
| 外層／產品層 | `.\prj-db-sync.ps1` | 依序執行 `db:generate` 與 `db:push`（須另獲 DB 授權） |
| `sources/backends/` | `pnpm run check:boundaries`／`typecheck`／`lint`／`build` | 後端邊界、型別、Lint 與彙整建置 |
| `sources/frontends/client/` | `pnpm run check:boundaries`／`typecheck`／`lint`／`build` | 前端邊界、型別、Lint 與靜態成品建置 |

## 3. 最小環境設定範例

- **後端 `sources/backends/.env.example`**：
  - 基礎：`NODE_ENV`、`PORT`（預設 `43210`）、`FRONTEND_URL`（預設 `http://localhost:43211`）、`APP_RELEASE`
  - MySQL：`DATABASE_URL` 與 `DATABASE_HOST`／`DATABASE_PORT`／`DATABASE_USER`／`DATABASE_PASSWORD`／`DATABASE_NAME`
  - 認證：`FIREBASE_PROJECT_ID`、`FIREBASE_CLIENT_EMAIL`、`FIREBASE_PRIVATE_KEY`、`JWT_SECRET`、`JWT_EXPIRES_IN="7d"`、`DEV_AUTO_LOGIN_EMAIL=""`
  - 可選 AI：`AI_PROVIDER="disabled"` 與對應供應商欄位
- **前端 `sources/frontends/client/.env.example`**：
  - 公開 Firebase Web 設定：`VITE_FIREBASE_API_KEY`、`VITE_FIREBASE_AUTH_DOMAIN`、`VITE_FIREBASE_PROJECT_ID`、`VITE_FIREBASE_APP_ID`
  - 本機開發自動登入：`VITE_DEV_AUTO_LOGIN=false`

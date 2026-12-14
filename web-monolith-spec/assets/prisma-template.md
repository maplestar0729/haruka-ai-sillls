# MySQL＋Prisma 完整生成範本

本檔以可重用範本框架 `maple-architecture`（`G:\project\PoC\src\haruka-poc\projects\maple-architecture`）為基準，是生成與查核規格，不是直接執行的指令清單。搭配 [架構設計](../references/web-monolith.md#5-mysqlprisma-與設定) 使用；產品程式、安裝、generate、DB 同步與部署各依當次授權。

導覽：[策略總覽](#1-策略總覽) · [Schema 與依賴](#2-schema-與依賴) · [Config 與命令](#3-唯一-config-與-pnpm-命令) · [Client 入口](#4-database-集中建立與匯出) · [Git 與成品](#5-git-與建置成品) · [維護流程](#6-初始化與後續維護) · [交付核對](#7-交付核對)。

## 1. 策略總覽

| 項目 | 標準做法 |
| --- | --- |
| generator | `prisma-client-js`，不指定自訂 `output`（生成於 `node_modules` 管理樹內的 `.prisma/client`） |
| Client | 安裝 `@prisma/client` 與 `@prisma/adapter-mariadb`，由 `packages/database` 集中建立／匯出 |
| 唯一 config | `sources/backends/packages/database/prisma.config.ts` |
| schema | 同套件 `prisma/*.prisma`，MySQL，按產品實際業務增加 model |
| 維護流程 | 明確執行 `db:generate`，再獨立執行 `db:push`（不用 Prisma Migrate） |
| 套件管理 | `pnpm` workspace（`workspace:*` 與 `pnpm --filter`） |

`prisma-client`＋自訂 source output 屬另一種策略；既有專案若已採用，先回查需求與 consumer，不因靜態檢查通過即自行遷移。

## 2. Schema 與依賴

### `sources/backends/packages/database/prisma/schema.prisma`

```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "mysql"
}
```

多檔 model 集中於同一 `prisma/` 目錄（框架內建 `accounts.prisma` 之 `User` model，對應 `@@map("users")`），不為各業務模組建立獨立 Client 或資料庫。

### 資料表命名與 `@@map` 規範（跨 Windows／Linux 必守）

- 所有 MySQL `model` **必須明確設定小寫蛇形命名（`snake_case`）的 `@@map("...")`**（由 `pnpm run check:boundaries` 檢查），禁止依賴 Prisma 預設的 PascalCase 表名。
- 禁止以修改雲端 MySQL 全域 `lower_case_table_names` 遷就大小寫差異；一律在 Schema 層以 `@@map` 鎖定實體表名。
- **既有資料庫補齊或異動之安全程序**：
  1. 先查證本機與雲端 `lower_case_table_names`、既有表名、資料筆數、索引及外鍵。
  2. **嚴禁對已有資料的表直接補 `@@map` 或改欄型別後執行 `db:push`**，避免 Prisma 觸發刪表重建導致資料遺失。
  3. 先確認「映射至現有表名」或「保資料遷移腳本（如 `RENAME TABLE`）」並取得當次授權後再同步。

### `sources/backends/packages/database/package.json`

`<product>`、`<prisma_version>` 須於建立專案時替換為目標名稱與已確認的相容版本；CLI、Client 與 adapter 鎖定相同版本：

```json
{
  "name": "@<product>/database",
  "private": true,
  "type": "commonjs",
  "main": "./dist/index.js",
  "types": "./dist/index.d.ts",
  "exports": {
    ".": {
      "types": "./dist/index.d.ts",
      "default": "./dist/index.js"
    }
  },
  "scripts": {
    "prisma:validate": "prisma validate",
    "prisma:generate": "prisma generate",
    "prisma:db:push": "node -e \"require('dotenv').config({path:'../../.env',quiet:true});if(!process.env.DATABASE_URL?.trim()){console.error('DATABASE_URL is required for db:push');process.exit(1)}\" && prisma db push",
    "build": "node -e \"require('node:fs').rmSync('dist',{recursive:true,force:true})\" && tsc -p tsconfig.json",
    "typecheck": "tsc -p tsconfig.json --noEmit"
  },
  "dependencies": {
    "@<product>/config": "workspace:*",
    "@prisma/adapter-mariadb": "<prisma_version>",
    "@prisma/client": "<prisma_version>",
    "dotenv": "<dotenv_version>"
  },
  "devDependencies": {
    "prisma": "<prisma_version>"
  }
}
```

### `sources/backends/pnpm-workspace.yaml` 安裝腳本政策

允許 CLI／engine 準備，但不允許 `@prisma/client` 在安裝階段隱式生成：

```yaml
packages:
  - packages/*

allowBuilds:
  '@prisma/client': false
  '@prisma/engines': true
  prisma: true
```

`packages/database/tsconfig.json` 繼承後端共用 `tsconfig.base.json`，只編譯 `src/**/*.ts` 至 `./dist`，不把 `prisma.config.ts` 或 schema 編成 runtime 模組。

## 3. 唯一 config 與 pnpm 命令

### `sources/backends/packages/database/prisma.config.ts`

```typescript
import { join, resolve } from 'node:path';
import { config } from 'dotenv';
import { defineConfig } from 'prisma/config';

config({
  path: resolve(__dirname, '../../.env'),
  quiet: true,
});

export default defineConfig({
  schema: join(__dirname, 'prisma'),
  datasource: {
    url: process.env.DATABASE_URL?.trim() || 'mysql://placeholder:placeholder@localhost:3306/placeholder',
  },
});
```

- 透過 placeholder URL 確保無 `.env` 或離線環境仍可執行 `prisma:validate` 與 `db:generate`，且不依賴其他套件先行建置。
- `prisma:db:push` 執行前由腳本強制檢查真實 `DATABASE_URL` 是否已填寫，避免誤用 placeholder。

### `sources/backends/package.json` 的 Prisma scripts

```json
{
  "scripts": {
    "prisma:validate": "pnpm --filter @<product>/database run prisma:validate",
    "db:generate": "pnpm --filter @<product>/database run prisma:generate",
    "db:push": "pnpm --filter @<product>/database run prisma:db:push"
  }
}
```

## 4. Database 集中建立與匯出

`sources/backends/packages/database/src/index.ts` 採**惰性單一 Client**，確保未填 DB 設定時 API 仍能啟動並回應 `/health`，並由應用程式關閉生命週期統一釋放連線：

```typescript
import { requireDatabaseConfig } from '@<product>/config';
import { PrismaMariaDb } from '@prisma/adapter-mariadb';
import { PrismaClient } from '@prisma/client';

let prismaClient: PrismaClient | undefined;

export function createDatabaseAdapter(): PrismaMariaDb {
  const db = requireDatabaseConfig();
  return new PrismaMariaDb({
    host: db.host,
    port: db.port,
    user: db.user,
    password: db.password,
    database: db.name,
    connectionLimit: 10,
  });
}

export function getPrismaClient(): PrismaClient {
  prismaClient ??= new PrismaClient({ adapter: createDatabaseAdapter() });
  return prismaClient;
}

export async function disconnectPrismaClient(): Promise<void> {
  const existing = prismaClient;
  prismaClient = undefined;
  await existing?.$disconnect();
}

export * from '@prisma/client';
```

- 業務 package 宣告 `@<product>/database: workspace:*`，Repository 統一透過 `getPrismaClient()` 取得單一實例，不各自 `new PrismaClient()`，也不將 Prisma entity 直接當前端契約。
- 關閉階段由 `OnApplicationShutdown` 呼叫 `disconnectPrismaClient()`，不於 module load 期間執行 `$connect()` 或查詢。

## 5. Git 與建置成品

產品根目錄 `.gitignore` 保留：

```gitignore
node_modules/
dist/
.env
.env.local
```

- 追蹤 `.prisma` schema、`prisma.config.ts`、manifests／`pnpm-lock.yaml`、database source 與 `.env.example`；不追蹤生成 Client、`node_modules/`、`dist/` 或真實 `.env`。
- lockfile 不包含生成後的業務 Client，換機或重建安裝樹後須執行 `db:generate`；部署時應在目標環境安裝與生成，不跨機複製 `node_modules`。

## 6. 初始化與後續維護

下列順序為操作規格，實際執行須具備當次授權：

1. **安裝與離線生成**：於 `sources/backends/` 執行 `pnpm install --frozen-lockfile --prod=false`（首次無 lockfile 用 `pnpm install`），接著明確執行 `pnpm run db:generate`。`prj-build.ps1` 與 `deploy-backend.sh` 的 `-i` 只控制安裝。後端部署僅在非 `-r` 且指定 `--db` 時生成，並於建置成功後同步 DB；不可用 `--db` 代替單純離線生成。首次建置與部署順序見[架構設計 §6](../references/web-monolith.md#6-本地-powershell-與-linux-部署腳本)。
2. **工程檢查**：生成後執行 `check:boundaries`、`typecheck`、`lint`、`build`。
3. **Schema 同步**：更新 `.prisma` → 執行 `db:generate` → 通過靜態與 build 檢查 → 取得當次 DB 授權後再執行 `db:push`（或 `prj-db-sync.ps1`）。不自行接受資料損失或執行未授權重設。
4. **部署**：普通部署與 `-r` 重啟不執行 `db:push`；僅在明確帶 `--db` 時於 build 後停 PM2、執行 `db:push` 再啟動。

## 7. 交付核對

- generator、唯一 config 位置（`packages/database/prisma.config.ts`）與 backend root 命令一致，無第二份 config 或自訂 `src/generated` output 混搭。
- `prisma`、`@prisma/client`、`@prisma/adapter-mariadb` 鎖定同版並明列於 `packages/database/package.json`。
- 無 `.env` 時可離線執行 `prisma:validate` 與 `db:generate`，且 `prisma:db:push` 會阻擋空的 `DATABASE_URL`。
- `packages/database` 集中匯出惰性單一 `getPrismaClient()` 與 `disconnectPrismaClient()`，無多處實例化。
- 所有 MySQL `model` 皆具唯一小寫蛇形 `@@map("...")`，既有表異動前已確認不觸發非預期刪表重建。
- 僅通過靜態檢查、Client 生成或 `/health` 不代表 DB 寫入／重讀與業務流程已驗收。

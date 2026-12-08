---
name: project-init
description: 初始化或補齊專案的 AGENTS.md，辨識工作區與 Git 邊界，建立程式、文件與計畫目錄入口。使用者明確要求「初始化專案規範」「建立 AGENTS.md」或「補齊專案入口」時使用；一般開發、架構實作或僅討論技能設定時不觸發。
---

# 專案規範初始化

先讀 [共用工作原則](../_shared/context.md)。

## 指令優先級與硬性紅線（Hard Boundaries）

- **最高優先級**：使用者當次明確指令優先於本技能規範。
- **僅限規範文件**：本技能只建立或最小合併 `AGENTS.md` 等必要 Markdown 導覽，不修改產品程式、不執行 `git init`/commit、不碰 DB/安裝/build/單元測試、不自動搬移既有檔案。
- **前後端隔離**：Web 專案一律禁止前後端共用 contracts 或任何內部套件／原始碼（各端獨立維護 DTO/Schema/常數/工具，僅依 HTTP API 對接；第三方依賴各自安裝）。
- **計畫強制分層**：任何專案的計畫目錄皆須在同一 `plans/` 下分設 `未執行/` 與 `已執行/`，根目錄僅放索引；既有專案未符合時須指明落差，未獲授權不自動搬移。
- **架構附件分離**：若使用者明確採用「Web 模組化單體（maple-architecture）」架構，改由 `web-monolith-spec` 技能提供規格；一般初始化不預設套用該技術棧。

## 執行步驟

### 1. 確認工作區與 Git 邊界

1. 讀取適用的全域、祖先及目標既有 `AGENTS.md`（必要時依導覽讀 `CLAUDE.md` 或 `README.md`，不預讀歷史計畫）。
2. 對候選目錄執行唯讀 `git rev-parse --show-toplevel` 與 `git status --short`，辨識一般 repo、worktree 或 submodule；單一 repo 內的 frontend/backend packages 視為同一 repo。
3. 沒有 Git 時標示「尚未建立 Git repository」，以指定目錄為基準。若外層工作區內有多個互不相關的 repo 且未指定範圍，先只問一次要初始化哪個範圍。

### 2. 盤點最小必要資訊

從目錄、README、manifests 整理五項資訊（不讀取 `.env`、私鑰、token 或客戶資料；不確定的 script 不推薦）：

- **工作區與 Git**：外層工作區、各授權 repo 路徑與角色。
- **程式與規格入口**：實際存在的來源與架構文件（不把待實裝計畫當現況）。
- **文件路由**：依序採「本次指定 → 既有慣例 → 新專案預設」。無慣例時採以下預設並標註「預定，按需建立」：
  - 現行架構：`docs/architecture/`
  - 研究規格：`docs/research/`
  - 待執行計畫：`docs/plans/未執行/`
  - 已執行計畫：`docs/plans/已執行/`
  - 獲授權報告：`docs/review/`
- **驗證方式**：已確認用途的靜態檢查／build 命令與工作目錄。
- **適用限制**：Git、DB、部署、前後端隔離等實際契約。

### 3. 建立或最小合併 AGENTS.md

按需取用 [文件骨架](references/agents-template.md)，預設繁體中文（有既有語言慣例則沿用）：

- **單一 repo 工作區**：僅在 repo root 建一份 `AGENTS.md`。
- **外層非 Git／多 repo 工作區**：外層維護跨 repo 導覽與共用文件路由；各 repo root 維護自身入口、命令與專屬限制。
- **既有檔案**：只做最小合併，保留使用者文字與未提交變更；不自動改寫 `CLAUDE.md`。
- **必要內容**：相對路徑基準、工作區與 Git 表、程式／規格入口、`plans/未執行/` 與 `plans/已執行/` 路由、共享技能由 OpenCode 使用者層提供、操作與驗證邊界。

## 完成定義（Definition of Done）

完成以下檢查後，直接在對話交付結果（不保存初始化報告、不 commit）：

1. 所有指向既有檔案的 Markdown 連結皆可解析，預定目錄僅用 code path 標示。
2. 無殘留 `<repo>` 等佔位符、其他專案名稱或無關規則。
3. 確認 `plans/` 分層路由無誤，並如實列出既有未搬移的落差。
4. 在受影響的 Git repo 執行唯讀 `git diff --check`（repo 外新檔直接讀取核對）。
5. 對話回覆僅列：新增／更新的檔案、Git 邊界、文件路由與預設值、靜態檢查結果、仍未知項目。
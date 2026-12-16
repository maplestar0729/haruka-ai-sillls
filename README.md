# Haruka AI Skills

一套以繁體中文撰寫的 AI 開發工作流程技能集（Agent Skills），涵蓋需求規劃、程式實作、獨立審查、實機驗收、重構與文件治理。目標是讓 AI 在明確的需求及授權範圍內交付可驗證的成果，而不是擅自增加業務限制、改變既有行為或以口頭宣告取代證據。

## 核心特色

- 以需求、業務行為邊界及 Work Units 為基準進行規劃與實作。
- 區分實作者、獨立審查者與實機／工程驗證者的責任。
- 依實際證據判定完成度，保留未驗證及受阻項目。
- 可獨立呼叫技能，也可依需要組合成多代理交付流程。
- 技能與共用規格均以 Markdown 維護，不需要額外的執行套件。

## 安裝與使用

將 Repository 複製到本機：

```bash
git clone https://github.com/maplestar0729/haruka-ai-skills.git
```

在支援 Agent Skills 的開發工具（例如 Codex 或 Claude Code）中，依工具及版本的技能探索規則，將本 Repository 的技能資料夾與 `_shared/` 一起放入該工具可讀取的技能根目錄。也可直接在 AI 開發工具中指定本機 `SKILL.md` 的完整路徑，要求代理依該技能執行。

請保留原有相對路徑、`references/`、`assets/` 與 `_shared/`；不要只複製單一 `SKILL.md`，否則共用規格或範本可能無法讀取。安裝後先確認工具能辨識技能、解析相對連結，並具備任務所需的 Git、檔案、瀏覽器或子代理能力。這些能力依工具、版本及授權而異；本專案不保證所有工具均能直接自動探索或完整執行所有技能。

更新時，可在原複製目錄執行 `git pull`，再依所用工具的安裝方式同步更新。

## 技能一覽

### 規劃與研究

| 技能 | 用途 |
| --- | --- |
| [plan-web](plan-web/SKILL.md) | Web、後端及跨層需求的可執行實作計畫 |
| [plan-create-usecase](plan-create-usecase/SKILL.md) | Backend Use Case 的建立、遷移與重構計畫 |
| [deep-ambition-web](deep-ambition-web/SKILL.md) | 複雜 Web／Backend 需求與改善方案研究 |
| [workflow-ux-research](workflow-ux-research/SKILL.md) | 端到端業務流程 UX 研究 |
| [meeting-task-extractor](meeting-task-extractor/SKILL.md) | 從會議逐字稿擷取細粒度工作事項 |

### 實作與交付

| 技能 | 用途 |
| --- | --- |
| [archflow](archflow/SKILL.md) | 架構導向的自主開發與問題修復 |
| [execute-plan](execute-plan/SKILL.md) | 執行指定計畫及必要工程驗證 |
| [sequential-plan-delivery](sequential-plan-delivery/SKILL.md) | 多計畫或多 Unit 的循序交付 |
| [sequential-layered-delivery](sequential-layered-delivery/SKILL.md) | 五層模型分工、獨立驗收與循序交付 |
| [commit](commit/SKILL.md) | 依授權範圍建立 Git Commit，不自行 push |
| [layout-first-ui](layout-first-ui/SKILL.md) | 以版面及資訊層級為優先的 Web UI 設計 |

### 審查、驗收與重構

| 技能 | 用途 |
| --- | --- |
| [review-tm-web](review-tm-web/SKILL.md) | Web／Backend 程式碼及計畫的唯讀審查 |
| [business-flow-deep-review](business-flow-deep-review/SKILL.md) | 透過真實 Web UI 進行業務驗收 |
| [business-flow-review-fix](business-flow-review-fix/SKILL.md) | 業務驗收、授權範圍內修復及重驗 |
| [layered-business-review](layered-business-review/SKILL.md) | 獨立靜態、實機、工程蒐證與最終裁決 |
| [refactoring-behavior-preservation](refactoring-behavior-preservation/SKILL.md) | 重構前後的既有行為保全 |
| [clean-slate-rewrite](clean-slate-rewrite/SKILL.md) | 手動指定的從零重寫輔助技能：先依需求設計，保留採白名單，刪除舊實作後查清有無殘留 |

### 專案與文件治理

| 技能 | 用途 |
| --- | --- |
| [project-init](project-init/SKILL.md) | 初始化專案規範及 AGENTS.md |
| [project-scaffold](project-scaffold/SKILL.md) | 從指定範本建立新專案骨架 |
| [web-monolith-spec](web-monolith-spec/SKILL.md) | Vue 3、NestJS、Firebase、MySQL／Prisma 模組化單體規格 |
| [docs-governance](docs-governance/SKILL.md) | 文件、規格及 AI 上下文治理 |

## 使用範例

**規劃（不實作）**

> 使用 plan-web 技能，依現行程式碼規劃訂單查詢頁的修改方案，明確列出業務邊界及可驗收成果。

**執行計畫**

> 使用 execute-plan 技能，執行我指定的計畫，依計畫進行必要工程驗證。

**從零重寫（輔助規劃）**

> 搭配 clean-slate-rewrite，只規劃訂單運費計算核心的完全重寫。新規則為每單固定 60 元，淘汰舊計價決策，保留訂單查詢與已成交金額。先寫新設計，再盤點換接和刪除項目。

**獨立業務驗收（不修碼）**

> 使用 layered-business-review 技能，依原始需求及計畫審查指定分支，獨立確認業務邊界、既有行為及實作完整性。

**多代理循序交付**

> 使用 sequential-layered-delivery 技能，循序執行指定計畫。依本次授權安排子代理、驗收及提交。

上述範例只是呼叫方式；完整流程、限制與授權要求以各技能原始文件為準。

## 目錄結構

```text
haruka-ai-skills/
├── _shared/                  # 共用工作原則、驗收及審查規格
├── plan-web/
│   ├── SKILL.md
│   └── references/
├── execute-plan/
│   └── SKILL.md
├── layered-business-review/
│   ├── SKILL.md
│   └── references/
│       └── templates/
├── sequential-layered-delivery/
│   └── SKILL.md
├── ...                       # 其他技能資料夾
├── README.md
└── LICENSE
```

## 使用注意事項

- 技能不是自動取得操作權限的機制；資料庫、部署、Git push 及其他具副作用的操作仍須符合當次使用者授權。
- 獨立驗收依賴可用的工具、合法測試環境與足夠證據；若不具備條件，不應將未驗證項目宣告通過。
- 部分專案初始化與架構技能以特定技術堆疊及外部本機範本為基準。使用者應提供自己的可用範本位置；本 Repository 不包含完整外部專案範本。
- 技能使用繁體中文；無須翻譯即可在能理解繁體中文的 AI 工具中使用。

## 貢獻與授權

歡迎透過 Issue 提出問題、使用案例或改善建議，並透過 Pull Request 提交可驗證的修改。請勿提交真實憑證、客戶資料、私有專案資訊或未獲授權的內容。

本專案採用 [MIT License](LICENSE)。外部工具、範本及第三方內容仍須遵循其各自授權。

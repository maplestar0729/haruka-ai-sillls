# Backend／Use Case 規劃參考

- 先認清本 repo 實際 Controller／HTTP 邊界、業務決策、資料存取、交易／外部副作用與呼叫方。若採 route-specific Use Case，讓具名 action 協調 business policy、存取與回應；Controller 處理 transport，repository 保持資料存取，跨 route 可共用窄政策／投影，不以重命名大型 service 冒充責任拆分。
- **前後端隔離**：規劃跨層需求時，前後端 DTO／Schema／常數一律由各端獨立維護，只依 HTTP API 格式對接，不得規劃跨端共用 contracts、內部套件或自動同步契約。
- 清查呼叫點、DI 與 module import/export；釐清 request／response、null／省略、owner／membership、排序與分頁、向下相容與 consumer。既有版本／retry／idempotency 依已確認契約，不自動導入新機制。
- 核實 schema 與實際儲存引擎、交易支援和現有程序。採 MySQL＋Prisma 時，新增 model 須在計畫中明列小寫蛇形 `@@map("...")`；既有表補齊或改名須獨立規劃保資料轉換，不得規劃直接批次 `db:push`。區分 client generation、結構變更、資料搬移與真實環境套用；計畫不授權執行遷移、seed、直連 DB 或外部副作用。
- 涉及資料計算、統計、狀態轉換或非同步作業時，核實資料權威、業務成功點、識別／計數單位、時間基準與結果條件；僅依本次需求與既有契約檢查重送、重複、缺失、順序差異、部分成功及跨交易一致性；非同步本身不授權新增競態、重試、狀態或例外處理，須說明省略後會違反的具體要求。不以未知資料或代理指標冒充實際成果；資料不足時比較必要的補強與影響，不預建完整事件架構。
- 新增限制時，以實際受限操作、對象及觸發條件定位攔截點；若需先區分免費／付費、讀取／寫入、主流程／復原或其他例外，不能在辨識前以粗略條件全面阻斷。共用 Guard／Service／query filter 的改動須反查直接 consumer，維持非目標操作及既有 ACL。
- 同一業務資格、狀態或權限優先核實並沿用既有權威判定，不自行建立語意不同的第二套條件。前端限制不得比已授權的後端業務條件更廣；後端既有安全邊界仍須保留。
- 以實際存在的契約／boundary／typecheck／build 及已獲准的正常入口驗證。不為測試繞過產品認證，不假設有 Worker、API 或 DB。

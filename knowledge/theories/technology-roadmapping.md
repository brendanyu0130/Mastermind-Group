---
id: technology-roadmapping
name: 技術與產品路線圖
name_en: Technology Roadmapping
type: theory
version: 0.2.0
status: draft
language: zh-TW
maturity_target: L5
domains: [技術策略, 產品規劃, B2B顧問式銷售]
tags: [TRM, T-Plan, dual-roadmap, design-in, technology-gap, qualification, lifecycle, opportunity-window]
use_cases: [客戶產品演進, 商品匹配, 提前布局, 第二來源, 共同開發, EOL替代]
triggers: [客戶需求或技術世代改變, 需要比較雙方產品時程, 需要辨識導入窗口]
exclusions: [單獨預測訂單, 無法識別客戶或產品範圍, 以傳聞承諾產品時程]
required_inputs: [entity_scope, analysis_goal, as_of, s1_handoff, own_product_specs]
optional_inputs: [customer_roadmap, market_signals, requirements, lifecycle_data, milestone_data, qualification_plan, capacity_data]
outputs: [customer_roadmap, supplier_roadmap, traceability_matrix, gap_register, milestone_network, opportunity_windows, discovery_questions, stage_handoff, evidence_ledger]
workflow_stages: [S2, S3, S4, S5, S6]
complementary_models:
  - {id: business-model-canvas, status: draft}
  - {id: michael-porter, status: draft}
  - {id: theory-of-constraints, status: planned}
  - {id: spin-selling, status: planned}
  - {id: key-account-management, status: planned}
  - {id: meddpicc, status: planned}
  - {id: value-proposition-canvas, status: planned}
  - {id: roi-tco, status: planned}
conflicting_models: []
source_refs: [R1, R2, R3, R4]
reviewed_at: null
---
# Technology Roadmapping — 技術與產品路線圖

## 1. 執行摘要
TRM 將市場與商業需求、產品/服務演進及技術資源置於共同時間框架，建立可追溯的跨層關係，支援策略規劃與跨部門協調。[R1–R4] Roadmap 是帶有假設的規劃工具，不是預言、訂單、專案排程或交期承諾。T-Plan 由市場、產品、技術及整合四類工作坊啟動；本專案以此精神延伸成客戶與我方雙向 Roadmap。
先確認客戶法人、事業、應用、分析日、目標及 S1 交接。引用 BMC 的 VP/CS/KR/KA 與 Porter 的策略需求、產業變化、活動限制及主張 ID。將客戶的市場驅動→產品世代→需求規格→驗證/採購節點連結至我方商品版本→技術能力→樣品→驗證→供貨能力。逐項比對硬性要求、偏好、介面、法規、成本、時程與產能，分開技術符合、資格通過及量產準備。由客戶最晚可接受節點倒推樣品、開發及決策時間，檢查依賴、並行與緩衝；未知工期或未確認截止日不產出確定窗口。
每項商機須包含需求來源、應用、受益角色、我方候選品、差距、替代方案、窗口、反證、驗證責任與下一步。沒有客戶 Roadmap 可用公開訊號形成假設；沒有我方核准規格只做單側研究，S2 不得 pass。身份不明 blocked；有可驗證線索但必要資料不足 conditional，列補件責任與期限。S2 pass 只表示交接資訊足夠，不代表 design-win 或訂單。未公開計畫、底價及客戶機密不得進公共 repo。輸出契約供 S3–S6 引用，不重複載入上游全文。

## 2. 原始思想與源流
Roadmapping 源於產業界整合技術與產品規劃的實務，並非單一大師發明的固定理論。Phaal、Farrukh、Probert 的研究整理其用途、形式及快速啟動流程 T-Plan；2004 年論文將其置於技術管理與技術轉型脈絡。[R1] 2003 年研究強調技術資源與商業目標連結，[R2] 2004 年協作研究延伸至跨組織規劃，[R3] 2003 年客製化研究指出架構及流程需依情境調整。[R4]
原始核心是跨層時間關係與協作規劃；本專案的雙向比對、Design-in 關卡、倒推公式、差距分類、商機排序及證據契約均為衍生方法，不歸因於原作者。S-Curve、成熟度與生命週期是輔助分析，不是 T-Plan 的必備公式；本批不將其宣稱為獨立已驗證模組。

## 3. 思維模型與因果機制
### 3.1 三層 Roadmap
| 層 | 核心問題 | 變數與觀察訊號 | 反證 |
|---|---|---|---|
| Market/Business | 為何改變 | 終端需求、法規、成本、競爭、客群、商業目標 | 趨勢不適用目標客群或地區 |
| Product/Service | 要交付什麼 | 平台、世代、功能、規格、應用、產品生命週期 | 宣布概念不代表已立項 |
| Technology/Resources | 如何實現 | 技術、介面、設備、人才、供應商、成熟度 | 實驗室成功不等於量產 |
時間軸採日期區間或相對期間，依證據粒度設定；不把年度訊號硬轉成月份。每個節點有 ID、層、版本、狀態、日期區間、證據、責任角色；每條連結有驅動原因、依賴方向、反證。市場拉動由需求向下追溯能力；技術推動由能力向上檢查可服務需求；兩者均須驗證商業價值。T-Plan 的四類工作坊依序討論市場、產品、技術，再整合跨層關係（R1 第4.1節）；本專案可用訪談與桌面研究代替初步工作坊，但不宣稱已取得跨部門共識。

### 3.2 雙向 Roadmap 與需求追溯
客戶側：終端市場→客戶平台/產品→應用或子系統→需求→設計/驗證/採購節點。
我方側：商品家族→料號/版本→能力與限制→樣品/工程驗證→認證/量產/供貨→EOL。
以 requirement_id 連接兩側，不以相似商品名稱直接匹配。每項需求記錄必須/偏好/未知、比較方向、數值與單位、容差、測試條件、介面、版本、驗收角色、需要日期。每個候選商品可對應多項需求，硬性條件不得被其他高分抵銷。
Roadmap 狀態與證據狀態分離：released（已發布）、committed（有權責方確認承諾）、planned（規劃中）、speculative（外部推測）、unknown。發布計畫的事實只證明計畫曾公布，不證明未來必然實現；對應 FACT/INFERENCE/HYPOTHESIS/UNKNOWN/RECOMMENDATION 另記。客戶與我方各自維護版本與變更紀錄，避免把我方內部規劃誤作客戶需求。

### 3.3 技術差距與成熟度
| 差距類型 | 判斷 | 驗證 |
|---|---|---|
| 性能/規格 | 同條件比較最小/最大/區間要求 | 正式規格、實測 |
| 介面/整合 | 電氣、機構、軟體、協議、環境 | 相容性測試 |
| 品質/法規 | 可靠度、認證、追溯、客戶規範 | 合格報告與適用範圍 |
| 時程 | 樣品、驗證、供貨能否趕上節點 | 核准計畫、依賴 |
| 商業/供應 | 成本、MOQ、產能、交期、EOL | 商務與供應確認 |
| 組織/採購 | AVL、合約、IP、決策權、切換成本 | 授權訪談與流程文件 |
定量差距：最低要求 r 與可保證能力 c，margin=c-r；最高限制 r 則 margin=r-c。區間要求須同時檢查上下界；若能力區間跨越門檻則 conditional，不取平均掩蓋風險。單位、溫度、負載、版本、測試方法不一致則 unknown。只有 r 為正且比例有意義時才計 margin/r。分類 met / gap / conditional / unknown / not_applicable；not_applicable 需理由。整體技術符合須所有硬性條件 met；任何硬性 gap 阻止確認匹配，unknown/conditional 阻止無條件承諾。
成熟度分開記錄概念、原型、代表環境驗證、客戶資格、量產及供應準備；此為專案簡化尺度，不等同正式 TRL。S-Curve 用於檢查性能相對研發投入的變化：早期改善不確定、中期可能快速提升、後期可能趨緩；不同技術曲線可交疊。沒有多期同口徑資料不得擬合曲線或預測轉折點；技術成熟不代表商業採用，替代須檢查成本、基礎設施、認證及切換阻力。此輔助概念本次未獨立查核原著，僅供假設探索。

### 3.4 Design-in 與需求時窗
參考節點（依產業客製）：需求形成→架構選擇→規格凍結→樣品→工程驗證→資格認證→設計選定→採購核准→試產→量產。實際順序可並行或迭代；EVT/DVT/PVT、PPAP 等只在客戶確實採用時使用。Design-in 指進入設計評估或整合的過程；design-win、AVL 核准、PO、量產收入分別記錄，不互相推定。
倒推：令 D 為客戶確認的最晚完成節點，L 為從當前行動到 D 的依賴網路最長路徑工期，B 為未重複計入的風險緩衝，最晚啟動 S=D-L-B。對 DAG 依拓撲順序計算最早完成，逆序以後繼最晚開始的最小值計算最晚完成；循環需拆為有界迭代或情境。資源衝突需另行排程，不能只靠關鍵路徑。日期統一工作日曆或日曆日，不混用；明定起訖是否包含當日。若 D∈[Dmin,Dmax]、L∈[Lmin,Lmax]、B∈[Bmin,Bmax]，保守最晚啟動=Dmin-Lmax-Bmax，樂觀=Dmax-Lmin-Bmin；若參數相關，改用一致情境，不拼接不可能組合。無依據不填區間。
slack=最晚啟動-最早可啟動日期；負值代表該情境時程不可行，不代表永無商機。零值代表無額外餘裕。需求窗口還需最早可接觸日期、決策人與准入條件；單一截止日不是完整窗口。若設計已凍結，另查 ECO、第二來源、下一世代或維護替代，不擅自假設可變更。

### 3.5 生命週期與未來商機
辨識新設計、平台延伸、升級、第二來源、EOL/PCN 替代、共同開發及售後維護。EOL 需核對 last-time-buy、last-ship、替代料與客戶存量，PCN 不必然是停產。需求訊號由市場/法規、客戶公告、招聘、專利、標準、RFQ、訪談等形成；招聘與專利僅為間接線索，不證明產品立項。以基準、提前、延後/取消三情境記錄觸發條件與反證，不給無校準機率。

### 3.6 情境路線圖與變更控制
為市場拉動、技術推動與法規變更建立獨立情境；節點記錄最早/最晚日期、證據粒度、版本與依賴。以差距類型區分可直接供貨、需驗證、需開發、不可行及未知；技術成熟不等於供應成熟。保健食品ODM延伸：配方、原料供應、試製、安定性、包材相容、宣稱審查、量產驗證及客戶上市節點各自建立里程碑；適用法規與試驗期由專業人員確認，不預設所有產品相同。

## 4. 輸入契約
| 欄位 | 型別/單位 | 必要性 | 來源、時效與缺失 |
|---|---|---|---|
| entity_scope | 法人/事業/應用/地區 | 必填 | 官方資料；身份不明 blocked |
| analysis_goal | 字串 | 必填 | 使用者；不明先確認 |
| as_of | ISO 日期 | 必填 | 分析基準日 |
| s1_handoff | AGENTS 階段物件 | S2 必填 | BMC/Porter 主張 ID；缺失先補 S1 |
| own_product_specs | 料號、版本、規格、限制、狀態 | S2 必填 | 核准型錄/工程；缺失只做單側 |
| customer_roadmap | 節點、日期區間、狀態 | 選填 | 授權計畫/公告；未公開留假設 |
| market_signals | 訊號、日期、範圍 | 選填 | 官方統計、標準、公告 |
| requirements | 指標、單位、容差、測試條件 | 選填 | RFQ、規格、授權訪談 |
| lifecycle_data | PCN/EOL、替代、有效日 | 選填 | 原廠通知；版本核對 |
| milestone_data | 節點、依賴、工期、日曆 | 選填 | 客戶/工程確認；未知不倒推確定日期 |
| qualification_plan | 測試、驗收、責任人 | 選填 | 客戶品質/工程核准 |
| capacity_data | 產能、交期、MOQ、有效期 | 選填 | 供應/商務確認 |
所有輸入附 evidence_id、scope、版本、來源日期、有效期、權限；無有效期待重查。客戶與我方資料不可跨法人或產品世代套用。

## 5. 分析 SOP 與決策規則
| 步驟 | 操作 | 輸出與判斷 |
|---|---|---|
| T1 | 確認範圍、S1、目標、時間粒度 | scope；身份不明 blocked |
| T2 | 依市場→產品→技術建立客戶節點及因果連結 | customer_roadmap；未證實標假設 |
| T3 | 建立我方版本、能力、樣品、認證、供貨及 EOL | supplier_roadmap；缺規格 conditional |
| T4 | 逐項需求比對硬性/偏好、條件及證據 | traceability_matrix、gap_register |
| T5 | 建立里程碑依賴、工期與緩衝，倒推窗口 | milestone_network、opportunity_windows |
| T6 | 比較現有品、替代品、客製、共同開發、現狀 | opportunity_hypotheses；硬性差距不可掩蓋 |
| T7 | 情境敏感度、反證、准入及責任確認 | discovery_questions、next_actions |
| T8 | 台帳、版本、交接及放行 | gate_status；回寫 S1–S5 |
優先級為專案定性規則：先排除不合法或已證實不可行路徑；再看窗口急迫性、策略契合、影響、差距可解性及證據信心。高影響低信心優先驗證；時窗未知不等於不急。候選品硬性條件全部 met 且時程、供應、資格已確認，才可稱對該需求與階段符合；不代表成交。若差距可解但尚未驗證，標 conditional；若不可解，改替代路徑或停止。沒有校準資料不設精確權重。敏感度至少測需求變更、客戶提前、驗證延長、我方延遲；排序翻轉則保留分支。更新觸發：新 RFQ、規格修訂、里程碑變更、PCN/EOL、驗證失敗、產能變動；每次記錄舊值、新值、來源、影響節點、責任及版本。

### 5.2 時窗壓力測試與重排
以有向無環依賴網絡計算最早完成時間：節點完成＝最早開始＋工期；開始不早於所有前置完成。並行工作取最大前置完成時間而非全部加總；共享資源需額外排程。以客戶截止日減關鍵路徑及核准緩衝倒推最晚啟動；日期、工期或依賴未知時只給條件區間。需求版本、原料EOL、認證、產能或上市日期變動時重新比對，保留舊版及變更原因。

## 6. B2B 顧問式銷售應用
| 商機類型 | 訊號 | 訪談問題 | 反證 |
|---|---|---|---|
| 新平台 Design-in | 新應用或規格變動 | 架構與規格何時決定？ | 平台未立項或已鎖定 |
| 第二來源 | 供應集中、交期波動 | 替代來源的驗證與准入條件？ | 獨家合約或無切換需求 |
| 升級替代 | 性能或法規門檻提高 | 哪些指標是必須改善的？ | 現有方案已滿足 |
| EOL 替代 | 原廠停產通知 | 存量、最後採購與替代驗證計畫？ | 庫存足以覆蓋生命週期 |
| 共同開發 | 現有技術無法滿足需求 | 可接受的開發投入與驗收方式？ | 無預算、IP 或時程不可行 |
S2 主交付雙向 Roadmap、差距與窗口；S3 將未確認需求及活動限制交 TOC/SPIN；S4 將窗口、投入與准入交 KAM/MEDDPICC，另查可服務支出與資格；S5 交候選方案、硬性要求、基準及驗收給 VPC/ROI-TCO；S6 對外只展示獲授權且經核准的版本。S1 發現需求與原策略不符時回寫 BMC/Porter。
拜訪前：最多三項有證據的商機，列規格與窗口缺口。拜訪中：確認終端應用、決策節點、驗收、替代與責任角色，不誘導客戶承認需求。拜訪後：業務協調 FAE/PM/品質/供應，建立樣品與驗證計畫，回寫證據。商機卡包含客戶平台、需求 ID、訊號、痛點假設、受益角色、候選料號、差距、窗口、障礙、替代、驗證、下一步、owner、due_date、acceptance。未有預算與採購資訊不推定營收；可服務量需客戶用量、份額、價格及期間證據。

## 7. 輸出契約
customer_roadmap / supplier_roadmap：節點陣列 {node_id, layer, scope, version, status, start, end, precision, claim_ids}；連結陣列 {from, to, relation, claim_ids}。traceability_matrix：{requirement_id, candidate_id, mandatory, metric, unit, condition, required, capability, gap_status, claim_ids}。gap_register：差距、解法、責任、驗收、期限。milestone_network：節點、依賴、工期區間、日曆、緩衝。opportunity_windows：最早接觸、保守/樂觀最晚啟動、slack、情境、信心、證據。日期未知用 null。discovery_questions 與商機卡遵循第6節；stage_handoff 與 evidence_ledger 遵循 AGENTS/evidence-policy。
最小示例（虛構）：
```yaml
stage_id: S2
inputs: {entity_scope: "虛構 A 模組事業", analysis_goal: "新平台導入", as_of: "2026-12-23", s1_handoff: "S1-demo", own_product_specs: "demo-v1"}
findings:
  - {claim_id: T-C1, statement: "模擬客戶要求耐溫至少105°C", status: FACT, evidence_ids: [T-E1], confidence: high}
  - {claim_id: T-C2, statement: "候選品耐溫符合但認證未知", status: INFERENCE, evidence_ids: [T-E1, T-E2], confidence: medium}
evidence_ids: [T-E1, T-E2, T-E3]
assumptions: []
unknowns: [認證, 採購窗口]
next_actions:
  - {owner: FAE, due_date: "2027-01-15", action: "確認測試條件與認證計畫", acceptance: "取得客戶核准測試規格"}
gate_status: conditional
```
示例期限與資料均為虛構；實際台帳補齊 claim_id、statement、status、evidence_ids、confidence、as_of、scope、assumptions、counterevidence、validation_action、owner、due_date；證據補 source_type、publisher、title、url_or_internal_ref、published_at、retrieved_at、locator、supported_claims、access_level。期限未定以 null 並安排確認期限的行動。下游以 ID 引用，不重複全文。

## 8. 協作與衝突
| 模組 | 狀態 | 交接 |
|---|---|---|
| business-model-canvas | draft v0.1.0 | CS/VP/KR/KA、需求假設、證據 ID；回寫新應用 |
| michael-porter | draft v0.1.0 | 競爭壓力、定位、活動限制、技術變化；時程獨立查證 |
| theory-of-constraints | planned | 技術/流程差距、依賴、指標；差距未必是瓶頸 |
| spin-selling | planned | 需求假設、角色、驗證問題 |
| key-account-management / meddpicc | planned | 窗口、投入、准入；不推定成交 |
| value-proposition-canvas / roi-tco | planned | 候選方案、基準、差距、驗收 |
BMC 與 Porter 可協助 S1，S2 需其交接結果但不必每次重跑兩模組。技術推動與客戶策略不符時保留探索分支，不強行匹配。客戶與我方 Roadmap 衝突時以核准版本、日期及權責方裁決；無法裁決則保留情境。尚未部署模組不得宣稱已調用。

## 9. 限制、紅旗與失效模式
- Roadmap 不是預測或承諾；公告、專利、招聘不證明量產。
- 同名料號不同版本、測試條件或地區認證可能不相容。
- 硬性規格不能用加權平均掩蓋；樣品通過不等於量產可靠。
- 忽略並行、資源限制、假日、重測與採購流程會高估窗口。
- Design-in、design-win、AVL、PO、量產收入必須分開。
- S-Curve 不可用少量資料推算精確技術轉折；成熟度不等於採用。
- 不得將未公開 Roadmap、底價或客戶機密寫入公共 repo。
- 身份不明停止；無核准商品資料不確認匹配；工程/品質/商務未核准不承諾。

## 10. 案例與反例
### 正例（完全虛構）
T-E1：模擬客戶規格最低耐溫105°C，測試條件 A；T-E2：模擬候選品同條件保證125°C；T-E3：模擬客戶確認驗證最晚於2027-06-30完成，樣品準備20日、驗證40日、緩衝10日，均為日曆日且串行。T1–T4：沿用 BMC/Porter 高可靠度平台假設；耐溫 margin=20°C，認證未知。T5：最晚啟動為2027-04-21（截止日減70日）；若最早啟動為2027-04-01，slack=20日。若驗證延長30日，最晚啟動2027-03-22，slack=-10日。T6–T8：先確認認證與測試計畫，保留外包或下一世代替代；S2 conditional，不宣稱 design-win。
### 反例（完全虛構）
客戶平台已凍結，業務看到我方新商品性能較高即宣稱可替代；模擬資料顯示介面不同、資格驗證需90日、距截止僅30日且無 ECO 授權。T4 硬性介面 gap，T5 即使不計緩衝仍至少差60日；T6 排除當代直接替代，僅在客戶允許時探索下一代或合規第二來源。預期：不以性能優勢掩蓋時程與資格。
桌面驗收：案例涵蓋正負 slack、硬性差距、未知認證與替代路徑；非真實客戶或獨立基準測試。

### 增量桌面檢查（虛構）
| ID | 條件 | 預期 | JS簡化斷言 |
|---|---|---|---|
| T01 | 串行10、20日 | 30日 | pass |
| T02 | 並行10、20日 | 20日 | pass |
| T03 | 截止第60日、路徑30、緩衝5 | 最晚第25日 | pass |
| T04 | 截止第20日、路徑30 | 負10日餘裕 | pass |
| T05 | 工期未知 | 不算確定日期 | pass |
| T06 | 已發布計畫 | 不等同已完成 | pass |
僅驗證簡化算術、集合或狀態標籤；不代表完整Agent、語義或實戰驗收。

## 11. Agent 調用指令
先讀 AGENTS、router、evidence-policy；確認 S1 交接及我方規格。按 T1–T8 執行，先摘要再讀必要章節。分開客戶與我方節點、狀態及版本；每項需求建立追溯矩陣，硬性條件不加權抵銷；有可靠日期與工期才倒推窗口。每個商機列替代、反證、驗收、責任及期限。輸出第7節契約、最多三項有依據商機、版本與缺口。缺資料 conditional/blocked；禁止捏造未公開 Roadmap、承諾未核准能力或宣稱 planned 模組已執行。

## 12. 來源與版本
查核日：2026-12-23。以下核對出版者摘要及可取得的論文摘錄，未通讀全部原文。
- R1 Robert Phaal, Clare J. P. Farrukh, David R. Probert, Technology roadmapping—A planning framework for evolution and revolution, Technological Forecasting and Social Change 71(1–2), 2004, pp.5–26, DOI:10.1016/S0040-1625(03)00072-6；第4.1節摘錄支持 T-Plan 四工作坊；https://doi.org/10.1016/S0040-1625(03)00072-6
- R2 D. R. Probert, C. J. P. Farrukh, R. Phaal, Technology roadmapping—developing a practical approach for linking resources to strategic goals, 2003-09-01, 217(9), DOI:10.1243/095440503322420115；資源與策略目標；https://doi.org/10.1243/095440503322420115
- R3 R. Phaal, C. J. P. Farrukh, D. R. Probert, Collaborative technology roadmapping: network development and research prioritisation, IJTIP 1(1), 2004, pp.39–55, DOI:10.1504/IJTIP.2004.004926；跨組織及多層架構；https://doi.org/10.1504/IJTIP.2004.004926
- R4 R. Phaal, C. J. P. Farrukh, J. F. Mills, D. R. Probert, Customizing the technology roadmapping approach, PICMET 2003, DOI:10.1109/PICMET.2003.1222814；客製化架構與流程；https://doi.org/10.1109/PICMET.2003.1222814
v0.1.0：初版。雙向 Roadmap、差距、窗口公式、商機卡及案例為專案延伸；S-Curve 原始文獻待補；無獨立審查人。

## 13. L5 驗收
- [x] 原始思想與專案延伸區分，來源可追溯（輔助 S-Curve 原著待補）
- [x] 核心機制、觸發及排除條件
- [x] 輸入輸出契約、SOP、決策規則
- [x] B2B 應用與訪談問題
- [x] 缺失、風險、失效與反證
- [x] 協作依賴及交接
- [ ] 正反案例獨立驗證（已建立桌面案例）
- [x] Agent 指令及 metadata
- [ ] 獨立審查、基準測試與實戰紀錄
維持 draft；L5 為設計目標。Router 與上游 planned 標記待索引整合時更新，現階段依實際檔案存在性判斷。


v0.2.0：增量深化；原著全文逐項核對不作本輪門檻，獨立驗收及來源升級保留。維持draft。

---
id: "philip-kotler"
name: "菲利普・科特勒"
name_en: "Philip Kotler"
type: "master"
version: "0.3.1"
status: "draft"
language: "zh-TW"
maturity_target: "L5"
domains: ["B2B","strategy"]
tags: ["philip-kotler","STP","positioning","B2B","marketing-mix","customer-value","growth"]
use_cases: ["STP 將異質市場區隔、選擇目標並建立相對定位；行銷組合協調產品、價格、通路、推廣。B2B 須區分採購組織、使用者與決策角色。"]
triggers: ["market_scope"]
exclusions: ["無法辨識市場或採購單位；不得以人口分類直接推定企業需求。"]
required_inputs: ["market_scope","buyer_segments","offer_capabilities"]
optional_inputs: ["evidence_ledger","constraints"]
outputs: ["segment_hypotheses","target_priority","positioning","marketing_mix"]
workflow_stages: ["S1","S2","S5"]
complementary_models: ["business-model-canvas","michael-porter","value-proposition-canvas"]
conflicting_models: []
source_refs: ["SRC-1","SRC-2","SRC-3"]
reviewed_at: null
---
# 菲利普・科特勒｜Philip Kotler
## 1. 執行摘要
STP 將異質市場區隔、選擇目標並建立相對定位；行銷組合協調產品、價格、通路、推廣。B2B 須區分採購組織、使用者與決策角色。
區隔變數為用途、採購條件、價值需求；若區隔不能預測需求差異或無法觸及，則重分。定位須以可驗證差異對照替代方案。
最低輸入：market_scope、buyer_segments、offer_capabilities。依第5節執行；缺失則輸出假設與驗證問題，不做確定性承諾。輸出 segment_hypotheses、target_priority、positioning、marketing_mix。

執行入口：先判定任務為市場選擇、定位、上市、留存或成長；以市場選擇及定位為主路徑，其餘為延伸子路徑。市場定義必須固定地域、用途、交易單位、期間及替代方案。以需求差異而非名單大小建立區隔；同一企業可能有多個採購情境。先排除不可交付、不可合法銷售或無法觸及的區隔，再比較需求強度、可服務規模、競爭、貢獻與能力。資料不足時不排名。定位必須同時滿足基本入場條件與可證明的相對差異；沒有差異證據時僅輸出待驗證定位。以產品、價格、通路、溝通一致性檢查落地，並建立試點、責任、基準及停止條件。成長不是曝光量增加：應檢查增量貢獻、留存及服務能力。所有量化規則均為專案設計，非原作者公式。

## 2. 原始思想與源流
STP 將異質市場區隔、選擇目標並建立相對定位；行銷組合協調產品、價格、通路、推廣。B2B 須區分採購組織、使用者與決策角色。 [SRC-1]。下列 B2B SOP、欄位及放行規則為本專案延伸，非作者原始程序。

來源校準：第16版為 Kotler、Keller、Chernev 合著，2021年出版、©2022。SRC-2、SRC-3 可核對全書架構與部分細目；不能證明未讀正文的逐句主張。行銷組合4P亦非Kotler首創；McCarthy的1960年著作為待核書目。下列機制為一般行銷理論綜合及專案操作化，不視為Kotler獨創。
| 原書章節範圍 | 專案能力映射 |
|---|---|
| 1–2 | 行銷目的、計畫與回饋 |
| 3–5 | 消費者與企業採購、研究設計 |
| 6–7 | 區隔、目標、價值主張與定位 |
| 8–11 | 產品、服務、品牌、價格 |
| 12–14 | 溝通、整合活動、直接銷售 |
| 15–16 | 通路及零售 |
| 17–21 | 競爭成長、新品、忠誠、全球化、責任 |

## 3. 思維模型與因果機制
區隔變數為用途、採購條件、價值需求；若區隔不能預測需求差異或無法觸及，則重分。定位須以可驗證差異對照替代方案。 反證：若訪談、交易或試點資料與假設不符，修訂或撤回主張。

### 操作化機制矩陣（專案綜合）
| 模型 | 變數與因果假設 | 訊號／反證 |
|---|---|---|
| 市場研究 | 抽樣框、觀察行為、需求、偏差；有效樣本降低決策不確定性 | 訪談與交易一致／樣本偏向既有客戶 |
| STP | 需求差異→可區辨反應→差異化資源配置 | 各群轉換或需求不同／控制價格後差異消失 |
| 定位 | 參照替代品、基本入場條件POP、差異POD、證據 | 買方能說出差異／差異不重要或無法交付 |
| 採購中心 | 使用者、採購、技術、經濟買方各有目標 | 決策文件／單一窗口無批准權 |
| 產品服務 | 功能與服務降低使用成本或提高成果 | 試點改善／採用負擔抵銷收益 |
| 品牌 | 認知、信任與一致體驗可能降低感知風險 | 重購與偏好／控制交期後無差異 |
| 定價 | 支付意願、替代成本、成本底線共同約束 | 真實報價接受／口述意願無成交 |
| 通路 | 覆蓋、履約、服務成本及衝突影響可達性 | 履約率與貢獻／新增通路只轉移舊單 |
| 溝通 | 角色相關訊息與證據降低理解障礙 | 合格商機／曝光高而無有效接觸 |
| 成長留存 | 新客、重購、流失與單客貢獻共同影響成長 | cohort留存／促銷後流失或負貢獻 |
| 責任與全球化 | 法規、文化、聲稱證據與供應限制決定可服務性 | 合規批准／未核准聲稱或地區限制 |

## 4. 輸入契約
| 欄位 | 型別 | 必要性 | 來源及缺失處理 |
|---|---|---|---|
| market_scope | object/string | 必要 | 客戶訪談或公開證據；記錄日期、範圍，缺失標 UNKNOWN 並限制結論 |
| buyer_segments | object/string | 必要 | 客戶訪談或公開證據；記錄日期、範圍，缺失標 UNKNOWN 並限制結論 |
| offer_capabilities | object/string | 必要 | 客戶訪談或公開證據；記錄日期、範圍，缺失標 UNKNOWN 並限制結論 |
選填 evidence_ledger、constraints；資料時效依任務判定，無固定有效期。

補充欄位規格：market_scope 必須為可解析物件，含 geography、use_case、buyer_unit、period、alternatives；buyer_segments 為陣列，含 segment_id、need、observations、sample_scope；offer_capabilities 為物件，含 specification、capacity、lead_time、cost_basis、approval_status。價格與成本需同幣別、同期間及同計量單位。選填 baseline、channel_cost、retention_cohort、research_design 可置於 constraints 或 evidence_ledger；缺失時禁止相關量化推論。交易資料須標記觀察期間；報價有效期依文件；法規與能力於承諾前重核。

## 5. 分析 SOP 與決策規則
1. 界定市場與採購單位，列出替代方案。記錄輸入證據、產出主張及缺口；缺乏支持則 conditional。
2. 依需求及採購行為建立區隔假設，核對可辨識、可觸及及可服務性。記錄輸入證據、產出主張及缺口；缺乏支持則 conditional。
3. 比較區隔價值、能力適配及競爭，選擇目標；未知不評分。記錄輸入證據、產出主張及缺口；缺乏支持則 conditional。
4. 建立目標角色、需求、差異與證據的定位句。記錄輸入證據、產出主張及缺口；缺乏支持則 conditional。
5. 檢查產品、價格、通路及推廣是否一致，設計驗證。記錄輸入證據、產出主張及缺口；缺乏支持則 conditional。
停止：身份或範圍無法辨識則 blocked；不可驗證承諾轉人工審查。無經驗校準權重，不製造精確分數。

### 子路徑與放行規則
A. 研究：定義決策問題→選擇樣本框→訪談實際選擇→交叉核對交易→記錄偏差；便利樣本不得外推市場比例。
B. 目標：先檢查合規、履約、可達性；任一不通過即排除，未知則 conditional。其餘按需求、競爭、增量貢獻及能力逐項高/中/低並附證據；無校準不加權。
C. 定位：列替代品及入場條件；差異須同時具買方重要性、可交付性與證據，任一未知不得作確定承諾。
D. 上市：產品驗收、價格底線、通路責任、溝通聲稱四項均通過才建議正式上市；否則試點或停止。
E. 成長：同期間增量貢獻=增量淨營收−增量變動成本−增量專案固定成本；避免將既有銷售轉移當增量。留存率=期初客群中期末仍活躍數/期初客群數，需固定活躍定義，分母為零則未知。以低/基準/高情境測試價格、量、成本及流失；不以未校準機率乘算成交。
F. 責任：聲稱、個資、地區法規及合約權限任一未核准，停止對外發布。

## 6. B2B 顧問式銷售應用
適用 S1、S2、S5。訪談：不同客群採購標準有何差異？目前替代方案為何？哪些差異願意付費？ 以交易、訪談、試點證據核對；反問何種證據會否定假設。將結果交接相關模型，不取代技術或商務審查。

訪談矩陣：採購問最近一次選商的比較項及淘汰理由；使用者問工作流程與失敗成本；技術問驗收條件及限制；財務問預算來源與替代成本；通路問庫存責任與退貨條件；管理層問成長目標與資源取捨。反證問題：若價格相同會選誰？何種結果會取消試點？過去何時沒有採用？S1輸出市場邊界及區隔；S2輸出需求時窗與能力缺口；S5輸出定位、組合及驗證計畫。

## 7. 輸出契約
- segment_hypotheses: array<object>；每項含 claim_id、statement、status、evidence_ids、confidence、next_action。
- target_priority: array<object>；每項含 claim_id、statement、status、evidence_ids、confidence、next_action。
- positioning: array<object>；每項含 claim_id、statement、status、evidence_ids、confidence、next_action。
- marketing_mix: array<object>；每項含 claim_id、statement、status、evidence_ids、confidence、next_action。
階段封裝遵循 AGENTS：stage_id, inputs, findings, evidence_ids, assumptions, unknowns, next_actions, gate_status。最小示例（虛構）：{"stage_id":"S1","inputs":{},"findings":[{"claim_id":"demo-1","statement":"待訪談驗證","status":"HYPOTHESIS","evidence_ids":[],"confidence":"low","next_action":"訪談"}],"evidence_ids":[],"assumptions":[],"unknowns":["必要輸入"],"next_actions":[{"owner":"業務","due_date":"待確認","acceptance":"取得訪談紀錄"}],"gate_status":"conditional"}。

欄位深化：segment_hypotheses 增加 segment_id、need、sample_scope、alternative；target_priority 增加 segment_id、eligibility、rationale、unknowns；positioning 增加 segment_id、frame_of_reference、parity、difference、proof_refs；marketing_mix 增加 product、price、place、promotion、approval_status、validation_metric。所有新增欄位為專案契約；缺值明示 null 及 unknowns，不可填造。下游分別為 BMC/KAM、KAM、VPC、solution-consulting；價格及效益需 ROI/TCO 與商務審核。

## 8. 協作與衝突
- business-model-canvas：交接本模組輸出與證據 ID；依其輸入契約補資料。
- michael-porter：交接本模組輸出與證據 ID；依其輸入契約補資料。
- value-proposition-canvas：交接本模組輸出與證據 ID；依其輸入契約補資料。
衝突依證據、適用情境與客戶目標裁決；無法裁決保留分支。

交接細化：BMC 提供收入及成本邏輯，Kotler回傳目標區隔；Porter提供競爭與替代，Kotler回傳參照市場及差異；VPC接收 segment_id、need、alternative、proof_refs；若VPC訪談否定需求則回寫區隔。KAM接收目標帳戶假設而非成交率；ROI/TCO接收價格、成本與基準。後兩者為可選下游，不構成硬性依賴。Porter產業吸引力與Kotler區隔適配衝突時分別保留產業與區隔層級，不能直接平均。

## 9. 限制、紅旗與失效模式
無法辨識市場或採購單位；不得以人口分類直接推定企業需求。 不將推論當事實；不以知名度取代證據。

紅旗：以總市場規模替代可服務市場、以曝光替代營收、以折扣造成的短期銷售推定忠誠、以品牌認知推定支付意願、將採購窗口當最終決策者、以未核准健康或效能聲稱定位。遇到上述情況撤回確定主張，建立驗證責任及期限。

## 10. 案例與反例
正例：虛構：工業耗材供應商發現停機敏感客群重視交期，選擇有備貨能力的區隔，以交付紀錄驗證定位。
反例：虛構：僅依企業規模區隔，兩組採購標準相同；停止定位推論並重新訪談。
驗收預期：正例保留證據與驗證行動；反例拒絕不成立推論。案例為虛構，尚未獨立實測。
### 深化：市場選擇與定位
市場定義須包含地理、用途、採購單位、時間與替代品。區隔不是名單分類，而是對需求差異的可檢驗假說。以採購紀錄、流失原因、招標規格及訪談交叉驗證；避免以單一大客戶代表整個市場。
目標選擇分兩關：先排除法規、交付能力或通路不可達者，再比較市場吸引力與相對能力。吸引力包括可服務需求、成長、競爭與盈利條件；能力包括交付、技術、證據及客戶接觸。未知項保留未知，不以零代替。若採用高/中/低尺度，須逐項附觀察依據，不加總為虛假精確排名。
定位句：對於[採購角色及用途]，相對[現行替代]，本方案提供[可衡量差異]，由[證據]支持。若差異不可證實，改為待驗證主張。4P 一致性檢查：產品規格是否支援承諾；價格是否符合價值及採購機制；通路是否能交付；推廣是否能觸及決策鏈。服務與人員因素可作補充，不冒稱4P由Kotler首創（McCarthy 1960 提出經典分類）。
### 實戰決策表
| 訊號 | 判斷 | 下一步 |
|---|---|---|
| 客群需求差異有交易證據 | 區隔可探索 | 比較可服務性 |
| 只有規模或產業標籤 | 區隔未驗證 | 訪談採購與使用者 |
| 差異有證據但無交付能力 | 暫不定位 | 技術與供應審查 |
| 產品承諾與價格通路矛盾 | 方案不放行 | 修正組合 |
### 模擬案例深化
虛構：兩組客戶年需求均為100件，甲因停機損失重視24小時交付，乙因庫存成本重視小批量。若供應商僅能穩定48小時交付，不得以24小時作定位；可先驗證乙的小批量需求。以試單準時率、最低批量及客戶接受價格驗證。反例：兩組訪談均以最低總成本決策，則原區隔假說需撤回。交接 VPC 的 jobs/pains/gains、Porter 的替代與競爭、KAM 的目標帳戶，不將區隔吸引力直接當成商機成熟度。

### 可重現驗收向量（虛構）
| ID | 輸入 | 預期 |
|---|---|---|
| K01 | 市場未定義 | blocked |
| K02 | 合規失敗 | 排除區隔 |
| K03 | 交付能力未知 | conditional |
| K04 | 需求相同且僅規模不同 | 撤回差異假設 |
| K05 | 買方重視差異但無證據 | 禁止確定定位 |
| K06 | 需求與差異有證據、能力通過 | 可提出定位候選 |
| K07 | 四項上市條件有一項未核准 | 不放行 |
| K08 | 增量營收100、變動成本60、固定成本20（同幣別） | 增量貢獻20 |
| K09 | 期初客群0 | 留存未知 |
| K10 | 期初100、其中80仍活躍 | 留存80% |
| K11 | 未核准對外聲稱 | 停止發布 |
以上為規格向量，不等於獨立Agent測試。

## 11. Agent 調用指令
確認觸發及排除條件；讀取輸入契約，執行第5節，依第7節輸出，使用 evidence-policy，執行反證檢查。缺失輸入標未知，不假裝調用其他模組。

執行時先選子路徑，逐步記錄主張ID及來源；以第10節向量作回歸檢查。任何缺失的必要輸入、證據衝突、合規疑慮須在 gate_status、unknowns、next_actions 中呈現。不得以本模組替代客戶訪談、法務或工程核准。

## 12. 來源與版本
SRC-1：Kotler, Keller, Chernev, Marketing Management, 16th ed., Pearson, 2022。書目依既有知識整理；本輪未取得原文逐章核對，不提供未核實頁碼。支持第2節核心命題；SOP 為專案延伸。前版 0.2.0 draft。

SRC-2：Pearson, Marketing Management, 16th edition，官方書目與目錄，https://www.pearson.com/en-us/subject-catalog/p/marketing-management/P200000005952/9780135887141 ，查核2026-12-23；支持作者、出版及章節範圍，不支持全文核對。
SRC-3：O'Reilly, Marketing Management, 16th Edition，出版預覽與細目，https://www.oreilly.com/library/view/marketing-management-16th/9780135323199/ ，查核2026-12-23；支持第6–7章區隔、定位、參照及差異主題存在，正文未完整取得。
v0.3.0：擴充機制、契約、子路徑及測試向量；維持draft。

## 13. L5 驗收
- [x] 原始思想與專案延伸區分
- [x] 輸入輸出、SOP、正反案例及協作規則已撰寫
- [ ] 核心思想來源交叉驗證及獨立案例測試（全文非強制）
- [ ] Router / Index 整合驗收
- [ ] 獨立審查；不得標 stable

- [x] 官方書目與章節架構核對
- [x] 新增11項可重現驗收向量
- [ ] 核心思想交叉驗證、獨立執行測試及整合驗收；全文非強制，仍非完整L5。


### 2026-12-23 參考規則測試紀錄
以獨立於Markdown敘述的簡化JS參考函式執行K01–K11；非Agent端到端測試，僅驗證分支與算術，不能證明語意推理或完整契約。K06向量假定合規、能力及證據均通過。

| ID | 實際 | 預期 | 結果 |
|---|---|---|---|
| K01 | "blocked" | "blocked" | pass |
| K02 | "excluded" | "excluded" | pass |
| K03 | "conditional" | "conditional" | pass |
| K04 | "withdraw" | "withdraw" | pass |
| K05 | "hypothesis" | "hypothesis" | pass |
| K06 | "candidate" | "candidate" | pass |
| K07 | "hold" | "hold" | pass |
| K08 | 20 | 20 | pass |
| K09 | null | null | pass |
| K10 | 0.8 | 0.8 | pass |
| K11 | "hold" | "hold" | pass |

v0.3.1：依新版來源門檻更新驗收；保留draft。

---
id: "peter-drucker"
name: "彼得・杜拉克"
name_en: "Peter Drucker"
type: "master"
version: "0.3.0"
status: "draft"
language: "zh-TW"
maturity_target: "L5"
domains: ["B2B","strategy"]
tags: ["peter-drucker"]
use_cases: ["企業目的在創造顧客，行銷與創新為核心功能；管理有效性著重貢獻、優先事項、時間與決策。目標管理須連結組織成果與責任，而非只追逐活動量。"]
triggers: ["customer_identity"]
exclusions: ["企業目的及管理目標未確認時不得冒稱管理層意圖；不得以單一財務指標代替顧客價值。"]
required_inputs: ["customer_identity","business_purpose","management_objectives"]
optional_inputs: ["evidence_ledger","constraints"]
outputs: ["customer_value_hypotheses","effectiveness_priorities","objective_action_plan"]
workflow_stages: ["S1","S4","S6"]
complementary_models: ["business-model-canvas","key-account-management","barbara-minto"]
conflicting_models: []
source_refs: ["SRC-1"]
reviewed_at: null
---
# 彼得・杜拉克｜Peter Drucker
## 1. 執行摘要
企業目的在創造顧客，行銷與創新為核心功能；管理有效性著重貢獻、優先事項、時間與決策。目標管理須連結組織成果與責任，而非只追逐活動量。
顧客認定的價值影響購買與企業成果；管理資源有限，應優先投入對成果有貢獻的事項。活動量不等於有效性；目標需有可觀察成果與回饋。
最低輸入：customer_identity、business_purpose、management_objectives。依第5節執行；缺失則輸出假設與驗證問題，不做確定性承諾。輸出 customer_value_hypotheses、effectiveness_priorities、objective_action_plan。
## 2. 原始思想與源流
企業目的在創造顧客，行銷與創新為核心功能；管理有效性著重貢獻、優先事項、時間與決策。目標管理須連結組織成果與責任，而非只追逐活動量。 [SRC-1]。下列 B2B SOP、欄位及放行規則為本專案延伸，非作者原始程序。
## 3. 思維模型與因果機制
顧客認定的價值影響購買與企業成果；管理資源有限，應優先投入對成果有貢獻的事項。活動量不等於有效性；目標需有可觀察成果與回饋。 反證：若訪談、交易或試點資料與假設不符，修訂或撤回主張。

### 深化機制（理論綜合及專案操作化）
| 模型 | 因果機制 | 反證 |
|---|---|---|
| 顧客創造 | 理解顧客認定價值→提供成果→採用與持續交易 | 顧客不採用或成果無改善 |
| 有效性 | 聚焦對組織成果有貢獻的工作→減少資源分散 | 活動增加但成果不變 |
| 時間管理 | 記錄時間→移除低貢獻活動→集中關鍵工作 | 釋放時間未轉成成果 |
| 目標管理與自我控制 | 共同目標、權限、資源、回饋→自主修正 | 指標達標但整體成果受損 |
| 有效決策 | 定義問題與必要條件→選擇→執行→回饋 | 假設失效或責任不清 |
| 系統化創新 | 觀察變化與不一致→形成機會假設→驗證 | 需求或可行性不足 |
| 知識工作 | 明確任務、品質與自主責任→提高貢獻 | 產量提升但品質下降 |
創新框架另參考 Innovation and Entrepreneurship（書目待核）；不將專案表格視為原作者公式。

## 4. 輸入契約
| 欄位 | 型別 | 必要性 | 來源及缺失處理 |
|---|---|---|---|
| customer_identity | object/string | 必要 | 客戶訪談或公開證據；記錄日期、範圍，缺失標 UNKNOWN 並限制結論 |
| business_purpose | object/string | 必要 | 客戶訪談或公開證據；記錄日期、範圍，缺失標 UNKNOWN 並限制結論 |
| management_objectives | object/string | 必要 | 客戶訪談或公開證據；記錄日期、範圍，缺失標 UNKNOWN 並限制結論 |
選填 evidence_ledger、constraints；資料時效依任務判定，無固定有效期。

customer_identity：物件，含 legal_entity、business_unit、end_customer；business_purpose：物件，含 stated_purpose、customer_outcome、evidence_ids；management_objectives：陣列，含 objective_id、metric、baseline、target、period、owner、authority、resources。基準與目標須同單位、同統計口徑；未知值保留null。選填 time_log、decision_constraints、innovation_signals；資料時效以最近管理層確認及報告期為準。

## 5. 分析 SOP 與決策規則
1. 確認企業目的、顧客與其認定價值。記錄輸入證據、產出主張及缺口；缺乏支持則 conditional。
2. 區分客戶對其市場的成果與我方銷售目標。記錄輸入證據、產出主張及缺口；缺乏支持則 conditional。
3. 找出管理目標及資源限制，核對決策者。記錄輸入證據、產出主張及缺口；缺乏支持則 conditional。
4. 依貢獻及可行性排序，建立成果指標、責任與期限。記錄輸入證據、產出主張及缺口；缺乏支持則 conditional。
5. 設定回饋與停止條件，交接 KAM 與行動計畫。記錄輸入證據、產出主張及缺口；缺乏支持則 conditional。
停止：身份或範圍無法辨識則 blocked；不可驗證承諾轉人工審查。無經驗校準權重，不製造精確分數。

### 子路徑
顧客價值：分離我方、直接客戶、最終顧客的成果與利益；若只有我方營收目標，不得冒稱客戶價值。
有效性：列活動、時間、預期貢獻及替代用途；先排除不合法或不可行事項，再依成果重要性、可行性、資源與證據定性排序；不得虛構權重。
目標管理：共同確認成果、基準、目標、期限、責任人、權限及資源；缺任一關鍵條件則conditional。設定領先與落後指標，防止單一KPI誘發反效果。
決策：辨識反覆性或例外問題，定義必要條件，比較維持現狀及替代方案；確認責任與回饋，若必要條件不符則不放行。
創新：從意外結果、不一致、流程需求、產業變化、人口變化、認知變化及新知識建立機會假設；以客戶行為與經濟性驗證，不把訊號當訂單。
衡量：錯誤率=錯誤件數/總件數，分母零或未知則null；改善幅度須同口徑比較。目標達成不等於因果歸因，須檢查其他變化。

## 6. B2B 顧問式銷售應用
適用 S1、S4、S6。訪談：誰是最終顧客？管理層如何衡量成果？哪些活動消耗資源但沒有貢獻？ 以交易、訪談、試點證據核對；反問何種證據會否定假設。將結果交接相關模型，不取代技術或商務審查。

管理層訪談：最重要的三項成果是什麼？誰是成果受益者？哪些工作應停止？若不採用本方案會怎樣？誰有資源與決策權？何種證據會使目標改變？S1建立企業目的與顧客成果假設；S4分離客戶價值與我方帳戶價值；S6輸出成果導向行動及回饋節點。

## 7. 輸出契約
- customer_value_hypotheses: array<object>；每項含 claim_id、statement、status、evidence_ids、confidence、next_action。
- effectiveness_priorities: array<object>；每項含 claim_id、statement、status、evidence_ids、confidence、next_action。
- objective_action_plan: array<object>；每項含 claim_id、statement、status、evidence_ids、confidence、next_action。
階段封裝遵循 AGENTS：stage_id, inputs, findings, evidence_ids, assumptions, unknowns, next_actions, gate_status。最小示例（虛構）：{"stage_id":"S1","inputs":{},"findings":[{"claim_id":"demo-1","statement":"待訪談驗證","status":"HYPOTHESIS","evidence_ids":[],"confidence":"low","next_action":"訪談"}],"evidence_ids":[],"assumptions":[],"unknowns":["必要輸入"],"next_actions":[{"owner":"業務","due_date":"待確認","acceptance":"取得訪談紀錄"}],"gate_status":"conditional"}。

customer_value_hypotheses 增加 beneficiary、outcome、baseline、evidence_ids；effectiveness_priorities 增加 activity、contribution、resource_need、tradeoff、priority_reason；objective_action_plan 增加 objective_id、metric、unit、baseline、target、owner、authority、resources、due_date、review_date、stop_condition。未知不填造；活動指標與成果指標分開。

## 8. 協作與衝突
- business-model-canvas：交接本模組輸出與證據 ID；依其輸入契約補資料。
- key-account-management：交接本模組輸出與證據 ID；依其輸入契約補資料。
- barbara-minto：交接本模組輸出與證據 ID；依其輸入契約補資料。
衝突依證據、適用情境與客戶目標裁決；無法裁決保留分支。

BMC 接收顧客成果與價值創造假設；KAM 接收管理目標、責任及資源限制，不能將戰略價值當成交機率；Minto 接收已驗證成果、決策與行動；MEDDPICC為可選下游，核對經濟買方。TOC可辨識限制，Drucker判斷解除限制是否有助於組織目的；若局部效率與整體成果衝突，優先檢查整體成果及必要條件。

## 9. 限制、紅旗與失效模式
企業目的及管理目標未確認時不得冒稱管理層意圖；不得以單一財務指標代替顧客價值。 不將推論當事實；不以知名度取代證據。

紅旗：活動量冒充成果、以營收替代顧客價值、無權限責任人、KPI局部最佳化、無基準改善率、把管理層公開願景當已批准預算。若目標互相衝突，列取捨並請決策者確認。

## 10. 案例與反例
正例：虛構：物流客戶目標是降低錯送率，供應商以可驗證錯送改善而非拜訪次數設計試點。
反例：虛構：業務以提案數量當成客戶成果，沒有採用或品質改善；重新定義目標。
驗收預期：正例保留證據與驗證行動；反例拒絕不成立推論。案例為虛構，尚未獨立實測。
### 深化：顧客、貢獻與目標
企業目的與利潤條件須區分：創造顧客是企業目的，盈利是持續經營的重要條件，而非以營收替代顧客價值。分析時區分我方、直接採購客戶及其最終顧客；各自的成果、責任與利益可能不同。管理有效性著重做對有貢獻的事，效率則著重資源使用；兩者不能互相替代。
目標管理與自我控制：從組織目的推導可觀察成果，與責任人確認目標、權限、資源及回饋。避免將目標管理簡化為由上而下的 KPI 配額。有效決策需界定問題是否反覆發生、必要條件、可接受方案及執行責任；透過結果回饋修正。以上為原理的專案應用，不宣稱 Drucker 提供此固定表格。
### 決策表
| 訊號 | 判斷 | 下一步 |
|---|---|---|
| 客戶成果及基準可確認 | 可建立貢獻假設 | 定義試點成果 |
| 僅有我方銷售目標 | 不代表客戶價值 | 訪談管理層 |
| 指標有責任人但無資源 | 執行條件不足 | 確認權限及預算 |
| 活動增加而成果無改善 | 有效性未證實 | 停止或調整 |
### 模擬案例深化
虛構：物流商每月錯送100件，管理層希望降低至70件，基準與目標均待客戶確認。供應商提出掃描流程試點，先固定訂單量、品類及統計期間，以每千單錯送率比較，避免因業務量下降誤判改善。責任人為營運主管（假設），兩週後檢查流程採用與資料品質；若錯送率不降，調查原因而非以培訓場次宣稱成功。交接 KAM 的客戶戰略價值、MEDDPICC 的經濟買方與決策流程、Minto 的成果敘事。客戶成果與我方毛利、資源投入須分開評估。

### 回歸向量（虛構，待實測）
| ID | 輸入 | 預期 |
|---|---|---|
| D01 | 法人不明 | blocked |
| D02 | 只有我方營收目標 | 客戶價值未知 |
| D03 | 目標有責任人但無資源 | conditional |
| D04 | 拜訪增加、成果不變 | 不宣稱有效 |
| D05 | 10錯誤/1000件 | 錯誤率1% |
| D06 | 分母0 | 未知 |
| D07 | 必要條件不符 | 不放行 |
| D08 | 成果改善但同時更換流程 | 不直接歸因 |
| D09 | 創新訊號無採用證據 | 機會假設 |

## 11. Agent 調用指令
確認觸發及排除條件；讀取輸入契約，執行第5節，依第7節輸出，使用 evidence-policy，執行反證檢查。缺失輸入標未知，不假裝調用其他模組。
## 12. 來源與版本
SRC-1：Drucker, The Practice of Management, Harper & Brothers, 1954; The Effective Executive, Harper & Row, 1967。書目依既有知識整理；本輪未取得原文逐章核對，不提供未核實頁碼。支持第2節核心命題；SOP 為專案延伸。版本 0.2.0 draft。

補充待驗證書目：Drucker, Innovation and Entrepreneurship, Harper & Row, 1985；Management: Tasks, Responsibilities, Practices, Harper & Row, 1973。未於本輪完成來源交叉驗證；操作化規則屬專案延伸。

## 13. L5 驗收
- [x] 原始思想與專案延伸區分
- [x] 輸入輸出、SOP、正反案例及協作規則已撰寫
- [ ] 核心思想交叉驗證及獨立案例測試（全文非強制；延後升級）
- [ ] Router / Index 整合驗收
- [ ] 獨立審查；不得標 stable


- [x] 決策機制、契約及回歸向量深化
- [ ] 完整L5驗收延後統一升級；維持draft

v0.3.0：內容深化，未宣稱測試通過。

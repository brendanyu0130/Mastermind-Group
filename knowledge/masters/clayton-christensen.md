---
id: "clayton-christensen"
name: "克雷頓・克里斯汀生"
name_en: "Clayton Christensen"
type: "master"
version: "0.2.0"
status: "draft"
language: "zh-TW"
maturity_target: "L5"
domains: ["B2B","strategy"]
tags: ["clayton-christensen"]
use_cases: ["JTBD 研究特定情境中顧客尋求的進展，含功能、社會與情緒面向。破壞式創新是由低階或新市場立足、逐步向主流市場演進的過程，不等於任何突破性技術。"]
triggers: ["buyer_context"]
exclusions: ["只有功能清單而無選擇情境時，JTBD 僅可列訪談假設；無演進證據不判定已發生破壞。"]
required_inputs: ["buyer_context","current_alternatives","observed_behavior"]
optional_inputs: ["evidence_ledger","constraints"]
outputs: ["job_hypotheses","switching_barriers","innovation_classification","validation_plan"]
workflow_stages: ["S2","S3","S5"]
complementary_models: ["technology-roadmapping","spin-selling","value-proposition-canvas"]
conflicting_models: []
source_refs: ["SRC-1"]
reviewed_at: null
---
# 克雷頓・克里斯汀生｜Clayton Christensen
## 1. 執行摘要
JTBD 研究特定情境中顧客尋求的進展，含功能、社會與情緒面向。破壞式創新是由低階或新市場立足、逐步向主流市場演進的過程，不等於任何突破性技術。
情境與期望進展形成選擇；現行替代、習慣、轉換成本限制採用。破壞分類須檢查初始客群、商業模式及演進證據，不能由價格低或技術新直接判定。
最低輸入：buyer_context、current_alternatives、observed_behavior。依第5節執行；缺失則輸出假設與驗證問題，不做確定性承諾。輸出 job_hypotheses、switching_barriers、innovation_classification、validation_plan。
## 2. 原始思想與源流
JTBD 研究特定情境中顧客尋求的進展，含功能、社會與情緒面向。破壞式創新是由低階或新市場立足、逐步向主流市場演進的過程，不等於任何突破性技術。 [SRC-1]。下列 B2B SOP、欄位及放行規則為本專案延伸，非作者原始程序。
## 3. 思維模型與因果機制
情境與期望進展形成選擇；現行替代、習慣、轉換成本限制採用。破壞分類須檢查初始客群、商業模式及演進證據，不能由價格低或技術新直接判定。 反證：若訪談、交易或試點資料與假設不符，修訂或撤回主張。
## 4. 輸入契約
| 欄位 | 型別 | 必要性 | 來源及缺失處理 |
|---|---|---|---|
| buyer_context | object/string | 必要 | 客戶訪談或公開證據；記錄日期、範圍，缺失標 UNKNOWN 並限制結論 |
| current_alternatives | object/string | 必要 | 客戶訪談或公開證據；記錄日期、範圍，缺失標 UNKNOWN 並限制結論 |
| observed_behavior | object/string | 必要 | 客戶訪談或公開證據；記錄日期、範圍，缺失標 UNKNOWN 並限制結論 |
選填 evidence_ledger、constraints；資料時效依任務判定，無固定有效期。
## 5. 分析 SOP 與決策規則
1. 重建最近一次採購或不採購的情境。記錄輸入證據、產出主張及缺口；缺乏支持則 conditional。
2. 辨識期望進展及替代方案，分離需求與產品功能。記錄輸入證據、產出主張及缺口；缺乏支持則 conditional。
3. 核對轉換阻力及決策角色，建立可反證 job 假設。記錄輸入證據、產出主張及缺口；缺乏支持則 conditional。
4. 獨立檢查低階或新市場立足與向上演進證據；不足標未知。記錄輸入證據、產出主張及缺口；缺乏支持則 conditional。
5. 設計小規模驗證，交接需求與採用條件。記錄輸入證據、產出主張及缺口；缺乏支持則 conditional。
停止：身份或範圍無法辨識則 blocked；不可驗證承諾轉人工審查。無經驗校準權重，不製造精確分數。
## 6. B2B 顧問式銷售應用
適用 S2、S3、S5。訪談：上次何時開始尋找替代方案？不改變會如何？誰反對轉換，原因為何？ 以交易、訪談、試點證據核對；反問何種證據會否定假設。將結果交接相關模型，不取代技術或商務審查。
## 7. 輸出契約
- job_hypotheses: array<object>；每項含 claim_id、statement、status、evidence_ids、confidence、next_action。
- switching_barriers: array<object>；每項含 claim_id、statement、status、evidence_ids、confidence、next_action。
- innovation_classification: array<object>；每項含 claim_id、statement、status、evidence_ids、confidence、next_action。
- validation_plan: array<object>；每項含 claim_id、statement、status、evidence_ids、confidence、next_action。
階段封裝遵循 AGENTS：stage_id, inputs, findings, evidence_ids, assumptions, unknowns, next_actions, gate_status。最小示例（虛構）：{"stage_id":"S2","inputs":{},"findings":[{"claim_id":"demo-1","statement":"待訪談驗證","status":"HYPOTHESIS","evidence_ids":[],"confidence":"low","next_action":"訪談"}],"evidence_ids":[],"assumptions":[],"unknowns":["必要輸入"],"next_actions":[{"owner":"業務","due_date":"待確認","acceptance":"取得訪談紀錄"}],"gate_status":"conditional"}。
## 8. 協作與衝突
- technology-roadmapping：交接本模組輸出與證據 ID；依其輸入契約補資料。
- spin-selling：交接本模組輸出與證據 ID；依其輸入契約補資料。
- value-proposition-canvas：交接本模組輸出與證據 ID；依其輸入契約補資料。
衝突依證據、適用情境與客戶目標裁決；無法裁決保留分支。
## 9. 限制、紅旗與失效模式
只有功能清單而無選擇情境時，JTBD 僅可列訪談假設；無演進證據不判定已發生破壞。 不將推論當事實；不以知名度取代證據。
## 10. 案例與反例
正例：虛構：小型工廠無力導入完整系統，採用簡化服務完成合規紀錄；驗證新市場立足，但尚不宣稱已破壞主流。
反例：虛構：高價高性能設備直接服務主流高階客戶；不得因技術新穎稱為破壞式創新。
驗收預期：正例保留證據與驗證行動；反例拒絕不成立推論。案例為虛構，尚未獨立實測。
### 深化：兩條理論路徑
JTBD 與破壞式創新分開執行。JTBD 的分析單位是特定情境下的進展，不是產品、人口分類或功能清單。重建觸發事件、搜尋、比較、採購、不採購與使用後結果；辨識功能、社會、情緒面向。以真實行為核對口述偏好，避免將所有需求歸為單一 job。推力、吸引力、焦慮及習慣可作後續實務分析框架，不冒稱原始理論唯一公式。
破壞式創新須有低階立足（既有供應商過度服務的客群）或新市場立足（原非消費者），以及可持續的商業模式與向主流演進的證據。持續性創新可非常先進，並不等於破壞。低價、快速成長、技術新穎都不是充分條件。若只有立足證據，標示候選路徑而非已發生破壞。參考 Christensen, Raynor, McDonald, What Is Disruptive Innovation?, Harvard Business Review, 2015（書目待原文核對）。
### 決策表
| 訊號 | 判斷 | 下一步 |
|---|---|---|
| 有最近一次選擇的具體情境 | job 假設可建立 | 核對替代與結果 |
| 只有願望或功能清單 | job 未驗證 | 訪談實際選擇 |
| 非消費者開始採用簡化服務 | 新市場立足候選 | 驗證經濟性與演進 |
| 直接服務高階主流 | 不足以判定破壞 | 檢查持續性創新 |
### 模擬案例深化
虛構：小工廠原以紙本完成稽核，因專職人員不足而拒絕昂貴系統。簡化服務以低導入成本提供合規紀錄。訪談最近稽核、失敗成本、採購批准及資料移轉疑慮；試點以紀錄完整率、工時及續用意願驗證。若採用者其實均為原高階系統客戶且追求更高性能，撤回新市場立足假設。交接 TRM 的需求時窗與能力缺口、SPIN 的影響問題、VPC 的需求與障礙；不得由 job 直接推導支付意願或技術可行性。

## 11. Agent 調用指令
確認觸發及排除條件；讀取輸入契約，執行第5節，依第7節輸出，使用 evidence-policy，執行反證檢查。缺失輸入標未知，不假裝調用其他模組。
## 12. 來源與版本
SRC-1：Christensen, The Innovator’s Dilemma, Harvard Business School Press, 1997; Christensen et al., Competing Against Luck, HarperBusiness, 2016。書目依既有知識整理；本輪未取得原文逐章核對，不提供未核實頁碼。支持第2節核心命題；SOP 為專案延伸。版本 0.2.0 draft。
## 13. L5 驗收
- [x] 原始思想與專案延伸區分
- [x] 輸入輸出、SOP、正反案例及協作規則已撰寫
- [ ] 原文核對及獨立案例測試
- [ ] Router / Index 整合驗收
- [ ] 獨立審查；不得標 stable


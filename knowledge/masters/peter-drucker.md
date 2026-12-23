---
id: "peter-drucker"
name: "彼得・杜拉克"
name_en: "Peter Drucker"
type: "master"
version: "0.1.0"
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
## 4. 輸入契約
| 欄位 | 型別 | 必要性 | 來源及缺失處理 |
|---|---|---|---|
| customer_identity | object/string | 必要 | 客戶訪談或公開證據；記錄日期、範圍，缺失標 UNKNOWN 並限制結論 |
| business_purpose | object/string | 必要 | 客戶訪談或公開證據；記錄日期、範圍，缺失標 UNKNOWN 並限制結論 |
| management_objectives | object/string | 必要 | 客戶訪談或公開證據；記錄日期、範圍，缺失標 UNKNOWN 並限制結論 |
選填 evidence_ledger、constraints；資料時效依任務判定，無固定有效期。
## 5. 分析 SOP 與決策規則
1. 確認企業目的、顧客與其認定價值。記錄輸入證據、產出主張及缺口；缺乏支持則 conditional。
2. 區分客戶對其市場的成果與我方銷售目標。記錄輸入證據、產出主張及缺口；缺乏支持則 conditional。
3. 找出管理目標及資源限制，核對決策者。記錄輸入證據、產出主張及缺口；缺乏支持則 conditional。
4. 依貢獻及可行性排序，建立成果指標、責任與期限。記錄輸入證據、產出主張及缺口；缺乏支持則 conditional。
5. 設定回饋與停止條件，交接 KAM 與行動計畫。記錄輸入證據、產出主張及缺口；缺乏支持則 conditional。
停止：身份或範圍無法辨識則 blocked；不可驗證承諾轉人工審查。無經驗校準權重，不製造精確分數。
## 6. B2B 顧問式銷售應用
適用 S1、S4、S6。訪談：誰是最終顧客？管理層如何衡量成果？哪些活動消耗資源但沒有貢獻？ 以交易、訪談、試點證據核對；反問何種證據會否定假設。將結果交接相關模型，不取代技術或商務審查。
## 7. 輸出契約
- customer_value_hypotheses: array<object>；每項含 claim_id、statement、status、evidence_ids、confidence、next_action。
- effectiveness_priorities: array<object>；每項含 claim_id、statement、status、evidence_ids、confidence、next_action。
- objective_action_plan: array<object>；每項含 claim_id、statement、status、evidence_ids、confidence、next_action。
階段封裝遵循 AGENTS：stage_id, inputs, findings, evidence_ids, assumptions, unknowns, next_actions, gate_status。最小示例（虛構）：{"stage_id":"S1","inputs":{},"findings":[{"claim_id":"demo-1","statement":"待訪談驗證","status":"HYPOTHESIS","evidence_ids":[],"confidence":"low","next_action":"訪談"}],"evidence_ids":[],"assumptions":[],"unknowns":["必要輸入"],"next_actions":[{"owner":"業務","due_date":"待確認","acceptance":"取得訪談紀錄"}],"gate_status":"conditional"}。
## 8. 協作與衝突
- business-model-canvas：交接本模組輸出與證據 ID；依其輸入契約補資料。
- key-account-management：交接本模組輸出與證據 ID；依其輸入契約補資料。
- barbara-minto：交接本模組輸出與證據 ID；依其輸入契約補資料。
衝突依證據、適用情境與客戶目標裁決；無法裁決保留分支。
## 9. 限制、紅旗與失效模式
企業目的及管理目標未確認時不得冒稱管理層意圖；不得以單一財務指標代替顧客價值。 不將推論當事實；不以知名度取代證據。
## 10. 案例與反例
正例：虛構：物流客戶目標是降低錯送率，供應商以可驗證錯送改善而非拜訪次數設計試點。
反例：虛構：業務以提案數量當成客戶成果，沒有採用或品質改善；重新定義目標。
驗收預期：正例保留證據與驗證行動；反例拒絕不成立推論。案例為虛構，尚未獨立實測。
## 11. Agent 調用指令
確認觸發及排除條件；讀取輸入契約，執行第5節，依第7節輸出，使用 evidence-policy，執行反證檢查。缺失輸入標未知，不假裝調用其他模組。
## 12. 來源與版本
SRC-1：Drucker, The Practice of Management, Harper & Brothers, 1954; The Effective Executive, Harper & Row, 1967。書目依既有知識整理；本輪未取得原文逐章核對，不提供未核實頁碼。支持第2節核心命題；SOP 為專案延伸。版本 0.1.0 draft。
## 13. L5 驗收
- [x] 原始思想與專案延伸區分
- [x] 輸入輸出、SOP、正反案例及協作規則已撰寫
- [ ] 原文核對及獨立案例測試
- [ ] Router / Index 整合驗收
- [ ] 獨立審查；不得標 stable

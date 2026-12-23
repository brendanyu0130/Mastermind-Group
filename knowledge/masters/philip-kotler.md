---
id: "philip-kotler"
name: "菲利普・科特勒"
name_en: "Philip Kotler"
type: "master"
version: "0.2.0"
status: "draft"
language: "zh-TW"
maturity_target: "L5"
domains: ["B2B","strategy"]
tags: ["philip-kotler"]
use_cases: ["STP 將異質市場區隔、選擇目標並建立相對定位；行銷組合協調產品、價格、通路、推廣。B2B 須區分採購組織、使用者與決策角色。"]
triggers: ["market_scope"]
exclusions: ["無法辨識市場或採購單位；不得以人口分類直接推定企業需求。"]
required_inputs: ["market_scope","buyer_segments","offer_capabilities"]
optional_inputs: ["evidence_ledger","constraints"]
outputs: ["segment_hypotheses","target_priority","positioning","marketing_mix"]
workflow_stages: ["S1","S2","S5"]
complementary_models: ["business-model-canvas","michael-porter","value-proposition-canvas"]
conflicting_models: []
source_refs: ["SRC-1"]
reviewed_at: null
---
# 菲利普・科特勒｜Philip Kotler
## 1. 執行摘要
STP 將異質市場區隔、選擇目標並建立相對定位；行銷組合協調產品、價格、通路、推廣。B2B 須區分採購組織、使用者與決策角色。
區隔變數為用途、採購條件、價值需求；若區隔不能預測需求差異或無法觸及，則重分。定位須以可驗證差異對照替代方案。
最低輸入：market_scope、buyer_segments、offer_capabilities。依第5節執行；缺失則輸出假設與驗證問題，不做確定性承諾。輸出 segment_hypotheses、target_priority、positioning、marketing_mix。
## 2. 原始思想與源流
STP 將異質市場區隔、選擇目標並建立相對定位；行銷組合協調產品、價格、通路、推廣。B2B 須區分採購組織、使用者與決策角色。 [SRC-1]。下列 B2B SOP、欄位及放行規則為本專案延伸，非作者原始程序。
## 3. 思維模型與因果機制
區隔變數為用途、採購條件、價值需求；若區隔不能預測需求差異或無法觸及，則重分。定位須以可驗證差異對照替代方案。 反證：若訪談、交易或試點資料與假設不符，修訂或撤回主張。
## 4. 輸入契約
| 欄位 | 型別 | 必要性 | 來源及缺失處理 |
|---|---|---|---|
| market_scope | object/string | 必要 | 客戶訪談或公開證據；記錄日期、範圍，缺失標 UNKNOWN 並限制結論 |
| buyer_segments | object/string | 必要 | 客戶訪談或公開證據；記錄日期、範圍，缺失標 UNKNOWN 並限制結論 |
| offer_capabilities | object/string | 必要 | 客戶訪談或公開證據；記錄日期、範圍，缺失標 UNKNOWN 並限制結論 |
選填 evidence_ledger、constraints；資料時效依任務判定，無固定有效期。
## 5. 分析 SOP 與決策規則
1. 界定市場與採購單位，列出替代方案。記錄輸入證據、產出主張及缺口；缺乏支持則 conditional。
2. 依需求及採購行為建立區隔假設，核對可辨識、可觸及及可服務性。記錄輸入證據、產出主張及缺口；缺乏支持則 conditional。
3. 比較區隔價值、能力適配及競爭，選擇目標；未知不評分。記錄輸入證據、產出主張及缺口；缺乏支持則 conditional。
4. 建立目標角色、需求、差異與證據的定位句。記錄輸入證據、產出主張及缺口；缺乏支持則 conditional。
5. 檢查產品、價格、通路及推廣是否一致，設計驗證。記錄輸入證據、產出主張及缺口；缺乏支持則 conditional。
停止：身份或範圍無法辨識則 blocked；不可驗證承諾轉人工審查。無經驗校準權重，不製造精確分數。
## 6. B2B 顧問式銷售應用
適用 S1、S2、S5。訪談：不同客群採購標準有何差異？目前替代方案為何？哪些差異願意付費？ 以交易、訪談、試點證據核對；反問何種證據會否定假設。將結果交接相關模型，不取代技術或商務審查。
## 7. 輸出契約
- segment_hypotheses: array<object>；每項含 claim_id、statement、status、evidence_ids、confidence、next_action。
- target_priority: array<object>；每項含 claim_id、statement、status、evidence_ids、confidence、next_action。
- positioning: array<object>；每項含 claim_id、statement、status、evidence_ids、confidence、next_action。
- marketing_mix: array<object>；每項含 claim_id、statement、status、evidence_ids、confidence、next_action。
階段封裝遵循 AGENTS：stage_id, inputs, findings, evidence_ids, assumptions, unknowns, next_actions, gate_status。最小示例（虛構）：{"stage_id":"S1","inputs":{},"findings":[{"claim_id":"demo-1","statement":"待訪談驗證","status":"HYPOTHESIS","evidence_ids":[],"confidence":"low","next_action":"訪談"}],"evidence_ids":[],"assumptions":[],"unknowns":["必要輸入"],"next_actions":[{"owner":"業務","due_date":"待確認","acceptance":"取得訪談紀錄"}],"gate_status":"conditional"}。
## 8. 協作與衝突
- business-model-canvas：交接本模組輸出與證據 ID；依其輸入契約補資料。
- michael-porter：交接本模組輸出與證據 ID；依其輸入契約補資料。
- value-proposition-canvas：交接本模組輸出與證據 ID；依其輸入契約補資料。
衝突依證據、適用情境與客戶目標裁決；無法裁決保留分支。
## 9. 限制、紅旗與失效模式
無法辨識市場或採購單位；不得以人口分類直接推定企業需求。 不將推論當事實；不以知名度取代證據。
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

## 11. Agent 調用指令
確認觸發及排除條件；讀取輸入契約，執行第5節，依第7節輸出，使用 evidence-policy，執行反證檢查。缺失輸入標未知，不假裝調用其他模組。
## 12. 來源與版本
SRC-1：Kotler, Keller, Chernev, Marketing Management, 16th ed., Pearson, 2022。書目依既有知識整理；本輪未取得原文逐章核對，不提供未核實頁碼。支持第2節核心命題；SOP 為專案延伸。版本 0.2.0 draft。
## 13. L5 驗收
- [x] 原始思想與專案延伸區分
- [x] 輸入輸出、SOP、正反案例及協作規則已撰寫
- [ ] 原文核對及獨立案例測試
- [ ] Router / Index 整合驗收
- [ ] 獨立審查；不得標 stable


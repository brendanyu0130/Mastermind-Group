---
id: "clayton-christensen"
name: "克雷頓・克里斯汀生"
name_en: "Clayton Christensen"
type: "master"
version: "0.3.0"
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

### 深化機制（理論綜合及專案操作化）
| 模型 | 因果機制 | 反證 |
|---|---|---|
| JTBD | 情境觸發→尋求進展→比較替代→選擇→使用結果 | 同情境下選擇由其他因素解釋 |
| 轉換力量 | 現狀推力、新方案吸引力與習慣、焦慮相互作用 | 障礙移除仍無採用 |
| 非消費 | 資源、技能、時間或可達性限制使需求無法實現 | 原本已購買同等服務 |
| 低階立足 | 過度服務客群接受較簡化方案，成本結構支持盈利 | 初期客戶皆追求高性能 |
| 資源流程價值觀 | 組織能力與資源配置準則可能限制新模式 | 現有組織已能持續支持新模式 |
| 向上演進 | 初始立足後改善性能並進入主流 | 無主流採用或經濟性證據 |
四種轉換力量為相關實務框架，不宣稱Christensen首創。組織能力框架參考 The Innovator's Solution（書目待交叉驗證）。

## 4. 輸入契約
| 欄位 | 型別 | 必要性 | 來源及缺失處理 |
|---|---|---|---|
| buyer_context | object/string | 必要 | 客戶訪談或公開證據；記錄日期、範圍，缺失標 UNKNOWN 並限制結論 |
| current_alternatives | object/string | 必要 | 客戶訪談或公開證據；記錄日期、範圍，缺失標 UNKNOWN 並限制結論 |
| observed_behavior | object/string | 必要 | 客戶訪談或公開證據；記錄日期、範圍，缺失標 UNKNOWN 並限制結論 |
選填 evidence_ledger、constraints；資料時效依任務判定，無固定有效期。

buyer_context：物件，含 actor、trigger、occasion、desired_progress、decision_date；current_alternatives：陣列，含 alternative_id、cost、usage、nonconsumption；observed_behavior：陣列，含 event、date、actor、evidence_id、outcome。成本須同幣別及期間。創新分類選填 initial_segment、incumbent_offer、unit_economics、trajectory；缺失不判定破壞。訪談需記錄實際事件日期及角色，不以意向代替行為。

## 5. 分析 SOP 與決策規則
1. 重建最近一次採購或不採購的情境。記錄輸入證據、產出主張及缺口；缺乏支持則 conditional。
2. 辨識期望進展及替代方案，分離需求與產品功能。記錄輸入證據、產出主張及缺口；缺乏支持則 conditional。
3. 核對轉換阻力及決策角色，建立可反證 job 假設。記錄輸入證據、產出主張及缺口；缺乏支持則 conditional。
4. 獨立檢查低階或新市場立足與向上演進證據；不足標未知。記錄輸入證據、產出主張及缺口；缺乏支持則 conditional。
5. 設計小規模驗證，交接需求與採用條件。記錄輸入證據、產出主張及缺口；缺乏支持則 conditional。
停止：身份或範圍無法辨識則 blocked；不可驗證承諾轉人工審查。無經驗校準權重，不製造精確分數。

### 雙路徑執行
JTBD：先重建最近一次真實選擇時間線；若無事件則僅列訪談假設。按角色拆分功能、社會、情緒進展，列現狀、不採購、自製及競品。以行為核對轉換阻力，輸出「當…情境，希望…進展，以便…成果」。每項假設指定可否證觀察、責任與期限。不得將產品規格寫成job。
創新分類：先確認初始客群與既有供應商服務程度；非消費或過度服務均無證據時，不判定破壞。具立足證據但無經濟性或主流演進證據時標候選；完整證據才支持破壞路徑。若直接以更高性能服務主流，優先檢查持續性創新。兩路徑獨立，JTBD成立不代表破壞成立。
試點：固定比較基準、採用條件、觀察期間及成功門檻；以實際採用、成果、續用及單位經濟性檢驗。缺少合規或工程批准不得上市。

## 6. B2B 顧問式銷售應用
適用 S2、S3、S5。訪談：上次何時開始尋找替代方案？不改變會如何？誰反對轉換，原因為何？ 以交易、訪談、試點證據核對；反問何種證據會否定假設。將結果交接相關模型，不取代技術或商務審查。

訪談腳本：第一次察覺問題時發生什麼？當時如何解決？比較過哪些方案？誰批准或否決？最後實際使用結果如何？若未購買，資源或流程障礙是什麼？避免問「是否喜歡本產品」。S2將進展轉成需求時窗而非指定技術；S3將阻力轉成可驗證痛點；S5比較現狀與方案並設計試點。

## 7. 輸出契約
- job_hypotheses: array<object>；每項含 claim_id、statement、status、evidence_ids、confidence、next_action。
- switching_barriers: array<object>；每項含 claim_id、statement、status、evidence_ids、confidence、next_action。
- innovation_classification: array<object>；每項含 claim_id、statement、status、evidence_ids、confidence、next_action。
- validation_plan: array<object>；每項含 claim_id、statement、status、evidence_ids、confidence、next_action。
階段封裝遵循 AGENTS：stage_id, inputs, findings, evidence_ids, assumptions, unknowns, next_actions, gate_status。最小示例（虛構）：{"stage_id":"S2","inputs":{},"findings":[{"claim_id":"demo-1","statement":"待訪談驗證","status":"HYPOTHESIS","evidence_ids":[],"confidence":"low","next_action":"訪談"}],"evidence_ids":[],"assumptions":[],"unknowns":["必要輸入"],"next_actions":[{"owner":"業務","due_date":"待確認","acceptance":"取得訪談紀錄"}],"gate_status":"conditional"}。

job_hypotheses 增加 job_id、actor、context、progress、alternative_ids、falsifier；switching_barriers 增加 job_id、barrier_type、observed_event、mitigation；innovation_classification 增加 entry_type（low_end/new_market/sustaining/unknown）、trajectory_evidence、economic_evidence、classification_status；validation_plan 增加 job_id、baseline、metric、threshold、owner、due_date、stop_condition。未知值用null；不得虛構支付意願。

## 8. 協作與衝突
- technology-roadmapping：交接本模組輸出與證據 ID；依其輸入契約補資料。
- spin-selling：交接本模組輸出與證據 ID；依其輸入契約補資料。
- value-proposition-canvas：交接本模組輸出與證據 ID；依其輸入契約補資料。
衝突依證據、適用情境與客戶目標裁決；無法裁決保留分支。

TRM 接收 job_id、需求時窗及能力缺口，回傳技術限制；SPIN 接收情境與阻力，回傳訪談證據；VPC 接收進展、替代及障礙，回傳價值主張假設。Kotler區隔以市場需求差異為單位，JTBD以選擇情境為單位；同一區隔可有多個job，不強制一對一。若技術不可行，保留job但撤回方案。

## 9. 限制、紅旗與失效模式
只有功能清單而無選擇情境時，JTBD 僅可列訪談假設；無演進證據不判定已發生破壞。 不將推論當事實；不以知名度取代證據。

紅旗：把低價等同破壞、把技術新穎等同破壞、把人口特徵等同job、把受訪者願望等同採購、忽略不採購、自製與組織阻力。不得由採用意向推導市場規模或營收。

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

### 回歸向量（虛構，待實測）
| ID | 輸入 | 預期 |
|---|---|---|
| C01 | 無實際選擇事件 | job僅假設 |
| C02 | 有事件與替代證據 | 可建立job候選 |
| C03 | 只有低價 | 不判定破壞 |
| C04 | 非消費者採用、無演進 | 新市場候選 |
| C05 | 高性能直接服務主流 | 檢查持續性創新 |
| C06 | 過度服務、低階立足、經濟性與演進均有證據 | 支持低階破壞路徑 |
| C07 | 試點無採用且阻力未解 | 不放行 |
| C08 | 需求成立但技術不合規 | 保留需求、停止方案 |

## 11. Agent 調用指令
確認觸發及排除條件；讀取輸入契約，執行第5節，依第7節輸出，使用 evidence-policy，執行反證檢查。缺失輸入標未知，不假裝調用其他模組。
## 12. 來源與版本
SRC-1：Christensen, The Innovator’s Dilemma, Harvard Business School Press, 1997; Christensen et al., Competing Against Luck, HarperBusiness, 2016。書目依既有知識整理；本輪未取得原文逐章核對，不提供未核實頁碼。支持第2節核心命題；SOP 為專案延伸。版本 0.2.0 draft。

補充待驗證書目：Christensen, Raynor, The Innovator's Solution, Harvard Business School Press, 2003；Christensen, Raynor, McDonald, What Is Disruptive Innovation?, HBR, 2015。未於本輪查核全文或來源交叉驗證；上述機制與操作欄位為理論綜合及專案延伸。

## 13. L5 驗收
- [x] 原始思想與專案延伸區分
- [x] 輸入輸出、SOP、正反案例及協作規則已撰寫
- [ ] 核心思想交叉驗證及獨立案例測試（全文非強制；延後升級）
- [ ] Router / Index 整合驗收
- [ ] 獨立審查；不得標 stable


- [x] 決策機制、契約及回歸向量深化
- [ ] 完整L5驗收延後統一升級；維持draft

v0.3.0：內容深化，未宣稱測試通過。

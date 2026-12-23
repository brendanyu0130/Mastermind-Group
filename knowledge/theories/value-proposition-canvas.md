---
id: value-proposition-canvas
name: 價值主張畫布
name_en: Value Proposition Canvas
type: theory
version: 0.2.0
status: draft
language: zh-TW
maturity_target: L5
domains: [B2B, solution-design, customer-discovery]
tags: [VPC, jobs, pains, gains, fit, PoC, design-in]
use_cases: [多角色需求, 商品契合, 方案設計, 價值驗證, 技術提案]
triggers: [已辨識需求, 新平台選型, 方案比較, PoC規劃]
exclusions: [未授權接觸, 不可接受安全或合規風險]
required_inputs: [entity_scope, objective, as_of, role_scope, known_claims]
optional_inputs: [s1_handoff, s2_handoff, s3_handoff, s4_handoff, own_product_specs, baseline, test_resources]
outputs: [customer_profiles, value_maps, solution_mapping_matrix, solution_options, fit_register, poc_plan, value_handoff, stage_handoff, evidence_ledger]
workflow_stages: [S3, S5, S6]
complementary_models:
  - {id: business-model-canvas, status: draft}
  - {id: michael-porter, status: draft}
  - {id: technology-roadmapping, status: draft}
  - {id: theory-of-constraints, status: draft}
  - {id: spin-selling, status: draft}
  - {id: meddpicc, status: draft}
  - {id: key-account-management, status: draft}
  - {id: value-based-selling, status: planned}
  - {id: roi-tco, status: planned}
  - {id: challenger-sale, status: planned}
  - {id: barbara-minto, status: planned}
conflicting_models: []
source_refs: [R1, R2, R3, R4, R5, R6, R7]
reviewed_at: null
---
# Value Proposition Canvas — 價值主張畫布

## 1. 執行摘要
VPC 將 BMC 的客群與價值主張放大為 Customer Profile 和 Value Map，先理解客戶要完成的任務、阻礙與期望結果，再設計能解決重要需求的商品服務組合。[R1–R4] 畫布是待驗證的模型，不是成交證明。每個角色與使用情境建立獨立 profile，以 need_id 串接 SPIN、constraint_id 串接 TOC、requirement_id 串接 Roadmap。先辨識客戶目標及現狀，區分必要條件、優先需求、偏好和未知；不得由職稱、產品功能或公開市場訊號直接推定需求。以功能、作用機制、客戶結果、衡量指標、證據建立映射；一項功能可服務多角色，但同一效益只計一次。比較現狀、流程改善、競品、自研、我方標準品及客製方案，先排除不可補救的必要差距，再比較價值、時窗、成本與風險。技術契合、需求契合、採購資格及商業可持續性分開判斷。最小輸入為客戶範圍、目的、日期、角色範圍及已知主張；缺規格或基準時只輸出假設和補證計畫。PoC 須預先約定基準、測試條件、樣本、指標、門檻、責任、預算與停止規則；測試通過不代表 Design-in、訂單或市場契合。依 MEDDPICC 資源決策與 KAM 配額限制投入。輸出多角色畫布、映射矩陣、方案比較、fit_register、PoC、價值交接及 S5 契約。ROI/TCO 與 Value-Based Selling 未部署時僅準備資料，不冒稱已調用。重大反證或不可接受風險停止，其他缺口 conditional 並列責任與期限。

## 2. 原始思想與源流
Alexander Osterwalder 於2012年公開 VPC，並說明與 Yves Pigneur、Alan Smith 共同發展，承接 Jobs-to-be-Done 與 BMC 的客群/價值主張。[R2] 2014年 Osterwalder、Pigneur、Greg Bernarda、Smith 出版 Value Proposition Design [R1]。核心是將客戶假設與方案假設分離，透過反覆設計及實驗減少錯配。[R5,R6] 原始畫布六區並非六個銷售階段。三種 fit 分別處理問題與方案、實際市場採用及可持續商業模式。[R4] 本專案的角色矩陣、技術關卡、PoC、資源規則是 B2B 延伸，不是原著固定評分。VPC 不等同完整 JTBD 理論，亦不替代工程設計或市場研究。

## 3. 思維模型與因果機制
### 3.1 Customer Profile
以 segment_id、role_id、context_id 定義一個客群/角色在特定工況與生命週期的任務。Jobs 是客戶想完成的進展，不是我方商品名稱。Functional：完成測試、交付良品；Social：取得組織信任或專業認可；Emotional：降低不確定感；Supporting jobs：評估、購買、使用、維護、退役等支援任務，可與前三類交叉。不要假定個人心理；需訪談或行為證據。記錄觸發、現行做法、頻率、重要性、成功標準與替代。
Pains 分為不良結果、執行障礙與風險；可在任務前中後出現。記錄嚴重度、頻率、影響範圍、現行緩解、證據與反證。風險的可能性未知不編造概率；罕見重大安全風險不可因低頻忽略。症狀與根因分離，TOC 的 supported constraint 才能支持瓶頸主張。
Gains 是客戶期待的正向結果：required（缺少即不能完成任務）、expected（通常期待）、desired（額外期望）、unexpected（未預期的正向結果）。分類依客戶情境而非賣方認定，未驗證的 unexpected 只是假設。以客戶衡量成功的單位、方向、基準與目標描述；同一結果可同時是減痛與增益，但保留同一 outcome_id。
### 3.2 Value Map
Products & Services：具體硬體、軟體、整合、測試、技術支援、維護等交付項，含版本、責任、能力與限制；不把未核准開發列為可交付。
Pain Relievers：說明方案如何減少特定障礙、不良結果或風險。Gain Creators：說明方案如何增加特定客戶成果。兩者不是功能清單；每條映射必須有因果機制及可測量結果。例如自動校正功能→減少人工重校→縮短停機→可能提高可售量；若需求不足或下游受限，最後一段不成立。以 feature→mechanism→operational outcome→business outcome→evidence 表達。只選最重要且能差異化的少數需求，不求覆蓋所有項目。[R2,R3]
### 3.3 三種 Fit 與證據
Problem-Solution Fit：有客戶重視問題的證據，方案設計能合理對應，但尚未證明客戶採用。Product-Market Fit：真實客戶採用、持續使用及價值證據支持市場牽引；單一 B2B PoC 或訂單不足以證明整個市場。Business Model Fit：價值主張可嵌入有盈利與擴展能力的商業模式，需成本、收入、交付及留存證據。[R4]
專案另設 need_fit、technical_fit、outcome_fit、commercial_fit 四軌，每軌 unknown/hypothesis/partial/supported/rejected，範圍限角色、平台、版本與日期；不以平均分數合併。supported 需要直接相符證據及無未解重大反證。需求證據與方案測試分開；客戶同意問題不代表接受方案，測試達標不代表願意付費。
### 3.4 多角色與價值衝突
RD 重規格、整合與設計時程；QA 重可靠性及追溯；製造重可售產出、良率與停機；採購重總成本、供應及准入；財務重現金流與回收；BU 重上市、差異化及獲利。以上僅訪談起點。使用者、受益者、付款者、決策者與否決者可能不同，依 MEDDPICC stakeholder_map 驗證。每個角色獨立排序，組織層目標由權責方確認；不可把採購低價與製造高產出平均成一個分數。必要條件先行，衝突以替代方案、成本分配、權責與客戶確認解決，未解則保留分支。

### 3.5 多角色價值與實驗證據
區分使用者、付款者、技術審查者、採購與最終核准者；每角色獨立profile，不以平均分掩蓋否決條件。建立假設階梯：問題存在→問題重要→方案可行→願意付費→持續採用→可持續盈利。訪談只能支持陳述與情境；樣品接受不等於採購，意向不等於付費。用同一outcome_id連接減痛與增益，財務只計不重疊效果。食品保健品情境須將口感、安定性、規格、宣稱合法性與量產分開驗證，不以單次試吃證明健康功效。

## 4. 輸入契約
| 欄位 | 型別/單位 | 來源與缺失處理 |
|---|---|---|
| entity_scope/objective/as_of | 法人BU平台/字串/ISO日期 | 必填；範圍不明 blocked |
| role_scope/known_claims | 角色ID陣列/主張陣列 | 必填，可暫未知角色但不得宣稱確認 |
| s1_handoff | BMC/Porter引用 | 策略、價值鏈、活動與客群 |
| s2_handoff/own_product_specs | 需求ID、版本、規格、工況、日期 | 技術結論必要；缺則unknown |
| s3_handoff | need_register、constraint_register、impact_scenarios | 需求及影響；缺則探索 |
| s4_handoff | qualification_register、resource_decision、account_value_ref | 商務及投入核准必要 |
| baseline | 指標、單位、期間、工況、樣本、來源 | 量化效益必要；缺則不計 |
| test_resources | 預算、人時、設備、權限、時窗 | PoC執行必要；缺則僅計畫 |
| acceptance | 指標、門檻、方向、容差、責任 | 客戶及工程核准；缺則不宣稱通過 |
規格以核准版本及測試條件為準，需求以最近客戶確認為準，財務以同期間同幣別口徑為準；有效期未知標待重查。外部公開訊號只可形成假設。客戶資料與樣品測試須有授權。

## 5. 分析 SOP 與決策規則
| 步驟 | 輸入與操作 | 輸出/放行 |
|---|---|---|
| V1 | 確認客戶、平台、角色、目標與權限 | scope；身份不明停止 |
| V2 | 讀S1–S3交接，分角色建立Jobs/Pains/Gains | customer_profiles；未證實標假設 |
| V3 | 確認優先級、必要條件、現狀及反證 | need_id、baseline、acceptance |
| V4 | 讀S2規格與窗口，建立候選Value Map | 版本、機制、差距 |
| V5 | 逐需求映射並比較替代方案 | solution_mapping_matrix、fit_register |
| V6 | 核對S4決策標準、投入及組合限制 | solution_options；未核准不承諾 |
| V7 | 設計最小可反證實驗及PoC | poc_plan、成本上限、停止條件 |
| V8 | 讀測試結果、更新主張與價值交接 | pass/conditional/blocked；回寫上游 |
### 5.1 需求優先級
必要條件 mandatory 必須有客戶/法規/工程依據，不能由賣方任意升級。其餘依客戶確認的任務重要性、痛點嚴重度、頻率、效益相關性、系統影響及時窗作 high/medium/low/unknown；優先順序以客戶目標與證據裁決，不預設任意權重。高嚴重低頻與高頻低嚴重需分開討論。TOC 非瓶頸改善仍可能有品質、安全、成本價值，但不得宣稱增加系統產出。若客戶排序衝突，保留各角色排序與決策權責。
### 5.2 Solution Mapping Matrix
每列一個 need_id×candidate_id×role_id×context_id，欄位含 job/pain/gain、mandatory、priority、outcome_id、feature、mechanism、metric、unit、baseline、target、condition、requirement_id、gap_status、window_ref、claim_ids、counterevidence、validation_action。同一候選多需求可共享功能，但需各自驗證。Roadmap/KAM 的 ready/bridge/develop/no_fit/unknown 原樣引用並保留來源版本；不可把 ready 等同已實現客戶價值。
必要條件判斷：有不可補救失敗→reject；未知或可補救但未驗證→conditional；全部必要條件有直接支持→eligible（僅可進一步比較）。非必要偏好不能抵銷必要失敗。可選診斷指標 coverage=已獲支持的優先需求數/已列優先需求總數；分母為零或清單不完整時標 null 或 provisional；此非 fit 分數、成交率或優先級加權。需求按唯一ID去重；未知不當已滿足。比較方案使用 Pareto 支配：同一可比口徑下所有重要指標不差且至少一項更佳才可稱支配；缺值不得宣稱支配。若客戶核准權重，記錄版本、尺度、敏感度及缺值界限，否則保留定性取捨。
### 5.3 方案與時窗
至少比較維持現狀及一個可行替代；若無可行替代明示原因。可包含流程調整、現有供應商、自研、標準商品、整合方案、客製開發。每案列交付範圍、排除範圍、接口、依賴、成本、驗收、責任、風險與版本。從客戶設計凍結/驗證/量產日期反推，引用 milestone_network、opportunity_windows、slack_days；未知日期不編造。必要時窗不可達且無核准改期則不承諾，回 MEDDPICC hold/no_go 審查。高KAM價值不解除必要限制。
### 5.4 PoC 與價值驗證
先驗證問題，再驗證作用機制，再驗證實際結果與付費意願。[R5,R6] PoC 是專案延伸：選最便宜且足以推翻關鍵假設的實驗，依風險選訪談、文件核對、樣品、台架、試產或受控現場測試。不得用未經授權的生產環境。預先登記 hypothesis_id、對照基準、工況、樣本量及理由、測量方法、儀器精度、測試版本、門檻、容差、品質安全護欄、資料權限、客戶/我方責任、期限、成本上限、停止及回復方案。樣本量依變異、風險及工程/統計要求決定，不預設通用數字。
結果規則：任一安全/必要條件失敗立即停止或依核准程序回復；資料無效、缺失或不具可比性→inconclusive；所有必要指標及護欄通過且資料有效→pass；其他未達→fail 或依事先約定的重測規則處理。不可事後改門檻；重測需新版本並保留原結果。PoC pass 僅限測試範圍，量產可靠性、供應、採購、ROI仍需獨立證據。結果回寫 Roadmap gap、SPIN need、TOC constraint、MEDDPICC metrics/criteria/gate、KAM ADP。
### 5.5 價值量化交接
改善量依指標方向：越高越好為 test−baseline，越低越好為 baseline−test；相對改善率=改善量/正基準，基準零或未知則 null。相同工況、單位、期間才可比較；測試值不直接年化。產出改善以 TOC 的可售需求、下游能力及增量完全變動成本限制；時間節省若未釋放成本或轉為可售產出，不宣稱現金收益。效益以 outcome_id、benefit_id 去重，區分一次性與經常性、現金與非現金、客戶與我方。記錄成本、基準方案、期間、幣別、假設、敏感度；ROI/TCO 模組未部署時依 evidence-policy 僅作明示情境或交接，成本未知/零不算ROI。

### 5.6 實驗設計與停止條件
每項假設先記目標角色、現狀、比較方案、可觀察指標、樣本選擇、測試條件、成功及失敗門檻、責任與期限；門檻由權責方確認，不自造通用數字。依證據成本由訪談、概念測試、樣品、受控試驗、試單至重複採購逐步升級。若必要法規或安全條件失敗則停止相應方案；若結果不明則補證；若客戶偏好與付款者經濟性衝突，保留分支交KAM與ROI/TCO。

## 6. B2B 顧問式銷售應用
### 6.1 Discovery Question Bank
| 角色 | 中性問題 | 反證/驗證 |
|---|---|---|
| RD | 下一代平台需完成哪些功能？ | 哪些規格可調整，哪些不可？ |
| QA | 目前如何判定可靠性與失效？ | 新方案可能增加哪些風險？ |
| 製造 | 哪個環節限制可售良品？ | 若該環節改善，下游及需求是否足夠？ |
| 採購 | 供應商選擇及替換條件為何？ | 現有供應商在哪些方面更好？ |
| 財務 | 哪些改善可反映在成本或現金流？ | 節省時間是否真的減少支出？ |
| BU | 哪些結果影響上市及競爭策略？ | 若維持現狀，是否仍能達標？ |
| 使用者 | 現行流程最難完成的任務？ | 哪些步驟其實不需改善？ |
| 決策者 | 什麼證據足以支持下一步？ | 哪些條件會使方案被否決？ |
每次訪談選最重要的未知，記錄客戶原意與角色，不誘導確認。將 SPIN 隱性/顯性需求與驗證狀態原樣保存，客戶陳述不自動升為組織承諾。
### 6.2 方案提案骨架
對已確認的角色與任務，說明現況、重要障礙、方案作用機制、預期結果及證據、與替代方案差異、限制、PoC與下一步。客戶版只使用獲授權資料；內部版保留成本、競爭、資源與反證。不得把商品型錄改寫為已實現效益。未確認的改善以假設語氣表達。跨角色價值主張共享同一方案與證據，不為不同角色作互相矛盾的承諾。
### 6.3 行動手冊
業務確認需求與決策角色；FAE核對規格及測試；PM確認產品版本及開發可行性；QA確認護欄；財務核對價值口徑；主管核准投入。每項行動有owner、due_date、acceptance、dependencies、risk。客戶責任須經同意。PoC前確認 MEDDPICC resource_decision 及 KAM resource_plan；hold/no_go 不新增相關投入，conditional_go 只在核准上限內驗證。

## 7. 輸出契約
customer_profiles: [{profile_id,segment_id,role_id,context_id,jobs:[{job_id,type,statement,priority,claim_ids}],pains:[{pain_id,job_id,category,severity,frequency,need_id,claim_ids}],gains:[{gain_id,job_id,category,outcome_id,metric,unit,baseline,target,priority,claim_ids}]}]。
value_maps: [{map_id,candidate_id,version,products_services:[{item_id,scope,capability_ref,delivery_status}],pain_relievers:[{item_id,pain_id,mechanism,outcome_id,claim_ids}],gain_creators:[{item_id,gain_id,mechanism,outcome_id,claim_ids}]}]；。
solution_mapping_matrix: [{mapping_id,profile_id,role_id,context_id,need_id,candidate_id,job_id,pain_id,gain_id,mandatory,priority,outcome_id,feature,mechanism,metric,unit,baseline,target,condition,requirement_id,gap_status,window_ref,claim_ids,counterevidence,validation_action}]。
solution_options: [{candidate_id,scope,version,alternative_type,mandatory_gate,dependencies,cost_scenario_refs,window_ref,risks,tradeoffs,approval_ref,claim_ids}]。
fit_register: [{fit_id,candidate_id,scope,version,axis,state,claim_ids,evidence_ids,confidence,as_of,counterevidence,next_action}]；axis 為 need/technical/outcome/commercial，另記三種原始fit之範圍及證據。
poc_plan: {test_id,hypothesis_ids,candidate_id,version,baseline_ref,conditions,sample_plan,measurement_method,criteria:[{metric,unit,direction,threshold,tolerance,mandatory}],guardrails,customer_owner,seller_owner,due_date,budget_limit,resource_approval,stop_conditions,rollback,results,decision,evidence_ids}。
value_handoff: [{benefit_id,outcome_id,need_id,candidate_id,beneficiary,baseline,target,observed,unit,period,currency,mechanism,financial_conversion,incremental_cost,assumptions,claim_ids,confidence}]。
stage_handoff/evidence_ledger 依 AGENTS/evidence-policy。所有未知 null，陣列空表示未取得，不表示不存在。完整主張欄位 claim_id、statement、status、evidence_ids、confidence、as_of、scope、assumptions、counterevidence、validation_action、owner、due_date；證據欄位 evidence_id、source_type、publisher、title、url_or_internal_ref、published_at、retrieved_at、locator、supported_claims、access_level。
最小示例（虛構，完整台帳另附）：
```yaml
stage_id: S5
inputs: {entity_scope: "虛構A工廠", objective: "驗證C工序改善", as_of: "2026-12-23", role_scope: [製造, QA]}
findings:
  - {claim_id: V-C1, statement: "客戶表示希望提高可售良品", status: FACT, evidence_ids: [V-E1], confidence: medium}
  - {claim_id: V-C2, statement: "候選方案可能改善C工序", status: HYPOTHESIS, evidence_ids: [], confidence: low}
evidence_ids: [V-E1]
assumptions: [需求可能充足]
unknowns: [量產驗證, 下游能力, 預算]
next_actions:
  - {owner: FAE, due_date: "2027-01-15", action: "確認可比測試及護欄", acceptance: "客戶與工程核准測試計畫", dependencies: [資源核准], risk: "測試條件不一致"}
gate_status: conditional
```
V-E1及日期為模擬；實際輸出補完整台帳。期限未定 null 並安排確認。S5 gate_status 表示交接充分性，不等於商機放行。

## 8. 協作與衝突
| 模組 | 狀態 | 交接及邊界 |
|---|---|---|
| business-model-canvas | draft v0.1.0 | canvas CS/VP、business_logic、dependencies；回寫客群與價值假設 |
| michael-porter | draft v0.1.0 | positioning、value_chain、activity_fit；比較替代與策略取捨 |
| technology-roadmapping | draft v0.1.0 | traceability_matrix、gap_register、milestone_network、opportunity_windows；回寫驗收與版本 |
| theory-of-constraints | draft v0.1.0 | constraint_register、causal_map、throughput_scenarios；不把局部改善當產出 |
| spin-selling | draft v0.1.0 | need_register、impact_scenarios、commitment；回寫需求及反證 |
| meddpicc | draft v0.1.0 | stakeholder_map、qualification_register、gate_register、resource_decision、mutual_action_plan；回寫metrics/criteria |
| key-account-management | draft v0.1.0 | roadmap_fit、account_development_plan、resource_plan、account_value_ref；客戶價值不等於客戶所得效益 |
| value-based-selling / roi-tco | planned | value_handoff、方案比較、基準、成本、驗收 |
| challenger-sale / barbara-minto | planned | 已驗證洞察、角色價值主張、替代、行動 |
S5 預設 VPC 主，後續 Value-Based Selling、ROI/TCO 協同；現階段未部署者明示缺口。引用既有交接，不每次重跑七個上游。若 TOC 與客戶偏好衝突，分別驗證系統產出及其他價值；若 Roadmap 與價值主張衝突，技術必要條件不可被高價值抵銷；若 KAM 與 MEDDPICC 衝突，遵守當前資源放行。無法裁決保留分支。Router 既有 planned 標記待 Batch 5 更新，以實際檔案及版本為準。

## 9. 限制、紅旗與失效模式
產品先行、把功能當需求、把角色刻板印象當事實、將所有痛點視為瓶頸、混合不同客群、只訪談友善窗口、用功能數量衡量fit、忽略現狀、用高分抵銷必要規格、以樣品測試推定量產、事後修改驗收、忽略測量誤差、把節省工時當現金、重複計算效益、以單案成功推定PMF、以客戶興趣推定訂單。遇資料衝突保留反證；遇安全、合規、未授權資料或不可補救必要條件停止相關行動。未核准開發、交期、價格與效益不得承諾。VPC 不替代工程、財務、法務或客戶決策。

## 10. 案例與反例
正例（虛構）：A工廠C工序60良品/小時，需求與下游能力均至少80，製造希望80，QA要求不降低良率。候選自動校正方案假設減少停機；另比較排程改善及現狀。映射製造pain為停機、gain為可售量，QA job為維持品質。先核對TOC限制，再由SPIN確認需求；Roadmap接口部分支持，認證未知，mandatory_gate=conditional。MEDDPICC只核准4h FAE，先做文件與台架計畫，不承諾試產。若後續獲核准的可比測試達80良品/小時且所有品質護欄通過，PoC pass，改善20件/小時、33.33%；仍需量產與商務證據。若需求僅65，最多增加5件/小時可售量（假設其餘條件不變），不可將20件全部計入收益。
反例（虛構）：候選品速度提高50%，但不可替代的認證無法取得，mandatory_gate=reject；即使客戶戰略價值高也停止該案。另一反例：測試速度達標但品質護欄失敗，PoC fail/stop，不可平均成通過。若基準工況不同或資料缺失，inconclusive，不計改善率。若同一停機改善同時映射製造pain與BU gain，保留同一 outcome_id，財務只計一次。以上為桌面案例，不是真實客戶結果。

### 增量桌面檢查（虛構）
| ID | 條件 | 預期 | JS簡化斷言 |
|---|---|---|---|
| V01 | 必要條件fail | blocked | pass |
| V02 | 必要條件unknown | conditional | pass |
| V03 | 兩角色引用同一outcome | 唯一效果ID一個 | pass |
| V04 | 試樣通過 | 不等同訂單 | pass |
| V05 | 付費意向 | 不等同實付 | pass |
| V06 | 兩個不同效果ID | 保留兩筆待對帳 | pass |
僅驗證簡化算術、集合或狀態標籤；不代表完整Agent、語義或實戰驗收。

## 11. Agent 調用指令
先讀AGENTS/router/evidence-policy，確認範圍、角色、日期、權限及已有交接。依V1–V8執行；先客戶後方案，分角色建立畫布，逐需求映射功能、機制、結果、指標與證據。必要條件先行，未知不補零，不以任意權重或覆蓋率宣稱fit。比較現狀及替代，核對Roadmap時窗、MEDDPICC資源決策與KAM配額。設計可反證PoC，未核准僅計畫；結果限定測試範圍。輸出第7節契約、證據台帳、前三項行動及反方審查；對外內部版分離。缺必要證據 conditional/blocked，不捏造需求、規格、日期、效益或承諾。

## 12. 來源與版本
- R1 Osterwalder, Pigneur, Bernarda, Smith (2014), Value Proposition Design: How to Create Products and Services Customers Want, Wiley. 原著書目，全文未核對；細分類需後續核對原書。
- R2 Alexander Osterwalder (2012-08-29), Achieve product-market fit with our brand-new Value Proposition Canvas, https://www.strategyzer.com/library/achieve-product-market-fit-with-our-brand-new-value-proposition-designer-canvas 。作者公開說明，支持源流、六區及優先級。
- R3 Strategyzer, The Value Proposition Canvas, 日期未確認，https://www.strategyzer.com/library/the-value-proposition-canvas 。官方工具說明，支持客戶與方案映射及驗證。
- R4 Nabila Amarsy (2014-11-10), Survival of the fittest, https://www.strategyzer.com/library/survival-of-the-fittest 。支持三種fit；引用原書48–49頁圖示，未獨立核對原書。
- R5 Nabila Amarsy (2015-02-17), Roadmap to test your value proposition, https://www.strategyzer.com/library/roadmap-to-test-your-value-proposition 。支持問題、方案、付費意願分階段測試。
- R6 Strategyzer (2012), Test your value proposition: Supercharge Lean Startup and CustDev principles, https://www.strategyzer.com/library/test-your-value-proposition-supercharge-lean-startup-and-custdev-principles 。支持分離客戶與方案假設。
- R7 Strategyzer, Value proposition: win customers & drive business growth, https://www.strategyzer.com/value-proposition 。支持任務分類及三種fit。
R2–R7 於2026-12-23核對公開搜尋摘錄，未宣稱全文閱讀。v0.1.0：多角色映射、四軌fit、必要條件、覆蓋率、PoC及價值交接為專案延伸，未經產業校準。

## 13. L5 驗收
- [ ] 原始思想與延伸已區分；原著全文及細分類待核對
- [x] 核心機制、觸發及排除
- [x] 輸入輸出契約、SOP及決策規則
- [x] B2B應用及訪談
- [x] 缺失、風險及反證
- [x] 協作依賴及交接
- [ ] 正反案例獨立驗證（桌面測試已建立）
- [x] Agent指令及metadata
- [ ] 獨立審查、基準及實戰紀錄
維持draft，L5為設計目標。未修改上游或Router。


v0.2.0：增量深化；原著全文逐項核對不作本輪門檻，獨立驗收及來源升級保留。維持draft。

---
id: barbara-minto
name: 金字塔原理
name_en: The Pyramid Principle
type: master
version: 0.2.0
status: draft
language: zh-TW
maturity_target: L5
domains: [structured-thinking, communication, B2B, solution-consulting]
tags: [answer-first, MECE, SCQA, deduction, induction, executive-summary]
use_cases: [高階摘要, 客戶分析, 商業洞察, 財務論證, 方案提案, 決策建議]
triggers: [多來源分析整合, 高階決策, 提案, 論證重構]
exclusions: [未授權披露, 捏造證據, 以結構掩蓋重大反證]
required_inputs: [entity_scope, objective, as_of, audience, decision_question, known_claims]
optional_inputs: [stage_handoffs, insight_storyline, cfo_business_case, solution_options, approval_refs, delivery_constraints]
outputs: [decision_request, argument_tree, scqa_intro, executive_summary, customer_report_outline, solution_proposal_outline, decision_matrix, claim_traceability, review_register, action_plan, stage_handoff, evidence_ledger]
workflow_stages: [S1, S2, S3, S4, S5, S6]
complementary_models:
  - {id: business-model-canvas, status: draft}
  - {id: michael-porter, status: draft}
  - {id: technology-roadmapping, status: draft}
  - {id: theory-of-constraints, status: draft}
  - {id: spin-selling, status: draft}
  - {id: meddpicc, status: draft}
  - {id: key-account-management, status: draft}
  - {id: value-proposition-canvas, status: draft}
  - {id: value-based-selling, status: draft}
  - {id: roi-tco, status: draft}
  - {id: challenger-sale, status: draft}
conflicting_models: []
source_refs: [R1, R2]
reviewed_at: null
---
# Barbara Minto — The Pyramid Principle

## 1. 執行摘要
金字塔原理將複雜思想整理為一個回答讀者核心問題的頂層主張，以及逐層支持該主張的邏輯群組。垂直關係回答讀者自然產生的「為什麼」「如何」「依據何在」；水平關係要求同組思想具有一致抽象層級、可辨識的邏輯關係及順序[R1]。Answer First是先呈現答案而非分析過程，不是先決定結論再選證據。先界定受眾、決策問題、範圍及時點，從上游主張台帳歸納候選答案，或自頂向下拆解待證問題；以證據及反方檢查迭代兩者。SCQA（Situation、Complication、Question、Answer）建立共同語境及問題，答案可先置於高階摘要，正文再依受眾需要展開。MECE是相對明確母集合的互斥與完備檢查，不要求所有因果因素彼此獨立；跨類關係以引用呈現，避免重複計算。演繹須前提真且推理有效；歸納須說明樣本、共同特徵、適用範圍及反例。S6以Minto主、Challenger協同：前者負責決策論證，後者負責洞察教導；不得因故事吸引力而升級證據。輸出決策請求、論證樹、摘要、客戶報告與方案大綱、替代比較、主張追溯、審查及行動計畫。資料不足則答案為待驗證建議，明列責任、期限、驗收；未授權或不可補救硬失敗阻擋相應提案。保留現狀選項、財務敏感度及技術必要條件，分離客戶效益與我方盈利。引用既有ID，不重跑十一個上游；未知不補零。此模組整理推理，不替代專業驗證。

## 2. 原始思想與源流
Barbara Minto的The Pyramid Principle以商業寫作與問題分析為背景，將思想分層、以讀者問答關係連接，並用演繹、歸納及邏輯順序檢查群組[R1,R2]。引言的Situation–Complication–Question–Answer結構與頂層答案相互配合。MECE（Mutually Exclusive, Collectively Exhaustive）用於邏輯分類與問題拆解；本文不主張任何未查證的發明年份或唯一作者歸屬。原著的版本、章節及術語細節待原文核對。專案延伸包括決策放行、證據ID圖、受眾矩陣、財務對帳、交付模板及自動結構測試；不冒稱原著標準。

## 3. 思維模型與因果機制
### 3.1 金字塔與Answer First
根節點是一個完整句子的答案，回答一個明確問題；下層為支持理由、行動步驟或分類，葉節點連到證據。父節點應概括子節點的實質含義，而非僅稱「三個因素」。垂直檢查：讀者問why/how/what evidence時，下層直接回答；水平檢查：同組回答同一問題，層級一致。每組標記relation為deductive/inductive/partition/sequence，後兩者是專案結構標籤，不等同形式推理。若根結論需要多個不同決策，拆成多棵樹或以共同決策為根。先給答案可降低讀者搜尋成本，但不能省略影響決策的限制；未知時先說「目前不足以核准，建議驗證X」。
### 3.2 SCQA
S：受眾已知或可核實的共同背景；C：變化、矛盾、障礙或機會；Q：因此需要回答的具體問題；A：直接回答Q的結論或下一步。S/C不必製造危機；若客戶不同意背景，先確認而非強行推進。Q須與受眾權限相符，例如CFO核准投資而RD核准測試。摘要可A先行，正文引言採SCQA；Challenger探索會議可先Warmer/Reframe再揭示答案，但不得隱藏重大風險。
### 3.3 MECE與邏輯分組
先定義母集合U、分類維度、範圍及時間。若要求嚴格分割，群組交集為空且聯集等於U；未分類項列unknown/other並說明，不以任意歸類冒充完備。例：同一方案生命週期成本按取得、導入、營運、維護、退役分類，每筆cost_id只分配一次；跨期費用按實際分攤，保留原ID。因果圖可多對多，不強迫互斥；同一瓶頸同時影響交期與產出時引用同一claim，財務依benefit_reconciliation去重。MECE是範圍內檢查，不保證未知世界已窮盡。
### 3.4 演繹與歸納
演繹：一般規則P、個案符合P、因此結論Q；有效性與前提真實性分開。例：所有未達必要認證的方案不得量產；候選B未達必要認證；因此B不得量產。若認證狀態未知，只能說尚不能放行。不得肯定後件或否定前件。
歸納：由多筆同類觀察概括共同模式，結論強度受樣本代表性、獨立性、期間及反例限制。例：三次同工況測試顯示流量改善，可支持該工況下改善假設，不能推定所有平台或量產結果。多篇轉載不算獨立證據。因果推論另需機制、反事實及替代解釋；歸納不是因果證明。
### 3.5 邏輯順序
時間順序用於流程及里程碑；結構順序用於系統或組成；重要性順序用於決策優先度，須說明依客戶目標、必要條件、證據或影響排序。演繹按前提到結論；歸納按共同分類或適當順序。不得以任意三點取代完整論證，也不必固定三層或三理由。專案預設摘要最多三個主要理由，若不足或超出則依實際邏輯調整。

### 3.6 問題界定與診斷樹（專案操作化）
區分現況、期望結果、差距、決策問題及未知原因。診斷樹回答為何有差距，方案樹回答如何改善，論證樹回答為何建議某決策；三者不混為同一層。以假設驅動研究先列可能原因與可否證資料，避免先選方案再找理由。分類完備性僅相對已定義母集合；因果依賴用圖而非強制MECE。

## 4. 輸入契約
| 欄位 | 型別與來源 | 缺失處理 |
|---|---|---|
| entity_scope/objective/as_of | 法人、產品、目的、ISO日期 | 必填，身份不明阻擋客戶專屬結論 |
| audience | 角色、權限、語言、access_level | 必填；未知先確認 |
| decision_question | 單一可回答問題字串 | 必填；多決策拆分 |
| known_claims | claim ID及完整台帳 | 必填，可空；空僅輸出缺口與探索 |
| stage_handoffs | S1–S5契約及版本 | 缺失標unknown，不補造 |
| insight_storyline | Challenger story_id及segments | 可選；缺則不宣稱已驗證洞察 |
| cfo_business_case/solution_options | ROI-TCO/VPC引用 | 缺則不產出確定投資或契合結論 |
| approval_refs | 工程、商務、財務、資料授權 | 對外必要；缺則限制放行 |
| delivery_constraints | 篇幅、格式、期限 | 可選，依受眾調整 |
資料時效依evidence-policy；數字需保留幣別、期間、基準、情境、單位及版本。對外材料只允許獲授權來源；內部底價、競爭策略、個資及未公開Roadmap不得混入。

## 5. 分析 SOP 與決策規則
| 步驟 | 操作 | 交付/停止 |
|---|---|---|
| M1 | 界定讀者、決策、範圍、權限 | decision_question；無授權停止披露 |
| M2 | 取得最少必要上游交接，核對版本及證據 | claim_traceability；缺口明示 |
| M3 | 自底向上歸納候選結論，自頂向下拆解待證問題 | 候選答案與替代 |
| M4 | 建立SCQA，確認A回答Q | scqa_intro；不捏造C |
| M5 | 建立論證樹，標記水平關係及順序 | argument_tree；檢查循環、孤兒、重複 |
| M6 | 核對MECE母集合、演繹前提、歸納樣本及反證 | review_register |
| M7 | 比較現狀、競品、自研、候選；核對硬條件與財務 | decision_matrix |
| M8 | 依角色輸出摘要、報告、提案及共同下一步 | 對內外分離 |
| M9 | 反方審查、放行、回寫上游 | stage_handoff |
### 5.1 論證樹檢查
每個node_id唯一，單一root，非根有一個parent_id，無循環且可追溯至根；共享證據以claim_refs引用而非複製節點。結構合法不代表語義正確。每組檢查父子問答、同層抽象、順序、範圍、遺漏及反證；演繹組記premise_refs與rule，歸納組記sample_scope、common_property、exceptions。分類組記universe_ref、dimension、unclassified。未能確認完備時標partial/unknown。證據與結論不一致則修正結論，不刪除反證。
### 5.2 決策比較與放行
先篩合規、必要技術、時窗、資源及採購關卡；不可補救硬失敗排除該方案。未知硬條件只允許經核准的可逆驗證，不允許不可逆承諾。比較同口徑效益、成本、風險、時窗及驗收；客戶目標決定取捨，無核准權重不強行總分。保留不採購、延後及非購買改善。若財務有正NPV但必要認證未知，建議驗證而非量產；MEDDPICC hold/no_go不由摘要解除，KAM高價值不豁免資源核准。
專案放行規則：未授權或相應行動有不可補救硬失敗→blocked；否則證據、核准或重大衝突未解→conditional；均充分→pass。gate僅表示本次交接/提案範圍，不等於客戶投資、訂單或量產核准。conditional列owner、due_date、acceptance、dependencies、risk；期限未知null並安排確認。客戶拒絕接觸時遵循Challenger/SPIN停止規則。
### 5.3 財務與證據對帳
引用ROI-TCO comparison_basis、financial_metrics及scenario_register；每個數字連metric_ref與claim_id。摘要、表格、故事線必須同情境同期間；若四捨五入，保留原值及精度。不得把EVC、NPV、ROI、TOC收益相加；不得把未知成本當零。重大反證與敏感度翻轉門檻放在摘要附近，不藏於附錄。對客戶與我方的現金流分帳。事實、推論、假設、未知、建議維持原狀態；摘要不能升級證據。

### 5.4 決策文件反方審查
先以反方讀者重述頂層問題，檢查答案是否回應其權限與目標。逐一追溯理由至證據，保留不利情境；若刪除某理由會改變結論，標為關鍵依賴。檢查同層是否混用原因、行動及結果；有交集的分類重新定義維度。對外版本逐項核對授權，未核准數字不得因摘要而升格。交付前比較現狀與可逆驗證，若硬條件未知只建議驗證。

## 6. B2B 顧問式銷售應用
### 6.1 Executive Summary
專案預設一頁：決策請求（誰、何時、核准什麼）→答案及理由→量化價值與比較基準→重大風險及反證→下一步及驗收。若資料不足，首句即說明僅建議探索。避免以公司歷史或產品型錄開頭。
### 6.2 Customer Analysis Report
依AGENTS標準交付：高階摘要；客戶背景與BMC；產業競爭與Porter；雙向Roadmap及差距；痛點、TOC與SPIN；KAM客戶價值及MEDDPICC資格；最多三個突破口；VPC方案及PoC；VBS/ROI-TCO價值；訪談問題、行動、證據、假設與調用紀錄。內部版另列我方盈利、資源、競爭策略；客戶版移除未授權內容。章節標題用結論句，未驗證則以問題或假設標題。
### 6.3 Solution Proposal
決策請求→SCQA→客戶目標及已確認需求→替代與建議方案→規格、版本、介面、差距、Design-in窗口→PoC及必要護欄→價值與CFO business case→交付、責任、採購關卡、風險→共同下一步→證據附錄。未核准價格、交期、效益及規格不可承諾。提案不等於正式合約。
### 6.4 CFO-Level Business Case
引用ROI-TCO的decision_request、option_refs、metric_refs、capital_required、nonfinancial_gates、risks、approval_roles、realization_actions、unknowns；呈現基準、期間、幣別、折現、現金流、TCO、NPV、ROI、IRR適用性、回收期、敏感度及不行動成本。不可用單一最高ROI決定方案。若CFO尚未確認口徑，標示情境並請求財務核對。
### 6.5 受眾與Challenger協作
| 角色 | 頂層問題 | 支持內容 |
|---|---|---|
| CEO/BU | 為何現在應做此決策？ | 策略、競爭、替代、風險 |
| PM/RD | 哪個方案可在時窗內驗證？ | Roadmap、規格、依賴、PoC |
| 製造/QA | 如何改善且不破壞護欄？ | TOC、工況、驗收、回退 |
| 採購/SCM | 如何比較供應及全成本？ | TCO、供應風險、採購關卡 |
| CFO/EB | 投資是否符合資本條件？ | 現金流、敏感度、核准事項 |
| 內部業務主管 | 是否值得投入資源？ | KAM、MEDDPICC、貢獻、退出條件 |
Challenger六段故事用於共同探索與reframe；Minto用於明確決策及文件。可將Warmer/Reframe對應S/C，A New Way/Your Solution形成候選A，Rational Drowning與Emotional Impact提供理由及角色後果；此非固定一對一映射，保留原story_id及限制。受眾不同可調順序，不改事實。
訪談問題：您需要核准哪項決策？目前最重要的成功標準？哪些條件不可妥協？哪個假設會改變答案？誰有權核准？有哪些替代未被比較？什麼證據會推翻建議？下一步的交付與驗收是什麼？不誘導客戶同意。

## 7. 輸出契約
decision_request: {decision_id,question,answer,requested_action,authority_role,scope,deadline,conditions,alternative_refs,claim_ids,approval_ref}。
argument_tree: {tree_id,root_id,nodes:[{node_id,parent_id,statement,question_answered,relation,order,claim_ids,evidence_ids,confidence,scope,assumptions,counterevidence,validation_action}],groups:[{parent_id,relation,dimension,universe_ref,unclassified,premise_refs,rule,sample_scope,common_property,exceptions,order_basis,review_state}]}。
scqa_intro: {situation,complication,question,answer,claim_ids,limitations}。
executive_summary: {decision_ref,answer,reasons:[{node_ref,message,claim_ids}],metric_refs,alternative_refs,material_risks,unknowns,next_action_refs,access_level}。
customer_report_outline/solution_proposal_outline: {document_id,audience,access_level,decision_ref,sections:[{section_id,title,question,node_refs,claim_ids,metric_refs,limitations,action_refs}],approval_refs}。
decision_matrix: [{option_id,baseline_id,scope,scenario_refs,mandatory_gate,metric_refs,tradeoffs,risk_refs,qualification_ref,resource_ref,recommendation,claim_ids}]。
claim_traceability: [{node_id,claim_id,source_module,source_version,evidence_ids,metric_refs,access_level,as_of,review_state}]。
review_register: [{check_id,target_ref,check_type,result:pass/fail/partial/unknown,reason,counterevidence,owner,due_date,acceptance}]。
action_plan: [{action_id,owner,customer_owner,due_date,deliverable,acceptance,dependencies,risk,agreement_status,source_action_refs}]；沿用MEDDPICC/SPIN/Challenger行動ID。
stage_handoff/evidence_ledger依AGENTS/evidence-policy。完整主張欄位claim_id、statement、status、evidence_ids、confidence、as_of、scope、assumptions、counterevidence、validation_action、owner、due_date；證據欄位evidence_id、source_type、publisher、title、url_or_internal_ref、published_at、retrieved_at、locator、supported_claims、access_level。未知null，空陣列不代表不存在。
最小示例（虛構）：
```yaml
stage_id: S6
inputs: {entity_scope: "虛構A工廠", objective: "決定是否驗證候選B", as_of: "2026-12-23", audience: CFO}
findings:
  - {claim_id: MI-C1, statement: "建議先驗證需求及必要規格，不核准量產", status: RECOMMENDATION, evidence_ids: [MI-E1], confidence: medium}
evidence_ids: [MI-E1]
assumptions: [需求65件每小時, 下游充足]
unknowns: [財務核准, 認證結果]
next_actions:
  - {owner: QA, due_date: "2027-01-15", action: "提交測試計畫", acceptance: "雙方核准工況與門檻", dependencies: [資源核准], risk: "認證失敗"}
gate_status: conditional
```
示例日期及證據虛構，完整台帳另附。下游Playbook引用decision_id、tree_id、claim_ids及action_id。

## 8. 協作與衝突
| 上游模組 | 交接欄位與用途 |
|---|---|
| business-model-canvas | canvas、business_logic、dependencies；客戶商業模式 |
| michael-porter | industry_structure、force_assessments、value_chain、positioning、activity_fit；策略理由 |
| technology-roadmapping | customer_roadmap、supplier_roadmap、traceability_matrix、gap_register、milestone_network、opportunity_windows；時窗與技術 |
| theory-of-constraints | constraint_register、causal_map、focusing_plan、throughput_scenarios；因果及限制 |
| spin-selling | need_register、impact_scenarios、commitment、validation_actions；需求及共同下一步 |
| meddpicc | qualification_register、stakeholder_map、gate_register、risk_register、mutual_action_plan、resource_decision；資格及放行 |
| key-account-management | account_economics、wallet_map、account_score、portfolio_position、account_development_plan、resource_plan；我方價值與投入 |
| value-proposition-canvas | solution_mapping_matrix、solution_options、fit_register、poc_plan、value_handoff；方案與驗收 |
| value-based-selling | benefit_ledger、evc_scenarios、role_business_cases、financial_handoff、pricing_corridor；相對價值，底價內部 |
| roi-tco | comparison_basis、benefit_reconciliation、financial_metrics、scenario_register、sensitivity_register、inaction_analysis、cfo_business_case；財務對帳 |
| challenger-sale | insight_register、reframe_cards、breakthrough_cards、role_message_matrix、insight_storyline、objection_register、mutual_action_plan；洞察故事 |
十一個上游均已取得遠端交接，均draft。S6預設Minto主、Challenger協同；其他階段僅在需要結構化輸出時選用，不取代主模型。引用交接不重跑全部。若洞察與客戶確認需求衝突，保留假設並回寫SPIN；若財務口徑衝突，回寫ROI-TCO/VBS；若技術或資源不放行，限制提案範圍。以證據及目標裁決，不以敘事流暢度裁決。Router舊planned標記待Batch5整合。

## 9. 限制、紅旗與失效模式
金字塔結構不保證真實性、因果性或完整性；MECE不適合強制切割互依因果網絡。避免先射箭再畫靶、同層混用原因與行動、重複效益、假完備、演繹前提未證、歸納過度、隱藏反證、把摘要當核准、把故事當證據。探索性訪談可先問題後答案；緊急風險先揭露必要警示。若讀者需要完整技術證據，摘要加附錄而非刪除。未授權資料不外傳；重大矛盾未解保留分支。無法建立可信結論時輸出缺口及驗證計畫。

## 10. 案例與反例
正例（虛構，延續Challenger/ROI-TCO A工廠）：現行60良品/h，候選80，需求65，下游充足，1000h，每件增量貢獻NT$20，增量成本70000期初支付，收益期末，折現10%。SCQA：S現行產能60；C候選提高產能但需求上限限制收益；Q是否立即核准導入？A建議先核准有界驗證，不核准量產。理由一：需求上限使增量僅5000件，收益100000，NPV20909.09，需求60時NPV−70000；理由二：必要認證及工況尚待驗證；理由三：財務與資源尚待核准。三理由為決策檢查維度，不宣稱因果互斥。替代為現狀、非購買改善及候選B；QA提交測試計畫，財務核對需求與現金流，業務確認資源。假設日期2027-01-15，gate conditional。所有數值為情境。
反例（虛構）：摘要宣稱「立即採購B，因ROI高且客戶認同」，把需求65情境當事實，將EVC與NPV相加，忽略認證及需求60反例。修正：撤回採購建議，去重，保留負NPV情境；若認證不可補救則排除B，若未知則僅核准可逆驗證。客戶僅收資料不算Advance。
結構反例：根下分組「成本、營運成本、品質」且同一維護費重複歸類，母集合缺退役；重新按生命週期分割，品質作非財務護欄或獨立已去重成本。循環父子或孤兒節點不得放行。
桌面測試：12項JS斷言通過，涵蓋blocked/conditional/pass、有限集合MECE正反例、樹根與循環/孤兒、NPV算術。只驗證簡化結構及數值，不代表自然語言推理有效或實戰品質已驗證。

### 增量回歸向量（虛構）
| ID | 條件 | 預期 |
|---|---|---|
| M-R01 | 問題是核准試點、答案為量產 | 不匹配 |
| M-R02 | 母集合A/B/C、分組A/B及B/C | 非互斥 |
| M-R03 | 母集合A/B/C、分組A及B | 不完備 |
| M-R04 | A/B及C完整分割 | MECE結構通過 |
| M-R05 | 父子循環 | 拒絕論證樹 |
| M-R06 | 正NPV但認證未知 | 僅驗證 |
| M-R07 | 未授權底價 | 不對外披露 |
| M-R08 | 三次測試同工況 | 不外推全部工況 |

## 11. Agent 調用指令
讀AGENTS/router/evidence-policy，確認範圍、受眾、決策問題、權限及版本。依M1–M9取得最少必要交接，從證據形成答案並反向拆解待證問題。建立SCQA、論證樹及同層邏輯，逐節核對MECE適用範圍、演繹前提、歸納限制、反證與替代。引用上游ID，保持證據狀態與財務口徑。依受眾輸出第7節契約；對內外分離，重大風險靠近答案。若資料不足，答案為驗證建議；未授權或硬失敗阻擋相應行動。不得假扮Minto，不得宣稱未執行模型或測試。行動具責任、期限、驗收、依賴及風險。

## 12. 來源與版本
- R1 Barbara Minto, The Pyramid Principle: Logic in Writing and Thinking, Financial Times/Prentice Hall, 2002版書目待核對。支持金字塔、引言、演繹歸納、邏輯順序；原文及頁碼未核對。
- R2 Barbara Minto, The Minto Pyramid Principle: Logic in Writing, Thinking and Problem Solving, Minto International, 1996版書目待核對。支持問題分析與結構化溝通；原文未核對。作者網站參考入口 https://www.barbaraminto.com/ ，未外部驗證。
2026-12-23建立書目，未進行外部查核，不捏造章節頁碼。v0.1.0 draft；專案契約與測試非原著量表。未修改上游。

## 13. L5 驗收
- [ ] 原始思想與延伸已區分；核心思想來源交叉驗證待升級（全文非強制）
- [x] 核心機制、觸發及排除
- [x] 輸入輸出契約、SOP及決策規則
- [x] B2B應用及訪談問題
- [x] 缺失、風險、失效與反證
- [x] 協作依賴及交接
- [ ] 正反案例獨立驗證（12項桌面測試通過）
- [x] Agent指令及metadata
- [ ] 獨立審查、基準及實戰紀錄
維持draft，L5為設計目標。


v0.2.0：增量深化，保留既有13節與契約；新增回歸向量尚未獨立實測，完整L5認證延後，維持draft。

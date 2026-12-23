---
id: value-based-selling
name: 價值導向銷售
name_en: Value-Based Selling
type: methodology
version: 0.2.0
status: draft
language: zh-TW
maturity_target: L5
domains: [B2B, solution-consulting, pricing, business-case]
tags: [VBS, EVC, FAB, value-in-use, value-pricing, differentiation, negotiation]
use_cases: [商品價值轉換, 價格異議, 競品比較, 多角色商業論證, 價格溢價]
triggers: [已辨識需求, 候選方案, 價格比較, 投資審查]
exclusions: [非法交易, 未授權資料, 不可補救必要規格失敗]
required_inputs: [entity_scope, objective, as_of, candidate_id, known_claims]
optional_inputs: [s1_handoff, s2_handoff, s3_handoff, s4_handoff, value_handoff, alternative, baseline, pricing, seller_costs]
outputs: [value_driver_tree, value_hypotheses, benefit_ledger, evc_scenarios, pricing_corridor, role_business_cases, objection_register, realization_plan, financial_handoff, stage_handoff, evidence_ledger]
workflow_stages: [S3, S4, S5, S6]
complementary_models:
  - {id: business-model-canvas, status: draft}
  - {id: michael-porter, status: draft}
  - {id: technology-roadmapping, status: draft}
  - {id: theory-of-constraints, status: draft}
  - {id: spin-selling, status: draft}
  - {id: meddpicc, status: draft}
  - {id: key-account-management, status: draft}
  - {id: value-proposition-canvas, status: draft}
  - {id: roi-tco, status: planned}
  - {id: challenger-sale, status: planned}
  - {id: barbara-minto, status: planned}
conflicting_models: []
source_refs: [R1, R2, R3, R4, R5]
reviewed_at: null
---
# Value-Based Selling — 價值導向銷售

## 1. 執行摘要
VBS 不是高價銷售話術，而是與客戶共同辨識、設計、量化並證明使用方案對其經營成果的貢獻。Terho 等人提出三個構面：理解客戶商業模式、建構價值主張、傳達客戶價值 [R1]。先讀上游已存在的交接，確認客戶法人、平台、角色、候選方案、基準與最有利可行替代；不以商品功能或我方成本推定客戶價值。將 feature→advantage→benefit→business value 串成可反證的因果鏈，連結 need_id、outcome_id、benefit_id、requirement_id。依客戶實際收入、成本、資本及風險驅動建立價值台帳；產出受需求、瓶頸與下游能力限制，工時節省未必是現金，風險未有可信機率不強行貨幣化。以相同範圍、期間、幣別、工況比較替代方案，EVC 為替代購買價格加非價格差異價值，不等於願付價格、預算或成交價。價格走廊須同時滿足客戶保留價值與我方核准盈利底線；無交集則調整範圍、成本、條件或退出，不捏造效益。必要規格與合規不可由高價值抵銷。多角色 business case 共用同一台帳，財務確認轉換口徑，MEDDPICC 確認權限及決策流程，KAM 限制資源投入。以保守、基準、樂觀情境及損益兩平檢查敏感度，不給無校準機率。未確認數據標假設或未知，僅提供補證計畫；未核准價格、交期及收益不得承諾。輸出價值樹、差異化、EVC、價格走廊、異議處理、實現計畫及 ROI/TCO 交接。ROI/TCO 已有 draft 模組；依 Router 實際調用並記錄，不因存在即宣稱已執行。

## 2. 原始思想與源流
VBS 是跨研究與實務發展的銷售方法，不歸於單一創始人。Terho、Haas、Eggert、Ulaga (2012) 以跨產業訪談建立三構面概念，強調雙方共同參與及使用情境中的盈利潛力 [R1]；此研究不是保證每次銷售成功的因果實驗。Anderson、Narus、van Rossum (2006) 區分全利益羅列、相對優勢與聚焦重要差異的價值主張，警告未證明的利益與錯誤價值推定 [R2]。Eggert 等 (2018) 討論交換價值與使用價值的演進，價值須在客戶資源整合與使用中實現 [R3]。價值定價參考 Nagle 等定價著作 [R4]；FAB 與 SPIN 的利益區分參考 Rackham [R5]，不將本專案四層鏈冒稱原著固定模型。EVC 算式、價格走廊、情境、台帳、關卡為專案操作化，並非原研究的標準評分。

## 3. 思維模型與因果機制
### 3.1 三構面
理解：客戶如何賺錢、服務誰、受何種限制、由誰承擔成本及風險；BMC/Porter 提供背景，TOC/SPIN 提供診斷及訪談。建構：選擇能改善重要結果的可行方案，與客戶共同建立基準及價值假設，VPC 提供映射。傳達：依決策角色呈現少數有證據的重要差異，允許客戶挑戰模型並共同修正。售後驗證與回寫為專案延伸。
### 3.2 Customer Value Drivers
收入：可售量、價格、留存、上市時點；成本：材料、能源、維護、外包、實際可避免人力；資本：設備投資、庫存、應收、營運資金；風險：品質、供應、合規、停機；策略：平台共用、差異化、韌性、選擇權。每個 driver 記錄受益法人、角色、KPI、方向、基準、目標、期間、依賴及反證。資本釋放不是每年重複的利潤；非財務價值保留原單位，不為湊 ROI 編造金額。
### 3.3 FAB-BV 因果鏈
Feature 為可核實規格；Advantage 為相對明確替代方案的性能差異；Benefit 為對已辨識客戶需求的營運改善；Business Value 為改善對客戶經濟或策略目標的貢獻。例：自動校正→較少人工校正→停機縮短→若需求充足且限制解除則可售量增加。每條箭頭有必要條件、證據及反證；若下游受限，最後一段不成立。VPC 的 outcome_id 不因角色或話術不同而重建。區分 value hypothesis（待驗證）、validated potential（指定工況支持）、realized value（實際使用期間已測量），與 FACT/INFERENCE/HYPOTHESIS/UNKNOWN/RECOMMENDATION 分開記錄。
### 3.4 相對價值與差異化
先確認 next-best alternative：現狀、競品、自研、延後、流程改善或其他可行組合；客戶認可且能在時窗交付才可作參照。逐項標示 parity、positive_difference、negative_difference、unknown；必要 parity 未達即排除。聚焦少數客戶重視且可證明的差異，不以規格數量代替價值 [R2]。競品資料以合法授權來源及同工況比較，不貶抑或捏造。若替代不確定，分別計算各情境，不任選最弱競品。
### 3.5 價值創造與價值取得
客戶增量價值與供應商貢獻為不同台帳；價格是雙方價值分配之一。高 EVC 不等於客戶有預算、願意付費或我方有議價力。價值定價以客戶相對價值及市場條件為基礎，成本底線仍是內部必要約束。分群依真實使用情境及服務範圍，不以敏感個資或不公平歧視定價。不得與競爭者協調價格。

### 增量機制：價值定價與條件交換（專案操作化）
以可行替代的同等服務價格為基準，分離客戶差異價值、我方成本底線與核准價格；價值上限不是願付價格。OEM比較配方、品質、交期、庫存與開發速度的可驗證差異，避免將健康聲稱貨幣化而無證據。

## 4. 輸入契約
| 欄位 | 型別/單位 | 來源、有效性與缺失 |
|---|---|---|
| entity_scope/objective/as_of/candidate_id | 字串/ISO日期 | 必填；身份或方案不明停止定價 |
| known_claims | 主張ID陣列 | 必填，可空但僅探索 |
| s1/s2_handoff | 策略、規格、窗口引用 | 核准版本；缺則技術結論unknown |
| s3_handoff | need_register、throughput_scenarios | 客戶最近確認；缺則假設 |
| s4_handoff | qualification_register、resource_decision、resource_plan | 投入與決策核准必要 |
| value_handoff | VPC benefit/outcome/need ID及基準 | 優先引用，不重複計量 |
| alternative/baseline | 方案、版本、KPI、工況、期間 | EVC必要；缺則不計 |
| pricing | 淨價、數量、幣別、稅、付款、有效期 | 正式報價；缺則不承諾 |
| seller_costs | COGS、服務、保固、增量投入、風險、核准毛利/貢獻 | 內部限制；缺則價格底線unknown |
| financial_assumptions | 期間、折現率、匯率、稅、採用率、爬坡 | 客戶財務核准；缺則保留情境 |
資料以最近核准版本為準；無有效期標待重查。數值需單位、期間、法人、來源、條件；未知 null 而非零。未獲授權不得取得或公開成本、競品合約及個資。

## 5. 分析 SOP 與決策規則
| 步驟 | 操作 | 輸出與關卡 |
|---|---|---|
| B1 | 確認範圍、目標、角色、權限及S2–S4交接 | 不明身份blocked |
| B2 | 建立價值驅動樹、基準與可行替代 | 缺基準僅假設 |
| B3 | 逐需求建立FAB-BV及差異化 | 必要條件失敗排除 |
| B4 | 量化增量效益、成本、依賴及重疊 | benefit_ledger |
| B5 | 計算EVC、敏感度、損益兩平 | 缺必要數值不計 |
| B6 | 核對雙方經濟性與價格走廊 | 無交集重設或退出 |
| B7 | 依角色建立business case與異議驗證 | 客戶確認口徑與下一步 |
| B8 | 反方審查、交接財務模型與實現計畫 | pass/conditional/blocked |
### 5.1 量化規則
同一期間、幣別、稅基、數量、服務範圍、品質及工況比較。以替代方案 A、候選 B 表示。增量可售量=Q_B−Q_A；簡化單產品 Q=min(有效良品能力,可售需求,下游能力)×有效運行時間，三者均以每小時同口徑表示，若已是期間量不再乘時間。多品種、變動需求、爬坡需分期建模。增量產出貢獻=Q_B×(售價_B−TVC_B)−Q_A×(售價_A−TVC_A)，TVC 為完全變動成本；再扣不重疊的增量OE，與 TOC ΔNP 對帳。不可將增量營收與增量貢獻相加。
成本節省=可避免用量差×可避免單位成本；固定人力工時僅在實際減支、替代外包或可售產出有證據時轉現金，且不得同時計入同一工時的兩種收益。品質成本以避免的報廢、重工、退貨等互斥項目計；若已反映在良品量或TVC，不再加計。營運資金釋放為一次性現金流，持有成本另列且避免與折現重疊。風險差額可用 p_A×loss_A−p_B×loss_B，僅在概率與損失有可信依據、事件相依已處理時使用；否則以情境或非財務指標表示。上市提前效益需確認需求、替代時間、貢獻與蠶食，不將提前收入全當新增收入。
每個 benefit_id 指向 outcome_id、來源、受益者、期間、現金性質、歸因、依賴、重疊群組、驗證狀態。多角色共享同一收益；一個 outcome 可有不同且不重疊的財務效果，須財務核准。採用率/歸因比例需有依據，不任意乘信心分數。負效益及導入損失必須納入。
### 5.2 EVC 與差異價值
定義 P_A 為替代方案購買付款的現值或同期間未折現總額，P_B 同口徑；G 為候選相對替代的增量營運收益（不含購買價格及已另列成本）；C_A、C_B 為各自非購買成本，含導入、維護、切換、停機、退役等，與 G 不重疊。
D=G+C_A−C_B；EVC=P_A+D；客戶相對淨價值=EVC−P_B。D 可為負，EVC 可低於替代價格甚至為負。EVC 是在所列假設下使客戶相對淨價值為零的購買付款界限，不是實際WTP。若現狀無新購買付款，P_A可為有證據的零；沉沒成本排除。分期付款與長期效益重要時以共同折現率及基準日計算現值，未核准折現率不得宣稱正式NPV。單價換算須有相同交付數量與付款時點；數量未知不換算。多替代方案用各自可比EVC，最具吸引力可行替代作約束，不能任意平均。
### 5.3 價格走廊與雙方盈利
客戶要求保留最低增量淨價值 R（由客戶確認，未知不擅設），經濟上限 U=EVC−R；預算、採購規則、競爭、願付意願可能進一步降低實際上限。供應商同口徑可歸屬總成本 K，核准最低貢獻 M，底線 L=K+M；若政策採淨收入貢獻率 m，且 0≤m<1，L=K/(1−m)，不得把加成率與利潤率混用。毛利率僅用COGS，貢獻率另含可歸屬服務及投入；成本與價格同期間及付款口徑，折扣、返利、保固、運費、匯率、信用及付款風險依核准政策處理。L≤U 才有理論交集，未知任一端則 unknown；無交集不報虛構價格。實際報價須經商務核准，且客戶有權拒絕。若EVC正向仍無預算，考慮分期、縮小範圍、合法替代或延後；不得以未證明收益強推。策略性低毛利需獨立核准及停止條件，KAM高分不能自行豁免。價格底線僅內部可見。
### 5.4 情境、敏感度與驗證
保守/基準/樂觀採有來源的需求、採用、良率、成本、爬坡、時窗及付款假設；相關變數保持一致，不把不可能同時發生的極值拼成情境。無依據則 null，不提供虛假區間。單變數敏感度及關鍵聯合情境均記錄；損益兩平例：若每增量可售件貢獻 c>0，其他淨收益 H，價格溢價及額外成本 F，所需增量件數=max(0,(F−H)/c)，整件向上取整；c≤0或未知不套用。以實際可售能力及需求檢查門檻。PoC pass 不等於年度收益，需爬坡、持續性及財務確認。每個重大假設安排可反證測試及責任人。

### 增量決策與交接規則
談判採條件交換：降價對應承諾量、付款條件、規格簡化或開發費，逐項重算貢獻及現金流；不把預估量當承諾。若價格走廊無交集，調整範圍或退出；交ROI/TCO驗證，底價僅內部使用。

## 6. B2B 顧問式銷售應用
| 角色 | Business Case重點 | 中性問題與反證 |
|---|---|---|
| RD | 整合、設計時窗、重用 | 哪些工程工時能實際釋放？何種介面會失敗？ |
| QA | 良率、可靠性、失效成本 | 哪些失效成本已包含於其他指標？ |
| 製造 | 可售產出、停機、能耗 | 改善後需求與下游是否足夠？ |
| 採購 | 同範圍價格、TCO、供應 | 低價方案包含哪些服務？替換成本為何？ |
| 財務 | 現金流、成本、回收、風險 | 哪些收益可入帳？資本與費用口徑為何？ |
| BU/EB | 盈利、上市、策略與投資取捨 | 若不做，目標是否仍能達成？誰核准？ |
同一 business case 以 benefit_id 共用數字，角色版只調整重點；不同法人或部門的收益轉移不等於集團新增收益。先確認使用者、受益者、付款者、否決者；MEDDPICC Champion 必須有行動證據。
### 6.1 價格異議手冊
先確認異議是價格差、預算、現金流、證據不足、規格、採購規則、風險或談判策略，不猜測動機。對「競品便宜」核對同範圍與必要條件，再呈現差異價值及反證；若競品確實更優，承認並重新設計。對「沒有預算」確認週期及核准流程，不把ROI當預算。對「收益不可信」共同核對基準、試驗及財務口徑；對「要求折扣」先確認交換條件（數量、服務範圍、付款、期限）及核准權，不虛構限時或競爭報價。對「不需要」回 SPIN/VPC，若無重要需求則停止。每項異議記錄原話、角色、證據、假設、回應、待驗證問題、下一步及授權。
### 6.2 價值實現
提案採「客戶目標→現狀→可行替代→重要差異→量化情境→限制→驗證→下一步」。售前約定基準及驗收，售後按核准期間追蹤實際採用、KPI、現金轉換與偏差；區分供應商可控制與客戶依賴。業務負責共同確認，FAE/QA負責技術，財務核對轉換，商務核准價格，客戶權責方確認結果。行動需owner、due_date、acceptance、dependencies、risk；未定期限安排確認。遵守資源上限及 hold/no_go，禁止未核准承諾或收益保證。

## 7. 輸出契約
value_driver_tree: {nodes:[{driver_id,parent_id,role_id,metric,unit,baseline,target,period,claim_ids}],edges:[{from,to,mechanism,conditions,claim_ids}]}。
value_hypotheses: [{hypothesis_id,need_id,outcome_id,candidate_id,alternative_id,feature,advantage,benefit,business_value,validation_state,claim_ids,counterevidence,validation_action}]。
benefit_ledger: [{benefit_id,outcome_id,need_id,driver_id,beneficiary,scenario_id,period,currency,baseline,target,observed,unit,conversion_formula,amount,cash_type,overlap_group,dependencies,assumptions,claim_ids,confidence}]。
evc_scenarios: [{scenario_id,candidate_id,alternative_id,period,currency,valuation_basis,P_A,G,C_A,C_B,D,EVC,P_B,customer_net_value,assumptions,claim_ids,sensitivity}]。
pricing_corridor: {scenario_id,valuation_basis,currency,K,M,m,R,L,U,commercial_cap,feasibility,approval_ref,claim_ids,access_level}；內部限制不可外傳。
role_business_cases: [{role_id,objective,driver_ids,benefit_ids,alternative_id,criteria,objections,claim_ids,next_action}]。
objection_register: [{objection_id,role_id,statement,category,claim_ids,response,validation_action,owner,due_date,approval_ref}]。
realization_plan: [{benefit_id,baseline_ref,measurement_method,period,customer_owner,seller_owner,target,observed,variance,acceptance,dependencies,risk,claim_ids}]。
financial_handoff: {candidate_id,alternative_id,scope,as_of,periods,currency,valuation_basis,benefit_refs,cashflow_items:[{item_id,benefit_id,scenario_id,period,party,option_id,category,amount,currency,sign,recurrence,claim_ids}],discount_rate,tax_basis,fx_basis,assumptions,unknowns,sensitivity,approval_ref}；保留各方案原始現金流與增量對帳，不把EVC當收益再加一次。sign 為 inflow/outflow，amount 非負，未知 null；非現金指標另列。
stage_handoff/evidence_ledger 遵循 AGENTS/evidence-policy；主張包含 claim_id、statement、status、evidence_ids、confidence、as_of、scope、assumptions、counterevidence、validation_action、owner、due_date；證據包含 evidence_id、source_type、publisher、title、url_or_internal_ref、published_at、retrieved_at、locator、supported_claims、access_level。
最小示例（虛構）：
```yaml
stage_id: S5
inputs: {entity_scope: "虛構A工廠", objective: "比較校正方案", as_of: "2026-12-23", candidate_id: B}
findings:
  - {claim_id: VB-C1, statement: "需求上限可能限制收益", status: HYPOTHESIS, evidence_ids: [VB-E1], confidence: low}
evidence_ids: [VB-E1]
assumptions: [同工況, 需求65件每小時]
unknowns: [量產採用率, 客戶財務核准]
next_actions:
  - {owner: 財務, due_date: "2027-01-15", action: "核對可售量及貢獻", acceptance: "取得客戶核准口徑", dependencies: [需求驗證], risk: "收益高估"}
gate_status: conditional
```
示例證據與日期虛構；實際補全台帳。gate_status 不等於報價核准或成交。

## 8. 協作與衝突
| 模組 | 交接及邊界 |
|---|---|
| business-model-canvas | canvas、business_logic、dependencies；收入邏輯非實際收益 |
| michael-porter | positioning、value_chain、activity_fit；策略差異需個案驗證 |
| technology-roadmapping | traceability_matrix、gap_register、milestone_network、opportunity_windows；必要規格與時窗優先 |
| theory-of-constraints | constraint_register、throughput_scenarios、causal_map；ΔT/OE/I對帳 |
| spin-selling | need_register、impact_scenarios、commitment；顯性需求非預算 |
| meddpicc | qualification_register、stakeholder_map、resource_decision、mutual_action_plan；回寫metrics/criteria |
| key-account-management | account_economics、resource_plan、account_development_plan；回寫貢獻及資源，不混同客戶效益 |
| value-proposition-canvas | value_handoff、solution_mapping_matrix、fit_register、poc_plan、solution_options；沿用ID與驗收 |
| roi-tco (planned) | financial_handoff、benefit_ledger、情境、替代、成本及核准口徑 |
| challenger-sale/barbara-minto (planned) | 已驗證差異、角色business case、異議、下一步 |
前八模組已讀遠端交接，均draft。S5依Router預設VPC主、VBS與ROI/TCO協同；單點價值論證可選VBS主。引用交接不重跑全部。TOC與成本模型衝突時核對同一成本及期間；VPC技術契合與商業價值衝突時不跨軌抵銷；KAM高價值與MEDDPICC no_go衝突時停止該案。ROI/TCO未部署僅交接，不宣稱正式財務模型已驗證。Router舊planned標記待整合，以實際檔案為準。

## 9. 限制、紅旗與失效模式
功能堆疊、選弱競品、混用單價與期間總價、以營收當利潤、把節省工時當現金、忽略需求上限、重複計算良率與產出、將沉沒成本當可避免成本、將資本釋放每年重算、任意概率、把EVC當WTP、把毛利率當加成率、以客戶高價值豁免盈利底線、以PoC推定量產、隱藏負效益、未核准保證。必要規格不可補救、違法或未授權、無資源核准時停止相關行動；證據不足則conditional，不能輸出確定報價或ROI。重大財務、工程、合規與商務主張交權責方核准。

## 10. 案例與反例
正例（虛構）：延續A工廠，基準60良品/h，候選80，需求65，下游充足，有效運行1000h/年，每可售件貢獻NT$20且不變。增量可售5000件，G=100000元；假設無其他收益，替代購買價P_A=200000，非購買成本C_A=30000、C_B=50000，D=80000，EVC=280000。候選P_B=250000，客戶淨價值30000。客戶要求保留R=20000，U=260000；我方同期間K=190000，核准最低貢獻M=40000，L=230000，理論交集230000–260000；候選價下我方貢獻60000。均為一年未折現情境，非真實報價。損益兩平增量件數=(50000價格溢價+20000額外非購買成本)/20=3500件；需求須至少63.5件/h（其他條件不變）。若要求保留20000則需4500件。實際需客戶確認需求、採用、財務與技術驗收。
反例（虛構）：需求降至60，G=0，EVC=180000，U=160000，低於L=230000，無交集；不可用80件/h的設備速度宣稱收益。若需求未知則EVC未知，不當零。若必要認證不可取得，即使EVC高也排除。若財務發現停機節省已反映於增量產出，不再另加同一工時收益。若客戶願付上限低於經濟上限，採實際約束，不聲稱客戶必須付費。

### 增量回歸向量（虛構，尚未實測）
- VALUE-BASED-SELLING-R1: 替代價100差異價值20→EVC120
- VALUE-BASED-SELLING-R2: 底線130上限120→無交集
- VALUE-BASED-SELLING-R3: 降價無承諾量→不假設規模效益
- VALUE-BASED-SELLING-R4: 同一效益兩次→去重
- VALUE-BASED-SELLING-R5: 未核准底價→不披露

## 11. Agent 調用指令
讀AGENTS/router/evidence-policy；確認範圍、角色、版本、日期及權限。依B1–B8執行，先需求與替代再商品，沿用上游ID。建立FAB-BV及價值樹，逐項核對因果、基準、需求、成本、期間與重疊；未知null。計算EVC及雙方經濟性僅在口徑完整時進行；不把經濟上限當WTP，不越權定價。以反方情境挑戰收益與可行性，輸出第7節契約、角色business case、異議、實現計畫及前三項行動。對外內部版分離，底價不外傳。缺資料conditional/blocked；未部署模組明示，不捏造證據、承諾或成交率。

## 12. 來源與版本
- R1 Terho, Haas, Eggert, Ulaga (2012), It's almost like taking the sales out of selling—Towards a conceptualization of value-based selling in business markets, Industrial Marketing Management 41(1), 174–185. DOI https://doi.org/10.1016/j.indmarman.2011.11.011 。2026-12-23核對出版商摘要及公開作者稿摘錄，支持三構面與共同價值創造；未完整閱讀全文。
- R2 Anderson, Narus, van Rossum (2006), Customer Value Propositions in Business Markets, Harvard Business Review, March. https://hbr.org/2006/03/customer-value-propositions-in-business-markets ；https://pubmed.ncbi.nlm.nih.gov/16515158/ 。2026-12-23核對摘要，支持聚焦重要差異與證據；全文未核對。
- R3 Eggert, Ulaga, Frow, Payne (2018), Conceptualizing and communicating value in business markets: From value in exchange to value in use, Industrial Marketing Management, 80–90. DOI https://doi.org/10.1016/j.indmarman.2018.01.018 。2026-12-23核對摘要，支持使用價值及資源整合。
- R4 Nagle, Hogan, Zale (2011), The Strategy and Tactics of Pricing, 5th ed., Pearson. 書目參考，未核對原文、頁碼及版本細節；EVC與定價操作公式為本專案明示口徑，待原著核對。
- R5 Rackham (1988), SPIN Selling, McGraw-Hill. 書目參考，原文未核對；FAB-BV為專案延伸。
v0.1.0：未經產業校準；無預設價值分配比例或價格權重。上游檔案及Router未修改。

## 13. L5 驗收
- [ ] 原始思想與延伸已區分；原著全文及定價來源待核對
- [x] 核心機制、觸發及排除
- [x] 輸入輸出契約、SOP及決策規則
- [x] B2B應用與訪談
- [x] 缺失、風險及反證
- [x] 協作依賴及交接
- [ ] 正反案例獨立驗證（數值桌面測試另執行）
- [x] Agent指令及metadata
- [ ] 獨立審查、基準及實戰紀錄
維持draft，L5為設計目標。


v0.2.0：增量深化，保留draft；來源交叉驗證、獨立測試及正式L5驗收延後，全文非強制。

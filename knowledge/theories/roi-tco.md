---
id: roi-tco
name: 投資報酬率與總持有成本
name_en: ROI / Total Cost of Ownership
type: theory
version: 0.2.0
status: draft
language: zh-TW
maturity_target: L5
domains: [B2B, corporate-finance, solution-consulting, procurement]
tags: [ROI, TCO, NPV, IRR, payback, CAPEX, OPEX, LCC, cashflow, sensitivity]
use_cases: [商品導入, 投資審查, 競品比較, 維持現狀, CFO商業論證]
triggers: [候選方案, 客戶效益, 成本比較, 資本預算]
exclusions: [未授權資料, 不可補救必要條件失敗, 無法界定比較範圍]
required_inputs: [entity_scope, objective, as_of, candidate_id, alternative_id, horizon, currency]
optional_inputs: [financial_handoff, value_handoff, throughput_scenarios, benefit_ledger, cost_data, discount_rate, tax_basis, fx_basis, roadmap, resource_decision]
outputs: [comparison_basis, cost_ledger, benefit_reconciliation, cashflow_schedule, financial_metrics, scenario_register, sensitivity_register, inaction_analysis, cfo_business_case, stage_handoff, evidence_ledger]
workflow_stages: [S4, S5, S6]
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
  - {id: challenger-sale, status: planned}
  - {id: barbara-minto, status: planned}
conflicting_models: []
source_refs: [R1, R2, R3, R4, R5]
reviewed_at: null
---
# ROI/TCO — B2B 投資與生命週期經濟性

## 1. 執行摘要
財務論證不是把商品優點加總為ROI，而是比較同一客戶在可行方案下的增量現金流及必要非財務條件。先確認法人、決策目的、基準日、功能範圍、使用量、期間、幣別、稅與折現口徑；列維持現狀、競品、自研、延後及候選方案，排除不可補救必要規格或合規失敗。以VPC value_handoff、VBS financial_handoff/benefit_ledger及TOC throughput_scenarios建立成本與效益台帳，沿用ID、去重、保留負效益。TCO衡量同等服務的取得、導入、運作、維護、替換及退役成本，區分未折現總額與現值；收益不混入TCO。ROI按證據規範為(期間效益−期間成本)/期間成本，增量成本非正或未知時不計該口徑。NPV將各期增量淨現金流折回同一基準日；互斥可行方案以同口徑NPV及資本限制比較，不以最高IRR或ROI直接決定。IRR為NPV零點，非典型現金流可能多根或無根；回收期忽略回收後收益，未折現版本也忽略時間價值。成本與現金流分離CAPEX、OPEX、營運資金、稅、殘值；折舊非現金，僅透過適用稅效應入現金流。需求不足時產能提升未必帶來可售產出；工時不等於現金。以情境、敏感度、損益兩平及延後成本檢驗結論，無證據不給概率。未知不補零；缺折現率不宣稱正式NPV。客戶與我方經濟性分開，MEDDPICC核對決策權與預算，KAM核對資源。輸出CFO摘要、可追溯現金流、方案比較、風險與核准行動。重大缺口conditional/blocked，不承諾收益。

## 2. 原始思想與源流
折現現金流源於資本跨期價值與投資選擇，Fisher的利息理論及現代公司理財教材提供基礎[R1,R2]。NPV、IRR、回收期是資本預算方法，並非同一指標。TCO在採購研究中強調購買價格之外的取得與使用成本[R3]；生命週期成本可參考NIST手冊與IEC dependability標準[R4,R5]。其公共工程或可靠度情境不能直接移植所有假設。ROI有多種實務口徑，本專案採evidence-policy定義，非會計ROIC、ROA或TOC ROI。Cost of Inaction、效益去重、CFO輸出、關卡與敏感度流程為本專案整合設計，不冒稱單一作者原創。

## 3. 思維模型與因果機制
### 3.1 比較邊界
以客戶法人或核准合併範圍、平台、版本、功能、品質、交付量、服務水準、期間、幣別、付款條件建立comparison_basis。現狀不是零成本；包含必要維護、替換、故障、合規及產能限制。沉沒成本排除，現有資產可出售或轉用的機會成本視決策納入。不同壽命以共同服務期間含替換及期末殘值比較；等額年成本僅在服務等價、可重複替換假設成立時使用。無法等價則保留非財務差異及情境，不只比較單價。
### 3.2 成本樹與現金流
取得：設備、零件、授權、物流、稅費；導入：設計、NRE、驗證、認證、安裝、訓練、切換停機；使用：材料、能源、人工、維護、耗材、訂閱、備件；風險：報廢、保固、停機、供應中斷；退出：拆除、資料遷移、處置、殘值。每項標固定/變動、一次/經常、現金/非現金、成本承擔方及時點。CAPEX是資本性支出，OPEX是營運費用；會計分類依客戶政策，不以一次性等同CAPEX。折舊攤銷不再作現金支出；稅盾僅在可利用且有核准稅率時列。營運資金增加為流出，減少為流入，期末回收須有依據。應收應付與付款時間影響現金流；不把收入認列時點直接當收款。融資現金流與折現率須一致，企業自由現金流用適當資本成本，不再扣利息造成重複；股東現金流另建口徑。
### 3.3 效益樹
增量可售貢獻、可避免成本、資本釋放、可證明風險減少、殘值差；策略與合規等不可貨幣化者獨立列示。TOC的ΔT=Δ(銷售−完全變動成本)，ΔNP_TOC=ΔT−ΔOE，不等於自由現金流；再橋接稅、資本、營運資金、付款及非現金項。需求、下游、採用率、爬坡、品質及時窗為必要條件。局部效率可有獨立成本價值，但不可自動推定全系統產出。
### 3.4 證據與歸因
每項現金流追溯benefit_id/outcome_id/need_id、成本ID、claim_ids及來源；同一經濟效果在同一法人、期間、情境只計一次。相同outcome可有不同不重疊效果，須有財務確認。不同角色共享收益，不相加；集團內部轉移抵銷。客戶價格流出與供應商收入分開，不合併為客戶收益。實際測試結果、預測與已實現現金流分離。

### 3.5 OEM/ODM雙方經濟性與現金風險
分開品牌商與製造商現金流；製造商單位貢獻＝代工淨價−增量原料、包材、加工及其他變動成本，固定專案費用、模具、研發、檢驗及報廢依實際歸屬另列。預估銷量不得直接當承諾量，MOQ不等於年度訂單。現金週期可用DIO＋DSO−DPO輔助診斷，須同期間與口徑；實際資金需求以逐期收付款、備料、庫存及預收款計算。客戶端零售毛利不能代替我方代工毛利。

## 4. 輸入契約
| 欄位 | 型別/單位 | 來源及缺失 |
|---|---|---|
| entity_scope/objective/as_of | 字串/ISO日期 | 必填，身份不明blocked |
| candidate_id/alternative_id | 方案ID | 必填；缺可行替代不做相對結論 |
| horizon/currency | 期間數與單位/ISO幣別 | 必填；期間不一致先正規化 |
| financial_handoff | VBS原始方案現金流、benefit_refs、valuation_basis | 優先引用；若只有PV不可再次折現 |
| value_handoff/benefit_ledger | 效益ID、基準、目標、轉換、重疊群 | 缺則待驗證 |
| throughput_scenarios | Q/T/OE/I、期間、幣別 | 核對可售量及成本 |
| cost_data | 金額、單位、日期、數量、付款、稅、版本 | 正式報價/財務；缺值null |
| discount_rate | 每期小數、名目/實質、稅前/後 | 財務核准；未知不計正式NPV |
| tax_basis/fx_basis | 稅率、可抵扣性、匯率日期/情境 | 客戶財務；缺則明示稅前/單幣情境 |
| roadmap/resource_decision | 時窗、依賴、放行、預算 | 工程與商務核准 |
| acceptance | 技術/財務驗收、責任人、日期 | 未知conditional |
時效依正式報價有效期、財務最近核准版本、規格版本及客戶確認日；無有效期標待重查。未知null，明確零須證據。貨幣精度依幣別，計算中不提前四捨五入。資料缺失可做符號公式或有依據情境，不填虛構數字。

## 5. 分析 SOP 與決策規則
| 步驟 | 操作 | 輸出/判斷 |
|---|---|---|
| F1 | 確認決策範圍及可行替代 | comparison_basis；硬條件失敗排除 |
| F2 | 讀上游ID與財務口徑 | 缺基準僅探索 |
| F3 | 建成本樹與效益去重 | cost_ledger、benefit_reconciliation |
| F4 | 逐方案逐期建立現金流 | 原始流與增量流對帳 |
| F5 | 計算TCO、ROI、NPV、IRR、回收 | 適用性與缺失原因 |
| F6 | 敏感度、情境、延後與損益兩平 | 門檻、風險及反證 |
| F7 | 核對資本限制、資格、資源與非財務條件 | 建議/conditional/blocked |
| F8 | CFO摘要、財務審核與實現追蹤 | S5/S6交接 |
### 5.1 現金流與TCO
t=0為基準日，t=1..N為等長期末；若實際日期重要，使用明示日數基準的日期折現，不混用期末假設。每方案每期現金流 CF_o,t=流入−流出；增量 ΔCF_t=CF_B,t−CF_A,t。TCO_o=Σ成本現金流出−成本相關回收（如殘值）；另列gross cost與recoveries，排除營運收益，稅口徑一致。PV_TCO=Σ(成本−回收)/(1+r)^t。TCO savings=TCO_A−TCO_B；百分比僅在TCO_A>0且完整時為差額/TCO_A。若服務量不同，總成本及每可比服務單位成本並列，不能以單位成本掩蓋總支出。等額年成本 EAC=PV_TCO×r/[1−(1+r)^(-N)]，r=0時PV_TCO/N，N>0且可比替換假設成立。
### 5.2 ROI
依evidence-policy，ROI=(B−C)/C，B為期間效益、C為期間成本，C>0且均完整。明示是全案或相對增量、未折現或PV版本；預設未折現。增量口徑可把可避免替代成本列效益或抵減成本，但不得兩者同時；分母定義必須揭露。本專案預設增量正成本為各期額外成本之和、效益含各期可避免成本及增量收益，避免以淨成本為零掩蓋投入；若採淨成本分母另標。負效益以成本或負收益列一次。零/負/未知分母回傳null與原因，不宣稱無限ROI。不可與TOC (T−OE)/I直接比較。
### 5.3 NPV
NPV=Σ ΔCF_t/(1+r)^t，r為同期間折現率且r>−1。名目現金流配名目率、實質配實質率；(1+r_nominal)=(1+r_real)(1+inflation)。年有效率轉月率=(1+r_annual)^(1/12)−1。稅前/後及幣別匹配；未知率只給未折現或有來源情境。正NPV表示在指定假設及門檻下相對替代有價值，非保證。互斥方案在共同基準比較NPV，若資本有限需另做組合及資源約束，不只依比率排序。
### 5.4 IRR
IRR解ΣΔCF_t/(1+IRR)^t=0。典型現金流初期負、後續非負且至少一正，可用括區二分求根；先檢查符號、區間與殘差，記錄容差、搜尋區間及失敗原因。非典型多次變號可能多根或無根，例如[-100,230,-132]在10%與20%均為零點；預設不報單一IRR，改用NPV曲線或經財務核准的MIRR。MIRR需明示融資率與再投資率，不自動套用。無初期投資、全同號或無根回null。IRR與NPV排名衝突時，互斥可行方案以同口徑NPV及限制為主。
### 5.5 Payback Period
逐期累計ΔCF，初始投資負且首次累計≥0的期數為簡單回收期；若期內均勻流入假設成立，可用前一期數+未回收額/當期正流量插值。期末一次收款不得插值。折現回收期用折現流量同法。未回收標not_recovered，未知標unknown，初始無負投資標not_applicable；後續再轉負須揭露，首次回收不代表持續回收。回收期忽略回收後收益，不能替代NPV。
### 5.6 Cost of Inaction
區分永久維持現狀與延後導入。永久不作為的機會成本=NPV(立即方案相對現狀)，可為負；不額外加進同一方案NPV。延後成本=NPV(立即)−NPV(延後)，同基準日及共同期間，延後方案含維護、價格變化、爬坡、失去需求、替換、殘值及可能改善；若延後有價值可為負。不得把全部現狀成本稱可避免成本，或以未證明損失製造急迫感。若期限後商機消失須以Roadmap證據支持。
### 5.7 損益兩平
單產品固定成本F、單價p、變動成本v，p>v時Q*=F/(p−v)，整件向上取整；p≤v且F>0無有限正向門檻。B2B增量方案用額外成本F、其他不重疊收益H、每增量可售件貢獻c>0，Q*=max(0,(F−H)/c)；與需求、有效能力及時窗核對。跨期投資以NPV=0求關鍵變數門檻，若非線性或不單調需多區間分析，不套單一線性公式。門檻不是預測。
### 5.8 情境與敏感度
保守/基準/樂觀採有依據的需求、採用率、良率、運行時數、成本、匯率、折現率、導入延遲、殘值；相關變數聯動，禁止拼接不可能情境。單變數敏感度固定其餘條件，記錄範圍、NPV/ROI變化、翻轉門檻；聯合壓力測試檢查需求下降與延遲同時發生。可依NPV變化排序tornado，不以排序當機率。風險期望損失需有可核對概率、暴露、相依及損失；否則情境或非財務。無校準不做蒙地卡羅或精確成交率。情境不能取代實際驗證。
### 5.9 財務對帳與去重
先保留各方案原始金額，再產生差額；不得把VBS已算差額與原始流同時計入。以party+scenario+period+economic_effect識別重疊，benefit_id及overlap_group追溯；相同ID重複匯入去重，金額衝突則停止合計並請權責方裁決。TOC增量營收與ΔT不可相加，TVC已扣材料不得再列材料節省；良率已反映可售量不得再列同一報廢價值；工時若轉產出不可再列同一工時現金節省。VPC測試結果不是財務流，VBS EVC不是額外收益；同一未折現或PV口徑下，EVC−P_B=G+C_A−C_B+P_A−P_B，應與相對淨價值對帳。若差異來自稅、營運資金、時間或範圍，建立bridge逐項說明。現金流總額與台帳對帳差異須在財務核准容差內，未核准容差不自設。客戶與我方貢獻分帳，內部底價不對外。

### 5.10 合約情境與下行風險
建立最低承諾量、預測量、上行情境及零續單情境；測試價格階梯、原料漲價、良率、退貨、帳期與一次性開發費。每期現金流保留收付款時間及期末營運資金回收假設；以最低累積現金流辨識資金缺口。正NPV仍須通過品質、法規、資源及信用關卡。損益兩平量僅在正單位貢獻且固定成本範圍穩定時使用；以價格底線、最小承諾量、開發費及價格調整條款作談判輸入，不將未核准底價對外揭露。

## 6. B2B 顧問式銷售應用
| 角色 | 驗證問題 |
|---|---|
| RD/FAE | 何時可量產？NRE、重驗及替換成本有哪些？ |
| QA | 失效成本如何記錄？是否已含於良率或保固？ |
| 製造 | 需求及下游能吸收多少新增良品？工時能否實際減支？ |
| SCM/採購 | 報價包含哪些服務？付款、庫存、EOL與第二來源成本？ |
| Finance/CFO | 折現率、稅、CAPEX政策、資本預算及驗收口徑？ |
| BU/EB | 不作為及延後有何替代？哪項門檻會改變決策？ |
CFO-Level Business Case順序：決策請求及金額→可行替代與共同口徑→現金流與TCO→NPV/ROI/IRR/回收及適用限制→關鍵假設與壓力情境→非財務必要條件→核准與實現計畫。客戶版僅含授權資料；內部版另列我方毛利、貢獻、FAE投入及KAM資源。高NPV不等於預算、Champion或訂單。PoC先約定KPI、測試工況、轉換口徑與責任人，量產後依期間核對實際採用及現金流偏差。若財務不認可基準，回SPIN/VPC補證，不以漂亮ROI強推。每個行動列owner、due_date、acceptance、dependencies、risk。

## 7. 輸出契約
comparison_basis: {entity_scope,party,objective,as_of,base_date,option_ids,horizon,period_unit,currency,tax_basis,fx_basis,discount_rate,rate_basis,service_scope,volume,valuation_basis,approval_ref}。
cost_ledger: [{cost_id,option_id,scenario_id,party,period,category,capex_opex,cash_type,recurrence,amount,currency,sign,quantity,unit_cost,claim_ids,access_level}]。
benefit_reconciliation: [{benefit_id,outcome_id,need_id,source_item_ids,party,scenario_id,period,overlap_group,amount,currency,disposition:included/excluded/pending,reason,bridge_ref,claim_ids}]。
cashflow_schedule: [{option_id,scenario_id,party,period,date,inflows,outflows,net_cf,incremental_cf,cumulative_cf,discount_factor,pv_cf,item_ids,claim_ids}]；增量流另以baseline_id識別；缺值null，不自動加總未知。
financial_metrics: [{option_id,baseline_id,scenario_id,party,metric,value,unit,valuation_basis,formula_ref,numerator,denominator,rate,applicability,status,reason,claim_ids}]；metric為TCO/PV_TCO/EAC/ROI/NPV/IRR/payback/discounted_payback等，status為calculated/unknown/not_applicable/not_recovered/ambiguous，與主張狀態分開。
scenario_register: [{scenario_id,assumptions,dependencies,claim_ids,metric_refs}]。
sensitivity_register: [{variable,unit,base,range,scenario_refs,metric,impact,threshold,method,claim_ids}]。
inaction_analysis: {immediate_ref,status_quo_ref,delay_ref,common_horizon,permanent_opportunity_cost,delay_cost,currency,assumptions,claim_ids}。
cfo_business_case: {decision_request,option_refs,metric_refs,capital_required,nonfinancial_gates,risks,approval_roles,realization_actions,unknowns,claim_ids}。
stage_handoff/evidence_ledger遵循AGENTS/evidence-policy；主張完整欄位claim_id、statement、status、evidence_ids、confidence、as_of、scope、assumptions、counterevidence、validation_action、owner、due_date；證據完整欄位evidence_id、source_type、publisher、title、url_or_internal_ref、published_at、retrieved_at、locator、supported_claims、access_level。
最小示例（虛構）：
```yaml
stage_id: S5
inputs: {entity_scope: "虛構A工廠", objective: "導入財務比較", as_of: "2026-12-23", candidate_id: B, alternative_id: A, horizon: 1, currency: TWD}
findings:
  - {claim_id: F-C1, statement: "指定情境下增量NPV為正", status: INFERENCE, evidence_ids: [F-E1], confidence: low}
evidence_ids: [F-E1]
assumptions: [需求65件每小時, 年折現率10%, 期末收益]
unknowns: [客戶財務核准, 實際付款, 量產採用]
next_actions:
  - {owner: 財務, due_date: "2027-01-15", action: "確認現金流及折現口徑", acceptance: "取得客戶財務確認", dependencies: [需求驗證], risk: "效益高估"}
gate_status: conditional
```
示例證據與日期虛構；完整台帳另附。gate_status表示交接充分性，不等於投資核准。

## 8. 協作與衝突
| 模組 | 交接及邊界 |
|---|---|
| business-model-canvas | canvas、business_logic、dependencies；收入模式非現金預測 |
| michael-porter | value_chain、positioning、activity_fit；策略取捨與替代 |
| technology-roadmapping | traceability_matrix、gap_register、milestone_network、opportunity_windows；時窗決定現金流 |
| theory-of-constraints | constraint_register、throughput_scenarios；ΔT/OE/I橋接現金流 |
| spin-selling | need_register、impact_scenarios、commitment；基準及需求待驗證 |
| meddpicc | qualification_register、gate_register、resource_decision、mutual_action_plan；回寫metrics/criteria |
| key-account-management | account_economics、resource_plan、account_development_plan；我方盈利分帳 |
| value-proposition-canvas | value_handoff、solution_options、fit_register、poc_plan；沿用outcome/benefit ID |
| value-based-selling | financial_handoff、benefit_ledger、evc_scenarios、pricing_corridor；去重及EVC對帳 |
| challenger-sale/barbara-minto (planned) | CFO摘要、已核實洞察、替代、行動 |
九個上游均已取得遠端交接；S5預設VPC主、VBS及ROI/TCO協同，單點財務分析可選本模組主。引用交接而非每次重跑。技術硬條件不能由NPV抵銷；MEDDPICC hold/no_go不因ROI解除；KAM高價值不豁免資源核准。衝突以同口徑證據及客戶目標裁決，無法裁決保留分支。Router舊planned標記待Batch5整合。

## 9. 限制、紅旗與失效模式
混用會計利潤與現金、折舊重扣、利息與WACC重扣、名目實質不匹配、期間或幣別混用、PV再次折現、未知補零、忽略現狀維護、以沉沒成本阻止合理替換、將收益混入TCO、以營收當貢獻、產能當需求、重複計效益、以IRR單獨排序、多根IRR、回收期忽略後續損失、以正NPV保證成交。必要規格失敗或違法則排除；缺基準、折現率、付款或稅口徑時降級相關指標；重大財務主張須客戶財務核准。非財務必要條件獨立放行，不強行貨幣化安全或合規。

## 10. 案例與反例
正例（虛構，延續VBS A工廠）：基準60良品/h，候選80，需求65，下游充足，1000h，每件貢獻NT$20。增量5000件、收益100000。A購買200000、非購買30000，B購買250000、非購買50000；TCO_A=230000，TCO_B=300000，增量成本70000。為示範折現，另假設全部差額成本t0支付、收益t1收取，年率10%，稅前、無其他現金流。ΔCF=[−70000,100000]，未折現淨值30000，ROI=42.8571%，NPV=20909.09，IRR=42.8571%。若收益均勻收取，簡單回收0.7年；若僅期末收款，回收1年。未折現EVC=280000，EVC−250000=30000，與未折現淨值一致，不再加EVC。損益兩平3500件，需求至少63.5件/h；折現損益兩平需3850件（成本t0、收益t1）。所有數字為模擬，不是客戶核准。
反例：需求降60，增量收益0，NPV=−70000，ROI=−100%，無回收、典型IRR無根；需求未知則不計。即使候選能力80也不能保證收益。若必要認證失敗，排除方案。
多期例（獨立虛構）：ΔCF=[−150000,60000,60000,60000]，r=10%，NPV=-788.88，IRR=9.7010%，均勻流入假設下回收2.5年；正ROI20%但NPV負，顯示時間價值與門檻的重要性。非典型[-100,230,-132]有兩根，不能報唯一IRR。延後例：共同兩年期間，立即流[-70000,100000,0]，延後[0,-70000,100000]，假設完全相同收益且無其他差異，延後成本=1900.83（10%）；真實情境須核對維護、需求、期末與時窗。
桌面測試：21項JS斷言全部通過，涵蓋ROI、NPV、IRR、回收、缺值、折現率、非典型流、TCO、EVC對帳、需求上限、損益兩平、延後及ID去重。ID去重僅測集合基本行為，不代表經濟重疊已自動辨識。獨立基準與實戰待完成。

### 增量桌面檢查（虛構）
| ID | 條件 | 預期 | JS簡化斷言 |
|---|---|---|---|
| F01 | 淨價50、變動成本35 | 單位貢獻15 | pass |
| F02 | 固定開發費30000、貢獻15 | 損益兩平2000 | pass |
| F03 | DIO40、DSO60、DPO30 | 現金週期70日 | pass |
| F04 | 期初-100、期末121、折現10% | NPV10 | pass |
| F05 | 現金流-100,-20,+150 | 最大資金缺口120 | pass |
| F06 | 貢獻負數 | 擴量增加虧損 | pass |
僅驗證簡化算術、集合或狀態標籤；不代表完整Agent、語義或實戰驗收。

## 11. Agent 調用指令
讀AGENTS/router/evidence-policy；確認範圍、方案、期間、幣別、權限及版本。依F1–F8執行；先硬條件再經濟性。沿用VPC/VBS/TOC ID，保留原始流、增量流、重疊裁決及財務bridge。逐指標檢查適用性、單位、時點及缺值；禁止虛構折現率、概率、收益或預算。反方檢查現狀、需求、導入延遲、負效益、重複與資本限制。輸出第7節契約及CFO摘要，列核准責任、期限、驗收、依賴與風險；對外內部分離。未部署模組不得宣稱調用，未核准不得保證收益。

## 12. 來源與版本
- R1 Irving Fisher (1930), The Theory of Interest. 跨期價值理論書目；原文未核對。
- R2 Brealey, Myers, Allen, Principles of Corporate Finance, McGraw-Hill. 資本預算、NPV、IRR、回收期參考；版次、頁碼及原文待核對。
- R3 Lisa M. Ellram (1995), Total cost of ownership: an analysis approach for purchasing, International Journal of Physical Distribution & Logistics Management 25(8), 4–23. DOI https://doi.org/10.1108/09600039510099928 。採購TCO書目，未外部核對。
- R4 NIST Handbook 135, Life-Cycle Costing Manual for the Federal Energy Management Program. 生命週期成本及折現參考；版本及原文待核對。
- R5 IEC 60300-3-3, Dependability management — Application guide — Life cycle costing. 生命週期成本標準書目；版本及原文待核對。
2026-12-23建立書目，未進行外部來源查核；不捏造頁碼或聲稱符合特定標準。公式依一般財務數學及專案evidence-policy操作化。v0.1.0 draft；未修改上游或Router，無產業校準。

## 13. L5 驗收
- [ ] 原始思想與延伸已區分；外部書目及原文待核對
- [x] 核心機制、觸發及排除
- [x] 輸入輸出契約、SOP及決策規則
- [x] B2B應用與訪談
- [x] 缺失、風險及反證
- [x] 協作依賴及交接
- [ ] 正反案例獨立驗證（桌面數值測試已通過）
- [x] Agent指令及metadata
- [ ] 獨立審查、基準及實戰紀錄
維持draft，L5為設計目標。


v0.2.0：增量深化；原著全文逐項核對不作本輪門檻，獨立驗收及來源升級保留。維持draft。

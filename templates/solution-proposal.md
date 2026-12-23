---
id: solution-proposal-template
version: 0.1.0
status: draft
language: zh-TW
maturity_target: L5
type: template
---
# Solution Proposal｜解決方案與商業價值提案

## 1. 使用契約
本模板為 S5–S6 呈現層，承接 S1–S4 與 Solution Consulting C1–C12，不是新分析模型。以特定法人、BU、應用、opportunity_id、candidate_id、版本、情境、基準日及決策目的為範圍。必要輸入 solution_manifest、decision_package、需求與方案引用、證據台帳、權限；缺失則內部草稿標未知，不能自行補造。選擇最少必要模組，先讀索引/摘要再讀必要契約；無模組 unavailable，selected 不等於 executed。上游原物件不可覆寫。

模式 internal_strategy：完整內部策略、盈利、資源及攻防；customer_formal：只輸出授權客戶內容；executive_brief：預設外部安全，聚焦決策、價值、替代、重大風險與下一步，內部擴充須明確授權。模式與 audience、分析模式、發布狀態獨立。外部正式版不等於正式報價或合約。三種模式共用相同事實，不因摘要刪除重大限制。

## 2. 版本快照（承接 5.5-A，未重新讀取）
| 路徑 | Blob SHA | 行範圍 |
|---|---|---|
| AGENTS.md | ca1c6704b4fcb9be6ca38984a21887956c6d534b | 1–80 |
| engine/router.md | 0393ea08ba51e80e572caac6bccdab9bf96b6795 | 1–100 |
| engine/evidence-policy.md | 4493e5c932ea202680f44eefdceef23006009758 | 1–100 |
| playbooks/solution-consulting.md | 37add526124af6162e54116b7899cc7623e9b887 | 65–155;112–126 |
| playbooks/opportunity-discovery.md | e129f9cf1c2ae7b57518e6825cb043febae0d935 | 44–68 |
| templates/customer-report.md | 660395130224a2be0b3c39d65ee8df33474d96f2 | 35–110;110–140 |
| knowledge/masters/barbara-minto.md | d370f9d08abdacde93bfb3f1c1ea207375154094 | 111–136 |
| knowledge/methodologies/challenger-sale.md | 62168ee6eab9c185e3ebbb8fa539ace83733e8b4 | 120–143 |
| knowledge/theories/value-proposition-canvas.md | ddd35e8ad5fe338020656fde669f4d40dda77440 | 113–137 |
| knowledge/methodologies/value-based-selling.md | 49b4fe720703fe6c643a03d56485ced765b045f0 | 108–133 |
| knowledge/theories/roi-tco.md | 4cc6e1273c4c3316240df4ce887496c603ed18ee | 110–135 |
| knowledge/theories/technology-roadmapping.md | 4bbad139705e727887ef8384f89822cb3a8d6399 | 119–147 |
| knowledge/methodologies/meddpicc.md | 38a633e3b30c6335138c5a4af8b8eb5fb58f82cf | 141–165 |
| knowledge/methodologies/key-account-management.md | 4a9d57c2642d9d81819a8e619cb0a64f5583fbee | 140–164 |

## 3. 可執行正文與 bindings
占位符語法為雙大括號包住 Pxx.field，僅字典鍵，不執行程式。每節下列占位符為實際正文；其後說明為綁定規則，不輸出至客戶。每列引用 claim_refs、必要 metric_refs、版本、工況、時點、限制。未知 null 顯示待驗證，不適用附理由，未要求/延後與 gate 分開；零保留。外部禁止直接序列化原物件。

### P00｜提案識別（C1；S5–S6）
{{P00.header}}
solution_manifest、proposal_manifest：客戶法人/BU、應用、商機、候選方案、版本、基準日、有效期、受眾、目的、核准範圍、文件狀態。未確認有效期標待確認；不推定法人或承諾。

### P01｜Executive Summary（C11；S6）
{{P01.summary}}
Minto decision_request、executive_summary、argument_tree、scqa_intro：Answer First，決策請求、權責、最多三個主要理由、替代、重大風險、未知、期限與下一步。SCQA 情境→變化→問題→答案；論證樹單根、無循環、理由同層且有證據；MECE 僅限明確分類全集。Why Change/This Solution/Now 不強制補滿，不能虛構急迫性。四維獨立：客戶所得價值、我方盈利、帳戶戰略價值、商機資格。

### P02｜Commercial Insight（C1/C11；S3/S6）
{{P02.insight}}
Challenger insight_register、reframe_cards、insight_storyline、role_message_matrix：既有認知→訊號→機制→後果→決策規則→替代。六段 warmer/reframe/rational_drowning/emotional_impact/new_way/your_solution 依適用性使用；角色化共用事實，揭露替代解釋與反證，不施壓。insight state 不等於 SPIN need 或採購承諾。

### P03｜需求與成功標準（C2；S3/S5）
{{P03.requirements}}
need_register、customer_profiles、solution_mapping_matrix：need_id、角色、情境、job/pain/gain、需求狀態、驗證狀態、requirement_id、必要性、優先、基準、目標、單位、工況、驗收人、來源、反證。客戶自述與獨立驗證分離；未知必要性不得當選配；需求不等於預算。

### P04｜Solution Architecture（C3；S5）
{{P04.architecture}}
solution_architecture_matrix 每列 opportunity_id×candidate_id×requirement_id×context，保留 mapping_id、need_id、role_ids、requirement_level、component_refs、interface_refs、capability_version、gap_ref、fit_ref、window_ref、test_refs、outcome_id、benefit_refs、metric_refs、commercial_ref、delivery_refs、claim_ids、counterevidence、owner、validation_action。列系統邊界、輸入輸出、依賴、介面、共同工況、安全、排除項；元件通過不等於整機通過。多列同成果不加總。

### P05｜商品組合與 BOM（C3；S5）
{{P05.bom}}
component_register、interface_register、proposal_bom：SKU、版本、數量、單位、規格、供應狀態、替代料、相容條件、價格引用、核准、需求與證據。工程/報價/交付 BOM 分版本及用途；不得以替代料自動取代核准料；數量未知不填零；價格須對應同 BOM 版本、幣別、有效期及計價單位。外部只顯示授權料號、規格及價格。

### P06｜替代方案與取捨（C4；S5）
{{P06.options}}
solution_options、decision_matrix：現狀、流程改善、自研、競品、標準品、客製（適用才列）；比較同服務範圍、版本、必要條件、成本情境、四軸 fit、時窗、風險及取捨。need/technical/outcome/commercial 獨立；不可平均硬差距；無可行方案明示不採用。不可比保留分支。

### P07｜技術差距與 Design-in（C5；S2/S5）
{{P07.roadmap}}
customer_roadmap、supplier_roadmap、traceability_matrix、gap_register、milestone_network、opportunity_windows：需求、能力、版本、單位、工況、必要性、差距、解法、責任、期限、驗收。最小規格 margin=guaranteed−required，最大規格反向；條件不可比 unknown。released/committed/planned/speculative/unknown 分開；未授權 Roadmap 不外傳。最晚開始 D−L−B，L 為 DAG 最長依賴路徑，B 非重複緩衝；Slack=最晚−最早；同日曆，資源衝突另查。負 Slack 未確認改期 hold；日期未知 null。樣品、驗證、認證、Design-in、Design-win、AVL、PO、量產、收入各自記錄，可並行。

### P08｜PoC 與驗收（C6；S5）
{{P08.poc}}
VPC poc_plan 原契約及 Consulting extension：test_id、候選/版本、需求、假設、基準、工況、樣本依據、量測、指標/單位/方向/門檻/容差/必要性、護欄、雙方責任、期限、預算、核准、停止/回退、結果及證據。護欄失敗立即停止；資料無效或必要測試缺失 inconclusive；必要條件失敗 fail；全部必要及護欄通過才 pass。不得事後改門檻；新版本重新核准。PoC 不等於認證、量產或採購。

### P09｜FAB-BV（C7；S5）
{{P09.value}}
value_hypotheses、value_driver_tree、value_handoff、benefit_ledger：已驗證 Feature→相對替代 Advantage→需求 Benefit→可量測 Business Value。每項 need_id、outcome_id、benefit_id、受益人、基準/目標/觀察、單位/期間、機制、財務轉換、反證、信心。單產品可售量=min(良品能力,需求,下游)×工時；多產品另查共享資源。未售產出及未變現工時非現金效益；TOC 系統約束另驗證。

### P10｜EVC、ROI、TCO、NPV（C8；S5）
{{P10.financials}}
{{P10.sensitivity}}
引用 evc_scenarios、financial_handoff、comparison_basis、cost_ledger、benefit_reconciliation、cashflow_schedule、financial_metrics、scenario_register、sensitivity_register、inaction_analysis、cfo_business_case。每列 option/baseline/scenario/party、期間、幣別、稅、匯率、折現、服務、量、估值口徑、值、狀態、假設及證據。EVC=P_A+G+C_A−C_B；G 不含購置及非購置成本，C 非購置成本；客戶淨價值=EVC−P_B，非願付價。TCO=同服務成本總和，PV_TCO=Σ成本/(1+r)^t；NPV=Σ增量CF/(1+r)^t；ROI=(增量效益−增量成本)/增量成本，成本非正或未知不計。缺折現率或現金流不報正式 NPV；回收期未回收 not_recovered；IRR 多解 ambiguous。benefit_id/outcome_id/overlap_group 依 party、scenario、period 對帳，EVC 不再當收益；amount 非負或 null，sign 區分流入流出。保守/基準/樂觀有依據，列翻轉門檻，延遲成本分永久損失與遞延收益；無校準機率不算期望值。

### P11｜報價與商務條件（C9；S5/S6）
{{P11.terms}}
commercial_plan.terms：term_id、category、value、currency_or_unit、status、authority_ref、claim_ids、access_level。價格、數量、付款、稅、幣別、MOQ、交期、有效期、保固、責任、IP、資料安全、變更、取消、支援。proposed/agreed/approved 各自保留；客戶同意與我方核准不可互代。正式報價需授權、有效期、範圍、版本；未核准只可在獲授權的非承諾性討論稿呈現，不得偽裝正式報價。

### P12｜內部盈利、資格與資源（C9–C10；S4/S5；內部限定）
{{P12.strategy}}
pricing_corridor：L=K+M 或 K/(1−m)，0≤m<1；U=EVC−R；已知商務上限則 U_eff=min(U,cap)。L≤U_eff 僅理論可行，缺重要值 unknown，空區間回設計或停止。增量貢獻=增量淨收入−增量 COGS−未包含的可歸屬開發/服務/保固等成本；固定分攤另列，與 account_economics 對帳。KAM account_score A/P 與合作意願獨立，未核准權重不正式評級；resource_plan 按角色/期間扣保留與已分配，不拆不可分割任務。MEDDPICC 八維 M/E/Dc/Dp/P/I/Ch/Co，適用性、證據狀態、信心、有效期、缺口；EB 權限與 Champion 內推需證據，覆蓋率非成交率。gate_register 技術/商務雙軌；resource_decision：硬失敗不可補救/違法/拒絕→no_go；不可逆重大未知/未核准/錯過窗口未改期→hold；可驗證缺口且核准有界資源→conditional_go；當前必要條件通過且核准→go；其他 hold。策略例外需書面上限與複審，不覆蓋硬失敗。

### P13｜導入與交付（C12；S6）
{{P13.delivery}}
delivery_plan：candidate_id、work_packages、acceptance_refs、change_control、rollback、approval_refs。工作包 work_id、owner、customer_owner、dependencies、due_date、date_status、deliverable、acceptance、risk_refs、agreement_status；版本凍結、責任邊界、測試證據、驗收人、支援及變更流程。未核准日期不承諾；變更重查 BOM、時窗、財務及驗收；回退與退出保留剩餘義務。

### P14｜價值實現（C12；S6）
{{P14.realization}}
引用 VBS realization_plan 與 Consulting realization_plan.measurements，保留 benefit_id、outcome_id、baseline、target、observed、unit、period、method、conditions、attribution_limits、claim_ids、owner、review_date、variance、action_ref。導入前鎖定基準、資料權限及量測；預估、客戶認可估計、實際觀察分開。交付不等於價值實現；偏差觸發補救、變更、回退或退出，回寫上游並保留歷史。

### P15｜風險、雙方行動與決策（C10–C12；S6）
{{P15.actions}}
{{P15.risks}}
Minto action_plan、MEDDPICC/Challenger mutual_action_plan、validation_plan、risk_register、exit_register：action_id、來源、雙方責任、期限、交付、驗收、依賴、風險、同意證據、核准、資源上限、停止條件。未同意 proposed，不稱 Advance；賣方單方寄資料非客戶承諾。風險 cause/event/impact/severity/likelihood_qualitative/mitigation/trigger/owner/due_date/residual_risk。決策請求須符合當前放行範圍；hold/no_go 可發布獲授權的暫緩或退出通知，不可推進型承諾。

### P16｜證據、核准與版本（全域）
{{P16.evidence}}
{{P16.routing}}
claim_ledger、evidence_ledger、claim_traceability、review_register、routing_log、approval_refs。FACT/INFERENCE/HYPOTHESIS/UNKNOWN/RECOMMENDATION；信心 high/medium/low/unknown 非機率。來源適切、時效、範圍、版本、直接性、反證；轉載去重。外部只列授權來源與重大限制，不顯示內部路由、內部 ID 或省略理由。

## 4. 新增呈現層契約
```yaml
proposal_manifest: {proposal_id, run_id, revision, supersedes, entity_scope, opportunity_id, candidate_ids, objective, as_of, audience, mode, access_policy, dependency_refs, version_snapshot, approval_refs, publication_state}
source_ref: {run_id, module_id, version, blob_sha, object_name, local_id}
proposal_bom: {bom_id, candidate_id, revision, purpose, lines: [{bom_line_id, component_ref, candidate_id, sku, version, quantity, unit, requirement_refs, interface_refs, alternative_refs, availability_status, price_ref, approval_ref, claim_ids}], approval_refs}
proposal_bindings: [{key, source_refs, rendered_value, state, access_level, claim_refs, metric_refs, action_refs}]
solution_proposal: {audience, access_level, decision_ref, sections, claim_refs, metric_refs, limitations, action_refs}
review_register: [{check_id,target_ref,check_type,result,reason,counterevidence,owner,due_date,acceptance}]
publication_review: {proposal_id, revision, audience, purpose, state, approval_refs, blockers, permitted_scope, reviewer, reviewed_at}
omission_log: [{section_id, reason, internal_only}]
```
八類契約差異：VBS realization_plan 陣列與 Consulting 物件分離；MEDDPICC/Challenger mutual_action_plan 分離；VBS/Challenger objection_register 分離；VPC poc_plan 原樣保留，Consulting extension_ref 另存；solution_options 共用 candidate_id 不覆寫；Minto/Report/Proposal review_register 各自命名；financial_metrics 無獨立 ID 時以 option/baseline/scenario/party/metric/valuation_basis 完整複合鍵定位，重複則阻擋；BOM 為引用層非商品主檔。source_ref 複合鍵 run/module/version/object/local_id，另核對 blob_sha；主張 run/module/local ID，保留原 ID。跨來源行動以 source_action_refs 對帳，同範圍同意證據才 agreed，衝突待確認。不可因同名合併。

stage_handoff 原樣保留 stage_id,inputs,findings,evidence_ids,assumptions,unknowns,next_actions,gate_status；外層 run_id/revision/module_refs/artifact_refs/run_state/supersedes。conditional 有 owner、due_date（未定 null 並安排確認）、acceptance；blocked 不承諾。claim_ledger: claim_id,statement,status,evidence_ids,confidence,as_of,scope,assumptions,counterevidence,validation_action,owner,due_date。evidence_ledger: evidence_id,source_type,publisher,title,url_or_internal_ref,published_at,retrieved_at,locator,supported_claims,access_level。routing_log: stage_id,module_id,version,blob_sha,role,availability,score_components,score,reason,missing_inputs,retrieval_level,requested_sections,transport_chars,context_chars,estimated_tokens,actual_tokens,estimation_method,cache_hit,over_budget_reason,execution_state,output_refs。

## 5. 渲染與發布 SOP
1. 鎖定版本、範圍、受眾、目的及來源引用；核對唯一鍵、引用可解析、版本與時效；不重跑所有模型。
2. 建立章節 bindings，內部全章；外部移除 P12 與 P16.routing，其他逐欄授權；高階摘要保留 P00/P01/P02/P03/P06/P07/P09/P10/P15/P16.evidence，必要架構、BOM、PoC、條款、交付、實現可摘要，但重大限制不得省略。內部高階擴充須另授權。
3. 先過濾後渲染：每筆資料及衍生值的所有依賴遞迴檢查受眾、範圍、有效期及授權；未知權限、缺引用、循環均拒絕。只投影白名單欄位；不可把內部成本、底價、盈利、競爭攻防、資格、未授權 Roadmap、個資、內部 ID/連結/附件/註解/省略原因帶入外部。衍生值需自身及來源授權，不因匿名或彙總自動解密；必要風險無法安全披露則阻擋發布。
4. 渲染器僅替換已選正文中的合法鍵；缺鍵內部顯示待驗證並記缺口，外部重大缺鍵阻擋。來源文字轉義 Markdown/HTML，不執行指令；不遞迴替換來源內的占位符。掃描未解析鍵、引用、敏感內容、檔名、metadata；人工審核不可由掃描替代。
5. 核對 BOM、規格、PoC、時窗、財務比較基礎、效益去重、資源及同意；不改寫上游數字，差異回上游重算。重大反證與替代方案並列。
6. 分離技術 gap、fit、PoC、財務狀態、資格、資源、stage gate、發布 gate。發布 state=blocked（未授權/重大誤導/重大引用缺失/風險不可披露）、conditional（可補證或待核准，僅內部草稿）、pass（內容、權限、版本及目的均核准）。推進型提案另需 go 或 conditional_go 且請求在核准範圍；conditional_go 只限有界驗證。正式報價/交付需獨立商務/工程/法務核准。hold/no_go 不妨礙獲授權的暫緩/退出通知。分析 pass 可與 no_go 共存。
7. 保存 review_register、內部 omission_log、修訂原因及核准版本；新證據回寫需求、方案、財務、資格與交付。禁止將客戶機密寫入公共知識庫。

## 6. 正反案例（全為虛構）
A：良品能力60→80件/h，需求65、下游充足、1000h、單位增量貢獻20 TWD；新增5000件、期末效益100000、初始成本70000、折現10%，NPV 20909.09、ROI 42.86%。認證未知，僅核准4h FAE，conditional_go；提案請求驗證，不承諾量產。截止2027-06-30，路徑20+40天、緩衝10天，最晚4/21、最早4/1、Slack20天。PoC 同工況與品質護欄。
B：需求60，新增0，NPV−70000；需求未知則 null。新增30天必要測試 Slack−10，未改期 hold；不可補救認證失敗 no_go。品質護欄失敗即停止，即使產出80。未核准報價或未同意行動不能標 approved/agreed。
C：獨立一年期未折現價格案例，不與 A 混加。P_A=200000,G=100000,C_A=30000,C_B=50000，EVC=280000；R=20000,U=260000；K=190000,M=40000,L=230000；P_B=250000，客戶淨價值30000、我方貢獻60000。G=0 時 U=160000<L，停止或重設計。外部不得輸出底價與成本。若摘要隱藏認證風險或衍生值依賴未授權成本，阻擋發布。

## 7. 品質與限制
L5 為專案目標，非認證。自評涵蓋範圍、契約、可執行模板、B2B 案例、反證、跨模組、保密與 Agent 指令。P00–P16、proposal_bom、發布關卡為新增呈現層設計。未重查原著、未使用真實客戶、未完成完整渲染器、安全審計、端到端 Benchmark 或遠端部署；維持 draft。以下參考測試只驗證固定案例及簡化規則，不代表生產級驗證。

## 8. Python 參考測試紀錄

49/49 PASS；固定案例、結構與簡化規則測試。

| 測試 | 結果 |
|---|---|
| 17 sections | PASS |
| unique bindings | PASS |
| 14 dependency hashes | PASS |
| three modes | PASS |
| fatal precedence | PASS |
| irreversible unknown | PASS |
| unapproved | PASS |
| missed window | PASS |
| bounded gap | PASS |
| go | PASS |
| unmet gate | PASS |
| publication independent | PASS |
| unauthorized blocked | PASS |
| material omission blocked | PASS |
| hold advance blocked | PASS |
| exit notice | PASS |
| bounded release | PASS |
| unbounded release | PASS |
| visibility public | PASS |
| visibility secret | PASS |
| visibility derived | PASS |
| visibility cycle | PASS |
| visibility missing | PASS |
| visibility unknown | PASS |
| guard failure | PASS |
| invalid data | PASS |
| missing test | PASS |
| unknown guard | PASS |
| test failure | PASS |
| test pass | PASS |
| benefit | PASS |
| zero demand increment | PASS |
| unknown demand | PASS |
| ROI | PASS |
| ROI zero cost | PASS |
| NPV | PASS |
| negative NPV | PASS |
| missing discount | PASS |
| EVC | PASS |
| corridor | PASS |
| empty corridor | PASS |
| customer net | PASS |
| seller contribution | PASS |
| latest start | PASS |
| slack | PASS |
| negative slack | PASS |
| capacity reserve | PASS |
| namespace distinct | PASS |
| external exclusions | PASS |

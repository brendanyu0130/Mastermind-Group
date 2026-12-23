---
id: opportunity-discovery
name: 商機挖掘與商業突破口作業手冊
version: 0.1.0
status: draft
language: zh-TW
maturity_target: L5
type: playbook
workflow_stages: [S1, S2, S3, S4, S5, S6]
required_inputs: [entity_scope, objective, as_of, known_claims]
optional_inputs: [stage_handoffs, own_product_specs, account_id, resource_capacity, audience]
outputs: [signal_register, opportunity_mapping_matrix, breakthrough_register, priority_register, resource_decision, validation_plan, exit_register, stage_handoffs, evidence_ledger, routing_log]
---
# Opportunity Discovery Playbook

## 1. 使命與執行摘要
將市場與客戶訊號轉成可反證的商機假設，再以客戶需求、技術時窗、系統效益、資格與資源限制逐步驗證。商機不是訊號、需求、design-win 或訂單的同義詞。以 S3–S4 為主，引用 S1–S2，必要時迭代 S5–S6。先確認法人與授權，再找策略變化、需求時窗及因果機制，訪談確認需求，比較可行替代方案，量化相對價值，最後核准有限投入或停止。缺資料只產出假設及驗證計畫；不可補救硬失敗停止該方案。高客戶價值不能抵銷硬失敗。最多呈現三個有證據的優先突破口，不強行填滿。本文為專案整合規範，不是原作者共同提出的理論。

## 2. 入口、範圍與調度
輸入 entity_scope（法人/BU/平台/應用）、objective、as_of、known_claims（可空但不得冒充已知）。身份歧義阻擋客戶特定結論；無商品規格只做單側研究。account_id、demand_id、opportunity_id 分別識別帳戶、終端需求與採購案；同一 OEM/ODM 終端需求不得重複加總。不同採購案可保留不同 opportunity_id，互斥候選共享需求及預算。先讀 AGENTS、router、evidence-policy；引用有效的 customer-analysis 階段交接。按 Router 硬排除、任務契合0–3、輸入0–2、輸出0–2、互補0–2減成本0–1，預設門檻6；每階段一主最多二協同。缺硬輸入不冒稱調用。S3 TOC/SPIN，必要時 Challenger；S4 KAM/MEDDPICC；S5 VPC/VBS/ROI-TCO；S6 Minto/Challenger。S1 BMC/Porter，S2 Roadmapping/Porter。優先索引、摘要、契約、例外；每階段3000 tokens軟上限，超額記理由，不截必要證據。索引尚未建立，使用實際 metadata；planned 標記不作存在證明。區段定位與 SHA 綁定，版本改變重新定位。沿用 routing_log，記錄實際傳輸及上下文字元、估算方法、實測 token（未知 null），不得宣稱未測節省。

## 3. 商機挖掘 SOP
| 步驟 | 操作與輸出 | 放行或降級 |
|---|---|---|
| D1 | 確認身份、目標、授權、既有交接與有效期 | 歧義或未授權 blocked |
| D2 | BMC/Porter 找市場、客群、價值鏈、活動取捨與變化，建立 signal_register | 公開訊號不等於需求 |
| D3 | Roadmapping 對齊客戶平台與我方版本、規格、資格、時窗 | 未知日期不算確定 slack |
| D4 | TOC 檢查系統目標、候選限制、需求及下一限制；Challenger 建立可反證 reframe | 無因果證據只是假設 |
| D5 | SPIN 訪談，確認問題、後果、改善願望、角色及下一步 | 未訪談不得標顯性需求 |
| D6 | VPC 比較現狀、流程改善、競品、自研、標準品、客製 | 不可補救必要差距排除候選 |
| D7 | VBS/ROI-TCO 建立效益台帳、替代比較、情境及敏感度 | 缺基準只定性或有依據區間 |
| D8 | KAM/MEDDPICC 分別評估帳戶、商機資格、資源與關卡 | 依第8節決策，不以分數覆蓋硬條件 |
| D9 | Minto 整理決策、反證、驗證計畫及退出條件 | 未授權對外主張阻擋 |
| D10 | 新證據回寫原主張與階段，重算受影響結果 | 不重跑無關模型；保留歷史版本 |

## 4. Market Signal 與需求時窗
訊號類型：新平台、擴產、成本壓力、法規、品質、供應風險、第二來源、EOL、共同開發。每筆 signal_id 記錄事件與發布日期、來源、範圍、claim_ids、替代解釋、有效期、驗證問題。專利、職缺、展會僅線索；PCN 不必然是 EOL。BMC 連結 CS/VP/KA/KR/KP/CO，Porter 區分客戶產業與我方供應市場，五力不是成交率。追問策略改變如何影響活動、KPI、受益角色及購買權。
雙向 Roadmap 引用 requirement_id、candidate_id、版本、規格單位、工況、驗收、gap_register、milestone_network、window_ref。狀態 released/committed/planned/speculative/unknown 與證據信心分開。硬要求與偏好分離；最低規格 margin=能力保證值−要求，最高限制反向；不可比則 unknown。最晚開始 S=D−L−B，L 為依賴圖最長路徑，B 為不重複緩衝，使用同一日曆；另查資源衝突。slack=S−最早可開始日，負值表示該情境不可行，未知不補零。已錯過窗口且無確認改期則 hold；已證實不可補救則 no_go。Design-in、design-win、AVL、PO、量產、營收分別記錄，不相互推定。

## 5. 痛點、需求與商業洞察
TOC：界定系統目標、需求、有效良品能力、產品組合、期間；候選限制需反事實驗證，排隊或高利用率不足以證明。先 exploit/subordinate，再評估 elevate，重新辨識下一限制。SPIN：依角色確認 Situation/Problem/Implication/Need-payoff，不誘導；need_state signal/hypothesis/implied/explicit/rejected/unknown，verification_state 與 role_scope 獨立。客戶自述改善願望不等於組織核准、預算或必要規格。Advance 必須有客戶同意的具體行動、責任、期限、交付與驗收；單方寄資料只是 continuation。Challenger：old_belief→signal→mechanism→consequence→decision_rule→alternatives，未確認觀點只作假設；允許客戶反駁、拒絕或延後，不以恐嚇或假期限促進成交。
訪談最小問題：近期哪項變化影響目標？最近一次困難如何發生？若解除限制，出貨或成本是否真的改善？需求與下游是否足夠？哪些結果值得改善、由誰驗收？何時凍結規格、誰核准改期？若不購買還有哪些改善方法？誰有預算與決策權？下一步是否願意共同驗證？每次最多三個假設，記錄反證與未回答項。

## 6. 商品契合與價值量化
VPC 按角色/情境建立 jobs/pains/gains，連結 need_id、requirement_id、candidate_id、outcome_id；feature→mechanism→metric→business outcome。需求、技術、結果、商務四軸獨立，不平均硬差距。PoC 預先約定版本、基準、工況、樣本、指標、門檻、護欄、成本上限、雙方責任、停止及回復；護欄失敗停止，資料不可比為 inconclusive，通過不等於量產資格。
單產品同工況 Q=min(有效良品能力,需求,下游能力)×期間工時；多產品須考慮共享資源，不套單產品公式。T=銷售收入−真正變動成本；ΔNP_TOC=ΔT−ΔOE，投資另列。工時節省非必然現金，未售產出不計收入。VBS 以最佳可行替代 A 比較 B，D=G+C_A−C_B，EVC=P_A+D，客戶淨價值=EVC−P_B；G 不含購買與非購買成本，C 為非購買成本，同口徑。EVC 非願付價格。ROI=(效益−成本)/成本，成本非正或未知則 null；NPV=Σ CF_t/(1+r)^t，缺折現率不作正式 NPV；TCO 僅同等服務成本，收益另列。benefit_id/outcome_id/overlap_group 去重，EVC 不再計收益。保守/基準/樂觀情境需有依據，不給虛構機率。客戶價值、帳戶價值、商機資格、我方經濟性分開；內部底價不對外。

## 7. Opportunity Mapping Matrix 與優先級
矩陣每列為 opportunity_id × candidate_id × scope × scenario_id，角色與需求用引用陣列；不因多角色重複加總。十維：signal、strategic_relevance、need、constraint_impact、window、fit、customer_value、account_value、qualification、resource。每維記 state、claim_ids、confidence、unknowns、counterevidence、validation_action；原模組狀態保留，不強制轉成統一分數。優先先硬門檻、再資源決策、再比較證據充分度、時窗緊迫性、系統影響、相對價值、帳戶策略、稀缺資源；不可比保留並列。P1=已核准 go/conditional_go 且有可行窗口與具體高價值驗證；P2=已核准探索但價值或窗口仍待確認；P3=hold 待補證或資源；P4=no_go 封存。此為專案定性分類，不是成交機率。P1/P2 內只在同範圍、期間、風險、資源口徑下做 Pareto 比較；無支配則由權責人取捨。不得把低信心高影響假設當已證實收益。最多三個優先突破口，其他保留台帳。

## 8. Go/No-go 與資源投入
沿用 MEDDPICC：M/E/Dc/Dp/P/I/Ch/Co 八項獨立，unknown/hypothesis/partial/verified/contradicted 與信心分開。技術與商務雙軌，Champion 需實際內部推動，EB 需實際權限。證據覆蓋率非成交率。決策優先順序：①違法、拒絕、不可接受風險、不可補救必要失敗→no_go；②不可逆投入仍有未知、錯過窗口未確認改期、資源未核准→hold；③缺口可驗證且有核准的有限資源、停止條件→conditional_go；④當前階段必要條件通過且資源核准→go；其他→hold。決策僅適用當前範圍，不能授權量產或報價。KAM 帳戶吸引力與競爭地位、合作意願獨立；未核准權重只作示範。資源按角色/期間扣除必要保留，工時不可拆分時不強行分配。增量貢獻=量×(淨價−單位增量成本)−增量固定成本；每稀缺工時貢獻僅在正且可比工時下使用，不是期望值。資源不足延後或縮小範圍，策略例外需書面核准、上限、複審，不可覆蓋硬失敗。

## 9. 驗證計畫、退出與回寫
每個未知設一個可反證測試，包含假設、反證條件、資料來源、客戶/我方責任、期限、驗收、依賴、風險、預算及停止條件。未同意的行動標 proposed，不冒稱共同計畫。到期未取得證據→hold 並複審，不自動判 no_go；護欄失敗、拒絕或不可補救差距→停止相應範圍；可補救差距重新核准後才恢復。退出記錄原因、剩餘義務、資料保留與重新開啟條件；不得持續施壓。新證據更新 claim_id 版本或建立新主張並連結舊主張，重查受影響窗口、價值、資格及決策。S3–S5 可反覆迭代；S6 Minto 用決策請求、論證樹及 SCQA 呈現證據、替代方案、風險與行動，客戶版與內部版分離。

## 10. 輸出契約
以下為新增物件；引用原模組物件而非改寫其狀態。未知 null；所有 ID 在任務範圍唯一，引用須可解析。
```yaml
signal_register: [{signal_id, scope, type, event_date, published_at, valid_until, statement, claim_ids, alternative_explanations, validation_action}]
opportunity_mapping_matrix: [{opportunity_id, account_id, demand_id, breakthrough_id, scope, candidate_id, scenario_id, signal_refs, need_refs, constraint_refs, requirement_refs, window_ref, fit_refs, benefit_refs, metric_refs, account_value_ref, qualification_ref, resource_ref, dimensions, alternative_refs, claim_ids}]
# dimensions: map of ten named dimensions to {state, claim_ids, confidence, unknowns, counterevidence, validation_action}
priority_register: [{opportunity_id, candidate_id, priority, decision_ref, rationale, comparable_scope, tradeoffs, review_date, claim_ids}]
validation_plan: [{action_id, opportunity_id, hypothesis_ref, falsification_condition, source_ref, customer_owner, seller_owner, due_date, deliverable, acceptance, dependencies, risk, resource_limit, approval_ref, agreement_status, stop_conditions, evidence_ids}]
exit_register: [{opportunity_id, candidate_id, decision_ref, reason, scope, effective_date, remaining_obligations, reopen_conditions, owner, claim_ids}]
```
沿用 customer-analysis 的 breakthrough_register（breakthrough_id,scope,signal_claim_ids,need_id,constraint_id,role_ids,goal_metric,baseline,target,unit,period,mechanism,impact_refs,requirement_ids,candidate_ids,fit_refs,window_ref,alternative_refs,barriers,counterevidence,confidence,state,validation_action,owner,due_date,acceptance,resource_ref）；resource_decision 依 MEDDPICC 原契約；validation_plan 的 action_id 與 mutual_action_plan、SPIN commitment、Minto action_plan 對帳。stage_handoffs 每筆含 stage_id,inputs,findings,evidence_ids,assumptions,unknowns,next_actions,gate_status；pass/conditional/blocked 與執行狀態 not_requested/deferred 分離。conditional 必須有責任與期限（未定明示待確認），blocked 不承諾。

## 11. 證據與反方審查
主張 FACT/INFERENCE/HYPOTHESIS/UNKNOWN/RECOMMENDATION；claim_id,statement,status,evidence_ids,confidence,as_of,scope,assumptions,counterevidence,validation_action,owner,due_date。證據 evidence_id,source_type,publisher,title,url_or_internal_ref,published_at,retrieved_at,locator,supported_claims,access_level。來源適配、時效、範圍、版本、轉載去重；自述非獨立核實。反方檢查：是否另有瓶頸？需求是否可售？是否已有更佳替代？必要資格與時窗是否可行？效益是否重複？決策權與資源是否真核准？未授權客戶資料、底價、未公開 Roadmap 不進公共 repo。衝突保留分支及驗證計畫。

## 12. 正反案例（全部虛構）
A：同工況良品能力60→80件/h，需求65，下游充足，1000h，單位增量貢獻NT$20，新增初始成本70000，期末效益100000，折現10%。可售增量5000件，NPV=20909.09，ROI=42.86%。需求60則增量0、NPV=−70000；未知需求不計確定值。必要認證未知，客戶同意提供訂單紀錄與測試計畫，我方核准4h FAE，僅 conditional_go 驗證，P1（假設窗口已確認且驗證具體），不承諾量產。若需求未確認且窗口未知，P2。時窗示例：2027-06-30截止，串行20+40天，緩衝10天，最晚2027-04-21，最早04-01，slack20天；增加30天必要測試則−10天，未確認改期 hold。
B：高戰略價值帳戶，7/8資格已驗證，但必要認證不可補救，no_go/P4；不能用高分抵銷。若認證可補救但改期未確認，hold/P3。客戶只說寄資料，continuation；不可標 Advance。兩家 OEM/ODM 同一終端1000件，需求合計1000而非2000。FAE容量20h，保留8h，X需15h不可拆、Y需10h且已核准，X延後，Y可配置，剩2h；不宣稱全域最優。

## 13. Agent 指令與品質驗收
按 D1–D10 執行；先讀有效交接，僅在缺口或衝突時調用必要模組。輸出前三突破口、矩陣、優先級、資源決策、驗證與退出、證據及調用紀錄。缺資料降級，不模仿大師，不虛構客戶回答。對外主張需授權及工程/商務審查。
自評：機制與排除、契約與 SOP、B2B 問題、缺失與反證、協作、Agent metadata 六項具備；原著未重查、獨立正反案例及端到端審查未完成，維持 draft。簡化規則測試另附，不等同完整 Agent 驗證。

## 14. 上游版本與來源
Batch 5.2-B 實際取得以下 Blob SHA；全部知識模組 v0.1.0 draft。此為版本依賴快照，非原著核查。5.2-C 沿用擷取結果，未重新逐欄驗證所有上游契約。
| 路徑 | Blob SHA |
|---|---|
| AGENTS.md | ca1c6704b4fcb9be6ca38984a21887956c6d534b |
| templates/knowledge-template.md | 1140a984b1a8e0d404ff33d604887ed3bdd29a47 |
| engine/router.md | 0393ea08ba51e80e572caac6bccdab9bf96b6795 |
| engine/evidence-policy.md | 4493e5c932ea202680f44eefdceef23006009758 |
| playbooks/customer-analysis.md | 3fa3459bda5bf3c38b9b1aa5521e04f63f55a35a |
| knowledge/theories/business-model-canvas.md | 20c4302a1b217babd677b882d2dddfc9905d89f9 |
| knowledge/masters/michael-porter.md | a1ba6ec2e5bb07d8c8cddfeff6e3a721266a950f |
| knowledge/theories/technology-roadmapping.md | 4bbad139705e727887ef8384f89822cb3a8d6399 |
| knowledge/masters/eliyahu-goldratt.md | a6453ac149d91d9c5afec9fb7e636a5d92d7d899 |
| knowledge/methodologies/spin-selling.md | 5f53aed28f7ca2952e392e59002810386286733a |
| knowledge/methodologies/meddpicc.md | 38a633e3b30c6335138c5a4af8b8eb5fb58f82cf |
| knowledge/methodologies/key-account-management.md | 4a9d57c2642d9d81819a8e619cb0a64f5583fbee |
| knowledge/theories/value-proposition-canvas.md | ddd35e8ad5fe338020656fde669f4d40dda77440 |
| knowledge/methodologies/value-based-selling.md | 49b4fe720703fe6c643a03d56485ced765b045f0 |
| knowledge/theories/roi-tco.md | 4cc6e1273c4c3316240df4ce887496c603ed18ee |
| knowledge/methodologies/challenger-sale.md | 62168ee6eab9c185e3ebbb8fa539ace83733e8b4 |
| knowledge/masters/barbara-minto.md | d370f9d08abdacde93bfb3f1c1ea207375154094 |

## 15. 本地測試紀錄
2026-12-23：Python 簡化規則與數值斷言 20/20 通過。測試為獨立於 Markdown 的參考函數，未執行自然語言工作流。

- fatal precedence: PASS
- unapproved: PASS
- missed window: PASS
- irreversible unknown: PASS
- bounded validation: PASS
- pass: PASS
- unverifiable gap: PASS
- demand cap: PASS
- zero demand uplift: PASS
- unknown demand: PASS
- NPV: PASS
- negative NPV: PASS
- ROI: PASS
- latest start: PASS
- slack: PASS
- negative slack: PASS
- dedup: PASS
- capacity: PASS
- metadata: PASS
- dependencies: PASS

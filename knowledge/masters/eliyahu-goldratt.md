---
id: theory-of-constraints
name: 高德拉特限制理論
name_en: Eliyahu M. Goldratt — Theory of Constraints
type: master
version: 0.2.0
status: draft
language: zh-TW
maturity_target: L5
domains: [營運管理, 系統思考, B2B顧問式銷售]
tags: [TOC, bottleneck, throughput-accounting, DBR, thinking-processes, pain-priority, opportunity-discovery]
use_cases: [核心瓶頸診斷, 產能改善, 交期改善, 商業影響, 高價值突破口]
triggers: [系統目標未達, 局部改善無效, 多項痛點競爭資源, 技術差距需要排序]
exclusions: [未定義系統目標, 以局部利用率推定整體效益, 無證據承諾收益]
required_inputs: [entity_scope, goal, as_of, s1_handoff, s2_handoff, pain_signals]
optional_inputs: [process_map, demand, effective_capacity, throughput_data, cost_data, inventory, policy_rules, interviews]
outputs: [constraint_register, causal_map, focusing_plan, throughput_scenarios, opportunity_cards, discovery_questions, stage_handoff, evidence_ledger]
workflow_stages: [S3, S4, S5, S6]
complementary_models:
  - {id: business-model-canvas, status: draft}
  - {id: michael-porter, status: draft}
  - {id: technology-roadmapping, status: draft}
  - {id: spin-selling, status: planned}
  - {id: meddpicc, status: planned}
  - {id: key-account-management, status: planned}
  - {id: value-proposition-canvas, status: planned}
  - {id: roi-tco, status: planned}
conflicting_models: []
source_refs: [G1, G2, G3, G4, G5, G6]
reviewed_at: null
---
# Eliyahu M. Goldratt — Theory of Constraints（TOC）

## 1. 執行摘要
TOC 將組織視為由相互依賴活動構成的系統；改善應聚焦限制系統達成目標的因素，而非追求每個資源的最高利用率。[G1–G3] 限制可能是實體產能、需求、供應、政策或其他依賴；最慢設備不必然是當前限制。先界定系統、目標、必要條件、期間、產品組合及需求，再由流程、排隊、缺料、良率、交期、政策及訪談形成候選限制。用反事實問題檢查：若解除此限制，系統目標是否改善？是否有其他限制立即接手？沒有證據時只能標假設。
五大聚焦步驟：辨識限制、充分利用限制、使其他活動服從該決策、提升限制能力、重新辨識並避免慣性。先檢查無須購買的改善，再比較我方商品、替代供應商、客製、流程變更及現狀。DBR 以限制或排程節奏協調釋放工作，保護關鍵節點免受變異；不以全面高利用率為目標。產出會計以銷售產出 T、投資 I、營運費用 OE 評估全系統影響；T 是銷售收入減真正隨銷售量變動的成本，不是製造件數。增量期間營運成果為 ΔT−ΔOE，另列投資、現金流、風險及需求上限。思考程序以 CRT、EC、FRT、PRT、TT 釐清問題、衝突、未來效果、障礙與執行。
S3 接收 BMC 的 KA/KR/CO、Porter 活動圖與定位、Roadmapping 差距與時窗；不得將重要活動或技術差距直接稱為瓶頸。每個突破口須有系統目標、限制假設、證據、反證、商業影響、受益角色、候選方案、時窗、驗收與下一步。缺資料 conditional；身份或目標不明 blocked；pass 只代表交接充分，不代表已成交或效益保證。保留客戶價值與我方商機價值的區別。所有自訂分類、優先規則及商機卡均為專案延伸。

## 2. 原始思想與源流
Eliyahu M. Goldratt（1947–2011）以生產排程及管理問題發展 TOC。The Goal 透過工廠故事說明相依事件、統計波動、瓶頸、整體目標及改善流程[G1]；The Race 聚焦生產流動與競爭[G2]；What Is This Thing Called Theory of Constraints and How Should It Be Implemented? 討論限制與持續改善[G3]；The Haystack Syndrome 討論資訊與決策衡量[G4]；It's Not Luck 展示思考程序在商業問題的應用[G5]。Dettmer 後續系統化邏輯工具[G6]。本模組不把後人整理或專案自訂規則歸為 Goldratt 原話。
營利企業常以現在與未來獲利為目標，但安全、法規、品質、員工與客戶等必要條件不可犧牲。非營利或公共系統應由權責方定義使命及衡量方式，不強套獲利公式。TOC 不意味任何時刻必然只有一個可觀察瓶頸；多產品、變動需求及多重資源可能造成共同或移動限制。

## 3. 思維模型與因果機制
### 3.1 系統限制與局部最適
限制是阻礙系統提高目標達成程度的因素。實體瓶頸是能力不足的資源；市場限制是可售需求不足；政策限制是規則、績效指標或決策方式阻礙流動；供應、品質、認證、人才、資金等可成為候選限制。分類是診斷輔助，不是互斥或完整原始分類。
觀察：持續排隊、缺料、重工、限制資源等待、逾期、未滿足訂單、批准等待。反證：排隊源於批量政策而非能力；高利用率只是過量生產；需求不足；上游飢餓或下游阻塞；改善後整體銷售不變。以時間序列、產品組合、流量守恆、現場觀察與小規模干預交叉驗證。
簡化串行單產品穩態模型：可售流量 Q≤min(D,C1,...,Cn)，D 為同期可售需求，Ci 為換算至相同良品單位的有效能力；不適用於未建模的返工、共用資源、批次、良率差異及隨機波動。有效能力可由可用工時×實際良品速率估計，避免將已含停機或良率的速率再扣一次。多產品以各資源 Σ(qj×aij)≤Hi 表示，aij 為每件產品在資源 i 的工時，Hi 為同期可用工時；另設需求、最低承諾量及其他限制。必要時交運籌專家求解。

### 3.2 Five Focusing Steps
| 步驟 | 操作 | 驗證及例外 |
|---|---|---|
| Identify | 找出限制目標的因素 | 比較需求、能力、依賴與反事實；不確定保留候選 |
| Exploit | 不增加重大資源下充分利用限制 | 減少等待、停機、重工；不得跳過安全或維護 |
| Subordinate | 其他活動配合限制節奏 | 控制投料、優先序、品質前置；非限制資源保留必要餘裕 |
| Elevate | 增加或解除限制能力 | 比較外包、設備、商品、設計、政策；核對需求與投資 |
| Repeat | 限制解除後重新辨識 | 不讓舊政策成為新限制；持續監測 |
政策限制不一定適合機械式套用 exploit；應先驗證政策目的及替代方案。緊急安全、法規或重大品質風險優先處置，不等待五步完成。

### 3.3 Throughput Accounting
T（Throughput）=銷售收入−真正隨銷售量變動的成本 TVC；材料通常是 TVC，佣金、外包、運費等是否納入依實際成本行為判定，不一律把人工或全部變動成本排除。未售庫存不創造 T。I（Investment，早期文獻亦稱 Inventory）是系統投入的資金，依採用口徑明確區分存貨、設備及其他資產；OE（Operating Expense）是系統將投資轉成產出所耗費的營運費用。[G1,G4]
同期間、同幣別：NP_TOC=T−OE；ROI_TOC=(T−OE)/I（I>0 且口徑一致）。此為管理決策衡量，不等同法定會計淨利或專案 ROI。增量營運成果 ΔNP=ΔT−ΔOE；另列一次性投資 ΔI、營運資金、稅、折舊口徑及現金流，避免重複扣除。若只增加產量而未增加可售量，ΔT=0（其他條件不變）。
單一共同限制資源且產品可分割、需求與成本已知時，產品優先參考 Tj/aj（每限制分鐘產出金額）；不能只比較毛利率或單件 T。多限制、批量、最低供貨義務、策略客群、價格變動等須另建模型，不能貪婪排序。若有閒置能力且市場受限，改善重點可能是需求或產品價值，而非設備。
商機效益：ΔT=Σ(q_after×t_after−q_before×t_before)，t=單位售價−單位 TVC；q 為實際可售量情境，不是額定產能。可售量需受需求、全鏈能力、良率、資格及時程約束。OE 節省只計真正可避免支出；釋放工時若未減支或轉為可售產出，不直接算現金節省。I 下降是資金釋放，不等同每期利潤。無基準、價格或成本則留未知；不編造 ROI。敏感度至少測需求、有效能力、價格/TVC、導入延遲、OE 及下一限制。

### 3.4 Drum-Buffer-Rope（DBR）
Drum：決定系統節奏的排程，典型製造情境由限制資源排程主導；Buffer：以時間保護限制及交付等關鍵節點，吸收變異；Rope：依節奏與緩衝控制工作釋放，避免過量 WIP。[G1,G2] 依實際系統設定保護點，不把緩衝一律理解成實體安全庫存。Buffer Management 觀察緩衝消耗、缺件原因及逾期風險，優先處理威脅流動的工作。紅黃綠門檻、緩衝大小須依歷史波動與服務目標校準，非固定原理。
輸入：訂單交期、限制排程、路由、工時、換線、良率、供料及變異。操作：先排限制，倒推釋放，保護關鍵節點，監測緩衝消耗，處理根因並定期重估。簡化示例：限制工序預定第10日開始，前置保護時間3日，釋放日第7日；實際需含路由、日曆及資源可行性。市場受限、專案型或高度動態環境須客製，不直接套工廠排程。與 Roadmapping 的關鍵路徑不同：前者關注重複流動與資源節奏，後者關注里程碑依賴；兩者可並用但不互代。

### 3.5 Thinking Processes（TP）
三個問題：改變什麼？改成什麼？如何造成改變？[G3,G5,G6]
| 工具 | 目的 | 執行與驗證 |
|---|---|---|
| CRT Current Reality Tree | 從不良現象 UDE 找共同原因 | 記錄可觀察 UDE；以充分因果邏輯連結，必要時加入共同條件；檢查替代原因 |
| EC Evaporating Cloud | 揭露衝突與隱含假設 | 共同目標 A、需求 B/C、互斥前提 D/D'；檢查各必要性連結及衝突假設，提出 injection |
| FRT Future Reality Tree | 驗證解法是否產生期望結果 | 從 injection 與必要共同條件推導 DE；檢查負面分支並設計防護 |
| PRT Prerequisite Tree | 找出實施障礙及中間目標 | 障礙→中間目標→必要先後依賴 |
| TT Transition Tree | 將改變轉為行動 | 現況、需求、行動、預期效果及理由；驗證每一步 |
CRT/FRT/TT 主要用充分性因果；EC/PRT 主要用必要性邏輯。因果箭頭須可讀成完整命題，不把相關性當因果。檢查語意清楚、實體存在、因果存在、原因充分、其他原因、因果倒置、可預測效果及循環論證等邏輯疑慮（G6 後續整理）。圖可用節點/邊陣列；每條邊附假設、證據、反證與驗證方式。沒有客戶資料不得將 CRT 推論寫成已確認根因。
EC 示例：共同目標為可靠交付；B 需要降低缺料風險，C 需要降低庫存資金；D 主張大量提前備貨，D' 主張不提前備貨。檢查假設「只有大量庫存才能避免缺料」，探索可視化補貨、短交期或第二來源；若供應不穩且無替代，解法未必成立。FRT 須檢查供應風險、成本、品質及導入負面分支。

### 3.6 多限制、變異與專案流動
以資源負荷矩陣檢查產品組合變動；同時滿載的資源保留共同限制候選，不以單一排序替代最佳化。單一限制下每分鐘T可排序，但需求上限、批量及承諾量需另列。DBR緩衝以實際延誤分布與服務目標校準，不能將固定百分比當原理。專案型工作可另研究 Critical Chain（Goldratt, Critical Chain, 1997，書目待核），區分資源依賴與技術前置，專案緩衝保護完工、匯入緩衝保護關鍵鏈；未有資源日曆不宣稱已辨識關鍵鏈。

## 4. 輸入契約
| 欄位 | 型別/單位 | 必要性 | 來源與缺失處理 |
|---|---|---|---|
| entity_scope | 法人/事業/流程/產品 | 必填 | 官方及客戶確認；不明 blocked |
| goal | 指標、目標值、期間、必要條件 | 必填 | 權責方；未知先訪談 |
| as_of | ISO 日期 | 必填 | 分析基準 |
| s1_handoff | AGENTS 階段物件 | S3 必填 | KA/KR/CO、活動圖、策略、主張 ID |
| s2_handoff | AGENTS 階段物件 | S3 必填 | 差距、窗口、依賴、候選品；缺失 conditional |
| pain_signals | UDE/訊號/來源 | 必填 | 公開資料或訪談；訊號不等於需求 |
| process_map | 節點、路由、依賴 | 選填 | 現場/流程文件；缺失不確認瓶頸 |
| demand | 良品件/期間或服務量 | 選填 | 訂單、預測分開 |
| effective_capacity | 良品件/期間或分鐘 | 選填 | MES、實測；同期間同組合 |
| throughput_data | 售量、售價、TVC、幣別 | 選填 | 財務/商務核准 |
| cost_data | OE、I、一次性成本 | 選填 | 財務；缺失不算 ROI |
| inventory | WIP、庫存、等待時間 | 選填 | ERP/MES；注意時間戳 |
| policy_rules/interviews | 規則、角色、陳述 | 選填 | 授權文件/訪談；標自述 |
所有資料附版本、範圍、證據 ID、有效期、權限；需求預測與實際訂單分離。過時或跨產品組合資料需重查；未知不可當零。

## 5. 分析 SOP 與決策規則
| 步驟 | 操作 | 輸出/關卡 |
|---|---|---|
| C1 | 定義系統、目標、期間、必要條件 | scope；身份/目標不明 blocked |
| C2 | 接 S1/S2，畫流程、依賴、UDE | causal_map；缺資料標假設 |
| C3 | 比較需求、有效能力、等待、政策 | constraint_register；反事實及替代解釋 |
| C4 | 用 CRT/EC 檢查根因與衝突 | 核心問題假設、injection；證據不足 conditional |
| C5 | 依五步比較無採購改善與提升方案 | focusing_plan；不得犧牲必要條件 |
| C6 | 適用時建立 DBR/緩衝或流程控制 | 流動改善方案、驗收指標 |
| C7 | 計算可售量、ΔT、ΔOE、投資與敏感度 | throughput_scenarios；缺值不虛構 |
| C8 | FRT/PRT/TT 檢查負面分支與執行障礙 | opportunity_cards、行動、責任、期限 |
| C9 | 反方審查、回寫 S1/S2、交接 S4/S5 | gate_status、台帳、更新觸發 |
專案痛點排序：先處理安全/合規等必要條件；再依限制關聯（直接/間接/未證實/無）、系統影響（有依據的金額或目標指標）、窗口、可解性、證據信心與准入比較。直接且高影響、窗口可行者優先方案驗證；高影響低信心者優先 discovery；無限制關聯者不以 TOC 充當高價值證明。不可行方案轉替代或停止；不因高商機金額忽略客戶利益。無校準資料不設定精確權重或機率。若排序對需求、下一限制、導入延遲敏感，保留情境。更新觸發：需求、產品組合、停機、良率、政策、供應或 Roadmap 變更；重新辨識限制。
驗收設計：先記基準期間、產品組合、需求、良品出貨、T/OE、WIP、交期、品質；比較可比期間或對照，記錄其他變動，避免將全部改善歸因我方。PoC 指標須連到系統目標，局部測試僅證明局部能力。

### 5.2 干預驗證與限制遷移
以需求、良品能力、實際出貨及等待時間建立同期間基準。先試不增資源的改善；若限制等待下降而出貨不變，檢查需求、下游與品質。每次提升後重算全鏈最小能力，標記新限制；無法取得需求時不得量化新增銷售。多產品情境須保留資源約束、需求與最低供貨量，必要時轉交最佳化求解。以實際可避免OE及可售T分帳，庫存資金釋放另列。

## 6. B2B 顧問式銷售應用
| 痛點訊號 | 候選限制 | 訪談問題 | 反證/突破 |
|---|---|---|---|
| 交期延誤 | 產能、缺料、排程 | 哪個環節最常使訂單逾期？ | 若需求不足則查市場；若缺料則查供應 |
| 良率低 | 限制資源重工 | 缺陷在哪裡產生、在哪裡發現？ | 非限制改善可能只降低 OE；驗證品質價值 |
| 新平台延遲 | 認證、設計、決策 | 哪個節點決定最晚上市日？ | 依 Roadmap 驗證關鍵路徑與准入 |
| 庫存高 | 批量、釋放政策 | 投料依什麼訊號？ | 若庫存為必要保護則不可盲減 |
| 設備閒置 | 市場或上游供應 | 有多少未滿足的可售需求？ | 無需求時不主推擴產 |
| 採購成本高 | 成本或策略取捨 | 降價會影響哪些品質、交期或風險？ | 以全鏈價值比較，不強稱瓶頸 |
拜訪前：從 S1/S2 選最多三項限制假設，列可觀察訊號、反證與角色。拜訪中：先確認目標、現況、限制、影響及既有改善；問「若此問題消失，哪個指標會改變？下一個限制是什麼？」避免誘導。拜訪後：與 FAE/RD/PM、客戶營運/品質/財務確認可行性、基準與驗收，先比較不採購方案。若我方商品不解除限制但有獨立成本、合規或風險價值，另以適合模型評估，不硬套 TOC。
商機卡：訊號、UDE、系統目標、限制假設、因果路徑、受益角色、候選商品、技術差距、窗口、現狀與替代、ΔT/ΔOE/ΔI（未知可 null）、反證、驗證、owner、due_date、acceptance。S4 另判斷預算、決策、競爭、我方客戶價值；客戶效益不等於我方收入或成交率。S5 以客戶核准數據計 ROI/TCO；S6 只對外使用授權且核准主張。

## 7. 輸出契約
constraint_register: [{constraint_id, scope, goal_metric, category, observed_signals, counterfactual, alternatives, status, claim_ids, confidence}]；status 為 candidate/supported/rejected/unknown，與證據狀態分開。
causal_map: nodes [{node_id, statement, kind, claim_ids}], edges [{from,to,logic,co_conditions,assumptions,claim_ids,counterevidence,validation_action}]。
focusing_plan: [{step, action, owner, due_date, acceptance, dependencies, risk}]。
throughput_scenarios: [{scenario_id, period, currency, demand, saleable_quantity, unit_price, unit_tvc, T, OE, I, delta_T, delta_OE, delta_I, delta_NP, assumptions, claim_ids}]；缺值 null，分開一次性投資與期間費用。
opportunity_cards 依第6節；discovery_questions 包含 question、target_role、claim_id、expected_evidence；stage_handoff 與 evidence_ledger 遵循 AGENTS/evidence-policy。
最小示例（虛構）：
```yaml
stage_id: S3
inputs: {entity_scope: "虛構 A 工廠", goal: "提高可售良品", as_of: "2026-12-23", s1_handoff: S1-demo, s2_handoff: S2-demo}
findings:
  - {claim_id: C1, statement: "C 工序有效能力為60件/小時", status: FACT, evidence_ids: [E1], confidence: high}
  - {claim_id: C2, statement: "C 可能限制可售產出", status: INFERENCE, evidence_ids: [E1,E2], confidence: medium}
evidence_ids: [E1,E2]
assumptions: [單產品串行, 需求充足]
unknowns: [客戶核准的成本與導入窗口]
next_actions:
  - {owner: FAE, due_date: "2027-01-15", action: "驗證C工序改善及下游能力", acceptance: "取得可比條件下的良品流量與品質紀錄"}
gate_status: conditional
```
完整台帳補 claim_id、statement、status、evidence_ids、confidence、as_of、scope、assumptions、counterevidence、validation_action、owner、due_date；證據補 evidence_id、source_type、publisher、title、url_or_internal_ref、published_at、retrieved_at、locator、supported_claims、access_level。未定期限 null 並安排確認。下游引用 ID，避免重載全文。

## 8. 協作與衝突
| 模組 | 狀態 | 交接及邊界 |
|---|---|---|
| business-model-canvas | draft v0.1.0 | KA/KR/CO、收入與依賴；重要活動未必限制 |
| michael-porter | draft v0.1.0 | 活動圖、定位、指標；局部效率不得破壞策略取捨 |
| technology-roadmapping | draft v0.1.0 | 技術/流程差距、依賴、窗口；差距未必瓶頸 |
| spin-selling | planned | UDE、限制假設、受益角色、影響及反證問題 |
| meddpicc / key-account-management | planned | 商業影響、窗口、准入；不等同資格或成交率 |
| value-proposition-canvas / roi-tco | planned | 方案、基準、ΔT/OE/I、驗收；避免效益重複 |
| challenger-sale / barbara-minto | planned | 已核實洞察、替代、行動 |
S3 使用上游交接而非每次重跑。TOC 與 Lean/Six Sigma 可互補：先判斷全鏈限制，再選流動、品質或變異工具；非限制處改善仍可能有獨立安全、品質或成本價值。與 Porter 差異化策略衝突時保留方案分支，以客戶目標、必要條件及證據裁決。未部署模組不得宣稱已調用。

## 9. 限制、紅旗與失效模式
- 不把最大排隊、最高利用率、最昂貴設備或最大痛點自動認作限制。
- 不以單件毛利或局部 OEE 代替全系統 T；不把未售產量算收入。
- 不把釋放工時、庫存下降、避免損失及新增收入重複加總。
- 不以單一靜態瓶頸解釋多產品、共享資源或變動需求。
- 不把因果圖當成已驗證事實；檢查共同原因、反向因果與外部變化。
- 不為提升產出跳過安全、法規、品質、維護或員工必要條件。
- 不承諾未經工程、財務及商務核准的收益、交期或能力。
- 缺目標停止；缺基準不量化；缺需求不推定新增銷售；缺權限不公開客戶資料。

## 10. 案例與反例
### 正例（完全虛構）
單產品串行 A/B/C/D 有效能力120/100/60/110件/小時；可售需求90件/小時，期間100小時，無其他限制、無庫存變動。單價100元、TVC 40元。基準 Q=60，售量6000，T=360000元。先 exploit 減少 C 等待，再 subordinate 控制投料；假設候選方案使 C 提升至80，其他條件不變。Q=80，售量8000，T=480000，ΔT=120000；若期間 ΔOE=20000，ΔNP=100000。一次性投資150000另列；不將期間成果直接當現金回收。若需求降至65，ΔT=30000，ΔNP=10000；若需求降至60，ΔT=0，ΔNP=-20000。若 C 提升至120，需求90成為限制，不能預估120件銷售。驗收：同產品組合、品質與需求下觀察可售流量、成本、交期；未取得真實資料維持 conditional。
### 反例（完全虛構）
同基準，業務推銷 A 工序由120提升至180，C仍60，需求90。全鏈 Q 仍60，ΔT=0；若增加 OE 10000，ΔNP=-10000。若額外投料則 WIP 可能增加。應停止以增產為賣點，另驗證是否有獨立安全、品質或可避免成本價值。另一反證：若需求僅50，C即非當前產出限制；應先查需求或策略。
### TP/DBR 桌面檢查
EC 的大量備貨衝突若可用可靠短交期解除，FRT 仍須檢查供應中斷負面分支；PRT 列供應商資格與補貨資料障礙；TT 先小規模驗證再調整政策。DBR 第10日限制排程減3日保護時間=第7日釋放，若路由或資源不可行則重排。以上為教學案例，非獨立實戰驗證。

### 增量回歸向量（虛構）
| ID | 條件 | 預期 |
|---|---|---|
| G-R01 | 目標未知 | blocked |
| G-R02 | 需求50、能力60/80 | 市場限制候選 |
| G-R03 | 需求90、能力60/80 | 可售上限60 |
| G-R04 | 非限制能力80升100 | 上限仍60 |
| G-R05 | 限制60升100、下游80 | 上限80 |
| G-R06 | 增量售量20、單位T60、增量OE200 | 增量成果1000 |
| G-R07 | 未售庫存增加 | 不計新增T |
| G-R08 | 安全護欄失敗 | 不放行 |

## 11. Agent 調用指令
先讀 AGENTS、router、evidence-policy；確認 S1/S2 交接與系統目標。依 C1–C9 執行，先摘要再讀必要章節。區分 UDE、候選限制、已支持限制、技術差距及商機資格；每項因果主張附反證與驗證。先比較 exploit/subordinate 及現狀，再提出 elevate。只用可售量計 T，分開 OE/I 與專案現金流；未知不填零。輸出第7節契約及最多三項有證據突破口，列角色、時窗、驗收、責任、期限。必要條件不明 conditional/blocked；不得假扮 Goldratt、虛構客戶資料或宣稱 planned 模組已執行。

## 12. 來源與版本
以下為原著及後續專著書目，2026-12-23 編製；本次未取得原文或進行外部書目核對，出版版本、章頁及主張歸屬仍待查核，不捏造頁碼或 URL。
- G1 Eliyahu M. Goldratt, Jeff Cox, The Goal: A Process of Ongoing Improvement, 初版1984；系統目標、瓶頸、聚焦改善、T/I/OE。
- G2 Eliyahu M. Goldratt, Robert E. Fox, The Race, 1986；生產流動與 DBR。
- G3 Eliyahu M. Goldratt, What Is This Thing Called Theory of Constraints and How Should It Be Implemented?, 1990；限制與持續改善、改變問題。
- G4 Eliyahu M. Goldratt, The Haystack Syndrome: Sifting Information Out of the Data Ocean, 1990；管理資訊與衡量。
- G5 Eliyahu M. Goldratt, It's Not Luck, 1994；思考程序的商業應用。
- G6 H. William Dettmer, The Logical Thinking Process: A Systems Approach to Complex Problem Solving, 2007；後續邏輯工具整理。
v0.1.0：初版；限制分類、痛點排序、商機卡、交接及案例為專案延伸。原著核對、獨立審查及產業校準待完成。

## 13. L5 驗收
- [ ] 原始思想與專案延伸已區分；核心思想來源交叉驗證待升級（全文非強制）
- [x] 核心機制、觸發及排除條件
- [x] 輸入輸出契約、SOP、決策規則
- [x] B2B 應用與訪談問題
- [x] 缺失、風險、失效與反證
- [x] 協作依賴及交接
- [ ] 正反案例獨立驗證（桌面算例已建立）
- [x] Agent 指令及 metadata
- [ ] 獨立審查、基準測試與實戰紀錄
維持 draft；L5 為設計目標。檔名沿用 Batch 2.1 預告 eliyahu-goldratt.md，ID 沿用 Router theory-of-constraints。上游 planned 標記待索引整合時更新。


v0.2.0：增量深化，保留既有13節與契約；新增回歸向量尚未獨立實測，完整L5認證延後，維持draft。

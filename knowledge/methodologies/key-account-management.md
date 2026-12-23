---
id: key-account-management
name: 關鍵客戶管理
name_en: Key Account Management
type: methodology
version: 0.2.0
status: draft
language: zh-TW
maturity_target: L5
domains: [B2B銷售, 客戶戰略, 資源配置]
tags: [KAM, account-scoring, share-of-wallet, portfolio, roadmap, account-development]
use_cases: [客戶分級, 客戶價值評估, 年度客戶計畫, 商品開發, FAE資源配置]
triggers: [新客戶篩選, 年度規劃, 客戶組合審查, 新平台導入, 毛利惡化]
exclusions: [無合法接觸權限, 不可接受合規風險, 無法辨識客戶範圍]
required_inputs: [entity_scope, account_id, objective, as_of, planning_horizon, known_claims]
optional_inputs: [s1_handoff, s2_handoff, toc_handoff, spin_handoff, meddpicc_handoff, financials, wallet_data, resource_capacity]
outputs: [account_economics, wallet_map, roadmap_fit, account_score, portfolio_position, account_development_plan, resource_plan, stage_handoff, evidence_ledger]
workflow_stages: [S4, S5, S6]
complementary_models:
  - {id: business-model-canvas, status: draft}
  - {id: michael-porter, status: draft}
  - {id: technology-roadmapping, status: draft}
  - {id: theory-of-constraints, status: draft}
  - {id: spin-selling, status: draft}
  - {id: meddpicc, status: draft}
  - {id: value-proposition-canvas, status: planned}
  - {id: value-based-selling, status: planned}
  - {id: roi-tco, status: planned}
  - {id: challenger-sale, status: planned}
  - {id: barbara-minto, status: planned}
conflicting_models: []
source_refs: [R1, R2, R3, R4, R5, R6]
reviewed_at: null
---
# Key Account Management — 關鍵客戶管理與客戶戰略價值

## 1. 執行摘要
KAM 是選擇值得差異化服務的客戶，組織跨部門能力，持續創造雙方價值的管理制度，而非大客戶銷售額排名。[R1,R2,R3] 以客戶吸引力（未來可獲取的經濟與戰略機會）及我方相對競爭地位（相對替代供應商的能力）建立組合矩陣，另驗證客戶是否願意合作。高吸引力低地位適合選擇性開發，高吸引力高地位適合戰略投資，低吸引力高地位適合維護，雙低則標準化服務或有序退出。[R3,R4] 不把高營收、高市值、熟悉窗口或高成交資格直接視為高客戶價值。
最小輸入為客戶法人/BU、account_id、目的、基準日、規劃期間及已知主張；資料不足可探索，不能硬評分。依序核對客戶群與終端需求、歷史營收/毛利/服務成本、可服務錢包、雙向 Roadmap、客戶選型標準及相對優勢、合作意願、集中度與風險；再計算情境財務與雙軸評分區間，分類並建立客戶發展計畫。所有未知用 null；權重與門檻為待核准的專案設計，未核准時只作示範。每個商機另由 MEDDPICC 判斷當前投入 Go/No-go；高戰略價值不能覆蓋致命技術、合規、採購或資源缺口。輸出帳戶經濟、錢包地圖、Roadmap 契合、雙軸分數、組合位置、發展計畫、資源配置與 S4 交接。禁止重複計入 OEM/ODM 同一需求、互斥方案、已存在營收與新增商機。每項重大結論保留證據、反證、責任與期限；未取得內部核准不得承諾資源、交期或價格。

## 2. 原始思想與源流
KAM 源於 B2B 關係行銷與客戶導向，並非單一作者發明。McDonald、Millman、Rogers (1997) 以買賣雙方關係研究建立理解框架；Homburg、Workman、Jensen (2002) 將 KAM 組織設計拆成活動、人員、資源、正式化四方面，研究不同配置的績效差異。[R1,R2] Fiocca 1982 的帳戶組合分析是後續矩陣的重要前身（本次由後續文獻確認，未讀原文）。Cranfield 的 McDonald、Woodburn 等研究將客戶吸引力、相對業務實力、盈利性及客戶計畫連結。[R3,R5,R6] Guesalaga 強調另確認客戶共同投入意願。[R4]
關係發展可從探索、交易合作、跨部門協作到深度整合，也可能退化或終止；此為專案描述性階段，非宣稱原著固定階段。深度合作不必然優於交易關係，須比較治理成本、依賴與雙方收益。原始文獻不提供本專案通用權重、Design-in 關卡或 FAE 配額；下列量化模型及 SOP 為專案延伸。

## 3. 思維模型與因果機制
### 3.1 分析單位與分級
account_id 對應法人/BU/區域/應用，parent_account_id 對應集團；需求鏈 demand_id 對應終端平台、世代、料件位置、期間。付款方、設計指定方、採購方及使用方分離。以產業、需求、購買模式、服務成本、技術契合分群，再在同一可比較群內選擇 KAM；不以公司規模直接分級。現有客戶與潛在客戶分開標記。分級決定服務模式，不等於信用評等或客戶人格評價。
### 3.2 Account Attractiveness
衡量未來錢包、成長、可獲取的盈利空間、戰略學習/平台擴散、需求與我方長期方向、風險。區分市場總機會、我方可服務範圍、客戶採購預算及我方可實現收入。客戶整體營收只支持背景，不直接轉換成零件需求。可觀察訊號：正式平台規劃、採購量、終端需求、獲利結構、合作計畫；反證：市場縮減、平台取消、負貢獻、付款風險、不可替代技術差距。
### 3.3 Competitive Position
以客戶實際 Critical Success Factors 比較我方、incumbent、競品、自研與現狀；規格、品質、交期、TCO、服務、供應韌性、准入及可信交付均可能重要。[R3] 客戶偏好須由客戶證據支持；賣方自評僅假設。相對優勢不等於絕對合格：必要規格失敗不得用關係補償。關係廣度看跨角色及法人覆蓋、實際共同工作及決策接觸，不以私人交情評分。
### 3.4 Share of Wallet (SOW)
在相同客戶範圍、品類、期間、幣別及交易口徑下，SOW=我方供應該品類的客戶採購金額/客戶該品類全部採購金額。分母包含其他供應商；自製若非外購則另列 make-or-buy 潛力，不混入採購錢包。若經通路，使用可比終端採購價或一致供應商層級，不直接以我方出貨收入除終端零售價。分母未知或零則 null；分子超分母須核對範圍，不能截為100%。可服務錢包另列，不能稱為全品類 SOW。若錢包區間[L,U]且分子N已知、0<L≤U、N≤L，SOW區間=[N/U,N/L]；不滿足條件先核對可行範圍。white_space=可服務錢包−我方在該可服務範圍的既有金額，非必然可取得營收；受獨家合約、准入、技術與窗口限制。
### 3.5 客戶經濟與雙方價值
歷史淨營收=銷售額−折讓退貨等（依財務口徑）；毛利=淨營收−COGS；毛利率=毛利/淨營收（正分母）。帳戶貢獻=毛利−未含於COGS的可歸屬服務成本（FAE、客製、保固、物流等），固定共同成本另列分攤口徑。區分歷史實際、未來情境、已承諾訂單及商機；負毛利不能用營收規模掩蓋。未來平台營收情境=終端量×每台用量×可取得份額×淨單價，份額為有依據的情境假設而非成交率；受供應能力、需求、認證及時間限制。貢獻情境扣除增量成本與未重複計入的NRE。若多年現金流重大，NPV=Σ CF_t/(1+r)^t（t=0含初始投資），折現率需財務核准；不將營收當現金流。客戶所得效益由 TOC/SPIN 及未來 ROI/TCO 模組另算，不能當我方毛利。
### 3.6 雙向 Roadmap 與合作意願
以 requirement_id 對 candidate_id，核對性能、介面、認證、量產能力、版本、最晚啟動日、slack、依賴及驗收。分類 ready/bridge/develop/no_fit/unknown：ready 需必要條件有證據；bridge 為可驗證補救；develop 為需開發且尚須核准；no_fit 為不可補救；unknown 不當 ready。平台世代、共用技術、跨 BU 擴散須逐案驗證，避免把同一需求乘上客戶數。合作意願獨立記錄：是否同意共同需求確認、資源投入、評審及合理資料共享；拒絕分享機密不等於不合作。未取得共同投入證據不得宣稱戰略夥伴。

### 增量機制：客戶組合與長期經營（專案操作化）
以集團、法人、品牌、通路、品類及需求ID建立帳戶地圖；區分現有收入、可服務錢包、可競逐錢包及已資格化商機。年度貢獻扣除可歸屬服務、開發與品質成本；集中風險以同口徑收入及應收暴露檢查，不以客戶規模替代。

## 4. 輸入契約
| 欄位 | 型別/單位 | 必要性與來源/缺失處理 |
|---|---|---|
| entity_scope/account_id | 法人、BU、唯一ID | 必填；正式資料；不明 blocked |
| objective/as_of/planning_horizon | 字串/ISO日期/起訖 | 必填；管理決策範圍 |
| known_claims | 主張及證據ID陣列 | 必填，可空 |
| financials | 幣別、期間、營收、COGS、服務成本、應收 | 財務評估必要；ERP/財務核准；缺則 null |
| wallet_data | 品類、期間、採購金額/區間、口徑 | SOW必要；客戶確認或有依據估算 |
| s1_handoff | ID/物件 | BMC/Porter，客戶及市場背景 |
| s2_handoff | ID/物件 | 雙向Roadmap、差距、時窗 |
| toc_handoff/spin_handoff | ID/物件 | 痛點、影響、需求與客戶行為 |
| meddpicc_handoff | 商機ID陣列 | 個案資源放行必要；缺則僅探索 |
| resource_capacity | 期間、角色、人時、預算、產能 | 配置必要；主管核准 |
| scoring_policy | 權重、門檻、錨點、版本 | 正式評分必要；未核准僅示範 |
財務使用最新可得結算期並對齊幣別；採購與 Roadmap 使用最新核准版本；有效期未知標待重查。信用、法規、出口限制與保密由權責方審核。資料不得從客戶公開總營收直接補成錢包。

## 5. 分析 SOP 與決策規則
| 步驟 | 操作 | 交付/判斷 |
|---|---|---|
| K1 | 確認範圍、群組、目的、權限 | 身份或合法性不明停止 |
| K2 | 讀S1，建立需求鏈及客戶策略 | account profile、去重鍵 |
| K3 | 對齊財務、錢包及成本 | account_economics、wallet_map |
| K4 | 讀S2，建立平台×商品矩陣 | roadmap_fit、窗口及差距 |
| K5 | 讀TOC/SPIN，核對價值與合作 | 痛點、受益角色、反證 |
| K6 | 雙軸評分與敏感度 | account_score、portfolio_position |
| K7 | 讀MEDDPICC，分案審查 | 個案關卡及投入上限 |
| K8 | 比較全組合資源及集中風險 | resource_plan、取捨及核准 |
| K9 | 建立發展計畫、反方審查 | S4交接、重審觸發 |
### 5.1 Account Scoring Model（專案示範，非原始權重）
正式使用前由主管、財務、PM/FAE 核准同群錨點與權重；不得將此示範當經驗校準模型。每項0–4，0=有證據顯示極弱/不利，1=偏弱，2=達同群核准基準，3=較強，4=顯著強；未知 null。財務指標以同群歷史分位數或核准絕對門檻設定0–4邊界，先固定再評分；不得事後改錨點。定性項依下表0/2/4錨點，1/3為相鄰中間且需證據。
| 軸/指標 | 示範權重% | 0 / 2 / 4 錨點 |
|---|---:|---|
| A1 未來可服務錢包 | 25 | 同群低 / 基準 / 高 |
| A2 需求成長 | 15 | 同群低 / 基準 / 高 |
| A3 潛在品類盈利空間 | 25 | 同群低 / 基準 / 高；不混我方已取得份額 |
| A4 戰略方向及平台學習價值 | 20 | 無契合 / 有明確方向 / 多個有證據的可擴散方向 |
| A5 風險可控性 | 15 | 重大不可控 / 可管理 / 已驗證低風險 |
| P1 相對技術與Roadmap能力 | 30 | 明顯落後 / 相當 / 有客戶證據的領先 |
| P2 相對品質交付及供應韌性 | 20 | 落後 / 相當 / 領先 |
| P3 相對商業價值及服務 | 20 | 落後 / 相當 / 領先 |
| P4 客戶接觸及跨部門合作能力 | 15 | 無有效接觸 / 有正式接觸 / 已驗證跨角色合作 |
| P5 相對准入及既有地位 | 15 | 無准入且落後 / 可比 / 已驗證相對優勢 |
A/P 各權重合計100；P1–P3 以客戶評選標準與主要替代比較，不能僅靠內部評估。A4 衡量長期方向，P1 衡量實際相對能力，避免重複計算；P4 衡量我方接觸能力，合作意願另作門檻。A5 不替代硬性風險排除。
每軸完整分數 S=Σ(w_i×s_i/4)，範圍0–100。缺值不補零、不重分配權重：下界 L=已知項貢獻，上界 U=L+未知權重總和；此為數學可行界限，非統計信賴區間。coverage=已知權重/100；假設或過期資料不得作已驗證評分，可另做情境。示範門檻60：L≥60 為高，U<60 為低，其餘未定；即使區間可分類，coverage<80% 仍僅暫定。完整資料也不代表高信心，另記來源品質。敏感度：門檻50/60/70、各權重單獨±5百分點並按比例調整其他權重至100（不得負值），比較象限及排序；若翻轉標 unstable。正式校準以歷史帳戶後續貢獻、留存、資源消耗及風險事件作時間外驗證，檢查分群偏差、樣本量、漂移；避免使用未來資料及只選成功案。無核准政策或樣本時保留定性比較。
### 5.2 客戶組合矩陣
| 吸引力A | 相對地位P | 策略/服務模式 |
|---|---|---|
| 高 | 高 | Strategic investment：跨部門計畫、共同Roadmap、留存與擴張 |
| 高 | 低 | Selective investment：挑少數切入點、限額探索、驗證差距 |
| 低 | 高 | Proactive maintenance：維護盈利、標準化、避免過度客製 |
| 低 | 低 | Manage for cash：合理服務、改善成本、必要時有序退出 |
| 未定 | 任意或未定 | Research：補證，不強制分級 |
矩陣源於 KAM 組合思路[R3,R4,R5]，上述門檻與服務規則為專案延伸。另檢查合作意願（confirmed/partial/unknown/declined）；未確認不得核准深度共同投資。退出需履行合約、保固、供應及通知義務，不得任意停止既有服務。
### 5.3 MEDDPICC 整合與資源配置
帳戶層 account_value_ref 指向 A/P、財務、風險與計畫；商機層 opportunity_id 指向 qualification_register、gate_register、resource_decision。KAM 高吸引力不提升 MEDDPICC 證據狀態；MEDDPICC go 只允許當前核准階段，不自動取得組合資源。先保留法定/合約/品質必要資源，再排除新增投入 no_go/hold；conditional_go 僅核准驗證上限。比較可行案的增量貢獻、窗口、客戶效益、戰略價值、稀缺工時及風險；不得將兩軸與資格覆蓋率相乘當成交率。若相同資源且期間一致，可用情境貢獻/稀缺工時作輔助；多資源不可直接相加，依各自容量限制。每個角色及期間 Σ已分配工時≤核准可用工時，預算及產能亦各自約束；不可拆分案需完整資源，互斥案只能選一。先比較 Pareto 支配，再由主管裁決取捨；不宣稱啟發式全域最佳。可用整數規劃但須有核准目標、成本、依賴與風險約束。
集中度：客戶營收占比=同期間客戶淨營收/組合淨營收；同樣可算應收及資源占比，分母正且口徑一致。集團合併與終端需求集中度分開，避免不同法人掩蓋共因風險。壓力測試平台延期、量降、降價、成本上升、客戶流失、回款延遲；門檻由財務核准。戰略例外需書面理由、預算、期限、退出條件。沉沒成本不作追加理由。

### 增量決策與交接規則
建立90日探索、年度共同計畫與三年情境；每季重查客戶吸引力、競爭地位、合作意願及資源。以人時、試製批次、資金與產能限制排序；高吸引力但低盈利案件只允許核准的可逆試點，設定退出條件。

## 6. B2B 顧問式銷售應用
### 6.1 客戶發展計畫 (ADP)
每個 account_id 建立12個月及更長期（依實際週期）的滾動計畫：現況與客戶策略；A/P及財務；錢包地圖；雙向Roadmap；需求及價值假設；競爭與決策鏈；前三項突破口（不足則明示）；留存與擴張目標；商機關卡；資源及風險；責任與驗收。目標以 baseline/target/unit/period/owner/claim_ids 記錄，不把願望寫成承諾。每項突破口含 demand_id、need_id、候選品、受益角色、差距、時窗、競爭、驗證及下一步。
| 時間（示範） | 行動 | 驗收 |
|---|---|---|
| 0–30天 | 核對錢包、平台及需求 | 客戶確認範圍或反證 |
| 31–60天 | 技術與價值評審 | 核准測試計畫及資源 |
| 61–90天 | 依關卡推進、審查投入 | 客戶實際Advance或停止理由 |
| 季度 | 重估A/P、成本及組合 | 財務與主管核准調整 |
時間為模板非承諾；按設計凍結及採購窗口調整。KAM lead 負責整合，FAE 驗證技術，PM 核准產品方向，財務核對成本及信用，主管核准資源；客戶責任須經客戶同意。
### 6.2 Discovery Question Bank
| 對象 | 問題 | 反證 |
|---|---|---|
| BU/策略 | 未來哪些平台或市場最重要？ | 哪些計畫可能取消或延後？ |
| 採購 | 此品類採購範圍與供應策略為何？ | 哪些份額不可競爭或自製？ |
| RD/PM | 下一代平台的必要規格與凍結點？ | 哪些技術路徑會取代現行需求？ |
| QA/製造 | 供應商評估最重要的品質交付條件？ | 現有供應商在哪些方面更優？ |
| 財務/內部 | 此帳戶實際服務成本及回款如何？ | 高營收是否掩蓋負貢獻？ |
| 客戶主管 | 哪些共同改善值得雙方投入？ | 哪些合作不符合客戶策略？ |
| FAE/PM內部 | 哪些差距可在窗口內補足？ | 若資源被其他案占用，替代方案？ |
問題保持中性，不索取未授權競標資訊。會前選最關鍵三項未知；會後更新主張與ADP。QBR（季度業務審查）聚焦實際成果、未來需求、共同決策及風險，而非單向產品簡報。
### 6.3 White-space 與商品突破
以 BU×平台×品類×世代建立 coverage map，標既有供應、競品供應、可服務未取得、不可服務、未知。依需求鏈去重；cross-sell/up-sell 需獨立需求證據。以 TOC 找系統限制、SPIN 驗證意願、Roadmapping 確認窗口、MEDDPICC 判斷投入；若未來 VPC/ROI 模組未部署，僅交付需求及基準，不冒稱完成方案價值驗證。

## 7. 輸出契約
account_economics: [{account_id,period,currency,net_revenue,cogs,gross_profit,gross_margin,attributable_service_cost,contribution,receivables,scenario_id,assumptions,claim_ids}]。
wallet_map: [{demand_id,entity_scope,category,period,currency,price_basis,total_wallet,serviceable_wallet,our_spend,our_serviceable_spend,sow,sow_range,white_space,claim_ids}]。
roadmap_fit: [{demand_id,requirement_id,candidate_id,version,fit_status,mandatory_gap,window_ref,slack_days,acceptance,claim_ids}]。
account_score: {policy_version,approved,axes:[{axis:A/P,criteria:[{id,weight,score,anchor_ref,claim_ids,confidence}],lower,upper,coverage,class}],sensitivity,confidence}。
portfolio_position: {account_id,quadrant,provisional,cooperation_state,risk_flags,service_mode,claim_ids}。
account_development_plan: {account_id,horizon,objectives:[{baseline,target,unit,period,owner,claim_ids}],opportunity_refs,stakeholder_refs,actions:[{action_id,owner,customer_owner,due_date,acceptance,dependencies,risk,agreement_status}],review_date,stop_conditions}。
resource_plan: {period,capacity_by_role,mandatory_reserve,allocations:[{account_id,opportunity_id,role,hours,budget,decision_ref,approval_ref}],deferred,tradeoffs,review_date}。
stage_handoff/evidence_ledger 遵循 AGENTS/evidence-policy；主張與證據台帳所有欄位完整保留，未知 null。下游引用 account_value_ref、need_id、demand_id、opportunity_id，不複製全文。
最小示例（虛構）：
```yaml
stage_id: S4
inputs: {entity_scope: "虛構A/平台事業", account_id: A-demo, objective: "年度資源審查", as_of: "2026-12-23", planning_horizon: "2027"}
findings:
  - {claim_id: K-C1, statement: "同口徑採購錢包100萬元，我方20萬元", status: FACT, evidence_ids: [K-E1], confidence: high}
  - {claim_id: K-C2, statement: "可服務未取得錢包仍待確認", status: UNKNOWN, evidence_ids: [], confidence: unknown}
evidence_ids: [K-E1]
assumptions: []
unknowns: [可服務範圍, 未來平台, 服務成本]
next_actions:
  - {owner: 業務, due_date: "2027-01-15", action: "確認可服務品類及平台", acceptance: "取得客戶確認或反證"}
gate_status: conditional
```
K-E1 為虛構證據；實際補齊 claim_id、statement、status、evidence_ids、confidence、as_of、scope、assumptions、counterevidence、validation_action、owner、due_date；證據補 evidence_id、source_type、publisher、title、url_or_internal_ref、published_at、retrieved_at、locator、supported_claims、access_level。未定期限 null 並安排確認。S4 gate_status 不等於商機決策。

## 8. 協作與衝突
| 模組 | 狀態 | 交接 |
|---|---|---|
| business-model-canvas | draft v0.1.0 | canvas、business_logic、dependencies；客戶營收非我方錢包 |
| michael-porter | draft v0.1.0 | industry_structure、force_assessments、positioning、value_chain |
| technology-roadmapping | draft v0.1.0 | traceability_matrix、gap_register、milestone_network、opportunity_windows |
| theory-of-constraints | draft v0.1.0 | constraint_register、throughput_scenarios；客戶效益非我方貢獻 |
| spin-selling | draft v0.1.0 | need_register、impact_scenarios、commitment |
| meddpicc | draft v0.1.0 | qualification_register、gate_register、risk_register、mutual_action_plan、resource_decision；回傳 account_value_ref |
| value-proposition-canvas/value-based-selling/roi-tco | planned | 需求、價值基準、驗收、候選品及經濟口徑 |
| challenger-sale/barbara-minto | planned | 客戶策略、已核實洞察、角色及行動 |
S4 預設 KAM 主、MEDDPICC 協同；單案資格可反向選擇。上游交接缺失只降級相關結論，不必每次重跑。若高吸引力與 no_go 衝突，停止該案但可評估其他合法商機；若客戶效益與我方盈利衝突，探索雙方可接受的價格、範圍或成本方案，無法成立則不強推。未部署模組不得宣稱已調用。

## 9. 限制、紅旗與失效模式
大客戶迷思、營收替代盈利、主觀關係分數、用未知當零、權重事後調整、將錢包當可取得營收、重複計入OEM/ODM需求、忽略服務成本與回款、以單案成交率代替帳戶價值、以高戰略分覆蓋合規或技術紅線、過度客製侵蝕產品策略、只看單一客戶不看組合集中度、把客戶未同意的計畫寫成共同承諾。遇重大反證重審；遇違法、不可接受安全風險或拒絕接觸停止相關行動並升級。客戶資料與內部底價不得提交公共知識庫。小額標準交易可採簡化分群，不必全面KAM。研究不能證明任意企業採KAM必然提高獲利。

## 10. 案例與反例
正例（虛構，金額同幣別同期間）：A錢包100萬、可服務60萬、我方20萬均在可服務範圍，SOW20%、可服務份額33.33%、white_space40萬。淨營收20萬、COGS14萬、未含服務成本2萬，毛利6萬、毛利率30%、貢獻4萬。A軸[4,3,3,4,2]得82.5；P軸[2,3,2,1,2]得51.25；示範門檻60為高A低P，選擇性投資。門檻50時P轉高，標 unstable，不能僅依象限配置。沿用 MEDDPICC 虛構A工廠案，若僅核准4h FAE，conditional_go，僅安排4h驗證，取得測試計畫及客戶權責後重審；不承諾NRE。
缺值案例（虛構）：A軸[4,null,3,4,2]，L=71.25、U=86.25、coverage85%，在示範60門檻仍為高；缺失成長仍須補證。若全部未知，區間0–100，coverage0%，未定。錢包未知或零，SOW=null。
反例（虛構）：B營收100萬、COGS90萬、服務成本15萬，毛利10萬但貢獻−5萬。若無可信改善計畫，不因規模升為戰略投資；必要認證不可補救的個案 no_go，即使A/P均高。若OEM與ODM報告同一平台需求1000件，合併終端需求仍1000件而非2000；若不同料件位置則另立需求鍵。
資源例（虛構）：FAE核准20h，合約維護預留8h，可新增12h；X需不可拆分15h，Y需10h且當前go，X延後、Y可提請核准，剩2h不得自行承諾。若Y為hold則不投入。以上為桌面測試，非實戰。

### 增量回歸向量（虛構，尚未實測）
- KEY-ACCOUNT-MANAGEMENT-R1: 集團營收已知錢包未知→SOW未知
- KEY-ACCOUNT-MANAGEMENT-R2: 同一需求兩品牌重複→去重
- KEY-ACCOUNT-MANAGEMENT-R3: 高收入負貢獻→重審
- KEY-ACCOUNT-MANAGEMENT-R4: 高吸引力無合作意願→探索
- KEY-ACCOUNT-MANAGEMENT-R5: 資源不足→排序或延期

## 11. Agent 調用指令
先讀AGENTS/router/evidence-policy，確認帳戶與需求鏈範圍、基準日、規劃期間及權限；引用S1–S3交接，依K1–K9執行。分開帳戶吸引力、相對地位、合作意願、客戶所得價值及單案資格。依核准政策計分，缺值用區間；無政策僅示範或定性。對錢包、營收、成本、Roadmap及資源去重並反方審查。輸出第7節契約及前三項行動，標責任、期限、驗收、依賴、風險；未核准不承諾。必要資料不足 conditional/blocked；禁止捏造客戶需求、份額、機率及財務。對外版與內部版分離。

## 12. 來源與版本
查核日2026-12-23；本次使用公開摘要及作者/研究機構公開說明，未取得全部原著全文。
- R1 McDonald, Millman, Rogers (1997), Key account management: Theory, practice and challenges, Journal of Marketing Management 13(8), 737–757, https://doi.org/10.1080/0267257X.1997.9964509 。摘要支持關係管理及雙方價值。
- R2 Homburg, Workman, Jensen (2002), A Configurational Perspective on Key Account Management, Journal of Marketing 66(2), 38–60, https://doi.org/10.1509/jmkg.66.2.38.18471 。摘要支持四方面組織設計。
- R3 Malcolm McDonald, Ten Guidelines for Profitable Key Account Management, Cranfield，日期未確認，https://blog.som.cranfield.ac.uk/execdev/malcolm-mcdonalds-ten-guidelines-for-profitable-key-account-management 。支持錢包、盈利、吸引力、相對實力及CSF。
- R4 Rodrigo Guesalaga, Adopting Key Account Management - Choose me and I will choose you, Cranfield，日期未確認，https://blog.som.cranfield.ac.uk/execdev/adopting-key-account-management-choose-me-and-i-will-choose-you 。支持雙軸及共同投入意願。
- R5 Key account planning: benefits, barriers and best practice (2007), Journal of Strategic Marketing 15(2–3), 209–222，Cranfield repository https://dspace.lib.cranfield.ac.uk/bitstream/1826/3041/1/Key%2520accounting%2520planning-benefits%2520barriers%2520and%2520best%2520practice-2007.pdf 。公開摘錄支持Fiocca源流、組合及計畫。
- R6 Diana Woodburn, Malcolm McDonald (2012), Key Account Management: The Definitive Guide, 3rd ed., Wiley, ISBN 9780470974735, https://www.wiley.com/en-us/key-account-management-the-definitive-guide-3rd-edition-revised-and-updated-p-9780470974735 。出版資訊已核對，全文未核對。
v0.1.0 初版；雙軸權重、門檻、缺值區間、需求去重、Roadmap分類、ADP模板與資源規則均為專案延伸。

## 13. L5 驗收
- [ ] 原始思想與延伸已區分；原著全文及Fiocca原文待核對
- [x] 核心機制、觸發及排除
- [x] 輸入輸出契約、SOP及決策規則
- [x] B2B應用及訪談
- [x] 缺失、風險及反證
- [x] 協作依賴及交接
- [ ] 正反案例獨立驗證（桌面算例已建立）
- [x] Agent指令及metadata
- [ ] 獨立審查、基準及實戰紀錄
維持draft；L5為設計目標。上游planned標記待Batch 5統一整合。


v0.2.0：增量深化，保留draft；來源交叉驗證、獨立測試及正式L5驗收延後，全文非強制。

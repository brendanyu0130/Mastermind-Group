---
id: meddpicc
name: MEDDPICC 商機資格審查
name_en: MEDDPICC
type: methodology
version: 0.2.0
status: draft
language: zh-TW
maturity_target: L5
domains: [B2B銷售, 商機管理, 決策分析]
tags: [qualification, design-in, economic-buyer, champion, forecast, go-no-go, resource-allocation]
use_cases: [商機資格, 決策鏈, 技術導入, 商機風險, 資源排序]
triggers: [已辨識商機, 客戶需求待驗證, 技術評估, 報價或投資審查]
exclusions: [無合法接觸權限, 客戶拒絕接觸, 違法或不可接受風險]
required_inputs: [entity_scope, opportunity_id, objective, as_of, known_claims]
optional_inputs: [s1_handoff, s2_handoff, toc_handoff, spin_handoff, cost_data, crm_history, resource_capacity]
outputs: [qualification_register, stakeholder_map, gate_register, risk_register, mutual_action_plan, resource_decision, stage_handoff, evidence_ledger]
workflow_stages: [S4, S5, S6]
complementary_models:
  - {id: business-model-canvas, status: draft}
  - {id: michael-porter, status: draft}
  - {id: technology-roadmapping, status: draft}
  - {id: theory-of-constraints, status: draft}
  - {id: spin-selling, status: draft}
  - {id: key-account-management, status: planned}
  - {id: value-proposition-canvas, status: planned}
  - {id: value-based-selling, status: planned}
  - {id: roi-tco, status: planned}
  - {id: challenger-sale, status: planned}
  - {id: barbara-minto, status: planned}
conflicting_models: []
source_refs: [R1, R2, R3, R4]
reviewed_at: null
---
# MEDDPICC — 大型複雜銷售商機資格審查

## 1. 執行摘要
MEDDPICC 將複雜商機拆為八項可驗證條件：M 可衡量價值、E 經濟決策權、Dc 選型標準、Dp 決策流程、P 採購與文件流程、I 痛點及其後果、Ch 內部推動者、Co 競爭及替代方案。其用途是發現未知、降低錯誤投入、建立下一步，而非填滿 CRM 或保證成交。[R1,R2] 本專案以 S4 為主，承接 S1 商業模式及策略、S2 雙向 Roadmap、S3 TOC 限制與 SPIN 需求台帳。以法人、平台、應用、採購案及時點建立獨立 opportunity_id；同一客戶多個案子分開。先核對需求及效益，逐項記錄客戶證據、權責、反證、時效與缺口，再建立技術及商務雙軌關卡。技術通過不代表預算、供應商准入或訂單；客戶友善不代表 Champion；主管職稱不代表 Economic Buyer。客戶表達的願望、技術要求、採購批准與實際訂單各自記錄。
本專案採證據狀態 unknown/hypothesis/partial/verified/contradicted，另列 confidence；不將完成度當成交機率。對每個關卡定義必要條件、責任方、驗收、依賴及最晚時點；未知不得視為通過。先判硬性不可行，再判時間與資源，最後決定 go/conditional_go/hold/no_go；早期探索可有條件投入少量工時，不要求八項全部已驗證。不可逆投資、量產承諾及高風險報價需權責方核准。以客戶價值、我方經濟性、帳戶戰略價值、商機成熟度及資源限制分軸排序，不用虛構權重。輸出資格台帳、決策鏈、關卡、風險、雙方行動計畫、資源建議與 S4 交接。無資料時只產生驗證計畫；無合法接觸或客戶拒絕則停止。下述狀態、關卡及排序為專案延伸，非 MEDDPICC 原始計分法。

## 2. 原始思想與源流
MEDDIC 源於1990年代 PTC 的企業銷售實務，通常歸功於 Dick Dunkel、Jack Napoli 等實務推動者；本次未取得當年內部教材，不裁定個人創始權或精確年份。MEDDIC 原有六項；MEDDICC 加入 Competition，MEDDPICC 再加入 Paper Process。不同訓練體系用語有差異。I 原常稱 Identify Pain，現行 MEDDICC 教學常用 Implicate Pain，強調從問題辨識到後果及重要性。[R1,R2] 兩者在本模組兼容，不將變體誤認為不同維度。
MEDDPICC 是實務資格及銷售管理方法，不是經驗校準的統計模型。當代教學可按價值、利害關係人及流程組織八項。[R2] 不宣稱框架單獨造成 PTC 營收成長，也不宣稱適用所有交易。專案將其延伸至硬體、零組件、工業設備、OEM/ODM、長週期 Design-in；技術關卡、資源投資與量產流程需按產業實況調整。

## 3. 思維模型與因果機制
### 3.1 八項資格與證據
| 維度 | 核心機制 | 可觀察證據 | 反證/常見誤判 |
|---|---|---|---|
| M Metrics | 將改善連到客戶可衡量目標 | 基準、目標、期間、單位、財務口徑及權責方確認 | 賣方估算、規格提升不等於客戶效益 |
| E Economic Buyer | 確認能核准或拒絕資源的人或治理機制 | 授權矩陣、核准紀錄、經確認的資金責任 | 職稱、採購窗口、簽字人未必有最終經濟權 |
| Dc Decision Criteria | 確認比較方案的條件 | 核准規格、評選表、必要條件及驗收 | 我方優勢未必是客戶標準 |
| Dp Decision Process | 確認選擇如何形成 | 評估節點、決策者、依賴、日期、否決權 | 賣方 CRM 階段不等於客戶流程 |
| P Paper Process | 確認選定後及並行的交易程序 | AVL、法務、採購、合約、簽核、PO 流程 | 技術勝出不等於訂單 |
| I Identify/Implicate Pain | 連接問題、後果與改變意願 | SPIN 客戶陳述、TOC 驗證、影響資料 | 不滿不等於優先級或預算 |
| Ch Champion | 驗證內部支持者的實際推動力 | 有權影響、具正當利益、主動推動的行為 | 友善聯絡人、資訊提供者不一定能推進 |
| Co Competition | 理解所有資源及方案替代 | 既有供應商、自研、其他專案、現狀、延期 | 只列同類商品競爭者 |
### 3.2 Metrics 與 Pain
當代教學 M1/M2/M3 可區分既有案例的實證價值、與本客戶約定的預期價值、導入後實際成果；I1/I2/I3 則由問題、影響到對相關角色的重要後果。[R2] 本專案不將外部案例直接轉為本客戶預測；M2 是共同確認的估算而非已實現收益。M3 需導入後量測與基準比較。每個 metric_id 連 need_id、constraint_id、baseline、target、unit、period、currency、assumptions、owner、acceptance。TOC ΔNP 與 ROI/TCO 口徑分離，避免重複計算；無基準或可售需求不填數字。非財務必要條件（安全、法規、可靠度）可獨立成立，不強行貨幣化。
### 3.3 Decision Criteria 與 Decision Process
Dc 可分技術、經濟及合作信任面向。[R3] 專案記 must/should/could/unknown、規格版本、測試條件、驗收權責、fit/gap/unknown。必須條件不符合且無合法可行補救時停止該方案；不以其他高分抵銷。影響標準應基於客戶目標與透明證據，不操控標案、不要求不公平排他。Dp 以有向依賴圖記技術驗證與商業評估，允許並行及回退；P 聚焦供應商、合約、信用、合規、簽核及訂單等行政交易條件，可能與 Dp 重疊，使用相同節點 ID 避免重複。
### 3.4 決策鏈與 Champion
區分使用者、RD/FAE、QA、PM、製造、採購、財務、法務、Economic Buyer、正式簽署人、否決者。OEM 設計指定方、ODM 製造方、通路及付款方可能不同；分法人建立權責，不把一方認可推定為另一方批准。若由委員會決策，記錄共同授權、門檻及否決規則，不虛構單一 EB。Champion 測試三項：實際影響力、與方案成功相符的正當利益、可觀察的內部推動行為。[R2] Contact 僅聯絡，Coach 提供建議，Champion 必須有證據支持三項；例如協調跨部門評審並取得核准條件。拒絕越權分享資料不代表不支持。不得要求個人回扣、機密或繞過採購。EB 接觸須尊重組織流程；可用正式授權文件或經確認的間接證據，不把未見面自動判失敗。
### 3.5 Competition 與反方
比較 incumbent、直接競品、不同技術路徑、自研、流程改善、延後、維持現狀及其他資本支出。每個替代記客戶觀點、切換成本、認證、供應風險、時程、優劣、證據及未知。不得捏造競品弱點或從 Porter 產業壓力推定本案競爭者。競爭情報須合法且可授權使用。

### 增量機制：多方決策與商機老化（專案操作化）
每個資格欄位記錄claim_id、確認角色、確認日期、有效期限及反證；角色變更、預算週期結束或需求改版觸發重驗。Champion需有影響力、利益一致及可觀察內部推動行為，不能以友善替代。OEM商機分離品牌、研發、品保、法規、採購與財務批准。

## 4. 輸入契約
| 欄位 | 型別/單位 | 必要性 | 來源、時效及缺失處理 |
|---|---|---|---|
| entity_scope | 法人/BU/平台/應用 | 必填 | 客戶或正式資料；不明 blocked |
| opportunity_id | 唯一字串 | 必填 | CRM 或內部識別；不同案不合併 |
| objective | 任務/決策範圍 | 必填 | 權責方確認 |
| as_of | ISO 日期 | 必填 | 分析基準 |
| known_claims | 主張及證據 ID 陣列 | 必填 | 可空，明示未知 |
| s1_handoff | 物件/ID | 完整 S4 所需 | BMC/Porter；缺則帳戶背景未知 |
| s2_handoff | 物件/ID | 技術導入所需 | Roadmap 版本、差距、時窗；缺則不承諾 |
| toc_handoff | 物件/ID | 瓶頸效益所需 | constraint_register、throughput_scenarios |
| spin_handoff | 物件/ID | 需求驗證所需 | need_register、impact_scenarios、commitment |
| cost_data | 幣別/期間/成本及毛利 | 投資審查所需 | 財務核准；未知不填零 |
| crm_history | 事件、日期、客戶行為 | 預測校準選填 | 過期重查、不可混案 |
| resource_capacity | 人時/預算/樣品/產能 | 資源決策所需 | FAE/PM/財務核准 |
| procurement_data | 授權/准入/合約/PO | 商務放行所需 | 採購、法務、正式文件 |
所有資料保留範圍、版本、有效期、存取權限；無資料可探索，但不可宣稱完整資格或給出成交率。客戶自述與獨立證據分離。

## 5. 分析 SOP 與決策規則
| 步驟 | 操作 | 輸出/停止條件 |
|---|---|---|
| Q1 | 確認商機邊界、目的、合法性 | 缺身份或權限 blocked |
| Q2 | 讀上游交接、核對需求與限制 | 未確認需求只列探索假設 |
| Q3 | 逐項審查八維度及反證 | qualification_register |
| Q4 | 建立角色、授權、決策與付款鏈 | stakeholder_map；不明保留 |
| Q5 | 建立技術與商務關卡及依賴 | gate_register；硬性差距升級 |
| Q6 | 比較替代、時間與商業效益 | risk_register、方案分支 |
| Q7 | 檢查我方成本、產能、資源及帳戶價值 | resource_decision；不混成交率 |
| Q8 | 與客戶協議下一步、驗收及責任 | mutual_action_plan；未同意標 proposed |
| Q9 | 反方審查、記錄 Go/No-go、回寫 | S4 handoff；重大變更重新評估 |
### 5.1 證據成熟度（專案自訂）
unknown=無可用資料；hypothesis=僅推測；partial=部分支持或未獲權責方確認；verified=當前範圍有直接可靠證據且無重大未解矛盾；contradicted=有可信反證。每項另記 confidence、as_of、valid_until、claim_ids、counterevidence。過期或範圍變更重新評估，不自動保留 verified。N/A 只能在有權責方確認不適用時另記 applicability=not_applicable、理由及證據，不能用來掩蓋未知。
可報告 evidence_coverage=已驗證適用維度數/適用維度總數；適用性未知先列適用待確認，分母不得任意縮小；分母為零不計算。此為資料覆蓋率，不是成交率、品質分數或關卡放行依據。禁止以平均分掩蓋致命缺口。成熟度依已通過的客戶關卡與阻礙判斷，允許回退。
### 5.2 Design-in 至訂單雙軌關卡（專案模板）
| 關卡 | 技術軌證據 | 商務軌證據 | 放行/例外 |
|---|---|---|---|
| G0 探索 | 應用與平台假設 | 客戶身份、接觸許可 | 僅低成本探索 |
| G1 需求確認 | 工況、需求、驗收方向 | 痛點、受益角色、時窗 | 需求自述須標範圍 |
| G2 可行性 | 規格差距、樣品及測試計畫 | 評估流程、資源上限 | 未核准不得承諾樣品交期 |
| G3 驗證 | 客戶測試結果、失效閉環 | 評估責任、預算路徑 | 測試通過不等於選型 |
| G4 Design-in/選型 | BOM/設計版本或客戶正式選型 | 選型權責、供應商准入路徑 | Design-in 不等於 design win 或 PO |
| G5 商務批准 | 必要認證、量產準備 | EB/授權批准、價格、合約、AVL | 不可逆投入需內部核准 |
| G6 訂單 | 核准品號及交付能力 | 有效 PO/合約訂購承諾 | 框架合約無承諾量不算確定訂單 |
| G7 量產/價值 | 交付、品質、爬坡 | 實際出貨、驗收、收款、M3 | 不把訂單當收入或已實現效益 |
各 gate_id 記 required_conditions、evidence_ids、owner、acceptance、dependencies、earliest/latest、status。狀態 not_started/in_progress/pass/conditional/blocked/not_applicable；conditional 不算 pass。客戶可並行、跳過有證據的不適用關卡；不要求所有案採相同流程。Design win 定義由客戶或內部 CRM 政策明確記錄，不自行等同 design-in、nomination 或訂單。訂單已存在但前置資料缺失時如實記錄，不否認事實，另標履約風險。
### 5.3 時窗、風險及預測
使用 Roadmapping milestone_network 與 opportunity_windows，將設計凍結、樣品、認證、AVL、合約、量產與 PO 日期放入同一依賴圖。對單一路徑 slack=最晚完成日−預估完成日（同日曆）；並行流程以最長必要依賴路徑及資源限制估計，不將所有工期相加。未知工期或日期則 slack=null；負值代表當前方案不符合窗口，需客戶確認改期或替代。日期區分客戶承諾、規劃、賣方目標與未知。close_date 不得從季度目標倒推；預測標籤探索/評估/商務批准/訂單已證實為專案描述，不替代 CRM 正式分類。無歷史校準不輸出精確成交機率；有資料時按相同產業、案型、階段與時間切分驗證轉換率、樣本量、偏差及漂移，另行建模。
風險記 cause、event、impact、severity、likelihood_qualitative、evidence、mitigation、trigger、owner、due_date、residual_risk。severity 依安全/合規、必要條件、經濟損失、時窗分級；未知不等於低。優先處理不可逆及關鍵路徑風險；反證優先於樂觀預測。
### 5.4 Go/No-go 與資源投入
先依序判斷：
1. 違法、不可接受安全/合規風險、客戶明確拒絕，或必要條件無可行補救：no_go，停止相關方案；不得以高毛利覆蓋。
2. 必要資料未知且下一步需要不可逆投資，或已錯過窗口且改期未確認：hold，暫停投入並列解鎖條件。
3. 缺口可驗證且有合法可行下一步，資源有核准上限：conditional_go，僅核准範圍內探索；設責任、期限、驗收、停止條件。
4. 當前投入所需條件已通過、資源與風險已核准：go；只代表該階段投入，不代表訂單或所有後續關卡通過。
若無法取得資源核准則 hold，不自行承諾。客戶已拒絕不以探索為名繼續。商機資格與帳戶價值分離；高戰略客戶的低成熟商機可低成本培育，不必投入大量 NRE。
資源排序採非補償式分層：先排除 no_go/hold 的新增不可逆投入；對可行案比較客戶影響、已核實需求、時窗、技術適配、我方增量貢獻、戰略價值、稀缺 FAE/PM/產能需求。若 A 在所有已知可比維度不劣於 B 且至少一項更佳，可優先 A；未知或取捨則交主管決策，不強行排名。比較相同期間與幣別；我方增量貢獻=預估銷售量×(單價−單位增量成本)−專案增量固定成本，量價均為情境，不能當已實現收益；若 NRE 已包含在固定成本不得重扣。每稀缺工時貢獻=情境貢獻/稀缺工時，僅同類資源且分母正數時使用；不等同預期值或 ROI。沉沒成本不作繼續投入理由。戰略例外需書面理由、上限及重審點。無校準權重不建立總分。

### 增量決策與交接規則
依探索、樣品、驗證、報價、合約、量產各階段設定投入上限與必要關卡；互相依賴的商機不得重複預測。逾期未確認節點降為待驗證，不自行賦予成交率。共同計畫需客戶確認，否則標賣方草案。

## 6. B2B 顧問式銷售應用
### 6.1 原創 Discovery 題庫
| 維度/對象 | 訪談問題 | 反證問題 |
|---|---|---|
| M 財務/BU | 哪項成果值得投入？基準與驗收口徑為何？ | 若需求下降或改善無法變現，價值如何改變？ |
| E BU/財務 | 此金額與案型由誰核准？有哪些共同簽核？ | 哪個角色可否決？是否存在授權上限？ |
| Dc RD/QA/採購 | 哪些條件必須符合？如何測試與比較？ | 現行方案在哪些條件更好？哪些要求可取捨？ |
| Dp PM/RD | 從樣品到選型有哪些節點、責任與日期？ | 哪些節點可並行？若測試失敗如何回退？ |
| P 採購/法務 | AVL、合約、信用、PO 需哪些核准？ | 技術通過後仍有哪些可能阻礙交易的條件？ |
| I 使用者/主管 | 問題對系統目標有何影響？改善是否優先？ | 不改變會怎樣？其他限制是否更重要？ |
| Ch 內部支持者 | 哪些角色需要共同評估？你希望如何參與？ | 若無法安排評審，原因及合法替代途徑是什麼？ |
| Co PM/採購 | 除我方外正在評估哪些可行路徑？ | 維持現狀、自研或延期有哪些優點？ |
不得要求客戶透露未授權競標資訊；用 SPIN 中性提問補缺，避免預設損失。技術拜訪聚焦工況、規格、測試、BOM 版本；高階拜訪聚焦效益、資源及取捨；採購拜訪聚焦准入、文件、責任及付款。
### 6.2 Design-in 行動手冊
會前：讀 Roadmap 時窗及 SPIN need_id，挑前三個會阻礙當前關卡的缺口。會中：確認客戶流程與責任，先釐清必要條件，再共同設計測試及商業評估。會後：客戶可核對摘要、內部 FAE/PM/財務行動及風險分開；取得核准樣品、測試、評審、准入或報價條件才推進。Mutual Action Plan 每個節點需雙方責任、依賴、日期、交付物及驗收；未同意標 proposed，不能把賣方單方面寄資料算 Advance。客戶已選型但未有量產承諾時，收入以情境而非確定預測。
### 6.3 商機組合
一個客戶多平台分案，避免將共同預算、同一需求或互斥選型重複計入。OEM 指定與 ODM 下單以同一終端需求鏈關聯；通路庫存與終端需求分離。KAM 尚未建立時帳戶戰略價值保留未知，不以 MEDDPICC 代替。S5 交付經客戶確認的需求、評選標準、基準與風險；S6 提案按角色及決策節點設計，不公開內部競爭情報或底價。

## 7. 輸出契約
qualification_register: [{dimension:M/E/Dc/Dp/P/I/Ch/Co, statement, applicability, evidence_state, confidence, claim_ids, evidence_ids, as_of, valid_until, counterevidence, gap, validation_action, owner, due_date}]，八項固定鍵各至少一筆，缺失明示 unknown。
stakeholder_map: {nodes:[{role_id, entity, role, authority, influence, interest, stance, champion_tests, claim_ids}], edges:[{from,to,relation,claim_ids}]}；權限與影響不明 null。
gate_register: [{gate_id, track, required_conditions, status, dependencies, owner, earliest, latest, acceptance, evidence_ids, slack_days}]。
risk_register: [{risk_id,cause,event,impact,severity,likelihood_qualitative,evidence_ids,mitigation,trigger,owner,due_date,residual_risk}]。
mutual_action_plan: [{action_id,gate_id,customer_owner,seller_owner,due_date,deliverable,acceptance,dependencies,agreement_status,evidence_ids}]。
resource_decision: {decision:go/conditional_go/hold/no_go, scope, rationale, blockers, account_value_ref, contribution_scenarios, resource_limits, approval_ref, stop_conditions, review_date}。
stage_handoff 與 evidence_ledger 遵循 AGENTS/evidence-policy。所有未知用 null；完整主張台帳保留 claim_id、statement、status、evidence_ids、confidence、as_of、scope、assumptions、counterevidence、validation_action、owner、due_date；證據台帳保留 evidence_id、source_type、publisher、title、url_or_internal_ref、published_at、retrieved_at、locator、supported_claims、access_level。
最小示例（虛構，完整台帳另附）：
```yaml
stage_id: S4
inputs: {entity_scope: "虛構A工廠/平台X", opportunity_id: O-demo, objective: "樣品評估投入", as_of: "2026-12-23"}
findings:
  - {claim_id: Q-C1, statement: "客戶同意安排技術評審", status: FACT, evidence_ids: [Q-E1], confidence: medium}
  - {claim_id: Q-C2, statement: "經濟決策權尚未確認", status: UNKNOWN, evidence_ids: [], confidence: unknown}
evidence_ids: [Q-E1]
assumptions: []
unknowns: [EB, AVL, 預算, 量產時窗]
next_actions:
  - {owner: 業務, due_date: "2027-01-15", action: "核對評估流程及授權", acceptance: "取得客戶確認的節點與權責"}
gate_status: conditional
resource_decision: {decision: conditional_go, scope: "已核准的4小時FAE評估", review_date: "2027-01-15"}
```
示例數字、日期、證據均虛構。實際輸出需八維度及關卡完整記錄，未定期限 null 並安排確認期限的行動。S4 gate_status 表示分析交接是否充分，不等同商機 go/no-go。

## 8. 協作與衝突
| 模組 | 狀態 | 交接及邊界 |
|---|---|---|
| business-model-canvas | draft v0.1.0 | canvas、business_logic、dependencies；客戶營收不等於我方商機 |
| michael-porter | draft v0.1.0 | positioning、value_chain、force_assessments；產業壓力非個案競爭證據 |
| technology-roadmapping | draft v0.1.0 | traceability_matrix、gap_register、milestone_network、opportunity_windows；回寫客戶確認 |
| theory-of-constraints | draft v0.1.0 | constraint_register、throughput_scenarios；效益不等於預算 |
| spin-selling | draft v0.1.0 | need_register、impact_scenarios、commitment、validation_actions；Advance 不等於訂單 |
| key-account-management | planned | 帳戶戰略價值及資源組合；資格與價值分開 |
| value-proposition-canvas / value-based-selling / roi-tco | planned | metrics、criteria、需求、基準、驗收、替代 |
| challenger-sale / barbara-minto | planned | 決策角色、已核實洞察、風險、下一步 |
S4 依 Router 原定 KAM 主、MEDDPICC 協同；KAM 未部署時僅就商機資格選 MEDDPICC 主模型，明示帳戶價值能力缺口。單點資格審查不必重跑上游，引用交接 ID。若 SPIN 顯性需求與 TOC 瓶頸結果衝突，保留非產出價值分支；若技術契合與採購障礙衝突，分軌處理，不以一軌抵銷另一軌。未部署模組不得宣稱已調用。

## 9. 限制、紅旗與失效模式
- CRM 欄位填滿但沒有客戶行為、直接證據或時效。
- 把高層職稱當 EB，把友善窗口當 Champion，把測試通過當訂單。
- 把賣方目標日期當客戶承諾，把框架合約、預測量當確定採購量。
- 用八維平均分或任意權重掩蓋必要條件失敗；將覆蓋率當成交率。
- 忽略維持現狀、自研、競爭預算、切換成本、法規及付款風險。
- 重複計入同一終端需求、效益、成本或互斥方案。
- 為維持 pipeline 而不停止低價值案；以沉沒成本合理化追加投入。
- 違反客戶授權、採購公平或保密；停止並交法務/合規。
- 小額標準交易可簡化，不為填表增加客戶負擔；新市場探索不能要求晚期證據才允許低成本研究。
- 研究及訓練提供者存在商業利益；無獨立校準不能承諾成交提升。

## 10. 案例與反例
### 正例（虛構）
沿用 TOC/SPIN 的 A 工廠：C 工序60→80件/h、需求90、100小時、單位產出60元、新增 OE20000，ΔNP=100000元，尚未扣一次性投資。客戶製造主管確認希望提高可售良品並同意評審。M=partial（財務未核准）；I=partial（客戶自述及候選限制）；Dc=partial（測試條件待核准）；Dp=partial（有評審但完整流程未知）；E/P/Co=unknown；Ch=partial（支持行為尚未證明三項）。八維 verified=0，覆蓋率0/8，不表示零成交機率。G1 conditional、G2 未通過；已核准4小時 FAE 探索，conditional_go，驗收為同期間需求、能力及測試計畫；未核准 NRE 不投入。若需求降至60，增產效益為−20000元，回寫 TOC/SPIN，另評估品質價值。
### 反例（虛構）
B 客戶工程師表示喜歡樣品，賣方宣稱 Design win；實際必要認證無法於客戶凍結前取得且客戶確認不接受替代或改期。即使其他七維均 verified，必要條件無補救，no_go；覆蓋率7/8=87.5%不能覆蓋致命缺口。若認證可補但尚未確認改期，hold 而非承諾交期。若客戶已下有效 PO，另記訂單事實與履約風險，不篡改訂單狀態。
### 資源比較（虛構）
案 X：同期間預估量1000、單價100、單位增量成本60、專案固定成本10000，情境貢獻30000；需 FAE 30h，1000元/h。案 Y：量500、單價100、成本60、固定成本5000，貢獻15000；需 FAE 10h，1500元/h。若只剩10h且不可拆分，X 暫不可執行；Y 仍須通過當前關卡。不能僅依每小時貢獻忽略戰略價值或需求證據。以上皆非機率加權收益。
桌面測試規則：致命條件→no_go；未知且不可逆→hold；無核准資源→hold；可驗證缺口且有核准上限→conditional_go；當前條件通過且已核准→go；過期窗口未確認改期→hold。另檢查覆蓋率及資源公式。非獨立實戰。

### 增量回歸向量（虛構，尚未實測）
- MEDDPICC-R1: 主管職稱無權限證據→E未知
- MEDDPICC-R2: 樣品通過無預算→商務未通過
- MEDDPICC-R3: 客戶拒絕→停止
- MEDDPICC-R4: 預算過期→重驗
- MEDDPICC-R5: 未確認計畫→賣方草案

## 11. Agent 調用指令
讀 AGENTS/router/evidence-policy；確認 opportunity_id、法人、平台、目的及基準日。引用 S1/S2/S3 交接，依 Q1–Q9 逐項建立八維資格與反證。區分客戶自述、獨立驗證、權責及時效。建立技術/商務雙軌關卡，檢查必要條件、時窗、資源與合法性；不得以平均分或虛構機率代替判斷。輸出第7節契約、前三項風險及驗證行動，分離客戶版與內部版。缺資料時 conditional/blocked，僅核准範圍內探索；不承諾未核准技術、價格、交期或量產。客戶拒絕則停止。不得宣稱 planned 模組已調用。

## 12. 來源與版本
查核日 2026-12-23；以下為本次取得的公開資料摘錄，非完整原始教材，未獨立驗證方法效果。
- R1 MEDDICC, Using Deals (General Experience), 日期未確認，https://meddicc.com/knowledge/using-deals-general-experience 。支持八維定義。
- R2 MEDDICC / Robin Daly, MEDDICC Playbook for Marketers, https://meddicc.com/resources/meddicc-playbook-for-marketers ，頁面顯示更新2026-12-12。支持價值/角色/流程、M1–M3、I1–I3、Champion 與替代競爭。
- R3 MEDDICC, Decision Criteria: Definition, Types & Examples, 日期未確認，https://meddicc.com/what-is-meddpicc/decision-criteria 。支持三類標準及 criteria/process 區分。
- R4 MEDDICC, MEDDPICC as the Full Customer Lifecycle Framework: RevOps, 日期未確認，https://meddicc.com/resources/meddpicc-as-framework-revops 。支持流程整合及持續資格檢查。
歷史源流仍待原始 PTC 教材或可靠獨立史料核對。v0.1.0 初版；雙軌關卡、證據狀態、資源公式、Go/No-go 與題庫為專案延伸。

## 13. L5 驗收
- [ ] 原始思想與專案延伸區分已完成；歷史及原始教材核對仍缺
- [x] 核心機制、觸發及排除條件
- [x] 輸入輸出契約、SOP、決策規則
- [x] B2B 應用及訪談問題
- [x] 缺失、風險、失效與反證
- [x] 協作依賴及交接
- [ ] 正反案例獨立驗證（桌面算例已建立）
- [x] Agent 指令及 metadata
- [ ] 獨立審查、基準測試及實戰紀錄
維持 draft；L5 為設計目標。上游 planned 標記待索引整合更新。


v0.2.0：增量深化，保留draft；來源交叉驗證、獨立測試及正式L5驗收延後，全文非強制。

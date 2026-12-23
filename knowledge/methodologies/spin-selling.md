---
id: spin-selling
name: SPIN 顧問式銷售
name_en: Neil Rackham — SPIN Selling
type: methodology
version: 0.2.0
status: draft
language: zh-TW
maturity_target: L5
domains: [B2B銷售, 需求診斷, 客戶訪談]
tags: [SPIN, discovery, implied-needs, explicit-needs, need-payoff, TOC, design-in, advance]
use_cases: [客戶訪談, 瓶頸驗證, 商業影響量化, 技術需求, 提案前診斷]
triggers: [痛點假設待驗證, 複雜採購, 新產品導入, 客戶需求不明]
exclusions: [無訪談授權, 操控客戶, 已拒絕繼續接觸]
required_inputs: [entity_scope, objective, as_of, interview_role, known_claims]
optional_inputs: [s1_handoff, s2_handoff, toc_handoff, product_capabilities, interview_notes, baseline_metrics]
outputs: [interview_plan, question_bank, need_register, impact_scenarios, validation_actions, commitment, stage_handoff, evidence_ledger]
workflow_stages: [S3, S4, S5, S6]
complementary_models:
  - {id: business-model-canvas, status: draft}
  - {id: michael-porter, status: draft}
  - {id: technology-roadmapping, status: draft}
  - {id: theory-of-constraints, status: draft}
  - {id: meddpicc, status: planned}
  - {id: key-account-management, status: planned}
  - {id: value-proposition-canvas, status: planned}
  - {id: value-based-selling, status: planned}
  - {id: roi-tco, status: planned}
  - {id: challenger-sale, status: planned}
conflicting_models: []
source_refs: [R1, R2, R3]
reviewed_at: null
---
# Neil Rackham — SPIN Selling

## 1. 執行摘要
SPIN 是大型銷售中發展需求的訪談框架，而非固定問卷或成交話術。Rackham 區分客戶對現況的不滿（Implied Needs）與客戶主動表達的改善願望（Explicit Needs）；四類問題協助釐清現況、困難、後果及改善價值。[R1,R2] 本專案將其用於 S3，承接 BMC 關鍵活動與價值主張、Porter 競爭壓力、Roadmapping 技術差距與時窗、TOC 候選限制與反證。分析師先讀既有證據，選最多三項待驗證假設，依角色設計少量必要問題；先取得訪談同意，聆聽、追問、複述並允許客戶修正。Situation 確認未知背景；Problem 確認實際困難；Implication 探索影響及替代原因；Need-payoff 讓客戶描述值得改善的結果與取捨。可跳轉、回溯或停止；客戶已表達明確需求時不必重走四步。
客戶沒有承認問題時保留假設或排除；承認問題不等於願意採購；表達改善意願不等於技術規格、預算或組織共識。訪談記錄分離原話、自述、推論及已獨立核實數據。對 TOC 假設使用反事實、需求上限、下一限制及替代解釋；對 Roadmap 確認版本、里程碑、資格及最晚時點。量化時採同範圍期間、可售量、成本口徑與情境，不把停機時間直接等同損失營收。能力展示須對應客戶需求與工程證據；先比較現狀及無採購改善。取得雙方同意且可觀察的下一步才算 Advance；僅願意保持聯繫為 Continuation。輸出需求台帳、影響情境、訪談問題、承諾與階段交接；未知保留 null。缺客戶接觸時只能產生訪談計畫，不能虛構對話。高風險對外承諾交工程、財務、商務審核。以下題庫、狀態機、量化及關卡均為專案延伸，不是 Rackham 原始評分模型。

## 2. 原始思想與源流
Neil Rackham 的 SPIN Selling（1988）源自 Huthwaite 對銷售行為的研究。出版者介紹報告逾35,000次銷售訪談、約10,000名銷售人員、23國、12年；這是研究方所報規模，非本專案獨立重算，不能推定所有產業的因果效果或成交率。[R2]
大型銷售通常跨多次會議、多人決策、較高風險及較長承諾週期；小額交易的快速促成技巧不一定適用。研究重點是可觀察行為、需求發展、能力展示及適當承諾，而不是人格類型。原著四類問題見 R1；需求、能力展示、異議預防及承諾等章節見 R2。R3 為後續實務詮釋，非原始研究。以下不宣稱 SPIN 是唯一有效方法，不提供無校準成功率。

## 3. 思維模型與因果機制
### 3.1 四類問題與需求發展
| 類型 | 診斷目的 | 原創 B2B 示例 | 反證與停止 |
|---|---|---|---|
| S Situation | 確認相關背景 | 目前哪個平台版本正在驗證？ | 已知且仍有效則不重問 |
| P Problem | 找出具體困難 | 最近一次驗證未達標發生在哪個環節？ | 無困難則不強造痛點 |
| I Implication | 檢查後果與重要性 | 該環節延遲時，哪些後續節點會受影響？ | 若有緩衝或其他原因則降級 |
| N Need-payoff | 探索改善價值 | 若能縮短該環節，哪些成果值得投入資源？ | 無改善價值或取捨不利則停止 |
分類依問題目的而非句型；開放與封閉問題均可有用。S/P/I/N 是彈性路徑，不是每次必問四題或固定比例。[R1,R3] I 探索不改善的後果，N 探索改善的價值；兩者均允許回答沒有影響。避免暗示預設損失、恐懼或唯一解法。
### 3.2 需求與證據分離
原理：Implied Need 是客戶已表達的不滿、困難；Explicit Need 是客戶表達希望達成的改變。賣方推測尚非 Implied Need。專案狀態：
signal → hypothesis → implied → explicit；另有 rejected、unknown，可回退。implied 必須有可歸屬客戶陳述；explicit 必須有客戶自己的改善願望及範圍。驗證層另記 self_reported / corroborated / disputed / unknown；角色範圍 individual / team / organization / unknown。單一工程師的 explicit 不等於企業批准。客戶對引導式是非題回答「是」不足以升級，應以中性複述與自主描述確認。技術 requirement 另記 must/should/could/unknown、規格版本、驗收方法、權責方；願望不自動變成硬規格。
### 3.3 大型銷售會議與承諾
會議可分 preliminaries（開場）、investigating（調查）、demonstrating capability（展示能力）、obtaining commitment（取得承諾）。開場確認議程、時間、目的及同意；調查聚焦需求；展示能力對應已表達需求；結束先核對疑慮及價值，再提適當下一步。[R2]
原著常用四種結果：Order、Advance、Continuation、No-sale。Order 需實際訂購依據；Advance 是客戶同意能實質推進評估或採購的行動，例如提供核准測試資料、安排有權責的技術評審；Continuation 僅維持對話而無具體推進；No-sale 為客戶明確拒絕或終止。無回覆不等於 No-sale，另標 unknown。專案要求 Advance 記錄客戶承諾、雙方責任、日期或明確待確認時點、交付物及驗收；賣方單方面寄型錄不算。不得為提高 Advance 數而迫使客戶承諾。
### 3.4 Features / Advantages / Benefits
Feature 是商品屬性；Advantage 是屬性可能帶來的用途或一般好處；Benefit 在 Rackham 的大型銷售語境特指對應客戶已表達需求的能力說明。例：耐溫125°C 是 Feature；較高溫環境可使用是 Advantage（仍須驗證）；若客戶明確需要在110°C工況可靠運作，且測試證明適用，才可說明該需求如何被滿足。專案再區分 business outcome 與 strategic outcome，須獨立證據。未驗證的規格或效益不得承諾。
### 3.5 異議預防與處理
先發展需求再展示能力，避免過早談功能與價格。異議可能源於價值不足、能力疑慮、風險、預算、時程或真正不適配；先詢問原因並確認理解，再提供證據、替代方案或停止。不得把所有異議解讀成談判技巧或購買訊號。若客戶已有 RFQ，直接釐清驗收、範圍與缺口，不強迫重新發展已明確需求。

### 增量機制：訪談證據與需求演進（專案操作化）
每次會議以一個決策問題及最多三個假設開始。OEM訪談先確認產品定位、通路、上市節點與現有供應方式；問題追問最近一次具體事件，影響追問退貨、缺貨、開發延遲及替代原因，價值追問客戶認可的改善指標。記錄原話、角色、日期、反證及授權；不得誘導健康功效或假設客戶成本。

## 4. 輸入契約
| 欄位 | 型別/單位 | 必要性 | 來源、時效、缺失處理 |
|---|---|---|---|
| entity_scope | 法人/BU/平台/流程 | 必填 | 官方或客戶確認；不明 blocked |
| objective | 會議目的/系統目標 | 必填 | 權責方；未知先釐清 |
| as_of | ISO 日期 | 必填 | 分析基準 |
| interview_role | 角色/權責/接觸許可 | 必填 | 客戶確認；未知僅準備 |
| known_claims | 主張與證據 ID 陣列 | 必填 | 台帳；可空但明示缺口 |
| s1_handoff | 階段物件 | S3 所需 | BMC/Porter；缺失 conditional |
| s2_handoff | 階段物件 | S3 所需 | Roadmap；缺失不推定時窗 |
| toc_handoff | constraint_register 等 | 瓶頸驗證所需 | TOC；缺失僅一般 discovery |
| product_capabilities | 版本/規格/驗證 | 展示能力所需 | FAE/PM 核准；過期重查 |
| interview_notes | 日期/角色/原話或摘要/權限 | 事後分析所需 | 客戶自述；未訪談不生成 |
| baseline_metrics | 數值/單位/期間/幣別 | 量化所需 | MES/ERP/財務；缺值 null |
保留資料版本、有效期、來源、存取權限；只記必要個資，錄音及分享須依適用規範與同意。不得把未公開 Roadmap 或客戶原始紀錄提交公共知識庫。

## 5. 分析 SOP 與決策規則
| 步驟 | 操作 | 輸出與關卡 |
|---|---|---|
| D1 | 確認法人、目標、角色、許可 | 不明身份/目的 blocked；無接觸僅計畫 |
| D2 | 讀 S1/S2/TOC 交接，選最多三項假設 | hypothesis_id、反證、資料缺口 |
| D3 | 依角色及缺口挑問題，預設會議時間 | interview_plan；避免重問已知資訊 |
| D4 | 開場同意，S/P 確認現況與問題 | 原話/摘要、角色、implied 或 rejected |
| D5 | I 探索因果、影響、頻率、反事實 | impact_scenarios；區分估計與實測 |
| D6 | N 探索期望成果、取捨、優先級 | explicit 或保留原狀；不強推方案 |
| D7 | 複述、邀請修正、核對權責及反證 | need_register；衝突保留分支 |
| D8 | 有證據才展示能力及替代方案 | fit/gap、驗收；未核准不承諾 |
| D9 | 確認疑慮、協議下一步、記錄結果 | commitment、owner、due_date |
| D10 | 更新台帳，回寫 S1/S2/TOC，交接 S4/S5 | gate_status；必要證據不足 conditional |
問題選擇採定性排序：先必要條件與重大反證，再高影響低信心假設、時窗與權責缺口；不以問題數量或客戶肯定次數評分。高影響已核實且有改善意願才進入方案驗證；高影響低信心優先查證；無改善意願尊重現狀。pass 代表本次診斷交接充分，不等於成交。conditional 須有驗證責任與期限；期限未定則列確認日期的行動。
### 5.1 TOC 驗證與量化
對每個 constraint_id 檢查系統目標、需求、有效能力、產品組合、等待原因、反事實及下一限制。問題解除後若整體成果不變，回寫 TOC 為 rejected 或重新界定目標。若客戶自述與實測衝突，不選擇有利賣方的一方。
單產品串行簡化：Q=min(可售需求,各工序有效能力)；期間增量 T=(Q_after−Q_before)×期間工時×(單價−TVC)，前提是單價/TVC不變、產出均可售；ΔNP=ΔT−ΔOE。多產品、變動價格、返工及共享資源交 TOC 完整模型。停機損失僅在限制資源、需求充足、無可追回產出等條件下推估；已包含停機的有效能力不得再扣。
成本節省=可避免數量×可避免單位成本；釋放工時不自動等同現金節省。延遲上市以可售需求、延期而非永久流失比例、貢獻及期間情境計算；避免與新增銷售重複。風險避免需有事件機率與損失依據，否則定性描述。所有公式是專案/TOC 延伸而非 SPIN 原始公式。幣別、期間、基準、來源、假設、敏感度必填；未知不填零，不以客戶猜測作保證。

### 增量決策與交接規則
會後將每個need_id標為未驗證、客戶自述、佐證或反證；若角色無權確認預算則轉交MEDDPICC。Advance須有雙方同意的交付物、責任及日期；單純寄型錄不算。

## 6. B2B 顧問式銷售應用
### 6.1 Discovery Question Bank（原創題庫）
每列四題為候選而非必問；實際按角色、時間、已知證據選擇。I/N 不預設必有損失或改善。
| 主題/角色 | S | P | I | N | 驗證資料 |
|---|---|---|---|---|---|
| 商業模式/BU主管 | 哪些產品線是本期重點？ | 哪些目標最難達成？ | 未達目標會影響哪些客群？ | 哪種改善最值得資源？ | KPI、產品組合 |
| 競爭/策略主管 | 目前主要差異化依據？ | 哪些競爭要求難滿足？ | 差距如何影響選型？ | 哪項能力改善最有價值？ | 客戶回饋、策略 |
| Roadmap/PM | 下一代平台目前在哪個節點？ | 哪些規格仍待決定？ | 若決策延後，哪些里程碑受影響？ | 何種支援能降低時程風險？ | 核准版本、時程 |
| Design-in/RD | 選型及設計凍結如何安排？ | 哪些介面尚未匹配？ | 差距是否影響後續驗證？ | 何種樣品或文件最有幫助？ | 規格、測試計畫 |
| 產能/製造 | 各工序有效能力如何量測？ | 哪些工序經常等待或積壓？ | 解除該處後出貨會變多少？ | 哪種改善能提高可售良品？ | MES、訂單 |
| 品質/QA | 現行驗收與抽樣條件？ | 缺陷集中在哪些條件？ | 缺陷造成哪些重工或退貨？ | 哪種品質成果足以支持改變？ | 良率、失效報告 |
| 供應鏈/SCM | 目前補貨與安全庫存規則？ | 哪些料件供應不穩？ | 缺料時哪些訂單真正受影響？ | 交期或第二來源改善有何價值？ | 缺料、庫存紀錄 |
| 採購/Buyer | 供應商准入如何運作？ | 現行採購有哪些困難？ | 成本與供應風險如何取捨？ | 什麼條件會支持新供應商評估？ | AVL、採購規則 |
| 財務/Controller | 效益評估採何期間及口徑？ | 哪些成本難以避免？ | 改善如何反映於損益或現金流？ | 何種證據足以支持投資審查？ | 財務基準 |
| 高階主管 | 本期優先目標與必要條件？ | 哪些障礙阻礙目標？ | 維持現狀有哪些影響或好處？ | 何種成果值得改變優先序？ | 核准目標 |
| 法規/品質 | 適用認證與責任如何界定？ | 哪些要求尚未滿足？ | 未滿足會影響哪些准入？ | 哪種驗證能降低不確定性？ | 法規、認證計畫 |
| 既有方案/使用者 | 現行流程及工具如何使用？ | 哪些步驟不順或其實運作良好？ | 問題頻率及影響如何？ | 哪種改變能改善工作且不增加負擔？ | 操作紀錄 |
### 6.2 反證題庫與追問
- 最近一次實際發生是何時？是否有未發生的對照情況？
- 哪些其他因素也可能造成同一結果？如何區分？
- 如果該問題明天消失，整體指標是否真的改變？下一個限制是什麼？
- 有多少需求可轉成實際出貨？延遲是否能追回？
- 現行方案有哪些優點不能犧牲？不改變是否更合理？
- 哪些人可能不同意這個優先級？誰能確認數據與驗收？
- 需求時窗是核准日期、暫定規劃還是個人估計？
- 有哪些不需購買新商品的改善？哪些已試過，結果如何？
### 6.3 角色與會議手冊
技術訪談：FAE/RD/QA 聚焦工況、版本、介面、容差、失效模式、測試、樣品、認證；輸出需求與驗收，不替客戶定規格。高階訪談：聚焦目標、影響、取捨、資源及決策責任；不以細節淹沒商業問題。採購訪談：聚焦准入、供應風險、商務條件與流程；不要求競爭者機密。財務訪談：確認可避免成本、可售量、投資及效益口徑。
會前：讀既有情報、選假設、列反證與目標；30分鐘示例分配開場3、探索20、複述4、下一步3分鐘（專案預設，可調整）。會中：一次一題，先聽再追問；允許拒答；記錄客戶原意及不確定性。會後：整理事實/假設/未知、送客戶核對適合分享的摘要、回寫 TOC 與 Roadmap，內部安排工程及財務驗證。不得虛構客戶確認或把沉默視為同意。
### 6.4 突破口轉換
每項突破口連接 signal→constraint hypothesis→customer need→impact→desired outcome→candidate solution→acceptance→advance。若客戶明確需要但我方無能力，保留需求並評估替代或退出；不把需求重新定義成我方商品。客戶效益與我方帳戶價值分開。S4 的預算、決策流程、競爭及 champion 需另行驗證；S5 比較現狀、流程改善及商品方案；S6 對外僅使用核准資料。

## 7. 輸出契約
interview_plan: {meeting_id, entity_scope, objective, role, duration_minutes, hypothesis_ids, questions, consent_status, desired_advance}。
question_bank: [{question_id, type:S/P/I/N, target_role, question, hypothesis_id, expected_evidence, counterquestion, priority}]。
need_register: [{need_id, statement, need_state, verification_state, role_scope, source_role, evidence_ids, claim_ids, goal_metric, baseline, target, unit, period, priority, requirement_level, acceptance, constraint_id, roadmap_id, counterevidence, next_action}]。
impact_scenarios: [{scenario_id, need_id, baseline, assumptions, currency, period, delta_T, delta_OE, delta_I, delta_NP, nonfinancial_outcomes, evidence_ids, sensitivity}]。
commitment: {outcome:order/advance/continuation/no-sale/unknown, customer_action, seller_action, owner, due_date, acceptance, evidence_ids}。
validation_actions: [{action, owner, due_date, acceptance, dependencies, risk}]；stage_handoff 與 evidence_ledger 依 AGENTS/evidence-policy。所有未知數 null，禁止自動補零。
最小示例（完全虛構）：
```yaml
stage_id: S3
inputs: {entity_scope: "虛構A工廠", objective: "確認出貨限制", as_of: "2026-12-23"}
findings:
  - {claim_id: C1, statement: "製造主管表示希望將可售良品提高至80件/小時", status: FACT, evidence_ids: [E1], confidence: medium}
  - {claim_id: C2, statement: "C工序改善可能增加可售量", status: HYPOTHESIS, evidence_ids: [E1], confidence: low}
evidence_ids: [E1]
assumptions: [需求可能充足]
unknowns: [實際訂單, 有效能力, 財務口徑]
next_actions:
  - {owner: FAE, due_date: "2027-01-15", action: "與製造主管核對MES及訂單", acceptance: "取得同期間可售需求及有效能力"}
gate_status: conditional
```
C1 僅證明客戶陳述，非實際產能或組織承諾。完整主張台帳包含 claim_id、statement、status、evidence_ids、confidence、as_of、scope、assumptions、counterevidence、validation_action、owner、due_date；證據台帳包含 evidence_id、source_type、publisher、title、url_or_internal_ref、published_at、retrieved_at、locator、supported_claims、access_level。下游以 ID 引用，保留權限。

## 8. 協作與衝突
| 模組 | 狀態 | 交接及邊界 |
|---|---|---|
| business-model-canvas | draft v0.1.0 | CS/VP/KA/KR/CO、痛點假設；回寫客戶確認 |
| michael-porter | draft v0.1.0 | 活動圖、定位、策略壓力；不把產業壓力當個別需求 |
| technology-roadmapping | draft v0.1.0 | 差距、時窗、角色、依賴；回寫版本與驗收 |
| theory-of-constraints | draft v0.1.0 | constraint_register、UDE、反證、影響情境；回寫 supported/rejected |
| meddpicc / key-account-management | planned | explicit needs、metrics、角色、advance；不推定預算或資格 |
| value-proposition-canvas / value-based-selling / roi-tco | planned | 客戶期望、基準、影響、驗收；避免重複計算 |
| challenger-sale | planned | 以可核實洞察提出新假設，客戶可反駁 |
SPIN 是訪談方法，TOC 是系統診斷；客戶不滿不等於系統限制，TOC 推論也不能代替客戶意願。若客戶偏好與 TOC 結果衝突，核對目標及必要條件，保留不同價值路徑。Challenger 的教導與 SPIN 探索可交替，但不可將教導變成誘導。尚未部署模組不得宣稱已調用。S3 依 Router 預設 TOC 主、SPIN 協同；單獨訪談任務可選 SPIN 主模型。

## 9. 限制、紅旗與失效模式
- 問題轟炸、重問公開資料、固定四步、只問有利我方的問題。
- 把賣方推測、客戶禮貌同意、個人抱怨當企業明確需求。
- 誇大後果、製造焦慮、忽略現狀優點及替代方案。
- 將技術規格、需求、採購資格及成交機率混為一談。
- 以產能或停機直接推定營收，重複計入節省與新增產出。
- 將無具體客戶行動的續談標為 Advance；未獲授權的錄音或資料分享。
- 客戶拒絕、無價值、無適配時停止或降級；安全法規疑慮交專家；缺訪談資料僅輸出計畫。
- 研究年代與產業差異限制外推；不宣稱固定問題比例或保證成交。

## 10. 案例與反例
### 正例（虛構，沿用 TOC 教學案例）
A/B/C/D 有效能力120/100/60/110件每小時，需求90，期間100小時，售價100元、TVC40元。S 問有效能力及需求；P 問哪處積壓及原因；I 問解除 C 後出貨與下一限制；N 問何種成果值得投入。假設客戶主管自主表達希望達80件每小時，並同意提供 MES/訂單及安排 FAE 評審，則記 explicit/self_reported/team（權責仍待確認），有具體同意及日期才標 Advance。若 C 提升80，ΔT=120000元，新增 OE=20000，ΔNP=100000；一次性投資另列。需求降至65時 ΔNP=10000；降至60時為−20000。驗收同產品組合、品質、需求、實際出貨及財務口徑。預期 conditional，不能把模擬客戶陳述寫成真實證據。
### 反例（虛構）
賣方問「設備慢一定讓你們損失很多，對吧？」客戶禮貌回答「可能吧，寄資料給我」。未確認具體困難或改善願望，need_state=hypothesis，verification_state=unknown，outcome=continuation（若僅同意收資料）。改用中性問題確認實際需求。若需求只有50，C 的60能力不構成當前產出限制；提升至80，ΔT=0，新增 OE20000 時 ΔNP=−20000。若客戶明確拒絕接觸則 no-sale 並停止。預期不升級需求、不宣稱 Advance、不推銷擴產。
### 技術需求反例（虛構）
RD 希望耐溫125°C，但實際工況及認證未明，記 explicit 個人願望而非 must；取得核准工況、測試及設計凍結日後才判定技術需求。若現行105°C已足夠，重新確認改善價值。
桌面測試：三組需求敏感度及需求50反例；另以規則檢查禮貌同意、個人願望、具體承諾與拒絕四種狀態。非獨立實戰。

### 增量回歸向量（虛構，尚未實測）
- SPIN-SELLING-R1: 無訪談→僅計畫
- SPIN-SELLING-R2: 客戶否認痛點→撤回或重查
- SPIN-SELLING-R3: 自述損失→待佐證
- SPIN-SELLING-R4: 同意樣品與日期→advance候選
- SPIN-SELLING-R5: 無下一步→continuation

## 11. Agent 調用指令
讀 AGENTS/router/evidence-policy；確認任務是訪談準備或事後分析。讀 S1/S2/TOC 交接 ID，依 D1–D10 執行。每次最多三項核心假設，依角色生成中性 S/P/I/N 與反證題；不得生成虛構客戶回答。只依客戶自主陳述升級需求，分離自述、獨立驗證與組織權責。量化遵循 TOC 及證據規範，缺值 null；先比較現狀及無採購方案。輸出第7節契約、客戶可核對摘要與內部行動，分離機密。未確認承諾標 unknown/continuation，不推定成交。缺必要資料 conditional/blocked；不得假扮 Rackham 或聲稱 planned 模組已執行。

## 12. 來源與版本
查核日 2026-12-23；本次核對出版者頁面、原著章節預覽與後續實務文章，未通讀完整原著或獨立重算研究資料。
- R1 Neil Rackham, SPIN Selling, McGraw-Hill, 初版1988，章4 The SPIN Strategy；O'Reilly 原著預覽：https://www.oreilly.com/library/view/spin-selling/9781260027099/ch04.html 。支持四類問題與需求發展。
- R2 Neil Rackham, SPIN®-Selling, Routledge 1995 版出版者頁：https://www.routledge.com/SPIN--Selling/Rackhamah2/p/book/9781003073024 。支持研究規模（出版者所述）、大型銷售、需求、能力、異議及承諾章節；細節及頁碼仍待完整原文核對。
- R3 Journal of Sales Transformation, Spotlight on SPIN® Selling from Huthwaite International, https://www.journalofsalestransformation.com/spotlight-on-spin-selling/ 。後續實務詮釋；支持彈性提問、準備與推進。作者及精確日期未核對。
v0.1.0：初版；題庫、需求狀態、關卡、量化及案例為專案延伸。原著細節、獨立測試與產業校準待完成。

## 13. L5 驗收
- [x] 原始思想與專案延伸區分，來源可追溯（部分核對）
- [x] 核心機制、觸發及排除條件
- [x] 輸入輸出契約、SOP、決策規則
- [x] B2B 應用及訪談問題
- [x] 缺失、風險、失效與反證
- [x] 協作依賴及交接
- [ ] 正反案例獨立驗證（桌面算例已建立）
- [x] Agent 指令及 metadata
- [ ] 獨立審查、基準測試及實戰紀錄
維持 draft；L5 為設計目標。上游 planned 標記待索引整合時更新。


v0.2.0：增量深化，保留draft；來源交叉驗證、獨立測試及正式L5驗收延後，全文非強制。

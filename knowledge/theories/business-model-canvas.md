---
id: business-model-canvas
name: 商業模式九宮格
name_en: Business Model Canvas
type: theory
version: 0.2.0
status: draft
language: zh-TW
maturity_target: L5
domains: [商業策略, 客戶研究, B2B顧問式銷售]
tags: [BMC, 商業模式, 獲利邏輯, 客戶背景, 價值創造, 供應鏈, 商機假設]
use_cases: [新客戶研究, Account Planning, 客戶營收成本分析, 產品切入點, 拜訪準備]
triggers: [需要理解客戶如何賺錢, 需要辨識客戶營運依賴, 客戶商業模式發生變化]
exclusions: [單獨預測採購機率, 單獨證明技術可行性, 無法識別分析對象]
required_inputs: [entity_scope, analysis_goal, as_of]
optional_inputs: [financials, product_portfolio, interviews, supplier_data, own_product_specs]
outputs: [canvas, business_logic, dependencies, opportunity_hypotheses, discovery_questions, evidence_ledger, stage_handoff]
workflow_stages: [S1, S2, S3, S4, S5]
complementary_models:
  - {id: michael-porter, status: planned}
  - {id: technology-roadmapping, status: planned}
  - {id: theory-of-constraints, status: planned}
  - {id: spin-selling, status: planned}
  - {id: key-account-management, status: planned}
  - {id: value-proposition-canvas, status: planned}
  - {id: meddpicc, status: planned}
  - {id: roi-tco, status: planned}
conflicting_models: []
source_refs: [R1, R2, R3, R4, R5, R6]
reviewed_at: null
---
# Business Model Canvas — Alexander Osterwalder & Yves Pigneur

## 1. 執行摘要
BMC 是描述組織如何創造、交付及取得價值的簡化模型，不是財務預測或採購資格模型。[R1–R3] 分析單位為特定法人、事業部、產品線與時間切片；同公司多種商業模式應分開建模。九個區塊：CS 客群、VP 價值主張、CH 通路、CR 客戶關係、RS 收入、KR 關鍵資源、KA 關鍵活動、KP 關鍵夥伴、CO 成本結構。
執行：確認範圍→蒐集資料→填九格（未知保留）→連結付費者、價值、交付活動及成本→找出矛盾、依賴與變化訊號→建立可反證的商機假設→設計訪談與交接。九格填滿不代表真實或可行。
顧問式銷售延伸：從客戶的客戶開始，追問其購買理由、客戶必須達成的營運指標、阻礙與我方可能改善的環節。每個切入點必須連結證據、受益角色、價值機制、商品能力、替代方案及驗證行動。未有我方規格不得宣稱匹配；未有採購資訊不得推定成交；未有基準數據不得計算確定 ROI。輸出 S1 交接契約與證據台帳，後續模型只讀必要欄位。身份不明則 blocked；身份明確但核心資訊不足則 conditional，列責任角色與待確認期限；資料足夠描述 S1 才 pass，並不代表後續階段通過。

## 2. 原始思想與源流
Osterwalder 與 Pigneur 的研究將商業模式抽象為共同描述語言，2010 年出版 Business Model Generation。BMC 聚焦整體商業運作，而非僅產品功能。[R1,R2,R6] 原始框架是九區塊及其整體一致性；Strategyzer 後續指引強調分離現在與未來、避免孤立元素及持續驗證。[R3,R4] 外部市場、技術、產業及總體環境是模型的背景，不是第十格。[R5]
本專案的商機排序、證據台帳、階段放行、產品匹配與業務訪談是衍生設計，不歸因於作者。BMC 不等於 Value Proposition Canvas、Lean Canvas、Porter 價值鏈或完整財務模型。

## 3. 思維模型與因果機制
| 區塊 | 定義與變數 | 觀察訊號 | 反證或限制 |
|---|---|---|---|
| CS | 服務的客群；使用者、付款者、受益者分離 | 分部、終端市場、客戶集中度 | 通路商不一定是終端使用者 |
| VP | 客群選擇該供給的理由 | 品質、交付、性能、便利、風險 | 宣傳語不等於客戶實際選擇理由 |
| CH | 觸達、成交、交付與服務途徑 | 直銷、代理、平台、售後網絡 | 通路存在不代表有效 |
| CR | 獲客、維繫、擴張的互動方式 | 合約、續約、共同開發、支援 | 合約長不等於忠誠 |
| RS | 付費者、計價單位、頻率與收入來源 | 單次交易、訂閱、授權、服務 | 營收不等於現金流或利潤 |
| KR | 支撐模式的必要資產與能力 | 設備、人才、IP、資料、資金 | 資產存在不等於可用產能 |
| KA | 交付價值不可缺少的工作 | 研發、製造、驗證、物流、維護 | 活動重要不等於瓶頸 |
| KP | 外部合作與供應依賴 | 外包、認證、關鍵料件、合作契約 | 供應商名單不等於可替換性 |
| CO | 維持模式的成本及成本驅動因子 | 材料、人力、折舊、保固、物流 | 集團成本不能直接分配至單品 |

原理來源 R1–R4；表內訊號及反證為專案延伸。
因果鏈（待驗證而非定律）：CS 的任務與限制→VP→CH/CR→RS；KR/KP→KA→VP；KR/KA/KP/CH/CR→CO。每條邊記錄來源與方向。若客群改變，可能牽動認證、通路、服務及成本；不能假設所有變動必然發生。雙邊平台分別畫出付款與受益關係，避免將免費使用者誤作付費者。
收入診斷可用 Σ(銷量×淨單價) 加其他不重複收入；訂閱依有效訂戶與期間收入計算。毛利＝收入－銷貨成本；營業利益另扣營業費用。單位、期間、幣別一致，缺值不補零；不得從公開集團毛利率反推個別產品毛利。這些是輔助會計關係，不是 BMC 原生公式。

### 3.2 商業模式情境與單位經濟
以現況、目標及替代模式分開建模，保留同一segment_id與版本差異。通路收入橋接：終端銷量×品牌實收淨價（非零售標價），扣除退貨、折讓及通路費用時先核對是否已含於淨價。訂閱模式以期初客戶＋新增−流失＝期末客戶，收入以實際服務期間計；CAC、LTV須同客群及期間，未知留空。單位貢獻＝淨收入−增量變動成本；損益兩平量＝可歸屬固定成本／正單位貢獻，負貢獻不因擴量自動改善。此為專案財務輔助，非原始九宮格公式。

## 4. 輸入契約
| 欄位 | 型別／單位 | 必要性 | 來源、時效與缺失處理 |
|---|---|---|---|
| entity_scope | 法人、事業部、產品線、地區物件 | 必填 | 官網、登記、年報；法人不明停止，事業部未知縮小範圍 |
| analysis_goal | 字串 | 必填 | 使用者；不明先確認任務 |
| as_of | ISO 日期 | 必填 | 分析日；記錄資料實際日期 |
| financials | 金額、幣別、期間、口徑陣列 | 選填 | 最新可得財報；缺失保留未知 |
| product_portfolio | 產品、客群、應用、版本陣列 | 選填 | 官網、型錄、公告；區分已上市與規劃 |
| interviews | 角色、日期、紀錄、授權陣列 | 選填 | 客戶確認；自述標示，過期重查 |
| supplier_data | 夥伴、依賴、合約狀態陣列 | 選填 | 授權文件或公開資料；不猜供應商 |
| own_product_specs | 規格、限制、版本、交期狀態 | S2/S5 條件必填 | 工程核准資料；缺失不得確認匹配 |
每筆輸入附來源 ID、適用範圍及有效期；沒有有效期則待重查。只分析授權資料，公共 repo 不存客戶機密。

## 5. 分析 SOP 與決策規則
| 步驟 | 輸入與操作 | 輸出及判斷 |
|---|---|---|
| A1 | 確認法人、產品線、期間、目標；分離現況與未來 | scope；身份不明 blocked |
| A2 | 優先財報、正式型錄、公告、授權訪談；建立來源台帳 | evidence_ids；矛盾並列 |
| A3 | 從 CS/VP 建立市場側，再補 CH/CR/RS、KR/KA/KP/CO | 九格各含主張 ID 或 UNKNOWN |
| A4 | 檢查每筆收入對應付款者與價值，每項價值對應交付活動及資源，每項重大成本有驅動因子 | dependencies、orphan_elements；未連結標待驗證 |
| A5 | 比較不同時點或事業模式，檢查外部變化與經營指標 | change_signals；不可將預測當現況 |
| A6 | 將訊號轉為痛點假設，列替代解釋、受益角色、可能改善機制 | opportunity_hypotheses；無證據則低信心 |
| A7 | 核對我方能力與客戶限制，建立訪談、PoC 或資料請求 | discovery_questions、next_actions；缺規格不承諾 |
| A8 | 反方審查、交接、記錄版本 | gate_status；關鍵未知附責任角色及期限 |

排序採專案自訂定性規則：先排除不合法、不具可行性或明確無需求者；再按已知商業影響（高/中/低/未知）、證據信心、可驗證性及時間敏感性排序。高影響低信心優先驗證，不優先承諾；影響未知不得當低或零。若排序因假設改變而翻轉，保留並列並優先收集能區分的資料。無實證權重，故不給精確分數或成交機率。覆蓋率可報有來源區塊數/9，僅衡量資訊完整性，不是客戶價值或模型準確率。

### 5.2 商業模式壓力測試
依序檢查付費者、價值、交付能力、獲利及現金週期；每條關係標claim_id與反證。對需求、淨價、退貨、通路抽成、MOQ與庫存週轉建立低中高情境，避免將集團營收當可服務採購額。OEM/ODM情境分離品牌商零售收入、品牌實收與代工廠收入；比較自製、外包、第二來源與不開發。若低價大單單位貢獻為負，先查可驗證的成本改善與合約條件，不以客戶名氣放行。

## 6. B2B 顧問式銷售應用
以下為專案衍生 playbook。分析視角是「客戶如何服務其客戶」，不是先推銷我方產品。
| 區塊 | 商機線索 | 開放式訪談問題 | 反證問題 |
|---|---|---|---|
| CS | 新市場、客群集中 | 哪些客群正在改變需求？ | 是否只是既有客戶移轉？ |
| VP | 性能、可靠度、交付要求變動 | 客戶選擇你們最重視什麼？ | 哪些規格提升不會影響選擇？ |
| CH | 新通路、交付範圍 | 交付及售後在哪些環節最難？ | 是否已有足夠通路能力？ |
| CR | 客製化、續約、服務負荷 | 客戶維繫最耗費哪些資源？ | 客戶是否願意接受標準化？ |
| RS | 新收入模式、價格壓力 | 收入成長由哪些因素帶動？ | 成長是否伴隨利潤下降？ |
| KR | 產能、人才、技術資產 | 哪些資源最難取得或擴充？ | 是否存在閒置資源？ |
| KA | 良率、週期、驗證、維護 | 哪個流程最常影響交付目標？ | 改善該流程會否只轉移瓶頸？ |
| KP | 單一來源、供應風險 | 選擇供應商的條件及變更流程是什麼？ | 現有供應商是否已有改善方案？ |
| CO | 材料、報廢、停機、保固 | 哪些成本最值得改善，如何衡量？ | 改善是否增加其他成本？ |

S1：產出客戶商業模式、價值與獲利邏輯、策略訊號及缺口。S2：將 VP/CS 變化交給 Roadmapping，核對需求時窗、規格、認證與自家供給；BMC 不生成未公開時程。S3：將 KA/KR/KP/CO 依賴交給 TOC/SPIN，確認真正瓶頸與影響。S4：RS/CO/CS 提供客戶價值背景，但需另查可服務支出、毛利、資源投入與採購資格。S5：把 VP 與營運指標交給 VPC/ROI-TCO，設計基準、方案、維持現狀及驗收。S6：只傳已核實洞察與標示假設，不以 BMC 代替提案框架。
突破口卡片：訊號→受影響區塊→痛點假設→商業指標→受益角色→我方能力（已證實/待驗證）→障礙→替代解釋→驗證問題→下一步。例：新市場認證要求可能增加測試負荷；先問現有驗證能力與外包策略，而非直接推銷測試設備。
拜訪前：挑選最多三個有依據的假設；不足三個不湊數。拜訪中：先確認商業目標，再問流程、基準、影響、替代方案、責任人。拜訪後：回寫證據與反證，更新狀態，約定下一次驗證。對外只使用獲授權資訊。

## 7. 輸出契約
canvas 為九個固定鍵 CS/VP/CH/CR/RS/KR/KA/KP/CO，每鍵為主張 ID 陣列；business_logic 為因果邊與付款鏈陣列；dependencies 為資源/活動/夥伴與交付關係；opportunity_hypotheses 為突破口卡片；discovery_questions 為角色、問題、待驗證主張；evidence_ledger 遵循 evidence-policy；stage_handoff 遵循 AGENTS。
最小示例（虛構；省略的台帳欄位以 null 補齊，不代表已驗證）：
```yaml
stage_id: S1
inputs: {entity_scope: "虛構 A 公司/模組事業", as_of: "2026-12-23", analysis_goal: "拜訪準備"}
findings:
  - {claim_id: C1, statement: "模組事業對 OEM 銷售", status: FACT, evidence_ids: [E1], confidence: high}
  - {claim_id: C2, statement: "可能存在驗證產能壓力", status: HYPOTHESIS, evidence_ids: [E2], confidence: low}
  - {claim_id: C3, statement: "成本結構未知", status: UNKNOWN, evidence_ids: [], confidence: unknown}
canvas: {CS: [C1], VP: [], CH: [], CR: [], RS: [], KR: [], KA: [C2], KP: [], CO: [C3]}
evidence_ids: [E1, E2]
assumptions: [C2]
unknowns: [VP, CH, CR, RS, KR, KP, CO]
next_actions:
  - {owner: 業務, due_date: null, action: "與客戶確認驗證負荷及訪談日期", acceptance: "取得基準或明確否認"}
gate_status: conditional
```
空陣列代表未取得資訊，實際交付應逐格建立 UNKNOWN 主張。E1/E2 是第10節模擬證據，不能用於真實客戶。所有主張需補 as_of、scope、assumptions、counterevidence、validation_action、owner、due_date；所有證據需補來源類型、發布者、標題、URL/內部引用、日期、定位、支持主張、權限。下游以 ID 引用，不重複全文。

## 8. 協作與衝突
| 模組（均 planned） | 交接 | 邊界 |
|---|---|---|
| michael-porter | CS/VP/KP、外部訊號 | BMC 描述模式；Porter 解釋產業結構，不能互代 |
| technology-roadmapping | VP 變化、KR/KA、需求假設 | 時程需獨立證據 |
| theory-of-constraints | KA/KR/CO、依賴圖 | 重要活動未必是系統限制 |
| spin-selling | 痛點假設、受益角色 | 訪談確認後才升級需求狀態 |
| key-account-management / meddpicc | RS、客群、商機線索 | 客戶價值與成交資格分開 |
| value-proposition-canvas / roi-tco | VP、基準指標、成本驅動 | 不把功能直接等同收益 |
無已知必然理論衝突；若成本優化與差異化價值衝突，保留不同方案，依客戶目標、證據及限制裁決。尚未建立的模組不得宣稱已調用。BMC 不依賴其他知識模組即可執行 S1 初步診斷。

## 9. 限制、紅旗與失效模式
- 靜態畫布不能證明動態因果、競爭優勢或未來預測；用時間切片及外部分析補足。
- 集團、子公司、產品線混用會造成錯誤成本與客群歸因。
- 企業宣傳、媒體轉載、客戶自述不等於獨立驗證；重大矛盾降低信心。
- 公開營收不等於我方可服務市場；擴產不等於採購；現有供應商不等於可替換。
- 不可把九格填滿、資訊覆蓋率或大師知名度當作成功指標。
- 非營利或公共機構需調整價值取得與使命指標；不可強套營收獲利。
- 無法人身份停止；缺關鍵資料降級；技術、價格、交期承諾交工程/商務核准；機密禁止進公共 repo。

## 10. 案例與反例
### 正例（完全虛構，桌面演練）
E1：模擬年報稱 A 模組事業對 OEM 銷售。E2：模擬公告稱將增加高可靠度產品驗證項目。E3：模擬工程訪談確認驗證排隊每批 2 天，但未確認其為交付瓶頸。E4：模擬我方型錄僅證明支援某測試介面，未證明完整認證相容。
A1–A4：CS=OEM、VP=高可靠度（若只有公告則假設）、KA=驗證、KR=測試能力待查、RS/CO 等未披露；連結驗證活動與交付價值。A5–A7：C2 假設驗證排隊影響交付；替代解釋是客戶需求不足或其他流程限制。先問排隊分布、交付延誤原因、測試覆蓋及驗收條件。若確認驗證是限制且介面相容，再提出 PoC；成功條件由客戶與工程共同訂定。S1 conditional，S5 不放行確定 ROI。預期：形成可驗證切入點而非訂單預測。
### 反例（完全虛構，桌面演練）
B 公司公告擴廠，但新廠已採用封閉式整線合約，且既有驗證能力充足。若業務僅依擴產推定設備需求，則違反 KP/KA 的依賴檢查。反證為授權採購確認無獨立採購窗口及產能紀錄。撤回原商機假設；若合約未到期且無替代入口，暫停投入，僅在客戶允許時追蹤未來更新週期。預期：不虛構商機、不計算 ROI、不以營收規模推定成交。
桌面檢查：兩例均能產生九格或未知、反證、下一步及 conditional/blocked 邏輯；未執行真實客戶測試或獨立自動化基準測試。

### 增量桌面檢查（虛構）
| ID | 條件 | 預期 | JS簡化斷言 |
|---|---|---|---|
| B01 | 淨價80、銷量100 | 收入8000 | pass |
| B02 | 單位淨價80、變動成本60 | 貢獻20 | pass |
| B03 | 固定成本1000、貢獻20 | 損益兩平50 | pass |
| B04 | 單位貢獻負數 | 無正損益兩平量 | pass |
| B05 | 期初100、新增20、流失5 | 期末115 | pass |
| B06 | 集團收入已知、採購額未知 | 採購額維持未知 | pass |
僅驗證簡化算術、集合或狀態標籤；不代表完整Agent、語義或實戰驗收。

## 11. Agent 調用指令
任務：依本模組建立指定客戶的商業模式及顧問式銷售切入假設。先讀 AGENTS、router、evidence-policy；確認 entity_scope、analysis_goal、as_of；按 A1–A8 執行，低風險先讀摘要，高影響或例外讀相關章節。逐格記錄主張與證據，不明則 UNKNOWN；檢查付款鏈與活動依賴；每個突破口提出至少一個替代解釋與驗證問題。輸出第7節契約、前三項有依據的切入點（不足則明示）、下一步、責任角色、期限或待確認、調用版本。不得模仿作者、捏造客戶資料、承諾未確認產品能力、將假設當事實或聲稱 planned 模組已執行。必要資料不足時 conditional/blocked；外部提案另做證據及授權審查。

## 12. 來源與版本
查核日期：2026-12-23。下列 R2–R6 為本次檢索到的官方資料；R1 為原著書目，未取得全文，不捏造頁碼。
- R1 Alexander Osterwalder, Yves Pigneur, Business Model Generation, Wiley, 2010, ISBN 9780470876411；支持原始框架與書目；全文未核對。
- R2 Alex Osterwalder, What is a business model?, 日期未確認，https://www.strategyzer.com/library/what-is-a-business-model ；支持九區塊與簡化模型。
- R3 Strategyzer, The Business Model Canvas, 日期未確認，https://www.strategyzer.com/library/the-business-model-canvas ；支持分析單位、區塊依賴及驗證。
- R4 Strategyzer, The Business Model Canvas Instruction Manual, PDF 第5、7頁，出版日期未確認，https://www.strategyzer.com/downloads/tools/The-Business-Model-Canvas-Instruction-Manual.pdf ；支持一致性及現況/未來區分；本次核對搜尋摘錄，未通讀 PDF。
- R5 Alex Osterwalder, Navigating Your Business Model Environment, 2014-08-04, https://www.strategyzer.com/library/your-business-model-environment ；支持外部環境。
- R6 Strategyzer, Business Model Generation: Book Summary & Key Takeaways, 2025-03-31, https://www.strategyzer.com/library/business-model-generation-book-summary ；官方二手摘要，支持作者及框架。
版本 0.1.0：初版；B2B 延伸、契約與案例由本專案設計；無獨立審查人。

## 13. L5 驗收
- [x] 原始思想與專案延伸區分，來源可追溯（原著全文待核）
- [x] 核心機制、觸發及排除條件
- [x] 輸入輸出契約、SOP、決策規則
- [x] B2B 應用與訪談問題
- [x] 缺失、風險、失效與反證
- [x] 協作依賴及交接
- [ ] 正反案例獨立驗證（已撰寫並桌面檢查，尚未實測）
- [x] Agent 指令與 metadata
- [ ] 獨立審查、基準測試與實戰紀錄
狀態 draft；L5 為設計目標，不宣稱已達 stable。索引待後續批次建立。


v0.2.0：增量深化；原著全文逐項核對不作本輪門檻，獨立驗收及來源升級保留。維持draft。

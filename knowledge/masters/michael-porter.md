---
id: michael-porter
name: 麥可波特
name_en: Michael E. Porter
type: master
version: 0.2.0
status: draft
language: zh-TW
maturity_target: L5
domains: [競爭策略, 產業經濟, 價值鏈, B2B顧問式銷售]
tags: [five-forces, value-chain, generic-strategies, positioning, trade-offs, strategic-fit, supplier-entry, competitive-advantage]
use_cases: [產業分析, 客戶競爭定位, 供應鏈切入, 產品Roadmap, 競爭替代, 價值提案]
triggers: [需要解釋產業獲利壓力, 需要定位客戶競爭優勢, 需要找出策略相容的供應機會]
exclusions: [單獨預測成交, 未定義產業邊界, 單獨證明技術可行性]
required_inputs: [entity_scope, industry_scope, analysis_goal, as_of]
optional_inputs: [bmc_handoff, competitor_data, financials, activity_data, procurement_data, own_product_specs]
outputs: [industry_structure, force_assessments, value_chain, positioning, activity_fit, opportunity_hypotheses, discovery_questions, stage_handoff, evidence_ledger]
workflow_stages: [S1, S2, S3, S4, S5, S6]
complementary_models:
  - {id: business-model-canvas, status: draft}
  - {id: technology-roadmapping, status: planned}
  - {id: theory-of-constraints, status: planned}
  - {id: spin-selling, status: planned}
  - {id: key-account-management, status: planned}
  - {id: meddpicc, status: planned}
  - {id: value-proposition-canvas, status: planned}
  - {id: roi-tco, status: planned}
  - {id: challenger-sale, status: planned}
conflicting_models: []
source_refs: [R1, R2, R3, R4, R5, R6, R7, R8, R9, R10]
reviewed_at: null
---
# Michael E. Porter — 競爭策略與價值鏈

## 1. 執行摘要
Porter 的策略分析區分產業結構與企業相對競爭位置：前者影響價值在產業參與者間如何分配，後者取決於企業選擇服務誰、提供何種價值，以及活動配置如何支持相對成本或價格優勢。[R1–R8] 不把成長率、市占率、低售價或最佳實務直接等同競爭優勢。策略是有取捨且相互強化的活動組合；營運效能改善是必要但未必足以維持差異。
最小輸入：客戶法人/事業部、產業產品及地理邊界、分析日、任務。若已有 BMC，引用 CS/VP/KP、KA/KR/CO、RS 及外部訊號的主張 ID，不重做背景調查。先界定客戶所處產業，再獨立界定我方供應市場；不可把兩套五力混成一套。依序分析五力及其驅動因素、客戶價值鏈、相對價格與成本、競爭定位、取捨與活動契合；再把壓力轉為可驗證的業務假設。五力強弱代表對焦點產業獲利的壓力，不是對我方成交的機率。
顧問式銷售延伸：找出客戶為維持其競爭位置必須改善的活動，辨識我方可影響的成本、品質、速度、風險或差異化指標。每項突破口須包含證據、因果路徑、受益角色、產品契合狀態、採購障礙、反證與驗證行動。比較現有供應商、自製、外包、替代技術及維持現狀；未有規格、基準或授權不可承諾效益。產業邊界或身份不明則 blocked；關鍵證據缺失則 conditional；S1 pass 不代表 S2–S6 放行。輸出階段契約與台帳，供 Roadmapping、TOC、SPIN 等後續模組按需引用。

## 2. 原始思想與源流
1979 年 Porter 在 HBR 提出競爭力量分析，1980 年 Competitive Strategy 系統化產業結構與通用競爭策略；1985 年 Competitive Advantage 將活動作為優勢分析單位；1996 年 What Is Strategy? 強化定位、取捨與活動契合，區分營運效能與策略；2008 年重述五力的動態分析。[R1–R4,R10]
核心假設：分析單位是特定事業及其競爭環境；價值創造與價值取得不同；相對優勢需要比較對象；產業結構與活動配置皆會改變。競爭不只是同業對抗，也包括交易雙方及替代選項。
原始理論包括五力、通用策略、價值鏈、定位、取捨與契合。以下 B2B 雙視角、商機卡、證據門檻、訪談、評級與交接均為本專案延伸，不是 Porter 原創銷售方法。國家競爭優勢、群聚、共享價值與醫療價值等其他研究不在本批範圍。

## 3. 思維模型與因果機制
### 3.1 Five Forces 五力
焦點產業為提供相近產品/服務的企業群，記錄產品、用途、地區、期間及邊界替代方案。對每一力量記錄行為者、驅動因子、證據、影響方向、時間變化與反證。[R1,R4,R5]
| 力量 | 驅動因素與因果機制 | 可觀察訊號 | 反證 |
|---|---|---|---|
| 現有競爭 | 成長慢、固定成本高、退出困難、差異低可能加劇價格或服務競爭 | 價格趨勢、產能利用、競標、退出 | 高集中但差異化強，價格穩定 |
| 潛在進入 | 規模、資本、認證、通路、轉換成本與預期反擊決定進入壓力 | 新投資、認證取得、通路開放 | 投資公告未轉成有效供給 |
| 替代品 | 不同方式滿足同一需求，依相對價格性能與轉換成本影響需求 | 技術替代、自製、服務化 | 客戶工作條件使替代不可行 |
| 買方力量 | 集中、採購規模、差異低、轉換容易或向上整合提高議價力 | RFQ、雙供應、價格條款 | 認證鎖定、缺乏可用替代 |
| 供應商力量 | 集中、關鍵投入稀缺、轉換困難或向下整合提高價值取得能力 | 缺料、交期、合約、獨家技術 | 多個合格來源且切換成本低 |

上述訊號是診斷線索，不是單獨充分條件。區分價格敏感度與實際議價能力；買方可能重視成本卻缺乏替代。替代品與同業產品按需求滿足方式分類，避免重複。政府、技術、互補品透過改變五力影響結構，不機械加為第六力。集中度 HHI=Σ市場份額平方；若份額用百分點則尺度 0–10000，若用比例則 0–1。只在市場範圍與份額可靠時使用，不能以 HHI 直接判定力量或法律結論。此為輔助指標非 Porter 專屬公式。
雙視角：A 客戶產業（客戶的買方、供應商、同業、進入者、替代）；B 我方供應市場（客戶是買方，我方與其他供應商為同業，替代可能是客戶自製）。A 的供應壓力可能是 B 的供應商優勢，也可能促使客戶降低依賴；不預設方向。

### 3.2 Value Chain 價值鏈與 Value System 價值系統
原始通用分類：主要活動為進料物流、營運、出貨物流、行銷銷售、服務；支援活動為企業基礎設施、人力資源管理、技術發展、採購。[R2,R6] 依產業重畫活動，不強迫軟體或服務企業套用製造流程。價值系統包含上下游企業及通路；BOM、組織圖、供應商清單都不是價值鏈本身。
| 活動 | B2B 可觀察指標 | 可能切入與驗證 |
|---|---|---|
| 進料物流 | 庫存天數、缺料、來料不良 | 交期穩定、替代料；確認安全庫存與認證 |
| 營運 | 良率、節拍、停機、能耗 | 製程改善；確認瓶頸及測量口徑 |
| 出貨物流 | 準時交付、運輸損耗 | 包裝、追蹤；確認服務水準 |
| 行銷銷售 | 報價週期、產品差異、得標原因 | 支援新應用；確認終端需求 |
| 服務 | 維修時間、保固成本 | 診斷、備件；確認故障模式 |
| 基礎設施 | 合規、資本配置、資訊治理 | 系統整合；確認權限與預算 |
| 人力資源 | 訓練時間、技能缺口 | 易用性、自動化；確認採用成本 |
| 技術發展 | 設計週期、驗證負荷、技術成熟度 | 共同開發；確認介面及驗收 |
| 採購 | 合格來源數、總成本、供應風險 | 第二來源；確認供應商准入 |

每個活動節點含輸入、輸出、資源、成本驅動、價值驅動、責任角色、指標及證據。每條連結記錄上游變動如何影響下游（如材料公差→良率→交付），及可能反證。局部降本若增加報廢、保固或延誤，不得宣稱整體價值改善。活動重要不等於 TOC 瓶頸。
相對優勢診斷：同口徑比較價格 P、單位成本 C、銷量 Q，簡化貢獻=(P-C)×Q（C 須明定為單位變動成本才可稱貢獻；非完整營業利益）。價格溢價=(P客戶-P基準)/P基準；成本差=(C基準-C客戶)/C基準；基準非正或未知不計算。比較產品組合、品質、服務、期間與幣別；沒有可比資料則定性。ROIC 可用 NOPAT/平均投入資本，須明定調整口徑；不可用毛利率代替 ROIC。公式為專案輔助，不是五力評分公式。

### 3.3 Generic Strategies 通用競爭策略
| 競爭範圍 | 相對成本優勢 | 差異化優勢 |
|---|---|---|
| 廣泛 | 成本領導 | 差異化 |
| 狹窄 | 成本聚焦 | 差異化聚焦 |
[R1,R2,R7] 成本領導是相對成本結構優勢而非必須最低售價；差異化是目標買方願意認可的獨特價值而非規格最多；聚焦是選擇特定範圍並配置活動，而非公司規模小。低成本與差異化可能同時成立，但必須檢查活動是否相容及是否有可持續機制。不能僅因混合策略便斷言卡在中間。
診斷順序：目標客群→選擇理由→可比價格/成本→活動配置→未服務範圍→反證。成本領導客戶可能重視總成本、穩定性、規模；差異化客戶可能重視性能、上市速度、可靠度；聚焦客戶可能重視特定認證與應用。均須驗證，不能從策略標籤直接推定採購偏好。

### 3.4 Strategic Positioning 策略定位
[R3,R7] 定位可從產品/服務種類、特定需求、接觸方式或客戶可及性出發，三者可能重疊。用一句可驗證命題描述：為哪類客群、滿足何種需求、以何種不同活動、相對何種替代、選擇不做什麼。若只有口號、沒有活動或相對證據，標為假設。
營運效能是更有效率地做相近活動；策略則是活動選擇及組合。單一改善可帶來實際效益，但競爭者可複製時不必然構成長期優勢。檢查客戶的品質、成本、交付及服務承諾是否由活動支持。

### 3.5 Trade-offs 與 Strategic Fit
取捨源自形象/聲譽、活動配置不相容、內部協調與控制限制。[R3,R8] 建立取捨表：選項、受益客群、放棄項目、資源衝突、影響指標、反證。若技術改善能解除取捨，應重新驗證而非假定永遠存在。
活動契合三層（R3 原著概念，全文待核）：第一層活動與定位一致；第二層活動相互強化；第三層跨活動協調降低重複或浪費。用活動圖標記正向強化、衝突、依賴及未知；驗證每條邊的機制。例：標準化設計→共用料件→採購規模→低成本，若客製化方案破壞共用性，可能不適合。相反，模組化若能保留共用性並支援客製，可能解除衝突，需實測。活動系統較單一活動難模仿，但不是不可模仿保證。[R9]

### 3.6 動態競爭與活動系統深化（專案操作化）
建立兩期力量快照，逐一記錄驅動因素變化、影響方向、時間窗、反證與受影響活動；不將短期價格波動直接視為結構改變。以競爭者可複製性檢查活動優勢：單點技術、互補活動、累積學習、轉換成本及競爭者反應。群聚與地區優勢僅作延伸研究假設：檢查專業供應商、人才、知識外溢與制度條件，不能由地理集中直接推論競爭優勢；參考 The Competitive Advantage of Nations (1990)，書目待交叉驗證。共享價值不在本輪核心範圍。

## 4. 輸入契約
| 欄位 | 型別/單位 | 必要性 | 來源與缺失處理 |
|---|---|---|---|
| entity_scope | 法人、事業部、產品線 | 必填 | 官網/年報；身份不明 blocked |
| industry_scope | 產品、用途、地區、期間、視角 | 必填 | 產業資料及客戶確認；邊界爭議分情境 |
| analysis_goal | 字串 | 必填 | 使用者；不明先確認 |
| as_of | ISO 日期 | 必填 | 分析日，保留來源日期 |
| bmc_handoff | canvas、business_logic、dependencies、claim IDs | 選填 | BMC v0.1.0；核對範圍與日期，無則最小背景研究 |
| competitor_data | 競爭者、替代、份額、價格及口徑 | 選填 | 財報、公開規格、可靠研究；未知不補零 |
| financials | 金額、幣別、期間、成本口徑 | 選填 | 最新可得財報；不可混用集團與事業部 |
| activity_data | 流程、指標、單位、責任角色 | 選填 | 授權訪談、流程紀錄；自述標示 |
| procurement_data | 合格來源、合約、准入、決策流程 | 選填 | 授權文件；未知不得推定可替換 |
| own_product_specs | 規格、版本、限制、交期狀態 | S2/S5 條件必填 | 工程核准；缺失不確認匹配 |
所有輸入記錄 evidence_id、scope、as_of、有效期、權限。價格依報價有效期，Roadmap 依版本及發布日，採購依最近確認；無有效期則待重查。不得將客戶機密放入公共 repo。

## 5. 分析 SOP 與決策規則
| 步驟 | 操作 | 輸出/放行 |
|---|---|---|
| P1 | 確認法人、事業、焦點產業與 A/B 視角；引用 BMC 交接 | scope；身份或邊界不明 blocked |
| P2 | 蒐集每力驅動因素、替代解釋、變化訊號 | evidence_ledger、force_assessments |
| P3 | 畫客戶活動與上下游，標成本/價值驅動及連結 | value_chain、value_system |
| P4 | 比較同口徑競爭者、價格成本、客群及活動 | positioning；資料不足不強制分類 |
| P5 | 列取捨、活動強化/衝突、可模仿性 | activity_fit、tradeoffs |
| P6 | 從產業壓力→策略要求→活動→指標→可能方案建立假設 | opportunity_hypotheses |
| P7 | 檢查我方供給、准入、替代、維持現狀與反證 | discovery_questions、next_actions |
| P8 | 依證據規範審查，輸出 S1 交接及下游限制 | gate_status、版本、缺口 |

專案定性尺度：每力 high/medium/low/unknown，high 表示有充分驅動證據支持重大獲利壓力，medium 表示有壓力但受制衡，low 表示有證據支持壓力有限，unknown 表示不足。另記 confidence（不可混同強度）、trend（rising/stable/falling/unknown）、time_horizon。不得將五力平均成精確產業吸引力分數；找出主導力量及交互作用。情境敏感度：改變市場邊界、認證成本、需求或供給假設，重新判斷方向；若結論翻轉，保留分支。
商機排序：先排除明確不合法、不可行或無需求；再依策略契合、商業影響、證據信心、可驗證性及時效定性排序。高影響低信心優先驗證，不優先承諾；未知不可當零。無歷史校準資料不給權重或成交機率。客戶產業吸引力、客戶戰略價值與商機資格分開。

### 5.2 策略情境與決策門檻
建立基準、買方集中上升、替代技術成熟三種情境；每種重算主導力量與活動影響，若策略排序翻轉則保留分支。供應商切入先核對必要認證、能力、需求與採購准入；任一明確失敗排除該方案，未知只允許可逆驗證。價格溢價須以同規格、服務、期間比較；成本優勢須核對成本口徑，兩者不能以市占代理。

## 6. B2B 顧問式銷售應用
以下為專案延伸。
| 客戶競爭壓力 | 潛在切入 | 開放式問題 | 反證/障礙 |
|---|---|---|---|
| 買方要求降本 | 良率、能耗、總持有成本 | 客戶如何衡量成本改善？ | 降本是否犧牲品質或交付 |
| 供應依賴 | 第二來源、共用料、供應韌性 | 哪些投入最難替換？ | 封閉合約、認證、IP |
| 同業競爭 | 性能、上市速度、服務差異 | 得標與失標主要原因為何？ | 客戶可能只重視價格 |
| 替代技術 | 新應用、模組化、相容方案 | 終端需求正如何改變？ | 替代可能尚不成熟 |
| 新進入者 | 自動化、規模、品質穩定 | 新進者改變哪些競爭條件？ | 進入障礙可能仍高 |

S1：輸出產業地圖、主導力量、價值鏈、客戶策略及缺口。S2：將競爭變化與活動需求交 Roadmapping，形成規格/時窗假設；不生成未公開產品計畫。S3：將活動依賴與成本壓力交 TOC/SPIN，確認真正限制。S4：以產業結構與客戶定位補充 KAM，但可服務支出、毛利、採購資格另查。S5：把活動指標、取捨與基準交 VPC/ROI-TCO，對比現狀及替代方案。S6：以已驗證的競爭壓力及客戶策略形成洞察故事線，交 Challenger/Minto；不可把推測寫成客戶事實。
供應鏈切入卡：焦點活動、上游/下游角色、現有方案、價值指標、准入與認證、設計導入/量產時窗、我方能力狀態、切換成本、反證、責任人、下一步。區分替代現有供應商、第二來源、增量新設計、共同開發、服務改善；每種路徑的驗證與採購障礙不同。
拜訪前選最多三項有依據假設；拜訪中先問競爭目標與終端需求，再問活動、基準、限制、替代及決策流程；拜訪後回寫證據與反證。提案句型：因客戶已確認的策略目標 X，活動 Y 的指標 Z 值得改善；我方方案 A 可能透過機制 B 改善 Z，建議以 C 驗證。未確認部分明示假設，不承諾效益。

## 7. 輸出契約
industry_structure 為視角、邊界、角色、趨勢物件；force_assessments 為每視角五筆力量記錄（force、drivers、strength、trend、confidence、claim_ids）；value_chain 為活動節點與連結；positioning 為客群、需求、相對優勢、策略類型、證據；activity_fit 為活動一致/強化/衝突及取捨；opportunity_hypotheses 為切入卡陣列；discovery_questions 為角色、問題、待驗證 ID；stage_handoff 遵循 AGENTS；evidence_ledger 遵循 evidence-policy。
最小示例（虛構，完整台帳未填欄位以 null 表示）：
```yaml
stage_id: S1
inputs: {entity_scope: "虛構 A 模組事業", industry_scope: "區域工業模組市場/客戶視角", analysis_goal: "供應切入", as_of: "2026-12-23"}
findings:
  - {claim_id: P-C1, statement: "客戶要求增加驗證項目", status: FACT, evidence_ids: [P-E1], confidence: high}
  - {claim_id: P-C2, statement: "驗證負荷可能影響差異化交付", status: HYPOTHESIS, evidence_ids: [P-E1], confidence: low}
  - {claim_id: P-C3, statement: "買方議價力量尚不明", status: UNKNOWN, evidence_ids: [], confidence: unknown}
evidence_ids: [P-E1]
assumptions: [P-C2]
unknowns: [買方力量, 驗證基準, 採購窗口]
next_actions:
  - {owner: 業務, due_date: null, action: "確認驗證負荷、替代方案及訪談日期", acceptance: "取得基準或反證"}
gate_status: conditional
```
P-E1 為第10節模擬證據。實際交付補齊所有主張與證據台帳欄位，包含 scope、as_of、counterevidence、validation_action、owner、due_date、source_type、publisher、locator、access_level 等。期限未定須安排確認期限的行動。下游引用 ID，不複製全文。

## 8. 協作與衝突
| 模組 | 狀態 | 交接及邊界 |
|---|---|---|
| business-model-canvas | draft v0.1.0 | 接 CS/VP/KP、KA/KR/CO、RS、外部訊號與證據 ID；回傳產業壓力、活動依賴及定位修正 |
| technology-roadmapping | planned | 傳策略需求、技術變化、活動限制；時程另證 |
| theory-of-constraints | planned | 傳活動圖、指標與依賴；重要活動未必是瓶頸 |
| spin-selling | planned | 傳痛點假設、受益角色及反證問題 |
| key-account-management / meddpicc | planned | 傳產業風險、定位、准入；不等同客戶價值或成交資格 |
| value-proposition-canvas / roi-tco | planned | 傳價值驅動、基準、取捨及替代 |
| challenger-sale / barbara-minto | planned | 傳已核實洞察、反證及行動 |
BMC 描述商業模式，Porter 分析競爭結構與相對活動配置；若 BMC 宣稱高價值而市場證據顯示無溢價，回寫 VP 假設而非直接否定。TOC 局部瓶頸改善與策略取捨衝突時，以客戶目標及全鏈效益裁決。無法裁決保留分支。未部署模組不得聲稱已調用。Porter 可獨立初步執行，BMC 為可選上游。

## 9. 限制、紅旗與失效模式
- 產業邊界過廣或過窄會扭曲力量；跨平台、多邊市場應分側與情境，補充網路效應及互補關係。
- 五力不是宏觀趨勢清單、競爭者排名或成交預測；靜態快照須加入變化與時點。
- 高成長不等於高獲利；高市占不等於成本優勢；高毛利不等於可持續 ROIC。
- 低價不等於成本領導；功能多不等於差異化；局部效率不等於策略契合。
- 客戶供應商力量高不等於我方有議價力；既有供應商弱不等於可替換。
- 缺乏活動基準、合約或認證資料時只產出假設；不可捏造競爭情報或未公開 Roadmap。
- 不以模型作為反競爭協議或交換敏感價格資訊的依據；合規疑慮交法務。
- 無身份/邊界停止；重大反證降級；工程、商務承諾需核准；公共 repo 禁止機密。

## 10. 案例與反例
### 正例（完全虛構，桌面演練）
P-E1：模擬客戶公告新增高可靠度模組驗證項目；P-E2：模擬訪談指出每批排隊兩天，未證明交付瓶頸；P-E3：模擬我方型錄證明部分測試介面相容；P-E4：模擬客戶說明以可靠度競爭（自述）。
P1–P3：沿用 BMC 的 OEM 客群及驗證活動，定義工業模組市場；五力資料不足均保留 unknown，不因新增驗證推定買方力量高。P4–P5：差異化為待驗證定位，驗證與可靠度可能相互強化。P6–P7：假設測試負荷影響交付；比較新增設備、外包、改善排程與現狀；問排隊分布、失效模式、認證、准入及基準。P8：S1 conditional，S5 不放行確定 ROI。預期：形成策略相容切入點，而非直接推銷設備。
### 反例（完全虛構，桌面演練）
B 公司以標準化、共用料件及規模生產降低成本；業務提出高客製化零件，單價較低但需新增認證、備料及維護。模擬採購與工程資料顯示切換成本超過單價節省，現有合約未到期。P3–P5 辨識活動衝突，P7 比較現狀並撤回降本主張；除非可證明模組化保留共用性且整體 TCO 改善，暫停方案。預期：不以低價推定策略契合或成交。
桌面驗收：兩例具備輸入、證據、反證、下一步及放行狀態；未執行獨立自動化或真實客戶測試。

### 增量回歸向量（虛構）
| ID | 條件 | 預期 |
|---|---|---|
| P-R01 | 產業邊界未知 | blocked |
| P-R02 | 高成長但買方力量強 | 不推定高獲利 |
| P-R03 | 價格低但成本未知 | 成本領導未知 |
| P-R04 | 客戶產業與供應市場不同 | 分開五力 |
| P-R05 | 局部降本破壞品質護欄 | 不放行 |
| P-R06 | 份額50/30/20百分點 | HHI 3800 |
| P-R07 | 基準價100、比較價120 | 溢價20% |
| P-R08 | 必要認證未知 | conditional |

## 11. Agent 調用指令
先讀 AGENTS、router、evidence-policy；確認 entity_scope、industry_scope、analysis_goal、as_of；有 BMC 時引用必要交接欄位及證據 ID。依 P1–P8 執行，先摘要再按需讀完整章節。分開客戶產業與我方供應市場；每力記錄驅動、強度、趨勢、信心及反證；活動圖須連結定位與成本/價值。每個突破口列替代解釋、現狀、准入及驗證問題；輸出第7節契約、最多三項有依據的突破口、下一步與版本。缺資料 conditional/blocked；不得模仿作者、捏造情報、承諾未確認能力或宣稱 planned 模組已執行。

## 12. 來源與版本
查核日 2026-12-23。R1–R4 為原著書目，未取得全文，不捏造頁碼；R5–R10 為本次檢索核對的 HBS 官方資料摘錄，非完整原著查核。
- R1 Michael E. Porter, Competitive Strategy: Techniques for Analyzing Industries and Competitors, Free Press, 1980；五力、通用策略。
- R2 Michael E. Porter, Competitive Advantage: Creating and Sustaining Superior Performance, Free Press, 1985；價值鏈、相對優勢。
- R3 Michael E. Porter, What Is Strategy?, Harvard Business Review, Nov–Dec 1996；定位、取捨、契合與營運效能。
- R4 Michael E. Porter, The Five Competitive Forces That Shape Strategy, Harvard Business Review, Jan 2008；五力及結構變化。
- R5 HBS Institute for Strategy and Competitiveness, The Five Forces, 日期未標，https://www.isc.hbs.edu/strategy/business-strategy/Pages/the-five-forces.aspx
- R6 同機構, The Value Chain, 日期未標，https://www.isc.hbs.edu/strategy/business-strategy/Pages/the-value-chain.aspx
- R7 同機構, Strategic Positioning, 日期未標，https://www.isc.hbs.edu/strategy/business-strategy/Pages/strategic-positioning.aspx
- R8 同機構, Making Strategic Trade-offs, 日期未標，https://www.isc.hbs.edu/strategy/creating-a-successful-strategy/Pages/making-strategic-trade-offs.aspx
- R9 同機構, Fit Across the Value Chain, 日期未標，https://www.isc.hbs.edu/strategy/creating-a-successful-strategy/Pages/fit-across-the-value-chain.aspx
- R10 同機構, Strategy Explained, 日期未標，https://www.isc.hbs.edu/strategy/Pages/strategy-explained.aspx
版本 0.1.0 初版；雙視角、評級、商機卡、契約及案例為專案設計。無獨立審查人。

## 13. L5 驗收
- [x] 原始思想與專案延伸區分，來源可追溯（原著全文待核）
- [x] 核心機制、觸發及排除條件
- [x] 輸入輸出契約、SOP、決策規則
- [x] B2B 應用與訪談問題
- [x] 缺失、風險、失效與反證
- [x] 協作依賴及交接
- [ ] 正反案例獨立驗證（桌面演練已撰寫）
- [x] Agent 指令及 metadata
- [ ] 獨立審查、基準測試及實戰紀錄
維持 draft，L5 為設計目標。索引待 Batch 5；Router 與 BMC 舊版 planned 標記需依實際檔案存在性判斷，後續統一更新。


v0.2.0：增量深化，保留既有13節與契約；新增回歸向量尚未獨立實測，完整L5認證延後，維持draft。

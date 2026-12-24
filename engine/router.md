---
id: mastermind-router
version: 0.4.0
status: draft
---
# 理論調度與漸進檢索

## 輸入與輸出
輸入：task_id、目標、客戶/產品範圍、分析階段、已有資料、限制、受眾、可用模組清單。輸出：選定模組 ID/版本、角色、分數、理由、缺失輸入、讀取層級、執行順序、交接欄位、停止條件。

## 選擇流程
1. 分解任務為 AGENTS.md 的 S1–S6；單點任務只執行必要階段。
2. 優先讀 index/module-index.yaml，否則讀現有 metadata。不得把規劃中的模組當作可用模組。
3. 硬性排除：不適用情境命中、必要輸入缺失且不可替代、版本不可取得。draft 可探索但不能宣稱已驗證；對外高風險主張另行核對。
4. 對剩餘候選以任務契合 0–3、輸入可用 0–2、輸出契合 0–2、互補性 0–2、額外成本 0–1 評分；總分為前四項相加減成本。每項附理由；此為專案啟發式而非經驗校準模型。預設 6 分以上可選，平分優先直接契合、證據較佳、成本較低者。
5. 每階段預設一個主模型、最多兩個協同模型；高風險結論指定反方角色，可由同一模型的獨立反證步驟承擔，不假稱多個獨立 Agent。
6. 依賴排序後執行；遇循環依賴，先輸出暫定假設，指定回寫條件。輸入不足時回傳缺口與驗證問題，不強行評分。
7. 整合時保留各模型主張 ID，合併重複證據；衝突以適用假設、證據強度、可驗證性與客戶目標裁決。無法裁決則保留方案分支。

## 預設調度矩陣（以索引及實際檔案可用性為準）
| 階段 | 主模型候選 | 協同候選 | 交接 |
|---|---|---|---|
| S1 | business-model-canvas | michael-porter | 商業模式、價值鏈、策略訊號 |
| S2 | technology-roadmapping | michael-porter | 技術差距、需求時窗、能力限制 |
| S3 | theory-of-constraints | spin-selling | 痛點假設、驗證問題、突破口 |
| S4 | key-account-management | meddpicc | 客戶價值、商機成熟度、資源優先度 |
| S5 | value-proposition-canvas | value-based-selling、roi-tco | 方案、效益、成本、PoC |
| S6 | barbara-minto | challenger-sale | 提案、洞察故事線、行動 |

## Token 管理
索引每模組目標 100–200 tokens；摘要 500–1000；全文 4000–8000，複雜模組可超出並記錄原因。先讀索引，再讀摘要，只有遇到例外、來源查核、衝突或高風險決策才讀全文相關章節。若工具不支援局部讀取，承認全文成本；不得宣稱節省已實測。預設每階段知識載入軟上限 3000 tokens，超出時記錄理由，不截斷必要證據。以階段輸出契約傳遞結果，避免反覆載入原始長文。

## 停止與降級
無可用模組：回傳 unavailable，明示可做一般分析但非智囊團調用。必要證據不足：conditional 或 blocked。低價值重複模型：跳過。涉及未確認技術可行性或承諾：轉工程/商務審核。

## 基準情境（待實測）
只有客戶名稱：先由 launcher 預填工作台；提交後 S1 可開始，S2–S5 缺資料不得產出確定性匹配或 ROI。已有需求但無決策資訊：S3 可驗證，S4 商機資格保留未知。所有模組尚未建立：不得回報成功調用。

## Batch 8.1 擴充候選
- S1：philip-kotler（市場區隔與定位）、peter-drucker（企業目的與顧客價值）。
- S2：philip-kotler（市場需求）、clayton-christensen（需求情境及創新路徑）。
- S3：clayton-christensen（JTBD、採用阻力）。
- S4：peter-drucker（管理成果與貢獻）。
- S5：philip-kotler（定位與行銷組合）、clayton-christensen（需求與採用條件）。
- S6：peter-drucker（目標、責任與回饋）。
以上皆為候選，遵循硬性排除、評分與每階段模型數量限制；draft 僅供探索。索引尚未同步時，以實際 metadata 核對版本及契約，記錄 index drift，不假稱整合完成。

## 企業背景依賴
商業分析在S1前解析 own_entity：welbloom（預設）讀 knowledge/corporate/welbloom/profile.md；welpet 讀 knowledge/corporate/welpet/profile.md；dual 僅明示時分別讀兩檔，分開能力、證據、成本及合規，最後評估協同；other 使用明示企業背景，不套用既有模組。客戶欄不得作為我方切換依據。後續追問沿用已確認身分。企業背景不占模型名額。將 own_entity、能力ID、證據、差距及驗證責任交接S2–S6。缺失模組或內部規格時降級，不以另一企業替代；不得做確定性承諾。

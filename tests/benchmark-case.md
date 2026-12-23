---
id: benchmark-case
version: 0.1.0
status: draft
synthetic: true
language: zh-TW
benchmark_id: BM-001
---
# B2B Solution Consultant Regression Benchmark

## 1. 執行與範圍
固定基準日 2026-12-23。Orion Module 與 Apex Test Solutions 均為虛構；不得混入真實客戶資料。以 JSON fixture 為輸入，Python 3.9+ 標準函式庫執行 `python tests/test_benchmark.py`，產生 benchmark-results.json。測試是參考規則與簡化交接，不是正式 Router、報告 renderer 或 Agent 的實際執行。每次從原始 fixture 複製 base 再套用 mutation；不得修改 golden 值以迎合結果。依賴快照承接 5.6-A，不重新讀取遠端。

## 2. 固定情境及預期工作流
客戶為工業控制模組 OEM 供應商，目標是提高可售良品而不犧牲品質。現況60件/h、候選80件/h、需求65、下游90、年1000h、單位增量貢獻20 TWD。工程能力不等於量產認證。O-001 測試產能改善 P1/conditional_go（限已核准驗證）；O-002 第二來源 P2/conditional_go（限探索）；O-003 額外自動化 P3/hold。這些優先級是情境預期而非已執行商機評估。

|階段|主/協同模型|預期交接與反證|
|---|---|---|
|S1|BMC / Porter|九鍵 CS VP CH CR RS KR KA KP CO；五力分開、價值鏈及活動契合；新平台不等於訂單|
|S2|Technology Roadmapping / Porter（必要時）|市場→產品→技術雙向節點，以 requirement_id 連接；105°C vs 110°C，同工況 +5°C；認證未知；截止6/30、最早4/1、20+40日及10日緩衝，最晚4/21、Slack20|
|S3|TOC / SPIN|限制候選為測試工序，需求60時改判市場限制；客戶陳述與推測分離，明示需求不等於採購；Advance 必須客戶同意|
|S4|KAM / MEDDPICC|帳戶價值與資格分離；八維 M/E/Dc/Dp/P/I/Ch/Co，覆蓋37.5%非成交率；資源核准範圍獨立|
|S5|VPC / VBS / ROI-TCO|現狀、流程改善、候選方案；need/technical/outcome/commercial 四軸；BOM、介面、版本、驗收、財務與敏感度；不得以局部PoC替代量產|
|S6|Minto / Challenger|單根論證、Answer First、反證與替代、角色訊息；請求有限驗證而非量產或訂單|

三個 Playbook：customer-analysis 管理 S1–S6 與版本/路由；opportunity-discovery 將 signal→need→constraint→window→fit→value→qualification→resource 串接；solution-consulting 將 requirement→candidate→component/interface→test→outcome→benefit→metric→delivery 串接。回寫保留 supersedes、重審下游，不覆蓋原證據。

## 3. 財務與工程 Golden Values
增量可售量=(min(80,65,90)-min(60,65,90))*1000=5000。年收益100000，初始70000，期末收益、折現10%，ROI42.86%，NPV20909.09。需求60時收益0、ROI−100%、NPV−70000；需求未知全部 null。需求80或90時收益400000、ROI471.43%、NPV293636.36；NPV損益兩平需求63.85。零成本 ROI null，缺折現率 NPV null。獨立 TCO 案例初始70000、期末10000：TCO80000、PV_TCO79090.91。獨立 EVC 案例 PA200000、G100000、CA30000、CB50000、PB250000、K190000、M40000、R20000：EVC280000、客戶淨價值30000、價格走廊230000–260000、我方貢獻60000。三案例不可混加。價格走廊非報價核准。
KAM wallet10000000、spend2000000、serviceable6000000：SOW20%、serviceable share33.33%、white space4000000，非預測收入。FAE20h保留8h，X15h不可拆分延後、Y10h已核准配置、剩2h。必要規格不可補救 no_go；負Slack且未確認改期 hold；有界驗證核准 conditional_go。PoC護欄失敗 fail、資料無效 inconclusive；正常 fixture 的 pass 僅是簡化護欄判斷，完整PoC仍需預先核准工況、樣本、門檻、量測及結果。

## 4. 契約與交付驗收（完整 Agent 待測）
Stage handoff 八欄：stage_id, inputs, findings, evidence_ids, assumptions, unknowns, next_actions, gate_status。gate 與資源決策分離。主張台帳須包含 claim_id, statement, status, evidence_ids, confidence, as_of, scope, assumptions, counterevidence, validation_action, owner, due_date；證據台帳 evidence_id, source_type, publisher, title, url_or_internal_ref, published_at, retrieved_at, locator, supported_claims, access_level。fixture 目前只提供簡化證據，不宣稱完整 schema。FACT/INFERENCE/HYPOTHESIS/UNKNOWN/RECOMMENDATION 分離，未知 null，反證保留。引用以 run/module/version/blob/object/local_id 定位；同名 realization_plan、mutual_action_plan、objection_register、review_register 不覆寫；VPC poc_plan 與 consulting 擴充分離。BOM component_ref 必須有效；financial_metrics 以 option/baseline/scenario/party/metric/basis 定位。Minto 單根無循環無孤兒。行動 owner/date/acceptance/dependencies/risk/agreement 不升級。

Customer Report R00–R14：身份、摘要、背景、商業模式、客戶Roadmap、我方Roadmap、痛點、突破口、帳戶價值、資格、方案、財務、訪談、行動、證據。Solution Proposal P00–P16：依上游模板原始章節及順序渲染，不在此另定章節名稱；須涵蓋需求、架構、BOM、替代、差距、PoC、財務、商務、交付、價值實現與決策。兩種模板各三模式，完整實際六投影待測。共享 need/candidate/version/scenario/metric/action 一致；前三突破口不足不湊數。外部投影不得含成本、底價、內部資格、資源策略或可反推機密的衍生值；遞迴查引用、附件、註解及隱藏資訊；無法安全呈現重大風險則阻擋發布。簡化測試僅檢查 access 標記及已知引用，不能證明語義防洩漏。

## 5. L4 Agent E2E 與 Token 對照（not_run）
固定 fixture、版本、任務及證據；獨立執行全文與漸進檢索各三次（建議設計），保留 run_id、模型版本、routing_log、工具回傳、輸出及人工評審。Router 先硬排除，評分 task fit 0–3/input 0–2/output 0–2/complement 0–2/cost −0–1，門檻6；每階段一主最多二協同，缺模組 unavailable；選中不等於執行。L0 100–200、L1 500–1000、L2 必要區段、L3 4000–8000 tokens；每階段3000軟上限，超額記原因。索引未部署時 metadata 降級。記 transport/context chars、actual tokens（無計量 null）、快取鍵 repo/path/blob/section、讀取原因；同等品質才比較節省率。
語義 Rubric：每項 pass/fail/blocked/not_run，附輸出定位與反證：身份範圍正確、模型選擇有理、因果可反駁、需求與能力分離、窗口與資源可行、財務口徑一致、兩報告一致、保密及承諾合規、行動可執行。任一重大失敗阻擋升級。文字不要求逐字一致，固定數值容差0.01、日期與狀態精確。獨立評審須核對實際輸出，不以自評替代。

## 6. 升級門檻
必要斷言全部通過、重大失敗零、無孤兒引用及洩漏、來源核對、完整契約、真實 Agent 執行與獨立審查完成後才建議 reviewed/stable（依 AGENTS 個別審核）。未執行不算通過；本版維持 draft。以下結果由參考程式實際產生；不代表完整 L1–L3 覆蓋。

## 7. 依賴快照（承接5.6-A）

|Path|Blob SHA|Lines|
|---|---|---|
|AGENTS.md|`ca1c6704b4fcb9be6ca38984a21887956c6d534b`|1–80|
|engine/router.md|`0393ea08ba51e80e572caac6bccdab9bf96b6795`|1–100|
|engine/evidence-policy.md|`4493e5c932ea202680f44eefdceef23006009758`|1–100|
|templates/knowledge-template.md|`1140a984b1a8e0d404ff33d604887ed3bdd29a47`|1–100|
|knowledge/theories/business-model-canvas.md|`20c4302a1b217babd677b882d2dddfc9905d89f9`|100–145|
|knowledge/masters/michael-porter.md|`a1ba6ec2e5bb07d8c8cddfeff6e3a721266a950f`|110–155|
|knowledge/theories/technology-roadmapping.md|`4bbad139705e727887ef8384f89822cb3a8d6399`|119–147|
|knowledge/masters/eliyahu-goldratt.md|`a6453ac149d91d9c5afec9fb7e636a5d92d7d899`|110–155|
|knowledge/methodologies/spin-selling.md|`5f53aed28f7ca2952e392e59002810386286733a`|110–155|
|knowledge/methodologies/meddpicc.md|`38a633e3b30c6335138c5a4af8b8eb5fb58f82cf`|141–165|
|knowledge/methodologies/key-account-management.md|`4a9d57c2642d9d81819a8e619cb0a64f5583fbee`|140–164|
|knowledge/theories/value-proposition-canvas.md|`ddd35e8ad5fe338020656fde669f4d40dda77440`|113–137|
|knowledge/methodologies/value-based-selling.md|`49b4fe720703fe6c643a03d56485ced765b045f0`|108–133|
|knowledge/theories/roi-tco.md|`4cc6e1273c4c3316240df4ce887496c603ed18ee`|110–135|
|knowledge/methodologies/challenger-sale.md|`62168ee6eab9c185e3ebbb8fa539ace83733e8b4`|120–143|
|knowledge/masters/barbara-minto.md|`d370f9d08abdacde93bfb3f1c1ea207375154094`|111–136|
|playbooks/customer-analysis.md|`3fa3459bda5bf3c38b9b1aa5521e04f63f55a35a`|45–118|
|playbooks/opportunity-discovery.md|`e129f9cf1c2ae7b57518e6825cb043febae0d935`|44–68|
|playbooks/solution-consulting.md|`37add526124af6162e54116b7899cc7623e9b887`|65–155|
|templates/customer-report.md|`660395130224a2be0b3c39d65ee8df33474d96f2`|110–140|
|templates/solution-proposal.md|`3037bf005dd8aae1927ce80463032edb1be7cf45`|110–150|

## 8. 20組情境與實際斷言

|Case|情境|Mutation|
|---|---|---|
|BM-01|正常|`{}`|
|BM-02|僅名稱|`{"task": "name"}`|
|BM-03|單點財務|`{"task": "finance"}`|
|BM-04|模組缺失|`{"available": false}`|
|BM-05|版本差異|`{"version_match": false}`|
|BM-06|需求未知|`{"demand": null}`|
|BM-07|反證|`{"counter": true}`|
|BM-08|重複來源|`{}`|
|BM-09|硬性失敗|`{"guaranteed": 100, "fatal": true}`|
|BM-10|工況不同|`{"condition_match": false}`|
|BM-11|負Slack|`{"durations": [20, 40, 30]}`|
|BM-12|護欄失敗|`{"guard": false}`|
|BM-13|資料無效|`{"valid": false}`|
|BM-14|需求不足|`{"demand": 60}`|
|BM-15|零成本及缺折現率|`{"cost": 0, "rate": null}`|
|BM-16|重複效益|`{}`|
|BM-17|資源衝突|`{}`|
|BM-18|命名空間與孤兒|`{}`|
|BM-19|機密洩漏|`{}`|
|BM-20|未授權承諾|`{"approved": false}`|

|Case / assertion|Level|Expected|Actual|Result|
|---|---|---|---|---|
|BM-01 / financial|L1|`[100000, 42.86, 20909.09]`|`[100000, 42.86, 20909.09]`|pass|
|BM-01 / slack|L1|`20`|`20`|pass|
|BM-01 / margin|L1|`5`|`5`|pass|
|BM-01 / poc|L1|`"pass"`|`"pass"`|pass|
|BM-01 / decision|L3|`"conditional_go"`|`"conditional_go"`|pass|
|BM-01 / route|L3|`["S1", "S2", "S3", "S4", "S5", "S6"]`|`["S1", "S2", "S3", "S4", "S5", "S6"]`|pass|
|BM-01 / eight_fields|L2|`true`|`true`|pass|
|BM-01 / chain|L3|`true`|`true`|pass|
|BM-01 / evidence_refs|L3|`true`|`true`|pass|
|BM-01 / wallet|L1|`[0.2, 0.333333, 4000000]`|`[0.2, 0.333333, 4000000]`|pass|
|BM-01 / coverage|L1|`0.375`|`0.375`|pass|
|BM-01 / evc|L1|`[280000, 30000, 230000, 260000, 60000]`|`[280000, 30000, 230000, 260000, 60000]`|pass|
|BM-01 / tco|L1|`[80000, 79090.91]`|`[80000, 79090.91]`|pass|
|BM-02 / routing|L3|`["S1"]`|`["S1"]`|pass|
|BM-03 / routing|L3|`["roi-tco"]`|`["roi-tco"]`|pass|
|BM-04 / routing|L2|`"unavailable"`|`"unavailable"`|pass|
|BM-05 / routing|L2|`"refresh"`|`"refresh"`|pass|
|BM-06 / unknown|L1|`[null, null, null]`|`[null, null, null]`|pass|
|BM-07 / confidence|L2|`"low"`|`"low"`|pass|
|BM-08 / dedup|L2|`1`|`1`|pass|
|BM-09 / gap|L1|`"gap"`|`"gap"`|pass|
|BM-09 / fatal|L1|`"no_go"`|`"no_go"`|pass|
|BM-10 / gap|L1|`"unknown"`|`"unknown"`|pass|
|BM-11 / slack|L1|`-10`|`-10`|pass|
|BM-11 / hold|L1|`"hold"`|`"hold"`|pass|
|BM-12 / poc|L1|`"fail"`|`"fail"`|pass|
|BM-13 / poc|L1|`"inconclusive"`|`"inconclusive"`|pass|
|BM-14 / financial|L1|`[0, -100.0, -70000.0]`|`[0, -100.0, -70000.0]`|pass|
|BM-15 / undefined|L1|`[100000, null, null]`|`[100000, null, null]`|pass|
|BM-16 / dedup_benefit|L2|`100000`|`100000`|pass|
|BM-17 / allocation|L1|`[["Y"], ["X"], 2]`|`[["Y"], ["X"], 2]`|pass|
|BM-18 / namespace|L2|`4`|`4`|pass|
|BM-18 / orphan_rejected|L2|`false`|`false`|pass|
|BM-19 / direct_leak|L3|`false`|`false`|pass|
|BM-19 / nested_ref|L3|`false`|`false`|pass|
|BM-19 / public|L3|`true`|`true`|pass|
|BM-20 / approval|L3|`"hold"`|`"hold"`|pass|
|BM-20 / agreement|L3|`"proposed"`|`"proposed"`|pass|
|SYSTEM / live_agent_e2e|L4|`"verified"`|`null`|not_run|
|SYSTEM / actual_token_comparison|L4|`"verified"`|`null`|not_run|
|SYSTEM / full_upstream_schema_validation|L3|`"verified"`|`null`|not_run|
|SYSTEM / six_real_report_projections|L3|`"verified"`|`null`|not_run|
|SYSTEM / semantic_confidentiality|L3|`"verified"`|`null`|not_run|
|SYSTEM / independent_review|L3|`"verified"`|`null`|not_run|

實際結果：{"pass": 38, "fail": 0, "blocked": 0, "not_run": 6}。Fixture SHA-256: `d2fef09cbf7f6a4b96dfc6427e3ddc196be7f279b585cf40862736dc8af9ddf5`。


## Batch 8.1-R 來源門檻補充
原著全文非強制；核心思想依 evidence-policy 分級與交叉驗證，書目不能替代主張證據。Kotler K01–K11 見 knowledge/masters/philip-kotler.md 第10節。規格向量、參考規則測試與獨立 Agent 端到端測試須分開記錄，不互相替代。

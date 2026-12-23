---
id: mastermind-launcher
version: 0.3.0
status: draft
language: zh-TW
---
# 大師智囊團｜商業分析工作台

## 啟動
使用者單獨輸入客戶名稱或網址時，先顯示工作台並帶入客戶，不立即研究。單獨輸入「啟動大師智囊團」或「開啟大師智囊團」時顯示通用工作台。知識庫建置、一般問答、後續追問不觸發新客戶表單。明確任務可直接執行。優先使用可互動表單；不支援時使用文字表單。不得聲稱 GitHub 文件可自行改變 ChatGPT 專案設定。

## 工作台
- 客戶名稱或網址（必填）
- 產業／事業部（選填）
- 我方預設逢興生物科技，載入 knowledge/corporate/welbloom/profile.md；特定商品、規格、Roadmap或其他我方企業（選填）
- 開發階段（預設新客戶開發）：需求探索、打樣、談判、既有客戶深耕、策略合作
- 模式：auto（預設）、full、focused；限制（選填）
- 分析任務（可複選）：客戶背景、競爭策略、客戶 Roadmap、商品匹配、核心痛點、商業突破口、客戶價值與商機評估、解決方案、完整 S1–S6
- 分析深度：快速、標準（預設）、深度
- 成果格式：自動（預設）、高階摘要、客戶分析報告、商機行動計畫、客戶正式提案、內部戰略報告
- 補充資訊（選填）
提供「預覽自動生成指令」及「生成指令並開始分析」。互動不可用時，接受文字填答並直接生成任務。

## 任務編譯
將填答映射至 customer、entity_scope、objective、own_product_specs、requested_stages、depth、audience、output_format、constraints、as_of。未提供資料標未知；不捏造。客戶正式提案使用外部受眾，其餘預設內部。依目標選擇 S1–S6 及必要前置階段，交由 router 決定模型。快速模式僅必要階段；標準模式完成指定任務；深度模式增加反證與來源交叉核對。預覽不執行；提交後直接分析，不要求再次確認一般研究任務。生成指令應包含填答、分析範圍、證據要求、輸出格式及調用紀錄要求。

## 執行
讀取 AGENTS.md、index/module-index.yaml、engine/router.md、engine/evidence-policy.md、相關 playbook、必要模組與模板。遵循漸進式檢索與證據規則。索引缺失或過期時以實際檔案核對，不宣稱未執行的調用。缺少商品資料仍可研究客戶，但商品匹配標待驗證。後續追問沿用本次已確認資料。不得將表單內容自動寫入 GitHub；生成指令提交至對話即可。

## ChatGPT 專案啟動設定
在專案指令加入：當我輸入客戶名稱、網址或「啟動／開啟大師智囊團」時，先透過 GitHub 讀取 brendanyu0130/Mastermind-Group main 的 engine/launcher.md，依其規範顯示工作台，提交後依 AGENTS.md 執行。無法讀取時明示限制。

提交時帶入 own_entity、customer、stage、mode、depth、objective、constraints；預設完整客戶分析與開發策略、standard、auto。明確要求直接執行則略過表單。full涵蓋S1–S6但不取消模型選擇門檻；focused僅必要階段。
## 公開使用端入口
本儲存庫網址或「連結智囊團」優先識別為初始化，依 team/runtime-policy.md 驗收，不當作客戶。公開使用端開發要求引導回建制專案，不執行寫入；其餘依客戶啟動規則。

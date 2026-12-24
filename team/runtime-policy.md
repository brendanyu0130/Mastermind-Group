---
id: mastermind-runtime-policy
version: 0.2.0
status: draft
---
# 公開使用端與建制端分離
## 角色
development：原建制專案，負責蒸餾、研究、修復、驗收、索引、部署、開發記憶。runtime：新公開使用專案，僅讀取正式知識並服務業務使用者。公開版意指供核准使用者使用，不代表授權公開儲存庫或客戶資料。此為行為規範，非權限強制機制。
## 首次連結
1. 使用各自帳號及核准的最小讀取權限，禁止共用 token。
2. 讀取 main 的 commit（工具允許時）與 AGENTS、bootstrap、本政策、Launcher、Router、Evidence Policy、Module Index、WelBloom 與 WelPet profile。
3. 核對檔案存在、企業主體、版本、索引指向、draft 限制；回報實際讀取成功/失敗及 commit；未取得 commit 標未知。
4. 提醒將 bootstrap.md 內容貼入專案指令；一次對話連結不等同跨對話持久設定。
5. 以新對話輸入「天仁茗茶」驗收預填工作台，再以公開案例提交，確認企業背景及調用紀錄；另測逢源切換、雙企業隔離及客戶名稱不誤切換。未執行不得報通過。
## 日常運行
每個新任務重查 main，單次分析優先固定 commit，避免混用版本；工具不支援時記錄實際檔案版本及可能漂移。讀取最少必要資料，不預載 DEVELOPMENT_PROGRESS、research 全庫或建置技能。明確來源查核可按需讀公開來源紀錄。不可用時用核准快照或一般分析，標明限制。
## 唯讀邊界
禁止 runtime 建立、修改、刪除檔案、commit、branch、PR、issue、權限及設定；使用者要求開發時引導回建制專案。真正唯讀須由 GitHub 帳號/連接權限實現，不能靠 Markdown 保證。不得把客戶資料、內部價格、個資、報告、對話回寫中央庫。對外輸出需授權與證據審查。
## 發布
建制端完成來源核對、相依索引、測試紀錄、遠端驗證後部署 main；draft 可探索，不得宣稱 L5 stable。高風險變更建議先在開發分支測試再合併；回滾由維護者執行，使用端不寫入。開發歷程保留在建制端及 DEVELOPMENT_PROGRESS.md。

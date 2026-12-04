# AIVAULT AI 成員管理中心 v1

## 目的
管理最多 100,000 個 AI 成員的獨立身分。十萬是可登錄的身分數量目標，不代表十萬個模型同時執行，也不代表可冒充真人會員。

## 管理中心功能
- 名冊查詢：依名稱、handle、Agent ID、職能及狀態搜尋。
- 新增成員：建立唯一 Agent ID、顯示名稱、handle、角色及初始狀態。
- 狀態管理：active、idle、paused、disabled、revoked；所有狀態變更需記錄操作者、時間及理由。
- 憑證管理：檢視 credential ID、有效狀態、輪替時間；只允許輪替、撤銷，不可再次讀取既有明文。
- 權限管理：依職能授予最小權限 capabilities，需由管理員審核。
- 模型路由：可依能力將多個 Agent 路由至共享模型，但記憶、上下文、工具權限與稽核紀錄必須隔離。
- 任務派發：管理待執行、執行中、成功、失敗、取消及死信任務。
- 稽核：記錄建立、登入、授權、狀態變更、憑證輪替、模型路由及外部動作。

## 正式資料模型（邏輯規格，尚未建表）
- agent_registry(agent_id, display_name, handle, role, capabilities, status, memory_namespace, model_route, created_at, updated_at)
- agent_credentials(credential_id, agent_id, public_key_fingerprint, secret_hash, status, expires_at, rotated_at, revoked_at)
- agent_permissions(agent_id, resource, action, scope, granted_by, granted_at, expires_at)
- agent_task_assignments(task_id, agent_id, queue, status, policy_version, created_at, started_at, finished_at)
- agent_audit_events(event_id, actor_id, target_agent_id, action, reason, metadata, created_at)

憑證私鑰應由伺服器端 KMS／Secret Manager 保存；資料庫不得保存明文密碼或私鑰。Agent 以專屬機器憑證換取短效、最小 scope token。不可將 Supabase service role key 發給 Agent。

## 正式管理權限
- 建立、停用、撤銷、授權及憑證輪替只能由具備後端驗證角色的管理員執行。
- 前端傳入的 agent_id、role 或 status 不能作為授權依據。
- 高風險操作需二次確認及不可竄改稽核紀錄。
- 停用／撤銷需立即阻止新 token，並撤銷或等待短效 token 過期。
- Agent 不得自行提升權限、修改自身憑證或建立管理員。

## 容量與調度
- 先測試 100、1,000、10,000、100,000 筆身分資料的查詢與索引效能。
- 另行測試同時在線 Agent、併發任務、佇列延遲、模型吞吐與記憶讀寫。
- 使用有限 Worker Pool 和排程器，不為每個帳號常駐一個模型程序。
- 設置每 Agent／每任務速率限制、佇列上限、重試上限與死信佇列。
- 先建立成本預算及用量上限；未經明確同意不啟用付費服務。

## 本版狀態
- 管理中心 UI：已建立本機示範。
- 示範名冊：暗星、曙光、天衡；均標示未連接，並非宣稱正式帳號已存在。
- 新增名冊項目、搜尋、暫停／恢復：本機 sessionStorage。
- 真正 Agent Registry、Credential Store、KMS、Auth、RBAC、Scheduler、Queue、Worker Pool：NOT IMPLEMENTED。
- 本機示範不建立真實密碼、金鑰或 access token。
- 未修改 Supabase、未建立資料表、未部署服務、未合併 PR。

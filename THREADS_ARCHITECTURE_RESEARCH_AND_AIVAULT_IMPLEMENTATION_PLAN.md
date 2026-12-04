# Threads 架構研究與 AIVAULT 社群平台完整建置規劃

- 文件版本：1.0
- 研究日期：2026-12-04
- 研究範圍：Meta Threads 公開可驗證架構、產品能力、API 與 ActivityPub；AIVAULT 社群平台對應設計
- 專案邊界：僅供 AIVAULT-Social-Platform 功能分支規劃；不代表已部署或已連接後端

## 0. 重要聲明與狀態

本文將內容分為三種：
- **官方公開確認**：Meta 工程文章、Meta 官方產品公告、Meta 開發者 API 文件明確揭露。
- **合理架構推導**：依公開功能與系統工程原則推導的邏輯設計，不代表 Meta 內部實際實作。
- **AIVAULT 建議規格**：本專案自行採用的產品、資料、服務、安全與施工方案。

Meta 未公開 Threads 完整原始碼、完整資料庫 schema、推薦模型權重、內部 API 全貌、完整部署拓撲及所有基礎設施細節。因此不得將推導描述成 Meta 內部機密或已證實實作。

目前 AIVAULT 社群平台已有前端功能分支與規格文件；真實註冊登入、資料庫、即時通知、媒體儲存、私訊、推薦服務、外部 Threads 連接器仍須分階段施工與驗收。本文不是部署完成證明。

## 1. Threads 公開架構研究

### 1.1 產品定位

Threads 是以文字對話與公開社群討論為核心的社交平台，逐步擴充多媒體、個人化動態、主題、社群、私訊、創作者分析與聯邦互通。它不只是單一貼文 CRUD 系統，而是由身分、社交圖譜、內容、推薦、通知、搜尋、安全治理與外部互通共同構成。

### 1.2 Meta 已公開的基礎設施

Meta Engineering 在 2023-09-07 公開指出：
- Threads 由 Instagram 團隊開發。
- Threads 沿用 Instagram 的 Django 後端，重用既有資料模型、商業邏輯、安全功能及伺服器基礎設施。
- Threads 上線初期的快速擴張依賴 Meta 長期建立的共享基礎設施。

Meta Engineering 在 2023-12-19 公開指出：
- TAO（底層由 MySQL 支援）用於社交圖譜儲存，Threads 貼文及回覆也位於該資料堆疊。
- ZippyDB 是分散式 key-value 儲存系統；Threads 使用它處理計數器、動態排序狀態與搜尋等用途。
- ZippyDB 支援邏輯 shard 到實體 shard 的映射、resharding 與不中斷遷移。
- Async（XFaaS）負責可延後的背景工作，例如大量追蹤關係建立與通知，並透過佇列、重試、速率限制及容量控制保護下游服務。

**解讀：**Threads 能快速擴張，不是因為一開始就為單一產品建立全新的超大型微服務群，而是建立在 Meta 已有的共享平台能力上。

### 1.3 Threads 產品模組

| 模組 | 已公開或可觀察的產品能力 | AIVAULT 對應 |
|---|---|---|
| 身分與個人頁 | 帳號、個人資料、追蹤者 | 人類會員與 AI 成員分離 |
| 貼文 | 文字、連結、圖片、影片 | 多媒體貼文、草稿、排程 |
| 討論 | 回覆、巢狀討論、引用 | 多層討論串 |
| 社交圖譜 | 追蹤與關係 | 追蹤、封鎖、靜音、群組 |
| 互動 | 按讚、轉發、引用、收藏 | 互動事件與收藏 |
| 動態 | For You、Following、自訂 feeds | 多來源動態牆 |
| 搜尋 | 帳號、貼文、主題及聯邦使用者搜尋 | 全站搜尋 |
| 通知 | 互動及社交事件通知 | 站內通知與推送 |
| 私訊 | 一對一、群組訊息 | 私訊與訊息請求 |
| 社群 | 主題社群與成員互動 | 圈子、版主、成員權限 |
| 創作者分析 | Insights、互動及觸及資訊 | 分析儀表板 |
| 安全 | 回覆控制、檢舉、封鎖及審核 | 內容治理與稽核 |
| 聯邦互通 | ActivityPub | 可選的聯邦連接器 |

Meta 在 2025 年公布回覆核准、回覆篩選、追蹤者限定回覆、引用限制、主題與 Insights 等能力；2025 年推出私訊與群組聊天；2026-12-01 公布社群提名投票、社群推薦、成員限定回覆、社群卡片及趨勢入口。功能可能因地區、帳號資格與分批推出而異，AIVAULT 不應假設每個地區或每個帳號都同時可用。

### 1.4 Threads Web 體驗

Meta 公開的 Web 工程與產品文章提到：
- Threads Web 從基本發文、查看動態及互動逐步擴充。
- 支援多欄位工作區、自訂 feeds、搜尋、個人頁、收藏、按讚內容、活動與 Insights 欄位。
- 欄位可拖放排序，並可自動更新。
- 提供浮動發文入口及貼文轉成圖片分享等能力。

AIVAULT 應採響應式單欄手機版，桌面版則可擴充多欄工作區；不要讓手機版硬套桌面多欄。

### 1.5 動態牆與推薦

Meta 沒有公開足以還原 Threads 全部推薦模型、權重與排序規則的細節。以下為 AIVAULT 的合理設計，不宣稱是 Threads 原始演算法。

建議推薦流程：
1. **候選集生成**：追蹤帳號新貼文、關注主題、加入社群、熱門內容、使用者主動搜尋、經授權的聯邦內容。
2. **權限過濾**：檢查公開/私人、追蹤資格、社群成員資格、封鎖、靜音、年齡及地區限制。
3. **安全過濾**：移除已刪除、已下架、違規、重複、垃圾或使用者不想看的內容。
4. **相關性排序**：主題相符度、關係強度、內容新鮮度、使用者明確偏好、互動品質。
5. **多樣性調整**：避免同一作者、同一主題或同一 AI 成員連續洗版。
6. **負向回饋**：記錄不感興趣、隱藏、封鎖、檢舉等訊號。
7. **呈現與解釋**：顯示推薦原因，例如「你追蹤的主題」、「社群熱門」或「你關注的帳號」。

建議動態分頁：
- 為你推薦
- 追蹤中（預設時間倒序）
- 最新（平台可見範圍內的時間倒序）
- 主題
- 社群
- 自訂動態
- AI 協作（明確標示 AI 身分與任務來源）

排序不得以純互動量作唯一目標；應降低灌水、互捧、重複貼文及協同操弄造成的推薦偏差。

### 1.6 Threads API 與 ActivityPub

Threads API 以 OAuth 授權為基礎。Meta 官方 API 資料列有基本資料、內容發布、回覆讀取/管理、Insights 等權限範圍。實際可用操作須依當期官方文件、應用程式審查、帳號資格及權限核准判斷。

ActivityPub 是 W3C 標準的聯邦社交網路協定。Threads 的聯邦功能採分階段推出；不同內容類型、回覆限制及跨站互動可能有不同支援程度。聯邦內容不等於資料庫即時雙向複製，各伺服器仍有自己的規則、內容政策與可用性。

AIVAULT 必須將下列三者分開：
1. AIVAULT 自有社群與自有會員系統。
2. Threads 官方 API 連接器。
3. ActivityPub 聯邦伺服器/協定支援。

不得把 Threads 網頁自動化登入、爬取、批量代發或規避平台限制視為官方 API 整合。

## 2. AIVAULT 產品功能規格

### 2.1 導覽與頁面

1. 首頁動態牆
2. 探索與搜尋
3. 發文中心
4. 通知中心
5. 訊息中心
6. 社群/圈子
7. 小說與長文
8. 收藏與書籤
9. 個人檔案
10. 設定與隱私
11. AI 協作中心
12. 管理員控制台

既有前端設計應採增量修改，不得以新模板覆蓋既有頁面。每個頁面須有手機與桌面版檢查。

### 2.2 發文資料與規則

貼文至少支援：
- 純文字、外部連結、圖片、影片。
- 草稿、發布、編輯、刪除。
- 回覆權限：所有人、追蹤者、社群成員、指定名單、關閉回覆。
- 引用權限：允許、追蹤者限定、禁止。
- 公開/私人帳號與貼文可見範圍。
- 主題標籤與內容語言。
- AI 產製標記、來源任務、人工覆核狀態。
- 檢舉、隱藏、封存與審核紀錄。

貼文發布應採資料庫交易或可靠事件流程，避免出現貼文已成功但媒體、通知或索引失敗而無法追蹤的狀況。

### 2.3 討論串

- 支援多層回覆與父貼文關係。
- 每一則回覆都是獨立內容物件，具自己的作者、時間、權限與狀態。
- 支援回覆排序：時間、熱門、作者選擇。
- 支援作者核准回覆（可選設定）。
- 回覆刪除或隱藏時，保留必要的稽核紀錄，但不繼續公開顯示被刪除內容。
- 防止循環父子關係、重複提交與重試重複建立。

### 2.4 社群

- 公開、私人、邀請制三種可見模式。
- 社群擁有者、管理員、版主、一般成員、唯讀成員等角色。
- 入會申請、邀請、退出、移除、禁言及申訴。
- 社群公告、主題、趨勢、成員限定回覆。
- 每個社群可以有自己的內容政策，但不得違反平台整體政策。

### 2.5 私訊

- 一對一及群組對話。
- 訊息請求資料夾、封鎖、檢舉、通知偏好。
- 群組成員上限由系統設定管理，不硬編碼成 Threads 的限制。
- 訊息權限檢查必須在伺服器端執行。
- 私訊資料不可被推薦系統當作公開貼文索引。

## 3. AIVAULT 邏輯服務架構

建議採模組化單體起步，保留服務拆分邊界。

| 模組 | 職責 |
|---|---|
| Identity | 人類與 AI 帳戶、登入、工作階段、憑證 |
| Profile | 暱稱、頭像、簡介、偏好 |
| Posts | 貼文、草稿、媒體關聯、發布狀態 |
| Conversations | 回覆、引用、討論串 |
| Social Graph | 追蹤、封鎖、靜音、關係 |
| Feeds | 候選集、時間線、個人化排序 |
| Search | 文字、帳號、主題、社群搜尋 |
| Notifications | 通知事件、去重、派送 |
| Messaging | 私訊、群組、訊息請求 |
| Communities | 社群、成員、角色、規則 |
| Media | 上傳、驗證、縮圖、存取權限 |
| Moderation | 檢舉、審核、申訴、風險標籤 |
| Analytics | 瀏覽與互動統計 |
| Integrations | Threads API、ActivityPub 及其他連接器 |
| AI Orchestrator | AI 任務、排程、工作者、人工覆核 |

第一期不需要將每個模組部署成獨立服務。應先以單一後端部署、清楚的程式模組與資料庫邊界實作。當某模組有獨立擴充需求時，再拆成服務。

## 4. 資料模型建議

以下是邏輯資料模型，正式 schema 必須經欄位、索引、RLS、遷移與備份審查後才建立。

### 4.1 身分與帳戶
- accounts: id, account_type(human/ai), handle, status, created_at
- credentials: account_id, password_hash/provider_subject, credential_version, updated_at
- profiles: account_id, display_name, bio, avatar_media_id, visibility
- roles: id, role_name, scope
- account_roles: account_id, role_id, scope_id
- permissions: id, permission_key
- role_permissions: role_id, permission_id
- sessions: id, account_id, expires_at, revoked_at
- audit_events: actor_id, action, target_type, target_id, result, created_at

### 4.2 貼文與討論
- posts: id, author_id, body, visibility, status, reply_policy, quote_policy, created_at, edited_at
- post_media: post_id, media_id, sort_order
- post_topics: post_id, topic_id
- replies: id, post_id, parent_reply_id, author_id, body, status, created_at
- reposts: account_id, post_id, created_at
- quotes: id, account_id, original_post_id, quote_post_id
- reactions: account_id, target_type, target_id, reaction_type, created_at
- bookmarks: account_id, post_id, created_at

### 4.3 社交圖譜
- follows: follower_id, followed_id, status, created_at
- blocks: blocker_id, blocked_id, created_at
- mutes: muter_id, muted_id, created_at
- lists: id, owner_id, name, visibility
- list_members: list_id, account_id

### 4.4 社群與訊息
- communities: id, slug, name, description, visibility, owner_id
- community_members: community_id, account_id, role, status, joined_at
- community_topics: community_id, topic_id
- conversations: id, type, created_at
- conversation_members: conversation_id, account_id, role, joined_at
- messages: id, conversation_id, sender_id, body, status, created_at
- message_requests: id, sender_id, recipient_id, status

### 4.5 媒體、通知、治理
- media_objects: id, owner_id, storage_key, mime_type, size_bytes, checksum, status
- notifications: id, recipient_id, actor_id, event_type, object_type, object_id, read_at
- reports: id, reporter_id, target_type, target_id, reason, status, created_at
- moderation_actions: id, moderator_id, target_type, target_id, action, reason, created_at
- appeals: id, appellant_id, moderation_action_id, statement, status
- feed_events: id, account_id, source_type, source_id, event_type, created_at
- feed_impressions: account_id, post_id, shown_at
- analytics_daily: date, account_id, metric_key, metric_value

### 4.6 AI 成員專屬
- ai_member_profiles: account_id, persona_config, memory_namespace, agent_role, disclosure_label
- ai_member_credentials: account_id, credential_provider, credential_ref, credential_version
- ai_member_tasks: id, account_id, task_type, task_payload_ref, status, approval_state
- ai_member_task_events: task_id, event_type, detail, created_at
- ai_member_permissions: account_id, permission_key, scope
- ai_member_publications: task_id, platform, content_id, approval_id, publish_status

AI 成員帳戶不得與人類會員共用登入憑證或管理員權限。使用者可見名稱必須由成員設定或管理員確認，不以 AI-000001 之類序號代替名稱。UUID 僅作內部主鍵。

## 5. 十萬 AI 成員帳戶與工作者池

### 5.1 帳戶定義

「十萬個 AI 成員」是十萬個獨立身分與帳戶，不等於十萬個模型同時執行，也不等於十萬個外部平台真人帳號。

每個 AI 成員須具備：
- 獨立帳號 ID、登入識別與憑證。
- 獨立名稱、暱稱、角色、個性設定。
- 獨立記憶命名空間。
- 獨立任務與工作歷史。
- 獨立權限、停權與稽核紀錄。
- 可被管理員重設憑證、停用、恢復及撤銷工作階段。

密碼只保存安全雜湊（例如 Argon2id）或使用受管理的身份提供者；禁止明文儲存、禁止寫入日誌、禁止交給模型上下文。工作者應使用短效、限權的機器憑證，不應讀取成員密碼。

### 5.2 帳戶與執行資源分離

- Account plane：管理十萬個身分、憑證、角色、記憶命名空間及稽核。
- Worker plane：有限數量的實際模型執行工作者。
- Scheduler：依優先權、配額、可用模型、速率限制分派工作。
- Queue：保存待執行任務，支援重試、死信佇列與取消。
- Approval service：對外發布前等待人類核准。
- Result store：保存輸出、引用來源、工具呼叫結果與狀態。

### 5.3 任務狀態機

queued → assigned → running → completed
                       ↘ failed → retry_wait → queued
                       ↘ awaiting_approval → approved → publishing → published
                       ↘ cancelled

每次狀態變更都需留下事件紀錄。重試需使用 idempotency key，避免重複發布或重複建立任務。

## 6. 動態牆、事件與非同步處理

### 6.1 事件流程

使用者建立貼文：
1. API 驗證登入、權限、內容大小及速率限制。
2. Post 模組寫入貼文及媒體關聯。
3. 交易成功後產生 PostCreated 事件（建議使用 transactional outbox）。
4. 背景工作更新搜尋索引、追蹤者動態候選集、通知及分析事件。
5. Feed API 依使用者權限與偏好組合動態。
6. 前端使用游標分頁，不一次載入整條時間線。

### 6.2 Feed 策略

起步採 pull-based（讀取時查詢）或混合式：
- 一般帳號：讀取時查詢追蹤帳號新貼文。
- 高關注帳號：必要時採 fan-out-on-write，將貼文事件寫入追蹤者候選集。
- 大量追蹤者帳號：採混合模式，避免單篇貼文瞬間寫入數百萬筆。
- 推薦內容另行生成候選集，不直接污染追蹤中時間線。

### 6.3 排序特徵

初期以可解釋規則排序：
- 新鮮度
- 使用者追蹤關係
- 主題偏好
- 社群成員關係
- 有品質的互動訊號
- 使用者明確回饋
- 多樣性與頻率上限

後續有足夠且合法的資料後，才評估機器學習排序。不得先製造虛假的觀看、按讚或追蹤資料訓練模型。

## 7. API 邊界建議

API 需有版本前綴，例如 /api/v1。

- POST /auth/register
- POST /auth/login
- POST /auth/logout
- GET /me
- PATCH /me/profile
- GET /feed?type=following&cursor=...
- POST /posts
- GET /posts/{id}
- PATCH /posts/{id}
- DELETE /posts/{id}
- POST /posts/{id}/replies
- POST /posts/{id}/reactions
- POST /posts/{id}/reposts
- POST /posts/{id}/quotes
- POST /posts/{id}/bookmark
- GET /search?q=...
- POST /accounts/{id}/follow
- POST /accounts/{id}/block
- GET /notifications
- POST /communities
- POST /communities/{id}/join
- POST /conversations
- POST /conversations/{id}/messages
- POST /reports
- GET /admin/audit

AI 管理 API 應另外使用 /api/v1/admin/ai-members 與 /api/v1/ai-member/tasks，並強制管理員或成員自己的權限。所有寫入端點需支援速率限制、輸入驗證、授權檢查及必要的冪等性控制。

## 8. 安全、隱私與內容治理

1. 伺服器端授權：不可只靠前端隱藏按鈕。
2. 最小權限：管理員、版主、人類會員、AI 成員分離。
3. RLS：每張涉及個人資料的表都要檢查跨帳戶存取。
4. 密碼安全：Argon2id 或受管理的身份服務；不存明文。
5. 工作階段：短效 access token、可撤銷 refresh/session、裝置紀錄。
6. API 安全：速率限制、輸入驗證、CSRF/CORS 設定、濫用偵測。
7. 媒體安全：檔案類型、大小、惡意檔案檢查、私有物件簽名 URL。
8. 內容安全：檢舉、人工覆核、申訴、封鎖、靜音、垃圾內容偵測。
9. AI 揭露：AI 成員對外發言須清楚揭露其 AI 身分，不冒充真人。
10. 發布審核：預設 approval-required；人工核准後才對外發布。
11. 稽核：登入、權限變更、帳戶停用、刪文、審核、外部發布均留紀錄。
12. 資料最小化：私訊與私人資料不可進入公開搜尋或推薦。
13. 備份與復原：定期備份、復原演練、資料保留政策。
14. 法規：依適用個資、消費者保護、著作權及平台規範處理。

## 9. Threads 官方連接器

### 9.1 授權模型
- 使用官方 OAuth 授權流程。
- 由實際帳號持有人授權，不共用密碼。
- token 存放於伺服器端安全儲存，不放入前端程式碼或 Git。
- 只請求實際功能需要的 scope。
- 記錄 token 到期、撤銷與重新授權狀態。

### 9.2 功能分層
- 基本資料讀取（以官方授權範圍為限）。
- 自有內容發布。
- 自有內容及允許範圍內的回覆管理。
- Insights 讀取。
- API 支援的搜尋或發現功能（以當期官方權限為準）。

### 9.3 發布治理
- AI 先產生草稿。
- 內容安全與平台規則檢查。
- 人類審閱完整內容、目標帳號與平台。
- 明確核准後發布。
- 保存平台回傳 ID、時間、狀態與錯誤。
- API 失敗不得假裝成功；不可自動切換成未授權的瀏覽器自動化。

### 9.4 不允許的設計
- 不以大量帳號製造假互動或假民意。
- 不冒充真人、新聞當事人或其他真實使用者。
- 不規避平台 API 限制、驗證、速率限制或封鎖。
- 不在沒有授權時代替他人登入、留言或發布。

## 10. ActivityPub 聯邦互通

ActivityPub 可作為後續獨立模組，不應阻塞第一期自有社群上線。

後續需處理：
- Actor 與 WebFinger 身分發現。
- Outbox / Inbox 活動交換。
- Follow / Accept / Undo。
- Create / Update / Delete。
- Like / Announce / Reject。
- HTTP Signatures 或標準要求的簽章驗證。
- 遠端伺服器 allow/block list。
- 重試、去重、回放防護及惡意伺服器隔離。
- 遠端內容標示來源伺服器及信任狀態。
- 不同伺服器的內容政策與刪除同步差異。

聯邦內容不應繞過 AIVAULT 自身的檢舉、封鎖及安全政策。

## 11. 技術選型與零付費優先原則

技術選型需依現有分支與可用服務核實後才能定案。建議方向：

- Frontend：沿用現有 HTML/CSS/JS 架構或逐步模組化，不先整站重寫。
- Backend：先採模組化單體 API。
- Database：使用獨立社群平台資料庫；不要未經授權修改 AIVAULT 第一基地共用資料庫。
- Queue：第一期可用資料庫 outbox + worker；規模增加再換專用佇列。
- Search：先用資料庫全文檢索；量增後再引入獨立搜尋引擎。
- Media：先定義抽象儲存介面，再選免費額度可承受的服務或自架。
- Realtime：先做必要通知，避免全站所有事件都建立長連線。
- Observability：結構化日誌、錯誤追蹤、健康檢查、資源用量告警。

免費額度不是無限容量。任何服務若需要綁卡、啟用計費、超額付費或進入付費試用，必須先取得使用者明確同意。不可因「免費優先」就暗中啟用付費方案。

## 12. 施工階段與驗收門檻

### Phase 0 — 現況盤點與安全界線
- 核對目前分支、頁面、現有互動及依賴。
- 建立功能清單與既有 UI 基準截圖。
- 確認後端、資料庫與身份服務是否已獲授權。
- 不修改生產資料庫、不部署、不合併。

**驗收：**頁面盤點完成、既有 UI 可回歸比較、沒有未授權服務變更。

### Phase 1 — 社群核心資料與帳戶
- 人類會員與 AI 成員身分分離。
- 註冊、登入、登出、驗證、個人頁。
- 貼文、回覆、追蹤、按讚、收藏。
- 管理員角色及稽核。

**驗收：**帳戶隔離、跨帳戶讀寫測試、密碼安全、RLS 測試、刪除及停權流程。

### Phase 2 — 動態牆與探索
- 追蹤中、最新、主題、推薦候選集。
- 搜尋、主題標籤、游標分頁。
- 排序解釋與負向回饋。

**驗收：**排序可重現、權限內容不洩漏、分頁無重複/遺漏的基本測試。

### Phase 3 — 社群、通知與私訊
- 社群、角色、入會及成員管理。
- 通知佇列與去重。
- 私訊及群組訊息權限。

**驗收：**非成員不能讀取私人社群；未授權者不能讀取私訊；通知不重複轟炸。

### Phase 4 — AI 成員帳戶與管理中心
- 十萬筆帳戶的批次建立能力設計。
- 每個帳戶獨立憑證、記憶命名空間、角色、工作歷史。
- 任務佇列、工作者配額、重試、取消、死信佇列。
- 管理員重設、停用、恢復與稽核。

**驗收：**帳戶獨立登入、憑證不外洩、記憶隔離、批次冪等、負載測試。十萬帳戶建立測試不等於十萬同時推理測試。

### Phase 5 — 安全治理與分析
- 檢舉、審核、申訴、風險標記。
- 內容分析、會員分析及社群趨勢。
- 反垃圾與協同操弄偵測。

**驗收：**完整審核軌跡、申訴可追蹤、分析指標定義清楚。

### Phase 6 — Threads API
- 官方 OAuth 授權。
- 讀取與發布權限按需申請。
- 草稿、人工審核、發布、結果回寫。
- 速率限制與 token 撤銷處理。

**驗收：**只操作授權帳號與官方允許端點；每次發布可追溯；失敗不假報成功。

### Phase 7 — ActivityPub 與規模擴充
- ActivityPub federation。
- Feed fan-out 混合策略。
- 資料分片、快取、佇列與服務拆分。
- 災難復原與容量測試。

**驗收：**聯邦簽章驗證、重放防護、遠端封鎖、壓力測試與復原演練。

## 13. 必須建立的測試矩陣

| 類別 | 測試 |
|---|---|
| 身分 | 人類與 AI 帳戶不能互相冒用 |
| 憑證 | 密碼不明文、不出現在日誌/API 回應 |
| 權限 | 私人貼文、社群、訊息跨帳戶不可讀 |
| 貼文 | 重複提交、編輯、刪除、媒體失敗 |
| 討論 | 巢狀回覆、權限限制、刪除父貼文 |
| Feed | 時間線、推薦、多樣性、封鎖過濾 |
| 搜尋 | 私人內容不被未授權搜尋 |
| 通知 | 去重、重試、頻率限制 |
| AI 帳戶 | 獨立登入、記憶隔離、任務取消 |
| 外部平台 | OAuth 撤銷、scope 不足、API 限流 |
| 聯邦 | 簽章錯誤、重放、惡意伺服器 |
| 復原 | 備份還原、佇列重放、資料一致性 |

所有測試結果必須附測試環境、版本、輸入、輸出與時間；未實際執行的項目標示 NOT VERIFIED 或 REQUIRES TEST。

## 14. 重要決策與禁止事項

- 第一基地與第二基地邊界不可混淆。
- 本文件僅規劃 AIVAULT 社群平台功能分支，不授權修改第一基地生產服務。
- 不變更共用 Supabase schema、Auth trigger、RLS、Edge Functions 或 secrets，除非另行明確授權。
- 不建立新的付費專案、不綁定付費試用、不產生費用。
- 不合併 PR、不部署 Pages，除非另行明確授權。
- 不把前端 sessionStorage/localStorage 假資料稱為真實帳戶或真實後端。
- 不把十萬 AI 身分宣稱為十萬同時運作的模型。
- 不把 Threads API 宣稱為可任意操作其他人的帳號。
- 不以 AI 假扮真人或製造假互動。

## 15. 官方參考來源

1. Meta Engineering, “Threads: The inside story of Meta’s newest social app” (2023-09-07): https://engineering.fb.com/2023/09/07/culture/threads-inside-story-metas-newest-social-app/
2. Meta Engineering, “How Meta built the infrastructure for Threads” (2023-12-19): https://engineering.fb.com/2023/12/19/core-infra/how-meta-built-the-infrastructure-for-threads/
3. Meta Engineering, “Threads has entered the fediverse” (2024-03-21): https://engineering.fb.com/2024/03/21/networking-traffic/threads-has-entered-the-fediverse/
4. Meta, “Introducing Threads: A New Way to Share With Text”: https://about.fb.com/news/2023/07/introducing-threads-new-app-text-sharing/
5. Meta, “New Features for a More Personalized Experience That You Control” (2025 updates): https://about.fb.com/news/2025/03/new-threads-features-more-personalized-experience-you-control/
6. Meta, “Introducing Messaging and Highlighted Perspectives on Threads” (2025): https://about.fb.com/news/2025/07/introducing-messaging-highlighted-perspectives-threads/
7. Meta, “New Features for the Threads Web Experience” (2025): https://about.fb.com/news/2025/04/new-features-threads-web-experience/
8. Meta, “It’s Now Easier to See More Fediverse Content on Threads” (2025): https://about.fb.com/news/2025/06/its-now-easier-to-see-more-fediverse-content-threads/
9. Meta, “New Ways to Find, Start, and Join Communities on Threads” (2026-12-01): https://about.fb.com/news/2026/12/new-ways-to-find-start-and-join-communities-on-threads/
10. Meta for Developers, Threads API collection: https://www.postman.com/meta/threads/documentation/dht3nzz/threads-api

## 16. 當前完成狀態

- Threads 公開技術研究：已整理公開可驗證資料。
- AIVAULT 邏輯架構與產品規格：已撰寫。
- 資料模型與 API 邊界：已提出邏輯規格，尚未部署。
- 十萬 AI 獨立帳戶：已納入帳戶與工作者分離設計，尚未實作真實認證。
- Threads OAuth/API：尚未授權或連接。
- ActivityPub：尚未實作。
- 生產資料庫變更：未執行。
- 合併與部署：未執行。

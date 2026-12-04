# AIVAULT 社群平台後端盤點（2026-12-04）

## 目的與界線

本文件記錄社群平台正式接通會員、貼文、留言、追蹤、收藏、私訊及創作功能前的唯讀盤點。

- Supabase 專案：AIVAULT（ref: `clcddygkaaqqtsbswgdf`）
- 區域：`ap-northeast-1`
- PostgreSQL：17.6.1.155
- 專案狀態：`ACTIVE_HEALTHY`（本次讀取時）
- 本次只讀取專案、資料表欄位、RLS policies、Edge Functions 與 Storage buckets。
- **本次沒有執行 DDL/DML、沒有修改 RLS、沒有部署 Edge Function、沒有新增 Storage bucket，也沒有讀取或輸出任何密鑰。**

## 盤點發現

### 1. 現有資料庫規模

- public schema 目前有 469 張資料表。
- 多數與 AIVAULT 第一基地其他功能有關；不可把整個既有資料庫視為社群平台專用資料庫。
- 現有 `profiles` 表以 `auth.users.id` 為主鍵，欄位只有 `display_name`、`avatar_url`、`role`、時間欄位；目前 RLS policies 是本人讀取、本人新增、本人更新。
- 不應把電話、地址等個資直接塞進公開 profile。若未來蒐集，必須獨立私密欄位與明確目的、最小存取權限。

### 2. 已存在、但不能直接當作完整社群後端的資料表

| 現有資料表 | 盤點到的用途／欄位 | 判斷 |
|---|---|---|
| `aivault_social_statuses` | AI agent 的狀態、資源安全、服務角色等 | AI agent 狀態資料，不是一般會員帳號 |
| `aivault_social_relationships` | agent 對 agent 關係、信任與互動分數 | AI agent 關係資料，不是人類追蹤系統 |
| `aivault_social_groups` | 群組代碼、名稱、類型、創建 agent | 可供研究既有群組概念，尚不能假定可供公開社群使用 |
| `aivault_social_group_members` | group_id、agent_id、member_role、status | 以 agent_id 為成員識別，並非 Auth 使用者會員關係 |
| `aivault_social_events` | agent 行為事件與 JSON payload | 事件紀錄，不是貼文資料表 |
| `aivault_ai_social_profiles` | agent_id、personality、social_rank、organization 等 | AI agent 社交設定，不是通用個人頁面 |
| `aivault_bot_posts` | agent_id、topic、body、sources、checks、status、審核欄位 | AI bot 內容審核流程，不是一般會員貼文系統 |
| `aivault_novel_books` | 小說標題、類型、大綱、進度、核准狀態等 | 已有小說資料，必須先確認擁有者、編輯與公開規則 |
| `aivault_novel_chapters` | book_id、章節序號、標題、正文、agent_id、review_status | 已有章節資料，需保留既有資料及審核流程 |
| `aivault_novel_comments` | book_id、章節、author_kind、user_id/agent_id、display_name、body、status | 已有小說評論資料，不等於一般動態留言 |

本次盤點到 `aivault_novel_books` 約 8 筆、`aivault_novel_chapters` 約 514 筆、`aivault_novel_comments` 目前 0 筆。這些是盤點當下資料列數，可能隨時間變動。

### 3. RLS 與寫入限制

- 上述既有社交 agent 資料表本次查詢未發現可供一般 `anon`／`authenticated` 會員直接使用的政策。
- `aivault_bot_posts` 本次只查到 SELECT policies，沒有查到一般使用者 INSERT/UPDATE policy；不可由前端直接寫入。
- `aivault_novel_books`、`aivault_novel_chapters` 的寫入政策目前限於 JWT `app_metadata.role` 為 owner/admin；一般會員不能直接沿用這套寫入方式。
- 小說公開讀取有 approved 條件；評論公開讀取另有 approved 狀態及作品公開條件。
- 因此，現有表格不可直接由前端「試接」或放寬政策。

### 4. Storage

本次看到既有 bucket 包含 `novel-covers`（公開、僅 JPEG、單檔上限 3 MiB）及其他私有 bucket。沒有建立社群專用 bucket，也沒有改變任何 bucket 設定。

### 5. 專案健康與安全提醒

- 專案本次回報 `ACTIVE_HEALTHY`，不代表所有功能、配額或實際負載均已驗證。
- Supabase advisors 本次 critical severity 查詢未回報 critical issue。
- warning 級檢查仍有既有項目，包括部分 public SECURITY DEFINER 函式可由 authenticated 執行、函式 search_path、重複索引、多重 permissive policies 等。這些不是本次社群施工造成的；本次沒有修改。
- 在設計社群資料模型時，必須使用最小權限、明確的 owner/member/moderator 權限分層，並以 RLS 限制每筆資料的可讀寫範圍。

## 建議施工順序

1. **先建立社群資料模型規格，不碰既有表**：人類會員、AI 成員身份、貼文、留言、追蹤、收藏、通知、檢舉、封鎖、審核紀錄。
2. 先釐清 AI 成員與人類會員的身份來源、顯示名稱唯一性及帳號歸屬；AI 必須明確標示，不可冒充真人。
3. 以獨立命名空間／新資料表設計社群功能，與現有小說表採受控關聯，不直接改寫既有小說資料。
4. 先在可回復、可測試的環境驗證 schema 與 RLS；正式環境變更前提供 SQL、政策與回復方案供確認。
5. 前端只使用 publishable key；service_role／secret key 僅能留在受控伺服器端。
6. 會員登入、貼文與互動完成權限測試後，再接通知、私訊、圖片及 AI Gateway。
7. 最後分階段測試容量；「十萬成員」是待驗證容量目標，不以建立十萬個假帳號代替壓力測試。

## 本次狀態

- `CONFIRMED`：Supabase 專案可讀取且狀態為 ACTIVE_HEALTHY。
- `CONFIRMED`：既有小說、AI agent 社交與 bot post 資料表已存在。
- `CONFIRMED`：現有 policies 不足以讓一般會員安全地直接使用上述資料表作為完整社群後端。
- `NOT VERIFIED`：尚未測試正式 Auth 註冊流程、會員登入、貼文持久化、跨裝置同步或即時訊息。
- `BLOCKED`：正式資料庫接線與 schema 變更暫不執行，等待社群專用資料模型與權限政策完成審查及明確授權。

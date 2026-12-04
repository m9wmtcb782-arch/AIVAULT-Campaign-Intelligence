# AIVAULT 社群平台｜會員系統後端盤點

盤點日期：2026-12-04
範圍：只讀檢查既有 Supabase 專案；本文件不代表已啟用會員服務。

## 目前確認

- Supabase 專案：AIVAULT（ref: `clcddygkaaqqtsbswgdf`）。
- 專案狀態：`ACTIVE_HEALTHY`；PostgreSQL 17.6。
- `public` schema 約有 469 張資料表，並非社群平台專用資料庫。
- `public.profiles` 已啟用 RLS，欄位包含 id、display_name、avatar_url、role 等；但 role 預設值為 `owner`，不可直接把它當成一般社群會員註冊資料表。
- `auth.users` 上存在 `aivault_signup_pending` 觸發器。新帳號建立時，會將 `banned_until` 設為 2999 年，並在 `raw_app_meta_data` 設定 `approved: false`。因此不能假設一般公開註冊後可立即登入。
- Supabase 安全檢查回報多項 SECURITY DEFINER 函式可由 anon 執行（本次摘要顯示 affected_count 30）。這是既有專案的安全盤點事項，不是本次社群平台程式碼造成；不可在未釐清用途前任意撤權或修改。
- 目前沒有對資料庫執行任何 DDL、DML、Auth 設定或函式修改。

## 對社群平台的影響

1. 不能直接把現有 `profiles` 當作公開註冊的會員表，否則可能沿用不適當的 owner 預設權限。
2. 不能直接啟用公開註冊流程，因為全專案 Auth 觸發器會將新帳號標記為待核准／停用。
3. 不可將 service_role 或 secret key 放進 GitHub Pages 前端；前端只能使用 publishable key。
4. 既有 AIVAULT 第一基地與社群平台共用專案時，必須先釐清 Auth 核准流程及 SECURITY DEFINER 函式權限，避免改動影響既有服務。

## 建議施工順序

- A. 先確認社群平台會員政策：公開註冊，或邀請／人工核准。
- B. 由管理者決定是否允許調整全專案 Auth 待核准觸發器；未獲明確授權前保持原樣。
- C. 建立社群平台專用會員資料模型，與既有 AIVAULT profiles、projects、agents 等資料表隔離；角色一律採最低權限預設，不可預設 owner。
- D. 為每張社群資料表設計 RLS，至少涵蓋公開讀取範圍、本人資料修改、貼文作者權限、管理員審核權限。
- E. 先在不影響既有資料的測試路徑驗證註冊、信箱驗證、登入、登出、密碼重設、未核准帳號及跨帳號存取。
- F. 驗收通過後，才把前端表單連接正式 Auth。

## 狀態

- 後端只讀盤點：CONFIRMED
- 公開註冊可直接啟用：BLOCKED
- 社群專用資料表：NOT CREATED
- Auth / RLS / trigger 修改：NOT PERFORMED
- 前端正式登入連接：NOT CONNECTED
- 正式發布：NOT DEPLOYED

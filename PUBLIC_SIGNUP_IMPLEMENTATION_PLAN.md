# AIVAULT 社群平台｜公開註冊施工規格

決策日期：2026-12-04  
適用分支：`feat/aivault-social-platform-shell`  
會員政策：**公開註冊；電子郵件驗證完成後即可登入。**  
安全邊界：不得破壞 AIVAULT 第一基地既有服務；不得改動第二基地。

## 1. 已確認的既有環境風險

- 社群平台目前使用的 Supabase 專案 ref 為 `clcddygkaaqqtsbswgdf`，與 AIVAULT 第一基地共用。
- 既有 `auth.users` 觸發器 `aivault_signup_pending` 會在建立使用者時設定長期 `banned_until`，並將 `raw_app_meta_data.approved` 設為 `false`。這與「驗證信箱後即可登入」的政策衝突。
- 既有 `public.profiles.role` 預設為 `owner`，不可用來建立一般社群會員。
- 既有專案有多個可由 anon 執行的 SECURITY DEFINER 函式警示；尚未完成逐一用途及可利用性分析。
- 目前沒有執行任何 Auth、資料庫、RLS、觸發器或金鑰設定變更。

## 2. 強制隔離原則

**首選：社群平台使用獨立 Supabase 專案。**

獨立專案的 Auth、資料表、RLS、Storage、Realtime 與 Edge Functions 均與第一基地分離。這是目前最能避免社群公開註冊改變第一基地登入政策的方案。

成本限制：
- 不建立新專案、不升級方案、不啟用付費服務，除非管理者另行明確核准。
- 先評估獨立 Free 專案能否滿足驗證信件、容量、暫停政策及使用量需求。
- 若免費方案不能滿足需求，先停在待核准狀態，不得自動改用第一基地共用 Auth，也不得產生費用。

**不採用：直接刪除或放寬第一基地的 `aivault_signup_pending` 觸發器。**  
也不以使用者可自行填寫的 `user_metadata`、前端參數、redirect URL 或 query string 作為授權依據。

若管理者日後明確要求共用專案，必須先另提變更方案，包含可驗證的伺服器端應用識別、向後相容測試、回復計畫及第一基地回歸測試；未核准前不得實施。

## 3. 公開註冊流程

1. 訪客填寫電子郵件、密碼、公開顯示名稱及同意條款。
2. 前端透過社群專用 Supabase publishable key 呼叫 Auth 註冊。
3. Supabase 寄送確認信；未驗證信箱不得取得可使用社群功能的有效登入狀態。
4. 使用者點擊確認信，導回社群平台允許清單中的 HTTPS URL。
5. 驗證成功後登入；若回呼未建立 session，顯示明確提示並要求重新登入。
6. 登入後才可建立貼文、留言、追蹤及收藏。
7. 提供登出、忘記密碼、重寄驗證信、變更電子郵件及刪除帳號的流程。

註冊成功訊息必須區分「已建立帳號、等待信箱驗證」與「已驗證並登入」，不可只憑前端回應宣稱完成驗證。

## 4. 社群資料模型（獨立專案內）

- `community_profiles`：user_id、display_name、handle、avatar_path、bio、created_at、updated_at。
- `community_posts`：id、author_id、body、visibility、created_at、updated_at、deleted_at。
- `community_replies`：id、post_id、author_id、body、created_at、deleted_at。
- `community_follows`：follower_id、followee_id、created_at。
- `community_likes`：user_id、post_id、created_at。
- `community_bookmarks`：user_id、post_id、created_at。
- `community_notifications`：recipient_id、actor_id、event_type、target_id、read_at、created_at。
- `community_reports`：reporter_id、target_type、target_id、reason、status、created_at。
- 私訊、小說與媒體檔案分階段建置，不與公開貼文混用權限。

所有會員角色預設為 `member`；管理員權限不得由註冊表單或 user-editable metadata 指派。AI 成員採獨立、可辨識的 AI 身分，不得冒充真人或建立假帳號。

## 5. RLS 與資料安全基準

- 每張暴露於 Data API 的資料表均啟用 RLS，並只授予必要的表級權限。
- 公開貼文只允許讀取 visibility 為 public 且未刪除的資料。
- 貼文與留言新增時，author_id 必須等於 `auth.uid()`；更新及刪除必須同時限制原作者，並在 WITH CHECK 防止轉移所有權。
- 個人資料公開欄位與私密欄位分離；電子郵件不放入公開 profile。
- 追蹤、按讚、收藏只能由本人建立、讀取或刪除。
- 私訊只允許對話參與者讀取；通知只允許收件人讀取及標記已讀。
- 檢舉內容僅限檢舉者及授權管理流程存取。
- 不建立無必要的 SECURITY DEFINER 函式；若確有需要，放在非公開 schema、限制 EXECUTE 權限並檢查函式內授權。
- 前端只使用社群專案 publishable key；secret/service_role key 只能存在受保護的伺服器端環境，絕不進入 GitHub Pages、HTML、JavaScript 或公開 repository。

## 6. Email 與反濫用

- 開啟 Email confirmation；確認連結只允許導回社群平台正式 HTTPS 網址。
- 設定合理 OTP/確認連結期限、寄信頻率限制及登入失敗防護。
- 正式公開前需配置可靠 SMTP。若 Supabase 預設寄信服務的速率或投遞能力不足，停止公開擴大註冊；不得未經同意接入付費郵件服務。
- 加入註冊、登入、重寄驗證信及密碼重設的節流與錯誤訊息，不向未登入訪客暴露會員電子郵件是否存在。
- 提供服務條款、隱私告知、內容檢舉及封鎖流程。

## 6A. 免費郵件服務的實際限制（重要）

依 Supabase 目前官方文件（2026-12-04 查核）：

- Supabase 內建 SMTP 僅供測試用途，預設只寄送到該 Supabase 組織已授權的團隊信箱。
- 內建郵件服務目前限制為整個專案每小時 2 封，且沒有正式服務等級保證。
- 因此，即使使用 Free 專案，也不能把內建 SMTP 當成面向所有公眾的正式註冊郵件服務。
- 真正公開註冊需要外部 SMTP 或其他受支援的寄信服務；必須先核對免費額度、寄信網域驗證、每日／每月上限、退信政策及服務條款。
- 若找不到符合零成本要求且足以寄送驗證信的服務，公開註冊可以先完成程式與測試環境，但不得宣稱正式對外開放。

官方參考：
- Supabase Custom SMTP：https://supabase.com/docs/guides/auth/auth-smtp
- Supabase Auth rate limits：https://supabase.com/docs/guides/auth/rate-limits
- Supabase password-based Auth：https://supabase.com/docs/guides/auth/passwords

## 7. 施工階段與驗收門檻

### Phase 0 — 已完成的安全盤點
- [x] 確認既有 Auth 觸發器與 profiles 權限風險。
- [x] 確認本次未變更第一基地 Supabase。

### Phase 1 — 隔離環境核准（尚未執行）
- [ ] 確認是否允許建立獨立 Supabase 專案。
- [ ] 確認可接受的免費方案限制與寄信能力。
- [ ] 選定經核實可用的 SMTP 寄信服務；不得依賴 Supabase 內建 SMTP 面向公眾寄信。
- [ ] 確認社群正式 Site URL 與 redirect allowlist。

### Phase 2 — 獨立 Auth 與社群資料庫（尚未執行）
- [ ] 建立獨立專案（需明確核准，且先確認不產生費用）。
- [ ] 建立 migration、社群專用資料表及 RLS。
- [ ] 設定 email confirmation、redirect URL、SMTP 與節流。
- [ ] 完成 Security Advisor 檢查。

### Phase 3 — 前端接線（尚未執行）
- [ ] 建立登入、公開註冊、驗證等待頁、驗證回呼、忘記密碼及登出。
- [ ] 加入環境設定檢查；缺少社群專案設定時維持訪客預覽，不得假裝登入成功。
- [ ] 以 publishable key 接線，不將任何 secret 寫入前端。

### Phase 4 — 驗收（尚未執行）
- [ ] 新信箱註冊、重複信箱、錯誤密碼、未驗證登入。
- [ ] 驗證信連結、過期連結、重寄驗證信、密碼重設。
- [ ] 登入、重新整理、session refresh、登出。
- [ ] 使用者 A 無法讀取或修改使用者 B 的私密資料。
- [ ] 一般會員不能建立管理員權限。
- [ ] 第一基地登入、註冊、既有代理人及既有資料功能回歸測試。
- [ ] iOS Safari、Android、桌面瀏覽器測試。

### Phase 5 — 上線（尚未核准）
- [ ] PR review、合併及部署須另行明確授權。
- [ ] 上線後監控註冊成功率、郵件退信、Auth 錯誤、RLS 拒絕及異常流量。

## 8. 本次變更紀錄

本文件只記錄已核准的產品政策與隔離施工規格。**本次不建立 Supabase 專案、不執行 SQL、不改 Auth、不修改 RLS、不建立資料表、不設定金鑰、不部署網站，也不合併 PR。**

## 9. 狀態

- 公開註冊政策：CONFIRMED
- 第一基地 Auth 觸發器現況：CONFIRMED
- 共用 Auth 直接開放公開註冊：BLOCKED（可能影響第一基地）
- 獨立 Supabase 隔離方案：RECOMMENDED
- 獨立專案建立：REQUIRES APPROVAL
- 社群 Auth 接線：NOT STARTED
- 公開註冊郵件投遞：BLOCKED（Supabase 內建 SMTP 不適用於公眾註冊；需另行選定 SMTP）
- 社群資料表與 RLS：NOT CREATED
- 正式註冊驗收：NOT TESTED
- 合併／部署：NOT DEPLOYED


## 6B. SMTP 免費方案候選（2026-12-04 查核）

以下僅為供管理者選擇的候選方案，**尚未建立帳號、驗證網域或實際寄信測試**：

| 服務 | 官方列出的免費額度 | 本案評估 |
|---|---:|---|
| Brevo | 每日 300 封；Free 方案包含 transactional email，無月費、無期限 | 優先候選。免費信件帶 Brevo 品牌標示；仍須確認帳號寄信核准、SMTP 憑證及網域驗證。 |
| Resend | 每月 3,000 封、每日 100 封；Free 可驗證最多 3 個網域 | 第二候選。開發者整合簡潔，但每日上限低於 Brevo；仍須完成寄件網域 DNS 驗證。 |
| MailerSend | 每月 500 封、每日 100 封（核准後） | 備選。免費方案需核准，額度較低；不作首選。 |

官方資料：
- Brevo 免費方案限制：https://help.brevo.com/hc/en-us/articles/208580669-FAQs-What-are-the-limits-of-the-Free-plan
- Brevo 方案內容：https://help.brevo.com/hc/en-us/articles/208589409-About-Brevo-s-pricing-plans
- Resend 價格及額度：https://resend.com/pricing
- Resend 免費網域額度：https://resend.com/changelog/three-domains-on-the-free-tier
- MailerSend 免費方案限制：https://www.mailersend.com/help/plans-features-and-limits
- Supabase SMTP 設定與支援服務：https://supabase.com/docs/guides/auth/auth-smtp

**建議順序：先評估 Brevo，再評估 Resend。** 目前尚不能標記 SMTP 已可用；必須在管理者自行建立並核准服務帳號、完成網域 DNS 驗證後，取得 SMTP 連線資訊，才可進入獨立 Supabase 設定。任何要求綁卡、付費升級或超額計費的步驟都必須停止並先取得明確同意。

### SMTP 候選查核狀態
- Brevo 免費額度及 transactional email：CONFIRMED（依官方方案文件）；帳號核准與實際投遞：NOT VERIFIED。
- Resend 免費額度及網域數：CONFIRMED（依官方價格／公告）；實際 SMTP 投遞：NOT VERIFIED。
- MailerSend 免費額度：CONFIRMED（依官方限制文件）；帳號核准與實際投遞：NOT VERIFIED。
- 本案尚未選定供應商：REQUIRES APPROVAL。


## 6C. Brevo 接入條件與零成本阻擋點（2026-12-04 官方文件查核）

Brevo 官方已提供 Supabase SMTP 整合指引，技術上可接入 Supabase Auth。必要步驟如下：

1. 必須有可管理 DNS 的自有寄件網域，或自有網域的子網域。
2. 在 Brevo 加入寄件網域，依該帳號產生的 DNS 指示設定 SPF／DKIM；並檢查 DMARC，不可未經確認覆蓋既有 DMARC 設定。
3. 建立寄件者地址，且必須與已驗證網域相符。
4. 在 Brevo 建立 SMTP key（不是 API key）；憑證只交由 Supabase 的安全設定欄位保存。
5. 在社群專用 Supabase 專案設定 custom SMTP：host 為 `smtp-relay.brevo.com`，使用 Brevo 帳號顯示的 SMTP login、SMTP key，以及官方支援的連接埠／加密方式。
6. 設定完成後，先用自有測試信箱執行註冊、驗證信、密碼重設測試；檢查 Brevo transactional email logs、收件匣／垃圾郵件匣、連結回呼及 Supabase Auth 狀態。
7. 新專案初期 Supabase custom SMTP 仍有每小時 30 封的預設速率限制；Brevo Free 每日最多 300 封，達到每日上限後僅有有限的 transactional retry queue，超過範圍不保證投遞。必須兩邊都設定合理節流。

**關鍵成本風險：** Brevo 免費 SMTP 不等於整個郵件系統零成本。Brevo 要求使用者擁有並能管理寄件網域。若目前沒有可用的自有網域，購買網域可能產生費用；不得因為想啟用驗證信而擅自購買網域。GitHub Pages 的 `github.io` 網址不等同使用者擁有的寄件網域，不能直接當成已驗證的 Brevo 寄件網域。

官方依據：
- Brevo × Supabase SMTP 整合：https://developers.brevo.com/docs/supabase-smtp-integration
- Brevo SMTP 設定及 SMTP key：https://help.brevo.com/hc/en-us/articles/7924908994450-Send-transactional-emails-using-Brevo-SMTP
- Brevo 網域驗證及 DNS 要求：https://help.brevo.com/hc/en-us/articles/35337929909778-Set-up-your-domain-in-Brevo
- Brevo Free 每日 300 封及超額處理：https://help.brevo.com/hc/en-us/articles/8292912279954-Add-or-remove-emails-from-your-plan
- Supabase custom SMTP 與每小時 30 封初始限制：https://supabase.com/docs/guides/auth/auth-smtp

### 更新後狀態
- Brevo 與 Supabase 技術相容性：CONFIRMED（官方整合文件）。
- Brevo Free 每日 300 封限制：CONFIRMED（官方說明）。
- 寄件網域驗證為必要條件：CONFIRMED。
- 使用者是否已有可管理 DNS 的自有網域：NOT VERIFIED。
- 網域是否可零成本取得：NOT VERIFIED；不得假設可免費取得。
- SMTP 帳號、網域驗證、實際投遞：NOT STARTED。
- 零成本正式公開註冊：BLOCKED，直到確認已有可用寄件網域及免費寄信條件。


## 6D. 無自有網域時的替代架構：Firebase Authentication（2026-12-04 官方文件查核）

管理者確認目前沒有可管理 DNS 的自有網域，因此 Brevo／Resend 等自訂 SMTP 路線暫停，不得要求先購買網域。

目前找到可行的替代候選：**Firebase Authentication + Google 預設驗證郵件寄送**。

官方文件確認：
- Firebase Authentication 可使用 Google 預設寄件及預設 action handler；預設連結網域可為 `<PROJECT_ID>.firebaseapp.com`，不要求先設定自有寄件網域。
- Firebase Spark（No-cost）方案不需要先提供付款資訊即可使用多數 Firebase 服務；Authentication（大多數登入方式）列為 no-cost。
- Firebase Auth Spark 方案目前地址驗證信額度為每日 1,000 封；密碼重設信每日 150 封。此為官方文件所列上限，不代表保證送達或無反濫用限制。
- 驗證完成後可使用 Firebase SDK 檢查 `emailVerified`，並以 Firebase Auth 使用者身分作為會員識別。
- 若要導回 GitHub Pages，需在 Firebase Auth Authorized domains 加入社群網站網域，並設定安全的 continue URL；不得信任任意使用者提供的 redirect URL。

官方依據：
- Firebase Auth limits：https://firebase.google.com/docs/auth/limits
- Firebase Spark plan：https://firebase.google.com/docs/projects/billing/firebase-pricing-plans
- Firebase email action links / 預設 Firebase Hosting domain：https://firebase.google.com/docs/auth/web/passing-state-in-email-actions
- Firebase email verification handler：https://firebase.google.com/docs/auth/custom-email-handler

### 架構影響與注意事項
1. 若採 Firebase Auth，不能直接把 Firebase UID 當成 Supabase Auth UID；兩者不是同一個身分系統。
2. 若仍使用 Supabase 作為社群資料庫，必須另外設計並驗證 Firebase JWT 到 Supabase RLS 的安全整合，確認當前 Supabase 方案支援條件及設定方式。不得把 Firebase ID token 直接當成 Supabase session，也不得以 anon key 代替會員授權。
3. 若要完全避免跨供應商身分整合，需評估 Firebase Auth + Firestore 的完整替代架構，並重新設計及測試貼文、留言、追蹤、通知、私訊等資料存取規則。Firestore 免費額度及讀寫限制必須另行核對，不能假設足以支援十萬會員或高流量。
4. 此替代方案仍需建立獨立 Firebase 專案；本次未建立專案、未設定 Auth、未啟用 Firestore、未修改 GitHub Pages。
5. Firebase Auth 免費方案與郵件額度可作為零自有網域的候選，但正式上線前仍須實際測試寄送、垃圾郵件攔截、驗證回呼、帳號濫用防護及服務條款。

### 無自有網域時的決策
- Brevo 自訂 SMTP 路線：BLOCKED（目前沒有可管理 DNS 的寄件網域）。
- Firebase Authentication 預設驗證信：候選可行，官方免費額度已查核；實際投遞 NOT TESTED。
- 直接共用第一基地 Supabase Auth：BLOCKED（現有 signup trigger 與第一基地政策衝突）。
- 建立獨立 Firebase 專案：REQUIRES APPROVAL；不得因「繼續」而視為已授權建立。
- Firebase Auth + Supabase DB：REQUIRES ARCHITECTURE REVIEW。
- Firebase Auth + Firestore：REQUIRES ARCHITECTURE REVIEW。


## 6E. Firebase Auth + Firestore 免費規模與架構驗收（2026-12-04）

### 官方免費額度（Spark）

| 服務項目 | 免費額度／限制 | 對社群平台的影響 |
|---|---:|---|
| Firebase Auth 已註冊帳號 | 官方列為 unlimited | 帳號總數本身不是主要限制；不代表可無限制寄信或登入流量。 |
| 電子郵件驗證信 | 1,000 封／日 | 初期公開註冊可測試；大量註冊或濫用會觸及上限。 |
| 密碼重設信 | 150 封／日 | 必須限制重寄頻率，避免被濫用。 |
| 新帳號建立 | 每 IP 每小時 100 個 | 可能影響大型活動、校園或共用網路註冊；Google 可能啟動額外濫用保護。 |
| Firestore 儲存 | 1 GiB | 只適合精簡文字及索引；圖片／影片不應塞進文件。 |
| Firestore 文件讀取 | 50,000 次／日 | 動態首頁、探索頁及通知若反覆讀取，會很快耗盡。 |
| Firestore 文件寫入 | 20,000 次／日 | 貼文、留言、按讚、追蹤及通知均會消耗寫入。 |
| Firestore 文件刪除 | 20,000 次／日 | 刪除及清理作業也會計入。 |
| Firestore 對外傳輸 | 10 GiB／月 | 圖片與大量即時更新會迅速消耗流量。 |

來源：
- Firebase Auth limits：https://firebase.google.com/docs/auth/limits
- Firestore pricing：https://firebase.google.com/docs/firestore/pricing
- Firebase pricing plans / Spark 超額行為：https://firebase.google.com/docs/projects/billing/firebase-pricing-plans

### 十萬會員的真實判斷

- **十萬註冊帳號：** Firebase Auth 的帳號總數上限不是阻礙。
- **十萬人同時活躍：** 不能由 Spark 免費額度支援；必須按讀寫、儲存、郵件及流量模型重新估算。
- **每日 50,000 次文件讀取：** 平均若 1,000 名活躍會員每天各讀 50 份文件，免費讀取額度就已用完；這只是簡化示例，不是實際預測。
- **每日 20,000 次文件寫入：** 貼文互動若拆成多份文件（貼文、計數、通知、活動紀錄），每個操作可能觸發多次寫入，不能把 20,000 次等同 20,000 則貼文。
- **免費額度超過後：** Spark 方案對相關產品會停止服務直到額度週期重置；不會自動以超額計量方式繼續服務。不得把 Spark 當成可無限擴張的免費主機。
- **不可宣稱十萬人免費同時使用。** 可以先做可擴展的資料模型，但要有明確流量上限、用量監控與超額停用策略。

### 建議資料模型及讀寫控制

1. users/{uid}：只存公開 profile；電子郵件與敏感資料留在 Auth，不公開。
2. posts/{postId}：貼文主文件，欄位包含 authorId、body、visibility、createdAt、updatedAt、deletedAt。
3. posts/{postId}/replies/{replyId}：留言子集合，分頁讀取。
4. posts/{postId}/likes/{uid}：以 UID 作文件 ID，避免重複按讚。
5. users/{uid}/bookmarks/{postId}：個人收藏。
6. users/{uid}/following/{targetUid}：追蹤關係。
7. users/{uid}/notifications/{notificationId}：個人通知，分頁讀取。
8. 私訊另設 conversations 與 messages 子集合，只有參與者可讀寫。
9. 圖片影片只存外部物件儲存服務；未核實免費額度前先不開放上傳。不要把 Base64 圖片寫入 Firestore。
10. 首頁使用 cursor pagination、有限 page size、按需載入；禁止無限制全站即時 listener、禁止 offset 深分頁。
11. 不以每次按讚都更新同一篇貼文的熱門計數器作唯一設計，避免熱點文件；計數可採延遲彙總或分片策略，並先評估讀寫成本。
12. Firestore Security Rules 必須限制 UID 所有權、欄位白名單、型別、字數、狀態轉移與私訊參與者；規則需用 Emulator Suite 做正反向測試。前端隱藏按鈕不是安全措施。

### 免費方案架構限制

- 先採 Firebase Auth + Firestore Spark 作為獨立候選，不接第一基地 Supabase。
- Spark 超額會使服務停止；若要求「不能意外收費」，不得連結 Google Cloud Billing account，也不得升級 Blaze。
- 不依賴 Cloud Functions／排程任務等需要 Blaze 的後端能力；若安全需求需要伺服器端管理操作，必須重新評估方案，不能把管理密鑰放在瀏覽器。
- AI 代理人不能在前端保存管理憑證或直接冒用會員 UID；AI 發文需有可辨識 AI 身分及受控服務端流程。若免費方案無法安全支援該流程，先關閉 AI 自動發文，不可假裝安全。
- Firestore Spark 免費額度只適合原型／小規模早期社群，不足以承諾十萬活躍會員。

### 驗收結果

- Firebase Auth + Firestore 可作為不需要自有寄件網域的獨立技術候選：CONFIRMED（官方文件支持預設驗證流程及免費額度；實際投遞仍待測試）。
- 100,000 註冊帳號總數可作為 Auth 帳號規模目標：POTENTIALLY SUPPORTED（帳號數 unlimited；需遵守郵件、IP 建立速率及濫用限制）。
- 100,000 活躍／同時在線會員免費承載：NOT SUPPORTED BY FREE QUOTAS。
- Spark 小規模早期 MVP：POTENTIALLY SUITABLE，需節流與用量監控。
- Firestore 安全規則與資料模型：DESIGN REQUIRED，尚未實作／測試。
- Firebase 專案建立、Auth 設定、Firestore 建立：NOT STARTED；仍需明確核准。


## 6F. 重要需求更正：十萬名成員是 AIVAULT AI，不是十萬名真人

管理者於 2026-12-04 明確更正：所稱「十萬會員」是 **AIVAULT 的十萬個 AI 成員**。前述以十萬真人註冊會員／十萬個 Firebase Auth 帳號作為主要規模假設，並不符合這項需求，必須修正。

### 身分分層

1. **真人會員／管理者**：若社群平台仍開放真人公開註冊，才使用 Firebase Authentication（或經核准的其他 Auth）。每位真人使用自己的驗證身分。
2. **AIVAULT AI 成員**：十萬個 AI 是平台內部管理的 agent identities，不是十萬個電子郵件註冊帳號；不逐一建立 Firebase Auth 帳號、不逐一寄驗證信。
3. **AI 執行工作者（workers）**：實際執行推理、搜尋、撰寫、審核或排程工作的運算程序。十萬個 AI 身分不等於十萬個模型實例，也不代表十萬個工作者同時執行。
4. **外部平台帳號**：只有在平台規則允許、帳號建立方式合規且明確揭露 AI 身分時才納入整合；不得以十萬個虛構真人身分、假互動或協同灌水方式規避平台治理。

### 十萬 AI 成員登錄資料模型（邏輯設計，尚未建立）

每位 AI 成員有自己的穩定識別碼與可辨識名稱，不能以 AI-000001 等流水號取代成員名稱。建議欄位：

- agent_id：內部不可變 UUID／主鍵。
- display_name：AI 成員自己的名稱或暱稱。
- role：法律研究、時事評論、財政分析、教育、科技等職能。
- persona_profile：公開可見的個性與表達設定。
- capabilities：允許執行的任務種類。
- model_route：指定可用模型／推理路由，不為每位成員永久獨佔一個模型。
- status：active、idle、paused、disabled 等生命週期狀態。
- task_quota／rate_limit：每位成員及每個目標平台的任務速率上限。
- disclosure：對外互動時的 AI 身分揭露方式。
- external_account_ref：如有合規授權的外部平台帳號，只存安全參照，不在一般資料表保存密碼或 token。
- created_at、updated_at、policy_version。

名稱、角色、個性、任務及對外帳號必須分離管理；成員可共用模型服務，但每個成員的記憶、任務紀錄、權限及對話上下文必須隔離。

### 執行架構：十萬身分池，不是十萬常駐模型

- Agent Registry：保存十萬個 AI 成員身分、角色、權限與狀態。
- Task Queue：將工作分配給符合能力及權限的 AI 成員。
- Scheduler：控制優先序、併發數、重試、冷卻時間與每日配額。
- Worker Pool：依實際算力啟動有限數量的工作者；工作完成後釋放資源。
- Model Gateway：集中管理可用模型、配額、故障切換及成本上限；預設不呼叫付費模型。
- Memory Store：每個 agent 獨立 namespace，避免不同 AI 成員互相污染記憶。
- Audit Log：記錄任務來源、執行成員、模型路由、輸入輸出摘要、審核人及外部操作結果。

### 對 Firebase / Firestore 評估的修正

- Firebase Auth 不應承載十萬個 AI 成員身分；Auth 只處理真人會員、管理者及必要的操作人員。
- Firestore 若採用，只是 AI Registry／任務狀態等資料儲存候選，不是「一個 AI 一個 Auth 帳號」。
- 十萬筆 AI 成員資料本身不代表十萬人同時讀寫；真正成本取決於任務量、狀態更新、記憶寫入、日誌、模型推理與外部 API 使用。
- Firestore Spark 免費額度仍是 50,000 reads／日、20,000 writes／日、1 GiB 儲存及 10 GiB／月傳輸；若十萬 AI 高頻更新狀態或任務，免費額度可能不足。超過 Spark 額度時相關服務會停止，不會自動付費。官方資料：https://firebase.google.com/docs/firestore/pricing 及 https://firebase.google.com/docs/projects/billing/firebase-pricing-plans
- 不應因為十萬 AI 成員就直接決定 Firebase；需先以任務佇列、資料關聯、批次更新、索引、稽核紀錄與既有 AIVAULT 基礎設施的隔離要求做技術選型。
- 不得直接改用第一基地既有 Supabase 作為新社群平台 AI Registry；必須先獨立隔離並經管理者核准。

### 新驗收目標

- 十萬個 AI 成員有獨立名稱、角色、權限與記憶命名空間：REQUIREMENTS CONFIRMED；尚未實作。
- 十萬個 AI 身分不需要十萬個電子郵件註冊帳號：ARCHITECTURE CONFIRMED。
- 十萬個 AI 同時執行推理：NOT REQUIRED／NOT ASSUMED。
- 真人公開註冊：仍為獨立需求，與 AI 成員池分開。
- Agent Registry、Task Queue、Scheduler、Worker Pool、Model Gateway：DESIGN REQUIRED。
- AI 成員外部平台互動：須逐平台遵守服務條款、速率限制及 AI 身分揭露；不得假冒真人或製造虛假互動。
- 第一基地與第二基地：不得因本次修正而變更。

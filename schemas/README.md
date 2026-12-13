# LYRASOFT Packages Db Schemas

- [lyrasoft/action-log](./DbSchema-lyrasoft-action-log.yml) - 記錄並檢視系統操作，支援 Middleware 自動記錄與手動記錄。
- [lyrasoft/attachment](./DbSchema-lyrasoft-attachment.yml) - 提供附件管理與前端上傳元件。
- [lyrasoft/banner](./DbSchema-lyrasoft-banner.yml) - 管理橫幅及其類型／分類，並提供前端 Widget 與輪播展示。
- [lyrasoft/contact](./DbSchema-lyrasoft-contact.yml) - 管理多類型聯絡表單與提交內容，並提供速率限制以降低垃圾提交。
- [lyrasoft/event-booking](./DbSchema-lyrasoft-event-booking.yml) - 管理活動、場地、活動梯次、報名方案與訂單，支援簽到及付款流程。
- [lyrasoft/faq](./DbSchema-lyrasoft-faq.yml) - 管理常見問題及其分類。
- [lyrasoft/favorite](./DbSchema-lyrasoft-favorite.yml) - 提供收藏功能，包含 AJAX 收藏操作及收藏資料查詢服務。
- [lyrasoft/feedback](./DbSchema-lyrasoft-feedback.yml) - 提供留言／評論、回覆與評分功能，包含 AJAX 操作。
- [lyrasoft/firewall](./DbSchema-lyrasoft-firewall.yml) - 管理 IP 規則與網址重新導向，並可透過 Middleware 套用轉址。
- [lyrasoft/formkit](./DbSchema-lyrasoft-formkit.yml) - 建立及管理可設定的表單，支援獨立頁面、短碼、欄位元件與郵件設定。
- [lyrasoft/investor](./DbSchema-lyrasoft-investor.yml) - 管理投資人專區內容，包含財務報告、股東資訊及歷年股利資料。
- [lyrasoft/luna](./DbSchema-lyrasoft-luna.yml) - Windwalker CMF 套件，提供文章、頁面、使用者、分類、標籤及權限等基礎功能。
- [lyrasoft/melo](./DbSchema-lyrasoft-melo.yml) - 管理線上學習內容與學習進度，包含課程、單元、測驗、作答及訂單。
- [lyrasoft/member](./DbSchema-lyrasoft-member.yml) - 管理成員資料及成員分類。
- [lyrasoft/portfolio](./DbSchema-lyrasoft-portfolio.yml) - 管理作品集內容及作品分類。
- [lyrasoft/sequence](./DbSchema-lyrasoft-sequence.yml) - 為資料紀錄產生唯一流水號。
- [lyrasoft/shopgo](./DbSchema-lyrasoft-shopgo.yml) - 電子商務套件，涵蓋商品、購物車、折扣、訂單、付款、配送及購物金。
- [lyrasoft/throttle](./DbSchema-lyrasoft-throttle.yml) - 提供並行鎖定與速率限制功能。
- [lyrasoft/token-coin](./DbSchema-lyrasoft-token-coin.yml) - 記錄 Token／點數的取得、使用與餘額異動。

## 各套件資料表總覽

- `lyrasoft/action-log`
  - `action_logs`: 操作紀錄，保存使用者、請求網址、IP、裝置及操作階段等資訊。

- `lyrasoft/attachment`
  - `attachments`: 附件檔案資料，保存檔案路徑、類型、大小、媒體類型及所屬目標。

- `lyrasoft/banner`
  - `banners`: 橫幅內容，保存圖片／影片、連結、標題、顯示類型及分類等設定。

- `lyrasoft/contact`
  - `contacts`: 聯絡表單提交資料，保存聯絡人資訊、內容、類型及處理狀態。

- `lyrasoft/event-booking`
  - `event_attends`: 活動參與者及報名資料，關聯訂單、活動梯次與報名方案。
  - `event_member_maps`: 活動與主講者／成員的關聯。
  - `event_orders`: 活動報名訂單、付款與發票資料。
  - `event_plans`: 活動報名方案及價格、名額、販售期間等設定。
  - `event_stages`: 活動梯次資料，包含場館、日期、名額及報名資訊。
  - `events`: 活動主資料，包含分類、標題、介紹、發布狀態及梯次關聯。
  - `venues`: 活動場館資料，包含地址、地圖連結及場館介紹。

- `lyrasoft/faq`
  - `faqs`: 常見問題內容，包含分類、問題說明、顯示狀態及排序。

- `lyrasoft/favorite`
  - `favorites`: 使用者收藏紀錄，記錄收藏類型、目標及使用者。

- `lyrasoft/feedback`
  - `comments`: 留言／評論及回覆資料，關聯目標與使用者。
  - `ratings`: 對目標內容的評分紀錄，保存評等與評分類型。

- `lyrasoft/firewall`
  - `ip_rules`: IP／路徑防護規則，包含規則類型、範圍、有效狀態與到期時間。
  - `redirects`: 網址重新導向規則，保存來源、目的地、HTTP 狀態及命中次數。

- `lyrasoft/formkit`
  - `formkit_responses`: 表單提交回覆，保存欄位內容與提交者的 IP、瀏覽器及裝置資訊。
  - `formkits`: 表單定義與設定，包含表單內容、發布狀態及可見性。

- `lyrasoft/investor`
  - `dividend_histories`: 歷年股利資料，保存股票／現金股利及除息、基準與發放日期。
  - `financial_statements`: 財務報告與公告檔案，包含季報、月報、年報及法說會資料。
  - `shareholder_infos`: 股東專區資訊，包含股東會資料、主要股東及相關公告文件。

- `lyrasoft/luna`
  - `articles`: 文章內容，包含分類、標題、摘要、全文及發布狀態。
  - `associations`: 多語言或其他關聯資料的對照資訊。
  - `categories`: 階層式分類資料，可供文章及其他內容分類使用。
  - `configs`: 系統或套件設定資料。
  - `languages`: 網站語言設定，包含語言代碼、原生名稱及網站中繼資料。
  - `menus`: 階層式選單項目及其路由、網址與顯示設定。
  - `page_templates`: 頁面範本及其版型內容與參數。
  - `pages`: 頁面內容，包含版型、正文、樣式與中繼資料。
  - `remember_tokens`: 記住登入狀態的 Token 與有效期限資料。
  - `rules`: 角色對資源及操作的授權規則。
  - `sessions`: 使用者 Session 資料及登入狀態資訊。
  - `tag_maps`: 標籤與各類目標內容之間的關聯。
  - `tags`: 標籤名稱、網址別名及發布狀態。
  - `user_role_maps`: 使用者與角色之間的關聯。
  - `user_roles`: 使用者角色及其階層資料。
  - `user_socials`: 使用者外部社群帳號識別資料。
  - `users`: 使用者帳號、基本資料、驗證與登入憑證。
  - `widgets`: 網站小工具的內容、版位及發布設定。

- `lyrasoft/melo`
  - `lesson_category_maps`: 課程與分類的關聯，並標記主要分類。
  - `lessons`: 課程資料，包含講師、介紹、學習期間及逐步解鎖設定。
  - `melo_order_histories`: Melo 訂單狀態與通知歷程。
  - `melo_order_items`: Melo 訂單明細，保存課程、價格及下單時的資料快照。
  - `melo_order_totals`: Melo 訂單金額項目，例如折扣及其他費用。
  - `melo_orders`: Melo 訂單主資料，包含使用者、金額、付款及發票資訊。
  - `questions`: 課程測驗題目、題型、答案及配分。
  - `segments`: 課程單元／章節內容與媒體資料。
  - `user_answers`: 使用者測驗作答、得分及正確性紀錄。
  - `user_lesson_maps`: 使用者與課程的修習關聯及進度狀態。
  - `user_segment_maps`: 使用者課程單元的學習進度、作業與成績資料。

- `lyrasoft/member`
  - `members`: 成員資料，包含分類、姓名、職稱、聯絡資訊及介紹。

- `lyrasoft/portfolio`
  - `portfolios`: 作品集項目，包含分類、標題、封面、圖片、介紹及作品網址。

- `lyrasoft/sequence`
  - `sequences`: 流水號序列，依類型與前綴保存目前序號。

- `lyrasoft/shopgo`
  - `additional_purchase_attachments`: 加購項目可搭配的商品／規格及價格、數量限制。
  - `additional_purchase_targets`: 加購活動與適用商品的關聯。
  - `additional_purchases`: 加購活動設定及發布期間。
  - `addresses`: 使用者帳單／配送地址與聯絡資料。
  - `coupons`: 優惠券代碼及使用者的使用狀態。
  - `currencies`: 商店支援的貨幣、格式與匯率設定。
  - `discount_usages`: 折扣或優惠的使用紀錄，關聯訂單與使用者。
  - `discounts`: 折扣設定，包含適用商品、折扣方式、期間及優惠代碼。
  - `locations`: 國家、地區等階層式地理位置資料。
  - `manufacturers`: 商品製造商資料與介紹內容。
  - `order_histories`: 訂單狀態變更及通知歷程。
  - `order_items`: 訂單商品明細，保存商品、規格與下單時的商品資料。
  - `order_states`: 訂單狀態定義及付款、出貨、退貨等狀態旗標。
  - `order_totals`: 訂單金額組成項目，例如小計、折扣或其他費用。
  - `orders`: 商店訂單主資料，包含顧客、金額、發票、付款及訂單狀態。
  - `payments`: 付款方式設定及其處理類別、適用地區與訂單狀態。
  - `product_attribute_maps`: 商品與屬性值的對照資料。
  - `product_attributes`: 商品屬性定義及其選項。
  - `product_features`: 商品特色／規格欄位定義及其選項。
  - `product_tabs`: 商品頁籤內容，可連結文章、頁面或自訂內容。
  - `product_variants`: 商品規格／變體及其 SKU、條碼與庫存資料。
  - `products`: 商品主資料，包含分類、價格、介紹及主要規格。
  - `reward_histories`: 使用者購物金／回饋點數的增減紀錄。
  - `shippings`: 配送方式設定及其適用地區與付款方式。
  - `shop_category_maps`: 商品或其他商店目標與分類的關聯。

- `lyrasoft/throttle`
  - `lock_keys`: 並行鎖定紀錄，保存鎖定鍵、Token 與到期時間。
  - `rate_limits`: 速率限制計數及其有效期限與附加資料。

- `lyrasoft/token-coin`
  - `token_coin_histories`: Token／點數異動歷程，記錄對象、行為、數值與異動後餘額。

# Eco Point

Eco Point is the used-gel-pouch reward program running on the CALBOMB online store in Taiwan.
Members upload a photo of empty energy gel pouches, Google Gemini checks each pouch for a torn opening, and points are credited for use at checkout.
This repository is a WordPress / WooCommerce reference implementation, not a drop-in plugin.
MIT licensed: any company or brand may use and modify it. The rest of this document is in Traditional Chinese.

## 這是什麼

Eco Point 是 CALBOMB 碳水炸彈官網的空包裝回饋功能。會員把吃完的能量膠空包裝拍照上傳，AI 逐條看有沒有撕開的開口，通過就發點數，不分品牌每條 10 點，結帳時可以折抵。

公開程式碼是為了讓任何人都能查看判讀方式、一起把判讀做得更準，也讓其他廠商和品牌可以直接拿去改成自己的版本。

使用說明頁：https://calbomb.com/eco-point/

## 怎麼運作

1. **上傳**：登入的會員在會員專區選一張照片，每人每天 5 次。
2. **縮圖**：瀏覽器先把照片縮到長邊 1024 像素再送出。
3. **重複比對**：伺服器算整張照片的 SHA-256 與多組 dHash（含翻轉、旋轉、局部區塊），和所有會員先前的照片比對，重複就不送 AI。
4. **AI 逐條判讀開口**：Gemini 列出每一條包裝的品牌、有沒有撕開、看不看得到開口、開口的位置。條數由程式加總，不採用 AI 自己的合計。
5. **計點**：每條 10 點，一張照片最多計 6 條。
6. **撕口特徵碼**：依開口位置裁下撕口，算出 dHash，和先前通過的撕口比對。
7. **人工判讀**：會員可以在 7 天內對判讀結果按「轉人工判讀」，由後台補發或維持原判。
8. **結帳折抵**：1 點折 1 元，每盒 10 入能量膠最多折 50 元，不足 50 點有多少折多少。訂單取消、失敗或全額退款時退回點數。

上傳沒有拿到判讀結果時，畫面會顯示代碼：`IMG` 是手機讀不到照片，`NET` 是連線中斷，其他是 HTTP 狀態碼（網站使用 Cloudflare 時，後面會接 Ray ID）。

後台另有判讀紀錄（縮圖、AI 結果、回饋欄，以及最近 50 筆上傳失敗）與月報（每月可折上限、實際折抵與差額）。

## 判讀規則與目前的限制

規則：

- 看得到撕開或剪開的開口才算用過。包裝扁掉、有皺摺只當參考。
- 看不到開口那一端時不計點，請會員重拍。
- AI 信心低於 0.5 時退回重拍。
- 只計能量膠包裝，不計紙盒、瓶罐、能量棒包裝，也不計螢幕或海報上的包裝。

目前已知的限制：

- 開口判斷還在用實拍資料校準，會有判錯的情況，所以保留人工判讀。
- 撕口比對也還在校準，準確度尚未驗證。AI 標的開口位置會飄，同一條包裝換角度拍，特徵碼可能差很多；不同包裝的撕口也可能剛好相近。
- 因此撕口特徵碼預設只記錄、不擋（`tear_mode` 為 `log`），校準後再改成 `block`。
- 程式沒有另外檢查照片是不是翻拍或生成的影像。

## 檔案與需求

| 檔案 | 內容 |
|---|---|
| `eco-point.php` | 全部程式：資料表、計點、AI 判讀、會員畫面、結帳折抵、後台 |
| `core/prompt.txt` | 判讀提示詞，與程式裡的相同 |
| `core/response-schema.json` | 要 AI 回傳的格式（Gemini 的 responseSchema） |
| `core/generation-config.json` | 模型名稱與生成參數 |
| `LICENSE` | MIT 授權全文 |

需求：

- WordPress 與 WooCommerce（傳統結帳頁，見下方說明）
- PHP 8，需有 GD（含 JPEG、PNG、WebP）與 mbstring
- MySQL 或 MariaDB
- Google Gemini API 金鑰，費用由金鑰持有者負擔

## 安裝與設定

請先讀下一節「這是參考實作」，在測試環境改好再上線。

1. 把 `eco-point.php` 放進 `wp-content/plugins/eco-point/`，在後台啟用。資料表會在第一次載入時建立。
2. 在 `wp-config.php` 加上自己的金鑰：

   ```php
   define( 'CB_GEMINI_API_KEY', '你的金鑰' );
   ```

**本庫不含任何金鑰。** 沒有設定金鑰時，程式會暫停受理照片，已有的點數仍可折抵。

可調的設定都在 `cb_eco_cfg()`。不想改程式時，可用 option `cb_eco_settings` 覆蓋其中任何一項，沒有後台設定畫面。例如用 WP-CLI：

```bash
wp option update cb_eco_settings '{"daily_limit":3,"thumb_days":14}' --format=json
```

這個指令會整份取代原本的 `cb_eco_settings`，要保留的項目請一起寫進去。

主要設定：

| 鍵 | 預設值 | 用途 |
|---|---|---|
| `min_strips` | `1` | 一張照片至少幾條才受理 |
| `max_strips` | `6` | 一張照片最多計幾條 |
| `own_coins` | `10` | 自家品牌每條幾點；人工補發也用這個數字 |
| `other_coins` | `10` | 其他品牌每條幾點 |
| `redeem_coins` | `50` | 每組 10 入最多折抵幾點 |
| `coin_value` | `1` | 1 點折抵幾元 |
| `set_sku_re` | `/^CB(HY\|BS\|BR)EG10(-\|$)/` | 認定「10 入組」的 SKU 規則（正規表示式） |
| `signup_coins` | `50` | 新註冊會員送幾點，`0` 為不送 |
| `daily_limit` | `5` | 每人每天上傳次數，不論有沒有通過 |
| `testers` | 空陣列 | 測試帳號的 user ID，不限次數，重複照片也照樣判讀 |
| `dhash_max` | `6` | 整張照片 dHash 相差幾位以內視為同一張 |
| `dhash_local` | `4` | 有局部區塊參與比對時的門檻 |
| `min_conf` | `0.5` | AI 信心低於此值就退回重拍 |
| `upload_side` | `1024` | 瀏覽器縮圖的長邊像素 |
| `max_bytes` | `3145728` | 上傳檔案大小上限（位元組） |
| `model` | `gemini-3.5-flash-lite` | Gemini 模型名稱 |
| `gen_config` | 見程式 | Gemini 生成參數 |
| `prompt` | `cb_eco_default_prompt()` | 判讀提示詞 |
| `debug_side`、`debug_q` | `480`、`50` | 保存縮圖的長邊像素與 JPEG 品質 |
| `thumb_days` | `30` | 縮圖保留天數 |
| `tear_mode` | `log` | 撕口比對：`off` 不做、`log` 只記錄、`block` 命中的條數不計點 |
| `tear_max` | `5` | 撕口 dHash 相差幾位以內視為同一條 |
| `redeem_from` | `2027-01-01` | 結帳折抵起始日（YYYY-MM-DD），之前只累積點數；空字串為不限 |
| `donate_from` | 空字串 | 月報起算日（YYYY-MM-DD），空字串為不限 |

（表格中的 `\|` 是 Markdown 的跳脫寫法，實際設定請寫 `|`。）

### 換成自己品牌的包裝描述

提示詞裡有一段描述 CALBOMB 三款包裝的長相，用來分辨自家與其他品牌。別的品牌可以把那一段換成自己的包裝描述。

回傳格式裡，自家品牌的代碼固定是 `calbomb`，寫在提示詞與 `cb_eco_ai_judge()` 的 schema 裡。最省事的做法是只換描述、保留這個代碼；要連代碼一起改，提示詞、schema 與後面的計數欄位（`calbomb_used` 等）都要一起改。

## 這是參考實作

這份程式直接取自 CALBOMB 官網，依賴官網自家的會員專區與結帳外掛，裝到其他網站不會直接完整運作。公開版只換掉檔頭、包裝圖示與少數註解。

要接到自己的網站，需要改這幾處：

| 位置 | 目前的做法 | 需要改成 |
|---|---|---|
| 會員分頁：`cb_eco_inject_member_tab()` | 用 `do_shortcode_tag` 把分頁插進 `[calbomb_member_area]` 的輸出，依賴它的 `cb-tabs-nav`、`cb-tab-link`、`cb-tab-content` 與前端函式 `openCbTab()` | 自己的會員頁。`cb_eco_tab_html()` 會回傳整塊畫面，可以包成短代碼或接到 WooCommerce「我的帳號」分頁 |
| 未登入畫面：`cb_eco_tab_html()` | 用 `calbomb_member_fog()` 做遮罩；沒有這個函式時只顯示拍照要點 | 自己的登入提示 |
| 結帳卡片：`cb_eco_checkout_card()`、`cb_eco_checkout_html()`、`cb_eco_checkout_assets()` | 掛在 `woocommerce_checkout_order_review`（25），位置靠 CSS `order:42`，外觀沿用結帳外掛的 `.cb-card`、`.cb-conv-eq` 等樣式與 `--cb-*` 顏色變數 | 自己結帳頁的位置與樣式 |
| 10 入組認定：`set_sku_re` | 比對 CALBOMB 的 SKU；變體沒有 SKU 時看父商品 | 自己商品的 SKU 規則。不改的話不會有商品可以折抵 |
| 與其他點數的銜接 | 結帳外掛提供三個 filter：`calbomb_points_fee_cap`（其他點數的折抵上限扣掉 Eco Point）、`calbomb_points_earn_discount`（訂單賺點基準）、`calbomb_points_earn_discount_cart`（結帳頁賺點預覽） | 有其他點數制度時，改接該外掛的 filter。沒有的話可以不理，這三個 filter 不會被呼叫 |
| 說明頁連結：`cb_eco_guide_html()` | 連到站內的 `/eco-point/`，那一頁不在本庫 | 自己的說明頁網址 |
| 文案與 API 路徑 | 畫面文字寫死繁體中文與 CALBOMB；REST 路徑是 `calbomb/v1/eco/claim`、`calbomb/v1/eco/appeal`、`calbomb/v1/eco/fail` | 依需要調整 |

另外要注意：

- 結帳折抵只支援 WooCommerce 傳統結帳頁（`[woocommerce_checkout]`）。扣點掛在傳統結帳的流程上，用區塊結帳時可能出現折了錢卻沒扣點的情況，請先改接對應的 hook。
- 折抵預設開啟，會員可以在結帳頁取消勾選。
- 月報的「應捐金額」是可折上限減去實際折抵，屬於 CALBOMB 自己的計算方式，不需要可以拿掉。

## 不用 WordPress 的網站

結帳折抵、會員畫面、後台都是 WordPress／WooCommerce 的寫法，其他平台（Shopify、自架網站、App）不能直接安裝。判讀的部分與平台無關，`core/` 裡的三個檔案可以直接拿去用，接法如下：

1. **送判讀**：把照片縮到長邊約 1024 像素，連同 `core/prompt.txt` 的全文送給 Gemini（`generateContent`），生成參數用 `core/generation-config.json`，並把 `core/response-schema.json` 放進 `generationConfig.responseSchema`。換成其他 AI 服務時，把 schema 改成該服務的結構化輸出格式即可。
2. **自己加總**：回傳的 `pouches` 每個元素是一條包裝。`opened` 為 true 的才算用過，條數由自己的程式加總。沒有任何一條用過、但有包裝的 `opening_visible` 為 false 時，請使用者讓開口入鏡重拍。`confidence` 低於 0.5 時退回重拍。
3. **計點**：條數乘上每條點數，一張照片設一個上限（本站是 6 條）。對照 `eco-point.php` 的 `cb_eco_score()`。
4. **防重複**：整張照片存 SHA-256 與 dHash，和先前通過的比對；撕口依 `opening_box`（0～1000 正規化的 [ymin, xmin, ymax, xmax]）裁圖後再算一次 dHash。算法在 `cb_eco_dhash()`、`cb_eco_fingerprints()`、`cb_eco_tear_fingerprints()`，都是幾十行的純運算，可以照著用自己的語言重寫。
5. **折抵與人工複查**：點數怎麼折抵、判讀有疑問時怎麼轉人工，接到自己平台的折扣與客服流程。本站的規則寫在 `cb_eco_redeem_calc()`。

提示詞裡描述 CALBOMB 包裝的那一段，請換成自己品牌的包裝描述（見上方「換成自己品牌的包裝描述」）。

## 隱私

- 照片會送到第三方 AI 服務（Google Gemini API）判讀。使用這份程式的網站應該在上傳前告知會員，並確認自己使用的 API 方案如何處理資料。
- 伺服器不保存原始照片，判讀完就丟棄。
- 資料庫保存照片與撕口的雜湊、AI 判讀結果，以及一張低畫質縮圖（長邊 480 像素），供人工複查。縮圖只在後台顯示。
- 上傳失敗時另存會員編號、時間、錯誤代碼、照片大小與格式、瀏覽器資訊，只留最近 50 筆，存在 option `cb_eco_fails`。
- 縮圖預設 30 天後清除，等待人工判讀的會保留到處理完。清除由網站有人瀏覽時觸發，每天最多一次。
- 雜湊與判讀結果不會自動清除。

## 怎麼幫忙

- **回報判錯**：開 Issue，寫下包裝品牌、拍攝方式、AI 怎麼判、實際情況是什麼。附照片前請確認沒有人臉、姓名、地址、訂單等個人資訊，也請不要上傳別人的照片。
- **改程式**：歡迎 Pull Request，特別是提示詞與撕口比對。請說明用什麼照片測過、改之前和改之後的結果。
- `eco-point.php` 由維護者從網站原始碼產生。採用的修改會先併回原始碼，再重新產生這個檔案。
- 請不要在 Issue 或 Pull Request 貼上 API 金鑰。

## 授權

採用 [MIT License](LICENSE)。任何廠商、品牌都可以自由使用、修改、用在自己的產品上，不需要經過同意，保留授權聲明即可。

CALBOMB 的名稱、標誌與吉祥物不在授權範圍內。改成自己的版本時，請換成自己的品牌名稱與圖像。

## CIDRAM v4 中文（傳統）文檔。

### 內容
- 1. [前言](#user-content-SECTION1)
- 2. [如何安裝](#user-content-SECTION2)
- 3. [如何使用](#user-content-SECTION3)
- 4. [前端管理](#user-content-SECTION4)
- 5. [配置選項](#user-content-SECTION5)
- 6. [特徵碼格式](#user-content-SECTION6)
- 7. [已知的相容問題](#user-content-SECTION7)
- 8. [常見問題（FAQ）](#user-content-SECTION8)
- 9. [法律資訊](#user-content-SECTION9)
- 10. [從先前的主要版本升級](#user-content-SECTION10)

*Regarding translations: My native language is English. Because this is a free and open-source hobby project which generates zero income, and translatable content is likely to change as the features and functionality supported by the project change, it doesn't make sense for me to spend money on translations. Because I'm the sole author/developer/maintainer for the project and I'm not a polyglot, any translations I produce are very likely to contain errors. Unfortunately, that isn't likely to change. If you find any such errors, your help in correcting them would be very much appreciated. Pull requests are invited and encouraged. Otherwise, if you find these errors too difficult to work with, please refer to the original English source. If a translation is incomprehensible beyond repair, let me know which, and I can delete it. If you're not sure how to create a pull request, please ask; I can help.*

---


### 1. <a name="SECTION1"></a>前言

CIDRAM（無類別域間路由存取管理員）是一個 PHP 指令碼，旨在透過阻止源自被視為不良流量來源的 IP 位址的請求來保護網站，此類來源包括（但不限於）來自非人類存取端點、雲端服務、垃圾郵件寄件程式、網路爬蟲等的流量。 它的運作方式是：計算入站請求所提供 IP 位址的可能 CIDR，然後嘗試將這些可能的 CIDR 與其特徵碼檔案進行匹配（這些特徵碼檔案包含被視為不良流量來源的 IP 位址的 CIDR 清單）；如果找到匹配項，則阻止該請求。

[CIDRAM](https://cidram.github.io/) 版權所有 2016 年及以後，GNU/GPLv2，作者： [Caleb M (Maikuolan)](https://github.com/Maikuolan)。

本指令碼是自由軟體；您可以根據自由軟體基金會發布的 GNU 通用公共授權（第 2 版或您選擇的任何更高版本）的條款重新發布和/或修改它。 分發本指令碼是希望其有用，但不提供任何擔保，甚至不提供適銷性或特定用途適用性的暗示擔保。 有關更多詳情，請參閱 GNU 通用公共授權，該授權位於 `LICENSE.txt` 檔案中，也可從以下位址取得：
- <https://www.gnu.org/licenses/>。
- <https://opensource.org/licenses/>。

CIDRAM 可從以下位址免費下載：
- [GitHub](https://github.com/CIDRAM/CIDRAM).
- [Bitbucket](https://bitbucket.org/Maikuolan/cidram).
- [Codeberg](https://codeberg.org/Maikuolan/CIDRAM).

本文件及其各種譯本可在以下位址找到：
- [GitHub](https://github.com/CIDRAM/Docs).
- [Bitbucket](https://bitbucket.org/Maikuolan/cidram-docs).
- [Codeberg](https://codeberg.org/Maikuolan/CIDRAM-Docs).

---


### 2. <a name="SECTION2"></a>如何安裝

#### 2.0 手動安裝

首先，您需要一個新的 CIDRAM 副本。 您可以從 [CIDRAM/CIDRAM](https://github.com/CIDRAM/CIDRAM) 儲存庫下載最新版本的 CIDRAM 存檔。 具體來說，您需要一個「vault」目錄的新副本（存檔中的所有其他內容都可以安全地刪除或忽略）。

在 v3 之前，必須在公共根目錄中的某個位置安裝 CIDRAM，才能存取 CIDRAM 前端。 但是，從 v3 開始，這不再是必需的。 現在，為了最大限度地提高安全性並防止未經授權存取 CIDRAM 及其檔案，建議將 CIDRAM 安裝在公共根目錄之外。 您可以將 CIDRAM 安裝在任意位置，只要該位置可被 PHP 存取且足夠安全。 不再需要保留「vault」這個目錄名稱，因此您可以將其重命名為任何您想要的名稱（但為方便起見，文檔將繼續將其稱為「vault」目錄）。

當您準備好後，請將「vault」目錄上傳到您選擇的位置，並確保它具有必要的權限，以便 PHP 能夠寫入該目錄（具體取決於系統，您可能不需要執行任何操作，也可能需要將目錄權限設為 CHMOD 755；如果 755 有問題，可以嘗試 777，但因其安全性較低而不推薦）。

接下來，為了讓 CIDRAM 能夠保護您的代碼庫或 CMS，您需要建立一個「入口點」。 這樣的入口點包括三件事：

1. 在代碼庫或 CMS 的適當位置包含「loader.php」檔案。
2. 實例化 CIDRAM 核心。
3. 呼叫「protect」方法。

簡單的例子：

```PHP
<?php
require_once '/path/to/the/vault/directory/loader.php';
(new \CIDRAM\CIDRAM\Core())->protect();
```

如果您使用 Apache 網路伺服器並且可以存取 `php.ini`，則可以使用 `auto_prepend_file` 指令在任何 PHP 請求發出時執行 CIDRAM。在這種情況下，建立入口點的最合適位置是在其自己的檔案中，然後您將在 `auto_prepend_file` 指令中引用該檔案。

例子：

`auto_prepend_file = "/path/to/your/entrypoint.php"`

或者在 `.htaccess` 檔案中：

`php_value auto_prepend_file "/path/to/your/entrypoint.php"`

在其他情況下，建立入口點的最合適位置是在代碼庫或 CMS 中盡可能早的位置。 這可以確保每當有人存取您網站上的任何頁面時，它都會被載入。 如果您的代碼庫使用「引導程序」，那麼該檔案的開頭就是一個很好的例子。 如果您的代碼庫有一個負責連接資料庫的中央檔案，那麼該檔案的開頭也是一個很好的例子。

#### 2.1 使用 COMPOSER 安裝

[CIDRAM 已在 Packagist 上註冊](https://packagist.org/packages/cidram/cidram)，因此，如果您熟悉 Composer，就可以使用 Composer 安裝 CIDRAM。

`composer require cidram/cidram`

#### 2.2 為 WORDPRESS 安裝

[CIDRAM 已註冊到 WordPress 外掛目錄](https://wordpress.org/plugins/cidram/)，您可以直接從外掛儀表板安裝 CIDRAM。 您可以像安裝其他任何外掛一樣安裝它，無需額外步驟。

*警告：透過外掛儀表板更新 CIDRAM 會導致重新安裝，現有的自訂設定、已安裝的模組和日誌檔案都將遺失。 如需保留這些內容，請透過 CIDRAM 前端更新頁面進行更新。*

#### 2.3 配置和定制

強烈建議您檢查新安裝的設定，並根據需要進行調整。 您可能還想安裝其他模組和特徵碼檔案、建立輔助規則或實施其他自訂，以便您的安裝能夠最好地滿足您的需求。 我建議使用前端來完成這些操作。

作為預防措施，建議在進行重大變更之前將自己的 IP 位址列入白名單，並匯出設定備份。 如果您確實阻止了自己或被鎖在自己的 CIDRAM 安裝之外，請參閱[我阻止了自己，或者被鎖在自己的 CIDRAM 安裝之外了！該如何恢復？](#user-content-RECOVERY)

---


### 3. <a name="SECTION3"></a>如何使用

CIDRAM 應當自動阻止發往您網站的不良請求，除初始安裝外無需任何人工介入。

您可以透過修改設定檔和/或特徵碼檔案來自訂設定，並自訂要阻止哪些 CIDR。

CIDRAM 可以手動或透過前端更新。 如果最初是透過 Composer 或 WordPress 安裝的，CIDRAM 也可以透過這些方式更新。

---


### 4. <a name="SECTION4"></a>前端管理

#### 4.0 什麼是前端？

前端提供了一種便捷的方式來維護、管理和更新 CIDRAM 安裝。 您可以透過日誌頁面檢視、分享和下載日誌檔案，透過設定頁面修改設定，透過更新頁面安裝和卸載元件，還可以透過檔案管理員在 vault 中上傳、下載和修改檔案。

#### 4.1 如何存取前端？

如同保護您的網站一樣，您還需要建立一個入口點來存取前端。 這樣的入口點包括三件事：

1. 在代碼庫或CMS的適當位置包含「loader.php」檔案。
2. 實例化 CIDRAM 前端。
3. 呼叫「view」方法。

簡單的例子：

```PHP
<?php
require_once '/path/to/the/vault/directory/loader.php';
(new \CIDRAM\CIDRAM\FrontEnd())->view();
```

「FrontEnd」類繼承了「Core」類。 這意味著您可以在呼叫「view」方法之前呼叫「protect」方法，以阻止可能不受歡迎的流量存取前端。 這樣做完全是可選的。

簡單的例子：

```PHP
<?php
require_once '/path/to/the/vault/directory/loader.php';
$CIDRAM = new \CIDRAM\CIDRAM\FrontEnd();
$CIDRAM->protect();
$CIDRAM->view();
```

為前端建立入口點的最合適位置是在其自己的專用檔案中。 與先前建立的入口點不同，您希望前端入口點只能透過直接請求包含該入口點的檔案來存取。 因此，您不應在此處使用 `auto_prepend_file` 或 `.htaccess`。

建立前端入口點後，使用瀏覽器存取它。 應該會顯示一個登入頁面。 在登入頁面上，輸入預設的使用者名稱和密碼（admin/password），然後點擊登入按鈕。

注意：為防止未經授權存取前端，請在首次登入後立即更改使用者名稱和密碼。 這一點非常重要，因為任何人都可能透過前端將任意 PHP 程式碼上傳到您的網站。

此外，為了獲得最佳安全性，強烈建議為所有前端帳戶啟用「雙因素驗證」（說明見下文）。

#### 4.2 如何使用前端？

每個前端頁面都有說明，解釋其正確用法和預期用途。 如果您需要進一步的解釋或幫助，請聯絡支援人員。 另外，YouTube 上還有一些示範影片。

#### 4.3 2FA（雙因素驗證）

啟用雙因素驗證可以使前端更加安全。 當登入啟用了 2FA 的帳戶時，會向與該帳戶關聯的電子郵件地址傳送一封電子郵件。 此電子郵件包含「2FA 代碼」，使用者必須輸入該代碼（以及使用者名稱和密碼）才能登入該帳戶。 這意味著，僅憑帳戶密碼並不足以讓攻擊者登入該帳戶，因為攻擊者還需要存取該帳戶的電子郵件地址，才能接收並使用本次工作階段的 2FA 代碼（從而使前端更加安全）。

首先，要啟用雙因素驗證，請使用前端更新頁面安裝 PHPMailer 元件。 CIDRAM 使用 PHPMailer 傳送電子郵件。

安裝 PHPMailer 後，您需要透過 CIDRAM 配置頁面或配置文件填寫 PHPMailer 的配置指令。 有關這些配置指令的更多資訊包含在本文檔的配置部分中。 在填寫 PHPMailer 配置指令後，將 `enable_two_factor` 設定為 `true`。 此時雙因素驗證即已啟用。

接下來，您需要為帳戶關聯一個電子郵件地址，以便 CIDRAM 知道使用該帳戶登入時應將 2FA 代碼傳送到何處。 為此，請使用電子郵件地址作為該帳戶的使用者名稱（例如，`foo@bar.tld`），或者像通常的電子郵件地址那樣，將電子郵件地址作為使用者名稱的一部分包含在內（例如，`Foo Bar <foo@bar.tld>`）。

注意：保護您的 vault 免受未經授權存取（例如，透過加強伺服器安全性並限制公共存取權限）在此非常重要，因為未經授權存取您的配置文件（儲存在 vault 中）可能會洩露您的出站 SMTP 設定（包括 SMTP 使用者名稱和密碼）。 在啟用雙因素驗證之前，應確保您的 vault 已受到妥善保護。 如果您無法做到這一點，那麼至少應該專門為此目的建立一個新的電子郵件帳戶，以降低 SMTP 設定洩露所帶來的風險。

---


### 5. <a name="SECTION5"></a>配置選項

以下是 CIDRAM 在 `config.yml` 設定檔中可用的指令清單，以及這些指令用途的說明。

```
設定 (v4)
│
├───general
│       stages [string]
│       fields [string]
│       timezone [string]
│       time_offset [int]
│       time_format [string]
│       ipaddr [string]
│       http_response_header_code [int]
│       silent_mode [string]
│       silent_mode_response_header_code [int]
│       lang [string]
│       lang_override [bool]
│       numbers [string]
│       emailaddr [string]
│       emailaddr_display_style [string]
│       default_dns [string]
│       default_algo [string]
│       statistics [string]
│       statistics_captchas [string]
│       force_hostname_lookup [bool]
│       allow_gethostbyaddr_lookup [bool]
│       disabled_channels [string]
│       request_proxy [string]
│       request_proxyauth [string]
│       default_timeout [int]
│       sensitive [string]
│       email_notification_address [string]
│       email_notification_name [string]
│       email_notification_when [string]
├───components
│       ipv4 [string]
│       ipv6 [string]
│       modules [string]
│       imports [string]
│       events [string]
├───logging
│       standard_log [string]
│       apache_style_log [string]
│       serialised_log [string]
│       error_log [string]
│       outbound_request_log [string]
│       report_log [string]
│       truncate [string]
│       log_rotation_limit [int]
│       log_rotation_action [string]
│       log_banned_ips [bool]
│       log_sanitisation [bool]
├───frontend
│       frontend_log [string]
│       signatures_update_event_log [string]
│       max_login_attempts [int]
│       theme [string]
│       theme_mode [string]
│       magnification [float]
│       custom_header [string]
│       custom_footer [string]
│       remotes [string]
│       enable_two_factor [bool]
├───signatures
│       shorthand [string]
│       default_tracktime [string]
│       infraction_limit [int]
│       tracking_override [bool]
│       conflict_response [int]
├───verification
│       search_engines [string]
│       social_media [string]
│       other [string]
│       adjust [string]
├───captcha
│       usemode [int]
│       nonblocked_status_code [int]
│       api [string]
│       messages [string]
│       lockto [string]
│       hcaptcha_sitekey [string]
│       hcaptcha_secret [string]
│       friendly_sitekey [string]
│       friendly_apikey [string]
│       turnstile_sitekey [string]
│       turnstile_secret [string]
│       expiry [float]
│       signature_limit [int]
│       log [string]
├───legal
│       pseudonymise_ip_addresses [bool]
│       privacy_policy [string]
├───template_data
│       theme [string]
│       theme_mode [string]
│       magnification [float]
│       css_url [string]
│       block_event_title [string]
│       captcha_title [string]
│       custom_header [string]
│       custom_footer [string]
├───rate_limiting
│       max_bandwidth [string]
│       max_requests [int]
│       precision_ipv4 [int]
│       precision_ipv6 [int]
│       allowance_period [string]
│       exceptions [string]
│       segregate [bool]
├───supplementary_cache_options
│       prefix [string]
│       enable_apcu [bool]
│       enable_memcached [bool]
│       enable_redis [bool]
│       enable_pdo [bool]
│       memcached_host [string]
│       memcached_port [int]
│       redis_host [string]
│       redis_port [int]
│       redis_timeout [float]
│       redis_database_number [int]
│       pdo_dsn [string]
│       pdo_username [string]
│       pdo_password [string]
└───bypasses
        used [string]
```

#### 「general」 （類別）
一般設定（任何不屬於其他類別的核心設定）。

##### 「stages」 `[string]`
- 用於執行鏈各個階段的控制項（是否啟用、是否記錄錯誤等）。

```
stages───[啟用此階段？]─[記錄此階段產生的任何錯誤？]─[此階段產生的違規是否計入 IP 追蹤？]
├─BanCheck ("檢查是否被禁止")
├─Tests ("執行特徵碼檔案測試")
├─Modules ("執行模組")
├─SearchEngineVerification ("執行搜尋引擎驗證")
├─SocialMediaVerification ("執行社交媒體驗證")
├─OtherVerification ("執行其他驗證")
├─Aux ("執行輔助規則")
├─Tracking ("執行 IP 追蹤")
├─RL ("執行速率限制")
├─CAPTCHA ("部署驗證碼（已阻止的請求）")
├─Reporting ("執行報告")
├─Statistics ("更新統計")
├─Webhooks ("執行 webhook")
├─TriggerNotifications ("處理電子郵件觸發通知佇列")
├─PrepareFields ("為輸出和日誌準備欄位")
├─Output ("產生輸出（已阻止的請求）")
├─WriteLogs ("寫入日誌（已阻止的請求）")
├─Terminate ("終止請求（已阻止的請求）")
├─AuxRedirect ("根據輔助規則重定向")
└─NonBlockedCAPTCHA ("部署驗證碼（未被阻止的請求）")
```

##### 「fields」 `[string]`
- 用於阻止事件（請求被阻止時）的欄位控制項。

```
fields───[此欄位是否應出現在日誌項目中？]─[此欄位是否應出現在「存取被拒絕」頁面上？]─[此欄位為空時省略？]
├─ID ("ID")
├─ScriptIdent ("指令碼版本")
├─DateTime ("日期/時間")
├─IPAddr ("IP 位址")
├─IPAddrResolved ("IP 位址（已解析）")
├─Query ("查詢字串")
├─Referrer ("引用頁")
├─UA ("使用者代理")
├─UALC ("使用者代理（小寫）")
├─SignatureCount ("特徵碼計數")
├─Signatures ("特徵碼參考")
├─WhyReason ("阻止原因")
├─ReasonMessage ("阻止原因（詳細）")
├─rURI ("重建 URI")
├─Infractions ("違規")
├─ASNLookup ("** ASN 查詢")
├─CCLookup ("** 國家/地區代碼查詢")
├─Verified ("已驗證身分")
├─Expired ("已過期")
├─Ignored ("已忽略")
├─Request_Method ("請求方法")
├─Protocol ("協定")
├─SEC_CH_UA_PLATFORM ("!! SEC_CH_UA_PLATFORM")
├─SEC_CH_UA_MOBILE ("!! SEC_CH_UA_MOBILE")
├─SEC_CH_UA ("!! SEC_CH_UA")
├─Hostname ("主機名稱")
├─CAPTCHA ("驗證碼狀態")
├─Inspection ("* 條件檢查")
└─ClientL10NAccepted ("語言解析")
```

* 僅用於偵錯輔助規則。 不向被阻止的使用者顯示。

** 需要 ASN 查詢功能（例如，透過 BGPView、IP-API、IP2Location.io 或 VPNDetection 模組）。

!! 這是一個低熵用戶端提示。用戶端提示是一項新的、實驗性的網路技術，目前尚未在所有瀏覽器和主要用戶端中獲得廣泛支援。 *參見：<a href="https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Sec-CH-UA#browser_compatibility" dir="ltr" hreflang="en-US" rel="noopener noreferrer external" target="_blank">Sec-CH-UA - HTTP | MDN</a>。* 雖然用戶端提示對於指紋識別可能很有用，但由於其尚未獲得廣泛支援，因此不應假設或依賴請求中存在此類提示（換句話說，基於其不存在而阻止請求並非好做法）。

##### 「timezone」 `[string]`
- 用於指定要使用的時區（例如 Africa/Cairo、America/New_York、Asia/Tokyo、Australia/Perth、Europe/Berlin、Pacific/Guam 等）。 指定「SYSTEM」可讓 PHP 自動為您處理。

```
timezone
├─SYSTEM ("使用系統預設時區。")
├─UTC ("UTC")
└─…其他
```

##### 「time_offset」 `[int]`
- 時區偏移量（分鐘）。

##### 「time_format」 `[string]`
- CIDRAM 使用的日期/時間表示格式。 可根據請求新增其他選項。

```
time_format
├─{Day}, {dd} {Mon} {yyyy} {hh}:{ii}:{ss} {tz} ("{Day}, {dd} {Mon} {yyyy} {hh}:{ii}:{ss} {tz}")
├─{Day}, {dd} {Mon} {yyyy} {hh}:{ii}:{ss} ("{Day}, {dd} {Mon} {yyyy} {hh}:{ii}:{ss}")
├─{Day}, {dd} {Mon} {yyyy} ("{Day}, {dd} {Mon} {yyyy}")
├─{yyyy}.{mm}.{dd} {hh}:{ii}:{ss} {tz} ("{yyyy}.{mm}.{dd} {hh}:{ii}:{ss} {tz}")
├─{yyyy}.{mm}.{dd} {hh}:{ii}:{ss} ("{yyyy}.{mm}.{dd} {hh}:{ii}:{ss}")
├─{yyyy}.{mm}.{dd} ("{yyyy}.{mm}.{dd}")
├─{yyyy}-{mm}-{dd} {hh}:{ii}:{ss} {tz} ("{yyyy}-{mm}-{dd} {hh}:{ii}:{ss} {tz}")
├─{yyyy}-{mm}-{dd} {hh}:{ii}:{ss} ("{yyyy}-{mm}-{dd} {hh}:{ii}:{ss}")
├─{yyyy}-{mm}-{dd} ("{yyyy}-{mm}-{dd}")
├─{yyyy}/{mm}/{dd} {hh}:{ii}:{ss} {tz} ("{yyyy}/{mm}/{dd} {hh}:{ii}:{ss} {tz}")
├─{yyyy}/{mm}/{dd} {hh}:{ii}:{ss} ("{yyyy}/{mm}/{dd} {hh}:{ii}:{ss}")
├─{yyyy}/{mm}/{dd} ("{yyyy}/{mm}/{dd}")
├─{dd}.{mm}.{yyyy} {hh}:{ii}:{ss} {tz} ("{dd}.{mm}.{yyyy} {hh}:{ii}:{ss} {tz}")
├─{dd}.{mm}.{yyyy} {hh}:{ii}:{ss} ("{dd}.{mm}.{yyyy} {hh}:{ii}:{ss}")
├─{dd}.{mm}.{yyyy} ("{dd}.{mm}.{yyyy}")
├─{dd}-{mm}-{yyyy} {hh}:{ii}:{ss} {tz} ("{dd}-{mm}-{yyyy} {hh}:{ii}:{ss} {tz}")
├─{dd}-{mm}-{yyyy} {hh}:{ii}:{ss} ("{dd}-{mm}-{yyyy} {hh}:{ii}:{ss}")
├─{dd}-{mm}-{yyyy} ("{dd}-{mm}-{yyyy}")
├─{dd}/{mm}/{yyyy} {hh}:{ii}:{ss} {tz} ("{dd}/{mm}/{yyyy} {hh}:{ii}:{ss} {tz}")
├─{dd}/{mm}/{yyyy} {hh}:{ii}:{ss} ("{dd}/{mm}/{yyyy} {hh}:{ii}:{ss}")
├─{dd}/{mm}/{yyyy} ("{dd}/{mm}/{yyyy}")
├─{mm}.{dd}.{yyyy} {hh}:{ii}:{ss} {tz} ("{mm}.{dd}.{yyyy} {hh}:{ii}:{ss} {tz}")
├─{mm}.{dd}.{yyyy} {hh}:{ii}:{ss} ("{mm}.{dd}.{yyyy} {hh}:{ii}:{ss}")
├─{mm}.{dd}.{yyyy} ("{mm}.{dd}.{yyyy}")
├─{mm}-{dd}-{yyyy} {hh}:{ii}:{ss} {tz} ("{mm}-{dd}-{yyyy} {hh}:{ii}:{ss} {tz}")
├─{mm}-{dd}-{yyyy} {hh}:{ii}:{ss} ("{mm}-{dd}-{yyyy} {hh}:{ii}:{ss}")
├─{mm}-{dd}-{yyyy} ("{mm}-{dd}-{yyyy}")
├─{mm}/{dd}/{yyyy} {hh}:{ii}:{ss} {tz} ("{mm}/{dd}/{yyyy} {hh}:{ii}:{ss} {tz}")
├─{mm}/{dd}/{yyyy} {hh}:{ii}:{ss} ("{mm}/{dd}/{yyyy} {hh}:{ii}:{ss}")
├─{mm}/{dd}/{yyyy} ("{mm}/{dd}/{yyyy}")
├─{yy}.{mm}.{dd} {hh}:{ii}:{ss} {tz} ("{yy}.{mm}.{dd} {hh}:{ii}:{ss} {tz}")
├─{yy}.{mm}.{dd} {hh}:{ii}:{ss} ("{yy}.{mm}.{dd} {hh}:{ii}:{ss}")
├─{yy}.{mm}.{dd} ("{yy}.{mm}.{dd}")
├─{yy}-{mm}-{dd} {hh}:{ii}:{ss} {tz} ("{yy}-{mm}-{dd} {hh}:{ii}:{ss} {tz}")
├─{yy}-{mm}-{dd} {hh}:{ii}:{ss} ("{yy}-{mm}-{dd} {hh}:{ii}:{ss}")
├─{yy}-{mm}-{dd} ("{yy}-{mm}-{dd}")
├─{yy}/{mm}/{dd} {hh}:{ii}:{ss} {tz} ("{yy}/{mm}/{dd} {hh}:{ii}:{ss} {tz}")
├─{yy}/{mm}/{dd} {hh}:{ii}:{ss} ("{yy}/{mm}/{dd} {hh}:{ii}:{ss}")
├─{yy}/{mm}/{dd} ("{yy}/{mm}/{dd}")
├─{dd}.{mm}.{yy} {hh}:{ii}:{ss} {tz} ("{dd}.{mm}.{yy} {hh}:{ii}:{ss} {tz}")
├─{dd}.{mm}.{yy} {hh}:{ii}:{ss} ("{dd}.{mm}.{yy} {hh}:{ii}:{ss}")
├─{dd}.{mm}.{yy} ("{dd}.{mm}.{yy}")
├─{dd}-{mm}-{yy} {hh}:{ii}:{ss} {tz} ("{dd}-{mm}-{yy} {hh}:{ii}:{ss} {tz}")
├─{dd}-{mm}-{yy} {hh}:{ii}:{ss} ("{dd}-{mm}-{yy} {hh}:{ii}:{ss}")
├─{dd}-{mm}-{yy} ("{dd}-{mm}-{yy}")
├─{dd}/{mm}/{yy} {hh}:{ii}:{ss} {tz} ("{dd}/{mm}/{yy} {hh}:{ii}:{ss} {tz}")
├─{dd}/{mm}/{yy} {hh}:{ii}:{ss} ("{dd}/{mm}/{yy} {hh}:{ii}:{ss}")
├─{dd}/{mm}/{yy} ("{dd}/{mm}/{yy}")
├─{mm}.{dd}.{yy} {hh}:{ii}:{ss} {tz} ("{mm}.{dd}.{yy} {hh}:{ii}:{ss} {tz}")
├─{mm}.{dd}.{yy} {hh}:{ii}:{ss} ("{mm}.{dd}.{yy} {hh}:{ii}:{ss}")
├─{mm}.{dd}.{yy} ("{mm}.{dd}.{yy}")
├─{mm}-{dd}-{yy} {hh}:{ii}:{ss} {tz} ("{mm}-{dd}-{yy} {hh}:{ii}:{ss} {tz}")
├─{mm}-{dd}-{yy} {hh}:{ii}:{ss} ("{mm}-{dd}-{yy} {hh}:{ii}:{ss}")
├─{mm}-{dd}-{yy} ("{mm}-{dd}-{yy}")
├─{mm}/{dd}/{yy} {hh}:{ii}:{ss} {tz} ("{mm}/{dd}/{yy} {hh}:{ii}:{ss} {tz}")
├─{mm}/{dd}/{yy} {hh}:{ii}:{ss} ("{mm}/{dd}/{yy} {hh}:{ii}:{ss}")
├─{mm}/{dd}/{yy} ("{mm}/{dd}/{yy}")
├─{yyyy}年{m}月{d}日 {hh}時{ii}分{ss}秒 ("{yyyy}年{m}月{d}日 {hh}時{ii}分{ss}秒")
├─{yyyy}年{m}月{d}日 {hh}:{ii}:{ss} {tz} ("{yyyy}年{m}月{d}日 {hh}:{ii}:{ss} {tz}")
├─{yyyy}年{m}月{d}日 ("{yyyy}年{m}月{d}日")
├─{yy}年{m}月{d}日 {hh}時{ii}分{ss}秒 ("{yy}年{m}月{d}日 {hh}時{ii}分{ss}秒")
├─{yy}年{m}月{d}日 {hh}:{ii}:{ss} {tz} ("{yy}年{m}月{d}日 {hh}:{ii}:{ss} {tz}")
├─{yy}年{m}月{d}日 ("{yy}年{m}月{d}日")
├─{yyyy}년 {m}월 {d}일 {hh}시 {ii}분 {ss}초 ("{yyyy}년 {m}월 {d}일 {hh}시 {ii}분 {ss}초")
├─{yyyy}년 {m}월 {d}일 {hh}:{ii}:{ss} {tz} ("{yyyy}년 {m}월 {d}일 {hh}:{ii}:{ss} {tz}")
├─{yyyy}년 {m}월 {d}일 ("{yyyy}년 {m}월 {d}일")
├─{yy}년 {m}월 {d}일 {hh}시 {ii}분 {ss}초 ("{yy}년 {m}월 {d}일 {hh}시 {ii}분 {ss}초")
├─{yy}년 {m}월 {d}일 {hh}:{ii}:{ss} {tz} ("{yy}년 {m}월 {d}일 {hh}:{ii}:{ss} {tz}")
├─{yy}년 {m}월 {d}일 ("{yy}년 {m}월 {d}일")
├─{yyyy}-{mm}-{dd}T{hh}:{ii}:{ss}{t:z} ("{yyyy}-{mm}-{dd}T{hh}:{ii}:{ss}{t:z}")
├─{d}. {m}. {yyyy} ("{d}. {m}. {yyyy}")
└─…其他
```

__*佔位符 – 解釋 – 基於 2024-04-30T18:27:49+08:00 的範例。*__<br />
`{yyyy}` – 年份 – 例如，2024。<br />
`{yy}` – 縮寫年份 – 例如，24。<br />
`{Mon}` – 月份的縮寫名稱（英文） – 例如，Apr。<br />
`{mm}` – 帶前導零的月份 – 例如，04。<br />
`{m}` – 月份 – 例如，4。<br />
`{Day}` – 星期幾的縮寫名稱（英文） – 例如，Tue。<br />
`{dd}` – 帶前導零的日 – 例如，30。<br />
`{d}` – 日 – 例如，30。<br />
`{hh}` – 帶前導零的小時（使用 24 小時制） – 例如，18。<br />
`{h}` – 小時（使用 24 小時制） – 例如，18。<br />
`{ii}` – 帶前導零的分鐘 – 例如，27。<br />
`{i}` – 分鐘 – 例如，27。<br />
`{ss}` – 帶前導零的秒 – 例如，49。<br />
`{s}` – 秒 – 例如，49。<br />
`{tz}` – 時區（不含冒號） – 例如，+0800。<br />
`{t:z}` – 時區（附冒號） – 例如，+08:00。

##### 「ipaddr」 `[string]`
- 應從哪裡取得連線請求的 IP 位址？對 Cloudflare 等服務有用。 預設值 = REMOTE_ADDR。 警告：除非您了解這樣做的後果，否則請勿變更此項！

```
ipaddr
├─HTTP_INCAP_CLIENT_IP ("HTTP_INCAP_CLIENT_IP (Incapsula)")
├─HTTP_CF_CONNECTING_IP ("HTTP_CF_CONNECTING_IP (Cloudflare)")
├─CF-Connecting-IP ("CF-Connecting-IP (Cloudflare)")
├─HTTP_X_FORWARDED_FOR ("HTTP_X_FORWARDED_FOR (Cloudbric)")
├─X-Forwarded-For ("X-Forwarded-For (Squid)")
├─Forwarded ("Forwarded")
├─REMOTE_ADDR ("REMOTE_ADDR (預設)")
└─…其他
```

另請參閱：
- [NGINX Reverse Proxy](https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/)
- [Squid forwarded_for configuration directive](https://www.squid-cache.org/Doc/config/forwarded_for/)
- [Forwarded - HTTP \| MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Forwarded)

##### 「http_response_header_code」 `[int]`
- 阻止請求時，CIDRAM 應傳送哪個 HTTP 狀態訊息？

```
http_response_header_code───[預設]─[法律]─[禁止]
├─200 ("200 OK（正常）"): 健壯性最低，但對使用者最友善。
│ 自動化請求很可能會將此回應視為請求已成功。
│ 建議用於未被阻止的請求。
├─403 ("403 Forbidden（禁止存取）"): 健壯性較高，但對使用者不那麼友善。
│ 在大多數常規情況下建議使用。
├─410 ("410 Gone（已不存在）"): 可能給解決假陽性帶來問題，因為某些瀏覽器會快取此狀態訊息，即使已被解除阻止也不會再傳送後續請求。
│ 在某些情況下，對於某些類型的流量，這可能是最可取的選擇。
├─418 ("418 I'm a teapot（我是一個茶壺）"): 引用一個愚人節玩笑（見 <a
│ href="https://tools.ietf.org/html/rfc2324" dir="ltr" hreflang="en-US"
│ rel="noopener noreferrer external" target="_blank">RFC 2324</a>）。
│ 任何用戶端、機器人、瀏覽器或其他實體都不太可能理解它。
│ 此狀態為娛樂和方便而提供，但通常不建議使用。
├─451 ("451 Unavailable For Legal Reasons（因法律原因不可用）"): 建議在主要出於法律原因而阻止請求時使用。
│ 不建議在其他情況下使用。
└─503 ("503 Service Unavailable（服務不可用）"): 健壯性最高，但對使用者最不友善。
  建議在受到攻擊或處理極其持久的有害流量時使用。
```

__1.__ 當「靜默模式」生效時，將使用由 `general➡silent_mode_response_header_code` 定義的 HTTP 狀態訊息（此選項具有最高優先順序）。

__2.__ 當請求實體因超出違規限制而被禁止時，將使用「禁止」的 HTTP 狀態訊息。

__3.__ 當由於速率限制而阻止時，將使用 429；當由於資源衝突而阻止時，將使用由 `signatures➡conflict_response` 定義的 HTTP 狀態訊息（在此上下文中，速率限制和資源衝突具有同等優先順序）。

__4.__ 當由於設定了「HTTP 狀態碼覆寫」的輔助規則而被阻止時，將使用該 HTTP 狀態碼覆寫。

__5.__ 當由於法律原因而被阻止時（即由於使用了「法律」簡寫詞的自訂特徵碼而被阻止時），將使用「法律」的 HTTP 狀態訊息。

__6.__ 對於所有其他被阻止的請求，將使用「預設」的 HTTP 狀態訊息（此選項具有最低優先順序）。

##### 「silent_mode」 `[string]`
- CIDRAM 是否應將已阻止的存取嘗試靜默重定向，而不是顯示「存取被拒絕」頁面？ 如是，請指定將已阻止的存取嘗試重定向到的位置。 如否，請將此變數留空。

##### 「silent_mode_response_header_code」 `[int]`
- 靜默重定向已阻止的存取嘗試時，CIDRAM 應傳送哪個 HTTP 狀態訊息？

```
silent_mode_response_header_code
├─301 ("301 Moved Permanently（永久移動）"): 告知用戶端該重定向是永久性的，且重定向所使用的請求方法可以與初始請求所使用的請求方法不同。
├─302 ("302 Found（已找到）"): 告知用戶端該重定向是臨時性的，且重定向所使用的請求方法可以與初始請求所使用的請求方法不同。
├─307 ("307 Temporary Redirect（臨時重定向）"): 告知用戶端該重定向是臨時性的，且重定向所使用的請求方法不得與初始請求所使用的請求方法不同。
└─308 ("308 Permanent Redirect（永久重定向）"): 告知用戶端該重定向是永久性的，且重定向所使用的請求方法不得與初始請求所使用的請求方法不同。
```

無論我們如何指示用戶端，重要的是要記住，我們最終無法控制用戶端選擇做什麼，而且無法保證用戶端會遵守我們的指示。

##### 「lang」 `[string]`
- 指定 CIDRAM 的預設語言。

```
lang
├─af ("Afrikaans")
├─ar ("العربية")
├─bg ("Български")
├─bn ("বাংলা")
├─bs ("Bosanski")
├─ca ("Català")
├─cs ("Čeština")
├─de ("Deutsch")
├─en ("English (AU/GB/NZ)")
├─en-CA ("English (CA)")
├─en-US ("English (US)")
├─es ("Español")
├─fa ("فارسی")
├─fr ("Français (FR)")
├─fr-CA ("Français (CA)")
├─gl ("Galego")
├─gu ("ગુજરાતી")
├─he ("עברית")
├─hi ("हिंदी")
├─hr ("Hrvatski")
├─id ("Bahasa Indonesia")
├─it ("Italiano")
├─ja ("日本語")
├─ko ("한국어")
├─lv ("Latviešu")
├─ml ("മലയാളം")
├─mr ("मराठी")
├─ms ("Bahasa Melayu")
├─nl ("Nederlands")
├─no ("Norsk")
├─pa ("ਪੰਜਾਬੀ")
├─pl ("Polski")
├─pt-BR ("Português (Brasil)")
├─pt-PT ("Português (Europeu)")
├─ro ("Română")
├─ru ("Русский")
├─sv ("Svenska")
├─sr ("Српски")
├─ta ("தமிழ்")
├─th ("ภาษาไทย")
├─tr ("Türkçe")
├─uk ("Українська")
├─ur ("اردو")
├─vi ("Tiếng Việt")
├─zh-Hans ("中文（简体）")
└─zh-Hant ("中文（傳統）")
```

##### 「lang_override」 `[bool]`
- 盡可能根據 HTTP_ACCEPT_LANGUAGE 進行在地化？ True（真） = 是【預設】； False（假） = 否。

##### 「numbers」 `[string]`
- 您希望如何顯示數字？請選擇在您看來最正確的範例。

```
numbers
├─Arabic-1 ("١٢٣٤٥٦٧٫٨٩")
├─Arabic-2 ("١٬٢٣٤٬٥٦٧٫٨٩")
├─Arabic-3 ("۱٬۲۳۴٬۵۶۷٫۸۹")
├─Arabic-4 ("۱۲٬۳۴٬۵۶۷٫۸۹")
├─Armenian ("Ճ̅Ի̅Գ̅ՏՇԿԷ")
├─Base-12 ("4b6547.a8")
├─Base-16 ("12d687.e3")
├─Bengali-1 ("১২,৩৪,৫৬৭.৮৯")
├─Burmese-1 ("၁၂၃၄၅၆၇.၈၉")
├─China-1 ("123,4567.89")
├─Chinese-Simplified ("一百二十三万四千五百六十七点八九")
├─Chinese-Simplified-Financial ("壹佰贰拾叁萬肆仟伍佰陆拾柒点捌玖")
├─Chinese-Traditional ("一百二十三萬四千五百六十七點八九")
├─Chinese-Traditional-Financial ("壹佰貳拾叄萬肆仟伍佰陸拾柒點捌玖")
├─Fullwidth ("１２３４５６７.８９")
├─Geez ("፻፳፫፼፵፭፻፷፯")
├─Hebrew ("א׳׳ב׳קג׳יד׳ךסז")
├─India-1 ("12,34,567.89")
├─India-2 ("१२,३४,५६७.८९")
├─India-3 ("૧૨,૩૪,૫૬૭.૮૯")
├─India-4 ("੧੨,੩੪,੫੬੭.੮੯")
├─India-5 ("೧೨,೩೪,೫೬೭.೮೯")
├─India-6 ("౧౨,౩౪,౫౬౭.౮౯")
├─Japanese ("百万二十万三万四千五百六十七・八九分")
├─Javanese ("꧑꧒꧓꧔꧕꧖꧗.꧘꧙")
├─Khmer-1 ("១.២៣៤.៥៦៧,៨៩")
├─Lao-1 ("໑໒໓໔໕໖໗.໘໙")
├─Latin-1 ("1,234,567.89")
├─Latin-2 ("1 234 567.89")
├─Latin-3 ("1.234.567,89")
├─Latin-4 ("1 234 567,89")
├─Latin-5 ("1,234,567·89")
├─Mayan ("𝋧𝋮𝋦𝋨𝋧.𝋱𝋰")
├─Mongolian ("᠑᠒᠓᠔᠕᠖᠗.᠘᠙")
├─NoSep-1 ("1234567.89")
├─NoSep-2 ("1234567,89")
├─Odia ("୧୨୩୪୫୬୭.୮୯")
├─Roman ("M̅C̅C̅X̅X̅X̅I̅V̅DLXVII")
├─SDN-Dwiggins ("4E6,547;X8")
├─SDN-Pitman ("4↋6,547;↊8")
├─Tamil ("௲௲௨௱௲௩௰௲௪௲௫௱௬௰௭")
├─Thai-1 ("๑,๒๓๔,๕๖๗.๘๙")
├─Thai-2 ("๑๒๓๔๕๖๗.๘๙")
└─Tibetan ("༡༢༣༤༥༦༧.༨༩")
```

##### 「emailaddr」 `[string]`
- 如果您願意，可以在此提供一個電子郵件地址，以便在使用者被阻止時向其顯示，作為使用者遭到誤阻止時可用的支援與/或協助聯絡方式。 警告：您在此提供的任何電子郵件地址都幾乎必然會被垃圾郵件機器人和爬蟲擷取。 如果您選擇在此提供地址，強烈建議使用一次性地址，或使用不介意接收垃圾郵件的地址（也就是說，不建議使用您的主要個人或企業電子郵件地址）。

##### 「emailaddr_display_style」 `[string]`
- 您希望以何種方式向使用者顯示電子郵件地址？

```
emailaddr_display_style
├─default ("可點擊的連結")
└─noclick ("不可點擊的文字")
```

##### 「default_dns」 `[string]`
- 用於主機名稱查詢的 DNS 伺服器列表。 警告：除非您了解這樣做的後果，否則請勿變更此項！

__常見問題。__ *<a href="https://github.com/CIDRAM/Docs/blob/master/readme.zh-Hant.md#user-content-WHAT_CAN_I_USE_FOR_DEFAULT_DNS" hreflang="zh-Hant">在「default_dns」中我可以使用什麼？</a>*

##### 「default_algo」 `[string]`
- 定義今後所有密碼和工作階段要使用的演算法。

```
default_algo
├─PASSWORD_DEFAULT ("PASSWORD_DEFAULT")
├─PASSWORD_BCRYPT ("PASSWORD_BCRYPT")
├─PASSWORD_ARGON2I ("PASSWORD_ARGON2I")
└─PASSWORD_ARGON2ID ("PASSWORD_ARGON2ID (PHP >= 7.3.0)")
```

##### 「statistics」 `[string]`
- 控制要追蹤的統計資訊。

```
statistics───[IPv4]─[IPv6]─[其他]
├─Blocked ("已阻止的請求")
├─Banned ("已禁止的請求")
├─Passed ("已通過的請求")
├─ReportOK ("已向外部 API 檢舉的請求 – OK")
└─ReportFailed ("已向外部 API 檢舉的請求 – 失敗")
```

注意：是否為輔助規則追蹤統計資訊，可在輔助規則頁面進行控制。

##### 「statistics_captchas」 `[string]`
- 控制要追蹤的驗證碼統計資訊。

```
statistics_captchas───[失敗]─[通過]─[已送達]
├─HCaptcha ("hCaptcha")
├─FriendlyCaptcha ("Friendly Captcha")
└─CloudflareTurnstile ("Cloudflare Turnstile")
```

注意：是否為輔助規則追蹤統計資訊，可在輔助規則頁面進行控制。

##### 「force_hostname_lookup」 `[bool]`
- 強制進行主機名稱查詢？ True（真） = 是； False（假） = 否【預設】。 主機名稱查詢通常以「按需」方式執行，但可以對所有請求強制進行。 這樣做可能有助於在日誌檔案中提供更詳細的資訊，但也可能對效能產生輕微的負面影響。

##### 「allow_gethostbyaddr_lookup」 `[bool]`
- 當 UDP 不可用時，是否允許 gethostbyaddr 查詢？ True（真） = 是【預設】； False（假） = 否。

注意：IPv6 查詢在某些 32 位元系統上可能無法正常運作。

##### 「disabled_channels」 `[string]`
- 這可用於阻止 CIDRAM 在傳送請求時使用特定通道（例如，在更新時、在取得元件中繼資料時等）。

```
disabled_channels
├─GitHub ("<span class="origin bgHRdBl">US</span> GitHub")
├─BitBucket ("<span class="origin bgHRdBl">US</span> BitBucket")
├─Codeberg ("<span class="origin bgVBkRd fgYlw">DE</span> Codeberg")
└─GoogleDNS ("<span class="origin bgHRdBl">US</span> GoogleDNS")
```

##### 「request_proxy」 `[string]`
- 如果您希望透過代理傳送出站請求，請在此處指定該代理。 否則，請留空。

##### 「request_proxyauth」 `[string]`
- 如果透過代理傳送出站請求，且該代理需要使用者名稱和密碼，請在此處指定該使用者名稱和密碼（例如，`user:pass`）。 否則，請留空。

##### 「default_timeout」 `[int]`
- 用於外部請求的預設逾時？ 預設 = 12 秒。

##### 「sensitive」 `[string]`
- 視為敏感頁面的路徑列表。 需要時，將根據重建的 URI 檢查所列舉的每個路徑。 以正斜線開頭的路徑將被視為字面值，並從請求的路徑部分開始匹配。 否則，以非字母數字字元開頭、以相同字元（或該字元加上可選的「i」旗標）結束的路徑將被視為正規表示式。 任何其他類型的路徑將被視為字面值，可匹配 URI 的任何部分。 一個路徑是否被視為敏感頁面，可能會影響某些模組的行為方式，但除此之外不會產生任何其他影響。

##### 「email_notification_address」 `[string]`
- 如果您選擇透過電子郵件接收 CIDRAM 的通知（例如，當特定的輔助規則被觸發時），可以在此指定這些通知的收件者位址。

##### 「email_notification_name」 `[string]`
- 如果您選擇透過電子郵件接收 CIDRAM 的通知（例如，當特定的輔助規則被觸發時），可以在此指定這些通知的收件者姓名。

##### 「email_notification_when」 `[string]`
- 通知產生後何時傳送。

```
email_notification_when
├─Immediately ("立即。")
├─After24Hours ("24 小時後合併在一起（或在手動觸發時，例如透過 cron）。")
└─ManuallyOnly ("僅在手動觸發時（例如透過 cron）。")
```

#### 「components」 （類別）
CIDRAM 所使用元件的啟用與停用設定。 通常由更新頁面填入，但也可以在此管理，以便進行更精細的控制，以及管理更新頁面無法識別的自訂元件。

##### 「ipv4」 `[string]`
- IPv4 特徵碼檔案。

##### 「ipv6」 `[string]`
- IPv6 特徵碼檔案。

##### 「modules」 `[string]`
- 模組。

##### 「imports」 `[string]`
- 匯入。 通常用於向 CIDRAM 提供元件的設定資訊。

##### 「events」 `[string]`
- 事件處理常式。 通常用於修改 CIDRAM 內部的行為方式，或提供附加功能。

#### 「logging」 （類別）
與日誌相關的設定（不包含其他類別已涵蓋的內容）。

##### 「standard_log」 `[string]`
- 用於記錄所有被阻止的存取嘗試的人類可讀檔案。 請指定一個檔案名稱，或留空以停用。

有用提示：您可以使用時間格式佔位符，將日期/時間資訊附加到日誌檔案名稱中。 可用的時間格式佔位符顯示在 <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a> 處。

##### 「apache_style_log」 `[string]`
- 用於記錄所有被阻止的存取嘗試的 Apache 風格檔案。 請指定一個檔案名稱，或留空以停用。

有用提示：您可以使用時間格式佔位符，將日期/時間資訊附加到日誌檔案名稱中。 可用的時間格式佔位符顯示在 <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a> 處。

##### 「serialised_log」 `[string]`
- 用於記錄所有被阻止的存取嘗試的序列化檔案。 請指定一個檔案名稱，或留空以停用。

有用提示：您可以使用時間格式佔位符，將日期/時間資訊附加到日誌檔案名稱中。 可用的時間格式佔位符顯示在 <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a> 處。

##### 「error_log」 `[string]`
- 用於記錄偵測到的任何非致命錯誤的檔案。 請指定一個檔案名稱，或留空以停用。

有用提示：您可以使用時間格式佔位符，將日期/時間資訊附加到日誌檔案名稱中。 可用的時間格式佔位符顯示在 <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a> 處。

##### 「outbound_request_log」 `[string]`
- 用於記錄任何出站請求結果的檔案。 請指定一個檔案名稱，或留空以停用。

有用提示：您可以使用時間格式佔位符，將日期/時間資訊附加到日誌檔案名稱中。 可用的時間格式佔位符顯示在 <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a> 處。

##### 「report_log」 `[string]`
- 用於記錄傳送至外部 API 的任何報告的檔案。 請指定一個檔案名稱，或留空以停用。

有用提示：您可以使用時間格式佔位符，將日期/時間資訊附加到日誌檔案名稱中。 可用的時間格式佔位符顯示在 <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a> 處。

##### 「truncate」 `[string]`
- 當日誌檔案達到一定大小時是否截斷？ 該值為日誌檔案在被截斷前允許增長到的最大大小，單位為 B/KB/MB/GB/TB。 預設值 0KB 會停用截斷（日誌檔案可以無限增長）。 注意：適用於單個日誌檔案！ 日誌檔案的大小不合併計算。

##### 「log_rotation_limit」 `[int]`
- 日誌輪替限制了任意時刻允許存在的日誌檔案數量。 當建立新的日誌檔案時，如果日誌檔案總數超過指定的限制，將執行指定的操作。 您可以在此處指定所需的限制。 值為 0 將停用日誌輪替。

##### 「log_rotation_action」 `[string]`
- 日誌輪替限制了任意時刻允許存在的日誌檔案數量。 當建立新的日誌檔案時，如果日誌檔案總數超過指定的限制，將執行指定的操作。 您可以在此處指定所需的操作。

```
log_rotation_action
├─Delete ("刪除最舊的日誌檔案，直到不再超出限制。")
└─Archive ("先封存，然後刪除最舊的日誌檔案，直到不再超出限制。")
```

##### 「log_banned_ips」 `[bool]`
- 是否將被禁止的 IP 所發起的已阻止請求記入日誌？ True（真） = 是【預設】； False（假） = 否。

##### 「log_sanitisation」 `[bool]`
- 使用前端日誌頁面檢視日誌資料時，CIDRAM 會在顯示之前對日誌資料進行清理，以保護使用者免受日誌資料可能包含的 XSS 攻擊及其他潛在威脅。 但預設情況下，記錄日誌期間不會進行清理。 這是為了確保日誌資料準確保留，以便未來可能需要的啟發式或鑑識分析。 如果使用者使用不執行自身清理流程的外部工具讀取日誌資料，就可能會受到 XSS 攻擊。 如有必要，可以使用此設定指令變更預設行為。 True（真） = 記錄日誌時清理資料（資料保留不夠準確，但 XSS 風險較低）。 False（假） = 記錄日誌時不清理資料（資料保留更準確，但 XSS 風險較高）【預設】。

#### 「frontend」 （類別）
前端配置。

##### 「frontend_log」 `[string]`
- 用於記錄前端登入嘗試的檔案。 請指定一個檔案名稱，或留空以停用。

有用提示：您可以使用時間格式佔位符，將日期/時間資訊附加到日誌檔案名稱中。 可用的時間格式佔位符顯示在 <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a> 處。

##### 「signatures_update_event_log」 `[string]`
- 用於記錄透過前端更新特徵碼的事件的檔案。 請指定一個檔案名稱，或留空以停用。

有用提示：您可以使用時間格式佔位符，將日期/時間資訊附加到日誌檔案名稱中。 可用的時間格式佔位符顯示在 <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a> 處。

##### 「max_login_attempts」 `[int]`
- 前端登入嘗試的最大次數。 預設 = 5。

##### 「theme」 `[string]`
- 用於前端的主題。

```
theme
├─default ("Default")
├─bluemetal ("Blue Metal")
├─fullmoon ("Full Moon")
├─moss ("Moss")
├─primer ("Primer")
├─primerdark ("Primer Dark")
├─rbi ("Red-Blue Inverted")
├─slate ("Slate")
└─…其他
```

##### 「theme_mode」 `[string]`
- 用於前端主題的模式。

```
theme_mode
├─normal ("正常")
└─inverted ("反向")
```

##### 「magnification」 `[float]`
- 字型放大。 預設 = 1。

##### 「custom_header」 `[string]`
- 在所有前端頁面的最開頭以 HTML 形式插入。 如果您想在所有此類頁面中包含網站標誌、個人化頁首、指令碼或類似內容，這會很有用。

##### 「custom_footer」 `[string]`
- 在所有前端頁面的最底部以 HTML 形式插入。 如果您想在所有此類頁面中包含法律聲明、聯絡連結、業務資訊或類似內容，這會很有用。

##### 「remotes」 `[string]`
- 更新器用於取得元件中繼資料的位址列表。 在升級到新的大版本或取得新的更新來源時，可能需要調整此項；但在正常情況下，應保持原樣。

##### 「enable_two_factor」 `[bool]`
- 此指令決定是否對前端帳戶使用 2FA。

#### 「signatures」 （類別）
特徵碼、特徵碼檔案、模組等的設定。

##### 「shorthand」 `[string]`
- 當請求與使用給定簡寫詞的特徵碼匹配時，控制如何處理請求。

```
shorthand───[阻止它。]─[剖析它。]─[被阻止時抑制輸出模板。]
├─Attacks ("攻擊")
├─Bogon ("⁰ Bogon IP")
├─Cloud ("雲端服務")
├─Generic ("通用")
├─Legal ("¹ 法律")
├─Malware ("惡意軟體")
├─Proxy ("² 代理")
├─Spam ("垃圾郵件")
├─Banned ("³ 禁止")
├─BadIP ("³ 無效的 IP")
├─RL ("³ 速率受限")
├─Conflict ("³ 衝突")
└─Other ("⁴ 其他")
```

__0.__ 如果您的網站需要透過 LAN 或 localhost 存取，請勿阻止此項。 否則，您可以阻止此項。

__1.__ 預設特徵碼檔案均不使用此項，但某些使用者可能會覺得它有用，因此仍然受支援。

__2.__ 如果您需要使用者能夠透過代理存取您的網站，請勿阻止此項。 否則，您可以阻止此項。

__3.__ 不支援直接在特徵碼中使用，但在特定情況下可以透過其他方式呼叫。

__4.__ 指簡寫詞完全未被使用或未被 CIDRAM 識別的情形。

__5.__ __每個特徵碼只能使用一個。__ 一個特徵碼可以呼叫多個分類，但只能使用一個簡寫詞。 可能有多個簡寫詞都適用，但由於只能使用一個，我們會盡量始終只使用最合適的那一個。

__6.__ __優先順序。__ 已選取的選項始終優先於未選取的選項。 例如，如果同時涉及多個簡寫詞，但其中只有一個被設定為阻止，則請求仍會被阻止。

__7.__ __人類端點與雲端服務。__ 「雲端服務」可能指虛擬主機提供商、伺服器農場、資料中心，或其他類似的服務提供商。 「人類端點」指人類存取網際網路的方式，例如透過網際網路服務提供者。 一個網路通常只提供其中之一，但有時可能兩者兼有。 我們力求絕不將可能的人類端點識別為雲端服務。 因此，如果一個雲端服務的範圍與已知的人類端點共享，它就可能被識別為其他類別。 反過來，對於範圍不與任何已知人類端點共享的雲端服務，我們則力求始終將其識別為雲端服務。 因此，一個被明確識別為雲端服務的請求，其範圍很可能不與任何已知的人類端點共享。 同理，一個因攻擊或垃圾郵件而被明確識別的請求，則很可能確實與人類端點共享範圍。 然而，網際網路不斷變化，網路的用途會隨時間改變，IP 範圍也經常被買賣，因此請對假陽性保持警覺。

##### 「default_tracktime」 `[string]`
- IP 位址應被追蹤的時長。 預設值 = 7d0°0′0″（1 週）。

##### 「infraction_limit」 `[int]`
- 在某個 IP 被 IP 追蹤禁止之前，允許其累積的最大違規次數。 預設值 = 10。

##### 「tracking_override」 `[bool]`
- 是否允許模組覆寫追蹤選項？ True（真） = 是【預設】； False（假） = 否。

##### 「conflict_response」 `[int]`
- 當同時嘗試存取相同資源的次數過多時（例如，同時向同一台主機上的多個 PHP 處理程序發出針對相同資源的請求），其中一些嘗試可能會失敗。 在這種罕見且不太可能發生的情況下，如果它影響到特徵碼檔案或模組，CIDRAM 可能無法對該請求做出有效的判斷。 如果發生這種情況，應該阻止該請求嗎？ CIDRAM 又應該傳送哪個 HTTP 狀態訊息？

```
conflict_response
├─0 ("不阻止該請求。"): 如果您希望僅在確定請求為惡意時才阻止，或希望盡量減少假陽性（代價是偶爾會有不必要的流量通過），請選擇此項。
│ 如果您希望在無法確定請求為良性時阻止，或希望採取更嚴格的阻止策略（代價是偶爾出現假陽性），請選擇其他可用選項之一。
├─409 ("409 Conflict（衝突）"): 建議用於資源衝突（例如合併衝突、檔案存取衝突等）。
│ 不建議在其他情況下使用。
└─429 ("429 Too Many Requests（請求過多）"): 建議用於速率限制、處理 DDoS 攻擊以及泛洪防護。
  不建議在其他情況下使用。
```

#### 「verification」 （類別）
請求來源驗證設定。

##### 「search_engines」 `[string]`
- 用於驗證來自搜尋引擎的請求的控制項。

```
search_engines───[嘗試驗證？]─[阻止陰性？]─[阻止未經證實的請求？]─[允許單次命中繞過？]─[取消追蹤陽性？]
├─Amazonbot ("Amazonbot")
├─Applebot ("Applebot")
├─Baidu ("* Baiduspider/百度")
├─Bingbot ("* Bingbot")
├─DuckDuckBot ("* DuckDuckBot")
├─Googlebot ("* Googlebot")
├─MojeekBot ("MojeekBot")
├─PetalBot ("* PetalBot")
├─Qwantify ("Qwantify/Bleriot")
├─SeznamBot ("SeznamBot")
├─Sogou ("* Sogou/搜狗")
├─Yahoo ("Yahoo/Slurp")
├─Yandex ("* Yandex/Яндекс")
└─YoudaoBot ("YoudaoBot")
```

__什麼是「陽性」和「陰性」？__ 在驗證請求所提供的身份時，成功的結果可以描述為「陽性」或「陰性」。 如果所提供的身份被確認為真實身份，就描述為「陽性」；如果所提供的身份被證實為偽造，就描述為「陰性」。 但是，不成功的結果（例如驗證失敗，或無法確定所提供身份的真實性）不會被描述為「陽性」或「陰性」，而只是描述為「未驗證」。 當沒有嘗試驗證請求所提供的身份時，該請求同樣會被描述為「未驗證」。 這些術語僅在請求所提供的身份可識別、從而可以進行驗證的情況下才有意義。 如果所提供的身份與上述選項不匹配，或者根本沒有提供身份，則上述選項便不再相關。<br /><br />__什麼是「單次命中繞過」？__ 在某些情況下，即使請求已驗證為陽性，仍可能因特徵碼檔案、模組或請求的其他條件而被阻止；此時可能需要使用旁路來避免假陽性。 若某個旁路旨在處理恰好一項違規，則這樣的旁路可以描述為「單次命中繞過」。

* 這個選項在 `bypasses➡used` 下有相應的旁路。 建議確保相應旁路的核取方塊勾選狀態與嘗試驗證此選項的核取方塊相同。

##### 「social_media」 `[string]`
- 用於驗證來自社交媒體平台的請求的控制項。

```
social_media───[嘗試驗證？]─[阻止陰性？]─[阻止未經證實的請求？]─[允許單次命中繞過？]─[取消追蹤陽性？]
├─Embedly ("* Embedly")
├─Facebook ("** Facebook")
├─Pinterest ("* Pinterest")
├─Snapchat ("* Snapchat")
└─Twitterbot ("*!! Twitterbot")
```

__什麼是「陽性」和「陰性」？__ 在驗證請求所提供的身份時，成功的結果可以描述為「陽性」或「陰性」。 如果所提供的身份被確認為真實身份，就描述為「陽性」；如果所提供的身份被證實為偽造，就描述為「陰性」。 但是，不成功的結果（例如驗證失敗，或無法確定所提供身份的真實性）不會被描述為「陽性」或「陰性」，而只是描述為「未驗證」。 當沒有嘗試驗證請求所提供的身份時，該請求同樣會被描述為「未驗證」。 這些術語僅在請求所提供的身份可識別、從而可以進行驗證的情況下才有意義。 如果所提供的身份與上述選項不匹配，或者根本沒有提供身份，則上述選項便不再相關。<br /><br />__什麼是「單次命中繞過」？__ 在某些情況下，即使請求已驗證為陽性，仍可能因特徵碼檔案、模組或請求的其他條件而被阻止；此時可能需要使用旁路來避免假陽性。 若某個旁路旨在處理恰好一項違規，則這樣的旁路可以描述為「單次命中繞過」。

* 這個選項在 `bypasses➡used` 下有相應的旁路。 建議確保相應旁路的核取方塊勾選狀態與嘗試驗證此選項的核取方塊相同。

** 需要 ASN 查詢功能（例如，透過 BGPView、IP-API、IP2Location.io 或 VPNDetection 模組）。

*!! iMessage 導致出現假陽性的可能性很高。

##### 「other」 `[string]`
- 在可能的情況下，用於驗證其他類型請求的控制項。

```
other───[嘗試驗證？]─[阻止陰性？]─[阻止未經證實的請求？]─[允許單次命中繞過？]─[取消追蹤陽性？]
├─AdSense ("AdSense")
├─AmazonAdBot ("* AmazonAdBot")
├─ChatGPT-User ("!! ChatGPT-User")
├─GPTBot ("!! GPTBot")
├─OAI-SearchBot ("!! OAI-SearchBot")
└─UptimeRobot ("UptimeRobot")
```

__什麼是「陽性」和「陰性」？__ 在驗證請求所提供的身份時，成功的結果可以描述為「陽性」或「陰性」。 如果所提供的身份被確認為真實身份，就描述為「陽性」；如果所提供的身份被證實為偽造，就描述為「陰性」。 但是，不成功的結果（例如驗證失敗，或無法確定所提供身份的真實性）不會被描述為「陽性」或「陰性」，而只是描述為「未驗證」。 當沒有嘗試驗證請求所提供的身份時，該請求同樣會被描述為「未驗證」。 這些術語僅在請求所提供的身份可識別、從而可以進行驗證的情況下才有意義。 如果所提供的身份與上述選項不匹配，或者根本沒有提供身份，則上述選項便不再相關。<br /><br />__什麼是「單次命中繞過」？__ 在某些情況下，即使請求已驗證為陽性，仍可能因特徵碼檔案、模組或請求的其他條件而被阻止；此時可能需要使用旁路來避免假陽性。 若某個旁路旨在處理恰好一項違規，則這樣的旁路可以描述為「單次命中繞過」。

* 這個選項在 `bypasses➡used` 下有相應的旁路。 建議確保相應旁路的核取方塊勾選狀態與嘗試驗證此選項的核取方塊相同。

!! 大多數使用者可能希望阻止此類請求，無論它是真實的還是偽造的。 若要實現這一點，請保持「嘗試驗證」未勾選，並勾選「阻止未經證實的請求」。 但是，由於某些使用者可能希望對此類請求進行驗證（以便在阻止陰性請求的同時允許陽性請求），因此此處提供了處理此類請求的選項，而不是透過模組來阻止此類請求。

##### 「adjust」 `[string]`
- 在驗證上下文中調整其他功能的控制項。

```
adjust───[抑制 hCaptcha]─[抑制 Friendly Captcha]─[抑制 Cloudflare Turnstile]
├─Negatives ("已阻止的陰性")
└─NonVerified ("已阻止的未經證實")
```

#### 「captcha」 （類別）
驗證碼的設定（為真人使用者提供在被阻止時重新取得存取權限的途徑）。

##### 「usemode」 `[int]`
- 何時應提供驗證碼？ 您可以在此處為每個受支援的服務提供者指定偏好行為。

```
usemode───[hCaptcha]─[Friendly Captcha]─[Cloudflare Turnstile]
├─0 (從不)
├─1 (僅在被阻止、在特徵碼限制之內且未被禁止時。)
├─2 (僅在被阻止、被專門標記為使用、在特徵碼限制之內且未被禁止時。)
├─3 (僅在特徵碼限制之內且未被禁止時（無論是否被阻止）。)
├─4 (僅在未被阻止時。)
├─5 (僅在未被阻止或被專門標記為使用、在特徵碼限制之內且未被禁止時。)
└─6 (僅在未被阻止時，且僅針對敏感頁面請求。)
```

注意：已列入白名單的請求，以及已驗證且未被阻止的請求，永遠無需完成驗證碼。

另請注意：驗證碼可以提供有用的額外防護層，用於抵禦機器人及各種惡意自動請求，但無法抵禦惡意的人類使用者。

可以透過輔助規則將請求「標記為使用」。

請求是否被視為「敏感」取決於 <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_sensitive">`general➡sensitive`</a>。

「特徵碼限值」由 <a onclick="javascript:toggleconfigNav('captchaRow','captchaShowLink')" href="#config_captcha_signature_limit">`captcha➡signature_limit`</a> 決定。

##### 「nonblocked_status_code」 `[int]`
- 向未被阻止的請求顯示驗證碼時，應使用哪個狀態碼？

```
nonblocked_status_code───[hCaptcha]─[Friendly Captcha]─[Cloudflare Turnstile]
├─200 ("200 OK（正常）"): 健壯性最低，但對使用者最友善。
│ 自動化請求很可能會將此回應視為請求已成功。
│ 建議用於未被阻止的請求。
├─403 ("403 Forbidden（禁止存取）"): 健壯性較高，但對使用者不那麼友善。
│ 在大多數常規情況下建議使用。
├─418 ("418 I'm a teapot（我是一個茶壺）"): 引用一個愚人節玩笑（見 <a
│ href="https://tools.ietf.org/html/rfc2324" dir="ltr" hreflang="en-US"
│ rel="noopener noreferrer external" target="_blank">RFC 2324</a>）。
│ 任何用戶端、機器人、瀏覽器或其他實體都不太可能理解它。
│ 此狀態為娛樂和方便而提供，但通常不建議使用。
├─429 ("429 Too Many Requests（請求過多）"): 建議用於速率限制、處理 DDoS 攻擊以及泛洪防護。
│ 不建議在其他情況下使用。
└─451 ("451 Unavailable For Legal Reasons（因法律原因不可用）"): 建議在主要出於法律原因而阻止請求時使用。
  不建議在其他情況下使用。
```

##### 「api」 `[string]`
- 使用哪個 API？

```
api───[hCaptcha]─[Friendly Captcha]─[Cloudflare Turnstile]
├─v0 ("v0")
├─v1 ("v1")
├─Invisible ("v1 (不可見)")
└─v2 ("v2")
```

##### 「messages」 `[string]`
- 與驗證碼一同顯示的訊息。

```
messages───[hCaptcha]─[Friendly Captcha]─[Cloudflare Turnstile]
├─cookie_warning ("是否顯示 cookie 警告？"): 根據您所在國家/地區的隱私法（例如歐盟的
│ GDPR/DSGVO、巴西的 LGPD 等），這可能是法律上要求的。
└─api_message ("是否顯示 API 訊息？"): 針對所用 API，向使用者顯示如何完成驗證碼的說明。
```

##### 「lockto」 `[string]`
- 將驗證碼鎖定到什麼。

```
lockto───[hCaptcha]─[Friendly Captcha]─[Cloudflare Turnstile]
├─ip ("將驗證碼鎖定到完成驗證碼的使用者的 IP 位址，而不鎖定到實際使用者。"): Cookies 不用於識別使用者。
│ 當因成功完成驗證碼而恢復存取權限時，此權限適用於從同一
│ IP 位址連線的任何使用者。
├─user ("將驗證碼鎖定到完成驗證碼的使用者，但不鎖定到其 IP 位址。"): Cookies 用於識別使用者。
│ 當因成功完成驗證碼而恢復存取權限時，此權限僅適用於完成驗證碼的使用者；只要該使用者的
│ cookie 仍然有效，即使其 IP
│ 位址發生變化，權限也將持續。
└─both ("將驗證碼同時鎖定到完成驗證碼的使用者及其 IP 位址。"): Cookies 用於識別使用者。
  當因成功完成驗證碼而恢復存取權限時，此權限僅適用於完成驗證碼的使用者；如果該使用者的
  IP 位址發生變化，將不再保持有效。
```

##### 「hcaptcha_sitekey」 `[string]`
- 如果要在 CIDRAM 中使用 hCaptcha，請在此輸入一個值。 否則可以忽略此項。

您可以在驗證碼服務的儀表板中找到該值。

另請參閱：
- [HCaptcha Dashboard](https://dashboard.hcaptcha.com/overview)

##### 「hcaptcha_secret」 `[string]`
- 如果要在 CIDRAM 中使用 hCaptcha，請在此輸入一個值。 否則可以忽略此項。

您可以在驗證碼服務的儀表板中找到該值。

另請參閱：
- [HCaptcha Dashboard](https://dashboard.hcaptcha.com/overview)

##### 「friendly_sitekey」 `[string]`
- 如果要在 CIDRAM 中使用 Friendly Captcha，請在此輸入一個值。 否則可以忽略此項。

您可以在驗證碼服務的儀表板中找到該值。

另請參閱：
- [Friendly Captcha Dashboard](https://app.friendlycaptcha.eu/dashboard)

##### 「friendly_apikey」 `[string]`
- 如果要在 CIDRAM 中使用 Friendly Captcha，請在此輸入一個值。 否則可以忽略此項。

您可以在驗證碼服務的儀表板中找到該值。

另請參閱：
- [Friendly Captcha Dashboard](https://app.friendlycaptcha.eu/dashboard)

##### 「turnstile_sitekey」 `[string]`
- 如果要在 CIDRAM 中使用 Cloudflare Turnstile，請在此輸入一個值。 否則可以忽略此項。

您可以在驗證碼服務的儀表板中找到該值。

另請參閱：
- [Cloudflare Dashboard](https://dash.cloudflare.com/)

##### 「turnstile_secret」 `[string]`
- 如果要在 CIDRAM 中使用 Cloudflare Turnstile，請在此輸入一個值。 否則可以忽略此項。

您可以在驗證碼服務的儀表板中找到該值。

另請參閱：
- [Cloudflare Dashboard](https://dash.cloudflare.com/)

##### 「expiry」 `[float]`
- 記住驗證碼執行個體的時長（小時）。 預設值 = 720（1 個月）。

##### 「signature_limit」 `[int]`
- 不再提供驗證碼之前所允許的最大特徵碼數。 預設值 = 1。

##### 「log」 `[string]`
- 是否記錄所有驗證碼嘗試？ 如是，請指定要使用的日誌檔案名稱。 如否，請將此變數留空。

有用提示：您可以使用時間格式佔位符，將日期/時間資訊附加到日誌檔案名稱中。 可用的時間格式佔位符顯示在 <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a> 處。

#### 「legal」 （類別）
法律要求的配置。

##### 「pseudonymise_ip_addresses」 `[bool]`
- 記錄日誌時是否對 IP 位址進行假名化處理？ True（真） = 是【預設】； False（假） = 否。

另請參閱：
- [9.3.5 IP ADDRESS PSEUDONYMISATION](https://github.com/CIDRAM/Docs/blob/master/readme.en.md#935-ip-address-pseudonymisation)

##### 「privacy_policy」 `[string]`
- 要在任何生成的頁面的頁尾中顯示的相關隱私權政策位址。 請指定一個 URL，或留空以停用。

#### 「template_data」 （類別）
模板和主題的設定。

##### 「theme」 `[string]`
- 用於阻止事件和驗證碼請求的主題。

```
theme
├─default ("Default")
├─bluemetal ("Blue Metal")
├─fullmoon ("Full Moon")
├─moss ("Moss")
├─primer ("Primer")
├─primerdark ("Primer Dark")
├─rbi ("Red-Blue Inverted")
├─slate ("Slate")
└─…其他
```

##### 「theme_mode」 `[string]`
- 用於阻止事件和驗證碼請求的主題模式。

```
theme_mode
├─normal ("正常")
└─inverted ("反向")
```

##### 「magnification」 `[float]`
- 字型放大。 預設 = 1。

##### 「css_url」 `[string]`
- 自訂主題的 CSS 檔案 URL。

##### 「block_event_title」 `[string]`
- 為阻止事件顯示的頁面標頭。

```
block_event_title
├─CIDRAM ("CIDRAM")
├─denied ("存取被拒絕！")
└─…其他
```

##### 「captcha_title」 `[string]`
- 為驗證碼請求顯示的頁面標頭。

```
captcha_title
├─CIDRAM ("CIDRAM")
└─…其他
```

##### 「custom_header」 `[string]`
- 在所有「存取被拒絕」頁面的最開頭以 HTML 形式插入。 如果您想在所有此類頁面中包含網站標誌、個人化頁首、指令碼或類似內容，這會很有用。

##### 「custom_footer」 `[string]`
- 在所有「存取被拒絕」頁面的最底部以 HTML 形式插入。 如果您想在所有此類頁面中包含法律聲明、聯絡連結、業務資訊或類似內容，這會很有用。

#### 「rate_limiting」 （類別）
速率限制設定（不建議在一般情況下啟用）。

請記住，與 CIDRAM 的其他所有功能一樣，CIDRAM 的速率限制功能只能套用於 CIDRAM 所接入的頁面和資源。 這通常意味著，除非明確由已接入的 PHP 資源提供，非 PHP 資源不會被涵蓋在內。 如果您能夠使用伺服器模組、cPanel 或其他網路工具來實施速率限制，那麼最好使用這些工具，而不是使用 CIDRAM 的速率限制功能。 另請注意，有決心的使用者可能輕易透過輪換 IP 位址，或切換至 CIDRAM 尚未知悉的代理或 VPN 服務提供者來繞過速率限制；此外，速率限制也可能對合法的終端使用者造成相當大的困擾。 它有時或許是必要的，但通常不宜採用。

##### 「max_bandwidth」 `[string]`
- 在允許週期內，在開始對後續請求實施速率限制之前所允許的最大頻寬量。 值為 0 將停用此類型的速率限制。 預設值 = 0KB。

##### 「max_requests」 `[int]`
- 在允許週期內，在開始對後續請求實施速率限制之前所允許的最大請求數。 值為 0 將停用此類型的速率限制。 預設值 = 0。

##### 「precision_ipv4」 `[int]`
- 追蹤 IPv4 使用情況時使用的精確度。 該值對應 CIDR 區塊大小。 設為 32 可獲得最佳精確度。 預設值 = 32。

##### 「precision_ipv6」 `[int]`
- 追蹤 IPv6 使用情況時使用的精確度。 該值對應 CIDR 區塊大小。 設為 128 可獲得最佳精確度。 預設值 = 128。

##### 「allowance_period」 `[string]`
- 追蹤使用情況的時長。 預設值 = 0°0′0″。

##### 「exceptions」 `[string]`
- 例外（即不應受到速率限制的請求）。 僅在啟用速率限制時有效。

```
exceptions
├─Whitelisted ("已列入白名單的請求")
├─Verified ("經過驗證的搜尋引擎和社交媒體請求")
└─FE ("對 CIDRAM 前端的請求")
```

##### 「segregate」 `[bool]`
- 不同網域名稱和主機的配額應該分開還是共享？ True（真） = 配額將分開。 False（假） = 配額將共享【預設】。

#### 「supplementary_cache_options」 （類別）
補充快取選項。 注意：變更這些值可能會導致您被登出。

##### 「prefix」 `[string]`
- 此處指定的值將前置到所有快取項目的鍵上。 預設值 = 「CIDRAM_」。 當同一台伺服器上存在多個安裝時，這對於使它們的快取彼此隔離會很有用。

##### 「enable_apcu」 `[bool]`
- 指定是否嘗試使用 APCu 進行快取。 預設值 = True。

##### 「enable_memcached」 `[bool]`
- 指定是否嘗試使用 Memcached 進行快取。 預設值 = False。

##### 「enable_redis」 `[bool]`
- 指定是否嘗試使用 Redis 進行快取。 預設值 = False。

##### 「enable_pdo」 `[bool]`
- 指定是否嘗試使用 PDO 進行快取。 預設值 = False。

##### 「memcached_host」 `[string]`
- Memcached 主機值。 預設值 = localhost。

##### 「memcached_port」 `[int]`
- Memcached 連接埠值。 預設值 = 「11211」。

##### 「redis_host」 `[string]`
- Redis 主機值。 預設值 = localhost。

##### 「redis_port」 `[int]`
- Redis 連接埠值。 預設值 = 「6379」。

##### 「redis_timeout」 `[float]`
- Redis 逾時值。 預設值 = 「2.5」。

##### 「redis_database_number」 `[int]`
- Redis 資料庫編號。 預設值 = 0。 注意：在 Redis Cluster 中不能使用 0 以外的值。

##### 「pdo_dsn」 `[string]`
- PDO DSN 值。 預設值 = 「mysql:dbname=cidram;host=localhost;port=3306」。

__常見問題。__ *<a href="https://github.com/CIDRAM/Docs/blob/master/readme.zh-Hant.md#user-content-HOW_TO_USE_PDO" hreflang="zh-Hant">「PDO DSN」是什麼？如何將 PDO 與 CIDRAM 一起使用？</a>*

##### 「pdo_username」 `[string]`
- PDO 使用者名稱。

##### 「pdo_password」 `[string]`
- PDO 密碼。

#### 「bypasses」 （類別）
預設特徵碼旁路設定。

##### 「used」 `[string]`
- 應使用哪些旁路？

```
used
├─AbuseIPDB ("AbuseIPDB")
├─AmazonAdBot ("AmazonAdBot")
├─Baidu ("Baiduspider/百度")
├─Bingbot ("Bingbot")
├─DuckDuckBot ("DuckDuckBot")
├─Embedly ("Embedly")
├─Feedbot ("Feedbot")
├─Feedspot ("Feedspot")
├─GoogleFiber ("Google Fiber")
├─Googlebot ("Googlebot")
├─Jetpack ("Jetpack")
├─PetalBot ("PetalBot")
├─Pinterest ("Pinterest")
├─Redditbot ("Redditbot")
├─Snapchat ("Snapchat")
├─Sogou ("Sogou/搜狗")
├─Yandex ("Yandex/Яндекс")
└─iCloud ("iCloud (iPhone Safari Bypass)")
```

---


### 6. <a name="SECTION6"></a>特徵碼格式

#### 6.0 基本概念（針對特徵碼檔案）

所有 IPv4 特徵碼遵循格式：`xxx.xxx.xxx.xxx/yy [Function] [Param]`。
- `xxx.xxx.xxx.xxx` 表示 CIDR 區塊的起始位址（即區塊中初始 IP 位址的各個八位元組）。
- `yy` 代表 CIDR 區塊大小 [1-32]。
- `[Function]` 指示指令碼如何處理該特徵碼（即應如何看待該特徵碼）。
- `[Param]` 表示 `[Function]` 可能需要的任何附加資訊。

所有 IPv6 特徵碼均遵循以下格式：`xxxx:xxxx:xxxx:xxxx::xxxx/yy [Function] [Param]`。
- `xxxx:xxxx:xxxx:xxxx::xxxx` 表示 CIDR 區塊的起始位址（即區塊中初始 IP 位址的各個八位元組）。 完整表示法和縮寫表示法均可接受（但兩者都必須遵循相應且相關的 IPv6 位址表示標準；有一個例外：在本指令碼的特徵碼中，IPv6 位址絕不能以縮寫開頭，因為指令碼會以特定方式重建 CIDR；例如，在特徵碼中，`::1/128` 應寫成 `0::1/128`，而 `::0/128` 應寫成 `0::/128`）。
- `yy` 代表 CIDR 區塊大小 [1-128]。
- `[Function]` 指示指令碼如何處理該特徵碼（即應如何看待該特徵碼）。
- `[Param]` 表示 `[Function]` 可能需要的任何附加資訊。

CIDRAM 的特徵碼檔案應使用 Unix 風格的換行符（`%0A` 或 `\n`）！其他類型/樣式的換行符（例如 Windows 的 `%0D%0A` 或 `\r\n` 換行符、Mac 的 `%0D` 或 `\r` 換行符等）也可以使用，但並非首選。 非 Unix 風格的換行符將由指令碼正規化為 Unix 風格的換行符。

必須使用精確且正確的 CIDR 表示法，否則指令碼將不會辨識這些特徵碼。 此外，本指令碼的所有 CIDR 特徵碼都必須以一個 IP 位址開頭，且該位址的 IP 編號必須能被其 CIDR 區塊大小所代表的區塊劃分整除（例如，如果您想阻止從 `10.128.0.0` 到 `11.127.255.255` 的所有 IP，`10.128.0.0/8` 將不會被指令碼辨識，但結合使用 `10.128.0.0/9` 與 `11.0.0.0/9` 則會被指令碼辨識）。

特徵碼檔案中任何未被指令碼辨識為特徵碼或特徵碼相關語法的內容都將被忽略，因此，您可以將任何特徵碼以外資料放入特徵碼檔案，而不會破壞這些檔案或指令碼。 特徵碼檔案中可以包含註解，註解無需任何特殊格式。 建議使用 Shell 風格的井號（#）作為註解，但並非強制要求；從功能角度來看，無論是否使用 Shell 風格的井號作為註解，對指令碼來說都沒有區別，但使用 Shell 風格的井號有助於 IDE 和純文字編輯器正確醒目顯示特徵碼檔案的各個部分（因此，Shell 風格的井號在編輯時可以作為視覺輔助）。

`[Function]` 可能的值如下：
- Run
- Whitelist
- Greylist
- Deny

如果使用「Run」，則當該特徵碼被觸發時，指令碼將嘗試執行（使用 `require_once` 語句）一個由 `[Param]` 值指定的外部 PHP 指令碼（工作目錄應為指令碼的 `/vault/` 目錄）。

例子：`127.0.0.0/8 Run example.php`

如果您希望針對某些特定的 IP 和/或 CIDR 執行特定的 PHP 程式碼，這可能會很有用。

如果使用「Whitelist」，則當該特徵碼被觸發時，指令碼將重設所有檢測結果（如果有任何檢測結果）並終止測試函數。 `[Param]` 將被忽略。 此函數等效於將特定的 IP 或 CIDR 加入白名單，使其不被檢測。

例子：`127.0.0.1/32 Whitelist`

如果使用「Greylist」，則當該特徵碼被觸發時，指令碼將重設所有檢測結果（如果有任何檢測結果）並跳到下一個特徵碼檔案繼續處理。 `[Param]` 將被忽略。

例子：`127.0.0.1/32 Greylist`

如果使用「Deny」，則當該特徵碼被觸發時，假設尚未針對給定 IP 位址和/或給定 CIDR 觸發白名單特徵碼，對受保護頁面的存取將被拒絕。 「Deny」 才是實際阻止某個 IP 位址和/或 CIDR 範圍時應使用的值。 當任何使用「Deny」的特徵碼被觸發時，將產生指令碼的「存取被拒絕」頁面，並終止對受保護頁面的請求。

「Deny」 接受的 `[Param]` 值將被傳遞到「存取被拒絕」頁面的輸出中，作為用戶端/使用者存取所請求頁面被拒絕時所援引的原因提供給用戶端/使用者。 它可以是一個簡短而簡單的句子，解釋您選擇阻止他們的原因（任何內容都可以，甚至可以是像「不允許存取本網站」這樣簡單的訊息），也可以是指令碼提供的一小組簡寫詞之一；如果使用了簡寫詞，指令碼會將其替換為預先準備好的、解釋為何阻止該用戶端/使用者的說明。

這些預先準備好的說明支援多語言，並可由指令碼根據您在指令碼配置的 `lang` 指令中指定的語言進行翻譯。 此外，您可以透過指令碼配置中的指令，根據 `[Param]` 值指示指令碼忽略使用這些簡寫詞的「Deny」特徵碼（每個簡寫詞都有一個對應的指令，用於處理或忽略相應特徵碼）。 但是，不使用這些簡寫詞的 `[Param]` 值不支援多語言，因此不會被指令碼翻譯，而且也不直接受指令碼配置的控制。

可用的短關鍵字是：
- Attacks
- Bogon
- Cloud
- Generic
- Legal
- Malware
- Proxy
- Spam

#### 6.1 標籤

##### 6.1.0 章節標籤

如果要將自訂特徵碼分成各個獨立的章節，可以在每個章節的特徵碼之後緊接著加入一個「章節標籤」，並附上特徵碼章節的名稱，以此向指令碼標識這些章節（見下面的示例）。

```
# 章節一。
1.2.3.4/32 Deny Bogon
2.3.4.5/32 Deny Cloud
4.5.6.7/32 Deny Generic
5.6.7.8/32 Deny Spam
6.7.8.9/32 Deny Proxy
Tag: 章節一
```

要終止章節標籤，並確保標籤不會被錯誤地歸屬到特徵碼檔案中更早的特徵碼章節，只需確保標籤與之前的特徵碼章節之間至少有兩個連續的換行符即可。 任何未標記的特徵碼都將預設為「IPv4」或「IPv6」（取決於觸發的是哪種類型的特徵碼）。

```
1.2.3.4/32 Deny Bogon
2.3.4.5/32 Deny Cloud

4.5.6.7/32 Deny Generic
5.6.7.8/32 Deny Spam
Tag: 章節一
```

在上面的例子中，`1.2.3.4/32` 和 `2.3.4.5/32` 將被標為「IPv4」，而 `4.5.6.7/32` 和 `5.6.7.8/32` 將被標為「章節一」。

同樣的邏輯也可以應用於分離其他類型的標籤。

特別是，當出現假陽性時，章節標籤對偵錯非常有用，因為它提供了一種定位問題確切來源的簡便方法，並且在透過前端日誌頁面查看日誌檔案時，對於篩選日誌項目也非常有用（章節名稱可在前端日誌頁面中點擊，並可用作篩選條件）。 如果某些特徵碼章節省略了章節標籤，那麼當這些特徵碼被觸發時，CIDRAM 會使用特徵碼檔案的名稱以及被阻止的 IP 位址類型（IPv4 或 IPv6）作為後備，因此章節標籤完全是可選的。 不過，在某些情況下仍推薦使用它們，例如特徵碼檔案命名含糊，或難以清楚辨識導致請求被阻止的特徵碼來源時。

##### 6.1.1 過期標籤

如果您希望特徵碼在一段時間後過期，與章節標籤類似，您可以使用「過期標籤」來指定特徵碼何時應停止有效。 過期標籤使用 `YYYY.MM.DD` 格式（見下面的示例）。

```
# 章節一。
1.2.3.4/32 Deny Generic
2.3.4.5/32 Deny Generic
Expires: 2016.12.31
```

過期的特徵碼永遠不會被觸發。

##### 6.1.2 起源標籤

如果您想為某個特定特徵碼指定原產國，可以使用「起源標籤」。 起源標籤接受與其所適用的特徵碼相對應的國家的「[ISO 3166-1 二位字母](https://zh.wikipedia.org/wiki/ISO_3166-1)」代碼。 這些代碼必須使用大寫字母（小寫或混合大小寫將無法正確顯示）。 使用起源標籤時，對於因該標籤所適用的特徵碼而被阻止的任何請求，該資訊會被加入到「為什麼被阻止」日誌欄位項目中。

如果安裝了可選的「flags CSS」元件，當透過前端日誌頁面查看日誌檔案時，由起源標籤附加的資訊會被其相應的國旗取代。 無論以原始形式還是國旗形式顯示，此資訊均可點擊；點擊後，它將透過其他類似標識的日誌項目來篩選日誌項目（從而有效地啟用日誌頁面按來源國篩選）。

注意：從技術上講，這並非任何形式的地理定位，因為它不涉及為入站 IP 查詢任何特定資訊；相反，它只是讓我們能夠在請求被特定特徵碼阻止時明確指定一個原產國。 同一個特徵碼章節允許有多個起源標籤。

假設的例子：

```
1.2.3.4/32 Deny Generic
Origin: CN
2.3.4.5/32 Deny Generic
Origin: FR
4.5.6.7/32 Deny Generic
Origin: DE
6.7.8.9/32 Deny Generic
Origin: US
Tag: Foobar
```

任何標籤都可以組合使用，且所有標籤都是可選的（見下面的示例）。

```
# 示例章節。
1.2.3.4/32 Deny Generic
Origin: US
Tag: 示例章節
Expires: 2016.12.31
```

##### 6.1.3 延緩標籤

當安裝並積極使用大量特徵碼檔案時，安裝可能會變得非常複雜，並且可能存在一些重疊的特徵碼。 在這些情況下，為防止在阻止事件期間觸發多個重疊的特徵碼，當某個特定的其他特徵碼檔案已安裝並正在使用中時，可以使用延緩標籤來延後特定特徵碼章節。 這在某些特徵碼的更新頻率高於其他特徵碼時可能很有用：優先使用更新更頻繁的特徵碼，延後更新較不頻繁的特徵碼。

延緩標籤的使用方式與其他類型的標籤類似。 標籤的值應為已安裝並正在使用的、要延緩到的特徵碼檔案的名稱。

例子：

```
1.2.3.4/32 Deny Generic
Origin: AA
2.3.4.5/32 Deny Generic
Origin: BB
Defers to: preferred_signatures.dat
```

##### 6.1.4 剖析標籤

剖析標籤提供了一種在 IP 測試頁面上顯示附加資訊的方式，並可被模組和輔助規則利用來實現更複雜的行為和精細調整的決策。

剖析標籤的使用類似於其他類型的標籤。 剖析標籤的值可用作模組和輔助規則的條件。 剖析標籤可以透過用分號分隔這些值來提供多個值。 終端使用者永遠不會看到剖析標籤的值。

例子：

```
1.2.3.4/32 Deny Generic
2.3.4.5/32 Deny Generic
Profile: Example;Just some generic stuff;Foo;Bar
Origin: BB
```

##### 6.1.5 個別特徵碼的日期範圍

過期標籤套用於整個特徵碼章節。 若要將單一特徵碼限制在日期範圍內，請在特徵碼行末尾加入 `from`、`until` 或兩者。

```
# 自 2027 年 1 月 1 日起生效。
1.2.3.4/32 Deny Generic from 2027.01.01

# 持續生效至 2027 年 2 月 1 日開始時。
2.3.4.5/32 Deny Generic until 2027.02.01

# 僅在 2027 年 1 月期間生效。
4.5.6.7/32 Deny Generic from 2027.01.01 until 2027.02.01
```

- 日期必須使用 `YYYY.MM.DD` 或 `YYYY-MM-DD` 格式。
- 特徵碼會在其 `from` 日期 00:00 開始生效，並在其 `until` 日期 00:00 停止生效（不包含 `until` 日期本身）。 時區由 `general➡timezone` 設定指令決定。
- 同時使用兩者時，`from` 必須寫在 `until` 之前。 順序相反時，`until` 不會被識別為日期限制，並會保留為 `[Param]` 值的一部分。
- 自 CIDRAM v4.2.4 起，無論是否帶有 `[Param]` 值，日期限制均可正常運作（例如，`1.2.3.4/32 Whitelist until 2027.02.01`）。 在較早的版本中，沒有 `[Param]` 值的特徵碼會忽略日期限制，因此帶有日期限制的 `Whitelist` 或 `Greylist` 特徵碼始終處於啟用狀態。 對於這些版本，請加入任意字詞作為 `[Param]` 值（例如，`1.2.3.4/32 Whitelist Temporary until 2027.02.01`）。

輔助規則也支援日期限制（請參閱[輔助規則的開始與到期日期](#user-content-AUX_DATES)）。

#### 6.2 YAML

##### 6.2.0 YAML基本概念

可在特徵碼檔案中使用簡化形式的 YAML 標記，以便為各個特徵碼章節定義特定的行為和設定。 如果您希望配置指令的值因各個特徵碼和特徵碼章節而異，這可能會很有用（例如：如果您想為被某個特定特徵碼阻止的使用者提供支援工單聯絡用的電子郵件地址，但不想為被其他任何特徵碼阻止的使用者提供這樣的地址；如果您想讓某些特定特徵碼觸發頁面重定向；如果您想將某個特徵碼章節標記為與 hCaptcha 配合使用；如果您想按各個特徵碼和/或特徵碼章節將被阻止的存取嘗試記錄到單獨的檔案中）。

在特徵碼檔案中使用 YAML 標記是完全可選的（即，如果您願意，可以使用它，但並非必須），並且可以利用大多數（但並非全部）配置指令。

注意：CIDRAM 中的 YAML 標記實現非常簡單且非常有限；它旨在以熟悉的 YAML 標記形式滿足 CIDRAM 的特定需求，但既不遵循也不符合官方規範（因此，其行為不會與別處更完整的實現相同，也可能不適合其他專案）。

在 CIDRAM 中，YAML 標記段透過三個連字號（「---」）向指令碼標識，並隨其所屬的特徵碼章節一起以雙換行符終止。 一個典型的特徵碼章節內的 YAML 標記段由以下部分組成：在 CIDR 列表和任何標籤之後緊接著的一行三個連字號，隨後是鍵值對的二維列表（第一維為配置指令類別；第二維為配置指令），用於指定每當該特徵碼章節內的某個特徵碼被觸發時應修改哪些配置指令（以及修改為什麼值）（見下面的示例）。

```
# Foobar 1.
1.2.3.4/32 Deny Generic
2.3.4.5/32 Deny Generic
4.5.6.7/32 Deny Generic
Tag: Foobar 1
---
general:
 http_response_header_code: 403
 emailaddr: username@domain.tld
logging:
 standard_log: "logfile.{yyyy}-{mm}-{dd}.txt"
 apache_style_log: "access.{yyyy}-{mm}-{dd}.txt"
 serialised_log: "serial.{yyyy}-{mm}-{dd}.txt"
template_data:
 css_url: "https://domain.tld/cidram.css"

# Foobar 2.
1.2.3.4/32 Deny Generic
2.3.4.5/32 Deny Generic
4.5.6.7/32 Deny Generic
Tag: Foobar 2
---
general:
 http_response_header_code: 503
logging:
 standard_log: "logfile.Foobar2.{yyyy}-{mm}-{dd}.txt"
 apache_style_log: "access.Foobar2.{yyyy}-{mm}-{dd}.txt"
 serialised_log: "serial.Foobar2.{yyyy}-{mm}-{dd}.txt"

# Foobar 3.
1.2.3.4/32 Deny Generic
2.3.4.5/32 Deny Generic
4.5.6.7/32 Deny Generic
Tag: Foobar 3
---
general:
 http_response_header_code: 403
 silent_mode: "http://127.0.0.1/"
```

#### 6.3 輔助

##### 6.3.0 忽略特徵碼章節

如果您想讓 CIDRAM 完全忽略任何特徵碼檔案中的某些特定章節，可以使用 `ignore.dat` 檔案指定要忽略哪些章節。 另起一行，寫入 `Ignore`，後跟一個空格，然後寫入您希望 CIDRAM 忽略的章節名稱（見下面的示例）。

```
Ignore 章節一
```

這也可以透過使用CIDRAM前端的「章節列表」頁面提供的介面來實現。

##### 6.3.1 輔助規則

如果您覺得編寫自訂特徵碼檔案或自訂模組過於複雜，更簡單的替代方案可能是使用 CIDRAM 前端的「輔助規則」頁面提供的介面。 透過選擇適當的選項並指定有關特定類型請求的詳細資訊，您可以指示 CIDRAM 如何回應這些請求。 「輔助規則」會在所有的特徵碼檔案和模組執行完畢之後執行。

###### 6.3.1.1 輔助規則條件

每條輔助規則都可以測試請求中的值，例如其 IP 位址、使用者代理、URI、特徵碼計數或阻止原因。 對於每個條件，請選擇一種匹配方法並輸入一個或多個值。 也可以透過選擇「不等於」選項（≠）而不是「等於」選項（=）來反轉條件（對於其他匹配方法，這些選項可能顯示為 ≇ 和 ≅，或 ≉ 和 ≈）。 在輔助規則資料中，它們分別列在 `But not if matches` 和 `If matches` 下。

可用的匹配方法如下：

- **直接字串比較**會將條件值與提供的值直接比較。 當提供的值以 `>`、`>=`、`<` 或 `<=` 後跟數字開頭時，也支援數值比較。 範例包括 `>1000`、`>=100`、`<10` 和 `<=1`。 直接比較和數值比較適用於 `SignatureCount` 和 `Infractions` 等值。
- **Windows 風格萬用字元**使用 `*` 匹配零個或多個字元。 例如，`Mozilla*Firefox*` 可匹配同時包含 Mozilla 和 Firefox 識別碼的使用者代理字串。 匹配區分大小寫，並套用於整個值。 此方法不使用 `?` 或其他萬用字元。
- **正規表示式**使用 PHP/PCRE 模式。 模式必須包含分隔符，並且可以包含旗標，例如 `/^Cloud service.*$/i`。 可以使用擷取群組，並透過 `\1` 之類的反向參照在規則名稱或詳細阻止原因中使用它們。
- **自動偵測**會在提供的值構成有效的、帶分隔符的模式時將其識別為正規表示式。 否則，當值包含 `*` 時使用 Windows 風格萬用字元，不包含時則使用直接比較/數值比較。 當規則中的值可能需要不同格式時，請使用此方法；當可預測且無歧義的匹配很重要時，請明確選擇一種方法。

匹配欄位使用 **為什麼被阻止** 和 **為什麼被阻止（詳細）** 來承載不同種類的資訊：

- **為什麼被阻止** 是記錄在日誌中的簡短、累積的原因。 它可能包含簡短原因名稱、來源或供應商資料，以及特徵碼位置資料。 例如：`Cloud service ("UK-2 Limited", L19762:F0, [AE])`。
- **為什麼被阻止（詳細）** 是旨在向使用者解釋阻止原因的較長訊息。 它可能包含一般文字或 HTML，並且可能因語言或特徵碼而異。

例如，要匹配詳細原因中的 `Cloud service` 前綴，請選擇 **Windows 風格萬用字元** 並輸入 `Cloud service*`。 若僅按精確文字匹配簡短原因，請選擇 **直接字串比較** 並輸入不含末尾 `!` 的完整簡短原因，因為介面可能會將該標點附加在儲存的欄位值之外。

匹配邏輯決定規則是否觸發：

- **任意**：當至少一個 `If matches` 條件匹配時觸發。 `But not if matches` 條件會排除該規則。
- **全部**：要求每個 `If matches` 條件都匹配，且每個 `But not if matches` 條件都不匹配。

沒有 `If matches` 條件、只有 `But not if matches` 條件的規則，也可以配合 **全部** 邏輯用作排除規則：當所有被排除的條件都不匹配時，該規則就會觸發。

例如，以下輔助規則資料會匹配帶有 `Non-strict`（非嚴格）剖析值且特徵碼計數較高的請求並將其阻止：

```yaml
Block high-signature requests:
 Logic: "All"
 Block:
  If matches:
   Profiles:
    - "Non-strict"
   SignatureCount:
    - ">=3"
 Reason: "High-signature-count request"
```

此規則結合了一個剖析條件與數值為 `>=3` 的特徵碼計數條件。 由於它使用 **全部** 邏輯，兩個條件都必須匹配。

###### 6.3.1.2 <a name="AUX_DATES"></a>輔助規則的開始與到期日期

可以視需要為輔助規則指定開始日期、到期日期或兩者。 在輔助規則頁面上，這些欄位分別用於設定規則應當開始及到期的日期。 在輔助規則資料中，它們名為 `From` 和 `Expiry`：

```yaml
Block example bot during January:
 Logic: "Any"
 Method: "WinEx"
 From: "2027.01.01"
 Expiry: "2027.02.01"
 Block:
  If matches:
   UA:
    - "*ExampleBot*"
```

與特徵碼日期限制一樣，格式為 `YYYY.MM.DD` 或 `YYYY-MM-DD`，規則自 `From` 日期開始時起生效，至 `Expiry` 日期開始時停止生效。

*`Method` 用於設定匹配方法：`RegEx` 表示正規表示式，`WinEx` 表示 Windows 風格萬用字元，`Auto` 表示自動偵測。 省略時，將使用直接字串比較。*

###### 6.3.1.3 擷取群組與反向參照

正規表示式擷取的文字可以插入到規則名稱（將作為簡短原因）和詳細阻止原因中。 使用 `\1` 表示第一個擷取群組，`\2` 表示第二個擷取群組，依此類推。

```yaml
Unwanted agent \1:
 Logic: "Any"
 Method: "RegEx"
 Block:
  If matches:
   UA:
    - "~(EvilBot|BadBot)/([0-9.]+)~"
 Reason: "Requests from \1 (version \2) aren't permitted."
```

對於使用者代理為 `Mozilla EvilBot/2.1` 的請求，簡短原因為 `Unwanted agent EvilBot`，詳細原因為 `Requests from EvilBot (version 2.1) aren't permitted.`。

提供擷取文字的條件取決於匹配邏輯：

- **任意**：第一個匹配的條件提供擷取的文字。
- **全部**：只有最後評估的條件提供擷取的文字。 CIDRAM 按自身固定的順序評估條件，而不是按規則中書寫的順序（例如，查詢會先於引用者評估，引用者又先於使用者代理評估）。 如果最後評估的條件不是帶有擷取群組的正規表示式，反向參照將保持未替換狀態。

擷取的文字來自請求，因此可以由任何傳送該請求的人選擇。 自 CIDRAM v4.2.4 起，擷取文字中的 HTML 特殊字元會被跳脫（因此它們在日誌中可能顯示為 `&lt;` 等實體）。 較早版本會按原樣插入擷取的文字，包括將其插入到向被阻止使用者顯示的頁面中。 無論哪種情況，最好將擷取群組限制為您預期的字元（例如 `[0-9.]+`），而不是擷取任何內容（例如 `.+`）。

###### 6.3.1.4 <a name="AUX_EMAIL"></a>電子郵件通知

輔助規則被觸發時，可以向您傳送電子郵件。

1. 透過前端更新頁面安裝 PHPMailer 元件，並填寫其設定指令。
2. 填寫 `general➡email_notification_address` 和 `general➡email_notification_name` 兩項。 如果其中任意一項為空，則不會產生任何通知。
3. 在輔助規則頁面上，為該規則啟用 **向已設定的電子郵件通知位址傳送觸發通知**。 在輔助規則資料中，該項為 `Email: true`。
4. 保持 `general➡stages` 中的 **處理電子郵件觸發通知佇列** 階段處於啟用狀態。

`general➡email_notification_when` 設定指令控制何時傳送通知：

值 | 行為
:--|:--
`Immediately` | 每次觸發通知的請求都會傳送一封電子郵件。
`After24Hours` | 通知會先進入佇列；自上次傳送後至少經過 24 小時，處理到第一個請求時再合併傳送。
`ManuallyOnly` | 通知會進入佇列，直到手動觸發時才傳送。

*警告：`Immediately` 沒有速率限制。 經常匹配的規則可能會產生大量電子郵件。 僅應對預期很少匹配的規則使用此選項。*

每則通知都包含請求的詳細資訊，包括其完整 IP 位址，即使啟用了 IP 位址假名化也是如此。

**手動觸發佇列中的通知。** 佇列中的通知也可以透過您自己的 PHP 指令碼傳送，例如透過 cron 傳送。 這適用於 `After24Hours` 和 `ManuallyOnly` 兩種模式。

```PHP
<?php
require_once '/path/to/the/vault/directory/loader.php';
$CIDRAM = new \CIDRAM\CIDRAM\Core();
$CIDRAM->initialiseCache();
$CIDRAM->manuallyTrigger();
```

在 CIDRAM v4.2.4 之前，必須先呼叫 `initialiseCache`，再呼叫 `manuallyTrigger`（後續版本會自動執行此操作）。 如果您的設定檔或快取檔案不在預設位置（例如，為每個網域使用單獨的設定檔時），請將其路徑傳遞給建構函式：`new \CIDRAM\CIDRAM\Core($ConfigurationPath, $CachePath)`。

使用 `ManuallyOnly` 時，如果七天過去且沒有向佇列加入新通知，佇列將被捨棄，因此請安排指令碼更頻繁地執行（例如每天）：

```
0 6 * * * php /path/to/your/send-notifications.php
```

###### 6.3.1.5 webhook

webhook 是一個 URL，當規則被觸發時，CIDRAM 會向其傳送資料，可用於通知其他軟體該事件。 在輔助規則頁面上，請使用 **新增 webhook**。 在輔助規則資料中：

```yaml
Report example bot:
 Logic: "Any"
 Method: "WinEx"
 Profile:
  If matches:
   UA:
    - "*ExampleBot*"
 Webhooks:
  - "https://example.com/hook?ip={IPAddr}"
```

- CIDRAM 會傳送一個 `POST` 請求，其中包含有關該請求的資訊，例如 `ID`、`DateTime`、`IPAddr`、`UA`、`rURI`、`SignatureCount` 和 `WhyReason`。
- URL 中的 `{IPAddr}` 或 `{UA}` 等佔位符會被替換為相應的值（經 URL 編碼）。
- 無論請求是否被阻止，webhook 均會生效。
- 必須在 `general➡stages` 中啟用 **執行 webhook** 階段（該階段預設已啟用）。
- webhook 會在處理訪客的請求期間被呼叫，因此若端點回應較慢，就會造成延遲。 預設時間限制由 `general➡default_timeout` 設定。
- 傳送的資料包含訪客的完整 IP 位址，即使啟用了 IP 位址假名化也是如此。 請僅將其傳送到您信任的端點，最好透過 HTTPS 傳送，並考慮您的隱私義務。

特徵碼章節也可以透過 [YAML](#user-content-SECTION6) 定義 webhook：

```
1.2.3.4/32 Deny Generic
Tag: Example
---
Webhook:
 URL: "https://example.com/hook"
 Timeout: 3
 Params:
  summary: "{IPAddr} - {WhyReason}"
```

`Params` 會向傳送的資料中加入額外欄位，其值中的佔位符會被替換為相應的值。 它需要 CIDRAM v4.2.4 或更高版本（在較早版本中使用它會導致致命錯誤）。

##### 6.3.2 儲存和啟用自訂特徵碼檔案

對於 CIDRAM v2 及更早，在 vault 中，您會找到兩個檔案： `ipv4_custom.dat.RenameMe` 和 `ipv6_custom.dat.RenameMe`。 您可以將自訂特徵碼儲存到這些檔案中，或者，如果您願意，您可以為您的自訂特徵碼建立新檔案，並隨意命名。 對於 CIDRAM v2 及更早，自訂特徵碼檔案必須儲存在 vault 目錄的根目錄中。

對於 CIDRAM v3 及更高，沒有預先提供的自訂特徵碼檔案，但您可以為自訂特徵碼建立新檔案，並隨意命名。 對於 CIDRAM v3 及更高，自訂特徵碼檔案必須儲存在 CIDRAM 安裝的「signatures」目錄中。

若要「啟動」自訂特徵碼檔案，必須透過設定檔中的「ipv4」或「ipv6」配置指令來引用它們（取決於自訂特徵碼檔案是用於 IPv4 特徵碼還是 IPv6 特徵碼）。

對於 CIDRAM v2 及更早，「ipv4」和「ipv6」位於「signatures」配置類別下。

對於 CIDRAM v3 及更高，「ipv4」和「ipv6」位於「components」配置類別下。

#### 6.4 <a name="MODULE_BASICS"></a>基本概念（針對模組）

模組可用於擴展 CIDRAM 的功能，執行額外的任務，或處理額外的邏輯。

由於模組是作為 PHP 檔案編寫的，如果您對 CIDRAM 程式碼庫有足夠的了解，就可以按自己的意願組織模組結構，並按自己的意願編寫模組特徵碼（在 PHP 所允許的範圍內）。

*注意：如果您不熟悉 PHP 程式碼，不建議編寫自己的模組。*

CIDRAM提供了一些用於模組的功能，這將使編寫自己的模組變得更簡單和容易。 有關此功能的資訊如下所述。

#### 6.5 模組功能

##### 6.5.0 「$this->trigger」

模組特徵碼通常使用 `$this->trigger` 編寫。 在大多數情況下，這個方法是編寫模組時最重要的部分。

`$this->trigger` 接受 4 個參數：`$Condition`、`$ReasonShort`、`$ReasonLong`（可選的）和 `$DefineOptions`（可選的）。

指令碼會評估 `$Condition` 的真值：如果為 true（真），則特徵碼被「觸發」；如果為 false（假），則特徵碼不會「觸發」。 `$Condition` 通常包含用於評估是否應導致請求被阻止的條件的 PHP 程式碼。

當特徵碼被「觸發」時，`$ReasonShort` 在「為什麼被阻止」欄位中被引用。

`$ReasonLong` 是一個可選訊息，當使用者/用戶端被阻止時顯示給使用者/用戶端，解釋他們被阻止的原因。 省略時預設為標準的「拒絕存取」訊息。

`$DefineOptions` 是一個包含鍵/值對的可選陣列，用於定義特定於請求實例的配置選項。 配置選項將在特徵碼被「觸發」時應用。

當特徵碼被「觸發」時，`$this->trigger` 將傳回 true（真）；否則傳回 false（假）。

##### 6.5.1 「$this->bypass」

特徵碼旁路通常使用`$this->bypass`編寫。

`$this->bypass` 接受 3 個參數：`$Condition`、`$ReasonShort` 和 `$DefineOptions`（可選的）。

指令碼會評估 `$Condition` 的真值：如果為 true（真），則旁路被「觸發」；如果為 false（假），則旁路不會「觸發」。 `$Condition` 通常包含用於評估不應導致請求被阻止的條件的 PHP 程式碼。

當旁路被「觸發」時，`$ReasonShort`在「為什麼被阻止」欄位中被引用。

`$DefineOptions`是一個包含鍵/值對的可選陣列，用於定義特定於請求實例的配置選項。 配置選項將在旁路被「觸發」時應用。

當旁路被「觸發」時，`$this->bypass` 將傳回 true（真）；否則傳回 false（假）。

##### 6.5.2 「$this->dnsReverse」

這可以用來取得 IP 位址的主機名稱。 如果您想建立一個模組來阻止主機名稱，這個方法可能有用。

例子：
```PHP
<?php
/** Fetch hostname. */
if (empty($this->CIDRAM['Hostname'])) {
    $this->CIDRAM['Hostname'] = $this->dnsReverse($this->BlockInfo['IPAddr']);
}

/** Example signature. */
if (strlen($this->CIDRAM['Hostname']) && $this->CIDRAM['Hostname'] !== $this->BlockInfo['IPAddr']) {
    $this->trigger($this->CIDRAM['Hostname'] === 'www.foobar.tld', 'Foobar.tld', 'Hostname Foobar.tld is not allowed.');
}
```

#### 6.6 模組變數

模組在各自的獨立作用域中執行；除非儲存在 `$CIDRAM` 陣列中，否則模組定義的任何變數都不能被其他模組或父指令碼存取（模組執行完畢後，其他所有內容都會被清除）。

下面列出了一些可能對您的模組有用的常見變數：

變數 | 說明
----|----
`$this->BlockInfo['DateTime']` | 目前日期和時間。
`$this->BlockInfo['IPAddr']` | 目前請求的 IP 位址。
`$this->BlockInfo['IPAddrResolved']` | 如果目前請求的 IP 位址是6to4、Teredo 或 ISATAP位址，則該位址將解析為其IPv4等效位址。 如果不是，它將是目前請求的 IP 位址。
`$this->BlockInfo['ScriptIdent']` | CIDRAM指令碼版本。
`$this->BlockInfo['Query']` | 目前請求的查詢。
`$this->BlockInfo['Referrer']` | 目前請求的引用者（如果存在）。
`$this->BlockInfo['UA']` | 目前請求的使用者代理【user agent】。
`$this->BlockInfo['UALC']` | 目前請求的使用者代理【user agent】（小寫）。
`$this->BlockInfo['ReasonMessage']` | 目前請求被阻止時顯示給使用者/用戶端的訊息。
`$this->BlockInfo['SignatureCount']` | 目前請求觸發的特徵碼數量。
`$this->BlockInfo['Signatures']` | 針對目前請求觸發的任何特徵碼的參考資訊。
`$this->BlockInfo['WhyReason']` | 針對目前請求觸發的任何特徵碼的參考資訊。
`$this->BlockInfo['Request_Method']` | 目前請求的請求方法。
`$this->BlockInfo['Protocol']` | 目前請求的協定。

#### 6.7 <a name="REPORTING"></a>報告

模組可以報告 IP 位址，並且可以註冊「報告處理常式」，以決定如何處理這些報告（例如，將其傳送到外部服務）。

##### 6.7.0 提交報告

`$this->Reporter->report` 接受 3 個參數：`$Categories`（一個整數或整數陣列）、`$Comments`（一個字串或字串陣列）和 `$IP`（被報告的 IP 位址）。 類別編號遵循 [AbuseIPDB 的報告類別](https://www.abuseipdb.com/categories)。

在一次請求期間，針對同一 IP 位址的報告會合併。

##### 6.7.1 註冊報告處理常式

`$this->Reporter->addHandler` 接受一個可呼叫值（callable），該值接收 2 個參數：

- `array $Report`，包含 `Categories`（類別編號陣列）、`Comments`（單一字串，以 `Automated report` 以及日期和時間開頭）和 `IP`。
- `string $DateTime`，報告的時間，採用 ISO 8601 格式。

以下範例模組會阻止對特定檔案的請求，報告這些請求，並將每份報告寫入檔案：

```PHP
<?php
$this->Reporter->addHandler(function (array $Report, string $DateTime) {
    \file_put_contents($this->Vault . 'my-reports.log', $Report['IP'] . ' ' . $Report['Comments'] . "\n", \FILE_APPEND);
});

if ($this->trigger(\strpos($this->BlockInfo['rURI'], '/secret.sql') !== false, 'Probe')) {
    $this->Reporter->report([15, 21], ['Probe for SQL dumps detected.'], $this->BlockInfo['IPAddr']);
}
```

##### 6.7.2 何時呼叫處理常式

處理常式會針對每個被報告的 IP 位址各呼叫一次，呼叫發生在模組和輔助規則執行完畢之後。 請注意：

- 只有當報告至少包含一個類別和至少一則留言時，報告才會傳遞給處理常式。
- 對於已列入白名單的請求，或者當輔助規則抑制報告、**執行報告** 階段被停用時，不會呼叫任何處理常式。
- 當未註冊任何處理常式時，報告不會傳送到任何地方。 如果設定了 `logging➡report_log`，帶有留言的報告仍會被記錄（標記為失敗）。

#### 6.8 <a name="READING_IP_TRACKING"></a>從其他 PHP 程式碼讀取 IP 追蹤資料

其他 PHP 程式碼可以透過 CIDRAM 的快取讀取其 IP 追蹤資料（CIDRAM v4+）：

```PHP
<?php
require_once '/path/to/the/vault/directory/loader.php';
$CIDRAM = new \CIDRAM\CIDRAM\Core();
$CIDRAM->initialiseCache();

// 一個 IP 位址的違規次數；如果該 IP 未被追蹤，則為 false。
$Infractions = $CIDRAM->Cache->getEntry('Tracking-192.0.2.1');

// 所有被追蹤的 IP 位址。
$Entries = $CIDRAM->Cache->getAllEntriesWhere('~^Tracking-(?!.*-MinimumTime$)(.+)$~', '\1');
foreach ($Entries as $IPAddr => $Entry) {
    echo $IPAddr . ': ' . $Entry['Data'] . ' infractions, expires ' . date('c', $Entry['Time']) . "\n";
}
```

當某個 IP 位址的違規次數達到 `signatures➡infraction_limit` 時，該 IP 位址會被禁止。 如果您的設定檔或快取檔案不在預設位置，請按照[電子郵件通知](#user-content-AUX_EMAIL)中所述，將其路徑傳遞給建構函式。

---


### 7. <a name="SECTION7"></a>已知的相容問題

下列軟體包和產品被發現與CIDRAM 不相容：
- __[Endurance Page Cache](https://github.com/CIDRAM/CIDRAM/issues/52)__
- __[Mix.com](https://github.com/CIDRAM/CIDRAM/issues/80)__

已提供模組以確保以下軟體包和產品與CIDRAM相容：
- __[BunnyCDN](https://github.com/CIDRAM/CIDRAM/issues/56)__
- __[Quic cloud](https://wordpress.org/support/topic/quic-dot-cloud-requires-all-ips-allowed/)__

*另請參閱：[相容性圖表](https://maikuolan.github.io/Compatibility-Charts/)。*

---


### 8. <a name="SECTION8"></a>常見問題（FAQ）

- [CIDRAM 可以阻止整個國家嗎？](#user-content-BLOCK_ENTIRE_COUNTRIES)
- [特徵碼多久更新一次？](#user-content-SIGNATURE_UPDATE_FREQUENCY)
- [我在使用 CIDRAM 時遇到了問題，不知道該怎麼辦！請幫忙！](#user-content-ENCOUNTERED_PROBLEM_WHAT_TO_DO)
- [我被 CIDRAM 阻止存取我想存取的網站！請幫忙！](#user-content-BLOCKED_WHAT_TO_DO)
- [我阻止了自己，或者被鎖在自己的 CIDRAM 安裝之外了！該如何恢復？](#user-content-RECOVERY)
- [我想將 CIDRAM v2~v4 與早於 7.2 的 PHP 版本一起使用；您能幫幫我嗎？](#user-content-MINIMUM_PHP_VERSION_V3)
- [我可以用單個 CIDRAM 安裝保護多個網域嗎？](#user-content-PROTECT_MULTIPLE_DOMAINS)
- [我不想自行安裝並設定它；我可以付錢請您全權代辦嗎？](#user-content-PAY_YOU_TO_DO_IT)
- [我可以聘請您或這個項目的任何開發者私人工作嗎？](#user-content-HIRE_FOR_PRIVATE_WORK)
- [我需要專家級的修改、自訂等；您能幫我嗎？](#user-content-SPECIALIST_MODIFICATIONS)
- [我是開發人員、網站設計師或程式設計師。 我可以接受還是提供與這個項目有關的工作？](#user-content-ACCEPT_OR_OFFER_WORK)
- [我想為這個項目做出貢獻；我可以這樣做嗎？](#user-content-WANT_TO_CONTRIBUTE)
- [可以使用cron自動更新嗎？](#user-content-CRON_TO_UPDATE_AUTOMATICALLY)
- [什麼是「違規」？](#user-content-WHAT_ARE_INFRACTIONS)
- [CIDRAM 可以阻止主機名稱嗎？](#user-content-BLOCK_HOSTNAMES)
- [在「default_dns」中我可以使用什麼？](#user-content-WHAT_CAN_I_USE_FOR_DEFAULT_DNS)
- [我可以將 CIDRAM 用於保護網站以外的其他用途嗎（例如電子郵件伺服器、FTP、SSH、IRC 等）？](#user-content-PROTECT_OTHER_THINGS)
- [如果我在使用CDN 或快取服務的同時使用CIDRAM，會發生問題嗎？](#user-content-CDN_CACHING_PROBLEMS)
- [CIDRAM會保護我的網站免受DDoS攻擊嗎？](#user-content-DDOS_ATTACKS)
- [當我透過更新頁面啟用或停用模組或特徵碼檔案時，它們會在配置中按字母數字順序排列。 我可以改變它們的排序方式嗎？](#user-content-CHANGE_COMPONENT_SORT_ORDER)
- [「PDO DSN」 是什麼？如何將 PDO 與 CIDRAM 一起使用？](#user-content-HOW_TO_USE_PDO)
- [CIDRAM 正在阻止 cron 任務。 如何解決這個問題？](#user-content-BLOCK_CRON)
- [對於驗證碼，「在特徵碼限制之內」和「已標記為使用」分別是什麼意思？](#user-content-SIGNATURE_LIMIT_AND_MARKED)

#### <a name="BLOCK_ENTIRE_COUNTRIES"></a>CIDRAM 可以阻止整個國家嗎？

它可以。 最簡單的方法是安裝BGPView模組或IP-API模組並根據需要進行配置。

#### <a name="SIGNATURE_UPDATE_FREQUENCY"></a>特徵碼多久更新一次？

更新頻率因相關的特徵碼檔案而有所不同。 所有 CIDRAM 特徵碼檔案的維護者通常都會盡量保持其特徵碼為最新，但由於我們都有其他事務和個人生活，而且沒有人因這項工作獲得報酬，因此無法保證精確的更新時間表。 通常，只有在有足夠時間時才會更新特徵碼，維護者通常會根據必要性和各範圍內變化的發生頻率來確定優先順序。 如果您願意提供任何協助，我們將非常感謝。

#### <a name="ENCOUNTERED_PROBLEM_WHAT_TO_DO"></a>我在使用 CIDRAM 時遇到了問題，不知道該怎麼辦！請幫忙！

- 您是否在使用最新版本的軟體？是否在使用最新版本的特徵碼檔案？如果這兩個問題中任何一個的答案是否定的，請先嘗試更新所有內容，然後檢查問題是否仍然存在。 如果仍然存在，請繼續閱讀。
- 您是否已通讀全部文件？如果還沒有，請先查閱完整文件。 如果文件仍無法解決該問題，請繼續閱讀。
- 您是否檢查過 [issues 頁面](https://github.com/CIDRAM/CIDRAM/issues)，看該問題以前是否已被提及？如果已被提及，請檢查是否提供了任何建議、想法和/或解決方案，並按需照做以嘗試解決問題。
- 如果問題仍然存在，請在 issues 頁面上建立一個新 issue 以尋求幫助。

#### <a name="BLOCKED_WHAT_TO_DO"></a>我被 CIDRAM 阻止存取我想存取的網站！請幫忙！

CIDRAM 讓網站所有者能夠阻止不良流量，但網站所有者須自行決定如何使用 CIDRAM。 如果出現與 CIDRAM 預設提供的特徵碼檔案相關的假陽性，可以進行校正；但若要從特定網站解除阻止，您需要聯絡相關網站的所有者。 在需要進行校正的情況下，他們至少需要更新其特徵碼檔案和/或安裝。 在其他情況下（例如他們修改了安裝、建立了自己的自訂特徵碼等），相關網站所有者應自行負責解決您的問題；這不在我們的控制範圍內。

#### <a name="RECOVERY"></a>我阻止了自己，或者被鎖在自己的 CIDRAM 安裝之外了！該如何恢復？

*本條目適用於網站所有者與管理員。 如果您是存取他人網站時被阻止的訪客，請改為參閱[上方的條目](#user-content-BLOCKED_WHAT_TO_DO)。*

請選擇最符合您自身情況的下列情形。

__我被自己的網站阻止了，但仍能存取前端。__ 前端入口點通常不受保護（請參閱第 4.1 節），因此您通常仍然可以登入。
- 使用「IP 測試」頁面測試您的 IP 位址。 「阻止原因」欄位會說明它為什麼被阻止。
- 如果您的 IP 位址因違規而被禁止，請開啟「IP 追蹤」頁面並清除其項目（另請參閱[什麼是「違規」？](#user-content-WHAT_ARE_INFRACTIONS)）。
- 否則，請在「輔助規則」頁面上建立一條規則，使用「將請求列入白名單」操作，並設定針對您 IP 位址的條件。

__我被阻止了，且無法存取前端。__
- 嘗試從其他 IP 位址存取前端（例如，透過行動數據或其他網路），然後按上述方法繼續。 請注意，VPN 也可能被阻止。
- 或者，透過直接編輯檔案將您的 IP 位址列入白名單。 在「signatures」目錄中建立一個新的自訂特徵碼檔案，其中包含類似 `203.0.113.45/32 Whitelist` 的一行（使用您自己的 IP 位址；對於 IPv6，請使用 `/128`），然後在設定檔的 `components` 類別下的 `ipv4`（或 `ipv6`）指令中參照它（請參閱第 6.3.2 節）。

__我因登入嘗試失敗次數過多而被鎖定在前端之外__（「已達到最大登入嘗試次數；存取被拒絕。」）。 在 `frontend➡max_login_attempts` 次失敗嘗試（預設值 = 5）之後，CIDRAM 會在至少一天內拒絕來自該 IP 位址的進一步登入嘗試（如果您將 `max_login_attempts` 設定為高於預設值，則時間更長）。
- 您可以等待，或者從其他 IP 位址登入。
- 或者，清除快取。 如果您使用的是平面檔案快取（在未使用其他快取時的預設方式），請從 vault 中刪除 `cache.dat` 檔案。 這也會捨棄其他快取資料（例如統計資訊與 IP 追蹤資料），但不會影響功能。 如果您使用的是 APCu、Memcached、Redis 或 PDO，請從相應的快取中刪除以 `supplementary_cache_options➡prefix` 的值（預設值 = `CIDRAM_`）為前綴的項目，或根據您的設定清空該快取。

__我忘記了我的前端密碼。__ 前端帳戶儲存在您的設定檔中，其項目名稱為 `user.` 後跟使用者名稱，每個項目包含一個密碼雜湊與一個權限值（`1` 表示完整存取權限）。 若要取代密碼，請產生新的雜湊（例如，使用下列命令），並以結果取代該項目中的 `password` 值。 請盡快再次將其變更為只有您知道的內容，並且不要保留預設密碼。

```
php -r 'echo password_hash("your-new-password", PASSWORD_DEFAULT), "\n";'
```

__我的設定檔遺失、損毀或被清空了（例如，因更新所致）。__
- CIDRAM 會繼續使用 `defaults.yml` 中的預設值運作，但您的自訂設定將不會套用，而且任何人都無法登入前端：出於安全考量，預設的 `admin`/`password` 登入資訊未包含在 `defaults.yml` 中。
- 如果您有備份（例如，從「備份」頁面匯出的備份），請將其還原。 否則，請在 vault 中建立一個僅包含一個帳戶項目的新 `config.yml`，如下所示（將雜湊替換為您自己的雜湊），然後登入並視需要重新設定：

```YAML
user.admin:
 password: "$2y$10$..."
 permissions: 1
```

- 如果 `defaults.yml` 本身遺失或無法讀取，CIDRAM 會完全停止運作，並顯示「[CIDRAM] Can't read the defaults file! Can't continue until this is resolved.」（僅英文）。 請從相同版本軟體包的全新副本中還原 `defaults.yml`。
- 為避免發生這種情況，請在更新或進行重大變更之前匯出設定備份。

__從命令列進行測試。__ 如果您無法使用前端，仍然可以透過 CLI 模式檢查某個 IP 位址是否已被阻止。 建立一個包含以下內容的指令碼，從終端機執行它（例如，`php /path/to/script.php`），然後輸入 `test` 後跟該 IP 位址（CLI 模式無法透過網頁伺服器使用）。

```PHP
<?php
require_once '/path/to/the/vault/directory/loader.php';
(new \CIDRAM\CIDRAM\FrontEnd())->cli();
```

__作為最後的手段，__ 您可以暫時移除或註解掉用於保護網站的入口點（例如 `auto_prepend_file` 條目，或呼叫「protect」方法的程式碼），以便在您解決問題期間讓 CIDRAM 停止阻止任何內容。 在您還原它之前，您的網站將不受保護。

如果此處未涵蓋您的情況，或者您需要進一步說明，請在 [issues 頁面](https://github.com/CIDRAM/CIDRAM/issues)建立一個新的 issue。

#### <a name="MINIMUM_PHP_VERSION_V3"></a>我想將 CIDRAM v2~v4 與早於 7.2 的 PHP 版本一起使用；您能幫幫我嗎？

很抱歉，無法支援。PHP≥7.2 是 CIDRAM v2~v4 的最低要求。

*另請參閱：[相容性圖表](https://maikuolan.github.io/Compatibility-Charts/)。*

#### <a name="PROTECT_MULTIPLE_DOMAINS"></a>我可以用單個 CIDRAM 安裝保護多個網域嗎？

可以。 CIDRAM 安裝並不限於保護特定網域，因此可以用來保護多個網域。 通常，如果某個 CIDRAM 安裝僅保護一個網域，我們稱之為「單網域安裝」；如果某個 CIDRAM 安裝保護多個網域和/或子網域，我們稱之為「多網域安裝」。 如果您採用多網域安裝並需要為不同的網域使用不同的特徵碼檔案，或需要針對不同的網域以不同方式設定 CIDRAM，這是可以做到的。 載入設定檔（`config.yml`）後，CIDRAM 會檢查是否存在專門針對所請求網域（或子網域）的「設定覆蓋檔」（`xn--cjs74vvlieukn40a.tld.config.yml`）；如果找到，該設定覆蓋檔中定義的任何設定值都將用於本次執行實例，而不是設定檔定義的設定值。 設定覆蓋檔與設定檔相同，您可以根據需要包含 CIDRAM 可用的全部設定指令，也可以只包含與設定檔常規定義值不同的一小部分必要內容。 設定覆蓋檔根據其適用網域命名（例如，如果您需要為網域 `https://www.some-domain.tld/` 使用設定覆蓋檔，則應將其命名為 `some-domain.tld.config.yml`，並與設定檔 `config.yml` 一同放在 `vault` 中）。 執行實例的網域名稱源自請求的 `HTTP_HOST` 標頭；其中「www」會被忽略。

#### <a name="PAY_YOU_TO_DO_IT"></a>我不想自行安裝並設定它；我可以付錢請您全權代辦嗎？

也許。 我們會視具體情況逐一考慮。 請告知我們您需要什麼以及您願意提供什麼，我們會告知您是否能提供幫助。

#### <a name="HIRE_FOR_PRIVATE_WORK"></a>我可以聘請您或這個項目的任何開發者私人工作嗎？

*參見上文。*

#### <a name="SPECIALIST_MODIFICATIONS"></a>我需要專家級的修改、自訂等；您能幫我嗎？

*參見上文。*

#### <a name="ACCEPT_OR_OFFER_WORK"></a>我是開發人員、網站設計師或程式設計師。 我可以接受還是提供與這個項目有關的工作？

可以。 我們的許可證並不禁止這一點。

#### <a name="WANT_TO_CONTRIBUTE"></a>我想為這個項目做出貢獻；我可以這樣做嗎？

可以。 非常歡迎對專案的貢獻。 有關更多資訊，請參閱「CONTRIBUTING.md」。

#### <a name="CRON_TO_UPDATE_AUTOMATICALLY"></a>可以使用cron自動更新嗎？

可以。 前端內建了 API，供外部指令碼與更新頁面進行互動。 另有一個獨立的指令碼「[Cronable](https://github.com/Maikuolan/Cronable)」，可供您的 cron 管理器或 cron 排程程式用來自動更新本軟體包及其他受支援的軟體包（該指令碼自帶文件）。

#### <a name="WHAT_ARE_INFRACTIONS"></a>什麼是「違規」？

「特徵碼計數」和「違規」都與任何特定請求期間觸發的特徵碼的嚴重程度和數量有關，無論是由於特徵碼檔案、模組、輔助規則還是其他原因。 但是，「特徵碼計數」僅針對該特定請求存在，而「違規」可以在由 `default_tracktime` 決定的時長內，跨任意數量的請求持續存在。

這確保了當請求因足夠數量的違規而被阻止時，來自同一源的後續請求也可以被阻止。

#### <a name="BLOCK_HOSTNAMES"></a>CIDRAM 可以阻止主機名稱嗎？

可以。這可以透過建立輔助規則或自訂模組來實現。

![阻止主機名稱的輔助規則](https://raw.githubusercontent.com/CIDRAM/Docs/master/assets/auxrule_block_hostname.png)

#### <a name="WHAT_CAN_I_USE_FOR_DEFAULT_DNS"></a>在「default_dns」中我可以使用什麼？

通常，任何可靠 DNS 伺服器的 IP 都應該足夠。 如果您正在尋找建議，[public-dns.info](https://public-dns.info/) 和 [OpenNIC](https://servers.opennic.org/) 提供已知公共 DNS 伺服器的廣泛列表。 或者，請參閱下表：

IP | 營運商
---|---
`1.1.1.1` | [Cloudflare](https://www.cloudflare.com/learning/dns/what-is-1.1.1.1/)
`8.8.4.4`<br />`8.8.8.8`<br />`2001:4860:4860::8844`<br />`2001:4860:4860::8888` | [Google Public DNS](https://developers.google.com/speed/public-dns/)
`9.9.9.9`<br />`149.112.112.112` | [Quad9 DNS](https://www.quad9.net/)
`84.200.69.80`<br />`84.200.70.40`<br />`2001:1608:10:25::1c04:b12f`<br />`2001:1608:10:25::9249:d69b` | [DNS.WATCH](https://dns.watch/index)
`208.67.220.220`<br />`208.67.222.220`<br />`208.67.222.222` | [OpenDNS Home](https://www.opendns.com/)
`77.88.8.1`<br />`77.88.8.8`<br />`2a02:6b8::feed:0ff`<br />`2a02:6b8:0:1::feed:0ff` | [Yandex.DNS](https://dns.yandex.com/advanced/)
`8.20.247.20`<br />`8.26.56.26` | [Comodo Secure DNS](https://www.comodo.com/secure-dns/)
`216.146.35.35`<br />`216.146.36.36` | [Dyn](https://help.dyn.com/internet-guide-setup/)
`64.6.64.6`<br />`64.6.65.6` | [Verisign Public DNS](https://www.verisign.com/en_US/security-services/public-dns/index.xhtml)
`37.235.1.174`<br />`37.235.1.177`<br />`45.33.97.5`<br />`172.104.237.57`<br />`172.104.49.100` | [FreeDNS](https://freedns.zone/en/)
`156.154.70.1`<br />`156.154.71.1`<br />`2610:a1:1018::1`<br />`2610:a1:1019::1` | [Neustar Security](https://www.security.neustar/dns-services/free-recursive-dns-service)
`45.32.36.36`<br />`45.77.165.194` | [Fourth Estate](https://dns.fourthestate.co/)
`74.82.42.42` | [Hurricane Electric](https://dns.he.net/)
`195.46.39.39`<br />`195.46.39.40` | [SafeDNS](https://www.safedns.com/en/features/)
`89.233.43.71`<br />`91.239.100.100`<br />`2001:67c:28a4::`<br />`2a01:3a0:53:53::` | [UncensoredDNS](https://blog.uncensoreddns.org/)
`208.76.50.50`<br />`208.76.51.51` | [SmartViper](https://www.markosweb.com/free-dns/)

*注意：對於任何列出的 DNS 服務或其他服務，我都不對其隱私慣例、安全性、有效性或可靠性作出任何聲明或保證。 在作出相關決定時，請自行研究。*

#### <a name="PROTECT_OTHER_THINGS"></a>我可以將 CIDRAM 用於保護網站以外的其他用途嗎（例如電子郵件伺服器、FTP、SSH、IRC 等）？

從法律上講可以，但從技術和實際角度來看，並不建議這樣做。 我們的許可證並不限制哪些技術可以實施 CIDRAM，但 CIDRAM 是一種 WAF（Web 應用程式防火牆），始終旨在保護網站。 由於它在設計時並未考慮其他技術，因此不太可能為其他技術提供有效或可靠的保護；實施可能會很困難，而且假陽性和漏檢的風險非常高。

#### <a name="CDN_CACHING_PROBLEMS"></a>如果我在使用CDN 或快取服務的同時使用CIDRAM，會發生問題嗎？

也許。 這取決於相關服務的性質以及您如何使用它。 通常，如果您只快取靜態資源（例如圖片、CSS 等；即任何通常不會隨時間變化的內容），應該不會有任何問題。 但是，如果您快取的是一般情況下會在請求時動態產生的資料，或者快取的是 POST 請求的結果，就可能出現問題（這實際上會使您的網站及其環境變成強制靜態，而 CIDRAM 在強制靜態環境中不太可能帶來任何有意義的好處）。 根據您使用的 CDN 或快取服務，CIDRAM 也可能有特定的設定要求（您需要確保針對所用的 CDN 或快取服務正確設定 CIDRAM）。 未能正確設定 CIDRAM 可能會導致嚴重的假陽性和漏檢。

#### <a name="DDOS_ATTACKS"></a>CIDRAM會保護我的網站免受DDoS攻擊嗎？

簡而言之：不能。

稍微詳細一點的回答：CIDRAM 有助於減少不良流量可能對您的網站造成的影響（從而降低網站的頻寬成本），有助於減少不良流量可能對您的硬體造成的影響（例如伺服器的請求處理和服務能力），還可以幫助減少與不良流量相關的各種其他潛在負面影響。 不過，要理解這個問題，必須記住兩件重要的事情。

首先，CIDRAM 是一個 PHP 套件，因此運作在安裝了 PHP 的機器上。 這意味著 CIDRAM 只能在伺服器已經收到請求之後才能看到並阻止該請求。 其次，有效的 DDoS 緩解應該在請求到達 DDoS 攻擊所針對的伺服器之前對其進行過濾。 理想情況下，應當在攻擊流量到達目標伺服器之前，透過能夠丟棄或重新路由相關流量的解決方案來偵測和緩解 DDoS 攻擊。

這可以透過專用的本地部署硬體解決方案、基於雲端的解決方案（例如專用的 DDoS 緩解服務、透過抗 DDoS 網路路由網域的 DNS、基於雲端的過濾），或上述方式的某種組合來實現。 無論如何，這個話題過於複雜，僅用一兩段話無法徹底解釋清楚，所以如果您想深入了解，我建議您進一步研究。 在進一步了解 DDoS 攻擊的本質後，這個回答會更有意義。

#### <a name="CHANGE_COMPONENT_SORT_ORDER"></a>當我透過更新頁面啟用或停用模組或特徵碼檔案時，它們會在配置中按字母數字順序排列。 我可以改變它們的排序方式嗎？

可以。 如果您需要強制某些檔案按特定順序執行，可以在列出這些檔案的設定指令中，在檔案名稱之前加入一些任意資料，並用冒號分隔。 當更新頁面隨後再次對檔案進行排序時，這些新增的任意資料會影響排序順序，從而使檔案按您想要的順序執行，而且無需重新命名任何檔案。

例如，假設配置指令包含如下列出的檔案：

```YAML
modules: |
 file1.php
 file2.php
 file3.php
 file4.php
 file5.php
```

如果您希望先執行 `file3.php`，可以在檔案名稱前加入類似 `aaa:` 的內容：

```YAML
modules: |
 file1.php
 file2.php
 aaa:file3.php
 file4.php
 file5.php
```

然後，如果啟用了新檔案 `file6.php`，當更新頁面再次對它們進行排序時，最終應如下所示：

```YAML
modules: |
 aaa:file3.php
 file1.php
 file2.php
 file4.php
 file5.php
 file6.php
```

停用檔案時的情況也是如此。 反過來，如果您希望檔案最後執行，可以在檔案名稱前加入類似 `zzz:` 的內容。 無論哪種情況，都不需要重新命名相關檔案。

#### <a name="HOW_TO_USE_PDO"></a>「PDO DSN」 是什麼？如何將 PDO 與 CIDRAM 一起使用？

「PDO」 是 「[PHP Data Objects](https://www.php.net/manual/zh/intro.pdo.php)」 的首字母縮寫（它的意思是「PHP 資料物件」）。 它為PHP提供了一個介面，使其能夠連接到各種 PHP 應用程式通常使用的某些資料庫系統。

「DSN」 是 「[data source name](https://en.wikipedia.org/wiki/Data_source_name)」 的首字母縮寫（它的意思是「資料源名稱」）。 「PDO DSN」向PDO描述了它應如何連接到資料庫。

CIDRAM 可以選擇使用 PDO 進行快取。 要使其正常運作，您需要相應地設定 CIDRAM（啟用 PDO），為 CIDRAM 建立一個要使用的新資料庫（如果您尚未確定要供 CIDRAM 使用的資料庫），並按照下面描述的結構在資料庫中建立一個新資料表。

當資料庫連線成功，但必要的資料表不存在時，CIDRAM 會嘗試自動建立該資料表。 但是，此行為尚未經過廣泛測試，因此無法保證成功。

當然，這僅在您確實希望 CIDRAM 使用 PDO 時適用。 如果您對 CIDRAM 使用平面檔案快取（按其預設設定）或所提供的任何其他快取選項感到滿意，就無需設定任何資料庫或資料表。

下面描述的結構使用「cidram」作為其資料庫名稱，但您可以使用任何想要的資料庫名稱，只要在 DSN 設定中使用相同的名稱即可。

```
╔══════════════════════════════════════════════╗
║ DATABASE "cidram"                            ║
║ │╔═══════════════════════════════════════════╩═════╗
║ └╫─TABLE "Cache" (UTF-8)                           ║
║  ╠═╪═FIELD══CHARSET═DATATYPE═════KEY══NULL═DEFAULT═╣
║  ║ ├─"Key"──UTF-8───VARCHAR(128)─PRI──×────×       ║
║  ║ ├─"Data"─UTF-8───TEXT─────────×────×────×       ║
╚══╣ └─"Time"─×───────INT(>=10)────×────×────×       ║
   ╚═════════════════════════════════════════════════╝
```

CIDRAM 的 `pdo_dsn` 應配置如下。

```
取決於所使用的資料庫驅動程式……
├─4d （警告：實驗性，未經測試，不建議！）
│ │
│ │         ╔═══════╗
│ └─4D:host=localhost;charset=UTF-8
│           ╚╤══════╝
│            └用於查詢資料庫的主機。
├─cubrid
│ │
│ │             ╔═══════╗      ╔═══╗        ╔═════╗
│ └─cubrid:host=localhost;port=33000;dbname=example
│               ╚╤══════╝      ╚╤══╝        ╚╤════╝
│                │              │            └要使用的資料庫名稱。
│                │              │
│                │              └用於連接主機的連接埠號。
│                │
│                └用於查詢資料庫的主機。
├─dblib
│ │
│ │ ╔═══╗      ╔═══════╗        ╔═════╗
│ └─dblib:host=localhost;dbname=example
│   ╚╤══╝      ╚╤══════╝        ╚╤════╝
│    │          │                └要使用的資料庫名稱。
│    │          │
│    │          └用於查詢資料庫的主機。
│    │
│    └可能的值：「mssql」、「sybase」、「dblib」。
├─firebird
│ │
│ │                 ╔═══════════════════╗
│ └─firebird:dbname=/path/to/database.fdb
│                   ╚╤══════════════════╝
│                    ├可以是本地資料庫檔案的路徑。
│                    │
│                    ├也可以指定主機和連接埠號。
│                    │
│                    └如果要使用此功能，請參閱 Firebird 文件。
├─ibm
│ │
│ │         ╔═════╗
│ └─ibm:DSN=example
│           ╚╤════╝
│            └要連接的已編目資料庫。
├─informix
│ │
│ │              ╔═════╗
│ └─informix:DSN=example
│                ╚╤════╝
│                 └要連接的已編目資料庫。
├─mysql （最推薦！）
│ │
│ │              ╔═════╗      ╔═══════╗      ╔══╗
│ └─mysql:dbname=example;host=localhost;port=3306
│                ╚╤════╝      ╚╤══════╝      ╚╤═╝
│                 │            │              └用於連接主機的連接埠號。
│                 │            │
│                 │            └用於查詢資料庫的主機。
│                 │
│                 └要使用的資料庫名稱。
├─oci
│ │
│ │            ╔═════╗
│ └─oci:dbname=example
│              ╚╤════╝
│               ├可以參考特定的已編目資料庫。
│               │
│               ├也可以指定主機和連接埠號。
│               │
│               └如果要使用此功能，請參閱 Oracle 文件。
├─odbc
│ │
│ │      ╔═════╗
│ └─odbc:example
│        ╚╤════╝
│         ├可以參考特定的已編目資料庫。
│         │
│         ├也可以指定主機和連接埠號。
│         │
│         └如果要使用此功能，請參閱 ODBC/DB2 文件。
├─pgsql
│ │
│ │            ╔═══════╗      ╔══╗        ╔═════╗
│ └─pgsql:host=localhost;port=5432;dbname=example
│              ╚╤══════╝      ╚╤═╝        ╚╤════╝
│               │              │           └要使用的資料庫名稱。
│               │              │
│               │              └用於連接主機的連接埠號。
│               │
│               └用於查詢資料庫的主機。
├─sqlite
│ │
│ │        ╔════════╗
│ └─sqlite:example.db
│          ╚╤═══════╝
│           └要使用的本地資料庫檔案路徑。
└─sqlsrv
  │
  │               ╔═══════╗ ╔══╗          ╔═════╗
  └─sqlsrv:Server=localhost,1521;Database=example
                  ╚╤══════╝ ╚╤═╝          ╚╤════╝
                   │         │             └要使用的資料庫名稱。
                   │         │
                   │         └用於連接主機的連接埠號。
                   │
                   └用於查詢資料庫的主機。
```

如果不確定 DSN 的某個部分該填什麼，請先檢查它在不做任何更改的情況下是否能正常運作。

請注意， `pdo_username` 和 `pdo_password` 應與您為資料庫選擇的使用者名稱和密碼相同。

#### <a name="BLOCK_CRON"></a>CIDRAM 正在阻止 cron 任務。 如何解決這個問題？

如果您為 cron 任務使用專門的檔案，並且該檔案在一般使用者請求期間不需要被呼叫（即在 cron 任務情境之外），那麼解決此問題最直接的方法就是確保在 cron 任務期間完全不執行 CIDRAM（即不要讓 CIDRAM 掛接到負責處理 cron 任務的檔案上）。

或者，如果無法做到這一點，但您的 cron 伺服器的 IP 位址相對固定且可預測，您可以嘗試將該 IP 位址列入白名單：在自訂特徵碼檔案中為其建立白名單特徵碼，或建立一條輔助規則將其列入白名單。 如果您的 cron 伺服器的 IP 位址定期輪換且不太可預測，但仍來自同一個特定網路，您可以嘗試在 `ignore.dat` 檔案中列出負責阻止它的特徵碼章節的名稱。

如果您已嘗試以上方法仍無法解決問題，或需要進一步協助，請在 CIDRAM 的 issues 頁面建立一個新的 issue。

#### <a name="SIGNATURE_LIMIT_AND_MARKED"></a>對於驗證碼，「在特徵碼限制之內」和「已標記為使用」分別是什麼意思？

這些術語出現在 `captcha➡usemode` 選項的說明中。

每次觸發特徵碼時，請求的「特徵碼計數」都會增加 1（旁路會使其減少）。 當請求的特徵碼計數不超過 `captcha➡signature_limit` 時，該請求即處於 __特徵碼限制之內__。 例如，當限制為 `1` 時，觸發了一個特徵碼的被阻止請求可以獲得驗證碼，但觸發了兩個特徵碼的被阻止請求則無法獲得。 這使驗證碼可以提供給僅稍有可疑的請求，而不會提供給因多個原因被阻止的請求。

當某個功能專門為該驗證碼選擇了此請求時（例如，某條輔助規則啟用了針對該驗證碼的 **標記為使用** 選項），該請求就 __被標記為使用__ 該驗證碼。 使用 `usemode` 2 時，被阻止的請求只有在其已標記為使用時才會獲得驗證碼。 使用 `usemode` 5 時，被阻止的請求同樣如此，而未阻止的請求也會獲得驗證碼。

---


### 9. <a name="SECTION9"></a>法律資訊

#### 9.0 章節前言

本節旨在說明有關該軟體包使用和實施的可能法律考慮事項，並提供一些相關的基礎資訊。 對於某些使用者來說，這可能是確保遵守其營運所在國家可能存在的任何法律要求的重要手段。 一些使用者可能需要根據這些資訊調整其網站政策。

請注意，我（軟體包作者）不是律師，也不是任何形式的合格法律專業人員。 因此，我沒有法律資格提供法律建議。 此外，在某些情況下，不同國家和地區的具體法律要求可能會有所不同。 這些不同的法律要求有時可能會相互衝突（例如：支援[隱私權](https://zh.wikipedia.org/wiki/%E9%9A%B1%E7%A7%81%E6%AC%8A_(%E8%87%BA%E7%81%A3))和[被遺忘權](https://zh.wikipedia.org/wiki/%E8%A2%AB%E9%81%BA%E5%BF%98%E6%AC%8A)的國家，與支援延長資料保留的國家相比）。 還應考慮到，對軟體包的存取並不限於特定的國家或司法管轄區，因此軟體包的使用者群很可能在地理上具有多樣性。 考量上述因素，我無法就所有方面、對所有使用者說明「法律合規」意味著什麼。 不過，我希望這裡的資訊能夠幫助您自行判斷，在軟體包的脈絡中，您必須做什麼才能維持法律合規。 如果您對此處的資訊有任何疑問或擔憂，或者需要從法律角度獲得更多幫助和建議，我建議您諮詢合格的法律專業人員。

#### 9.1 法律責任

正如軟體包授權已聲明的那樣，本軟體包不提供任何擔保。 這包括（但不限於）所有責任範圍。 本軟體包是為您的方便而提供，希望它能有助於您並為您帶來一些益處。 但是，使用或實施該軟體包是您自己的選擇。 您不是被迫使用或實施該軟體包，但是當您這樣做時，您需要對該決定負責。 對於您所做決定的後果，我以及任何其他軟體包貢獻者均不承擔法律責任，無論是直接的、間接的、暗示的還是其他方式的。

#### 9.2 第三方

取決於其確切的配置和實施，在某些情況下，該軟體包可能與第三方進行通信和共享資訊。 在某些情況下，某些司法管轄區可能會將此資訊定義為「[個人可識別資訊](https://zh.wikipedia.org/wiki/%E5%80%8B%E4%BA%BA%E5%8F%AF%E8%AD%98%E5%88%A5%E8%B3%87%E8%A8%8A)」（PII）。

這些資訊可能如何被這些第三方使用，受這些第三方制定的各項政策約束，超出了本文檔的範圍。 不過，在所有這些情況下，都可以停用與這些第三方分享資訊的功能。 如果您選擇啟用該功能，則有責任自行研究您對此可能存在的任何疑慮（例如，您對這些第三方在隱私、安全以及 PII 使用方面的做法有所擔心）。 如果存在任何疑問，或者您對這些第三方在 PII 方面的行為不滿意，最好不要與這些第三方分享任何資訊。

為求透明，以下說明所共用的資訊類型以及與誰共用。

##### 9.2.0 主機名稱查詢

如果您使用任何旨在與主機名稱配合使用的功能或模組（例如「不良主機封鎖模組」、「tor project exit nodes block module」或「搜尋引擎驗證」），CIDRAM 需要能夠以某種方式取得入站請求的主機名稱。 通常，它會向 DNS 伺服器查詢入站請求 IP 位址的主機名稱，或透過安裝 CIDRAM 的系統所提供的功能來請求該資訊（這通常稱為「主機名稱查詢」）。 預設定義的 DNS 伺服器屬於 [Google DNS](https://dns.google.com/) 服務（但可以透過配置輕鬆更改）。 與之通訊的具體服務是可設定的，並取決於您如何配置軟體包。 在使用安裝 CIDRAM 的系統所提供的功能時，您需要聯絡系統管理員，以確定主機名稱查詢使用哪些路由。 透過避免受影響的模組或根據您的需要修改軟體包配置，可以防止 CIDRAM 進行主機名稱查詢。

*相關配置指令：*
- `general` -> `allow_gethostbyaddr_lookup`
- `general` -> `default_dns`
- `general` -> `force_hostname_lookup`
- `verification` -> `other`
- `verification` -> `search_engines`
- `verification` -> `social_media`

##### 9.2.1 搜尋引擎驗證和社群媒體驗證

當啟用搜尋引擎驗證時，CIDRAM 會嘗試執行「正向 DNS 查詢」以驗證聲稱源自搜尋引擎的請求是否真實。 同樣，當啟用社交媒體驗證時，CIDRAM 對表面上是社交媒體的請求也做同樣的處理。 為此，它使用 [Google DNS](https://dns.google.com/) 服務嘗試從這些入站請求的主機名稱解析 IP 位址（在這個過程中，這些入站請求的主機名稱與服務共享）。

*相關配置指令：*
- `verification` -> `other`
- `verification` -> `search_engines`
- `verification` -> `social_media`

##### 9.2.2 CAPTCHA

CIDRAM 支援 CAPTCHA。 這些功能需要 API 金鑰才能正常運作。 預設情況下處於停用狀態，但可以透過設定所需的 API 金鑰來啟用。 啟用後，該服務可能與 CIDRAM 或使用者的瀏覽器之間發生通訊。 這可能涉及通訊資訊，例如使用者的 IP 位址、使用者代理、作業系統，以及請求中可用的其他詳細資訊。

##### 9.2.3 STOP FORUM SPAM （停止論壇垃圾郵件）

[Stop Forum Spam](https://www.stopforumspam.com/) 是一個出色的免費服務，可以幫助保護論壇、部落格和網站免受垃圾郵件寄件者的侵擾。 它提供已知垃圾郵件寄件者的資料庫，以及一個可用於檢查某個 IP 位址、使用者名稱或電子郵件地址是否列於其資料庫中的 API。

CIDRAM 提供了一個可選模組，它使用該 API 來檢查入站請求的 IP 位址是否屬於可疑的垃圾郵件寄件者。 安裝並啟用該模組後，將根據模組的設定和預期用途與相應服務分享使用者的 IP 位址。

##### 9.2.4 ABUSEIPDB

CIDRAM 提供了一個可選模組，用於使用 [AbuseIPDB](https://www.abuseipdb.com/) API 阻止濫用性 IP 位址。 安裝並啟用該模組後，將根據模組的設定和預期用途與相應服務分享使用者的 IP 位址。

##### 9.2.5 BGPVIEW, IP2LOCATION.IO, IP-API, VPNDETECTION

CIDRAM 提供可選模組，用於使用 [BGPView](https://bgpview.io/)、[IP2Location.io](https://www.ip2location.io/)、[IP-API](https://ip-api.com/) 以及 [VPNDetection](https://app.vpndetection.io/) API 執行 ASN 和國家代碼查詢。 這些查詢使我們能夠根據請求的 ASN 或來源國家來阻止或將請求加入白名單。 安裝並啟用其中任一模組後，將根據模組的設定和預期用途與相應服務分享使用者的 IP 位址。

##### 9.2.6 PROJECT HONEYPOT

CIDRAM 提供了一個可選模組，用於使用 [Project Honeypot](https://www.projecthoneypot.org/) API 阻止濫用性 IP 位址。 安裝並啟用該模組後，將根據模組的設定和預期用途與相應服務分享使用者的 IP 位址。

#### 9.3 日誌記錄

由於多種原因，日誌記錄是 CIDRAM 的重要組成部分。 如果導致誤報的阻止事件未被記錄，則可能難以診斷和解決誤報。 當未記錄阻止事件時，可能很難確定 CIDRAM 在某些情況下的表現如何，也難以確定其不足之處，以及可能需要更改哪些配置或特徵碼，以使其繼續按預期運作。 無論如何，部分使用者可能不希望記錄日誌，並且它仍然是完全可選的。 在 CIDRAM 中，預設情況下，日誌記錄處於停用狀態。 要啟用它，必須相應地配置 CIDRAM。

另外，日誌記錄是否合法以及在多大程度上合法（例如，可以記錄哪些類型的資訊、可以保存多久、在什麼情況下可以記錄），可能因司法管轄區和 CIDRAM 的實施脈絡而異（例如，您是以個人身分還是公司實體身分營運，以及是以商業還是非商業方式營運）。 因此，仔細閱讀本節可能對您有用。

CIDRAM 可以執行多種類型的日誌記錄。 不同類型的日誌記錄出於不同原因，涉及不同類型的資訊。

##### 9.3.0 阻止事件

CIDRAM 可以執行的主要日誌記錄類型與「阻止事件」有關。 當 CIDRAM 阻止請求時會發生這種日誌記錄類型，並且可以以三種不同的格式提供：
- 人類可讀的日誌檔案。
- Apache 風格的日誌檔案。
- 序列化日誌檔案。

記錄到人類可讀日誌檔案的阻止事件通常如下所示：

```
ID：1234
腳本版本：CIDRAM v1.6.0
日期/時間：Day, dd Mon 20xx hh:ii:ss +0000
IP 位址：x.x.x.x
主機名稱：dns.hostname.tld
特徵碼計數：1
特徵碼參考：x.x.x.x/xx
為什麼被阻止：雲端服務 ("網路名稱", Lxx:Fx, [XX])!
使用者代理：Mozilla/5.0 (Windows NT 6.1; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/66.0.3359.181 Safari/537.36
重建 URI：https://your-site.tld/index.php
CAPTCHA 狀態：已啟用。
```

同一阻止事件記錄到 Apache 樣式的日誌檔案後，通常如下所示：

```
x.x.x.x - - [Day, dd Mon 20xx hh:ii:ss +0000] "GET /index.php HTTP/1.1" 200 xxxx "-" "Mozilla/5.0 (Windows NT 6.1; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/66.0.3359.181 Safari/537.36"
```

阻止事件記錄通常包括以下資訊：
- 阻止事件的 ID 編號。
- 目前正在使用的 CIDRAM 版本。
- 阻止事件發生的日期和時間。
- 被阻止請求的 IP 位址。
- 被阻止請求的 IP 位址的主機名稱（如果可用）。
- 請求觸發的特徵碼數量。
- 觸發的特徵碼引用。
- 阻止事件的原因及相關的基本除錯資訊。
- 被阻止請求的使用者代理（即請求實體在請求中如何標識自身）。
- 最初請求的資源識別碼的重建結果。
- 目前請求的 CAPTCHA 狀態（相關時）。

*此類日誌記錄所對應的設定指令，適用於以下三種格式中的每一種：*
- `logging` -> `apache_style_log`
- `logging` -> `serialised_log`
- `logging` -> `standard_log`

當這些指令保留為空時，這種類型的日誌記錄將保持停用狀態。

##### 9.3.1 CAPTCHA 日誌記錄

此類日誌記錄特定於 CAPTCHA 執行個體，僅在使用者嘗試完成 CAPTCHA 執行個體時才會發生。

CAPTCHA 日誌條目包含嘗試完成 CAPTCHA 執行個體的使用者的 IP 位址，嘗試發生的日期和時間以及 CAPTCHA 狀態。 CAPTCHA 日誌條目通常如下所示：

```
IP 位址：x.x.x.x - 日期/時間：Day, dd Mon 20xx hh:ii:ss +0000 - CAPTCHA 狀態：已通過！
```

*負責CAPTCHA 日誌記錄的配置指令是：*
- `captcha` -> `log`

##### 9.3.2 前端日誌記錄

此類日誌記錄涉及前端登入嘗試，僅在使用者嘗試登入前端時才會發生（假設啟用了前端存取）。

前端日誌條目包含嘗試登入的使用者的 IP 位址，嘗試發生的日期和時間以及該次嘗試的結果（登入成功或失敗）。 前端日誌條目通常如下所示：

```
x.x.x.x - Day, dd Mon 20xx hh:ii:ss +0000 - "admin" - 已登入。
```

*負責前端日誌記錄的配置指令是：*
- `frontend` -> `frontend_log`

##### 9.3.3 日誌輪替

您可能希望在一段時間後清除日誌，或者可能被法律要求這樣做（即，您合法保留日誌的時間可能受法律限制）。 您可以透過在日誌檔案名稱中包含日期/時間標記（如軟體包設定所指定；例如，`{yyyy}-{mm}-{dd}.log`），然後啟用日誌輪替來實現此目的（日誌輪替允許您在超出指定限制時對日誌檔案執行某些操作）。

例如：如果法律要求我在 30 天後刪除日誌，我可以在我的日誌檔案的名稱中指定 `{dd}.log` （`{dd}` 代表天），將 `log_rotation_limit` 的值設定為 30，並將 `log_rotation_action` 的值設置為 `Delete`。

相反，如果您需要長時間保留日誌，您可以選擇完全不使用日誌輪替，或者將 `log_rotation_action` 的值設定為 `Archive`，以壓縮日誌檔案，從而減少它們佔用的磁碟空間總量。

*相關配置指令：*
- `logging` -> `log_rotation_action`
- `logging` -> `log_rotation_limit`

##### 9.3.4 日誌截斷

如有需要，您也可以在日誌檔案超過特定大小時對其進行截斷。

*相關配置指令：*
- `logging` -> `truncate`

##### 9.3.5 IP 位址假名化

首先，如果您不熟悉這個術語，「假名化」是指對個人資料進行處理，使其在沒有補充資訊的情況下無法再與任何特定的「資料主體」關聯，並且此類補充資訊被單獨保存，同時採取技術和組織措施，確保個人資料不能被識別到任何自然人。

以下資源可以幫助更詳細地解釋它：
- [[trust-hub.com] What is pseudonymisation?](https://www.trust-hub.com/news/what-is-pseudonymisation/)
- [[Wikipedia] 假名化](https://zh.wikipedia.org/wiki/%E5%81%87%E5%90%8D%E5%8C%96)

在某些情況下，您可能在法律上被要求對所收集、處理或儲存的任何 PII 進行假名化或匿名化。 雖然這個概念已經存在多年，但 GDPR/DSGVO 明確提到並特別鼓勵「假名化」。

如果您希望，CIDRAM 可以在記錄日誌時對 IP 位址進行假名化。 此時，IPv4 位址的最後八位元組，以及 IPv6 位址的第二部分之後的所有內容，將由「x」表示（這實際上會將 IPv4 位址歸併到其所屬第 24 個子網的初始位址，並將 IPv6 位址歸併到其所屬第 32 個子網的初始位址）。

*注意：CIDRAM 的 IP 位址假名化過程不會影響 CIDRAM 的 IP 追蹤功能。 如果這對您來說是個問題，最好完全停用 IP 追蹤。*

*相關配置指令：*
- `legal` -> `pseudonymise_ip_addresses`

##### 9.3.6 省略日誌資訊

如果您希望完全避免記錄某些類型的資訊，也可以進行相應設定。 在設定頁面上，請參閱 `fields` 設定指令，以控制哪些欄位出現在日誌項目和「拒絕存取」頁面上。

![fields](https://raw.githubusercontent.com/CIDRAM/Docs/master/assets/fields.png)

*注意：當完全不將 IP 位址記入日誌時，就沒有理由對 IP 位址進行假名化。*

*相關配置指令：*
- `general` -> `fields`

##### 9.3.7 統計

CIDRAM 可以選擇性地追蹤統計資訊，例如自特定時間以來發生的阻止事件或 CAPTCHA 執行個體的總數。 預設情況下此功能為停用狀態，但可以透過軟體包設定啟用此功能。 此功能僅追蹤發生的事件總數，不包括有關特定事件的任何資訊（因此，不應被視為 PII）。

*相關配置指令：*
- `general` -> `statistics`

##### 9.3.8 加密

CIDRAM 不[加密](https://zh.wikipedia.org/wiki/%E5%8A%A0%E5%AF%86)其快取或任何日誌資訊。 將來可能會引入快取和日誌加密，但目前沒有任何具體計畫。 如果您擔心未經授權的第三方可能存取 CIDRAM 中可能包含 PII 或敏感資訊的部分（例如快取或日誌），我建議不要將 CIDRAM 安裝在可公開存取的位置（例如，將 CIDRAM 安裝在大多數標準網頁伺服器都有的標準 `public_html` 目錄或等效目錄之外），並建議對 CIDRAM 所在目錄（尤其是 vault 目錄）實施適當嚴格的權限限制。 如果這還不足以消除您的疑慮，請設定 CIDRAM，使其從一開始就不收集或記錄令您擔憂的資訊類型（例如，停用日誌記錄）。

#### 9.4 COOKIE

CIDRAM 在其程式碼庫的兩處設定 [cookie](https://zh.wikipedia.org/wiki/Cookie)。 首先，根據 `lockto` 的設定方式，CIDRAM 可能會設定一個cookie來記住使用者何時完成了 CAPTCHA。 其次，當使用者成功登入前端時，CIDRAM 會設定 cookie，以便在後續請求中記住使用者（即，cookie用於向登入工作階段驗證使用者的身分）。

在這兩種情況下，都會（在適用時）醒目地顯示 cookie 警告，提醒使用者如果執行相關操作，將會設定 cookie。 程式碼庫的其他任何位置均不會設定 cookie。

*注意：在某些司法管轄區中，「不可見的」 CAPTCHA API 可能與 cookie 法律不相容，任何受此類法律約束的網站都應避免使用此 API。 選擇改用其他提供的 API，或完全停用 CAPTCHA，可能是更可取的選擇。*

*相關配置指令：*
- `captcha` -> `lockto`
- `captcha` -> `api`

#### 9.5 行銷和廣告

CIDRAM 不收集或處理任何資訊用於行銷或廣告目的，既不銷售也不從任何收集或記錄的資訊中獲利。 CIDRAM 不是商業企業，也不涉及任何商業利益，因此做這些事情沒有任何意義。 自專案開始以來就一直如此，今天仍然如此。 此外，這樣做將與整個專案的精神和預期目的相悖，並且只要我繼續維護專案，永遠不會發生。

#### 9.6 隱私政策

在某些情況下，您可能需要依法在您網站的所有頁面和部分上清楚地顯示您的隱私政策連結。 這對於確保使用者充分了解您的隱私慣例、您所蒐集的個人可識別資訊類型以及您打算如何使用這些資訊，可能很重要。 為了能夠在 CIDRAM 的「拒絕存取」頁面上包含這樣的連結，提供了配置指令來指定隱私政策的 URL。

*注意：強烈建議不要讓您的隱私政策頁面受 CIDRAM 保護。 如果 CIDRAM 保護您的隱私政策頁面，而被 CIDRAM 阻止的使用者點擊隱私政策的連結，他們將再次被阻止，無法看到您的隱私政策。 理想情況下，您應連結到隱私政策的靜態副本，例如不受 CIDRAM 保護的 HTML 頁面或純文字檔案。*

*相關配置指令：*
- `legal` -> `privacy_policy`

#### 9.7 GDPR/DSGVO

「一般資料保護規則」（GDPR）是歐盟法規，自 2018 年 5 月 25 日起生效。 該法規的主要目標是賦予歐盟公民和居民對其個人資料的控制權，並統一歐盟內有關隱私和個人資料的法規。

該法規包含有關處理任何歐盟「資料主體」（任何已識別或可識別的自然人）的「[個人身份資訊](https://zh.wikipedia.org/wiki/%E5%80%8B%E4%BA%BA%E5%8F%AF%E8%AD%98%E5%88%A5%E8%B3%87%E8%A8%8A)」（PII）的具體規定。 要符合該規則，「企業」（按照法規的定義）以及任何相關的系統和流程必須預設實現「隱私始於設計」，必須使用盡可能高的隱私設定，必須對任何儲存或處理的資訊實施必要的保護措施（包括但不限於對資料進行假名化或完全匿名化），必須清晰且無歧義地聲明其蒐集的資料類型、處理方式、處理原因、保留時長，以及是否與任何第三方分享這些資料、與第三方分享的資料類型、分享方式、分享原因等。

只有在具備該規則所規定的合法依據時，才可以處理資料。 一般而言，這意味著要在合法基礎上處理資料主體的資料，必須遵守法律義務，或僅在取得資料主體明確、充分知情且無歧義的同意之後才能進行。

由於該規則的各個方面可能會隨時間演變，並為了避免過時資訊的傳播，從權威來源了解該規則可能更好，而不是簡單地在軟體包文件中包含相關資訊（這些資訊最終可能會過時）。

以下是一些推薦用於了解更多資訊的資源：
- [什麼是GDPR歐盟個人資料保護法？GDPR會怎麼影響Google Analytics資料保留| SHOPLINE 電商教室](https://blog.shopline.hk/google-analytics-gdpr/)
- [REGULATION (EU) 2016/679 OF THE EUROPEAN PARLIAMENT AND OF THE COUNCIL](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=celex:32016R0679)

---


### 10. <a name="SECTION10"></a>從先前的主要版本升級

#### 10.0 升級到 CIDRAM v3

v3 與先前的主要版本之間存在顯著差異。 特別是，入口點、模組以及更新程式的工作方式有所不同。 因此，從先前的主要版本升級到v3的最佳方法是執行全新安裝。

如果您想保留配置和輔助規則，在開始升級過程之前，前往前端備份頁面。 從那裡，可以匯出配置和輔助規則。 執行匯出將下載一個檔案。 升級到新的主要版本後，該檔案可用於將之前匯出的資料匯入到安裝中。

由於模組結構的差異，舊版本的模組需要重寫才能在 v3 中正常運作。 無法直接遷移。 對於事件來說也是如此。

特徵碼檔案的結構沒有改變，因此舊版本的特徵碼檔案可以直接遷移到 v3，預計不會出現任何問題。

從 v3 開始，模組、特徵碼檔案和事件都有專用目錄（因此它們應分別放入各自的專用目錄，而不是 vault 根目錄）。

一些特徵碼檔案、模組和阻止列表已被棄用並且不可用於 v3。 在大多數情況下，由於自v3以來新增了新功能，因此不需要它們。

輔助規則結構和配置有一些細微的變化，但如果您在前端備份頁面使用匯入/匯出功能，則無需手動執行任何操作。 匯入時，CIDRAM知道需要什麼，並會自動為您處理。

有關v3引入的變更清單（例如，新增的功能、刪除的功能等），請參閱[v3變更日誌](https://github.com/CIDRAM/CIDRAM/blob/v3/Changelog.md#v300)。

#### 10.1 從 CIDRAM v3 之前的版本升級到 CIDRAM v4

參見上文：建議進行全新安裝。

#### 10.2 從 CIDRAM v3 升級到 CIDRAM v4

1. 首先，前往前端更新頁面。 如果有任何可用的更新，請安裝所有更新。 這可確保升級所需的最新程式碼可供使用，並有助於減少更新程式在升級主要版本時所需執行的工作量。

2. 前往前端設定頁面，查詢 __`frontend➡remotes`__。 在清單中，將 `/v3/` 變更為 `/v4/`。 點擊更新。 此變更告訴更新程式在查詢更新時以預期的主要版本為目標。

3. 前往前端備份頁面。 選擇匯出，勾選設定、統計和輔助規則的核取方塊，然後按「OK」下載備份。 請注意，新版包含一些變更。 例如，輔助規則中的「不記錄」操作已被移除（可以使用「禁止日誌記錄」選項來實現相同的效果）。 升級後，您需要將此備份重新匯入 CIDRAM。

4. 返回更新頁面。 現在應該會出現新主要版本的更新。 為了避免逾時，在更新全部內容之前，請先嘗試僅更新 CIDRAM 核心或 CIDRAM 前端（因為兩者相互依賴，更新其中一個應該會自動更新兩者）。 由於前端在主要版本之間的頁面結構和 CSS 樣式有顯著變化，更新後最初可能看起來版面錯亂；這屬於正常現象。 前往其他任意前端頁面並按 Ctrl+F5 嘗試強制重新整理（即讓瀏覽器取得 CSS 樣式和其他周邊資源的最新副本，而不是依賴其快取）。 然後頁面應該正常顯示，如果仍不正常，請嘗試清除瀏覽器的快取。

5. 現在您可以更新其他所有內容。 返回更新頁面。 如果您看到頁面頂部的按鈕，請點擊「全部更新」。

6. 為確保沒有殘留的不良更新（無論過去還是目前），也沒有任何損壞的檔案，請按一下「修復全部」。 這很少會成為一個實際問題，但仍值得作為預防措施執行。

7. 返回前端備份頁面。 選擇匯入，勾選設定、統計和輔助規則的核取方塊，按一下按鈕選擇檔案，找到並選擇您先前下載的備份，然後按「OK」匯入該備份。 CIDRAM將自動執行任何必要的調整以適應變更。

8. 您已完成升級。 新的主要版本不會對特徵碼檔案、模組或事件引入任何更改，因此，升級時無需處理這些內容。 接下來，建議您簡要檢視設定頁面，以了解新主要版本引入的變更（例如新增的功能）。

有關 v4 引入的變更清單（例如，新增功能、移除功能等），請參閱[v4變更日誌](https://github.com/CIDRAM/CIDRAM/blob/v4/Changelog.md#v400)。

---


最後更新：2026 年 12 月 27 日。

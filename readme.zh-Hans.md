## CIDRAM v4 中文（简体）文档。

### 内容
- 1. [前言](#user-content-SECTION1)
- 2. [如何安装](#user-content-SECTION2)
- 3. [如何使用](#user-content-SECTION3)
- 4. [前端管理](#user-content-SECTION4)
- 5. [配置选项](#user-content-SECTION5)
- 6. [特征码格式](#user-content-SECTION6)
- 7. [已知的兼容问题](#user-content-SECTION7)
- 8. [常见问题（FAQ）](#user-content-SECTION8)
- 9. [法律信息](#user-content-SECTION9)
- 10. [从先前的主要版本升级](#user-content-SECTION10)

*Regarding translations: My native language is English. Because this is a free and open-source hobby project which generates zero income, and translatable content is likely to change as the features and functionality supported by the project changes, it doesn't make sense for me to spend money for translations. Because I'm the sole author/developer/maintainer for the project and I'm not a ployglot, any translations I produce are very likely to contain errors. Sorry, but realistically, that won't ever change. If you find any such errors/typos/mistakes/etc, your assistance to correct them would be very much appreciated. Pull requests are invited and encouraged. Otherwise, if you find these errors too much to handle, just stick with the original English source. If a translation is irredeemably incomprehensible, let me know which, and I can delete it. If you're not sure how to perform pull requests, ask. I can help.*

---


### 1. <a name="SECTION1"></a>前言

CIDRAM（无类别域间路由访问管理器）是一个 PHP 脚本，旨在通过阻止源自被视为不良流量来源的 IP 地址的请求来保护网站，此类来源包括（但不限于）来自非人类访问端点、云服务、垃圾邮件发送程序、网络爬虫等的流量。 它的工作方式是：计算入站请求所提供 IP 地址的可能 CIDR，然后尝试将这些可能的 CIDR 与其特征码文件进行匹配（这些特征码文件包含被视为不良流量来源的 IP 地址的 CIDR 列表）；如果找到匹配项，则阻止该请求。

[CIDRAM](https://cidram.github.io/) 版权所有 2016 年及以后，GNU/GPLv2，作者： [Caleb M (Maikuolan)](https://github.com/Maikuolan)。

本脚本是自由软件；您可以根据自由软件基金会发布的 GNU 通用公共许可证（第 2 版或您选择的任何更高版本）的条款重新发布和/或修改它。 本脚本的分发是希望其有用，但不提供任何担保，甚至不提供适销性或特定用途适用性的暗示担保。 有关更多详情，请参阅 GNU 通用公共许可证，该许可证位于 `LICENSE.txt` 文件中，也可从以下地址获取：
- <https://www.gnu.org/licenses/>。
- <https://opensource.org/licenses/>。

CIDRAM 可从以下地址免费下载：
- [GitHub](https://github.com/CIDRAM/CIDRAM).
- [Bitbucket](https://bitbucket.org/Maikuolan/cidram).
- [Codeberg](https://codeberg.org/Maikuolan/CIDRAM).

本文档及其各种译本可在以下地址找到：
- [GitHub](https://github.com/CIDRAM/Docs).
- [Bitbucket](https://bitbucket.org/Maikuolan/cidram-docs).
- [Codeberg](https://codeberg.org/Maikuolan/CIDRAM-Docs).

---


### 2. <a name="SECTION2"></a>如何安装

#### 2.0 手动安装

首先，您需要一个新的 CIDRAM副本。 您可以从[CIDRAM/CIDRAM](https://github.com/CIDRAM/CIDRAM)存储库下载最新版本的 CIDRAM存档。 具体来说，您需要一个“vault”目录的新副本（存档中的所有其他内容都可以安全的删除或忽略）。

在v3之前，必须在公共根目录中的某个位置安装CIDRAM，以便能够访问CIDRAM前端。 但是，从v3开始，这不是必需的。 现在，为了最大限度地提高安全性并防止未经授权访问CIDRAM及其文件，建议将CIDRAM安装在公共根目录之外。 只要PHP 可以访问它，只要它是安全的，只要您对它感到满意，您就可以在任何地方安装CIDRAM。 不再需要将目录名称保留为“vault”，因此您可以将其重命名为您想要的任何名称（但为了方便起见，文档将继续将其称为“vault”目录）。

当您准备好，将“vault”目录上传到您选择的位置，并确保它具有必要的权限，以便PHP能够写入该目录（根据系统，您可能不需要做任何事情，或者您可能需要将CHMOD 755设置为目录，或者如果755有问题，您可以试试777，但不推荐777因为它不太安全）。

接下来，为了让CIDRAM能够保护您的代码库或CMS，您需要创建一个“入口点”。 这样的入口点包括三件事：

1. 在代码库或CMS的适当位置包含“loader.php”文件。
2. 实例化 CIDRAM 核心。
3. 调用“protect”方法。

简单的例子：

```PHP
<?php
require_once '/path/to/the/vault/directory/loader.php';
(new \CIDRAM\CIDRAM\Core())->protect();
```

如果您使用Apache网络服务器并且可以访问`php.ini`，则可以使用`auto_prepend_file`指令在任何PHP请求发出时执行CIDRAM。 在这种情况下，创建入口点的最合适位置是在其自己的文件中，然后您将在`auto_prepend_file`指令中引用该文件。

例子：

`auto_prepend_file = "/path/to/your/entrypoint.php"`

或者在`.htaccess`文件中：

`php_value auto_prepend_file "/path/to/your/entrypoint.php"`

在其他情况下，创建入口点的最合适位置可能是在代码库或CMS中的最早点。 这确保了每当访问您网站上的页面时它总是会执行。 如果您的代码库使用“引导程序”，那么该文件的开头就是一个很好的例子。 如果您的代码库有一个中央文件负责连接到您的数据库，那么该文件的开头将是另一个很好的例子。

#### 2.1 使用 COMPOSER 安装

[CIDRAM 是在Packagist上](https://packagist.org/packages/cidram/cidram)，所以，如果您熟悉Composer，您可以使用Composer安装CIDRAM。

`composer require cidram/cidram`

#### 2.2 为 WORDPRESS 安装

[CIDRAM在WordPress插件数据库中注册](https://wordpress.org/plugins/cidram/)，您可以直接从插件仪表板安装CIDRAM。 您可以像其他插件一样安装，无需额外步骤。

*警告：通过插件仪表板更新 CIDRAM 会导致全新安装！如果您已经自定义了您的安装（更改了您的配置，安装的模块等），在插件仪表板里进行更新时，这些定制将会丢失！日志文件也将丢失！要保留日志文件和自定义，请通过CIDRAM前端更新页面进行更新。*

#### 2.3 配置和定制

强烈建议您检查新安装的配置，以便能够根据需要进行调整。 您可能还想安装其他模块、特征码文件、创建辅助规则、或实施其他自定义，以便您的安装能够最好地满足您的需求。 我建议使用前端来做这些事情。

---


### 3. <a name="SECTION3"></a>如何使用

CIDRAM 应当自动阻止发往您网站的不良请求，除初始安装外无需任何人工干预。

您可以通过修改配置文件和/或特征码文件来自定义配置，并自定义要阻止哪些 CIDR。

CIDRAM 可以手动或通过前端更新。 如果最初是通过 Composer 或 WordPress 安装的，CIDRAM 也可以通过这些方式更新。

---


### 4. <a name="SECTION4"></a>前端管理

#### 4.0 什么是前端。

前端提供了一种方便，轻松的方式来维护，管理和更新CIDRAM安装。 您可以通过日志页面查看，共享和下载日志文件，您可以通过配置页面修改配置，您可以通过更新页面安装和卸载组件，和您可以通过文件管理器上传，下载和修改文件在vault。

#### 4.1 如何访问前端。

与需要为保护网站而创建入口点类似，您还需要为访问前端创建入口点。 这样的入口点包括三件事：

1. 在代码库或CMS的适当位置包含“loader.php”文件。
2. CIDRAM front-end的实例化。
3. 调用“view”方法。

简单的例子：

```PHP
<?php
require_once '/path/to/the/vault/directory/loader.php';
(new \CIDRAM\CIDRAM\FrontEnd())->view();
```

“FrontEnd”类扩展了“Core”类。 这意味着您可以在调用“view”方法之前调用“protect”方法，以阻止可能不需要的流量访问前端。 这样做完全是可选的。

简单的例子：

```PHP
<?php
require_once '/path/to/the/vault/directory/loader.php';
$CIDRAM = new \CIDRAM\CIDRAM\FrontEnd();
$CIDRAM->protect();
$CIDRAM->view();
```

为前端创建入口点的最合适位置是在其自己的专用文件中。 与之前创建的入口点不同，您希望前端入口点只能通过直接请求该入口点所在的特定文件来访问。 因此，您不想在此处使用`auto_prepend_file`或`.htaccess`。

创建前端入口点后，使用浏览器访问它。 应该显示一个登录页面。 在登录页面，输入默认用户名和密码（admin/password），然后按登录按钮。

注意：第一次登录后，为防止未经授权访问前端，您应该立即更改您的用户名和密码！这是非常重要的，因为它可以任意PHP代码上传到您的网站通过前端。

此外，为了获得最佳安全性，强烈建议为所有前端帐户启用“双因素认证”（下面提供的说明）。

#### 4.2 如何使用前端。

每个前端页面上都有说明，用于解释正确的用法和它的预期目的。 如果您需要进一步的解释或帮助，请联系支持。 另外，YouTube上还有一些演示视频。

#### 4.3 2FA（双因素认证）

通过启用双因素认证，可以使前端更加安全。 当登录使用2FA 的帐户时，会向与该帐户关联的电子邮件地址发送电子邮件。 此电子邮件包含“2FA代码”，用户必须输入它（以及他们的用户名和密码），为了能够使用该帐户登录。 这意味着，仅仅获取帐户密码，尚不足以让任何黑客或潜在攻击者登录该帐户，因为他们还需要访问帐户的电子邮件地址才能接收和使用会话的 2FA代码（从而使前端更加安全）。

首先，要启用双因素认证，请使用前端更新页面来安装 PHPMailer 组件。 CIDRAM 使用 PHPMailer 发送电子邮件。

在安装PHPMailer后，您需要通过CIDRAM配置页面或配置文件填充PHPMailer 的配置指令。 有关这些配置指令的更多信息包含在本文档的配置部分中。 在填充PHPMailer配置指令后，将`enable_two_factor`设置为`true`。 此时双因素认证即已启用。

接下来，您需要让CIDRAM知道在使用该帐户登录时将2FA代码发送到何处。 为此，请使用电子邮件地址作为帐户的用户名（例如，`foo@bar.tld`），或者将电子邮件地址作为用户名的一部分包括在内，就像通常发送电子邮件一样（例如，`Foo Bar <foo@bar.tld>`）。

注意：保护您的vault免受未经授权的访问（例如，通过加强服务器的安全性和限制公共访问权限）在此非常重要，因为未经授权访问您的配置文件（存储在您的vault中）可能会暴露您的出站SMTP设置（包括SMTP用户名和密码）。 在启用双因素认证之前，应确保您的vault已正确保护。 如果您无法做到这一点，那么至少应该创建一个专门用于此目的的新电子邮件帐户，为了降低与暴露的 SMTP设置相关的风险。

---


### 5. <a name="SECTION5"></a>配置选项

以下是 CIDRAM 在 `config.yml` 配置文件中可用的指令列表，以及这些指令用途的说明。

```
配置 (v4)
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

#### “general” （类别）
常规配置（任何不属于其他类别的核心配置）。

##### “stages” `[string]`
- 用于执行链各个阶段的控件（是否启用、是否记录错误等）。

```
stages───[启用此阶段？]─[记录此阶段产生的任何错误？]─[此阶段产生的违规是否计入 IP 追踪？]
├─BanCheck ("检查是否被禁止")
├─Tests ("执行特征码文件测试")
├─Modules ("执行模块")
├─SearchEngineVerification ("执行搜索引擎验证")
├─SocialMediaVerification ("执行社交媒体验证")
├─OtherVerification ("执行其他验证")
├─Aux ("执行辅助规则")
├─Tracking ("执行 IP 追踪")
├─RL ("执行速率限制")
├─CAPTCHA ("部署验证码（已阻止的请求）")
├─Reporting ("执行报告")
├─Statistics ("更新统计")
├─Webhooks ("执行 webhook")
├─TriggerNotifications ("处理电子邮件触发通知队列")
├─PrepareFields ("为输出和日志准备字段")
├─Output ("生成输出（已阻止的请求）")
├─WriteLogs ("写入日志（已阻止的请求）")
├─Terminate ("终止请求（已阻止的请求）")
├─AuxRedirect ("根据辅助规则重定向")
└─NonBlockedCAPTCHA ("部署验证码（未被阻止的请求）")
```

##### “fields” `[string]`
- 用于阻止事件（请求被阻止时）的字段控件。

```
fields───[此字段是否应出现在日志条目中？]─[此字段是否应出现在“访问被拒绝”页面上？]─[此字段为空时省略？]
├─ID ("ID")
├─ScriptIdent ("脚本版本")
├─DateTime ("日期/时间")
├─IPAddr ("IP 地址")
├─IPAddrResolved ("IP 地址（已解析）")
├─Query ("查询字串")
├─Referrer ("引用页")
├─UA ("用户代理")
├─UALC ("用户代理（小写）")
├─SignatureCount ("特征码计数")
├─Signatures ("特征码参考")
├─WhyReason ("阻止原因")
├─ReasonMessage ("阻止原因（详细）")
├─rURI ("重建 URI")
├─Infractions ("违规")
├─ASNLookup ("** ASN 查询")
├─CCLookup ("** 国家/地区代码查询")
├─Verified ("已验证身份")
├─Expired ("已过期")
├─Ignored ("已忽略")
├─Request_Method ("请求方法")
├─Protocol ("协议")
├─SEC_CH_UA_PLATFORM ("!! SEC_CH_UA_PLATFORM")
├─SEC_CH_UA_MOBILE ("!! SEC_CH_UA_MOBILE")
├─SEC_CH_UA ("!! SEC_CH_UA")
├─Hostname ("主机名")
├─CAPTCHA ("验证码状态")
├─Inspection ("* 条件检查")
└─ClientL10NAccepted ("语言解析")
```

* 仅用于调试辅助规则。 不向被阻止的用户显示。

** 需要 ASN 查找功能（例如，通过 IP-API 或 BGPView 模块）。

!! 这是一个低熵客户端提示。客户端提示是一项新的、实验性的网络技术，目前尚未在所有浏览器和主要客户端中得到广泛支持。*参见：<a href="https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Sec-CH-UA#browser_compatibility" dir="ltr" hreflang="en-US" rel="noopener noreferrer external" target="_blank">Sec-CH-UA - HTTP | MDN</a>。* 虽然客户端提示对于指纹识别可能很有用，但由于其尚未得到广泛支持，因此不应假定或依赖请求中存在此类提示（换句话说，基于其不存在而阻止请求并非好做法）。

##### “timezone” `[string]`
- 用于指定要使用的时区（例如 Africa/Cairo、America/New_York、Asia/Tokyo、Australia/Perth、Europe/Berlin、Pacific/Guam 等）。 指定“SYSTEM”可让 PHP 自动为您处理。

```
timezone
├─SYSTEM ("使用系统默认时区。")
├─UTC ("UTC")
└─…其他
```

##### “time_offset” `[int]`
- 时区偏移量（分钟）。

##### “time_format” `[string]`
- CIDRAM 使用的日期/时间表示格式。 可根据请求添加其他选项。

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

__*占位符 – 解释 – 基于 2024-04-30T18:27:49+08:00 的示例。*__<br />
`{yyyy}` – 年份 – 例如，2024。<br />
`{yy}` – 缩写年份 – 例如，24。<br />
`{Mon}` – 月份的缩写名称（英文） – 例如，Apr。<br />
`{mm}` – 带前导零的月份 – 例如，04。<br />
`{m}` – 月份 – 例如，4。<br />
`{Day}` – 星期几的缩写名称（英文） – 例如，Tue。<br />
`{dd}` – 带前导零的日 – 例如，30。<br />
`{d}` – 日 – 例如，30。<br />
`{hh}` – 带前导零的小时（使用 24 小时制） – 例如，18。<br />
`{h}` – 小时（使用 24 小时制） – 例如，18。<br />
`{ii}` – 带前导零的分钟 – 例如，27。<br />
`{i}` – 分钟 – 例如，27。<br />
`{ss}` – 带前导零的秒 – 例如，49。<br />
`{s}` – 秒 – 例如，49。<br />
`{tz}` – 时区（不带冒号） – 例如，+0800。<br />
`{t:z}` – 时区（带冒号） – 例如，+08:00。

##### “ipaddr” `[string]`
- 在哪里可以找到连接请求的 IP 地址？（对于 Cloudflare 等服务有用）。 默认 = REMOTE_ADDR。 警告：除非您清楚自己在做什么，否则请勿更改此项！

```
ipaddr
├─HTTP_INCAP_CLIENT_IP ("HTTP_INCAP_CLIENT_IP (Incapsula)")
├─HTTP_CF_CONNECTING_IP ("HTTP_CF_CONNECTING_IP (Cloudflare)")
├─CF-Connecting-IP ("CF-Connecting-IP (Cloudflare)")
├─HTTP_X_FORWARDED_FOR ("HTTP_X_FORWARDED_FOR (Cloudbric)")
├─X-Forwarded-For ("X-Forwarded-For (Squid)")
├─Forwarded ("Forwarded")
├─REMOTE_ADDR ("REMOTE_ADDR (默认)")
└─…其他
```

另请参阅：
- [NGINX Reverse Proxy](https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/)
- [Squid configuration directive forwarded_for](http://www.squid-cache.org/Doc/config/forwarded_for/)
- [Forwarded - HTTP \| MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Forwarded)

##### “http_response_header_code” `[int]`
- 阻止请求时，CIDRAM 应发送哪个 HTTP 状态消息？

```
http_response_header_code───[默认]─[法律]─[禁止]
├─200 (200 OK（正常）): 稳健性最低，但对用户最友好。
│ 自动化请求很可能会将此响应视为请求已成功。
│ 建议用于未被阻止的请求。
├─403 (403 Forbidden（禁止访问）): 稳健性较高，但对用户不那么友好。
│ 在大多数常规情况下建议使用。
├─410 (410 Gone（已不存在）): 可能给解决假阳性带来问题，因为某些浏览器会缓存此状态消息，即使已被解除阻止也不会再发送后续请求。
│ 在某些情况下，对于某些类型的流量，这可能是最可取的选择。
├─418 (418 I'm a teapot（我是一个茶壶）): 引用一个愚人节玩笑（见 <a
│ href="https://tools.ietf.org/html/rfc2324" dir="ltr" hreflang="en-US"
│ rel="noopener noreferrer external" target="_blank">RFC 2324</a>）。
│ 任何客户端、机器人、浏览器或其他实体都不太可能理解它。
│ 此状态为娱乐和方便而提供，但通常不建议使用。
├─451 (451 Unavailable For Legal Reasons（因法律原因不可用）): 建议在主要出于法律原因而阻止请求时使用。
│ 不建议在其他情况下使用。
└─503 (503 Service Unavailable（服务不可用）): 稳健性最高，但对用户最不友好。
  建议在受到攻击或处理极其持久的有害流量时使用。
```

__1.__ 当“静默模式”生效时，将使用由 `general➡silent_mode_response_header_code` 定义的 HTTP 状态消息（此选项具有最高优先级）。

__2.__ 当请求实体因超出违规限制而被禁止时，将使用“禁止”的 HTTP 状态消息。

__3.__ 当由于速率限制而阻止时，将使用 429；当由于资源冲突而阻止时，将使用由 `signatures➡conflict_response` 定义的 HTTP 状态消息（在此上下文中，速率限制和资源冲突具有同等优先级）。

__4.__ 当由于设置了“HTTP 状态码覆盖”的辅助规则而被阻止时，将使用该 HTTP 状态码覆盖。

__5.__ 当由于法律原因而被阻止时（即由于使用了“法律”简写词的自定义特征码而被阻止时），将使用“法律”的 HTTP 状态消息。

__6.__ 对于所有其他被阻止的请求，将使用“默认”的 HTTP 状态消息（此选项具有最低优先级）。

##### “silent_mode” `[string]`
- CIDRAM 是否应将已阻止的访问尝试静默重定向，而不是显示“访问被拒绝”页面？ 如是，请指定将已阻止的访问尝试重定向到的位置。 如否，请将此变量留空。

##### “silent_mode_response_header_code” `[int]`
- 静默重定向已阻止的访问尝试时，CIDRAM 应发送哪个 HTTP 状态消息？

```
silent_mode_response_header_code
├─301 (301 Moved Permanently（永久移动）): 告知客户端该重定向是永久性的，且重定向所使用的请求方法可以与初始请求所使用的请求方法不同。
├─302 (302 Found（已找到）): 告知客户端该重定向是临时性的，且重定向所使用的请求方法可以与初始请求所使用的请求方法不同。
├─307 (307 Temporary Redirect（临时重定向）): 告知客户端该重定向是临时性的，且重定向所使用的请求方法不得与初始请求所使用的请求方法不同。
└─308 (308 Permanent Redirect（永久重定向）): 告知客户端该重定向是永久性的，且重定向所使用的请求方法不得与初始请求所使用的请求方法不同。
```

无论我们如何指示客户端，重要的是要记住，我们最终无法控制客户端选择做什么，而且无法保证客户端会遵守我们的指示。

##### “lang” `[string]`
- 指定 CIDRAM 的默认语言。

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
├─nl ("Nederlandse")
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

##### “lang_override” `[bool]`
- 尽可能根据 HTTP_ACCEPT_LANGUAGE 进行本地化？ True（真） = 是【默认】； False（假） = 否。

##### “numbers” `[string]`
- 您希望如何显示数字？请选择看起来最正确的示例。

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

##### “emailaddr” `[string]`
- 如果您愿意，可以在此提供一个电子邮件地址，以便在用户被阻止时向其显示，作为用户被误阻止时可用的支持与/或协助联系方式。 警告：您在此提供的电子邮件地址，在使用过程中几乎必然会被垃圾邮件机器人和爬虫采集，因此，强烈建议：如果您选择在此提供电子邮件地址，请确保该地址是一次性地址，和/或您不介意收到垃圾邮件的地址（换句话说，您大概不希望使用您的主要个人或企业电子邮件地址）。

##### “emailaddr_display_style” `[string]`
- 您希望以何种方式向用户显示电子邮件地址？

```
emailaddr_display_style
├─default ("可点击的链接")
└─noclick ("不可点击的文字")
```

##### “default_dns” `[string]`
- 用于主机名查询的 DNS 服务器列表。 警告：除非您清楚自己在做什么，否则请勿更改此项！

__常问问题。__ *<a href="https://github.com/CIDRAM/Docs/blob/master/readme.zh-Hans.md#user-content-WHAT_CAN_I_USE_FOR_DEFAULT_DNS" hreflang="zh-Hans">在“default_dns”中我可以使用什么？</a>*

##### “default_algo” `[string]`
- 定义今后所有密码和会话要使用的算法。

```
default_algo
├─PASSWORD_DEFAULT ("PASSWORD_DEFAULT")
├─PASSWORD_BCRYPT ("PASSWORD_BCRYPT")
├─PASSWORD_ARGON2I ("PASSWORD_ARGON2I")
└─PASSWORD_ARGON2ID ("PASSWORD_ARGON2ID (PHP >= 7.3.0)")
```

##### “statistics” `[string]`
- 控制要追踪的统计信息。

```
statistics───[IPv4]─[IPv6]─[其他]
├─Blocked ("已阻止的请求")
├─Banned ("已禁止的请求")
├─Passed ("已通过的请求")
├─ReportOK ("已向外部 API 举报的请求 – OK")
└─ReportFailed ("已向外部 API 举报的请求 – 失败")
```

注意：是否为辅助规则追踪统计信息，可在辅助规则页面进行控制。

##### “statistics_captchas” `[string]`
- 控制要追踪的验证码统计信息。

```
statistics_captchas───[失败]─[通过]─[已送达]
├─HCaptcha ("hCaptcha")
├─FriendlyCaptcha ("Friendly Captcha")
└─CloudflareTurnstile ("Cloudflare Turnstile")
```

注意：是否为辅助规则追踪统计信息，可在辅助规则页面进行控制。

##### “force_hostname_lookup” `[bool]`
- 强制进行主机名查询？ True（真） = 是； False（假） = 否【默认】。 主机名查询通常以“按需”方式执行，但可以对所有请求强制进行。 这样做可能有助于在日志文件中提供更详细的信息，但也可能对性能产生轻微的负面影响。

##### “allow_gethostbyaddr_lookup” `[bool]`
- 当 UDP 不可用时，是否允许 gethostbyaddr 查询？ True（真） = 是【默认】； False（假） = 否。

注意：IPv6 查找在某些 32 位系统上可能无法正常工作。

##### “disabled_channels” `[string]`
- 这可用于阻止 CIDRAM 在发送请求时使用特定通道（例如，在更新时、在获取组件元数据时等）。

```
disabled_channels
├─GitHub ("<span class="origin bgHRdBl">US</span> GitHub")
├─BitBucket ("<span class="origin bgHRdBl">US</span> BitBucket")
├─Codeberg ("<span class="origin bgVBkRd fgYlw">DE</span> Codeberg")
└─GoogleDNS ("<span class="origin bgHRdBl">US</span> GoogleDNS")
```

##### “request_proxy” `[string]`
- 如果您希望通过代理发送出站请求，请在此处指定该代理。 否则，请留空。

##### “request_proxyauth” `[string]`
- 如果通过代理发送出站请求，且该代理需要用户名和密码，请在此处指定该用户名和密码（例如，`user:pass`）。 否则，请留空。

##### “default_timeout” `[int]`
- 用于外部请求的默认超时？ 默认 = 12 秒。

##### “sensitive” `[string]`
- 视为敏感页面的路径列表。 需要时，将根据重建的 URI 检查所列举的每个路径。 以正斜杠开头的路径将被视为字面值，并从请求的路径部分开始匹配。 否则，以非字母数字字符开头、以相同字符（或该字符加上可选的“i”标志）结束的路径将被视为正则表达式。 任何其他类型的路径将被视为字面值，可匹配 URI 的任何部分。 一个路径是否被视为敏感页面，可能会影响某些模块的行为方式，但除此之外不会产生任何其他影响。

##### “email_notification_address” `[string]`
- 如果您选择通过电子邮件接收 CIDRAM 的通知（例如，当特定的辅助规则被触发时），可以在此处指定这些通知的收件人地址。

##### “email_notification_name” `[string]`
- 如果您选择通过电子邮件接收 CIDRAM 的通知（例如，当特定的辅助规则被触发时），可以在此处指定这些通知的收件人姓名。

##### “email_notification_when” `[string]`
- 生成后何时发送通知。

```
email_notification_when
├─Immediately ("立即。")
├─After24Hours ("24 小时后合并在一起（或在手动触发时，例如通过 cron）。")
└─ManuallyOnly ("仅在手动触发时（例如通过 cron）。")
```

#### “components” （类别）
CIDRAM 所使用组件的启用与停用配置。 通常由更新页面填入，但也可以在此管理，以便进行更精细的控制，以及管理更新页面无法识别的自定义组件。

##### “ipv4” `[string]`
- IPv4 特征码文件。

##### “ipv6” `[string]`
- IPv6 特征码文件。

##### “modules” `[string]`
- 模块。

##### “imports” `[string]`
- 导入。 通常用于向 CIDRAM 提供组件的配置信息。

##### “events” `[string]`
- 事件处理程序。 通常用于修改 CIDRAM 内部的行为方式，或提供附加功能。

#### “logging” （类别）
与日志相关的配置（不包含其他类别已涵盖的内容）。

##### “standard_log” `[string]`
- 用于记录所有被阻止访问尝试的人类可读文件。 请指定一个文件名，或留空以禁用。

有用提示：您可以使用时间格式占位符，将日期/时间信息附加到日志文件名中。 可用的时间格式占位符显示在 <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a> 处。

##### “apache_style_log” `[string]`
- 用于记录所有被阻止访问尝试的 Apache 风格文件。 请指定一个文件名，或留空以禁用。

有用提示：您可以使用时间格式占位符，将日期/时间信息附加到日志文件名中。 可用的时间格式占位符显示在 <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a> 处。

##### “serialised_log” `[string]`
- 用于记录所有被阻止访问尝试的序列化文件。 请指定一个文件名，或留空以禁用。

有用提示：您可以使用时间格式占位符，将日期/时间信息附加到日志文件名中。 可用的时间格式占位符显示在 <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a> 处。

##### “error_log” `[string]`
- 用于记录检测到的任何非致命错误的文件。 请指定一个文件名，或留空以禁用。

有用提示：您可以使用时间格式占位符，将日期/时间信息附加到日志文件名中。 可用的时间格式占位符显示在 <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a> 处。

##### “outbound_request_log” `[string]`
- 用于记录任何出站请求结果的文件。 请指定一个文件名，或留空以禁用。

有用提示：您可以使用时间格式占位符，将日期/时间信息附加到日志文件名中。 可用的时间格式占位符显示在 <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a> 处。

##### “report_log” `[string]`
- 用于记录发送至外部 API 的任何报告的文件。 请指定一个文件名，或留空以禁用。

有用提示：您可以使用时间格式占位符，将日期/时间信息附加到日志文件名中。 可用的时间格式占位符显示在 <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a> 处。

##### “truncate” `[string]`
- 当日志文件达到一定大小时是否截断？ 该值为日志文件在被截断前允许增长到的最大大小，单位为 B/KB/MB/GB/TB。 默认值 0KB 会禁用截断（日志文件可以无限增长）。 注意：适用于单个日志文件！ 日志文件的大小不合并计算。

##### “log_rotation_limit” `[int]`
- 日志轮转限制了任意时刻允许存在的日志文件数量。 当创建新的日志文件时，如果日志文件总数超过指定的限制，将执行指定的操作。 您可以在此处指定所需的限制。 值为 0 将禁用日志轮转。

##### “log_rotation_action” `[string]`
- 日志轮转限制了任意时刻允许存在的日志文件数量。 当创建新的日志文件时，如果日志文件总数超过指定的限制，将执行指定的操作。 您可以在此处指定所需的操作。

```
log_rotation_action
├─Delete ("删除最旧的日志文件，直到不再超出限制。")
└─Archive ("先归档，然后删除最旧的日志文件，直到不再超出限制。")
```

##### “log_banned_ips” `[bool]`
- 是否将被禁止的 IP 所发起的已阻止请求记入日志？ True（真） = 是【默认】； False（假） = 否。

##### “log_sanitisation” `[bool]`
- 使用前端日志页面查看日志数据时，CIDRAM 会在显示之前对日志数据进行清理，以保护用户免受日志数据可能包含的 XSS 攻击及其他潜在威胁。 但默认情况下，记录日志期间不会进行清理。 这是为了确保日志数据准确保留，以便未来可能需要的启发式或取证分析。 但是，如果用户尝试使用外部工具读取日志数据，而该外部工具本身未执行清理流程，则用户可能会受到 XSS 攻击。 如有必要，可以使用此配置指令更改默认行为。 True（真） = 记录日志时清理数据（数据保留较不准确，但 XSS 风险较低）。 False（假） = 记录日志时不清理数据（数据保留更准确，但 XSS 风险较高）【默认】。

#### “frontend” （类别）
前端配置。

##### “frontend_log” `[string]`
- 用于记录前端登录尝试的文件。 请指定一个文件名，或留空以禁用。

有用提示：您可以使用时间格式占位符，将日期/时间信息附加到日志文件名中。 可用的时间格式占位符显示在 <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a> 处。

##### “signatures_update_event_log” `[string]`
- 用于记录通过前端更新特征码事件的文件。 请指定一个文件名，或留空以禁用。

有用提示：您可以使用时间格式占位符，将日期/时间信息附加到日志文件名中。 可用的时间格式占位符显示在 <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a> 处。

##### “max_login_attempts” `[int]`
- 前端登录尝试的最大次数。 默认 = 5。

##### “theme” `[string]`
- 用于前端的主题。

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

##### “theme_mode” `[string]`
- 用于前端主题的模式。

```
theme_mode
├─normal ("正常")
└─inverted ("反向")
```

##### “magnification” `[float]`
- 字体放大。 默认 = 1。

##### “custom_header” `[string]`
- 在所有前端页面的最开头以 HTML 形式插入。 如果您想在所有此类页面中包含网站徽标、个性化页头、脚本或类似内容，这会很有用。

##### “custom_footer” `[string]`
- 在所有前端页面的最底部以 HTML 形式插入。 如果您想在所有此类页面中包含法律声明、联络链接、业务资讯或类似内容，这会很有用。

##### “remotes” `[string]`
- 更新器用于获取组件元数据的地址列表。 在升级到新的大版本，或在获取新的更新源时，可能需要调整此项；但在正常情况下，应保持原样。

##### “enable_two_factor” `[bool]`
- 此指令决定是否对前端帐户使用 2FA。

#### “signatures” （类别）
特征码、特征码文件、模块等的配置。

##### “shorthand” `[string]`
- 当请求与使用给定简写词的特征码匹配时，控制如何处理请求。

```
shorthand───[阻止它。]─[剖析它。]─[被阻止时抑制输出模板。]
├─Attacks ("攻击")
├─Bogon ("⁰ Bogon IP")
├─Cloud ("云服务")
├─Generic ("通用")
├─Legal ("¹ 法律")
├─Malware ("恶意软件")
├─Proxy ("² 代理")
├─Spam ("垃圾邮件")
├─Banned ("³ 禁止")
├─BadIP ("³ 无效的 IP")
├─RL ("³ 速率受限")
├─Conflict ("³ 冲突")
└─Other ("⁴ 其他")
```

__0.__ 如果您的网站需要通过 LAN 或 localhost 访问，请勿阻止此项。 否则，您可以阻止此项。

__1.__ 尽管默认特征码文件均不使用此项，但它仍然受支持，以备某些用户可能需要。

__2.__ 如果您需要用户能够通过代理访问您的网站，请勿阻止此项。 否则，您可以阻止此项。

__3.__ 不支持直接在特征码中使用，但在特定情况下可以通过其他方式调用。

__4.__ 指简写词完全未被使用、或未被 CIDRAM 识别的情形。

__5.__ __每个特征码只能使用一个。__ 一个特征码可以调用多个分类，但只能使用一个简写词。 可能有多个简写词都适用，但由于只能使用一个，我们会尽量始终只使用最合适的那一个。

__6.__ __优先级。__ 已选中的选项始终优先于未选中的选项。 例如，如果同时涉及多个简写词，但其中只有一个被设置为阻止，则请求仍会被阻止。

__7.__ __人类端点与云服务。__ “云服务”可能指虚拟主机提供商、服务器农场、数据中心，或许多其他事物。 “人类端点”指人类访问互联网的方式，例如通过互联网服务提供商。 一个网络通常只提供其中之一，但有时可能两者兼有。 我们力求绝不将可能的人类端点识别为云服务。 因此，如果一个云服务的范围与已知的人类端点共享，它就可能被识别为其他类别。 反过来，对于范围不与任何已知人类端点共享的云服务，我们则力求始终将其识别为云服务。 因此，一个被明确识别为云服务的请求，其范围很可能不与任何已知的人类端点共享。 同理，一个因攻击或垃圾邮件而被明确识别的请求，则很可能确实与人类端点共享范围。 然而，互联网始终处于变化之中，网络的用途会随时间改变，范围也总在买卖之中，因此请对假阳性保持清醒和警惕。

##### “default_tracktime” `[string]`
- IP 地址应被追踪的时长。 默认值 = 7d0°0′0″（1 周）。

##### “infraction_limit” `[int]`
- 在某个 IP 被 IP 追踪禁止之前，允许其累积的最大违规次数。 默认值 = 10。

##### “tracking_override” `[bool]`
- 是否允许模块覆盖追踪选项？ True（真） = 是【默认】； False（假） = 否。

##### “conflict_response” `[int]`
- 当同时尝试访问相同资源的次数过多时（例如，同时向同一台主机上的多个 PHP 处理程序发出针对相同资源的请求），其中一些尝试可能会失败。 在这种罕见且不太可能发生的情况下，如果它影响到特征码文件或模块，CIDRAM 可能无法对该请求做出有效的判断。 如果发生这种情况，应该阻止该请求吗？ 并且，CIDRAM 应该发送哪条 HTTP 状态消息？

```
conflict_response
├─0 (不阻止该请求。): 如果您希望仅在确定请求为恶意时才阻止，或希望对假阳性采取谨慎态度（代价是偶尔会有不必要的流量通过），请选择此项。
│ 如果您希望在无法确定请求为良性时阻止，或希望保持警惕（代价是偶尔出现假阳性），请选择其他可用选项之一。
├─409 (409 Conflict（冲突）): 建议用于资源冲突（例如合并冲突、文件访问冲突等）。
│ 不建议在其他情况下使用。
└─429 (429 Too Many Requests（请求过多）): 建议用于速率限制、处理 DDoS 攻击以及泛洪防护。
  不建议在其他情况下使用。
```

#### “verification” （类别）
请求来源验证配置。

##### “search_engines” `[string]`
- 用于验证来自搜索引擎的请求的控件。

```
search_engines───[尝试验证？]─[阻止阴性？]─[阻止未经证实的请求？]─[允许单次命中绕过？]─[取消追踪阳性？]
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

__什么是“阳性”和“阴性”？__ 在验证请求所提供的身份时，成功的结果可以描述为“阳性”或“阴性”。 当所提供的身份被确认为真实身份时，就描述为“阳性”。 当所提供的身份被证实为伪造时，就描述为“阴性”。 但是，不成功的结果（例如验证失败，或无法确定所提供身份的真实性）不会被描述为“阳性”或“阴性”，而只是描述为“未验证”。 当没有尝试验证请求所提供的身份时，该请求同样会被描述为“未验证”。 这些术语仅在请求所提供的身份可识别、从而可以进行验证的情况下才有意义。 如果所提供的身份与上述选项不匹配，或者根本没有提供身份，则上述选项便不再相关。<br /><br />__什么是“单次命中绕过”？__ 在某些情况下，即使请求已验证为阳性，仍可能因特征码文件、模块或请求的其他条件而被阻止；此时可能需要使用旁路来避免假阳性。 若某个旁路旨在处理恰好一项违规（不多不少），则这样的旁路可以描述为“单次命中绕过”。

* 这个选项在 `bypasses➡used` 下有相应的旁路。 建议确保相应旁路的复选框标记方式与尝试验证此选项的复选框相同。

##### “social_media” `[string]`
- 用于验证来自社交媒体平台的请求的控件。

```
social_media───[尝试验证？]─[阻止阴性？]─[阻止未经证实的请求？]─[允许单次命中绕过？]─[取消追踪阳性？]
├─Embedly ("* Embedly")
├─Facebook ("** Facebook")
├─Pinterest ("* Pinterest")
├─Snapchat ("* Snapchat")
└─Twitterbot ("*!! Twitterbot")
```

__什么是“阳性”和“阴性”？__ 在验证请求所提供的身份时，成功的结果可以描述为“阳性”或“阴性”。 当所提供的身份被确认为真实身份时，就描述为“阳性”。 当所提供的身份被证实为伪造时，就描述为“阴性”。 但是，不成功的结果（例如验证失败，或无法确定所提供身份的真实性）不会被描述为“阳性”或“阴性”，而只是描述为“未验证”。 当没有尝试验证请求所提供的身份时，该请求同样会被描述为“未验证”。 这些术语仅在请求所提供的身份可识别、从而可以进行验证的情况下才有意义。 如果所提供的身份与上述选项不匹配，或者根本没有提供身份，则上述选项便不再相关。<br /><br />__什么是“单次命中绕过”？__ 在某些情况下，即使请求已验证为阳性，仍可能因特征码文件、模块或请求的其他条件而被阻止；此时可能需要使用旁路来避免假阳性。 若某个旁路旨在处理恰好一项违规（不多不少），则这样的旁路可以描述为“单次命中绕过”。

* 这个选项在 `bypasses➡used` 下有相应的旁路。 建议确保相应旁路的复选框标记方式与尝试验证此选项的复选框相同。

** 需要 ASN 查找功能（例如，通过 IP-API 或 BGPView 模块）。

*!! 由于 iMessage，导致假阳性的可能性很高。

##### “other” `[string]`
- 在可能的情况下，用于验证其他类型请求的控件。

```
other───[尝试验证？]─[阻止阴性？]─[阻止未经证实的请求？]─[允许单次命中绕过？]─[取消追踪阳性？]
├─AdSense ("AdSense")
├─AmazonAdBot ("* AmazonAdBot")
├─ChatGPT-User ("!! ChatGPT-User")
├─GPTBot ("!! GPTBot")
├─OAI-SearchBot ("!! OAI-SearchBot")
└─UptimeRobot ("UptimeRobot")
```

__什么是“阳性”和“阴性”？__ 在验证请求所提供的身份时，成功的结果可以描述为“阳性”或“阴性”。 当所提供的身份被确认为真实身份时，就描述为“阳性”。 当所提供的身份被证实为伪造时，就描述为“阴性”。 但是，不成功的结果（例如验证失败，或无法确定所提供身份的真实性）不会被描述为“阳性”或“阴性”，而只是描述为“未验证”。 当没有尝试验证请求所提供的身份时，该请求同样会被描述为“未验证”。 这些术语仅在请求所提供的身份可识别、从而可以进行验证的情况下才有意义。 如果所提供的身份与上述选项不匹配，或者根本没有提供身份，则上述选项便不再相关。<br /><br />__什么是“单次命中绕过”？__ 在某些情况下，即使请求已验证为阳性，仍可能因特征码文件、模块或请求的其他条件而被阻止；此时可能需要使用旁路来避免假阳性。 若某个旁路旨在处理恰好一项违规（不多不少），则这样的旁路可以描述为“单次命中绕过”。

* 这个选项在 `bypasses➡used` 下有相应的旁路。 建议确保相应旁路的复选框标记方式与尝试验证此选项的复选框相同。

!! 大多数用户可能希望阻止此类请求，无论它是真实的还是伪造的。 可以通过不勾选“尝试验证”并勾选“阻止未经证实的请求”来实现这一点。 但是，由于某些用户可能希望对此类请求进行验证（以便在阻止阴性请求的同时允许阳性请求），因此此处提供了处理此类请求的选项，而不是通过模块来阻止此类请求。

##### “adjust” `[string]`
- 在验证上下文中调整其他功能的控件。

```
adjust───[抑制 hCaptcha]─[抑制 Friendly Captcha]─[抑制 Cloudflare Turnstile]
├─Negatives ("已阻止的阴性")
└─NonVerified ("已阻止的未经证实")
```

#### “captcha” （类别）
验证码的配置（为人类用户提供在被阻止时重新获得访问权限的途径）。

##### “usemode” `[int]`
- 何时应提供验证码？ 您可以在此处为每个受支持的服务提供商指定首选行为。

```
usemode───[hCaptcha]─[Friendly Captcha]─[Cloudflare Turnstile]
├─0 (从不)
├─1 (仅在被阻止、在特征码限制之内且未被禁止时。)
├─2 (仅在被阻止、被专门标记为使用、在特征码限制之内且未被禁止时。)
├─3 (仅在特征码限制之内且未被禁止时（无论是否被阻止）。)
├─4 (仅在未被阻止时。)
├─5 (仅在未被阻止、或被专门标记为使用、在特征码限制之内且未被禁止时。)
└─6 (仅在未被阻止时，且仅针对敏感页面请求。)
```

注意：已列入白名单的请求，以及已验证且未被阻止的请求，永远无需完成验证码。

另请注意：验证码可以提供有用的额外防护层，用于抵御机器人及各种恶意自动请求，但无法抵御恶意的人类用户。

可以通过辅助规则将请求“标记为使用”。

请求是否被视为“敏感”取决于 <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_sensitive">`general➡sensitive`</a>。

“特征码限值”由 <a onclick="javascript:toggleconfigNav('captchaRow','captchaShowLink')" href="#config_captcha_signature_limit">`captcha➡signature_limit`</a> 决定。

##### “nonblocked_status_code” `[int]`
- 向未被阻止的请求显示验证码时，应使用哪个状态码？

```
nonblocked_status_code───[hCaptcha]─[Friendly Captcha]─[Cloudflare Turnstile]
├─200 (200 OK（正常）): 稳健性最低，但对用户最友好。
│ 自动化请求很可能会将此响应视为请求已成功。
│ 建议用于未被阻止的请求。
├─403 (403 Forbidden（禁止访问）): 稳健性较高，但对用户不那么友好。
│ 在大多数常规情况下建议使用。
├─418 (418 I'm a teapot（我是一个茶壶）): 引用一个愚人节玩笑（见 <a
│ href="https://tools.ietf.org/html/rfc2324" dir="ltr" hreflang="en-US"
│ rel="noopener noreferrer external" target="_blank">RFC 2324</a>）。
│ 任何客户端、机器人、浏览器或其他实体都不太可能理解它。
│ 此状态为娱乐和方便而提供，但通常不建议使用。
├─429 (429 Too Many Requests（请求过多）): 建议用于速率限制、处理 DDoS 攻击以及泛洪防护。
│ 不建议在其他情况下使用。
└─451 (451 Unavailable For Legal Reasons（因法律原因不可用）): 建议在主要出于法律原因而阻止请求时使用。
  不建议在其他情况下使用。
```

##### “api” `[string]`
- 使用哪个 API？

```
api───[hCaptcha]─[Friendly Captcha]─[Cloudflare Turnstile]
├─v0 ("v0")
├─v1 ("v1")
├─Invisible ("v1 (不可见)")
└─v2 ("v2")
```

##### “messages” `[string]`
- 与验证码一同显示的消息。

```
messages───[hCaptcha]─[Friendly Captcha]─[Cloudflare Turnstile]
├─cookie_warning ("是否显示 cookie 警告？): 根据您所在国家/地区的隐私法（例如欧盟的
│ GDPR/DSGVO、巴西的 LGPD 等），这可能是法律上要求的。"
└─api_message ("是否显示 API 消息？): 针对所用 API，向用户显示如何完成验证码的说明。"
```

##### “lockto” `[string]`
- 将验证码锁定到什么。

```
lockto───[hCaptcha]─[Friendly Captcha]─[Cloudflare Turnstile]
├─ip ("将验证码锁定到完成验证码的用户的 IP 地址，而不锁定到实际用户。): Cookies 不用于识别用户。
│ 当因成功完成验证码而恢复访问权限时，此权限适用于从同一
│ IP 地址连接的任何用户。"
├─user ("将验证码锁定到完成验证码的用户，但不锁定到其 IP 地址。): Cookies 用于识别用户。
│ 当因成功完成验证码而恢复访问权限时，此权限仅适用于完成验证码的用户；只要该用户的
│ cookie 仍然有效，即使其 IP
│ 地址发生变化，权限也将持续。"
└─both ("将验证码同时锁定到完成验证码的用户及其 IP 地址。): Cookies 用于识别用户。
  当因成功完成验证码而恢复访问权限时，此权限仅适用于完成验证码的用户；如果该用户的
  IP 地址发生变化，将不再保持有效。"
```

##### “hcaptcha_sitekey” `[string]`
- 如果要在 CIDRAM 中使用 hCaptcha，请在此输入一个值。 否则可以忽略此项。

您可以在验证码服务的仪表板中找到该值。

另请参阅：
- [HCaptcha Dashboard](https://dashboard.hcaptcha.com/overview)

##### “hcaptcha_secret” `[string]`
- 如果要在 CIDRAM 中使用 hCaptcha，请在此输入一个值。 否则可以忽略此项。

您可以在验证码服务的仪表板中找到该值。

另请参阅：
- [HCaptcha Dashboard](https://dashboard.hcaptcha.com/overview)

##### “friendly_sitekey” `[string]`
- 如果要在 CIDRAM 中使用 Friendly Captcha，请在此输入一个值。 否则可以忽略此项。

您可以在验证码服务的仪表板中找到该值。

另请参阅：
- [Friendly Captcha Dashboard](https://app.friendlycaptcha.eu/dashboard)

##### “friendly_apikey” `[string]`
- 如果要在 CIDRAM 中使用 Friendly Captcha，请在此输入一个值。 否则可以忽略此项。

您可以在验证码服务的仪表板中找到该值。

另请参阅：
- [Friendly Captcha Dashboard](https://app.friendlycaptcha.eu/dashboard)

##### “turnstile_sitekey” `[string]`
- 如果要在 CIDRAM 中使用 Cloudflare Turnstile，请在此输入一个值。 否则可以忽略此项。

您可以在验证码服务的仪表板中找到该值。

另请参阅：
- [Cloudflare Dashboard](https://dash.cloudflare.com/)

##### “turnstile_secret” `[string]`
- 如果要在 CIDRAM 中使用 Cloudflare Turnstile，请在此输入一个值。 否则可以忽略此项。

您可以在验证码服务的仪表板中找到该值。

另请参阅：
- [Cloudflare Dashboard](https://dash.cloudflare.com/)

##### “expiry” `[float]`
- 记住验证码实例的小时数。 默认值 = 720（1 个月）。

##### “signature_limit” `[int]`
- 不再提供验证码之前所允许的最大特征码数。 默认值 = 1。

##### “log” `[string]`
- 是否记录所有验证码尝试？ 如是，请指定要使用的日志文件名。 如否，请将此变量留空。

有用提示：您可以使用时间格式占位符，将日期/时间信息附加到日志文件名中。 可用的时间格式占位符显示在 <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a> 处。

#### “legal” （类别）
法律要求的配置。

##### “pseudonymise_ip_addresses” `[bool]`
- 记录日志时是否对 IP 地址进行假名化处理？ True（真） = 是【默认】； False（假） = 否。

另请参阅：
- [9.3.5 IP ADDRESS PSEUDONYMISATION](https://github.com/CIDRAM/Docs/blob/master/readme.en.md#935-ip-address-pseudonymisation)

##### “privacy_policy” `[string]`
- 要在任何生成的页面页脚中显示的相关隐私政策的地址。 请指定一个 URL，或留空以禁用。

#### “template_data” （类别）
模板和主题的配置。

##### “theme” `[string]`
- 用于阻止事件和验证码请求的主题。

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

##### “theme_mode” `[string]`
- 用于阻止事件和验证码请求的主题模式。

```
theme_mode
├─normal ("正常")
└─inverted ("反向")
```

##### “magnification” `[float]`
- 字体放大。 默认 = 1。

##### “css_url” `[string]`
- 自定义主题的 CSS 文件 URL。

##### “block_event_title” `[string]`
- 为阻止事件显示的页面标题。

```
block_event_title
├─CIDRAM ("CIDRAM")
├─denied ("访问被拒绝！")
└─…其他
```

##### “captcha_title” `[string]`
- 为验证码请求显示的页面标题。

```
captcha_title
├─CIDRAM ("CIDRAM")
└─…其他
```

##### “custom_header” `[string]`
- 在所有“访问被拒绝”页面的最开头以 HTML 形式插入。 如果您想在所有此类页面中包含网站徽标、个性化页头、脚本或类似内容，这会很有用。

##### “custom_footer” `[string]`
- 在所有“访问被拒绝”页面的最底部以 HTML 形式插入。 如果您想在所有此类页面中包含法律声明、联络链接、业务资讯或类似内容，这会很有用。

#### “rate_limiting” （类别）
速率限制配置（不建议在一般情况下启用）。

请记住，与 CIDRAM 的其他所有功能一样，CIDRAM 的速率限制功能只能应用于 CIDRAM 所接入的页面和资源。 这通常意味着，除非明确由已接入的 PHP 资源提供，非 PHP 资源不会被覆盖在内。 如果您能够使用服务器模块、cPanel 或其他网络工具来实施速率限制，那么最好使用这些工具，而不是 CIDRAM 的速率限制功能。 还请记住，敏锐而坚定的用户可能轻易通过轮换 IP 地址，或切换到 CIDRAM 尚未知悉的代理或 VPN 服务提供商来绕过速率限制；同时请记住，速率限制对真正的最终用户来说可能会非常烦人。 有时它也许是必要的，但很少是令人乐意的选择。

##### “max_bandwidth” `[string]`
- 在允许周期内，对未来请求启用速率限制之前所允许的最大带宽量。 值为 0 将禁用此类型的速率限制。 默认值 = 0KB。

##### “max_requests” `[int]`
- 在允许周期内，对未来请求启用速率限制之前所允许的最大请求数。 值为 0 将禁用此类型的速率限制。 默认值 = 0。

##### “precision_ipv4” `[int]`
- 追踪 IPv4 使用情况时使用的精度。 该值对应 CIDR 块大小。 设为 32 可获得最佳精度。 默认值 = 32。

##### “precision_ipv6” `[int]`
- 追踪 IPv6 使用情况时使用的精度。 该值对应 CIDR 块大小。 设为 128 可获得最佳精度。 默认值 = 128。

##### “allowance_period” `[string]`
- 追踪使用情况的时长。 默认值 = 0°0′0″。

##### “exceptions” `[string]`
- 例外（即不应受到速率限制的请求）。 仅在启用速率限制时有效。

```
exceptions
├─Whitelisted ("已列入白名单的请求")
├─Verified ("经过验证的搜索引擎和社交媒体请求")
└─FE ("对 CIDRAM 前端的请求")
```

##### “segregate” `[bool]`
- 不同域名和主机的配额应该分开还是共享？ True（真） = 配额将分开。 False（假） = 配额将共享【默认】。

#### “supplementary_cache_options” （类别）
补充缓存选项。 注意：更改这些值可能会导致您被登出。

##### “prefix” `[string]`
- 此处指定的值将前置到所有缓存条目的键上。 默认值 = “CIDRAM_”。 当同一台服务器上存在多个安装时，这对于使它们的缓存彼此隔离会很有用。

##### “enable_apcu” `[bool]`
- 指定是否尝试使用 APCu 进行缓存。 默认值 = True。

##### “enable_memcached” `[bool]`
- 指定是否尝试使用 Memcached 进行缓存。 默认值 = False。

##### “enable_redis” `[bool]`
- 指定是否尝试使用 Redis 进行缓存。 默认值 = False。

##### “enable_pdo” `[bool]`
- 指定是否尝试使用 PDO 进行缓存。 默认值 = False。

##### “memcached_host” `[string]`
- Memcached 主机值。 默认值 = localhost。

##### “memcached_port” `[int]`
- Memcached 端口值。 默认值 = “11211”。

##### “redis_host” `[string]`
- Redis 主机值。 默认值 = localhost。

##### “redis_port” `[int]`
- Redis 端口值。 默认值 = “6379”。

##### “redis_timeout” `[float]`
- Redis 超时值。 默认值 = “2.5”。

##### “redis_database_number” `[int]`
- Redis 数据库编号。 默认值 = 0。 注意：在 Redis Cluster 中不能使用 0 以外的值。

##### “pdo_dsn” `[string]`
- PDO DSN 值。 默认值 = “mysql:dbname=cidram;host=localhost;port=3306”。

__常问问题。__ *<a href="https://github.com/CIDRAM/Docs/blob/master/readme.zh-Hans.md#user-content-HOW_TO_USE_PDO" hreflang="zh-Hans">“PDO DSN”是什么？如何将 PDO 与 CIDRAM 一起使用？</a>*

##### “pdo_username” `[string]`
- PDO 用户名。

##### “pdo_password” `[string]`
- PDO 密码。

#### “bypasses” （类别）
默认特征码旁路配置。

##### “used” `[string]`
- 应使用哪些旁路？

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


### 6. <a name="SECTION6"></a>特征码格式

#### 6.0 基本概念（对于特征码文件）

所有 IPv4 特征码遵循格式：`xxx.xxx.xxx.xxx/yy [Function] [Param]`。
- `xxx.xxx.xxx.xxx` 表示 CIDR 块的开头（块中初始 IP 地址的各个八位组）。
- `yy` 表示 CIDR 块大小 [1-32]。
- `[Function]` 指示脚本如何处理该特征码（即，应如何看待该特征码）。
- `[Param]` 代表任何其他信息其可以由需要 `[Function]`。

所有 IPv6 特征码遵循格式：`xxxx:xxxx:xxxx:xxxx::xxxx/yy [Function] [Param]`。
- `xxxx:xxxx:xxxx:xxxx::xxxx` 代表 CIDR 块的开始（初始 IP 地址八比特组）。 完整符号和缩写符号是可以接受的（和每都必须遵循相应和相关 IPv6 符号标准，但有一个例外：IPv6 地址不能开头是与缩写当用来在特征码该脚本，由于以何种方式 CIDR 是构建由脚本；例如，当用来在特征码， `::1/128` 应该这样写 `0::1/128` 和 `::0/128` 应该这样写 `0::/128`）。
- `yy` 代表 CIDR 块大小 [1-128]。
- `[Function]` 指示脚本如何处理该特征码（即，应如何看待该特征码）。
- `[Param]` 表示 `[Function]` 可能需要的任何其他信息。

CIDRAM 的特征码文件应当使用 Unix 风格的换行符（`%0A` 或 `\n`）！其他换行符类型/风格（例如 Windows 的 `%0D%0A` 或 `\r\n` 换行符，Mac 的 `%0D` 或 `\r` 换行符等）也可以使用，但并非首选。 非 Unix 风格的换行符将被脚本规范化为 Unix 风格的换行符。

必须使用准确无误的 CIDR 表示法，否则脚本将不会识别这些特征码。 此外，本脚本的所有 CIDR 特征码都必须以这样一个 IP 地址开头：其 IP 编号能被其 CIDR 块大小所代表的块划分整除（例如，如果您想阻止从 `10.128.0.0` 到 `11.127.255.255` 的所有 IP，`10.128.0.0/8` 将不会被脚本识别，但 `10.128.0.0/9` 与 `11.0.0.0/9` 结合使用则会被脚本识别）。

特征码文件中未被脚本识别为特征码或特征码相关语法的任何内容都将被忽略，因此，您可以放心地把任何想要的非特征码数据放入特征码文件，而不会破坏这些文件，也不会破坏脚本。 特征码文件中可以包含注释，注释无需任何特殊格式。 建议使用 Shell 风格的哈希作为注释，但不强制要求；从功能角度看，无论您是否选择使用 Shell 风格的哈希作为注释，对脚本来说都没有区别，但使用 Shell 风格的哈希有助于 IDE 和纯文本编辑器正确地突出显示特征码文件的各个部分（因此，Shell 风格的哈希在编辑时可作为视觉辅助）。

`[Function]` 可能的值如下：
- Run
- Whitelist
- Greylist
- Deny

如果使用 “Run”，则当该特征码被触发时，脚本将尝试执行（使用 `require_once` 语句）一个由 `[Param]` 值指定的外部 PHP 脚本（工作目录应为脚本的 “/vault/” 目录）。

示例：`127.0.0.0/8 Run example.php`

如果您希望针对某些特定 IP 和/或 CIDR 执行特定的 PHP 代码，这可能会很有用。

如果使用“Whitelist”，则当该特征码被触发时，脚本将重置所有检测结果（如果有任何检测结果）并终止测试函数。 `[Param]` 将被忽略。 此函数等效于将特定的 IP 或 CIDR 加入白名单，使其不被检测。

示例：`127.0.0.1/32 Whitelist`

如果使用“Greylist”，则当该特征码被触发时，脚本将重置所有检测结果（如果有任何检测结果）并跳到下一个特征码文件继续处理。 `[Param]` 将被忽略。

示例：`127.0.0.1/32 Greylist`

如果使用 “Deny” 则当该特征码被触发时，假设尚未针对给定 IP 地址和/或给定 CIDR 触发白名单特征码，对受保护页面的访问将被拒绝。 “Deny” 是实际阻止某个 IP 地址和/或 CIDR 范围时会用到的值。 当触发任何使用 “Deny” 的特征码时，将生成脚本的“访问被拒绝”页面，并终止对受保护页面的请求。

“Deny” 接受的 `[Param]` 值将被解析到"访问被拒绝"页面输出中，作为所援引的原因提供给客户端/用户，说明为何拒绝其访问所请求页面的原因。 它可以是一个简短而简单的句子，解释您选择阻止他们的原因（任何内容都可以，甚至可以是像“我不想让您访问我的网站”这样简单的消息），也可以是脚本提供的一小部分简写词之一，如果使用了简写词，脚本会将其替换为预先准备好的、解释为何阻止该客户端/用户的说明。

这些预先准备好的说明支持多语言，并可由脚本根据您通过 `lang` 脚本配置指令指定的语言进行翻译。 此外，您可以通过脚本配置中的指令，指示脚本根据 `[Param]` 值来忽略使用这些简写词的 “Deny” 特征码（每个简写词都有一个对应的指令，用于处理相应特征码或忽略它们）。 但是，不使用这些简写词的 `[Param]` 值不支持多语言，因此不会被脚本翻译，此外，也不直接受脚本配置的控制。

可用的简写词为：
- Attacks
- Bogon
- Cloud
- Generic
- Legal
- Malware
- Proxy
- Spam

#### 6.1 标签

##### 6.1.0 章节标签

如果要将自定义特征码分成单独的章节，您可以识别这些各个章节为脚本通过在每个章节的特征码之后紧接着添加一个“章节标签”及您特征码章节的名称，伴随着特征码章节名字（看下面的例子）。

```
# 章节一。
1.2.3.4/32 Deny Bogon
2.3.4.5/32 Deny Cloud
4.5.6.7/32 Deny Generic
5.6.7.8/32 Deny Spam
6.7.8.9/32 Deny Proxy
Tag: 章节一
```

要终止章节标签，并确保标签不会被错误地归到更早的特征码章节对于特征码章节从较早的在特征码文件，确保有至少有两个连续的换行符之间您的标签和您的较早的特征码章节。 任何未标记特征码将默认为“IPv4”或“IPv6”（取决于特征码类型被触发）。

```
1.2.3.4/32 Deny Bogon
2.3.4.5/32 Deny Cloud

4.5.6.7/32 Deny Generic
5.6.7.8/32 Deny Spam
Tag: 章节一
```

在上面的例子`1.2.3.4/32`和`2.3.4.5/32`将标为“IPv4”，而`4.5.6.7/32`和`5.6.7.8/32`将标为“章节一”.

同样逻辑也可以应用于分离其他标签类型。

特别是，当假阳性发生时，当出现假阳性时，章节标签对调试非常有用，因为它提供了一个简单的方法来定位问题的确切来源，并且对于在通过前端日志页面查看日志文件时过滤日志条目也非常有用（章节名称可通过前端日志页面进行点击，并可用作过滤标准）。 如果在一些特征码章节中章节标签是省略，当这些特征码被触发时，CIDRAM使用特征码文件的名称以及阻止的 IP 地址类型（IPv4或IPv6）作为后备，因此，章节标签是完全可选的。 但是，在某些情况下，可能会推荐使用它们，例如特征码文件模糊地命名，或当难以清楚地识别阻止请求的特征码的来源时。

##### 6.1.1 过期标签

如果您希望特征码在一段时间后过期，与章节标签类似，您可以使用“过期标签”来指定特征码何时应停止有效。 过期标签使用格式“年年年年.月月.日日”（看下面的例子）。

```
# 章节一。
1.2.3.4/32 Deny Generic
2.3.4.5/32 Deny Generic
Expires: 2016.12.31
```

过期的特征码永远不会被任何请求触发。

##### 6.1.2 原产标签

如果您想要指定某个特定特征码的原产国，可以使用“原产标签”来实现。 原产标签接受与其适用的特征码相对应的国家的“[ISO 3166-1 二位字母](https://zh.wikipedia.org/wiki/ISO_3166-1)”代码。 这些代码必须写成大写（小写或混合大小写不能正确显示）。 当使用原产标签时，对于因该标签所适用的特征码而被阻止的任何请求，该信息会被添加到“为什么被阻止”日志字段条目中。

如果安装了可选的“flags CSS”组件，当通过前端日志页面查看日志文件时，由原产标签附加的信息被其相应的国旗取代。 无论是原始形式还是国旗形式，此信息均可点击，并当点击时，它将通过其他类似的识别性日志条目来过滤日志条目（从而有效地启用日志页面按来源国过滤）。

注意：从技术上讲，这不是任何形式的地理定位，因为它不涉及从IP查找特定的位置信息，反而，它允许我们当请求被特定的特征码阻止时明确指出一个原产国。 同一个特征码章节允许有多个原产标签。

假设的例子：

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

任何标签都可以联合使用，所有标签都是可选（看下面的例子）。

```
# 示例章节。
1.2.3.4/32 Deny Generic
Origin: US
Tag: 示例章节
Expires: 2016.12.31
```

##### 6.1.3 延缓标签

当安装并启用了大量特征码文件时，安装可能会变得非常复杂，并且可能存在一些重叠的特征码。 在这些情况下，为了防止在阻止事件期间触发多个重叠的特征码，在某些其他特定特征码文件已安装并启用的情况下，延缓标签可用于延缓特定特征码章节。 在某些特征码比其他特征码更频繁更新的情况下，这可能很有用，以更频繁更新的特征码为优先，延后较不频繁更新的特征码。

延缓标签与其他类型的标签类似地使用。 标签的值应为要优先使用的特征码文件的名称。

例子：

```
1.2.3.4/32 Deny Generic
Origin: AA
2.3.4.5/32 Deny Generic
Origin: BB
Defers to: preferred_signatures.dat
```

##### 6.1.4 剖析标签

剖析标签提供了一种在IP测试页面上显示其他信息的方式，并可被模块和辅助规则利用来实现更复杂的行为和经过微调的决策。

剖析标签的使用类似于其他类型的标签。 剖析标签的值可用作模块和辅助规则的条件。 剖析标签可以通过用分号分隔来提供多个值。 最终用户永远不会看到剖析标签的值。

例子：

```
1.2.3.4/32 Deny Generic
2.3.4.5/32 Deny Generic
Profile: Example;Just some generic stuff;Foo;Bar
Origin: BB
```

#### 6.2 YAML

##### 6.2.0 YAML基本概念

可在特征码文件中使用简化形式的 YAML 标记，以便为各个特征码章节定义特定的行为和设置。 如果希望配置指令的值因各个特征码和特征码章节而异，这可能会很有用（例如；如果您想提供一个电子邮件地址为支持票为任何用户拦截的通过一个特定的特征码，但不希望提供一个电子邮件地址为支持票为用户拦截的通过任何其他特征码；如果您想一些具体的特征码到触发页面重定向；如果您想标记一个特征码为使用的hCaptcha；如果您想日志拦截的访问到单独的文件按照个人特征码和/或特征码章节）。

使用YAML标记在特征码文件是完全可选（即，如果您想用这个，您可以用这个，但您没有需要用这个），并可以利用大多数（但并非全部）配置指令。

注意：YAML标记实施在CIDRAM 是很简单也很有限；它的目标是使用熟悉的 YAML 标记形式，满足 CIDRAM 的特定需求，但既不遵循也不符合官方规范（因此，将不会是相同的其他实现别处，和可能不适合其他项目别处）。

在CIDRAM，YAML标记段被识别到脚本通过使用三个连字符（“---”），并随其所属的特征码章节一起以双换行符终止。 一个典型的YAML标记段在一个特征码章节被组成的三个连字符在一行立马之后的 CIDR列表和任何标签，接着是二维表为键值对（第一维，配置指令类别；第二维，配置指令）为哪些配置指令应修改（和哪些值）每当一个特征码内那特征码章节被触发（看下面的例子）。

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

#### 6.3 辅

##### 6.3.0 忽略特征码章节

此外，如果您想CIDRAM完全忽略一些具体的章节内的任何特征码文件，您可以使用`ignore.dat`文件为指定忽略哪些章节。 在新行，写`Ignore`，空间，然后该名称的章节您希望CIDRAM忽略（看下面的例子）。

```
Ignore 章节一
```

这也可以通过使用CIDRAM前端的“章节列表”页面提供的接口来实现。

##### 6.3.1 辅助规则

如果您觉得编写自己的自定义特征码文件或自定义模块对您来说太复杂了，更简单的替代方案可能是使用CIDRAM前端的“辅助规则”页面提供的接口。 通过选择适当的选项并指定有关特定类型的请求的详细信息，您可以指示CIDRAM如何响应这些请求。 在所有特征码文件和模块已经完成执行之后执行“辅助规则”。

##### 6.3.2 保存和激活自定义特征码文件

对于CIDRAM v2及更早，在vault中，您会找到两个文件： `ipv4_custom.dat.RenameMe` 和 `ipv6_custom.dat.RenameMe`。 您可以将自定义特征码保存到这些文件中，或者，如果您愿意，您可以为您的自定义特征码创建新文件，并随意命名。 对于CIDRAM v2及更早，自定义特征码文件必须保存在vault目录的根中。

对于CIDRAM v3及更高，没有预先提供的自定义特征码文件，但您可以为自定义特征码创建新文件，并随意命名。 对于CIDRAM v3及更高，自定义特征码文件必须保存在CIDRAM安装的“signatures”目录中。

要“激活”自定义特征码文件，必须通过配置文件中的“ipv4”或“ipv6”配置指令引用它们（取决于自定义特征码文件是用于IPv4特征码还是 IPv6特征码）。

对于CIDRAM v2及更早，“ipv4”和“ipv6”位于“signatures”配置类别下。

对于CIDRAM v3及更高，“ipv4”和“ipv6”位于“components”配置类别下。

#### 6.4 <a name="MODULE_BASICS"></a>基本概念（对于模块）

模块可用于扩展CIDRAM 的功能，执行额外的任务，或处理额外的逻辑。

由于模块是作为PHP文件编写的，如果您对CIDRAM代码库有足够的了解，则可以根据需要构建模块，并根据需要编写模块特征码（在合理范围的什么可以用PHP来完成内）。

*注意：如果您不舒服使用PHP代码，则不建议编写自己的模块。*

CIDRAM提供了一些用于模块的功能，这将使编写自己的模块变得更简单和容易。 有关此功能的信息如下所述。

#### 6.5 模块功能

##### 6.5.0 “$this->trigger”

模块特征码通常使用 `$this->trigger` 编写。 在大多数情况下，为了编写模块，这个闭包比其他任何东西都重要。

`$this->trigger` 接受 4 个参数：`$Condition`、`$ReasonShort`、`$ReasonLong` （可选的）、和 `$DefineOptions` （可选的）。

`$Condition` 感实性被评估，和如果是true（真），特征码是“触发”。 如果是false（假），特征码不是“触发”。 `$Condition` 通常包含 PHP 代码来评估应该导致请求被阻止的条件。

当特征码被“触发”时，`$ReasonShort` 在“为什么被阻止”字段中被引用。

`$ReasonLong` 是一个可选消息，当用户/客户端被阻止时显示给用户/客户端，解释为什么他们被阻止。 省略时默认为标准的“拒绝访问”消息。

`$DefineOptions` 是一个包含键/值对的可选数组，用于定义特定于请求实例的配置选项。 配置选项将在特征码被“触发”时应用。

`$this->trigger` 当特征码是“触发”时将返回true（真），当特征码不是“触发”时将返回false（假）。

##### 6.5.1 “$this->bypass”

特征码旁路通常使用`$this->bypass`编写。

`$this->bypass`接受3个参数：`$Condition`、`$ReasonShort`、和`$DefineOptions`（可选的）。

`$Condition`感实性被评估，和如果是true（真），旁路是“触发”。 如果是false（假），旁路不是“触发”。 `$Condition`通常包含PHP代码来评估应不该导致请求被阻止的条件。

当旁路被“触发”时，`$ReasonShort`在“为什么被阻止”字段中被引用。

`$DefineOptions`是一个包含键/值对的可选数组，用于定义特定于请求实例的配置选项。 配置选项将在旁路被“触发”时应用。

`$this->bypass`当旁路是“触发”时将返回true（真），当旁路不是“触发”时将返回false（假）。

##### 6.5.2 “$this->dnsReverse”

这可以用来获取IP 地址的主机名。 如果您想创建一个模块来阻止主机名，这个闭包可能是有用的。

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

#### 6.6 模块变量

模块在其自己的范围内执行，并且由模块定义的任何变量将不能被其他模块访问，也不由父脚本，除非它们存储在`$CIDRAM`数组中（模块执行完成后，其他所有内容都将被擦洗）。

下面列出了一些可能对您的模块有用的常见变量：

变量 | 说明
----|----
`$this->BlockInfo['DateTime']` | 当前日期和时间。
`$this->BlockInfo['IPAddr']` | 当前请求的 IP 地址。
`$this->BlockInfo['IPAddrResolved']` | 如果当前请求的 IP 地址是6to4、Teredo、或ISATAP地址，则该地址将解析为其IPv4等效地址。 如果不是，它将是当前请求的 IP 地址。
`$this->BlockInfo['ScriptIdent']` | CIDRAM脚本版本。
`$this->BlockInfo['Query']` | 当前请求的查询。
`$this->BlockInfo['Referrer']` | 当前请求的引用者（如果存在）。
`$this->BlockInfo['UA']` | 当前请求的用户代理【user agent】。
`$this->BlockInfo['UALC']` | 当前请求的用户代理【user agent】（小写）。
`$this->BlockInfo['ReasonMessage']` | 当前请求被阻止时显示给用户/客户端的消息。
`$this->BlockInfo['SignatureCount']` | 当前请求的触发的特征码数量。
`$this->BlockInfo['Signatures']` | 针对当前请求触发的任何特征码的参考信息。
`$this->BlockInfo['WhyReason']` | 针对当前请求触发的任何特征码的参考信息。
`$this->BlockInfo['Request_Method']` | 当前请求的请求方法。
`$this->BlockInfo['Protocol']` | 当前请求的协议。

---


### 7. <a name="SECTION7"></a>已知的兼容问题

下列软件包和产品被发现与CIDRAM 不兼容：
- __[Endurance Page Cache](https://github.com/CIDRAM/CIDRAM/issues/52)__
- __[Mix.com](https://github.com/CIDRAM/CIDRAM/issues/80)__

已提供模块以确保以下软件包和产品与CIDRAM兼容：
- __[BunnyCDN](https://github.com/CIDRAM/CIDRAM/issues/56)__
- __[Quic cloud](https://wordpress.org/support/topic/quic-dot-cloud-requires-all-ips-allowed/)__

*另请参阅：[兼容性图表](https://maikuolan.github.io/Compatibility-Charts/)。*

---


### 8. <a name="SECTION8"></a>常见问题（FAQ）

- [CIDRAM 可以阻止整个国家吗？](#user-content-BLOCK_ENTIRE_COUNTRIES)
- [特征码多久更新一次？](#user-content-SIGNATURE_UPDATE_FREQUENCY)
- [我在使用CIDRAM时遇到问题和我不知道该怎么办！请帮忙！](#user-content-ENCOUNTERED_PROBLEM_WHAT_TO_DO)
- [我被 CIDRAM 阻止访问我想访问的网站！请帮忙！](#user-content-BLOCKED_WHAT_TO_DO)
- [我想使用CIDRAM v2~v4与早于7.2的 PHP版本；您能帮我吗？](#user-content-MINIMUM_PHP_VERSION_V3)
- [我可以用单个 CIDRAM 安装保护多个域吗？](#user-content-PROTECT_MULTIPLE_DOMAINS)
- [我不想费心安装这个并让它与我的网站配合使用；我可以直接付钱请您全权代办吗？](#user-content-PAY_YOU_TO_DO_IT)
- [我可以聘请您或本项目的任何开发者从事私人工作吗？](#user-content-HIRE_FOR_PRIVATE_WORK)
- [我需要专家级的修改、定制等；您能帮我吗？](#user-content-SPECIALIST_MODIFICATIONS)
- [我是开发人员、网站设计师或程序员。 我可以接受或提供与本项目相关的工作吗？](#user-content-ACCEPT_OR_OFFER_WORK)
- [我想为这个项目做出贡献；我可以这样做吗？](#user-content-WANT_TO_CONTRIBUTE)
- [可以使用cron自动更新吗？](#user-content-CRON_TO_UPDATE_AUTOMATICALLY)
- [什么是“违规”？](#user-content-WHAT_ARE_INFRACTIONS)
- [CIDRAM 可以阻止主机名吗？](#user-content-BLOCK_HOSTNAMES)
- [在“default_dns”中我可以使用什么？](#user-content-WHAT_CAN_I_USE_FOR_DEFAULT_DNS)
- [我可以使用CIDRAM保护网站以外的东西吗（例如，电子邮件服务器，FTP，SSH，IRC等）？](#user-content-PROTECT_OTHER_THINGS)
- [如果我在使用CDN或缓存服务的同时使用CIDRAM，会发生问题吗？](#user-content-CDN_CACHING_PROBLEMS)
- [CIDRAM会保护我的网站免受DDoS攻击吗？](#user-content-DDOS_ATTACKS)
- [当我通过更新页面启用或停用模块或特征码文件时，它们会在配置中按字母数字排序。 我可以更改它们的排序方式吗？](#user-content-CHANGE_COMPONENT_SORT_ORDER)
- [“PDO DSN”是什么？如何将 PDO 与 CIDRAM 一起使用？](#user-content-HOW_TO_USE_PDO)
- [CIDRAM 正在阻止 cron 任务。 如何解决这个问题？](#user-content-BLOCK_CRON)

#### <a name="BLOCK_ENTIRE_COUNTRIES"></a>CIDRAM 可以阻止整个国家吗？

它可以。 最简单的方法是安装BGPView模块或IP-API模块并根据需要进行配置。

#### <a name="SIGNATURE_UPDATE_FREQUENCY"></a>特征码多久更新一次？

更新频率因相关特征码文件而异。 所有 CIDRAM 特征码文件的维护者通常都会尽量保持其特征码为最新，但由于我们所有人都有各种其他承诺、在项目之外的生活，并且我们的项目付出没有经济补偿（即报酬），因此无法保证精确的更新时间表。 通常，只要有足够的时间就会更新特征码，维护者通常会根据必要性和范围内变化发生的频率来确定优先级。 如果您愿意提供任何帮助，我们将始终感激不尽。

#### <a name="ENCOUNTERED_PROBLEM_WHAT_TO_DO"></a>我在使用CIDRAM时遇到问题和我不知道该怎么办！请帮忙！

- 您使用软件的最新版本吗？您使用特征码文件的最新版本吗？如果这两个问题的答案是不，尝试首先更新一切，然后检查问题是否仍然存在。 如果它仍然存在，继续阅读。
- 您检查过所有的文档吗？如果没有做，请这样做。 如果文档不能解决问题，继续阅读。
- 您检查过[issues页面](https://github.com/CIDRAM/CIDRAM/issues)吗？检查是否已经提到了问题。 如果已经提到了，请检查是否提供了任何建议，想法或解决方案。 按照需要尝试解决问题。
- 如果问题仍然存在，请通过在issues页面上创建新issue寻求帮助。

#### <a name="BLOCKED_WHAT_TO_DO"></a>我被 CIDRAM 阻止访问我想访问的网站！请帮忙！

CIDRAM 为网站所有者提供了一种阻止不良流量的手段，但网站所有者须自行决定如何使用 CIDRAM。 如果出现与 CIDRAM 默认特征码文件相关的误报，可以进行纠正。 但若要从特定网站解除阻止，您需要与相关网站的所有者沟通。 在需要进行纠正的情况下，他们至少需要更新其签名文件和/或安装。 在其他情况下（例如，当他们修改了他们的安装，当他们创建自己的自定义特征码等），解决您的问题完全是他们的责任，完全不在我们的控制范围内。

#### <a name="MINIMUM_PHP_VERSION_V3"></a>我想使用CIDRAM v2~v4与早于7.2的 PHP版本；您能帮我吗？

不能。PHP≥7.2 是 CIDRAM v2~v4的最低要求。

*另请参阅：[兼容性图表](https://maikuolan.github.io/Compatibility-Charts/)。*

#### <a name="PROTECT_MULTIPLE_DOMAINS"></a>我可以用单个 CIDRAM 安装保护多个域吗？

可以。 CIDRAM安装未绑定到特定域，因此可以用来保护多个域。 通常，如果某个 CIDRAM 安装仅保护一个域，我们称之为“单域安装”，如果某个 CIDRAM 安装保护多个域和/或子域，我们称之为“多域安装”。 如果您进行多域安装并需要使用不同的特征码文件为不同的域，或需要针对不同的域以不同方式配置 CIDRAM，这可以做到。 加载配置文件后（`config.yml`），CIDRAM将寻找“配置覆盖文件”特定于所请求的域（`xn--cjs74vvlieukn40a.tld.config.yml`），并如果发现，配置覆盖文件中定义的任何配置值将用于本次执行实例而不是由配置文件定义的配置值。 配置覆盖文件与配置文件相同，并通过您的决定，可能包含 CIDRAM 可用的所有配置指令，也可能只包含与配置文件中所定义值不同的一小部分必要内容。 配置覆盖文件根据它们旨在的域来命名（所以，例如，如果您需要一个配置覆盖文件为域，`https://www.some-domain.tld/`，它的配置覆盖文件应该被命名`some-domain.tld.config.yml`，和它应该放置在`vault`与配置文件，`config.yml`）。 域名是从标题`HTTP_HOST`派生的；“www”被忽略。

#### <a name="PAY_YOU_TO_DO_IT"></a>我不想费心安装这个并让它与我的网站配合使用；我可以直接付钱请您全权代办吗？

也许。 这是根据具体情况考虑的。 告诉我们您需要什么，您提供什么，和我们会告诉您是否可以帮忙。

#### <a name="HIRE_FOR_PRIVATE_WORK"></a>我可以聘请您或本项目的任何开发者从事私人工作吗？

*参见上文。*

#### <a name="SPECIALIST_MODIFICATIONS"></a>我需要专家级的修改、定制等；您能帮我吗？

*参见上文。*

#### <a name="ACCEPT_OR_OFFER_WORK"></a>我是开发人员、网站设计师或程序员。 我可以接受或提供与本项目相关的工作吗？

可以。 我们的许可证并不禁止这一点。

#### <a name="WANT_TO_CONTRIBUTE"></a>我想为这个项目做出贡献；我可以这样做吗？

可以。 对项目的贡献是欢迎。 有关详细信息，请参阅“CONTRIBUTING.md”。

#### <a name="CRON_TO_UPDATE_AUTOMATICALLY"></a>可以使用cron自动更新吗？

可以。 前端有内置了API，外部脚本可以使用它与更新页面进行交互。 一个单独的脚本，“[Cronable](https://github.com/Maikuolan/Cronable)”，是可用，它可以由您的cron manager或cron scheduler程序使用于自动更新此和其他支持的包（此脚本提供自己的文档）。

#### <a name="WHAT_ARE_INFRACTIONS"></a>什么是“违规”？

“特征码计数”和“违规”都与在任何特定请求期间触发的特征码的严重性和数量是有关，无论是由于特征码文件、模块、辅助规则、还是其他原因。 但是，虽然“特征码计数”仅针对该特定请求持续存在，但“违规”可以持续存在由 `default_tracktime` 确定的请求数量。

这提供了一种机制：如果来自某个潜在危险源的请求在之前一次请求中已因足够数量的违规而被阻止，则针对该源的后续请求亦可被阻止。

#### <a name="BLOCK_HOSTNAMES"></a>CIDRAM 可以阻止主机名吗？

可以做。这可以通过创建辅助规则或自定义模块来实现。

![阻止主机名的辅助规则](https://raw.githubusercontent.com/CIDRAM/Docs/master/assets/auxrule_block_hostname.png)

#### <a name="WHAT_CAN_I_USE_FOR_DEFAULT_DNS"></a>在“default_dns”中我可以使用什么？

通常，任何可靠的 DNS服务器的 IP应该就足够了。 如果您正在寻找建议，[public-dns.info](https://public-dns.info/)和[OpenNIC](https://servers.opennic.org/)提供已知的公共DNS服务器的广泛列表。 或者，请参阅下表：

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
`89.233.43.71`<br />`91.239.100.100 `<br />`2001:67c:28a4::`<br />`2a01:3a0:53:53::` | [UncensoredDNS](https://blog.uncensoreddns.org/)
`208.76.50.50`<br />`208.76.51.51` | [SmartViper](https://www.markosweb.com/free-dns/)

*注意：我对任何列出的 DNS服务或其他方式的隐私惯例，安全性，功效和可靠性不做任何声明或保证。 请在做出关于他们的决定时做您自己的研究。*

#### <a name="PROTECT_OTHER_THINGS"></a>我可以使用CIDRAM保护网站以外的东西吗（例如，电子邮件服务器，FTP，SSH，IRC等）？

您可以（在法律意义上说），但不应该（在技术和实际意义上）。 我们的许可证不限制哪些技术实施CIDRAM，但CIDRAM 是一种WAF（Web应用程序防火墙），一直旨在保护网站。 因为它没有考虑到其他技术，所以它不太可能有效或为其他技术提供可靠的保护，实施可能会很困难，并且假阳性和检测错过的风险非常高。

#### <a name="CDN_CACHING_PROBLEMS"></a>如果我在使用CDN或缓存服务的同时使用CIDRAM，会发生问题吗？

也许。 这取决于相关服务的性质以及您如何使用它。 通常，如果您只缓存静态资产（例如，图像，CSS等；任何通常不会随时间变化的东西），则不应该有任何问题。 但是，如果缓存的内容在请求时通常会动态生成，或者如果您正在缓存POST请求的结果，那么可能会有问题（这基本上会使您的网站及其环境成为强制静态，并且CIDRAM 不太可能在强制静态环境中提供任何有意义的好处）。 CIDRAM也可能有特定的配置要求，具体取决于您使用的CDN或缓存服务（您需要确保为您正在使用的特定CDN或缓存服务正确配置CIDRAM）。 未能正确配置CIDRAM 可能会导致严重假阳性和检测错过。

#### <a name="DDOS_ATTACKS"></a>CIDRAM会保护我的网站免受DDoS攻击吗？

简而言之：不能。

稍详细的回答：CIDRAM 将有助于减少不需要的流量对您的网站可能造成的影响（从而降低带宽成本），为您的硬件（例如，您的服务器处理请求的能力），并可以帮助减少各种其他潜在的负面影响。 然而，为了理解这个问题，必须记住两件重要的事情。

首先，CIDRAM 是一个PHP包，因此可以在安装PHP 的机器上运行。 这意味着CIDRAM只能在服务器收到请求后才能看到并阻止请求。 其次，有效的DDoS缓解应该在请求到达DDoS攻击所针对的服务器之前对其进行过滤。 理想情况下，DDoS攻击应该在能够首先到达目标服务器之前通过能够丢弃或重新路由与攻击相关的流量的解决方案来检测和缓解。

这可以使用专用的内部部署硬件解决方案，基于云的解决方案，如专用的DDoS缓解服务，通过耐DDoS网络路由域名的 DNS，基于云的过滤，或者它们的一些组合实施。 无论如何，这个问题有点太复杂，不能仅仅用一到两个段落来解释，所以如果这是您想追求的主题，我会建议您做进一步的研究。 当DDoS攻击的本质被正确理解时，这个答案会更有意义。

#### <a name="CHANGE_COMPONENT_SORT_ORDER"></a>当我通过更新页面启用或停用模块或特征码文件时，它们会在配置中按字母数字排序。 我可以更改它们的排序方式吗？

可以。 如果您需要强制某些文件以特定顺序执行，您可以在列出配置指令的位置中的在他们的名字之前添加一些任意数据，并用冒号分隔。 当更新页面随后再次对文件进行排序时，这个添加的任意数据会影响排序顺序，因此导致它们按照您想要的顺序执行，并且不需要重命名它们。

例如，假设配置指令包含如下列出的文件：

```YAML
modules: |
 file1.php
 file2.php
 file3.php
 file4.php
 file5.php
```

如果您想首先执行`file3.php`，您可以在文件名前添加`aaa:`或类似：

```YAML
modules: |
 file1.php
 file2.php
 aaa:file3.php
 file4.php
 file5.php
```

然后，如果启用了新文件`file6.php`，当更新页面再次对它们进行排序时，它应该像这样结束：

```YAML
modules: |
 aaa:file3.php
 file1.php
 file2.php
 file4.php
 file5.php
 file6.php
```

当文件禁用时的情况是相同的。 相反，如果您希望文件最后执行，您可以在文件名前添加`zzz:`或类似。 在任何情况下，您都不需要重命名相关文件。

#### <a name="HOW_TO_USE_PDO"></a>“PDO DSN”是什么？如何将 PDO 与 CIDRAM 一起使用？

“PDO” 是 “[PHP Data Objects](https://www.php.net/manual/zh/intro.pdo.php)” 的首字母缩写（它的意思是“PHP数据对象”）。 它为PHP提供了一个接口，使其能够连接到各种PHP应用程序通常使用的某些数据库系统。

“DSN” 是 “[data source name](https://en.wikipedia.org/wiki/Data_source_name)” 的首字母缩写（它的意思是“数据源名称”）。 “PDO DSN”向PDO描述了它应如何连接到数据库。

CIDRAM 可以将PDO用于缓存。 为了使其正常工作，您需要相应地配置CIDRAM，从而启用PDO，需要为CIDRAM创建一个新数据库以供使用（如果您尚未想到要供CIDRAM使用的数据库），并需要按照以下结构在数据库中创建一个新表。

当数据库连接成功，但必要的表不存在时，CIDRAM 将尝试自动创建该表。 但是，此行为尚未经过广泛测试，因此无法保证成功。

当然，这仅在您确实希望CIDRAM使用PDO时适用。 如果您对CIDRAM使用平面文件缓存（按照其默认配置）或提供的任何其他各种缓存选项感到足够满意，则无需费心设置数据库，数据库表等。

下面描述的结构使用“cidram”作为其数据库名称，但是您可以使用任何想要的数据库名称，只要在DSN配置中名称被复制。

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

CIDRAM 的`pdo_dsn`应配置如下。

```
取决于所使用的数据库驱动程序......
├─4d （警告：实验性，未经测试，不建议！）
│ │
│ │         ╔═══════╗
│ └─4D:host=localhost;charset=UTF-8
│           ╚╤══════╝
│            └要查找数据库的主机。
├─cubrid
│ │
│ │             ╔═══════╗      ╔═══╗        ╔═════╗
│ └─cubrid:host=localhost;port=33000;dbname=example
│               ╚╤══════╝      ╚╤══╝        ╚╤════╝
│                │              │            └要使用的数据库的名称。
│                │              │
│                │              └连接的主机端口号。
│                │
│                └要查找数据库的主机。
├─dblib
│ │
│ │ ╔═══╗      ╔═══════╗        ╔═════╗
│ └─dblib:host=localhost;dbname=example
│   ╚╤══╝      ╚╤══════╝        ╚╤════╝
│    │          │                └要使用的数据库的名称。
│    │          │
│    │          └要查找数据库的主机。
│    │
│    └可能的值： “mssql”， “sybase”， “dblib”。
├─firebird
│ │
│ │                 ╔═══════════════════╗
│ └─firebird:dbname=/path/to/database.fdb
│                   ╚╤══════════════════╝
│                    ├可以是本地数据库文件的路径。
│                    │
│                    ├可以连接主机和端口号。
│                    │
│                    └如果要使用此功能，请参阅Firebird文档。
├─ibm
│ │
│ │         ╔═════╗
│ └─ibm:DSN=example
│           ╚╤════╝
│            └要连接的在目录中数据库。
├─informix
│ │
│ │              ╔═════╗
│ └─informix:DSN=example
│                ╚╤════╝
│                 └要连接的在目录中数据库。
├─mysql （最推荐！）
│ │
│ │              ╔═════╗      ╔═══════╗      ╔══╗
│ └─mysql:dbname=example;host=localhost;port=3306
│                ╚╤════╝      ╚╤══════╝      ╚╤═╝
│                 │            │              └连接的主机端口号。
│                 │            │
│                 │            └要查找数据库的主机。
│                 │
│                 └要使用的数据库的名称。
├─oci
│ │
│ │            ╔═════╗
│ └─oci:dbname=example
│              ╚╤════╝
│               ├可以参考特定的在目录中数据库。
│               │
│               ├可以连接主机和端口号。
│               │
│               └如果要使用此功能，请参阅Oracle文档。
├─odbc
│ │
│ │      ╔═════╗
│ └─odbc:example
│        ╚╤════╝
│         ├可以参考特定的在目录中数据库。
│         │
│         ├可以连接主机和端口号。
│         │
│         └如果要使用此功能，请参阅ODBC/DB2文档。
├─pgsql
│ │
│ │            ╔═══════╗      ╔══╗        ╔═════╗
│ └─pgsql:host=localhost;port=5432;dbname=example
│              ╚╤══════╝      ╚╤═╝        ╚╤════╝
│               │              │           └要使用的数据库的名称。
│               │              │
│               │              └连接的主机端口号。
│               │
│               └要查找数据库的主机。
├─sqlite
│ │
│ │        ╔════════╗
│ └─sqlite:example.db
│          ╚╤═══════╝
│           └要使用的本地数据库文件的路径。
└─sqlsrv
  │
  │               ╔═══════╗ ╔══╗          ╔═════╗
  └─sqlsrv:Server=localhost,1521;Database=example
                  ╚╤══════╝ ╚╤═╝          ╚╤════╝
                   │         │             └要使用的数据库的名称。
                   │         │
                   │         └连接的主机端口号。
                   │
                   └要查找数据库的主机。
```

如果不确定如何构造DSN，请尝试先查看它是否按原样工作，而不进行任何更改。

请注意， `pdo_username` 和 `pdo_password` 应与您为数据库选择的用户名和密码相同。

#### <a name="BLOCK_CRON"></a>CIDRAM 正在阻止 cron 任务。 如何解决这个问题？

如果您为了cronjobs的目的使用专用文件，如果在普通用户请求期间不需要调用它（即，在cronjobs上下文之外），解决此问题的最直接方法是在cronjobs期间不要执行CIDRAM（即，不要将CIDRAM链接到负责处理cronjobs的文件）。

或者，如果那不可能，但是您的cron服务器的 IP 地址相对一致且可预测，您可以尝试将cron服务器的 IP 地址列入白名单，通过在自定义特征码文件中为其创建白名单特征码，或通过创建辅助规则为其。 如果您的cron服务器的 IP 地址定期旋转并且不是特别可预测，但仍然来自同一特定网络，您可以尝试在`ignore.dat`文件中列出负责阻止该特征码的特征码章节的名称。

如果您尝试了所有这些想法，但没有一个对您有用，或者如果您需要帮助弄清楚如何做，您可以在CIDRAM 的issues页面上创建新issue，以寻求帮助。

---


### 9. <a name="SECTION9"></a>法律信息

#### 9.0 章节前言

本文档章节描述了有关该软件包的使用和实施的可能法律考虑事项，并提供一些基本的相关信息。 这对于一些用户来说可能很重要，作为确保遵守其运营所在国家可能存在的任何法律要求的一种手段。 一些用户可能需要根据这些信息调整他们的网站政策。

首先，请认识到我（软件包作者）不是律师或合格的法律专业人员。 因此，我无法提供法律建议。 此外，在某些情况下，不同国家和地区的具体法律要求可能会有所不同。 这些不同的法律要求有时可能会相互矛盾（例如：支持[隐私权](https://zh.wikipedia.org/wiki/%E9%9A%90%E7%A7%81%E6%9D%83)和[被遗忘权](https://zh.wikipedia.org/wiki/%E8%A2%AB%E9%81%BA%E5%BF%98%E6%AC%8A)的国家，与倾向于广泛数据保留的国家相比）。 还要考虑到对软件包的访问不限于特定的国家或辖区，因此，软件包用户群很可能在地理上多样化。 考虑到这些因素，我无法就所有方面、对所有用户说明“法律合规”意味着什么。 不过，我希望这里的信息能够帮助您自行决定在软件包的上下文中保持法律合规所必须做什么。 如果您对此处的信息有任何疑问或担忧，或者您需要从法律角度提供更多帮助和建议，我会建议咨询合格的法律专业人员。

#### 9.1 责任与免责

正如软件包许可证已声明的那样，本软件包不提供任何担保。 这包括（但不限于）所有责任范围。 本软件包是为您的方便而提供的，希望它能对您有用并为您带来一些益处。 但是，使用或实施该软件包是您自己的选择。 您不是被迫使用或实施该软件包，但是当您这样做时，您需要对该决定负责。 对于您所做决定的后果，我以及任何其他软件包贡献者均不承担法律责任，无论是直接的、间接的、暗示的还是其他方式的。

#### 9.2 第三方

取决于其确切的配置和实施，在某些情况下，该软件包可能与第三方进行通信和共享信息。 在某些情况下，某些司法管辖区可能会将此信息定义为“[个人可识别信息](https://zh.wikipedia.org/wiki/%E5%80%8B%E4%BA%BA%E5%8F%AF%E8%AD%98%E5%88%A5%E8%B3%87%E8%A8%8A)”（PII）。

这些信息如何被这些第三方使用，是受这些第三方制定的各种政策的约束，并且超出了本文档的范围。 但是，在所有这些情况下，与这些第三方共享信息的功能可以禁用。 在所有这些情况下，如果您选择启用它，您有责任自行研究与此相关的任何疑虑（例如，您对这些第三方在隐私、安全以及 PII 使用方面的做法有所担心）。 如果存在任何疑问，或者您对PII方面的这些第三方的行为不满意，最好不要与这些第三方共享任何信息。

为透明起见，下面说明了所共享信息的类型以及与谁共享。

##### 9.2.0 主机名查找

如果您使用任何旨在与主机名配合使用的功能或模块（例如，“坏主机阻塞模块”，“tor project exit nodes block module”，“搜索引擎验证”），CIDRAM 需要能够以某种方式获取入站请求的主机名。 通常，它会向 DNS 服务器查询入站请求 IP 地址的主机名，或通过安装 CIDRAM 的系统所提供的功能获取该信息（这通常被称为“主机名查找”）。 默认定义的 DNS服务器属于[Google DNS](https://dns.google.com/)服务（但可以通过配置轻松更改）。 与之通信的具体服务是可配置的，并取决于您如何配置软件包。 在使用安装CIDRAM 的系统提供的功能的情况下，您需要联系系统管理员，以确定主机名查找使用哪些路由。 通过避免受影响的模块或根据您的需要修改软件包配置，可以防止CIDRAM 中的主机名查找。

*相关配置指令：*
- `general` -> `allow_gethostbyaddr_lookup`
- `general` -> `default_dns`
- `general` -> `force_hostname_lookup`
- `verification` -> `other`
- `verification` -> `search_engines`
- `verification` -> `social_media`

##### 9.2.1 搜索引擎验证和社交媒体验证

当启用搜索引擎验证时，CIDRAM 会尝试执行“正向 DNS 查询”以验证声称源自搜索引擎的请求是否真实。 同样，当启用社交媒体验证时，CIDRAM 对表面上是社交媒体的请求也做同样的处理。 为此，它使用 [Google DNS](https://dns.google.com/) 服务尝试从这些入站请求的主机名解析 IP 地址（在此过程中，这些入站请求的主机名会与该服务共享）。

*相关配置指令：*
- `verification` -> `other`
- `verification` -> `search_engines`
- `verification` -> `social_media`

##### 9.2.2 CAPTCHA

CIDRAM 支持 CAPTCHA。 这些功能需要 API 密钥才能正常工作。 默认情况下处于禁用状态，但可以通过配置所需的 API 密钥来启用。 启用后，该服务可能与 CIDRAM 或用户的浏览器之间发生通信。 这可能涉及通信信息，例如用户的 IP 地址，用户代理，操作系统，以及可用于请求的其他详细信息。

##### 9.2.3 STOP FORUM SPAM（停止论坛垃圾邮件）

[Stop Forum Spam](https://www.stopforumspam.com/) 是一个出色的免费服务，可以帮助保护论坛，博客，和网站免受垃圾邮件制造者。 它提供了一个已知垃圾邮件发送者的数据库，以及一个可用来检查数据库中是否列出 IP 地址，用户名或电子邮件地址的 API。

CIDRAM 提供了一个可选模块，它使用 API 来检查入站请求的 IP 地址是否属于可疑垃圾邮件发送者。 在安装并启用模块后，则可以根据模块的配置和预期用途将用户的 IP 地址与服务共享。

##### 9.2.4 ABUSEIPDB

CIDRAM 提供了一个可选模块，用于使用 [AbuseIPDB](https://www.abuseipdb.com/) API 阻止滥用的 IP 地址。 在安装并启用模块后，则可以根据模块的配置和预期用途将用户的 IP 地址与服务共享。

##### 9.2.5 BGPVIEW, IP-API

CIDRAM 提供可选模块，以使用 [BGPView](https://bgpview.io/) 和 [IP-API](https://ip-api.com/) 执行 ASN 和国家代码查找。 可根据请求的 ASN 或来源国家来阻止或将请求加入白名单。 如果安装并激活其中之一时，则可以根据模块的配置和预期用途将用户的 IP 地址与服务共享。

##### 9.2.6 PROJECT HONEYPOT

CIDRAM 提供了一个可选模块，用于使用 [Project Honeypot](https://www.projecthoneypot.org/) API 阻止滥用的 IP 地址。 在安装并启用模块后，则可以根据模块的配置和预期用途将用户的 IP 地址与服务共享。

#### 9.3 日志记录

由于多种原因，日志记录是 CIDRAM 的重要组成部分。 如果导致误报的阻止事件未被记录，则可能难以诊断和解决误报。 当未记录阻止事件时，可能很难确定CIDRAM在某些情况下的表现如何，也难以确定其不足之处，以及可能需要相应地如何更改配置或特征码，以使其继续按预期运行。 无论如何，部分用户可能不希望记录日志，而且这完全是可选的。 在CIDRAM 中，默认情况下，日志记录处于禁用状态。 要启用它，必须相应地配置CIDRAM。

另外，日志记录是否合法，以及合法允许的范围（例如，可记录的信息类型，多长时间，在什么情况下），可能因司法管辖区和 CIDRAM 的实施上下文而异（例如，您以个人身份还是公司实体身份运营、以商业还是非商业方式运营等）。 因此，仔细阅读本节可能对您有用。

CIDRAM 可以执行多种类型的日志记录。 不同类型的日志记录涉及不同类型的信息，出于各种原因。

##### 9.3.0 阻止事件

CIDRAM 可以执行的主要日志记录类型与“阻止事件”有关。 此类日志记录发生在 CIDRAM 阻止某个请求时，并且可以以三种不同的格式提供：
- 人类可读的日志文件。
- Apache风格的日志文件。
- 序列化日志文件。

记录到人类可读日志文件的阻止事件通常看起来像这样（作为示例）：

```
ID：1234
脚本版本：CIDRAM v1.6.0
日期/时间：Day, dd Mon 20xx hh:ii:ss +0000
IP 地址：x.x.x.x
主机名：dns.hostname.tld
特征码计数：1
特征码参考：x.x.x.x/xx
为什么被阻止：云服务 ("网络名称", Lxx:Fx, [XX])!
用户代理：Mozilla/5.0 (Windows NT 6.1; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/66.0.3359.181 Safari/537.36
重建 URI：https://your-site.tld/index.php
CAPTCHA 状态：已启用。
```

记录到Apache样式的日志文件中的同一阻止事件看起来像这样：

```
x.x.x.x - - [Day, dd Mon 20xx hh:ii:ss +0000] "GET /index.php HTTP/1.1" 200 xxxx "-" "Mozilla/5.0 (Windows NT 6.1; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/66.0.3359.181 Safari/537.36"
```

阻止事件记录通常包括以下信息：
- 阻止事件的 ID 编号。
- 目前正在使用的 CIDRAM版本。
- 阻止事件发生的日期和时间。
- 被阻止请求的 IP 地址。
- 被阻止请求的 IP 地址的主机名（如果可用）。
- 请求触发的特征码数量。
- 触发的特征码引用。
- 阻止事件的原因及相关的基本调试信息。
- 被阻止请求的用户代理（即请求实体如何向请求标识自身）。
- 最初请求的资源的标识符的重建结果。
- 当前请求的 CAPTCHA状态（相关时）。

*此类日志记录所对应的配置指令（三种格式各有一个）：*
- `logging` -> `apache_style_log`
- `logging` -> `serialised_log`
- `logging` -> `standard_log`

当这些指令保留为空时，这种类型的日志记录将保持禁用状态。

##### 9.3.1 CAPTCHA 日志记录

此类日志记录特定于CAPTCHA实例，仅在用户尝试完成CAPTCHA实例时才会发生。

CAPTCHA 日志条目包含尝试完成CAPTCHA实例的用户的 IP 地址，尝试发生的日期和时间以及 CAPTCHA 状态。 CAPTCHA 日志条目通常看起来像这样（作为示例）：

```
IP 地址：x.x.x.x - 日期/时间：Day, dd Mon 20xx hh:ii:ss +0000 - CAPTCHA 状态：已通过！
```

*负责CAPTCHA 日志记录的配置指令是：*
- `captcha` -> `log`

##### 9.3.2 前端日志记录

此类日志记录涉及前端登录尝试，仅在用户尝试登录前端时才会发生（假设启用了前端访问）。

前端日志条目包含尝试登录的用户的 IP 地址，尝试发生的日期和时间以及尝试的结果（登录成功或失败）。 前端日志条目通常看起来像这样（作为示例）：

```
x.x.x.x - Day, dd Mon 20xx hh:ii:ss +0000 - "admin" - 已登录。
```

*负责前端日志记录的配置指令是：*
- `frontend` -> `frontend_log`

##### 9.3.3 日志轮转

您可能希望在一段时间后清除日志，或者可能被法律要求这样做（即，您合法保留日志的时间可能受法律限制）。 您可以通过在日志文件名中包含日期/时间标记（例如，`{yyyy}-{mm}-{dd}.log`），然后启用日志轮转来实现这一点（日志轮转允许您在超出指定限制时对日志文件执行某些操作）。

例如：如果法律要求我在30天后删除日志，我可以在我的日志文件的名称中指定`{dd}.log`（`{dd}`代表天），将`log_rotation_limit`的值设置为30，并将`log_rotation_action`的值设置为`Delete`。

相反，如果您需要长时间保留日志，你可以选择完全不使用日志轮转，或者你可以将`log_rotation_action`的值设置为`Archive`，以压缩日志文件，从而减少它们占用的磁盘空间总量。

*相关配置指令：*
- `logging` -> `log_rotation_action`
- `logging` -> `log_rotation_limit`

##### 9.3.4 日志截断

如果这是您想要做的事情，也可以在超过特定大小时截断个别日志文件。

*相关配置指令：*
- `logging` -> `truncate`

##### 9.3.5 IP 地址假名化

首先，如果您不熟悉这个术语，“假名化”是指对个人数据进行处理，使其不能在没有补充信息的情况下被识别为属于任何特定的“数据主体”，且此类补充信息分开保存，采取技术和组织措施以确保个人数据不能被识别给任何自然人。

以下资源可以帮助更详细地解释它：
- [[trust-hub.com] What is pseudonymisation?](https://www.trust-hub.com/news/what-is-pseudonymisation/)
- [[Wikipedia] Pseudonymization](https://en.wikipedia.org/wiki/Pseudonymization)

您可能被法律要求对所收集、处理或存储的任何 PII 进行假名化或匿名化。 虽然这个概念已经存在了相当长的一段时间，但GDPR/DSGVO提到，并特别鼓励“pseudonymisation”。

CIDRAM 可以在记录日志时对 IP 地址进行假名化，如果这是您想做的事情。 在这种情况下，IPv4 地址的最后八位字节，以及IPv6 地址的第二部分之后的所有内容，将由“x”表示（这实际上会将 IPv4 地址归并到其所属第 24 个子网的初始地址，并将 IPv6 地址归并到其所属第 32 个子网的初始地址）。

*注意：CIDRAM 的 IP 地址假名化过程不会影响 CIDRAM 的 IP 跟踪功能。 如果这对您来说是个问题，最好完全禁用 IP 跟踪。*

*相关配置指令：*
- `legal` -> `pseudonymise_ip_addresses`

##### 9.3.6 省略日志信息

如果希望完全避免记录特定类型的信息，也可以这样做。 在配置页面，请参阅 `fields` 配置指令来控制哪些字段出现在日志条目和“拒绝访问”页面上。

![fields](https://raw.githubusercontent.com/CIDRAM/Docs/master/assets/fields.png)

*注意：当完全从日志中省略IP 地址时，没有理由对IP 地址进行pseudonymise。*

*相关配置指令：*
- `general` -> `fields`

##### 9.3.7 统计

CIDRAM 可以选择性地追踪统计信息，例如自特定时间以来发生的阻止事件或CAPTCHA实例的总数。 默认情况下此功能为禁用状态，但可以可通过软件包配置启用此功能。 此功能仅跟踪发生的事件总数，不包括有关特定事件的任何信息（因此，不应被视为PII）。

*相关配置指令：*
- `general` -> `statistics`

##### 9.3.8 加密

CIDRAM 不[加密](https://zh.wikipedia.org/wiki/%E5%8A%A0%E5%AF%86)其缓存或任何日志信息。 将来可能会引入缓存和日志加密，但目前没有任何具体的计划。 如果您担心未经授权的第三方获取可能包含PII或敏感信息（如缓存或日志）的 CIDRAM部分的访问权限，我建议不要将CIDRAM安装在可公开访问的位置（例如，在标准`public_html`或等效目录之外【可用于大多数标准网络服务器】安装CIDRAM），并且我建议对安装目录（尤其是 vault 目录）强制执行适当严格的权限限制。 如果这还不足以解决您的疑虑，应配置 CIDRAM，使其从一开始就不收集或记录引起您关注的信息类型（例如，通过禁用日志记录）。

#### 9.4 COOKIE

CIDRAM 在其代码库的两处设置 [cookie](https://zh.wikipedia.org/wiki/Cookie)。 首先，根据 `lockto` 的配置方式，CIDRAM 可能会设置一个cookie来记住用户何时完成了CAPTCHA。 其次，当用户成功登录前端时，CIDRAM 会设置一个 cookie，以便在后续请求中记住用户（即，cookie用于向登录会话验证用户身份）。

在这两种情况下，cookie 警告会醒目地显示（适用时），警告用户如果他们参与相关操作将设置cookie。 Cookie 不会在代码库的其他任何位置设置。

*注意：在某些司法管辖区中，“不可见”的 CAPTCHA API 可能与某些司法管辖区的 cookie 法律不兼容，任何受此类法律约束的网站都应避免使用此 API。 选择改用其他提供的 API，或直接完全禁用 CAPTCHA，可能是更可取的做法。*

*相关配置指令：*
- `captcha` -> `lockto`
- `captcha` -> `api`

#### 9.5 营销和广告

CIDRAM 不收集或处理任何信息用于营销或广告目的，既不销售也不从任何收集或记录的信息中获利。 CIDRAM 不是商业企业，也不涉及任何商业利益，因此做这些事情没有任何意义。 自项目开始以来就一直如此，今天仍然如此。 此外，这样做将与整个项目的精神和预期目的相悖，并且只要我继续维护项目，永远不会发生。

#### 9.6 隐私政策

在某些情况下，您可能需要依法在您网站的所有页面和部分上清楚地显示您的隐私政策链接。 这对于确保用户充分了解您的隐私惯例、您所收集的个人可识别信息类型以及您打算如何使用这些信息，可能很重要。 为了能够在CIDRAM 的“拒绝访问”页面上包含这样的链接，提供了配置指令来指定隐私政策的 URL。

*注意：强烈建议您的隐私政策页面不放在CIDRAM 的保护之后。 如果CIDRAM保护您的隐私政策页面，并且被CIDRAM阻止的用户点击隐私政策的链接，他们将再次被阻止，并且无法看到您的隐私政策。 理想情况下，您应链接到您的隐私政策的静态副本，例如HTML页面或纯文本文件，该文件不受CIDRAM保护。*

*相关配置指令：*
- `legal` -> `privacy_policy`

#### 9.7 GDPR/DSGVO

“通用数据保护条例”（GDPR）是欧盟的一项法规，自 2018 年 5 月 25 日起生效。 该法规的主要目标是向欧盟公民和居民提供有关其个人数据的控制权，并统一欧盟内有关隐私和个人数据的法规。

该法规包含有关处理任何欧盟“数据主体”（任何已识别或可识别的自然人）的“[个人可识别信息](https://zh.wikipedia.org/wiki/%E5%80%8B%E4%BA%BA%E5%8F%AF%E8%AD%98%E5%88%A5%E8%B3%87%E8%A8%8A)”（PII）的具体规定。 要符合该条例，“企业”（按照法规的定义），和任何相关的系统和流程必须默认实现“隐私始于设计”，必须使用尽可能高的隐私设置，必须对任何存储或处理的信息实施必要的保护措施（包括但不限于对数据进行假名化或完全匿名化），必须清晰且不含歧义地声明其收集的数据类型、处理方式、处理原因、保留时长，以及是否与任何第三方共享这些数据、与第三方共享的数据类型、共享方式、共享原因等。

只有在具备该条例所规定的合法依据时，才可以处理数据。 一般而言，这意味着为了在合法基础上处理数据主体的数据，必须履行法律义务，或仅在获得数据主体明确、知情且不含歧义的同意之后进行处理。

由于该条例的各个方面可能会随时间演变，并为了避免过时信息的传播，从权威来源了解该条例可能更好，而不是简单地在软件包文档中包含相关信息（这些信息最终可能会过时）。

以下是一些推荐用于了解更多信息的资源：
- [关于欧盟GDPR隐私合规，中国数字营销人不得不知的9大问题](http://www.adexchanger.cn/top_news/28813.html)
- [史上最严的隐私条例出台，2018年开始执行](https://zhuanlan.zhihu.com/p/20865602)
- [《欧盟数据保护条例》对中国企业的影响 —- 以阿里巴巴集团为例](https://spiegeler.com/%E3%80%8A%E6%AC%A7%E7%9B%9F%E6%95%B0%E6%8D%AE%E4%BF%9D%E6%8A%A4%E6%9D%A1%E4%BE%8B%E3%80%8B%E5%AF%B9%E4%B8%AD%E5%9B%BD%E4%BC%81%E4%B8%9A%E7%9A%84%E5%BD%B1%E5%93%8D-%E4%BB%A5%E9%98%BF%E9%87%8C/)
- [歐盟個人資料保護法 GDPR 即將上路！與電商賣家息息相關的 Google Analytics 資料保留政策，你瞭解了嗎？](https://shopline.hk/blog/google-analytics-gdpr/)
- [歐盟一般資料保護規範](https://zh.wikipedia.org/wiki/%E6%AD%90%E7%9B%9F%E4%B8%80%E8%88%AC%E8%B3%87%E6%96%99%E4%BF%9D%E8%AD%B7%E8%A6%8F%E7%AF%84)
- [REGULATION (EU) 2016/679 OF THE EUROPEAN PARLIAMENT AND OF THE COUNCIL](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=celex:32016R0679)

---


### 10. <a name="SECTION10"></a>从先前的主要版本升级

#### 10.0 升级到 CIDRAM v3

v3 与之前的主要版本之间存在显著差异。 特别是，入口点、模块以及更新程序的工作方式有所不同。 因此，从先前的主要版本升级到v3的最佳方法是执行全新安装。

如果您想保留配置和辅助规则，请在开始升级过程之前转到前端备份页面。 从那里，可以导出配置和辅助规则。 执行导出将下载一个文件。 升级到新的主要版本后，该文件可用于将之前导出的数据导入到安装中。

由于模块结构的差异，旧版本的模块需要重写才能在 v3 中正常工作。 无法直接迁移。 对于事件来说也是如此。

特征码文件的结构没有改变，因此旧版本的特征码文件可以直接迁移到 v3，预计不会出现任何问题。

从v3开始，模块、特征码文件、和事件都有专用目录（因此它们应分别放入各自的专用目录，而不是 vault 根目录）。

一些特征码文件、模块、和阻止列表已被弃用并且不可用于v3。 在大多数情况下，由于自 v3 起添加了新功能和核心功能，通常并不需要它们。

辅助规则结构和配置有一些细微的变化，但如果您在前端备份页面使用导入/导出功能，则无需手动执行任何操作。 导入时，CIDRAM知道需要什么，并会自动为您处理。

有关 v3 引入的更改列表（例如，添加的功能、删除的功能等），请参阅[v3更改日志](https://github.com/CIDRAM/CIDRAM/blob/v3/Changelog.md#v300)。

#### 10.1 从 CIDRAM v3 之前的版本升级到 CIDRAM v4

参见上文：建议进行全新安装。

#### 10.2 从 CIDRAM v3 升级到 CIDRAM v4

1. 首先，转到前端更新页面。 如果有任何可用的更新，请安装所有更新。 这确保升级所需的最新代码可供使用，并有助于减少更新程序在升级主要版本时所需执行的工作量。

2. 转到前端配置页面，查找 __`frontend➡remotes`__。 在列表中，将 `/v3/` 更改为 `/v4/`。 单击更新。 此更改告诉更新程序在查找更新时以预期的主要版本为目标。

3. 转到前端备份页面。 选择导出，勾选配置、统计和辅助规则的复选框，然后按“OK”下载备份。 发生了一些变化。 例如，辅助规则中的“不记录”操作已被移除（可以使用“禁止日志记录”选项来实现相同的效果）。 升级后，您需要将此备份重新导入 CIDRAM。

4. 返回更新页面。 现在应该会出现新主要版本的更新。 为了避免超时，尝试先更新 CIDRAM 核心或 CIDRAM 前端（因为两者相互依赖，更新一个应该自动更新两者）。 由于结构和样式的变化，页面更新后最初可能看起来布局错乱；但这并非真的损坏。 转到其他任意前端页面并按 Ctrl+F5 尝试强制刷新（即让浏览器获取 CSS 样式和其他外围资源的最新副本）。 然后页面应该看起来正常，但如果不正常，请尝试清除浏览器的缓存。

5. 现在您可以更新其他所有内容。 返回更新页面。 如果您看到页面顶部的按钮，请点击“全部更新”。

6. 为确保没有残留的不良更新（无论过去还是当前），也没有任何损坏的文件，请单击“修复全部”。 这很少会成为一个实际问题，但最好还是谨慎行事。

7. 返回前端备份页面。 选择导入，勾选配置、统计和辅助规则的复选框，单击按钮选择文件，找到并选择您之前下载的备份，然后按“OK”导入该备份。 CIDRAM将自动执行任何必要的调整以适应变化。

8. 您已完成升级。 新的主要版本不会对特征码文件、模块、或事件引入任何更改，因此您无需担心这些。 接下来，您可能需要简要浏览一下配置页面，因为新主要版本引入了更改（例如，新引入的功能）。

有关 v4 引入的更改列表（例如，新增功能、移除功能等），请参阅 [v4 更改日志](https://github.com/CIDRAM/CIDRAM/blob/v4/Changelog.md#v400)。

---


最后更新：2026 年 12 月 9 日。

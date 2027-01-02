## Dokumentation für CIDRAM v4 (Deutsch).

### Inhalt
- 1. [VORWORT](#user-content-SECTION1)
- 2. [INSTALLATION](#user-content-SECTION2)
- 3. [BENUTZUNG](#user-content-SECTION3)
- 4. [FRONTEND-MANAGEMENT](#user-content-SECTION4)
- 5. [EINSTELLUNGEN](#user-content-SECTION5)
- 6. [SIGNATURENFORMAT](#user-content-SECTION6)
- 7. [BEKANNTE KOMPATIBILITÄTSPROBLEME](#user-content-SECTION7)
- 8. [HÄUFIG GESTELLTE FRAGEN (FAQ)](#user-content-SECTION8)
- 9. [RECHTSINFORMATION](#user-content-SECTION9)
- 10. [UPGRADE VON FRÜHEREN HAUPTVERSIONEN](#user-content-SECTION10)

*Regarding translations: My native language is English. Because this is a free and open-source hobby project which generates zero income, and translatable content is likely to change as the features and functionality supported by the project change, it doesn't make sense for me to spend money on translations. Because I'm the sole author/developer/maintainer for the project and I'm not a polyglot, any translations I produce are very likely to contain errors. Unfortunately, that isn't likely to change. If you find any such errors, your help in correcting them would be very much appreciated. Pull requests are invited and encouraged. Otherwise, if you find these errors too difficult to work with, please refer to the original English source. If a translation is incomprehensible beyond repair, let me know which, and I can delete it. If you're not sure how to create a pull request, please ask; I can help.*

---


### 1. <a name="SECTION1"></a>VORWORT

CIDRAM (Classless Inter-Domain Routing Access Manager) ist ein PHP-Skript zum Schutz von Websites. Es blockiert IP-Adressen, die als Quellen unerwünschten Datenverkehrs gelten, darunter (aber nicht beschränkt auf) Datenverkehr von nicht-menschlichen Zugangsendpunkten, Cloud-Diensten, Spambots, Website-Scrapern usw. Dazu berechnet es die möglichen CIDRs der IP-Adressen eingehender Anfragen und versucht, diese mit seinen Signaturdateien abzugleichen (diese Signaturdateien enthalten Listen von CIDRs von IP-Adressen, die als Quellen unerwünschten Datenverkehrs gelten). Werden Übereinstimmungen gefunden, wird die Anfrage blockiert.

[CIDRAM](https://cidram.github.io/) COPYRIGHT 2016 und darüber hinaus GNU/GPLv2 by [Caleb M (Maikuolan)](https://github.com/Maikuolan).

Dieses Skript ist freie Software; Sie können es unter den Bedingungen der GNU General Public License, wie von der Free Software Foundation veröffentlicht, weitergeben und/oder modifizieren; entweder unter Version 2 der Lizenz oder (nach Ihrer Wahl) jeder späteren Version. Dieses Skript wird in der Hoffnung verbreitet, dass es nützlich sein wird, allerdings OHNE JEGLICHE GARANTIE; ohne die implizite Garantie der MARKTGÄNGIGKEIT oder der EIGNUNG FÜR EINEN BESTIMMTEN ZWECK. Weitere Details finden Sie in der GNU General Public License, in der Datei `LICENSE.txt`, ebenfalls verfügbar unter:
- <https://www.gnu.org/licenses/>.
- <https://opensource.org/licenses/>.

CIDRAM kann hier kostenlos heruntergeladen werden:
- [GitHub](https://github.com/CIDRAM/CIDRAM).
- [Bitbucket](https://bitbucket.org/Maikuolan/cidram).
- [Codeberg](https://codeberg.org/Maikuolan/CIDRAM).

Dieses Dokument und verschiedene Übersetzungen davon finden Sie hier:
- [GitHub](https://github.com/CIDRAM/Docs).
- [Bitbucket](https://bitbucket.org/Maikuolan/cidram-docs).
- [Codeberg](https://codeberg.org/Maikuolan/CIDRAM-Docs).

---


### 2. <a name="SECTION2"></a>INSTALLATION

#### 2.0 MANUELL INSTALLIEREN

Zunächst benötigen Sie eine neue Kopie von CIDRAM, um damit arbeiten zu können. Sie können ein Archiv der neuesten Version von CIDRAM aus dem [CIDRAM/CIDRAM](https://github.com/CIDRAM/CIDRAM)-Repository herunterladen. Insbesondere benötigen Sie eine neue Kopie des „vault“-Verzeichnisses (alles aus dem Archiv außer dem „vault“-Verzeichnis und seinem Inhalt kann sicher gelöscht oder ignoriert werden).

Vor v3 war es notwendig, CIDRAM irgendwo in Ihrem öffentlichen Root-Verzeichnis zu installieren, um auf das CIDRAM-Frontend zugreifen zu können. Ab v3 ist das jedoch nicht mehr nötig, und um die Sicherheit zu maximieren und unbefugten Zugriff auf CIDRAM und seine Dateien zu verhindern, wird stattdessen empfohlen, CIDRAM *außerhalb* Ihres öffentlichen Root-Verzeichnisses zu installieren. Sie können CIDRAM installieren, wo Sie möchten, solange der Ort für PHP zugänglich und einigermaßen sicher ist. Es ist auch nicht mehr erforderlich, den Namen des „vault“-Verzeichnisses beizubehalten, sodass Sie „vault“ beliebig umbenennen können (aber der Einfachheit halber wird es in der Dokumentation weiterhin als „vault“-Verzeichnis bezeichnet).

Wenn Sie bereit sind, laden Sie das „vault“-Verzeichnis an den von Ihnen gewählten Ort hoch und stellen Sie sicher, dass es über die erforderlichen Berechtigungen verfügt, damit PHP in das Verzeichnis schreiben kann (je nach System müssen Sie manchmal nichts tun, oder Sie müssen CHMOD 755 auf das Verzeichnis setzen, oder, wenn es Probleme mit 755 gibt, können Sie 777 versuchen, aber 777 wird nicht empfohlen, da es weniger sicher ist).

Als Nächstes müssen Sie einen „Einstiegspunkt“ erstellen, damit CIDRAM Ihre Codebasis oder Ihr CMS schützen kann. Ein solcher Einstiegspunkt besteht aus drei Dingen:

1. Einbindung der Datei „loader.php“ an geeigneter Stelle in Ihrer Codebase oder Ihrem CMS.
2. Instanziierung des CIDRAM-Cores.
3. Aufruf der „protect“-Methode.

Ein einfaches Beispiel:

```PHP
<?php
require_once '/path/to/the/vault/directory/loader.php';
(new \CIDRAM\CIDRAM\Core())->protect();
```

Wenn Sie einen Apache-Webserver verwenden und Zugriff auf `php.ini` haben, können Sie die Direktive `auto_prepend_file` verwenden, um CIDRAM bei jeder PHP-Anfrage voranzustellen. In einem solchen Fall wäre der geeignetste Ort, um Ihren Einstiegspunkt zu erstellen, eine eigene Datei, und Sie würden diese Datei dann in der Direktive `auto_prepend_file` angeben.

Beispiel:

`auto_prepend_file = "/path/to/your/entrypoint.php"`

Oder dies in der `.htaccess`-Datei:

`php_value auto_prepend_file "/path/to/your/entrypoint.php"`

In anderen Fällen wäre der geeignetste Ort zum Erstellen Ihres Einstiegspunkts der frühestmögliche Punkt in Ihrer Codebasis oder Ihrem CMS, damit er immer geladen wird, wenn jemand auf eine Seite Ihrer Website zugreift. Wenn Ihre Codebasis einen „Bootstrap“ verwendet, wäre ein gutes Beispiel ganz am Anfang Ihrer „Bootstrap“-Datei. Wenn Ihre Codebasis eine zentrale Datei hat, die für die Verbindung zu Ihrer Datenbank verantwortlich ist, wäre ein weiteres gutes Beispiel ganz am Anfang dieser zentralen Datei.

#### 2.1 INSTALLATION MIT COMPOSER

Da [CIDRAM bei Packagist registriert ist](https://packagist.org/packages/cidram/cidram), können Sie CIDRAM auch mittels Composer installieren.

`composer require cidram/cidram`

#### 2.2 FÜR WORDPRESS INSTALLIEREN

Da [CIDRAM als Plugin in der WordPress-Plugin-Datenbank registriert ist](https://wordpress.org/plugins/cidram/), können Sie CIDRAM direkt über das Plugins-Dashboard installieren. CIDRAM kann auf demselben Weg wie jedes andere Plugin installiert werden, es sind keine weiteren Schritte erforderlich.

*Warnung: Die Aktualisierung von CIDRAM über das Plugins-Dashboard führt zu einer sauberen Installation! Wenn Sie Ihre Installation angepasst haben (modifizierte Konfiguration, installierte Module usw.), gehen diese Anpassungen bei einer Aktualisierung über das Plugins-Dashboard verloren! Protokolldateien werden dabei ebenfalls gelöscht! Um Protokolldateien und Anpassungen zu erhalten, aktualisieren Sie CIDRAM über die Aktualisierungsseite des CIDRAM-Frontends.*

#### 2.3 KONFIGURATION UND ANPASSUNG

Es wird dringend empfohlen, die Konfiguration Ihrer neuen Installation zu überprüfen. Möglicherweise möchten Sie auch zusätzliche Module oder Signaturdateien installieren, Hilfsregeln erstellen oder andere Anpassungen vornehmen, damit Ihre Installation Ihren Anforderungen optimal entspricht. Ich empfehle, dafür das Frontend zu verwenden.

Erwägen Sie als Vorsichtsmaßnahme, vor größeren Änderungen Ihre eigene IP-Adresse auf die weiße Liste zu setzen und eine Sicherung Ihrer Konfiguration zu exportieren. Falls Sie sich jemals selbst blockieren oder aussperren, lesen Sie [Ich habe mich selbst blockiert oder bin aus meiner eigenen CIDRAM-Installation ausgesperrt! Wie kann ich das beheben?](#user-content-RECOVERY)

---


### 3. <a name="SECTION3"></a>BENUTZUNG

CIDRAM sollte unerwünschten Datenverkehr auf Ihrer Website automatisch blockieren, ohne dass abgesehen von der Erstinstallation manuelle Unterstützung erforderlich ist.

Sie können Ihre Konfiguration anpassen und festlegen, welche CIDRs blockiert werden, indem Sie Ihre Konfigurationsdatei und/oder Signaturdateien ändern.

CIDRAM kann manuell oder über das Frontend aktualisiert werden. CIDRAM kann auch über Composer oder WordPress aktualisiert werden, wenn es ursprünglich mit diesen Mitteln installiert wurde.

---


### 4. <a name="SECTION4"></a>FRONTEND-MANAGEMENT

#### 4.0 WAS DAS FRONTEND IST

Das Frontend bietet eine bequeme Möglichkeit, Ihre CIDRAM-Installation zu pflegen, zu verwalten und zu aktualisieren. Sie können Protokolldateien über die Protokollseite anzeigen, teilen und herunterladen, die Konfiguration über die Konfigurationsseite ändern, Komponenten über die Aktualisierungsseite installieren und deinstallieren und Dateien in Ihrem Vault über den Dateimanager hochladen, herunterladen und ändern.

#### 4.1 WIE SIE AUF DAS FRONTEND ZUGREIFEN

Wie beim Schutz Ihrer Website müssen Sie auch für den Zugriff auf das Frontend einen Einstiegspunkt erstellen. Ein solcher Einstiegspunkt besteht aus drei Dingen:

1. Einbindung der Datei „loader.php“ an geeigneter Stelle in Ihrer Codebase oder Ihrem CMS.
2. Instanziierung des CIDRAM-Frontends.
3. Aufruf der „view“-Methode.

Ein einfaches Beispiel:

```PHP
<?php
require_once '/path/to/the/vault/directory/loader.php';
(new \CIDRAM\CIDRAM\FrontEnd())->view();
```

Die Klasse „FrontEnd“ erweitert die Klasse „Core“. Das bedeutet, dass Sie, wenn Sie möchten, die Methode „protect“ vor der Methode „view“ aufrufen können, um potenziell unerwünschten Datenverkehr am Zugriff auf das Frontend zu hindern. Dies ist völlig optional.

Ein einfaches Beispiel:

```PHP
<?php
require_once '/path/to/the/vault/directory/loader.php';
$CIDRAM = new \CIDRAM\CIDRAM\FrontEnd();
$CIDRAM->protect();
$CIDRAM->view();
```

Der geeignetste Ort für den Einstiegspunkt des Frontends ist eine eigene Datei. Im Gegensatz zu dem zuvor erstellten Einstiegspunkt soll der Einstiegspunkt des Frontends nur direkt über die Datei aufgerufen werden, in der er sich befindet. Daher sollten Sie weder `auto_prepend_file` noch `.htaccess` verwenden.

Nachdem Sie den Einstiegspunkt des Frontends erstellt haben, rufen Sie ihn in Ihrem Browser auf. Es sollte eine Anmeldeseite angezeigt werden. Geben Sie auf der Anmeldeseite den Standardbenutzernamen und das Standardkennwort (admin/password) ein und klicken Sie auf die Anmeldeschaltfläche.

Hinweis: **Um unbefugten Zugriff auf das Frontend zu verhindern, sollten Sie Ihren Benutzernamen und Ihr Passwort sofort nach der ersten Anmeldung ändern. Das ist notwendig, da über das Frontend beliebiger PHP-Code auf Ihre Website hochgeladen werden kann.**

Für eine optimale Sicherheit wird außerdem empfohlen, die „Zwei-Faktor-Authentifizierung“ für alle Frontend-Konten zu aktivieren (Anweisungen unten).

#### 4.2 WIE MAN DAS FRONTEND BENUTZT

Auf jeder Seite des Frontends gibt es Anweisungen, die die richtige Verwendung und den vorgesehenen Zweck erläutern. Wenn Sie weitere Erklärungen oder spezielle Hilfe benötigen, wenden Sie sich bitte an den Support. Alternativ sind einige Demonstrationsvideos auf YouTube verfügbar.

#### 4.3 ZWEI-FAKTOR-AUTHENTIFIZIERUNG

Es ist möglich, das Frontend sicherer zu machen, indem Sie die Zwei-Faktor-Authentifizierung („2FA“) aktivieren. Wenn Sie sich bei einem Konto mit aktivierter 2FA anmelden, wird eine E-Mail an die zugehörige E-Mail-Adresse gesendet. Diese E-Mail enthält einen „2FA-Code“, den der Benutzer zusätzlich zum Benutzernamen und Passwort eingeben muss, um sich mit diesem Konto anzumelden. Das bedeutet, dass das Erlangen eines Kontopassworts für einen Angreifer nicht ausreicht, um sich bei diesem Konto anzumelden, da er auch Zugriff auf die mit diesem Konto verknüpfte E-Mail-Adresse benötigt, um den mit der Sitzung verbundenen 2FA-Code zu empfangen. Dadurch wird das Frontend sicherer.

Um die Zwei-Faktor-Authentifizierung zu aktivieren, installieren Sie zunächst über die Aktualisierungsseite des Frontends die PHPMailer-Komponente. CIDRAM verwendet PHPMailer zum Senden von E-Mails.

Nachdem Sie PHPMailer installiert haben, müssen Sie die Konfigurationsdirektiven für PHPMailer über die CIDRAM-Konfigurationsseite oder die Konfigurationsdatei ausfüllen. Weitere Informationen zu diesen Konfigurationsdirektiven finden Sie im [Konfigurationsabschnitt](#user-content-SECTION5) dieses Dokuments. Nachdem Sie die PHPMailer-Konfigurationsdirektiven ausgefüllt haben, setzen Sie `enable_two_factor` auf `true`. Die Zwei-Faktor-Authentifizierung sollte jetzt aktiviert sein.

Als Nächstes müssen Sie eine E-Mail-Adresse mit einem Konto verknüpfen, damit CIDRAM bei der Anmeldung mit diesem Konto weiß, wohin die 2FA-Codes gesendet werden müssen. Verwenden Sie dazu die E-Mail-Adresse als Benutzernamen für das Konto (wie `foo@bar.tld`) oder formatieren Sie den Benutzernamen wie in E-Mails üblich (wie `Foo Bar <foo@bar.tld>`).

Hinweis: Besonders wichtig ist hier der Schutz Ihres Vaults vor unbefugtem Zugriff (z.B. durch die Stärkung der Sicherheit Ihres Servers und die Einschränkung der öffentlichen Zugriffsrechte), da unbefugter Zugriff auf Ihre Konfigurationsdatei (die in Ihrem Vault gespeichert ist) Ihre Einstellungen für ausgehendes SMTP (einschließlich SMTP-Benutzername und -Passwort) gefährden könnte. Sie sollten sicherstellen, dass Ihr Vault ordnungsgemäß gesichert ist, bevor Sie die Zwei-Faktor-Authentifizierung aktivieren. Wenn dies nicht möglich ist, sollten Sie zumindest ein neues E-Mail-Konto erstellen, das speziell für diesen Zweck vorgesehen ist, um die mit offengelegten SMTP-Einstellungen verbundenen Risiken zu verringern.

---


### 5. <a name="SECTION5"></a>EINSTELLUNGEN

Nachfolgend finden Sie eine Liste der Variablen in der Konfigurationsdatei (`config.yml`) mit einer kurzen Beschreibung ihrer Funktionen.

```
Konfiguration (v4)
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

#### „general“ (Kategorie)
Allgemeine Konfiguration (jede Kernkonfiguration, die nicht zu anderen Kategorien gehört).

##### „stages“ `[string]`
- Einstellungen für die Phasen der Ausführungskette (ob aktiviert, ob Fehler protokolliert, usw.).

```
stages───[Diese Phase aktivieren?]─[Alle in dieser Phase erzeugten Fehler protokollieren?]─[Zählen in dieser Phase erzeugte Verstöße zum IP-Tracking?]
├─BanCheck ("Prüfen, ob verbannt")
├─Tests ("Signaturdatei-Tests ausführen")
├─Modules ("Module ausführen")
├─SearchEngineVerification ("Suchmaschinenverifizierung ausführen")
├─SocialMediaVerification ("Social-Media-Verifizierung ausführen")
├─OtherVerification ("Andere Verifizierung ausführen")
├─Aux ("Hilfsregeln ausführen")
├─Tracking ("IP-Tracking ausführen")
├─RL ("Ratenbegrenzung ausführen")
├─CAPTCHA ("CAPTCHAs bereitstellen (blockierte Anfragen)")
├─Reporting ("Berichterstattung ausführen")
├─Statistics ("Statistiken aktualisieren")
├─Webhooks ("Webhooks ausführen")
├─TriggerNotifications ("Warteschlange für ausgelöste E-Mail-Benachrichtigungen verarbeiten")
├─PrepareFields ("Felder für Ausgabe und Protokolle vorbereiten")
├─Output ("Ausgabe generieren (blockierte Anfragen)")
├─WriteLogs ("In Protokolle schreiben (blockierte Anfragen)")
├─Terminate ("Die Anfrage beenden (blockierte Anfragen)")
├─AuxRedirect ("Gemäß Hilfsregeln umleiten")
└─NonBlockedCAPTCHA ("CAPTCHAs bereitstellen (nicht blockierte Anfragen)")
```

##### „fields“ `[string]`
- Einstellungen für die Felder während Blockereignissen (wenn eine Anfrage blockiert wird).

```
fields───[Soll dieses Feld in Protokolleinträgen erscheinen?]─[Soll dieses Feld auf der „Zugriff verweigert“-Seite erscheinen?]─[Soll dieses Feld weggelassen werden, wenn es leer ist?]
├─ID ("ID")
├─ScriptIdent ("Skriptversion")
├─DateTime ("Datum/Uhrzeit")
├─IPAddr ("IP-Adresse")
├─IPAddrResolved ("IP-Adresse (aufgelöst)")
├─Query ("Abfrage/Query")
├─Referrer ("Referrer")
├─UA ("Benutzeragent")
├─UALC ("Benutzeragent (kleingeschrieben)")
├─SignatureCount ("Anzahl der Signaturen")
├─Signatures ("Signaturreferenz")
├─WhyReason ("Warum blockiert")
├─ReasonMessage ("Warum blockiert (detailliert)")
├─rURI ("Rekonstruierte URI")
├─Infractions ("Verstöße")
├─ASNLookup ("** ASN-Abfrage")
├─CCLookup ("** Ländercode-Abfrage")
├─Verified ("Verifizierte Identität")
├─Expired ("Abgelaufen")
├─Ignored ("Ignoriert")
├─Request_Method ("Anfragemethode")
├─Protocol ("Protokoll")
├─SEC_CH_UA_PLATFORM ("!! SEC_CH_UA_PLATFORM")
├─SEC_CH_UA_MOBILE ("!! SEC_CH_UA_MOBILE")
├─SEC_CH_UA ("!! SEC_CH_UA")
├─Hostname ("Hostname")
├─CAPTCHA ("CAPTCHA-Status")
├─Inspection ("* Überprüfung der Bedingungen")
└─ClientL10NAccepted ("Sprachauflösung")
```

* Nur zum Debuggen von Hilfsregeln vorgesehen. Wird blockierten Benutzern nicht angezeigt.

** Erfordert ASN-Abfragefunktionalität (z. B. über das BGPView-Modul, das IP-API-Modul, das IP2Location.io-Modul, oder das VPNDetection-Modul).

!! Dies ist ein Client-Hinweis mit niedriger Entropie. Client-Hinweise sind eine neue, experimentelle Webtechnologie, die noch nicht von allen Browsern und wichtigen Clients allgemein unterstützt wird. *Siehe: <a href="https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Sec-CH-UA#browser_compatibility" dir="ltr" hreflang="en-US" rel="noopener noreferrer external" target="_blank">Sec-CH-UA - HTTP | MDN</a>.* Client-Hinweise können für das Fingerprinting nützlich sein, aber da sie nicht allgemein unterstützt werden, sollte man weder davon ausgehen, dass sie in Anfragen vorhanden sind, noch sich darauf verlassen (d. h. eine Blockierung aufgrund ihrer Abwesenheit ist keine gute Idee).

##### „timezone“ `[string]`
- Gibt an, welche Zeitzone verwendet werden soll (z. B. Africa/Cairo, America/New_York, Asia/Tokyo, Australia/Perth, Europe/Berlin, Pacific/Guam). Damit PHP dies automatisch für Sie erledigt, geben Sie „SYSTEM“ an.

```
timezone
├─SYSTEM ("Standardzeitzone des Systems verwenden.")
├─UTC ("UTC")
└─…Andere
```

##### „time_offset“ `[int]`
- Zeitzonenversatz in Minuten.

##### „time_format“ `[string]`
- Das von CIDRAM verwendete Datumsformat. Zusätzliche Optionen können auf Anfrage hinzugefügt werden.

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
└─…Andere
```

__*Platzhalter – Erläuterung – Beispiel auf Grundlage von 2024-04-30T18:27:49+08:00.*__<br />
`{yyyy}` – Das Jahr – Z. B. 2024.<br />
`{yy}` – Das abgekürzte Jahr – Z. B. 24.<br />
`{Mon}` – Der abgekürzte Name des Monats (auf Englisch) – Z. B. Apr.<br />
`{mm}` – Der Monat mit führenden Nullen – Z. B. 04.<br />
`{m}` – Der Monat – Z. B. 4.<br />
`{Day}` – Der abgekürzte Name des Tages (auf Englisch) – Z. B. Tue.<br />
`{dd}` – Der Tag mit führenden Nullen – Z. B. 30.<br />
`{d}` – Der Tag – Z. B. 30.<br />
`{hh}` – Die Stunde mit führenden Nullen (im 24-Stunden-Format) – Z. B. 18.<br />
`{h}` – Die Stunde (im 24-Stunden-Format) – Z. B. 18.<br />
`{ii}` – Die Minute mit führenden Nullen – Z. B. 27.<br />
`{i}` – Die Minute – Z. B. 27.<br />
`{ss}` – Die Sekunde mit führenden Nullen – Z. B. 49.<br />
`{s}` – Die Sekunde – Z. B. 49.<br />
`{tz}` – Die Zeitzone (ohne Doppelpunkt) – Z. B. +0800.<br />
`{t:z}` – Die Zeitzone (mit Doppelpunkt) – Z. B. +08:00.

##### „ipaddr“ `[string]`
- Ort der IP-Adresse der verbindenden Anfragen (nützlich für Dienste wie Cloudflare). Standardeinstellung = REMOTE_ADDR. ACHTUNG: Ändern Sie diesen Wert nur, wenn Sie die Folgen verstehen.

```
ipaddr
├─HTTP_INCAP_CLIENT_IP ("HTTP_INCAP_CLIENT_IP (Incapsula)")
├─HTTP_CF_CONNECTING_IP ("HTTP_CF_CONNECTING_IP (Cloudflare)")
├─CF-Connecting-IP ("CF-Connecting-IP (Cloudflare)")
├─HTTP_X_FORWARDED_FOR ("HTTP_X_FORWARDED_FOR (Cloudbric)")
├─X-Forwarded-For ("X-Forwarded-For (Squid)")
├─Forwarded ("Forwarded")
├─REMOTE_ADDR ("REMOTE_ADDR (Standardeinstellung)")
└─…Andere
```

Siehe auch:
- [NGINX Reverse Proxy](https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/)
- [Squid forwarded_for configuration directive](https://www.squid-cache.org/Doc/config/forwarded_for/)
- [Forwarded - HTTP \| MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Forwarded)

##### „http_response_header_code“ `[int]`
- Welche HTTP-Statusmeldung sollte CIDRAM senden, wenn Anfragen blockiert werden?

```
http_response_header_code───[Standardeinstellung]─[Gesetzlich]─[Verbannt]
├─200 ("200 OK"): Am wenigsten robust, aber am benutzerfreundlichsten. Automatisierte Anfragen
│ werden dies höchstwahrscheinlich als erfolgreich interpretieren. Empfohlen
│ für nicht blockierte Anfragen.
├─403 ("403 Forbidden (Verboten)"): Robuster, aber weniger benutzerfreundlich. Empfohlen für die meisten
│ allgemeinen Umstände.
├─410 ("410 Gone (Gegangen)"): Beim Beheben von Falsch-Positiven können Probleme auftreten, weil einige
│ Browser diese Statusmeldung zwischenspeichern und keine weiteren Anfragen
│ senden, selbst nachdem der Zugriff wieder freigegeben wurde. Kann in manchen
│ Kontexten für bestimmte Arten von Datenverkehr am besten geeignet sein.
├─418 ("418 I'm a teapot (Ich bin eine Teekanne)"): Bezieht sich auf einen Aprilscherz (<a
│ href="https://tools.ietf.org/html/rfc2324" dir="ltr" hreflang="en-US"
│ rel="noopener noreferrer external" target="_blank">RFC 2324</a>). Es ist
│ sehr unwahrscheinlich, dass es von einem Client, Bot, Browser oder
│ Ähnlichem verstanden wird. Zur Unterhaltung und Bequemlichkeit
│ bereitgestellt, aber nicht allgemein empfohlen.
├─451 ("451 Unavailable For Legal Reasons (Aus rechtlichen Gründen nicht verfügbar)"): Empfohlen beim Blockieren vor allem aus rechtlichen Gründen. Nicht in
│ anderen Kontexten empfohlen.
└─503 ("503 Service Unavailable (Dienst nicht verfügbar)"): Am robustesten, aber am wenigsten benutzerfreundlich. Empfohlen, wenn Sie
  angegriffen werden oder wenn Sie es mit extrem hartnäckigem unerwünschtem
  Datenverkehr zu tun haben.
```

__1.__ Wenn der „Silent-Modus“ aktiv ist, wird die durch `general➡silent_mode_response_header_code` definierte HTTP-Statusmeldung verwendet (diese hat die höchste Priorität).

__2.__ Wenn die anfragende Entität aufgrund der Überschreitung des Verstoßlimits verbannt wurde, wird die HTTP-Statusmeldung für „verbannt“ verwendet.

__3.__ Bei einer Blockierung aufgrund einer Ratenbegrenzung wird 429 verwendet, bei einer Blockierung aufgrund von Ressourcenkonflikten wird die durch `signatures➡conflict_response` definierte HTTP-Statusmeldung verwendet (Ratenbegrenzung und Ressourcenkonflikte haben in diesem Zusammenhang die gleiche Priorität).

__4.__ Bei einer Blockierung aufgrund einer Hilfsregel, die eine „Überschreibung für den HTTP-Statuscode“ festlegt, wird diese Überschreibung für den HTTP-Statuscode verwendet.

__5.__ Bei einer Blockierung aus rechtlichen Gründen (d. h. bei einer Blockierung aufgrund einer benutzerdefinierten Signatur, die das Kurzwort „Gesetzlich“ verwendet), wird die HTTP-Statusmeldung für „Gesetzlich“ verwendet.

__6.__ Für alle anderen blockierten Anfragen wird die HTTP-Statusmeldung für „Standardeinstellung“ verwendet (dies hat die niedrigste Priorität).

##### „silent_mode“ `[string]`
- Soll CIDRAM, anstatt die „Zugriff verweigert“-Meldung auszugeben, die Zugriffe stillschweigend umleiten? Wenn ja, geben Sie den Ort an, an den die Zugriffe umgeleitet werden sollen. Wenn nein, lassen Sie diese Variable leer.

##### „silent_mode_response_header_code“ `[int]`
- Welche HTTP-Statusmeldung sollte CIDRAM senden, wenn blockierte Zugriffsversuche stillschweigend umgeleitet werden?

```
silent_mode_response_header_code
├─301 ("301 Moved Permanently (Dauerhaft umgezogen)"): Weist den Client an, dass die Weiterleitung DAUERHAFT ist und dass sich die
│ Anfragemethode der Weiterleitung von der der ursprünglichen Anfrage
│ unterscheiden KANN.
├─302 ("302 Found (Gefunden)"): Weist den Client an, dass die Weiterleitung TEMPORÄR ist und dass sich die
│ Anfragemethode der Weiterleitung von der der ursprünglichen Anfrage
│ unterscheiden KANN.
├─307 ("307 Temporary Redirect (Temporäre Weiterleitung)"): Weist den Client an, dass die Weiterleitung TEMPORÄR ist und dass sich die
│ Anfragemethode der Weiterleitung von der der ursprünglichen Anfrage NICHT
│ unterscheiden DARF.
└─308 ("308 Permanent Redirect (Permanente Weiterleitung)"): Weist den Client an, dass die Weiterleitung DAUERHAFT ist und dass sich die
  Anfragemethode der Weiterleitung von der der ursprünglichen Anfrage NICHT
  unterscheiden DARF.
```

Unabhängig davon, was wir dem Client mitteilen: Es ist wichtig zu bedenken, dass wir letztendlich keine Kontrolle darüber haben, was der Client tut, und dass es keine Garantie dafür gibt, dass der Client unseren Anweisungen Folge leistet.

##### „lang“ `[string]`
- Gibt die Standardsprache für CIDRAM an.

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

##### „lang_override“ `[bool]`
- Wenn möglich, nach HTTP_ACCEPT_LANGUAGE lokalisieren? True = Ja [Standardeinstellung]; False = Nein.

##### „numbers“ `[string]`
- Wie sollen Zahlen angezeigt werden? Wählen Sie das Beispiel aus, das Ihnen am besten entspricht.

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

##### „emailaddr“ `[string]`
- Wenn Sie möchten, können Sie hier eine E-Mail-Adresse angeben, die Benutzern genannt wird, wenn sie blockiert sind, damit sie Unterstützung erhalten, falls sie irrtümlich blockiert wurden. WARNUNG: Jede E-Mail-Adresse, die Sie hier angeben, wird mit hoher Wahrscheinlichkeit von Spambots und Scrapern erfasst werden. Wenn Sie eine Adresse angeben, wird dringend empfohlen, eine Einwegadresse zu verwenden oder eine Adresse, bei der der Erhalt von Spam keine Rolle spielt (d. h. nicht Ihre primäre private oder geschäftliche Adresse).

##### „emailaddr_display_style“ `[string]`
- Wie möchten Sie die E-Mail-Adresse für die Benutzer anzeigen?

```
emailaddr_display_style
├─default ("Klickbarer Link")
└─noclick ("Nicht klickbarer Text")
```

##### „default_dns“ `[string]`
- Eine Liste von DNS-Servern, die für Hostnamen-Abfragen verwendet werden sollen. ACHTUNG: Ändern Sie diesen Wert nur, wenn Sie die Folgen verstehen.

__FAQ.__ *<a href="https://github.com/CIDRAM/Docs/blob/master/readme.de.md#user-content-WHAT_CAN_I_USE_FOR_DEFAULT_DNS" hreflang="de-DE">Was kann ich für „default_dns“ verwenden?</a>*

##### „default_algo“ `[string]`
- Definiert den Algorithmus für alle zukünftigen Passwörter und Sitzungen.

```
default_algo
├─PASSWORD_DEFAULT ("PASSWORD_DEFAULT")
├─PASSWORD_BCRYPT ("PASSWORD_BCRYPT")
├─PASSWORD_ARGON2I ("PASSWORD_ARGON2I")
└─PASSWORD_ARGON2ID ("PASSWORD_ARGON2ID (PHP >= 7.3.0)")
```

##### „statistics“ `[string]`
- Einstellungen dafür, welche statistischen Informationen nachverfolgt werden sollen.

```
statistics───[IPv4]─[IPv6]─[Andere]
├─Blocked ("Anfragen blockiert")
├─Banned ("Anfragen verbannt")
├─Passed ("Anfragen erlaubt")
├─ReportOK ("An externe APIs gemeldete Anfragen – OK")
└─ReportFailed ("An externe APIs gemeldete Anfragen – Fehlgeschlagen")
```

Hinweis: Ob Statistiken für Hilfsregeln verfolgt werden sollen, kann auf der Seite „Hilfsregeln“ festgelegt werden.

##### „statistics_captchas“ `[string]`
- Einstellungen dafür, welche statistischen Informationen für CAPTCHAs nachverfolgt werden sollen.

```
statistics_captchas───[Fehlgeschlagen]─[Bestanden]─[Angezeigt]
├─HCaptcha ("hCaptcha")
├─FriendlyCaptcha ("Friendly Captcha")
└─CloudflareTurnstile ("Cloudflare Turnstile")
```

Hinweis: Ob Statistiken für Hilfsregeln verfolgt werden sollen, kann auf der Seite „Hilfsregeln“ festgelegt werden.

##### „force_hostname_lookup“ `[bool]`
- Hostnamen-Abfragen werden normalerweise nach Bedarf durchgeführt, können aber für alle Anfragen erzwungen werden. Dies kann nützlich sein, um detailliertere Informationen in den Protokolldateien bereitzustellen, kann sich aber auch leicht negativ auf die Performance auswirken. Hostnamen-Abfragen erzwingen? True = Ja; False = Nein [Standardeinstellung].

##### „allow_gethostbyaddr_lookup“ `[bool]`
- gethostbyaddr-Abfrage erlauben, wenn UDP nicht verfügbar ist? True = Ja [Standardeinstellung]; False = Nein.

Hinweis: IPv6-Abfragen funktionieren auf einigen 32-Bit-Systemen möglicherweise nicht richtig.

##### „disabled_channels“ `[string]`
- Dies kann verwendet werden, um zu verhindern, dass CIDRAM beim Senden von Anfragen bestimmte Kanäle verwendet (z. B. beim Aktualisieren, beim Abrufen von Komponentenmetadaten, usw.).

```
disabled_channels
├─GitHub ("<span class="origin bgHRdBl">US</span> GitHub")
├─BitBucket ("<span class="origin bgHRdBl">US</span> BitBucket")
├─Codeberg ("<span class="origin bgVBkRd fgYlw">DE</span> Codeberg")
└─GoogleDNS ("<span class="origin bgHRdBl">US</span> GoogleDNS")
```

##### „request_proxy“ `[string]`
- Wenn Sie möchten, dass ausgehende Anfragen über einen Proxy gesendet werden, geben Sie diesen Proxy hier an. Wenn nicht, lassen Sie dieses Feld leer.

##### „request_proxyauth“ `[string]`
- Wenn Sie ausgehende Anfragen über einen Proxy senden und dieser Proxy einen Benutzernamen und ein Passwort erfordert, geben Sie diesen Benutzernamen und dieses Passwort hier an (z. B. `user:pass`). Wenn nicht, lassen Sie dieses Feld leer.

##### „default_timeout“ `[int]`
- Standardzeitlimit für externe Anfragen? Standardeinstellung = 12 Sekunden.

##### „sensitive“ `[string]`
- Eine Liste von Pfaden, die als sensible Seiten betrachtet werden sollen. Jeder aufgelistete Pfad wird bei Bedarf mit dem rekonstruierten URI verglichen. Ein Pfad, der mit einem Schrägstrich beginnt, wird als Literal behandelt und ab der Pfadkomponente der Anfrage abgeglichen. Andernfalls wird ein Pfad, der mit einem nicht alphanumerischen Zeichen beginnt, und mit demselben Zeichen (oder demselben Zeichen plus einem optionalen „i“-Flag) endet, als regulärer Ausdruck behandelt. Jede andere Art von Pfad wird als Literal behandelt, und kann mit jedem Teil des URI abgeglichen werden. Ob ein Pfad als sensible Seite betrachtet wird, kann sich auf das Verhalten einiger Module auswirken, hat aber ansonsten keine Auswirkungen.

##### „email_notification_address“ `[string]`
- Wenn Sie Benachrichtigungen von CIDRAM per E-Mail wünschen, z. B. wenn bestimmte Hilfsregeln ausgelöst werden, können Sie hier die Empfängeradresse für diese Benachrichtigungen angeben.

##### „email_notification_name“ `[string]`
- Wenn Sie Benachrichtigungen von CIDRAM per E-Mail wünschen, z. B. wenn bestimmte Hilfsregeln ausgelöst werden, können Sie hier den Empfängernamen für diese Benachrichtigungen angeben.

##### „email_notification_when“ `[string]`
- Wann sollen Benachrichtigungen nach ihrer Erzeugung gesendet werden.

```
email_notification_when
├─Immediately ("Sofort.")
├─After24Hours ("Nach 24 Stunden, gebündelt (oder bei manueller Auslösung, z. B. über Cron).")
└─ManuallyOnly ("Nur bei manueller Auslösung (z. B. über Cron).")
```

#### „components“ (Kategorie)
Konfiguration zur Aktivierung und Deaktivierung der von CIDRAM verwendeten Komponenten. Wird normalerweise von der Update-Seite ausgefüllt, kann aber auch von hier aus verwaltet werden, für eine genauere Kontrolle und für benutzerdefinierte Komponenten, die von der Update-Seite nicht erkannt werden.

##### „ipv4“ `[string]`
- IPv4-Signaturdateien.

##### „ipv6“ `[string]`
- IPv6-Signaturdateien.

##### „modules“ `[string]`
- Module.

##### „imports“ `[string]`
- Importe. Wird normalerweise verwendet, um die Konfigurationsinformationen einer Komponente an CIDRAM zu liefern.

##### „events“ `[string]`
- Ereignishandler. Wird normalerweise verwendet, um das interne Verhalten von CIDRAM zu ändern oder um zusätzliche Funktionen bereitzustellen.

#### „logging“ (Kategorie)
Konfiguration im Zusammenhang mit der Protokollierung (mit Ausnahme der Konfiguration, die für andere Kategorien gilt).

##### „standard_log“ `[string]`
- Name einer Datei, in der alle blockierten Zugriffsversuche in menschenlesbarer Form protokolliert werden. Geben Sie einen Dateinamen an oder lassen Sie die Option zum Deaktivieren leer.

Nützlicher Tipp: Sie können dem Namen der Protokolldateien Datums-/Uhrzeitinformationen hinzufügen, indem Sie Platzhalter für das Zeitformat verwenden. Verfügbare Platzhalter für Zeitformate werden bei <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a> angezeigt.

##### „apache_style_log“ `[string]`
- Name einer Datei im Apache-Stil, in der alle blockierten Zugriffsversuche protokolliert werden. Geben Sie einen Dateinamen an oder lassen Sie die Option zum Deaktivieren leer.

Nützlicher Tipp: Sie können dem Namen der Protokolldateien Datums-/Uhrzeitinformationen hinzufügen, indem Sie Platzhalter für das Zeitformat verwenden. Verfügbare Platzhalter für Zeitformate werden bei <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a> angezeigt.

##### „serialised_log“ `[string]`
- Name einer Datei, in der alle blockierten Zugriffsversuche protokolliert werden (Format ist serialisiert). Geben Sie einen Dateinamen an oder lassen Sie die Option zum Deaktivieren leer.

Nützlicher Tipp: Sie können dem Namen der Protokolldateien Datums-/Uhrzeitinformationen hinzufügen, indem Sie Platzhalter für das Zeitformat verwenden. Verfügbare Platzhalter für Zeitformate werden bei <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a> angezeigt.

##### „error_log“ `[string]`
- Eine Datei zum Protokollieren aller erkannten Fehler, die nicht schwerwiegend sind. Geben Sie einen Dateinamen an oder lassen Sie die Option zum Deaktivieren leer.

Nützlicher Tipp: Sie können dem Namen der Protokolldateien Datums-/Uhrzeitinformationen hinzufügen, indem Sie Platzhalter für das Zeitformat verwenden. Verfügbare Platzhalter für Zeitformate werden bei <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a> angezeigt.

##### „outbound_request_log“ `[string]`
- Eine Datei zum Protokollieren der Ergebnisse aller ausgehenden Anfragen. Geben Sie einen Dateinamen an oder lassen Sie die Option zum Deaktivieren leer.

Nützlicher Tipp: Sie können dem Namen der Protokolldateien Datums-/Uhrzeitinformationen hinzufügen, indem Sie Platzhalter für das Zeitformat verwenden. Verfügbare Platzhalter für Zeitformate werden bei <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a> angezeigt.

##### „report_log“ `[string]`
- Eine Datei zum Protokollieren aller an externe APIs gesendeten Berichte. Geben Sie einen Dateinamen an oder lassen Sie die Option zum Deaktivieren leer.

Nützlicher Tipp: Sie können dem Namen der Protokolldateien Datums-/Uhrzeitinformationen hinzufügen, indem Sie Platzhalter für das Zeitformat verwenden. Verfügbare Platzhalter für Zeitformate werden bei <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a> angezeigt.

##### „truncate“ `[string]`
- Protokolldateien kürzen, wenn diese eine bestimmte Größe erreichen? Der Wert ist die maximale Größe in B/KB/MB/GB/TB, die eine Protokolldatei erreichen kann, bevor sie gekürzt wird. Der Standardwert von 0KB deaktiviert die Kürzung (Protokolldateien können unbegrenzt wachsen). Hinweis: Gilt für einzelne Protokolldateien! Die Gesamtgröße aller Protokolldateien wird nicht berücksichtigt.

##### „log_rotation_limit“ `[int]`
- Die Protokollrotation begrenzt die Anzahl der Protokolldateien, die gleichzeitig vorhanden sein dürfen. Wenn neue Protokolldateien erstellt werden, und wenn die Gesamtzahl der Protokolldateien das angegebene Limit überschreitet, wird die angegebene Aktion ausgeführt. Sie können hier das gewünschte Limit angeben. Ein Wert von 0 deaktiviert die Protokollrotation.

##### „log_rotation_action“ `[string]`
- Die Protokollrotation begrenzt die Anzahl der Protokolldateien, die gleichzeitig vorhanden sein sollten. Wenn neue Protokolldateien erstellt werden, und wenn die Gesamtzahl der Protokolldateien das angegebene Limit überschreitet, wird die angegebene Aktion ausgeführt. Sie können hier die gewünschte Aktion angeben.

```
log_rotation_action
├─Delete ("Die ältesten Protokolldateien löschen, bis das Limit nicht mehr überschritten wird.")
└─Archive ("Zuerst archivieren und dann die ältesten Protokolldateien löschen, bis das Limit nicht mehr überschritten wird.")
```

##### „log_banned_ips“ `[bool]`
- Sollen auch blockierte Anfragen von verbannten IPs protokolliert werden? True = Ja [Standardeinstellung]; False = Nein.

##### „log_sanitisation“ `[bool]`
- Wenn Sie die Frontend-Protokolldateien-Seite verwenden, um Protokolldaten anzuzeigen, saniert CIDRAM die Protokolldaten vor der Anzeige, um Benutzer vor XSS-Angriffen und anderen potenziellen Bedrohungen zu schützen, die Protokolldaten enthalten könnten. Standardmäßig werden Daten während der Protokollierung jedoch nicht saniert. Dadurch wird sichergestellt, dass die Protokolldaten genau aufbewahrt werden, um eine eventuell erforderliche heuristische oder forensische Analyse zu unterstützen. Falls jedoch ein Benutzer Protokolldaten mit externen Werkzeugen liest, die keinen eigenen Sanierungsprozess durchführen, könnte der Benutzer XSS-Angriffen ausgesetzt sein. Bei Bedarf können Sie das Standardverhalten mithilfe dieser Konfigurationsanweisung ändern. True = Daten werden bei der Protokollierung saniert (Daten werden weniger genau aufbewahrt, aber das XSS-Risiko ist geringer). False = Daten werden bei der Protokollierung nicht saniert (Daten werden genauer aufbewahrt, aber das XSS-Risiko ist höher) [Standardeinstellung].

#### „frontend“ (Kategorie)
Konfiguration für das Frontend.

##### „frontend_log“ `[string]`
- Datei für die Protokollierung von Frontend-Anmeldeversuchen. Geben Sie einen Dateinamen an oder lassen Sie die Option zum Deaktivieren leer.

Nützlicher Tipp: Sie können dem Namen der Protokolldateien Datums-/Uhrzeitinformationen hinzufügen, indem Sie Platzhalter für das Zeitformat verwenden. Verfügbare Platzhalter für Zeitformate werden bei <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a> angezeigt.

##### „signatures_update_event_log“ `[string]`
- Eine Datei zum Protokollieren, wenn Signaturen über das Frontend aktualisiert werden. Geben Sie einen Dateinamen an oder lassen Sie die Option zum Deaktivieren leer.

Nützlicher Tipp: Sie können dem Namen der Protokolldateien Datums-/Uhrzeitinformationen hinzufügen, indem Sie Platzhalter für das Zeitformat verwenden. Verfügbare Platzhalter für Zeitformate werden bei <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a> angezeigt.

##### „max_login_attempts“ `[int]`
- Maximale Anzahl von Anmeldeversuchen (Frontend). Standardeinstellung = 5.

##### „theme“ `[string]`
- Für das Frontend zu verwendendes Thema.

```
theme
├─default ("Standardeinstellung")
├─bluemetal ("Blue Metal")
├─fullmoon ("Full Moon")
├─moss ("Moss")
├─primer ("Primer")
├─primerdark ("Primer Dark")
├─rbi ("Red-Blue Inverted")
├─slate ("Slate")
└─…Andere
```

##### „theme_mode“ `[string]`
- Für das Thema des Frontends zu verwendender Modus.

```
theme_mode
├─normal ("Normal")
└─inverted ("Invertiert")
```

##### „magnification“ `[float]`
- Schriftvergrößerung. Standardeinstellung = 1.

##### „custom_header“ `[string]`
- Wird als HTML ganz am Anfang aller Frontend-Seiten eingefügt. Dies kann nützlich sein, wenn Sie auf allen solchen Seiten ein Website-Logo, einen personalisierten Header, Skripte, oder ähnliches einfügen möchten.

##### „custom_footer“ `[string]`
- Wird als HTML ganz unten in alle Frontend-Seiten eingefügt. Dies kann nützlich sein, wenn Sie auf allen solchen Seiten einen rechtlichen Hinweis, einen Kontaktlink, Geschäftsinformationen, oder Ähnliches einfügen möchten.

##### „remotes“ `[string]`
- Eine Liste der Adressen, von denen der Updater Komponentenmetadaten abruft. Dies muss möglicherweise beim Upgrade auf eine neue Hauptversion oder beim Erwerb einer neuen Quelle für Aktualisierungen angepasst werden, sollte aber unter normalen Umständen unverändert bleiben.

##### „enable_two_factor“ `[bool]`
- Diese Direktive bestimmt, ob 2FA für Frontend-Konten verwendet werden soll.

#### „signatures“ (Kategorie)
Konfiguration für Signaturen, Signaturdateien, Module, usw.

##### „shorthand“ `[string]`
- Einstellungen dafür, was mit einer Anfrage geschehen soll, wenn sie mit einer Signatur übereinstimmt, die die angegebenen Kurzwörter verwendet.

```
shorthand───[Blockieren.]─[Profilieren.]─[Wenn blockiert, Ausgabevorlage unterdrücken.]
├─Attacks ("Angriffe")
├─Bogon ("⁰ Bogon-IP")
├─Cloud ("Cloud-Service")
├─Generic ("Generisches")
├─Legal ("¹ Gesetzlich")
├─Malware ("Malware")
├─Proxy ("² Proxy-Service")
├─Spam ("Spam")
├─Banned ("³ Verbannt")
├─BadIP ("³ Ungültige IP")
├─RL ("³ Ratenbegrenzung")
├─Conflict ("³ Konflikt")
└─Other ("⁴ Andere")
```

__0.__ Wenn Ihre Website Zugriff über LAN oder localhost benötigt, blockieren Sie dies nicht. Andernfalls können Sie dies blockieren.

__1.__ Keine der Standard-Signaturdateien verwendet dies, aber es wird trotzdem unterstützt, falls es für einige Benutzer nützlich sein könnte.

__2.__ Wenn Sie möchten, dass Benutzer über Proxys auf Ihre Website zugreifen können, blockieren Sie dies nicht. Andernfalls können Sie dies blockieren.

__3.__ Die direkte Verwendung in Signaturen wird nicht unterstützt, aber es kann unter bestimmten Umständen auf andere Weise aufgerufen werden.

__4.__ Dies bezieht sich auf Fälle, in denen Kurzwörter überhaupt nicht verwendet werden oder von CIDRAM nicht erkannt werden.

__Eine pro Signature.__ Eine Signatur kann mehrere Profile aufrufen, aber nur ein Kurzwort verwenden. Es ist möglich, dass mehrere Kurzwörter geeignet sind, aber da nur eines verwendet werden kann, bemühen wir uns immer, nur das geeignetste zu verwenden.

__Priorität.__ Eine ausgewählte Option hat immer Vorrang vor einer nicht ausgewählten Option. Wenn beispielsweise mehrere Kurzwörter im Spiel sind, aber nur eines davon als blockiert festgelegt ist, wird die Anfrage trotzdem blockiert.

__Menschliche Endpunkte und Cloud-Service.__ Cloud-Services können sich auf Webhosting-Anbieter, Serverfarmen, Rechenzentren oder ähnliche Anbieter beziehen. Menschliche Endpunkte beziehen sich auf die Mittel, mit denen ein Mensch auf das Internet zugreift, beispielsweise über einen Internetdienstanbieter. Ein Netzwerk bietet normalerweise nur das eine oder das andere, manchmal aber auch beides. Wir bemühen uns, potenzielle menschliche Endpunkte niemals als Cloud-Service zu identifizieren. Daher kann ein Cloud-Service als etwas anderes identifiziert werden, wenn seine Bereiche mit bekannten menschlichen Endpunkten geteilt werden. Ebenso bemühen wir uns, Cloud-Services, deren Bereiche mit keinen bekannten menschlichen Endpunkten geteilt werden, immer als Cloud-Service zu identifizieren. Wurde eine Anfrage daher ausdrücklich als Cloud-Service identifiziert, teilt sie ihren Bereich wahrscheinlich mit keinen bekannten menschlichen Endpunkten. Ebenso teilt eine Anfrage, die ausdrücklich als Angriff oder Spam identifiziert wurde, ihren Bereich wahrscheinlich doch. Das Internet ist jedoch ständig in Bewegung, die Zwecke von Netzwerken ändern sich im Laufe der Zeit, und Bereiche werden regelmäßig gekauft und verkauft. Bleiben Sie daher wachsam in Bezug auf Falsch-Positive.

##### „default_tracktime“ `[string]`
- Die Dauer, für die IP-Adressen getrackt werden sollen. Standardeinstellung = 7d0°0′0″ (1 Woche).

##### „infraction_limit“ `[int]`
- Maximale Anzahl von Verstößen, die eine IP ansammeln darf, bevor sie durch IP-Tracking verbannt wird. Standardeinstellung = 10.

##### „tracking_override“ `[bool]`
- Sollen Module die Tracking-Optionen überschreiben dürfen? True = Ja [Standardeinstellung]; False = Nein.

##### „conflict_response“ `[int]`
- Wenn zu viele gleichzeitige Versuche unternommen werden, auf dieselben Ressourcen zuzugreifen (z. B. gleichzeitige Anfragen an mehrere PHP-Prozesse auf demselben Computer für dieselben Ressourcen), können einige dieser Versuche fehlschlagen. Sollten in dem seltenen und unwahrscheinlichen Fall Signaturdateien oder Module davon betroffen sein, kann CIDRAM möglicherweise keine wirksame Entscheidung über die Anfrage treffen. Falls dies geschieht: Soll die Anfrage blockiert werden, und welche HTTP-Statusmeldung soll CIDRAM senden?

```
conflict_response
├─0 ("Die Anfrage nicht blockieren."): Wenn Sie bevorzugen, dass Anfragen nur dann blockiert werden, wenn sicher
│ ist, dass sie bösartig sind, oder wenn Sie Falsch-Positive möglichst
│ vermeiden möchten (auf Kosten gelegentlich durchkommenden unerwünschten
│ Datenverkehrs), wählen Sie diese Option. Wenn Sie bevorzugen, dass Anfragen
│ blockiert werden, wenn nicht sicher ist, dass sie harmlos sind, oder wenn
│ Sie eine strengere Blockierung bevorzugen (auf Kosten gelegentlicher
│ Falsch-Positive), wählen Sie eine der anderen verfügbaren Optionen.
├─409 ("409 Conflict (Konflikt)"): Empfohlen für Ressourcenkonflikte (z. B. Zusammenführungskonflikte,
│ Dateizugriffskonflikte usw.). Nicht in anderen Kontexten empfohlen.
└─429 ("429 Too Many Requests (Zu viele Anfragen)"): Empfohlen für die Ratenbegrenzung, im Umgang mit DDoS-Angriffen und zur
  Verhinderung von Flooding. Nicht in anderen Kontexten empfohlen.
```

#### „verification“ (Kategorie)
Konfiguration zur Verifizierung der Herkunft von Anfragen.

##### „search_engines“ `[string]`
- Einstellungen für die Verifizierung von Anfragen von Suchmaschinen.

```
search_engines───[Verifizierung versuchen?]─[Negative blockieren?]─[Nicht verifizierte Anfragen blockieren?]─[Single-Hit-Bypass zulassen?]─[Tracking für Positive beenden?]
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

__Was sind „Positive“ und „Negative“?__ Das erfolgreiche Ergebnis der Verifizierung der durch eine Anfrage präsentierten Identität könnte als „positiv“ oder „negativ“ beschrieben werden. Wird die präsentierte Identität als die wahre Identität bestätigt, wird sie als „positiv“ bezeichnet. Wird die präsentierte Identität als gefälscht bestätigt, wird sie als „negativ“ bezeichnet. Ein erfolgloses Ergebnis (z. B. die Verifizierung schlägt fehl oder die Echtheit der präsentierten Identität kann nicht festgestellt werden) würde jedoch weder als „positiv“ noch als „negativ“ beschrieben, sondern einfach als nicht verifiziert. Wenn kein Versuch unternommen wird, die durch eine Anfrage präsentierte Identität zu verifizieren, würde die Anfrage ebenfalls als nicht verifiziert beschrieben. Die Begriffe sind nur in dem Kontext sinnvoll, in dem die durch eine Anfrage präsentierte Identität anerkannt wird und daher verifiziert werden kann. Entspricht die präsentierte Identität nicht den oben bereitgestellten Optionen oder wird keine Identität präsentiert, sind die oben bereitgestellten Optionen irrelevant.

__Was sind „Single-Hit-Bypässe“?__ In einigen Fällen kann eine positiv verifizierte Anfrage aufgrund der Signaturdateien, Module oder anderer Bedingungen immer noch blockiert werden, und Bypässe können erforderlich sein, um Falsch-Positive zu vermeiden. Ist ein Bypass dazu gedacht, genau einen Verstoß zu behandeln, könnte er als „Single-Hit-Bypass“ beschrieben werden.

* Diese Option hat einen entsprechenden Bypass unter `bypasses➡used`. Es wird empfohlen sicherzustellen, dass das Kontrollkästchen für den entsprechenden Bypass genauso markiert ist wie das Kontrollkästchen für den Versuch, diese Option zu überprüfen.

##### „social_media“ `[string]`
- Einstellungen für die Verifizierung von Anfragen von Social-Media-Plattformen.

```
social_media───[Verifizierung versuchen?]─[Negative blockieren?]─[Nicht verifizierte Anfragen blockieren?]─[Single-Hit-Bypass zulassen?]─[Tracking für Positive beenden?]
├─Embedly ("* Embedly")
├─Facebook ("** Facebook")
├─Pinterest ("* Pinterest")
├─Snapchat ("* Snapchat")
└─Twitterbot ("*!! Twitterbot")
```

__Was sind „Positive“ und „Negative“?__ Das erfolgreiche Ergebnis der Verifizierung der durch eine Anfrage präsentierten Identität könnte als „positiv“ oder „negativ“ beschrieben werden. Wird die präsentierte Identität als die wahre Identität bestätigt, wird sie als „positiv“ bezeichnet. Wird die präsentierte Identität als gefälscht bestätigt, wird sie als „negativ“ bezeichnet. Ein erfolgloses Ergebnis (z. B. die Verifizierung schlägt fehl oder die Echtheit der präsentierten Identität kann nicht festgestellt werden) würde jedoch weder als „positiv“ noch als „negativ“ beschrieben, sondern einfach als nicht verifiziert. Wenn kein Versuch unternommen wird, die durch eine Anfrage präsentierte Identität zu verifizieren, würde die Anfrage ebenfalls als nicht verifiziert beschrieben. Die Begriffe sind nur in dem Kontext sinnvoll, in dem die durch eine Anfrage präsentierte Identität anerkannt wird und daher verifiziert werden kann. Entspricht die präsentierte Identität nicht den oben bereitgestellten Optionen oder wird keine Identität präsentiert, sind die oben bereitgestellten Optionen irrelevant.

__Was sind „Single-Hit-Bypässe“?__ In einigen Fällen kann eine positiv verifizierte Anfrage aufgrund der Signaturdateien, Module oder anderer Bedingungen immer noch blockiert werden, und Bypässe können erforderlich sein, um Falsch-Positive zu vermeiden. Ist ein Bypass dazu gedacht, genau einen Verstoß zu behandeln, könnte er als „Single-Hit-Bypass“ beschrieben werden.

* Diese Option hat einen entsprechenden Bypass unter `bypasses➡used`. Es wird empfohlen sicherzustellen, dass das Kontrollkästchen für den entsprechenden Bypass genauso markiert ist wie das Kontrollkästchen für den Versuch, diese Option zu überprüfen.

** Erfordert ASN-Abfragefunktionalität (z. B. über das BGPView-Modul, das IP-API-Modul, das IP2Location.io-Modul, oder das VPNDetection-Modul).

*!! Hohe Wahrscheinlichkeit, aufgrund von iMessage Falsch-Positive zu verursachen.

##### „other“ `[string]`
- Einstellungen für die Verifizierung anderer Arten von Anfragen, sofern möglich.

```
other───[Verifizierung versuchen?]─[Negative blockieren?]─[Nicht verifizierte Anfragen blockieren?]─[Single-Hit-Bypass zulassen?]─[Tracking für Positive beenden?]
├─AdSense ("AdSense")
├─AmazonAdBot ("* AmazonAdBot")
├─ChatGPT-User ("!! ChatGPT-User")
├─GPTBot ("!! GPTBot")
├─OAI-SearchBot ("!! OAI-SearchBot")
└─UptimeRobot ("UptimeRobot")
```

__Was sind „Positive“ und „Negative“?__ Das erfolgreiche Ergebnis der Verifizierung der durch eine Anfrage präsentierten Identität könnte als „positiv“ oder „negativ“ beschrieben werden. Wird die präsentierte Identität als die wahre Identität bestätigt, wird sie als „positiv“ bezeichnet. Wird die präsentierte Identität als gefälscht bestätigt, wird sie als „negativ“ bezeichnet. Ein erfolgloses Ergebnis (z. B. die Verifizierung schlägt fehl oder die Echtheit der präsentierten Identität kann nicht festgestellt werden) würde jedoch weder als „positiv“ noch als „negativ“ beschrieben, sondern einfach als nicht verifiziert. Wenn kein Versuch unternommen wird, die durch eine Anfrage präsentierte Identität zu verifizieren, würde die Anfrage ebenfalls als nicht verifiziert beschrieben. Die Begriffe sind nur in dem Kontext sinnvoll, in dem die durch eine Anfrage präsentierte Identität anerkannt wird und daher verifiziert werden kann. Entspricht die präsentierte Identität nicht den oben bereitgestellten Optionen oder wird keine Identität präsentiert, sind die oben bereitgestellten Optionen irrelevant.

__Was sind „Single-Hit-Bypässe“?__ In einigen Fällen kann eine positiv verifizierte Anfrage aufgrund der Signaturdateien, Module oder anderer Bedingungen immer noch blockiert werden, und Bypässe können erforderlich sein, um Falsch-Positive zu vermeiden. Ist ein Bypass dazu gedacht, genau einen Verstoß zu behandeln, könnte er als „Single-Hit-Bypass“ beschrieben werden.

* Diese Option hat einen entsprechenden Bypass unter `bypasses➡used`. Es wird empfohlen sicherzustellen, dass das Kontrollkästchen für den entsprechenden Bypass genauso markiert ist wie das Kontrollkästchen für den Versuch, diese Option zu überprüfen.

!! Die meisten Benutzer möchten wahrscheinlich, dass dies blockiert wird, unabhängig davon, ob es echt oder gefälscht ist. Lassen Sie dazu „Verifizierung versuchen?“ nicht ausgewählt und wählen Sie „Nicht verifizierte Anfragen blockieren?“ aus. Da einige Benutzer jedoch möglicherweise solche Anfragen verifizieren können möchten (um Negative zu blockieren und gleichzeitig Positive zuzulassen), werden hier Optionen für die Bearbeitung solcher Anfragen bereitgestellt, anstatt solche Anfragen über Module zu blockieren.

##### „adjust“ `[string]`
- Einstellungen zum Anpassen anderer Funktionen im Zusammenhang mit der Verifizierung.

```
adjust───[hCaptcha unterdrücken]─[Friendly Captcha unterdrücken]─[Cloudflare Turnstile unterdrücken]
├─Negatives ("Blockierte Negative")
└─NonVerified ("Blockierte nicht verifizierte")
```

#### „captcha“ (Kategorie)
Konfiguration für CAPTCHAs (bietet Menschen eine Möglichkeit, den Zugang wiederherzustellen, wenn sie blockiert sind).

##### „usemode“ `[int]`
- Wann sollten CAPTCHAs angeboten werden? Hier können Sie für jeden unterstützten Anbieter das gewünschte Verhalten festlegen.

```
usemode───[hCaptcha]─[Friendly Captcha]─[Cloudflare Turnstile]
├─0 (Nie.)
├─1 (Nur wenn blockiert, innerhalb des Signaturlimits und nicht verbannt.)
├─2 (Nur wenn blockiert, speziell für die Verwendung markiert, innerhalb des Signaturlimits und nicht verbannt.)
├─3 (Nur wenn innerhalb des Signaturlimits und nicht verbannt (unabhängig davon, ob blockiert).)
├─4 (Nur wenn nicht blockiert.)
├─5 (Nur wenn nicht blockiert oder wenn speziell für die Verwendung markiert, innerhalb des Signaturlimits und nicht verbannt.)
└─6 (Nur wenn nicht blockiert, bei Anfragen für sensible Seiten.)
```

Hinweis: Auf der Whitelist stehende oder verifizierte, nicht blockierte Anfragen müssen niemals ein CAPTCHA lösen.

Außerdem: CAPTCHAs können eine nützliche zusätzliche Schutzebene gegen Bots und verschiedene Arten böswilliger automatisierter Anfragen bieten, bieten aber keinen Schutz gegen böswillige Menschen.

Anfragen können über Hilfsregeln „zur Verwendung markiert“ werden.

Ob eine Anfrage als „sensibel“ eingestuft wird, hängt von <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_sensitive">`general➡sensitive`</a> ab.

Die „Signaturlimit“ wird durch <a onclick="javascript:toggleconfigNav('captchaRow','captchaShowLink')" href="#config_captcha_signature_limit">`captcha➡signature_limit`</a> bestimmt.

##### „nonblocked_status_code“ `[int]`
- Welcher Statuscode sollte verwendet werden, wenn CAPTCHAs bei nicht blockierten Anfragen angezeigt werden?

```
nonblocked_status_code───[hCaptcha]─[Friendly Captcha]─[Cloudflare Turnstile]
├─200 ("200 OK"): Am wenigsten robust, aber am benutzerfreundlichsten. Automatisierte Anfragen
│ werden dies höchstwahrscheinlich als erfolgreich interpretieren. Empfohlen
│ für nicht blockierte Anfragen.
├─403 ("403 Forbidden (Verboten)"): Robuster, aber weniger benutzerfreundlich. Empfohlen für die meisten
│ allgemeinen Umstände.
├─418 ("418 I'm a teapot (Ich bin eine Teekanne)"): Bezieht sich auf einen Aprilscherz (<a
│ href="https://tools.ietf.org/html/rfc2324" dir="ltr" hreflang="en-US"
│ rel="noopener noreferrer external" target="_blank">RFC 2324</a>). Es ist
│ sehr unwahrscheinlich, dass es von einem Client, Bot, Browser oder
│ Ähnlichem verstanden wird. Zur Unterhaltung und Bequemlichkeit
│ bereitgestellt, aber nicht allgemein empfohlen.
├─429 ("429 Too Many Requests (Zu viele Anfragen)"): Empfohlen für die Ratenbegrenzung, im Umgang mit DDoS-Angriffen und zur
│ Verhinderung von Flooding. Nicht in anderen Kontexten empfohlen.
└─451 ("451 Unavailable For Legal Reasons (Aus rechtlichen Gründen nicht verfügbar)"): Empfohlen beim Blockieren vor allem aus rechtlichen Gründen. Nicht in
  anderen Kontexten empfohlen.
```

##### „api“ `[string]`
- Welche API soll verwendet werden?

```
api───[hCaptcha]─[Friendly Captcha]─[Cloudflare Turnstile]
├─v0 ("v0")
├─v1 ("v1")
├─Invisible ("v1 (Unsichtbar)")
└─v2 ("v2")
```

##### „messages“ `[string]`
- Nachrichten, die neben CAPTCHAs angezeigt werden sollen.

```
messages───[hCaptcha]─[Friendly Captcha]─[Cloudflare Turnstile]
├─cookie_warning ("Cookie-Warnung anzeigen?"): Abhängig von den Datenschutzgesetzen Ihres Landes oder Staates (z. B. DSGVO
│ in der EU, LGPD in Brasilien usw.) kann dies gesetzlich vorgeschrieben sein.
└─api_message ("API-Nachricht anzeigen?"): Anweisungen an den Benutzer, passend zur verwendeten API, zum Ausfüllen des
  CAPTCHA.
```

##### „lockto“ `[string]`
- Woran CAPTCHAs gebunden werden sollen.

```
lockto───[hCaptcha]─[Friendly Captcha]─[Cloudflare Turnstile]
├─ip ("CAPTCHAs an die IP-Adresse des Benutzers binden, der das CAPTCHA ausfüllt, aber nicht an den tatsächlichen Benutzer."): Cookies werden NICHT zur Identifizierung von Benutzern verwendet. Wenn der
│ Zugriff durch das erfolgreiche Lösen eines CAPTCHA wiederhergestellt wird,
│ gilt dies für jeden, der sich von derselben IP-Adresse aus verbindet.
├─user ("CAPTCHAs an den Benutzer binden, der das CAPTCHA ausfüllt, aber nicht an seine IP-Adresse."): Cookies werden zur Identifizierung von Benutzern verwendet. Wenn der Zugriff
│ durch das erfolgreiche Lösen eines CAPTCHA wiederhergestellt wird, gilt
│ dies nur für den Benutzer, der das CAPTCHA gelöst hat, und bleibt
│ bestehen, solange sein Cookie gültig ist, auch wenn sich seine IP-Adresse
│ ändert.
└─both ("CAPTCHAs an den Benutzer binden, der das CAPTCHA ausfüllt, sowie an seine IP-Adresse."): Cookies werden zur Identifizierung von Benutzern verwendet. Wenn der Zugriff
  durch das erfolgreiche Lösen eines CAPTCHA wiederhergestellt wird, gilt
  dies nur für den Benutzer, der das CAPTCHA gelöst hat, und bleibt nicht
  bestehen, wenn sich seine IP-Adresse ändert.
```

##### „hcaptcha_sitekey“ `[string]`
- Wenn Sie hCaptcha mit CIDRAM verwenden möchten, müssen Sie hier einen Wert eingeben. Andernfalls können Sie ihn ignorieren.

Dieser Wert befindet sich im Dashboard für Ihren CAPTCHA-Dienst.

Siehe auch:
- [HCaptcha Dashboard](https://dashboard.hcaptcha.com/overview)

##### „hcaptcha_secret“ `[string]`
- Wenn Sie hCaptcha mit CIDRAM verwenden möchten, müssen Sie hier einen Wert eingeben. Andernfalls können Sie ihn ignorieren.

Dieser Wert befindet sich im Dashboard für Ihren CAPTCHA-Dienst.

Siehe auch:
- [HCaptcha Dashboard](https://dashboard.hcaptcha.com/overview)

##### „friendly_sitekey“ `[string]`
- Wenn Sie Friendly Captcha mit CIDRAM verwenden möchten, müssen Sie hier einen Wert eingeben. Andernfalls können Sie ihn ignorieren.

Dieser Wert befindet sich im Dashboard für Ihren CAPTCHA-Dienst.

Siehe auch:
- [Friendly Captcha Dashboard](https://app.friendlycaptcha.eu/dashboard)

##### „friendly_apikey“ `[string]`
- Wenn Sie Friendly Captcha mit CIDRAM verwenden möchten, müssen Sie hier einen Wert eingeben. Andernfalls können Sie ihn ignorieren.

Dieser Wert befindet sich im Dashboard für Ihren CAPTCHA-Dienst.

Siehe auch:
- [Friendly Captcha Dashboard](https://app.friendlycaptcha.eu/dashboard)

##### „turnstile_sitekey“ `[string]`
- Wenn Sie Cloudflare Turnstile mit CIDRAM verwenden möchten, müssen Sie hier einen Wert eingeben. Andernfalls können Sie ihn ignorieren.

Dieser Wert befindet sich im Dashboard für Ihren CAPTCHA-Dienst.

Siehe auch:
- [Cloudflare Dashboard](https://dash.cloudflare.com/)

##### „turnstile_secret“ `[string]`
- Wenn Sie Cloudflare Turnstile mit CIDRAM verwenden möchten, müssen Sie hier einen Wert eingeben. Andernfalls können Sie ihn ignorieren.

Dieser Wert befindet sich im Dashboard für Ihren CAPTCHA-Dienst.

Siehe auch:
- [Cloudflare Dashboard](https://dash.cloudflare.com/)

##### „expiry“ `[float]`
- Anzahl der Stunden, für die sich CAPTCHA-Instanzen erinnern sollen. Standardeinstellung = 720 (1 Monat).

##### „signature_limit“ `[int]`
- Maximal zulässige Anzahl von Signaturen, bevor das CAPTCHA-Angebot zurückgezogen wird. Standardeinstellung = 1.

##### „log“ `[string]`
- Alle CAPTCHA-Versuche protokollieren? Geben Sie einen Dateinamen an oder lassen Sie die Option zum Deaktivieren leer.

Nützlicher Tipp: Sie können dem Namen der Protokolldateien Datums-/Uhrzeitinformationen hinzufügen, indem Sie Platzhalter für das Zeitformat verwenden. Verfügbare Platzhalter für Zeitformate werden bei <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a> angezeigt.

#### „legal“ (Kategorie)
Konfiguration für gesetzliche Anforderungen.

##### „pseudonymise_ip_addresses“ `[bool]`
- IP-Adressen beim Schreiben der Protokolldateien pseudonymisieren? True = Ja [Standardeinstellung]; False = Nein.

Siehe auch:
- [9.3.5 IP ADDRESS PSEUDONYMISATION](https://github.com/CIDRAM/Docs/blob/master/readme.en.md#935-ip-address-pseudonymisation)

##### „privacy_policy“ `[string]`
- Die Adresse der relevanten Datenschutzbestimmungen, die in der Fußzeile aller generierten Seiten angezeigt werden soll. Geben Sie eine URL ein, oder lassen Sie sie leer, um sie zu deaktivieren.

#### „template_data“ (Kategorie)
Konfiguration für Vorlagen und Themen.

##### „theme“ `[string]`
- Für Blockereignisse und CAPTCHA-Anfragen zu verwendendes Thema.

```
theme
├─default ("Standardeinstellung")
├─bluemetal ("Blue Metal")
├─fullmoon ("Full Moon")
├─moss ("Moss")
├─primer ("Primer")
├─primerdark ("Primer Dark")
├─rbi ("Red-Blue Inverted")
├─slate ("Slate")
└─…Andere
```

##### „theme_mode“ `[string]`
- Für das Thema von Blockereignissen und CAPTCHA-Anfragen zu verwendender Modus.

```
theme_mode
├─normal ("Normal")
└─inverted ("Invertiert")
```

##### „magnification“ `[float]`
- Schriftvergrößerung. Standardeinstellung = 1.

##### „css_url“ `[string]`
- URL der CSS-Datei für benutzerdefinierte Themen.

##### „block_event_title“ `[string]`
- Der Seitentitel, der für Blockereignisse angezeigt werden soll.

```
block_event_title
├─CIDRAM ("CIDRAM")
├─denied ("Zugriff verweigert!")
└─…Andere
```

##### „captcha_title“ `[string]`
- Der Seitentitel, der für CAPTCHA-Anfragen angezeigt werden soll.

```
captcha_title
├─CIDRAM ("CIDRAM")
└─…Andere
```

##### „custom_header“ `[string]`
- Wird als HTML ganz am Anfang aller „Zugriff verweigert“-Seiten eingefügt. Dies kann nützlich sein, wenn Sie auf allen solchen Seiten ein Website-Logo, einen personalisierten Header, Skripte, oder ähnliches einfügen möchten.

##### „custom_footer“ `[string]`
- Wird als HTML ganz unten in alle „Zugriff verweigert“-Seiten eingefügt. Dies kann nützlich sein, wenn Sie auf allen solchen Seiten einen rechtlichen Hinweis, einen Kontaktlink, Geschäftsinformationen, oder Ähnliches einfügen möchten.

#### „rate_limiting“ (Kategorie)
Konfiguration für Ratenbegrenzung (nicht für den allgemeinen Gebrauch empfohlen).

Beachten Sie, dass die Ratenbegrenzungsfunktionalität von CIDRAM, genau wie alle anderen Funktionen von CIDRAM, nur auf Seiten und Ressourcen angewendet werden kann, in die CIDRAM eingebunden ist. Dies würde normalerweise bedeuten, dass Nicht-PHP-Ressourcen nicht abgedeckt wären, außer wenn sie ausdrücklich von eingebundenen PHP-Ressourcen bereitgestellt würden. Wenn Sie ein Servermodul, cPanel oder ein anderes Netzwerkwerkzeug verwenden können, um eine Ratenbegrenzung durchzusetzen, wäre es besser, dies anstelle der Ratenbegrenzungsfunktionalität von CIDRAM zu tun. Beachten Sie außerdem, dass ein entschlossener Benutzer die Ratenbegrenzung leicht umgehen könnte, indem er seine IP-Adresse rotieren lässt oder zu einem Proxy- oder VPN-Anbieter wechselt, den CIDRAM noch nicht kennt, und dass die Ratenbegrenzung für legitime Endbenutzer sehr frustrierend sein kann. Dies kann manchmal notwendig sein, ist aber selten wünschenswert.

##### „max_bandwidth“ `[string]`
- Die maximal zulässige Bandbreite innerhalb der Zulassungsperiode, bevor die Ratenbegrenzung für zukünftige Anfragen aktiviert wird. Ein Wert von 0 deaktiviert diese Art der Ratenbegrenzung. Standardeinstellung = 0KB.

##### „max_requests“ `[int]`
- Die maximale Anzahl von Anfragen, die innerhalb der Zulassungsperiode zulässig sind, bevor die Ratenbegrenzung für zukünftige Anfragen aktiviert wird. Ein Wert von 0 deaktiviert diese Art der Ratenbegrenzung. Standardeinstellung = 0.

##### „precision_ipv4“ `[int]`
- Die Präzision für das Monitoring der IPv4-Nutzung. Der Wert entspricht der CIDR-Blockgröße. Für beste Präzision auf 32 einstellen. Standardeinstellung = 32.

##### „precision_ipv6“ `[int]`
- Die Präzision für das Monitoring der IPv6-Nutzung. Der Wert entspricht der CIDR-Blockgröße. Für beste Präzision auf 128 einstellen. Standardeinstellung = 128.

##### „allowance_period“ `[string]`
- Die Dauer, über die die Nutzung überwacht wird. Standardeinstellung = 0°0′0″.

##### „exceptions“ `[string]`
- Ausnahmen (d. h. Anfragen, die nicht ratenbegrenzt werden sollen). Nur relevant, wenn die Ratenbegrenzung aktiviert ist.

```
exceptions
├─Whitelisted ("Anfragen, die auf der Whitelist stehen")
├─Verified ("Anfragen verifizierter Suchmaschinen und Social-Media-Plattformen")
└─FE ("Anfragen an das CIDRAM-Frontend")
```

##### „segregate“ `[bool]`
- Sollen Kontingente für verschiedene Domains und Hosts getrennt oder gemeinsam genutzt werden? True = Kontingente werden getrennt. False = Kontingente werden gemeinsam genutzt [Standardeinstellung].

#### „supplementary_cache_options“ (Kategorie)
Zusätzliche Cache-Optionen. Hinweis: Das Ändern dieser Werte kann dazu führen, dass Sie ausgeloggt werden.

##### „prefix“ `[string]`
- Dieser Wert wird allen Cache-Eintragsschlüsseln vorangestellt. Standardeinstellung = „CIDRAM_“. Wenn mehrere Installationen auf demselben Server vorhanden sind, kann dies nützlich sein, um ihre Caches getrennt zu halten.

##### „enable_apcu“ `[bool]`
- Dies gibt an, ob APCu für das Caching verwendet werden soll. Standardeinstellung = True.

##### „enable_memcached“ `[bool]`
- Dies gibt an, ob Memcached für das Caching verwendet werden soll. Standardeinstellung = False.

##### „enable_redis“ `[bool]`
- Dies gibt an, ob Redis für das Caching verwendet werden soll. Standardeinstellung = False.

##### „enable_pdo“ `[bool]`
- Dies gibt an, ob PDO für das Caching verwendet werden soll. Standardeinstellung = False.

##### „memcached_host“ `[string]`
- Memcached-Hostwert. Standardeinstellung = localhost.

##### „memcached_port“ `[int]`
- Memcached-Portwert. Standardeinstellung = „11211“.

##### „redis_host“ `[string]`
- Redis-Hostwert. Standardeinstellung = localhost.

##### „redis_port“ `[int]`
- Redis-Portwert. Standardeinstellung = „6379“.

##### „redis_timeout“ `[float]`
- Redis-Timeout-Wert. Standardeinstellung = „2.5“.

##### „redis_database_number“ `[int]`
- Redis-Datenbanknummer. Standardeinstellung = 0. Hinweis: Mit Redis Cluster können keine anderen Werte als 0 verwendet werden.

##### „pdo_dsn“ `[string]`
- PDO-DSN-Wert. Standardeinstellung = „mysql:dbname=cidram;host=localhost;port=3306“.

__FAQ.__ *<a href="https://github.com/CIDRAM/Docs/blob/master/readme.de.md#user-content-HOW_TO_USE_PDO" hreflang="de-DE">Was ist ein „PDO DSN“? Wie kann ich PDO mit CIDRAM verwenden?</a>*

##### „pdo_username“ `[string]`
- PDO-Benutzername.

##### „pdo_password“ `[string]`
- PDO-Passwort.

#### „bypasses“ (Kategorie)
Die Konfiguration für die Standard-Signatur-Bypässe.

##### „used“ `[string]`
- Welche Bypässe sollen verwendet werden?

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


### 6. <a name="SECTION6"></a>SIGNATURENFORMAT

#### 6.0 GRUNDLAGEN (FÜR SIGNATURDATEIEN)

Alle IPv4-Signaturen folgen dem Format: `xxx.xxx.xxx.xxx/yy [Funktion] [Param]`.
- `xxx.xxx.xxx.xxx` ist der Anfang des CIDR-Blocks (die Oktette der ersten IP-Adresse im Block).
- `yy` ist die CIDR-Blockgröße [1-32].
- `[Funktion]` weist das Skript an, was mit der Signatur zu tun ist (wie die Signatur zu behandeln ist).
- `[Param]` steht für alle zusätzlichen Parameter, die für `[Funktion]` erforderlich sein können.

Alle IPv6-Signaturen folgen dem Format: `xxxx:xxxx:xxxx:xxxx::xxxx/yy [Funktion] [Param]`.
- `xxxx:xxxx:xxxx:xxxx::xxxx` ist der Anfang des CIDR-Blocks (die Oktette der ersten IP-Adresse im Block). Sowohl die vollständige als auch die abgekürzte Notation sind zulässig (und jede MUSS den entsprechenden und relevanten Standards für die IPv6-Notation folgen, mit einer Ausnahme: Eine IPv6-Adresse darf in einer Signatur für dieses Skript nie mit einer Abkürzung beginnen, aufgrund der Art und Weise, wie CIDRs vom Skript rekonstruiert werden; zum Beispiel sollte `::1/128` in einer Signatur als `0::1/128` ausgedrückt werden, und `::0/128` als `0::/128`).
- `yy` ist die CIDR-Blockgröße [1-128].
- `[Funktion]` weist das Skript an, was mit der Signatur zu tun ist (wie die Signatur zu behandeln ist).
- `[Param]` steht für alle zusätzlichen Parameter, die für `[Funktion]` erforderlich sein können.

Die Signaturdateien für CIDRAM SOLLTEN Zeilenumbrüche im Unix-Stil verwenden (`%0A` oder `\n`)! Andere Arten von Zeilenumbrüchen (z.B. Windows `%0D%0A` oder `\r\n`, Mac `%0D` oder `\r` usw.) können verwendet werden, sind jedoch NICHT bevorzugt. Zeilenumbrüche, die nicht im Unix-Stil sind, werden vom Skript auf den Unix-Stil normalisiert.

Präzise und korrekte CIDR-Notation ist erforderlich, andernfalls erkennt das Skript die Signaturen NICHT. Zusätzlich MÜSSEN alle CIDR-Signaturen dieses Skripts mit einer IP-Adresse beginnen, deren IP-Nummer sich gleichmäßig durch die durch ihre CIDR-Blockgröße dargestellte Blockteilung teilen lässt (z.B. wenn Sie alle IPs von `10.128.0.0` bis `11.127.255.255` blockieren wollten, würde das Skript `10.128.0.0/8` NICHT erkennen, aber `10.128.0.0/9` und `11.0.0.0/9` zusammen verwendet WÜRDE das Skript erkennen).

Alles in den Signaturdateien, was vom Skript weder als Signatur noch als signaturbezogene Syntax erkannt wird, wird IGNORIERT. Das bedeutet, dass Sie bedenkenlos beliebigen Nicht-Signatur-Inhalt in die Signaturdateien schreiben können, ohne die Funktionalität des Skripts zu beeinträchtigen. Kommentare sind in den Signaturdateien zulässig, und dafür ist keine besondere Formatierung erforderlich. Kommentare mit Rauten („#“) wie in der Shell werden bevorzugt, sind aber nicht erforderlich. Kommentare auf diese Weise zu kennzeichnen hilft IDEs, Kommentare auch visuell als solche zu kennzeichnen.

Die möglichen Werte für `[Funktion]` sind wie folgt:
- Run
- Whitelist
- Greylist
- Deny

Wenn „Run“ verwendet wird und die Signatur ausgelöst wird, führt das Skript (mittels `require_once`) das durch `[Param]` angegebene Skript aus (das Arbeitsverzeichnis sollte das Verzeichnis „/vault/“ des Skripts sein).

*Beispiel: `127.0.0.0/8 Run example.php`*

Das kann nützlich sein, wenn Sie für einige bestimmte IPs und/oder CIDRs eigene PHP-Skripte ausführen möchten.

Wenn „Whitelist“ verwendet wird und die Signatur ausgelöst wird, setzt das Skript alle Erkennungen zurück (falls es welche gab) und bricht die Testfunktion ab. `[Param]` wird ignoriert. Diese Funktion entspricht dem Whitelisting einer bestimmten IP oder CIDR, sodass keine Erkennung stattfindet.

Beispiel: `127.0.0.1/32 Whitelist`

Wenn „Greylist“ verwendet wird und die Signatur ausgelöst wird, setzt das Skript alle Erkennungen zurück (falls es welche gab) und springt zur nächsten Signaturdatei, um die Verarbeitung fortzusetzen. `[Param]` wird ignoriert.

Beispiel: `127.0.0.1/32 Greylist`

Wenn „Deny“ verwendet wird und die Signatur ausgelöst wird, wird der Zugriff auf die geschützte Seite verweigert, vorausgesetzt, es wurde keine Whitelist-Signatur für die angegebene IP-Adresse und/oder CIDR ausgelöst. „Deny“ verwenden Sie, um tatsächlich eine IP-Adresse und/oder CIDR zu blockieren. Wenn eine Signatur ausgelöst wird, die „Deny“ verwendet, wird die Seite „Zugriff verweigert“ generiert und die Anfrage an die geschützte Seite abgebrochen.

Der `[Param]`-Wert, der von „Deny“ akzeptiert und verarbeitet wird, wird auf der Seite „Zugriff verweigert“ verwendet und dem Client/Benutzer als Blockierungsgrund angezeigt. Es kann ein kurzer, einfacher Satz sein, der erklärt, warum Sie sich entschieden haben, diese Blockierregel zu erstellen (alles sollte genügen, sogar ein einfaches „Der Zugriff auf diese Website ist nicht gestattet“), oder eines von einer Reihe von Kurzwörtern, die vom Skript bereitgestellt werden.

Die vorbereiteten Erklärungen haben L10N-Unterstützung und können vom Skript übersetzt werden. Dies geschieht anhand der Sprache, die Sie in der Direktive `lang` der Skript-Konfiguration angeben. Zusätzlich können Sie das Skript anweisen, dies für „Deny“-Signaturen anhand ihres `[Param]`-Werts (wenn Sie diese Kurzwörter verwenden) zu ignorieren, über die in der Skript-Konfiguration angegebenen Direktiven (jedes Kurzwort hat eine entsprechende Direktive, mit der die betreffenden Signaturen entweder verarbeitet oder ignoriert werden). `[Param]`-Werte, die diese Kurzwörter nicht verwenden, haben jedoch keine L10N-Unterstützung und werden daher NICHT vom Skript übersetzt und sind des Weiteren nicht direkt über die Skript-Konfiguration steuerbar.

Die verfügbaren Kurzwörter sind:
- Attacks   ("Angriffe")
- Bogon     ("Bogon-IP")
- Cloud     ("Cloud-Service")
- Generic   ("Generisch")
- Legal     ("Gesetzliche")
- Malware   ("Malware")
- Proxy     ("Proxy-Service")
- Spam      ("Spam Risiko")

Die Übersetzungen für die jeweilige Sprache können in der Datei `/vault/lang/lang.<sprache>.php` eingesehen werden.

#### 6.1 TAGS

##### 6.1.0 SEKTION-TAGS

Wenn Sie Ihre benutzerdefinierten Signaturen in einzelne Sektionen aufteilen möchten, können Sie diese Sektionen gegenüber dem Skript identifizieren, indem Sie unmittelbar nach den Signaturen jeder Sektion einen „Sektions-Tag“ hinzufügen, zusammen mit dem Namen der Signatursektion (siehe Beispiel unten).

```
# Sektion 1.
1.2.3.4/32 Deny Bogon
2.3.4.5/32 Deny Cloud
4.5.6.7/32 Deny Generic
5.6.7.8/32 Deny Spam
6.7.8.9/32 Deny Proxy
Tag: Sektion 1
```

Um das Sektions-Tagging zu unterbrechen und sicherzustellen, dass Tags nicht fälschlicherweise Signatursektionen aus früheren Signaturdateien zugeordnet werden, stellen Sie einfach sicher, dass sich mindestens zwei aufeinanderfolgende Zeilenumbrüche zwischen Ihrem Tag und Ihren früheren Signatursektionen befinden. Alle Signaturen ohne Tag werden standardmäßig als „IPv4“ oder „IPv6“ markiert (je nachdem, welche Arten von Signaturen ausgelöst werden).

```
1.2.3.4/32 Deny Bogon
2.3.4.5/32 Deny Cloud

4.5.6.7/32 Deny Generic
5.6.7.8/32 Deny Spam
Tag: Sektion 1
```

Im obigen Beispiel werden `1.2.3.4/32` und `2.3.4.5/32` als „IPv4“ markiert, wohingegen `4.5.6.7/32` und `5.6.7.8/32` als „Sektion 1“ markiert werden.

Die gleiche Logik kann auch zum Trennen anderer Arten von Tags angewendet werden.

Sektions-Tags können insbesondere beim Debuggen sehr nützlich sein, wenn falsch positive Ergebnisse auftreten, da sie eine Möglichkeit bieten, die genaue Ursache des Problems zu finden. Sie können auch beim Filtern von Protokolleinträgen sehr nützlich sein, wenn Protokolldateien über die Protokollseite des Frontends angezeigt werden (Sektionsnamen sind dort anklickbar und können als Filterkriterien verwendet werden). Wenn für bestimmte Signaturen Sektions-Tags weggelassen werden, verwendet CIDRAM beim Auslösen dieser Signaturen den Namen der Signaturdatei zusammen mit dem Typ der blockierten IP-Adresse (IPv4 oder IPv6) als Fallback, daher sind Sektions-Tags völlig optional. In einigen Fällen können sie jedoch empfehlenswert sein, z.B. wenn Signaturdateien vage benannt sind oder wenn es sonst schwierig wäre, eindeutig zu bestimmen, welche Signaturen eine Anfrage blockiert haben.

##### 6.1.1 ABLAUF-TAGS

Wenn Sie möchten, dass Signaturen nach einiger Zeit ablaufen, können Sie, ähnlich wie bei Sektions-Tags, ein „Ablauf-Tag“ verwenden, um anzugeben, wann Signaturen nicht mehr gültig sind. Ablauf-Tags verwenden das Format `JJJJ.MM.TT` (siehe Beispiel unten).

```
# Sektion 1.
1.2.3.4/32 Deny Generic
2.3.4.5/32 Deny Generic
Expires: 2016.12.31
```

Abgelaufene Signaturen werden nie ausgelöst.

##### 6.1.2 URSPRUNGS-TAGS

Wenn Sie das Herkunftsland für eine bestimmte Signatur angeben möchten, können Sie dies mit einem „Ursprungs-Tag“ tun. Ein Ursprungs-Tag akzeptiert einen „[ISO 3166-1 Alpha-2](https://de.wikipedia.org/wiki/ISO-3166-1-Kodierliste)“-Code, der dem Ursprungsland der Signaturen entspricht, auf die er angewendet wird. Diese Codes müssen in Großbuchstaben geschrieben werden (Kleinbuchstaben werden nicht korrekt dargestellt). Wenn ein Ursprungs-Tag verwendet wird, wird er dem Protokollfeld „Warum blockiert“ für alle Anfragen hinzugefügt, die aufgrund der Signaturen blockiert wurden, auf die das Tag angewendet wurde.

Wenn die optionale Komponente „flags CSS“ installiert ist, werden beim Anzeigen von Protokolldateien im Frontend die durch Ursprungs-Tags hinzugefügten Informationen in die Flaggen der entsprechenden Länder umgewandelt. Diese Information, in Rohform oder als Landesflagge, ist anklickbar, um nach ähnlich gekennzeichneten Protokolleinträgen zu filtern (so können Besucher der Protokollseite effektiv nach Herkunftsland filtern).

Hinweis: Technisch gesehen ist dies keine Form von Geolokalisierung, da keine spezifischen Informationen zu eingehenden IPs abgefragt werden; stattdessen können wir lediglich ein Herkunftsland für alle Anfragen angeben, die durch bestimmte Signaturen blockiert werden. Innerhalb derselben Signatursektion sind mehrere Ursprungs-Tags zulässig.

Hypothetisches Beispiel:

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

Alle Tags können zusammen verwendet werden, und alle Tags sind optional (siehe Beispiel unten).

```
# Beispiel Sektion.
1.2.3.4/32 Deny Generic
Origin: US
Tag: Beispiel Sektion
Expires: 2016.12.31
```

##### 6.1.3 ABWERTUNGS-TAGS

Wenn eine große Anzahl von Signaturdateien installiert und aktiv verwendet wird, können Installationen sehr komplex werden, und es kann Signaturen geben, die sich überlappen. Um in diesen Fällen zu verhindern, dass bei Blockereignissen mehrere überlappende Signaturen ausgelöst werden, können Abwertungs-Tags verwendet werden, um bestimmte Signatursektionen zurückzustellen, wenn eine andere bestimmte Signaturdatei installiert ist und aktiv verwendet wird. Dies kann nützlich sein, wenn einige Signaturen häufiger aktualisiert werden als andere, um die seltener aktualisierten Signaturen zugunsten der häufiger aktualisierten zurückzustellen.

Abwertungs-Tags werden ähnlich wie andere Arten von Tags verwendet. Der Wert des Tags sollte mit einer installierten und aktiv verwendeten Signaturdatei übereinstimmen, auf die zurückgestellt werden soll.

Beispiel:

```
1.2.3.4/32 Deny Generic
Origin: AA
2.3.4.5/32 Deny Generic
Origin: BB
Defers to: preferred_signatures.dat
```

##### 6.1.4 PROFIL-TAGS

Profil-Tags bieten eine Möglichkeit zusätzliche Informationen auf der IP-Testseite anzuzeigen, und können von Modulen und Hilfsregeln für ein komplexeres Verhalten und eine genauere Entscheidungsfindung genutzt werden.

Profil-Tags werden ähnlich wie andere Arten von Tags verwendet. Die Werte von Profil-Tags können als Bedingung für Module und Hilfsregeln verwendet werden. Profil-Tags können mehrere Werte bereitstellen, indem diese Werte durch ein Semikolon getrennt werden. Der Endbenutzer sieht die Werte von Profil-Tags nie.

Beispiel:

```
1.2.3.4/32 Deny Generic
2.3.4.5/32 Deny Generic
Profile: Example;Just some generic stuff;Foo;Bar
Origin: BB
```

##### 6.1.5 DATUMSBEREICHE FÜR EINZELNE SIGNATUREN

Ablauf-Tags gelten für eine ganze Signatursektion. Um eine einzelne Signatur auf einen Datumsbereich zu beschränken, fügen Sie am Ende der Signaturzeile `from`, `until` oder beides hinzu.

```
# Aktiv ab Beginn des 1. Januar 2027.
1.2.3.4/32 Deny Generic from 2027.01.01

# Aktiv bis zum Beginn des 1. Februar 2027.
2.3.4.5/32 Deny Generic until 2027.02.01

# Nur im Januar 2027 aktiv.
4.5.6.7/32 Deny Generic from 2027.01.01 until 2027.02.01
```

- Datumsangaben müssen das Format `JJJJ.MM.TT` oder `JJJJ-MM-TT` verwenden.
- Eine Signatur wird um 00:00 Uhr an ihrem `from`-Datum aktiv und ist ab 00:00 Uhr an ihrem `until`-Datum nicht mehr aktiv (das `until`-Datum selbst ist nicht eingeschlossen). Die Zeitzone wird durch die Konfigurationsdirektive `general➡timezone` festgelegt.
- Wenn beide verwendet werden, muss `from` vor `until` stehen. In umgekehrter Reihenfolge wird `until` nicht als Datumsbegrenzung erkannt und bleibt Teil des `[Param]`-Werts.
- Datumsbegrenzungen funktionieren ab CIDRAM v4.2.4 mit und ohne `[Param]`-Wert (z.B. `1.2.3.4/32 Whitelist until 2027.02.01`). In früheren Versionen werden sie bei Signaturen ohne `[Param]`-Wert ignoriert, sodass eine datierte `Whitelist`- oder `Greylist`-Signatur immer aktiv ist. Fügen Sie bei diesen Versionen ein beliebiges Wort als `[Param]`-Wert hinzu (z.B. `1.2.3.4/32 Whitelist Temporary until 2027.02.01`).

Auch Hilfsregeln unterstützen Datumsbegrenzungen (siehe [Start- und Ablaufdatum von Hilfsregeln](#user-content-AUX_DATES)).

#### 6.2 YAML

##### 6.2.0 YAML GRUNDLAGEN

Eine vereinfachte Form von YAML-Markup kann in Signaturdateien verwendet werden, um Verhalten und Einstellungen speziell für einzelne Signatursektionen zu definieren. Dies kann nützlich sein, wenn Sie den Wert Ihrer Konfigurationsdirektiven anhand einzelner Signaturen und Signatursektionen variieren möchten (beispielsweise wenn Sie für Benutzer, die durch eine bestimmte Signatur blockiert werden, eine E-Mail-Adresse für Support-Tickets angeben möchten, nicht aber für Benutzer, die durch andere Signaturen blockiert werden; wenn bestimmte Signaturen eine Seitenumleitung auslösen sollen; wenn Sie eine Signatursektion für die Verwendung mit hCaptcha freischalten möchten; wenn Sie blockierte Zugriffsversuche anhand einzelner Signaturen und/oder Signatursektionen in separate Dateien protokollieren möchten).

Die Verwendung von YAML-Markup in den Signaturdateien ist völlig optional (d.h. Sie können YAML-Markup verwenden, wenn Sie dies möchten, sind aber nicht dazu verpflichtet) und kann die meisten (aber nicht alle) Konfigurationsdirektiven nutzen.

*Hinweis: Die YAML-Markup-Implementierung in CIDRAM ist sehr einfach und sehr begrenzt; sie ist darauf ausgelegt, die speziell für CIDRAM geltenden Anforderungen zu erfüllen, und zwar so, dass sie mit YAML-Markup vertraut wirkt, folgt aber nicht den offiziellen Spezifikationen (und verhält sich daher nicht in gleicher Weise wie gründlichere Implementierungen anderswo und ist möglicherweise nicht für andere Projekte geeignet).*

In CIDRAM werden YAML-Markup-Segmente durch drei Bindestriche („---“) gegenüber dem Skript identifiziert und enden zusammen mit den Signatursektionen, in denen sie enthalten sind, bei einem doppelten Zeilenumbruch. Ein typisches YAML-Markup-Segment innerhalb einer Signatursektion besteht aus drei Bindestrichen in einer Zeile unmittelbar nach der Liste der CIDRs und aller Tags, gefolgt von einer zweidimensionalen Liste von Schlüssel-Wert-Paaren (erste Dimension: Kategorien von Konfigurationsdirektiven; zweite Dimension: Konfigurationsdirektiven), die angibt, welche Konfigurationsdirektiven (und auf welche Werte) geändert werden sollen, wenn eine Signatur innerhalb dieser Signatursektion ausgelöst wird (siehe die folgenden Beispiele).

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

#### 6.3 ZUSATZINFORMATION

##### 6.3.0 IGNORIEREN VON SIGNATUR-SEKTIONEN

Wenn Sie möchten, dass CIDRAM bestimmte Sektionen innerhalb beliebiger Signaturdateien vollständig ignoriert, können Sie dies mit der Datei `ignore.dat` festlegen. Schreiben Sie `Ignore` in eine neue Zeile, gefolgt von einem Leerzeichen, gefolgt vom Namen der Sektion, die CIDRAM ignorieren soll (siehe Beispiel unten).

```
Ignore Sektion 1
```

Dies kann auch über die Schnittstelle erreicht werden, die auf der Seite „Sektionsliste“ des CIDRAM-Frontends bereitgestellt wird.

##### 6.3.1 HILFSREGELN

Wenn Sie das Schreiben eigener benutzerdefinierter Signaturdateien oder Module für zu kompliziert halten, könnte die Verwendung der unter „Hilfsregeln“ im CIDRAM-Frontend bereitgestellten Schnittstelle eine Hilfe sein. Indem Sie die entsprechenden Optionen auswählen und Details zu bestimmten Arten von Anfragen angeben, können Sie CIDRAM anweisen, wie auf diese Anfragen zu reagieren ist. „Hilfsregeln“ werden ausgeführt, nachdem alle Signaturdateien und Module bereits ausgeführt wurden.

###### 6.3.1.1 BEDINGUNGEN VON HILFSREGELN

Jede Hilfsregel kann Werte einer Anfrage prüfen, wie z.B. die IP-Adresse, den Benutzeragenten, die URI, die Anzahl der Signaturen oder den Blockierungsgrund. Wählen Sie für jede Bedingung eine Vergleichsmethode und geben Sie einen oder mehrere Werte ein. Eine Bedingung kann auch umgekehrt werden, indem Sie die Option „nicht gleich“ (≠) anstelle der Option „gleich“ (=) wählen (bei anderen Vergleichsmethoden werden diese möglicherweise als ≇ und ≅ oder als ≉ und ≈ angezeigt). In den Daten der Hilfsregeln stehen diese unter `But not if matches` bzw. `If matches`.

Die folgenden Vergleichsmethoden stehen zur Verfügung:

- **Direkter String-Vergleich** vergleicht den Wert der Bedingung direkt mit dem angegebenen Wert. Numerische Vergleiche werden ebenfalls unterstützt, wenn der angegebene Wert mit `>`, `>=`, `<` oder `<=`, gefolgt von einer Zahl, beginnt. Beispiele sind `>1000`, `>=100`, `<10` und `<=1`. Direkte und numerische Vergleiche sind für Werte wie `SignatureCount` und `Infractions` nützlich.
- **Wildcards im Windows-Stil** verwenden `*`, um null oder mehr Zeichen zu entsprechen. Zum Beispiel entspricht `Mozilla*Firefox*` Benutzeragenten, die sowohl die Kennung Mozilla als auch Firefox enthalten. Der Vergleich berücksichtigt die Groß- und Kleinschreibung und gilt für den gesamten Wert. Diese Methode verwendet weder `?` noch andere Wildcard-Zeichen.
- **Reguläre Ausdrücke** verwenden PHP/PCRE-Muster. Das Muster muss Begrenzungszeichen enthalten und kann Flags enthalten, z.B. `/^Cloud service.*$/i`. Erfassungsgruppen können im Regelnamen oder im detaillierten Blockierungsgrund mit Rückverweisen wie `\1` verwendet werden.
- **Automatisch erkennen** erkennt die Syntax regulärer Ausdrücke, wenn der angegebene Wert die Form eines gültigen Musters mit Begrenzungszeichen hat. Andernfalls werden Wildcards im Windows-Stil verwendet, wenn der Wert `*` enthält, oder ein direkter bzw. numerischer Vergleich, wenn dies nicht der Fall ist. Verwenden Sie diese Methode, wenn die Werte einer Regel wahrscheinlich unterschiedliche Formate erfordern, oder wählen Sie eine Methode ausdrücklich aus, wenn ein vorhersehbarer, eindeutiger Vergleich wichtig ist.

Die Vergleichsfelder verwenden **Warum blockiert** und **Warum blockiert (detailliert)** für unterschiedliche Arten von Informationen:

- **Warum blockiert** ist der kurze, kumulative Grund, der in den Protokollen erfasst wird. Er kann den Kurznamen des Grunds, Herkunfts- oder Anbieterdaten und Angaben zur Position der Signatur enthalten. Zum Beispiel: `Cloud service ("UK-2 Limited", L19762:F0, [AE])`.
- **Warum blockiert (detailliert)** ist die längere Nachricht, die dem Benutzer die Blockierung erklären soll. Sie kann Fließtext oder HTML enthalten und sich je nach Sprache oder Signatur unterscheiden.

Um beispielsweise dem Präfix `Cloud service` des detaillierten Grunds zu entsprechen, wählen Sie **Wildcards im Windows-Stil** und geben Sie `Cloud service*` ein. Um dem kurzen Grund nur anhand des exakten Texts zu entsprechen, wählen Sie **Direkter String-Vergleich** und geben Sie den vollständigen kurzen Grund ohne das abschließende `!` ein, da die Oberfläche dieses Satzzeichen außerhalb des gespeicherten Feldwerts anhängen kann.

Die Vergleichslogik bestimmt, ob eine Regel ausgelöst wird:

- **Any** löst aus, wenn mindestens eine `If matches`-Bedingung zutrifft. Zutreffende `But not if matches`-Bedingungen schließen die Regel aus.
- **All** erfordert, dass jede `If matches`-Bedingung zutrifft und keine `But not if matches`-Bedingung zutrifft.

Eine Regel ohne `If matches`-Bedingungen und nur mit `But not if matches`-Bedingungen kann mit der Logik **All** auch als Ausschlussregel dienen: Sie wird ausgelöst, wenn keine der ausgeschlossenen Bedingungen zutrifft.

Die folgenden Daten einer Hilfsregel erfassen zum Beispiel eine Anfrage mit hoher Signaturanzahl von einem nicht strikten Profil und blockieren sie:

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

Die Regel kombiniert eine Profilbedingung mit der numerischen Bedingung `>=3` für die Signaturanzahl. Da sie die Logik **All** verwendet, müssen beide Bedingungen zutreffen.

###### 6.3.1.2 <a name="AUX_DATES"></a>START- UND ABLAUFDATUM VON HILFSREGELN

Eine Hilfsregel kann optional ein Startdatum, ein Ablaufdatum oder beides erhalten. Auf der Seite „Hilfsregeln“ sind dies die Felder dafür, wann die Regel beginnen und wann sie ablaufen soll. In den Daten der Hilfsregeln heißen sie `From` und `Expiry`:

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

Wie bei den Datumsbegrenzungen für Signaturen ist das Format `JJJJ.MM.TT` oder `JJJJ-MM-TT`, und die Regel ist vom Beginn des `From`-Datums bis zum Beginn des `Expiry`-Datums aktiv.

*`Method` legt die Vergleichsmethode fest: `RegEx` für reguläre Ausdrücke, `WinEx` für Wildcards im Windows-Stil oder `Auto` für die automatische Erkennung. Wird die Angabe weggelassen, wird der direkte String-Vergleich verwendet.*

###### 6.3.1.3 ERFASSUNGSGRUPPEN UND RÜCKVERWEISE

Von einem regulären Ausdruck erfasster Text kann in den Regelnamen (der zum kurzen Grund wird) und in den detaillierten Blockierungsgrund eingefügt werden. Verwenden Sie `\1` für die erste Erfassungsgruppe, `\2` für die zweite und so weiter.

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

Bei einer Anfrage mit dem Benutzeragenten `Mozilla EvilBot/2.1` lautet der kurze Grund `Unwanted agent EvilBot` und der detaillierte Grund `Requests from EvilBot (version 2.1) aren't permitted.`.

Welche Bedingung den erfassten Text liefert, hängt von der Vergleichslogik ab:

- **Any**: Die erste zutreffende Bedingung liefert den erfassten Text.
- **All**: Nur die zuletzt ausgewertete Bedingung liefert den erfassten Text. CIDRAM wertet Bedingungen in einer eigenen, festen Reihenfolge aus, nicht in der Reihenfolge, in der sie in der Regel stehen (z.B. wird die Query vor dem Referrer ausgewertet, und dieser vor dem Benutzeragenten). Ist die zuletzt ausgewertete Bedingung kein regulärer Ausdruck mit Erfassungsgruppen, werden die Rückverweise nicht ersetzt.

Erfasster Text stammt aus der Anfrage und kann daher vom Absender der Anfrage frei gewählt werden. Ab CIDRAM v4.2.4 werden HTML-Sonderzeichen im erfassten Text maskiert (sie können daher in den Protokollen als Entitäten wie `&lt;` erscheinen). Frühere Versionen fügen erfassten Text unverändert ein, auch in die Seite, die blockierten Benutzern angezeigt wird. In beiden Fällen ist es am besten, Erfassungsgruppen auf die erwarteten Zeichen zu beschränken (z.B. `[0-9.]+`), anstatt alles zu erfassen (z.B. `.+`).

###### 6.3.1.4 <a name="AUX_EMAIL"></a>E-MAIL-BENACHRICHTIGUNGEN

Eine Hilfsregel kann Ihnen eine E-Mail senden, wenn sie ausgelöst wird.

1. Installieren Sie die Komponente PHPMailer über die Aktualisierungsseite des Frontends und füllen Sie deren Konfigurationsdirektiven aus.
2. Füllen Sie sowohl `general➡email_notification_address` als auch `general➡email_notification_name` aus. Ist eine der beiden leer, werden keine Benachrichtigungen erzeugt.
3. Aktivieren Sie auf der Seite „Hilfsregeln“ für die Regel die Option **Auslöserbenachrichtigung an die konfigurierte E-Mail-Benachrichtigungsadresse senden**. In den Daten der Hilfsregeln entspricht dies `Email: true`.
4. Lassen Sie die Phase **Verarbeiten der Warteschlange für E-Mail-Auslösung-Benachrichtigungen** unter `general➡stages` aktiviert.

Die Direktive `general➡email_notification_when` bestimmt, wann Benachrichtigungen gesendet werden:

Wert | Verhalten
:--|:--
`Immediately` | Für jede Anfrage, die eine Benachrichtigung auslöst, wird eine E-Mail gesendet.
`After24Hours` | Benachrichtigungen werden in eine Warteschlange gestellt und gebündelt von der ersten Anfrage gesendet, die mindestens 24 Stunden nach dem vorherigen Versand verarbeitet wird.
`ManuallyOnly` | Benachrichtigungen verbleiben in der Warteschlange, bis der Versand manuell ausgelöst wird.

*Warnung: `Immediately` hat keine Begrenzung. Eine Regel, die häufig zutrifft, kann sehr viele E-Mails erzeugen. Verwenden Sie diesen Wert nur für Regeln, die voraussichtlich selten zutreffen.*

Jede Benachrichtigung enthält Angaben zur Anfrage, einschließlich der vollständigen IP-Adresse, auch wenn die Pseudonymisierung von IP-Adressen aktiviert ist.

**Benachrichtigungen in der Warteschlange manuell versenden.** Die Benachrichtigungen in der Warteschlange können auch aus Ihrem eigenen PHP-Skript versendet werden, beispielsweise über Cron. Dies funktioniert sowohl mit `After24Hours` als auch mit `ManuallyOnly`.

```PHP
<?php
require_once '/path/to/the/vault/directory/loader.php';
$CIDRAM = new \CIDRAM\CIDRAM\Core();
$CIDRAM->initialiseCache();
$CIDRAM->manuallyTrigger();
```

Vor CIDRAM v4.2.4 muss `initialiseCache` vor `manuallyTrigger` aufgerufen werden (spätere Versionen erledigen dies automatisch). Befindet sich Ihre Konfigurations- oder Cache-Datei nicht am Standardort (z.B. wenn Sie für jede Domain eine eigene Konfigurationsdatei verwenden), übergeben Sie deren Pfade an den Konstruktor: `new \CIDRAM\CIDRAM\Core($ConfigurationPath, $CachePath)`.

Bei `ManuallyOnly` wird die Warteschlange verworfen, wenn sieben Tage lang keine neue Benachrichtigung hinzugefügt wird. Planen Sie das Skript daher so ein, dass es häufiger ausgeführt wird (z.B. täglich):

```
0 6 * * * php /path/to/your/send-notifications.php
```

###### 6.3.1.5 WEBHOOKS

Ein Webhook ist eine URL, an die CIDRAM Daten sendet, wenn eine Regel ausgelöst wird. Damit kann andere Software über das Ereignis informiert werden. Verwenden Sie auf der Seite „Hilfsregeln“ die Option **Webhook hinzufügen**. In den Daten der Hilfsregeln:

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

- CIDRAM sendet eine `POST`-Anfrage mit Informationen zur Anfrage, wie z.B. `ID`, `DateTime`, `IPAddr`, `UA`, `rURI`, `SignatureCount` und `WhyReason`.
- Platzhalter wie `{IPAddr}` oder `{UA}` in der URL werden durch die entsprechenden Werte ersetzt (URL-kodiert).
- Webhooks werden unabhängig davon angewendet, ob die Anfrage blockiert wird.
- Die Phase **Webhooks ausführen** muss unter `general➡stages` aktiviert sein (standardmäßig ist sie aktiviert).
- Webhooks werden während der Verarbeitung der Anfrage des Besuchers aufgerufen, sodass ein langsamer Endpunkt die Antwort verzögert. Das Standardzeitlimit wird durch `general➡default_timeout` festgelegt.
- Die gesendeten Daten enthalten die vollständige IP-Adresse des Besuchers, auch wenn die Pseudonymisierung von IP-Adressen aktiviert ist. Senden Sie sie nur an Endpunkte, denen Sie vertrauen, vorzugsweise über HTTPS, und berücksichtigen Sie Ihre Datenschutzpflichten.

Auch Signatur-Sektionen können über [YAML](#user-content-SECTION6) einen Webhook definieren:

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

`Params` fügt den gesendeten Daten zusätzliche Felder hinzu, und Platzhalter in deren Werten werden durch die entsprechenden Werte ersetzt. Dies erfordert CIDRAM v4.2.4 oder höher (in früheren Versionen führt die Verwendung zu einem fatalen Fehler).

##### 6.3.2 SPEICHERN UND AKTIVIEREN BENUTZERDEFINIERTER SIGNATURDATEIEN

Für CIDRAM v2 und ältere Versionen finden Sie im Vault zwei Dateien: `ipv4_custom.dat.RenameMe` und `ipv6_custom.dat.RenameMe`. Sie können benutzerdefinierte Signaturen in diesen Dateien speichern oder, falls Sie dies bevorzugen, neue Dateien für Ihre benutzerdefinierten Signaturen erstellen und diese beliebig benennen. Bei CIDRAM v2 und früheren müssen benutzerdefinierte Signaturdateien im Stammverzeichnis des Vault gespeichert werden.

Für CIDRAM v3 und höher gibt es keine vordefinierten Dateien für benutzerdefinierte Signaturen, aber Sie können ebenso neue Dateien für Ihre benutzerdefinierten Signaturen erstellen und diese beliebig benennen. Bei CIDRAM v3 und höher müssen benutzerdefinierte Signaturdateien im vorbereiteten Verzeichnis „signatures“ Ihrer CIDRAM-Installation gespeichert werden.

Um benutzerdefinierte Signaturdateien zu „aktivieren“, müssen diese in den Konfigurationsdirektiven „ipv4“ oder „ipv6“ Ihrer Konfigurationsdatei referenziert werden (je nachdem, ob die benutzerdefinierten Signaturdateien für IPv4 oder IPv6 Signaturen vorgesehen sind).

Bei CIDRAM v2 und früheren befinden sich „ipv4“ und „ipv6“ unter der Konfigurationskategorie „signatures“.

Bei CIDRAM v3 und höher befinden sich „ipv4“ und „ipv6“ unter der Konfigurationskategorie „components“.

#### 6.4 <a name="MODULE_BASICS"></a>GRUNDLAGEN (FÜR MODULE)

Module können verwendet werden, um die Funktionalität von CIDRAM zu erweitern, zusätzliche Aufgaben auszuführen oder zusätzliche Logik zu verarbeiten.

Da Module als PHP-Dateien geschrieben werden, können Sie Ihre Module beliebig strukturieren und Ihre Modul-Signaturen nach Belieben schreiben (im Rahmen dessen, was PHP zulässt), wenn Sie mit der CIDRAM-Codebasis ausreichend vertraut sind.

*Hinweis: Wenn Sie mit PHP nicht vertraut sind, wird vom Schreiben eigener Module abgeraten.*

CIDRAM stellt einige Funktionen für Module bereit, die es einfacher machen sollen, eigene Module zu schreiben. Informationen zu dieser Funktionalität finden Sie im Folgenden.

#### 6.5 MODUL-FUNKTIONALITÄT

##### 6.5.0 "$this->trigger"

Modul-Signaturen werden typischerweise mit `$this->trigger` geschrieben. In den meisten Fällen ist diese Schließung für das Schreiben von Modulen wichtiger als alles andere.

`$this->trigger` akzeptiert 4 Parameter: `$Condition`, `$ReasonShort`, `$ReasonLong` (optional), und `$DefineOptions` (optional).

Der Wahrheitswert von `$Condition` wird ausgewertet, und wenn er wahr/true ist, wird die Signatur „ausgelöst“. Wenn er falsch/false ist, wird die Signatur *nicht* „ausgelöst“. `$Condition` enthält typischerweise PHP-Code, der eine Bedingung auswertet, die dazu führen soll, dass eine Anfrage blockiert wird.

`$ReasonShort` wird im Feld „Warum blockiert“ angegeben, wenn die Signatur „ausgelöst“ wird.

`$ReasonLong` ist eine optionale Nachricht, die dem Benutzer/Client angezeigt wird, wenn er blockiert wird, um zu erklären, warum. Bei leerem Wert wird „Zugriff verweigert“ angezeigt.

`$DefineOptions` ist ein optionales Array mit Schlüssel/Wert-Paaren, mit denen Konfigurationsoptionen definiert werden, die für die jeweilige Anfrage gelten. Konfigurationsoptionen werden angewendet, wenn die Signatur „ausgelöst“ wird.

`$this->trigger` gibt wahr/true zurück, wenn die Signatur „ausgelöst“ wird, und falsch/false, wenn nicht.

##### 6.5.1 "$this->bypass"

Signatur-Bypasses werden normalerweise mit `$this->bypass` geschrieben.

`$this->bypass` akzeptiert 3 Parameter: `$Condition`, `$ReasonShort`, und `$DefineOptions` (optional).

Der Wahrheitswert von `$Condition` wird ausgewertet, und wenn er wahr/true ist, wird der Bypass „ausgelöst“. Wenn er falsch/false ist, wird der Bypass *nicht* „ausgelöst“. `$Condition` enthält typischerweise PHP-Code, der eine Bedingung auswertet, die dazu führen soll, dass eine Anfrage *nicht* blockiert wird.

`$ReasonShort` wird im Feld „Warum blockiert“ angegeben, wenn der Bypass „ausgelöst“ wird.

`$DefineOptions` ist ein optionales Array mit Schlüssel/Wert-Paaren, mit denen Konfigurationsoptionen definiert werden, die für die jeweilige Anfrage gelten. Konfigurationsoptionen werden angewendet, wenn der Bypass „ausgelöst“ wird.

`$this->bypass` gibt wahr/true zurück, wenn der Bypass „ausgelöst“ wird, und falsch/false, wenn nicht.

##### 6.5.2 "$this->dnsReverse"

Dies kann verwendet werden, um den Hostnamen einer IP-Adresse abzurufen. Wenn Sie ein Modul zum Blockieren von Hostnamen erstellen möchten, könnte diese Methode nützlich sein.

Beispiel:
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

#### 6.6 MODUL VARIABLEN

Module werden in ihrer eigenen Umgebung ausgeführt, und alle Variablen, die von einem Modul definiert werden, sind für andere Module oder das übergeordnete Skript nicht zugänglich, es sei denn, sie sind im Array `$CIDRAM` gespeichert. Alles andere wird gelöscht, nachdem die Modulausführung abgeschlossen ist.

Im Folgenden finden Sie einige allgemeine Variablen, die für Ihr Modul nützlich sein könnten:

Variable | Beschreibung
----|----
`$this->BlockInfo['DateTime']` | Das aktuelle Datum und die Uhrzeit.
`$this->BlockInfo['IPAddr']` | IP-Adresse für die aktuelle Anfrage.
`$this->BlockInfo['IPAddrResolved']` | Wenn die IP-Adresse der aktuellen Anfrage eine 6to4-, Teredo- oder ISATAP-Adresse ist, wird diese Adresse in ihr IPv4-Äquivalent aufgelöst. Andernfalls ist es die IP-Adresse der aktuellen Anfrage.
`$this->BlockInfo['ScriptIdent']` | CIDRAM-Skriptversion.
`$this->BlockInfo['Query']` | Die Abfrage (Query) der aktuellen Anfrage.
`$this->BlockInfo['Referrer']` | Der Referrer der aktuellen Anfrage (falls vorhanden).
`$this->BlockInfo['UA']` | Der Benutzeragent (User Agent) der aktuellen Anfrage.
`$this->BlockInfo['UALC']` | Der Benutzeragent (User Agent) der aktuellen Anfrage (in Kleinbuchstaben).
`$this->BlockInfo['ReasonMessage']` | Die Nachricht, die dem Benutzer/Client bei einer Blockierung für die aktuelle Anfrage angezeigt wird.
`$this->BlockInfo['SignatureCount']` | Die Anzahl der Signaturen, die für die aktuelle Anfrage ausgelöst wurden.
`$this->BlockInfo['Signatures']` | Referenzinformationen zu allen Signaturen, die für die aktuelle Anfrage ausgelöst wurden.
`$this->BlockInfo['WhyReason']` | Referenzinformationen zu allen Signaturen, die für die aktuelle Anfrage ausgelöst wurden.
`$this->BlockInfo['Request_Method']` | Die Anfragemethode der aktuellen Anfrage.
`$this->BlockInfo['Protocol']` | Das Protokoll der aktuellen Anfrage.

#### 6.7 <a name="REPORTING"></a>MELDEN VON IP-ADRESSEN

Module können IP-Adressen melden und „Report-Handler“ registrieren, die entscheiden, was mit diesen Meldungen geschieht (z.B. das Senden an einen externen Dienst).

##### 6.7.0 EINE MELDUNG ÜBERMITTELN

`$this->Reporter->report` akzeptiert 3 Parameter: `$Categories` (eine Ganzzahl oder ein Array von Ganzzahlen), `$Comments` (eine Zeichenkette oder ein Array von Zeichenketten) und `$IP` (die zu meldende IP-Adresse). Die Kategorienummern entsprechen den [Meldekategorien von AbuseIPDB](https://www.abuseipdb.com/categories).

Meldungen zur selben IP-Adresse werden während einer Anfrage zusammengefasst.

##### 6.7.1 EINEN REPORT-HANDLER REGISTRIEREN

`$this->Reporter->addHandler` akzeptiert ein `callable`, das 2 Parameter erhält:

- `array $Report`, mit `Categories` (ein Array von Kategorienummern), `Comments` (eine einzelne Zeichenkette, die mit `Automated report` sowie Datum und Uhrzeit beginnt) und `IP`.
- `string $DateTime`, der Zeitpunkt der Meldung im Format ISO 8601.

Dieses Beispielmodul blockiert Anfragen nach einer bestimmten Datei, meldet sie und schreibt jede Meldung in eine Datei:

```PHP
<?php
$this->Reporter->addHandler(function (array $Report, string $DateTime) {
    \file_put_contents($this->Vault . 'my-reports.log', $Report['IP'] . ' ' . $Report['Comments'] . "\n", \FILE_APPEND);
});

if ($this->trigger(\strpos($this->BlockInfo['rURI'], '/secret.sql') !== false, 'Probe')) {
    $this->Reporter->report([15, 21], ['Probe for SQL dumps detected.'], $this->BlockInfo['IPAddr']);
}
```

##### 6.7.2 WANN HANDLER AUFGERUFEN WERDEN

Handler werden einmal für jede gemeldete IP-Adresse aufgerufen, nachdem die Ausführung der Module und Hilfsregeln abgeschlossen ist. Beachten Sie:

- Eine Meldung wird nur an Handler weitergegeben, wenn sie mindestens eine Kategorie und mindestens einen Kommentar enthält.
- Für Anfragen auf der Whitelist, bei Unterdrückung der Berichte durch eine Hilfsregel oder bei deaktivierter Phase **Berichterstattung ausführen** werden keine Handler aufgerufen.
- Ist kein Handler registriert, werden Meldungen nirgendwohin gesendet. Ist `logging➡report_log` gesetzt, werden Meldungen mit Kommentaren dennoch protokolliert (als fehlgeschlagen markiert).

#### 6.8 <a name="READING_IP_TRACKING"></a>IP-TRACKING-DATEN AUS ANDEREM PHP-CODE LESEN

Anderer PHP-Code kann die IP-Tracking-Daten von CIDRAM über dessen Cache lesen (CIDRAM v4+):

```PHP
<?php
require_once '/path/to/the/vault/directory/loader.php';
$CIDRAM = new \CIDRAM\CIDRAM\Core();
$CIDRAM->initialiseCache();

// Die Anzahl der Verstöße einer IP-Adresse, oder false, wenn sie nicht verfolgt wird.
$Infractions = $CIDRAM->Cache->getEntry('Tracking-192.0.2.1');

// Alle verfolgten IP-Adressen.
$Entries = $CIDRAM->Cache->getAllEntriesWhere('~^Tracking-(?!.*-MinimumTime$)(.+)$~', '\1');
foreach ($Entries as $IPAddr => $Entry) {
    echo $IPAddr . ': ' . $Entry['Data'] . ' infractions, expires ' . date('c', $Entry['Time']) . "\n";
}
```

Eine IP-Adresse wird gesperrt, wenn die Anzahl ihrer Verstöße `signatures➡infraction_limit` erreicht. Befindet sich Ihre Konfigurations- oder Cache-Datei nicht am Standardort, übergeben Sie deren Pfade an den Konstruktor, wie bei den [E-Mail-Benachrichtigungen](#user-content-AUX_EMAIL) beschrieben.

---


### 7. <a name="SECTION7"></a>BEKANNTE KOMPATIBILITÄTSPROBLEME

Die folgenden Pakete und Produkte haben sich als inkompatibel mit CIDRAM erwiesen:
- __[Endurance Page Cache](https://github.com/CIDRAM/CIDRAM/issues/52)__
- __[Mix.com](https://github.com/CIDRAM/CIDRAM/issues/80)__

Es wurden Module bereitgestellt, um sicherzustellen, dass die folgenden Pakete und Produkte mit CIDRAM kompatibel sind:
- __[BunnyCDN](https://github.com/CIDRAM/CIDRAM/issues/56)__
- __[Quic cloud](https://wordpress.org/support/topic/quic-dot-cloud-requires-all-ips-allowed/)__

*Siehe auch: [Kompatibilitätstabellen](https://maikuolan.github.io/Compatibility-Charts/).*

---


### 8. <a name="SECTION8"></a>HÄUFIG GESTELLTE FRAGEN (FAQ)

- [Kann CIDRAM ganze Länder blockieren?](#user-content-BLOCK_ENTIRE_COUNTRIES)
- [Wie häufig werden Signaturen aktualisiert?](#user-content-SIGNATURE_UPDATE_FREQUENCY)
- [Ich bin bei der Verwendung von CIDRAM auf ein Problem gestoßen und weiß nicht, was ich tun soll! Bitte helfen Sie!](#user-content-ENCOUNTERED_PROBLEM_WHAT_TO_DO)
- [CIDRAM hat mich von einer Website blockiert, die ich besuchen möchte! Bitte helfen Sie!](#user-content-BLOCKED_WHAT_TO_DO)
- [Ich habe mich selbst blockiert oder bin aus meiner eigenen CIDRAM-Installation ausgesperrt! Wie kann ich das beheben?](#user-content-RECOVERY)
- [Ich möchte CIDRAM v2~v4 mit einer PHP-Version älter als 7.2 verwenden; Können Sie helfen?](#user-content-MINIMUM_PHP_VERSION_V3)
- [Kann ich eine einzige CIDRAM-Installation verwenden, um mehrere Domains zu schützen?](#user-content-PROTECT_MULTIPLE_DOMAINS)
- [Ich möchte dies nicht selbst installieren und einrichten; Kann ich Sie bezahlen, damit Sie alles für mich erledigen?](#user-content-PAY_YOU_TO_DO_IT)
- [Kann ich Sie oder einen der Entwickler dieses Projektes für private Arbeit einstellen?](#user-content-HIRE_FOR_PRIVATE_WORK)
- [Ich brauche spezielle Modifikationen, Anpassungen usw.; Können Sie helfen?](#user-content-SPECIALIST_MODIFICATIONS)
- [Ich bin ein Entwickler, Website-Designer oder Programmierer. Kann ich die Arbeit an diesem Projekt annehmen oder anbieten?](#user-content-ACCEPT_OR_OFFER_WORK)
- [Ich möchte zum Projekt beitragen; Kann ich das tun?](#user-content-WANT_TO_CONTRIBUTE)
- [Kann ich cron verwenden, um automatisch zu aktualisieren?](#user-content-CRON_TO_UPDATE_AUTOMATICALLY)
- [Was sind „Verstöße“?](#user-content-WHAT_ARE_INFRACTIONS)
- [Kann CIDRAM Hostnamen blockieren?](#user-content-BLOCK_HOSTNAMES)
- [Was kann ich für „default_dns“ verwenden?](#user-content-WHAT_CAN_I_USE_FOR_DEFAULT_DNS)
- [Kann ich CIDRAM verwenden, um andere Dinge als Websites zu schützen (z.B. E-Mail-Server, FTP, SSH, IRC usw.)?](#user-content-PROTECT_OTHER_THINGS)
- [Werden Probleme auftreten, wenn ich CIDRAM gleichzeitig mit CDNs oder Caching-Diensten verwende?](#user-content-CDN_CACHING_PROBLEMS)
- [Wird CIDRAM meine Website vor DDoS-Angriffen schützen?](#user-content-DDOS_ATTACKS)
- [Wenn ich Module oder Signaturdateien über die Aktualisierungsseite aktiviere oder deaktiviere, werden sie in der Konfiguration alphanumerisch sortiert. Kann ich die Art der Sortierung ändern?](#user-content-CHANGE_COMPONENT_SORT_ORDER)
- [Was ist ein „PDO DSN“? Wie kann ich PDO mit CIDRAM verwenden?](#user-content-HOW_TO_USE_PDO)
- [CIDRAM blockiert Cronjobs; Wie kann das behoben werden?](#user-content-BLOCK_CRON)
- [Was bedeuten „innerhalb des Signaturlimits“ und „zur Verwendung markiert“ bei CAPTCHAs?](#user-content-SIGNATURE_LIMIT_AND_MARKED)

#### <a name="BLOCK_ENTIRE_COUNTRIES"></a>Kann CIDRAM ganze Länder blockieren?

Ja. Der einfachste Weg ist, das BGPView-Modul oder das IP-API-Modul zu installieren und es entsprechend Ihren Anforderungen zu konfigurieren.

#### <a name="SIGNATURE_UPDATE_FREQUENCY"></a>Wie häufig werden Signaturen aktualisiert?

Die Aktualisierungshäufigkeit hängt von den betreffenden Signaturdateien ab. In der Regel versuchen alle Betreuer von CIDRAM-Signaturdateien, ihre Signaturen so aktuell wie möglich zu halten, aber da wir alle neben dem Projekt noch andere Verpflichtungen und ein Leben haben und keiner von uns für seine Arbeit daran bezahlt wird, kann kein genauer Aktualisierungszeitplan garantiert werden. In der Regel werden Signaturen aktualisiert, sobald genügend Zeit dafür vorhanden ist, und die Betreuer versuchen, nach Notwendigkeit und danach zu priorisieren, wie häufig sich Bereiche ändern. Hilfe wird immer geschätzt, wenn Sie bereit sind, welche anzubieten.

#### <a name="ENCOUNTERED_PROBLEM_WHAT_TO_DO"></a>Ich bin bei der Verwendung von CIDRAM auf ein Problem gestoßen und weiß nicht, was ich tun soll! Bitte helfen Sie!

- Verwenden Sie die neueste Version der Software? Verwenden Sie die neuesten Versionen Ihrer Signaturdateien? Wenn die Antwort auf eine dieser beiden Fragen nein lautet, versuchen Sie zuerst, alles zu aktualisieren, und prüfen Sie, ob das Problem weiterhin besteht. Wenn es weiterhin besteht, lesen Sie weiter.
- Haben Sie die gesamte Dokumentation durchgesehen? Wenn nicht, tun Sie dies bitte. Wenn sich das Problem mithilfe der Dokumentation nicht lösen lässt, lesen Sie weiter.
- Haben Sie die **[Issues-Seite](https://github.com/CIDRAM/CIDRAM/issues)** geprüft, ob das Problem bereits erwähnt wurde? Wenn es bereits erwähnt wurde, prüfen Sie, ob Vorschläge, Ideen und/oder Lösungen genannt wurden, und befolgen Sie diese bei Bedarf, um das Problem zu lösen.
- Wenn das Problem weiterhin besteht, bitten Sie um Hilfe, indem Sie auf der **[Issues-Seite](https://github.com/CIDRAM/CIDRAM/issues)** ein neues Issue erstellen.

#### <a name="BLOCKED_WHAT_TO_DO"></a>CIDRAM hat mich von einer Website blockiert, die ich besuchen möchte! Bitte helfen Sie!

CIDRAM bietet Website-Betreibern eine Möglichkeit, unerwünschten Datenverkehr zu blockieren, aber es liegt in der Verantwortung der Website-Betreiber, selbst zu entscheiden, wie sie CIDRAM nutzen wollen. Bei falsch positiven Ergebnissen in Bezug auf die Signaturdateien, die normalerweise mit CIDRAM geliefert werden, können Korrekturen vorgenommen werden, aber um auf bestimmten Websites entsperrt zu werden, müssen Sie sich an deren Betreiber wenden. In Fällen, in denen Korrekturen vorgenommen werden, müssen diese zumindest ihre Signaturdateien und/oder Installationen aktualisieren, und in anderen Fällen (wie zum Beispiel, wenn sie ihre Installation geändert oder ihre eigenen benutzerdefinierten Signaturen erstellt haben usw.) liegt die Verantwortung, Ihr Problem zu lösen, ganz bei ihnen und ist außerhalb unserer Kontrolle.

#### <a name="RECOVERY"></a>Ich habe mich selbst blockiert oder bin aus meiner eigenen CIDRAM-Installation ausgesperrt! Wie kann ich das beheben?

*Dieser Eintrag richtet sich an Website-Betreiber und Administratoren. Wenn Sie ein Besucher sind, der auf der Website eines anderen blockiert wurde, lesen Sie stattdessen [den Eintrag oben](#user-content-BLOCKED_WHAT_TO_DO).*

Wählen Sie die Situation aus, die Ihrer eigenen am besten entspricht.

__Ich bin von meiner Website blockiert, kann aber noch auf das Frontend zugreifen.__ Der Einstiegspunkt des Frontends ist normalerweise nicht geschützt (siehe Abschnitt 4.1), daher können Sie sich in der Regel weiterhin anmelden.
- Verwenden Sie die Seite „IP-Test“, um Ihre IP-Adresse zu testen. Das Feld „Warum blockiert“ zeigt Ihnen, warum sie blockiert wird.
- Wenn Ihre IP-Adresse aufgrund von Verstößen gesperrt wurde, öffnen Sie die Seite „IP-Tracking“ und löschen Sie ihren Eintrag (siehe auch [Was sind „Verstöße“?](#user-content-WHAT_ARE_INFRACTIONS)).
- Andernfalls erstellen Sie auf der Seite „Hilfsregeln“ eine Regel mit der Aktion „setzen Sie die Anfrage auf die weiße Liste“ und einer Bedingung für Ihre IP-Adresse.

__Ich bin blockiert und kann nicht auf das Frontend zugreifen.__
- Versuchen Sie, von einer anderen IP-Adresse aus (z. B. über mobile Daten oder ein anderes Netzwerk) auf das Frontend zuzugreifen, und fahren Sie dann wie oben beschrieben fort. Beachten Sie, dass auch ein VPN blockiert sein kann.
- Alternativ können Sie Ihre IP-Adresse durch direktes Bearbeiten von Dateien auf die weiße Liste setzen. Erstellen Sie im Verzeichnis „signatures“ eine neue benutzerdefinierte Signaturdatei, die eine Zeile wie `203.0.113.45/32 Whitelist` enthält (mit Ihrer eigenen IP-Adresse; bei IPv6 verwenden Sie `/128`), und tragen Sie sie in der Direktive `ipv4` (bzw. `ipv6`) der Kategorie `components` Ihrer Konfigurationsdatei ein (siehe Abschnitt 6.3.2).

__Ich bin wegen zu vieler fehlgeschlagener Anmeldeversuche aus dem Frontend ausgesperrt__ („Maximale Anzahl an Anmeldeversuchen überschritten“). Nach `frontend➡max_login_attempts` fehlgeschlagenen Versuchen (Standardeinstellung = 5) verweigert CIDRAM weitere Anmeldeversuche von dieser IP-Adresse für mindestens einen Tag (länger, wenn Sie `max_login_attempts` höher als die Standardeinstellung eingestellt haben).
- Sie können warten oder sich von einer anderen IP-Adresse aus anmelden.
- Alternativ leeren Sie den Cache. Wenn Sie Flatfile-Caching verwenden (die Standardeinstellung, wenn kein anderer Cache verwendet wird), löschen Sie die Datei `cache.dat` aus Ihrem Vault. Dadurch werden auch andere zwischengespeicherte Daten (z. B. Statistiken und IP-Tracking) verworfen, was die Funktionalität nicht beeinträchtigt. Bei APCu, Memcached, Redis oder PDO löschen Sie – je nach Ihrer Einrichtung – die Einträge, die mit Ihrem Wert für `supplementary_cache_options➡prefix` (Standardeinstellung = `CIDRAM_`) beginnen, aus dem betreffenden Cache, oder leeren Sie diesen Cache.

__Ich habe mein Frontend-Passwort vergessen.__ Frontend-Konten werden in Ihrer Konfigurationsdatei gespeichert, als Einträge mit dem Namen `user.` gefolgt vom Benutzernamen, die jeweils einen Passwort-Hash und einen Berechtigungswert enthalten (`1` bedeutet vollständigen Zugriff). Um ein Passwort zu ersetzen, erzeugen Sie einen neuen Hash (z. B. mit dem untenstehenden Befehl) und ersetzen Sie den Wert von `password` im Eintrag durch das Ergebnis. Ändern Sie es so bald wie möglich erneut in etwas, das nur Sie kennen, und belassen Sie nicht das Standardpasswort.

```
php -r 'echo password_hash("Ihr-neues-Passwort", PASSWORD_DEFAULT), "\n";'
```

__Meine Konfigurationsdatei fehlt, ist beschädigt oder wurde überschrieben (z. B. durch eine Aktualisierung).__
- CIDRAM arbeitet weiterhin mit den Standardwerten aus `defaults.yml`, aber Ihre Anpassungen werden nicht angewendet, und niemand kann sich am Frontend anmelden: Aus Sicherheitsgründen ist die Standardanmeldung `admin`/`password` nicht in `defaults.yml` enthalten.
- Wenn Sie eine Sicherung haben (z. B. eine von der Seite „Datensicherung“ exportierte), stellen Sie sie wieder her. Andernfalls erstellen Sie in Ihrem Vault eine neue `config.yml`, die nur einen Kontoeintrag enthält, wie folgt (ersetzen Sie den Hash durch Ihren eigenen), melden Sie sich dann an und konfigurieren Sie nach Bedarf neu:

```YAML
user.admin:
 password: "$2y$10$..."
 permissions: 1
```

- Wenn `defaults.yml` selbst fehlt oder nicht lesbar ist, stellt CIDRAM seine Arbeit vollständig ein und zeigt „[CIDRAM] Can't read the defaults file! Can't continue until this is resolved.“ an (nur auf Englisch). Stellen Sie `defaults.yml` aus einer frischen Kopie derselben Paketversion wieder her.
- Um diese Situation zu vermeiden, exportieren Sie vor Aktualisierungen oder größeren Änderungen eine Sicherung Ihrer Konfiguration.

__Testen über die Kommandozeile.__ Wenn Sie das Frontend nicht verwenden können, können Sie mit dem CLI-Modus dennoch prüfen, ob eine IP-Adresse blockiert wird. Erstellen Sie ein Skript mit dem folgenden Inhalt, führen Sie es in Ihrem Terminal aus (z. B. `php /path/to/script.php`) und geben Sie `test` gefolgt von der IP-Adresse ein (auf den CLI-Modus kann nicht über einen Webserver zugegriffen werden).

```PHP
<?php
require_once '/path/to/the/vault/directory/loader.php';
(new \CIDRAM\CIDRAM\FrontEnd())->cli();
```

__Als letzte Möglichkeit__ können Sie Ihren schützenden Einstiegspunkt (z. B. den Eintrag `auto_prepend_file` oder den Code, der die Methode „protect“ aufruft) vorübergehend entfernen oder auskommentieren, damit CIDRAM nichts mehr blockiert, während Sie das Problem beheben. Ihre Website bleibt ungeschützt, bis Sie ihn wiederherstellen.

Wenn Ihre Situation hier nicht abgedeckt ist oder Sie weitere Erläuterungen benötigen, erstellen Sie bitte ein neues Issue auf der **[Issues-Seite](https://github.com/CIDRAM/CIDRAM/issues)**.
#### <a name="MINIMUM_PHP_VERSION_V3"></a>Ich möchte CIDRAM v2~v4 mit einer PHP-Version älter als 7.2 verwenden; Können Sie helfen?

Nein. PHP≥7.2 ist eine Mindestanforderung für CIDRAM v2~v4.

*Siehe auch: [Kompatibilitätstabellen](https://maikuolan.github.io/Compatibility-Charts/).*

#### <a name="PROTECT_MULTIPLE_DOMAINS"></a>Kann ich eine einzige CIDRAM-Installation verwenden, um mehrere Domains zu schützen?

Ja. CIDRAM-Installationen sind nicht von Natur aus an bestimmte Domains gebunden und können daher zum Schutz mehrerer Domains verwendet werden. Allgemein bezeichnen wir CIDRAM-Installationen, die nur eine Domain schützen, als „Single-Domain-Installationen“ und CIDRAM-Installationen, die mehrere Domains und/oder Subdomains schützen, als „Multi-Domain-Installationen“. Wenn Sie eine Multi-Domain-Installation betreiben und für verschiedene Domains unterschiedliche Signaturdateien verwenden müssen oder CIDRAM für verschiedene Domains unterschiedlich konfiguriert sein muss, ist dies möglich. Nach dem Laden der Konfigurationsdatei (`config.yml`) prüft CIDRAM, ob eine „Konfigurations-Überschreibungsdatei“ existiert, die speziell für die angeforderte Domain (oder Subdomain) gilt (`die-angeforderte-domain.tld.config.yml`), und wenn eine gefunden wird, werden die dort definierten Konfigurationswerte für die Ausführungsinstanz anstelle der in der Konfigurationsdatei definierten Werte verwendet. Konfigurations-Überschreibungsdateien sind genauso aufgebaut wie die Konfigurationsdatei und können nach eigenem Ermessen entweder alle für CIDRAM verfügbaren Konfigurationsdirektiven enthalten oder nur den kleinen Teil, der sich von den normalerweise in der Konfigurationsdatei definierten Werten unterscheidet. Konfigurations-Überschreibungsdateien werden nach der Domain benannt, für die sie bestimmt sind (wenn Sie also zum Beispiel eine Konfigurations-Überschreibungsdatei für die Domain `https://www.some-domain.tld/` benötigen, sollte sie `some-domain.tld.config.yml` heißen und im Vault neben der Konfigurationsdatei `config.yml` abgelegt werden). Der Domainname für die Ausführungsinstanz wird aus dem `HTTP_HOST`-Header der Anfrage abgeleitet; „www“ wird ignoriert.

#### <a name="PAY_YOU_TO_DO_IT"></a>Ich möchte dies nicht selbst installieren und einrichten; Kann ich Sie bezahlen, damit Sie alles für mich erledigen?

Vielleicht. Dies wird von Fall zu Fall geprüft. Sagen Sie uns, was Sie brauchen und was Sie anbieten, und wir sagen Ihnen, ob wir helfen können.

#### <a name="HIRE_FOR_PRIVATE_WORK"></a>Kann ich Sie oder einen der Entwickler dieses Projekts für private Arbeiten engagieren?

*Siehe oben.*

#### <a name="SPECIALIST_MODIFICATIONS"></a>Ich brauche spezielle Modifikationen, Anpassungen usw.; Können Sie helfen?

*Siehe oben.*

#### <a name="ACCEPT_OR_OFFER_WORK"></a>Ich bin Entwickler, Website-Designer oder Programmierer. Kann ich Arbeit an diesem Projekt annehmen oder anbieten?

Ja. Unsere Lizenz verbietet dies nicht.

#### <a name="WANT_TO_CONTRIBUTE"></a>Ich möchte zum Projekt beitragen; Kann ich das tun?

Ja. Beiträge zum Projekt sind sehr willkommen. Weitere Informationen finden Sie in „CONTRIBUTING.md“.

#### <a name="CRON_TO_UPDATE_AUTOMATICALLY"></a>Kann ich cron verwenden, um automatisch zu aktualisieren?

Ja. Im Frontend ist eine API eingebaut, um über externe Skripte mit der Aktualisierungsseite zu interagieren. Ein separates Skript, „[Cronable](https://github.com/Maikuolan/Cronable)“, ist verfügbar und kann von Ihrem Cron-Manager oder Cron-Scheduler verwendet werden, um dieses und andere unterstützte Pakete automatisch zu aktualisieren (dieses Skript enthält eine eigene Dokumentation).

#### <a name="WHAT_ARE_INFRACTIONS"></a>Was sind „Verstöße“?

Die „Signaturanzahl“ und die „Verstöße“ beziehen sich beide auf die Schwere und die Anzahl der Signaturen, die während einer bestimmten Anfrage ausgelöst werden, sei es aufgrund von Signaturdateien, Modulen, Hilfsregeln oder anderweitig. Während die „Signaturanzahl“ jedoch nur für diese eine Anfrage bestehen bleibt, können „Verstöße“ über eine beliebige Anzahl von Anfragen bestehen bleiben, so lange, wie es durch `default_tracktime` bestimmt wird.

Dies bietet einen Mechanismus, um sicherzustellen, dass Anfragen von potenziell gefährlichen Quellen bei weiteren Anfragen blockiert werden können, wenn diese Quelle bereits bei einer früheren Anfrage mit einer ausreichenden Anzahl von Verstößen blockiert wurde.

#### <a name="BLOCK_HOSTNAMES"></a>Kann CIDRAM Hostnamen blockieren?

Ja. Dies kann durch Erstellen einer Hilfsregel oder eines benutzerdefinierten Moduls erreicht werden.

![Eine Hilfsregel zum Blockieren von Hostnamen](https://raw.githubusercontent.com/CIDRAM/Docs/master/assets/auxrule_block_hostname.png)

#### <a name="WHAT_CAN_I_USE_FOR_DEFAULT_DNS"></a>Was kann ich für „default_dns“ verwenden?

Die IP-Adresse eines beliebigen zuverlässigen DNS-Servers sollte in der Regel ausreichen. Wenn Sie nach Vorschlägen suchen, bieten [public-dns.info](https://public-dns.info/) und [OpenNIC](https://servers.opennic.org/) umfangreiche Listen bekannter öffentlicher DNS-Server. Oder sehen Sie in der folgenden Tabelle nach:

IP | Operator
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

*Hinweis: Ich mache keine Angaben und übernehme keine Garantien in Bezug auf die Datenschutzpraktiken, die Sicherheit, die Wirksamkeit oder die Zuverlässigkeit von DNS-Diensten, ob aufgelistet oder nicht. Bitte recherchieren Sie selbst, wenn Sie Entscheidungen über die Wahl eines DNS-Servers treffen.*

#### <a name="PROTECT_OTHER_THINGS"></a>Kann ich CIDRAM verwenden, um andere Dinge als Websites zu schützen (z.B. E-Mail-Server, FTP, SSH, IRC u.s.w.)?

Rechtlich gesehen ja, aber aus technischen und praktischen Gründen wird es nicht empfohlen. Unsere Lizenz beschränkt nicht, welche Technologien CIDRAM einsetzen, aber CIDRAM ist eine WAF (Web Application Firewall) und war schon immer zum Schutz von Websites gedacht. Da es nicht im Hinblick auf andere Technologien entwickelt wurde, ist es unwahrscheinlich, dass es für andere Technologien effektiv ist oder zuverlässigen Schutz bietet, die Implementierung dürfte schwierig sein, und das Risiko von falsch positiven Ergebnissen und verpassten Erkennungen ist sehr hoch.

#### <a name="CDN_CACHING_PROBLEMS"></a>Werden Probleme auftreten, wenn ich CIDRAM gleichzeitig mit CDNs oder Caching-Diensten verwende?

Möglicherweise. Dies hängt von der Art des Dienstes ab und davon, wie Sie ihn verwenden. Im Allgemeinen sollten keine Probleme auftreten, wenn Sie nur statische Assets zwischenspeichern (Bilder, CSS usw.; alles, was sich im Laufe der Zeit nicht ändert). Es kann jedoch Probleme geben, wenn Sie Daten zwischenspeichern, die andernfalls typischerweise bei Bedarf dynamisch generiert würden, oder wenn Sie die Ergebnisse von POST-Anfragen zwischenspeichern (dies würde Ihre Website und ihre Umgebung im Wesentlichen zwangsläufig statisch machen, und es ist unwahrscheinlich, dass CIDRAM in einer zwangsläufig statischen Umgebung einen nennenswerten Nutzen bringt). Es kann auch spezifische Konfigurationsanforderungen für CIDRAM geben, abhängig davon, welches CDN oder welchen Caching-Dienst Sie verwenden (Sie müssen sicherstellen, dass CIDRAM für das jeweilige CDN oder den jeweiligen Caching-Dienst korrekt konfiguriert ist). Wenn CIDRAM nicht korrekt konfiguriert wird, kann dies zu erheblich problematischen falsch positiven Ergebnissen und verpassten Erkennungen führen.

#### <a name="DDOS_ATTACKS"></a>Wird CIDRAM meine Website vor DDoS-Angriffen schützen?

Kurze Antwort: Nein.

Etwas längere Antwort: CIDRAM trägt dazu bei, die Auswirkungen unerwünschten Datenverkehrs auf Ihre Website (und senkt damit deren Bandbreitenkosten) und auf Ihre Hardware (z.B. die Fähigkeit Ihres Servers, Anfragen zu verarbeiten und zu bedienen) zu verringern, und kann helfen, verschiedene andere mögliche negative Auswirkungen unerwünschten Datenverkehrs zu verringern. Es gibt jedoch zwei wichtige Dinge, die man sich merken muss, um diese Frage zu verstehen.

Erstens ist CIDRAM ein PHP-Paket und arbeitet daher auf dem Rechner, auf dem PHP installiert ist. Das bedeutet, dass CIDRAM eine Anfrage erst sehen und blockieren kann, *nachdem* der Server sie bereits erhalten hat. Zweitens sollte eine effektive DDoS-Mitigation Anfragen filtern, *bevor* sie den vom DDoS-Angriff betroffenen Server erreichen. Im Idealfall sollten DDoS-Angriffe von Lösungen erkannt und abgewehrt werden, die in der Lage sind, den mit Angriffen verbundenen Datenverkehr zu verwerfen oder umzuleiten, bevor er den Zielserver überhaupt erreicht.

Dies kann mit dedizierten Hardwarelösungen vor Ort und/oder Cloud-basierten Lösungen wie dedizierten DDoS-Mitigationsdiensten, der Weiterleitung des DNS einer Domain über DDoS-resistente Netzwerke, Cloud-basierter Filterung oder einer Kombination davon umgesetzt werden. In jedem Fall ist dieses Thema jedoch etwas zu komplex, um es mit nur ein oder zwei Absätzen gründlich zu erklären, daher würde ich empfehlen, weitere Nachforschungen anzustellen, wenn Sie sich mit diesem Thema befassen möchten. Wenn die wahre Natur von DDoS-Angriffen richtig verstanden wird, ergibt diese Antwort mehr Sinn.

#### <a name="CHANGE_COMPONENT_SORT_ORDER"></a>Wenn ich Module oder Signaturdateien über die Aktualisierungsseite aktiviere oder deaktiviere, sortiert sich diese alphanumerisch in der Konfiguration. Kann ich die Art der Sortierung ändern?

Ja. Wenn Sie einige Dateien zwingen müssen, in einer bestimmten Reihenfolge ausgeführt zu werden, können Sie in der Konfigurationsdirektive, in der sie aufgeführt sind, vor ihren Namen beliebige Daten hinzufügen, durch einen Doppelpunkt getrennt. Wenn die Aktualisierungsseite die Dateien anschließend erneut sortiert, wirken sich diese zusätzlichen Daten auf die Sortierreihenfolge aus, sodass die Dateien in der von Ihnen gewünschten Reihenfolge ausgeführt werden, ohne dass Sie sie umbenennen müssen.

Nehmen wir zum Beispiel eine Konfigurationsdirektive mit den folgenden aufgeführten Dateien an:

```YAML
modules: |
 file1.php
 file2.php
 file3.php
 file4.php
 file5.php
```

Wenn Sie möchten, dass `file3.php` zuerst ausgeführt wird, könnten Sie vor dem Namen der Datei etwas wie `aaa:` hinzufügen:

```YAML
modules: |
 file1.php
 file2.php
 aaa:file3.php
 file4.php
 file5.php
```

Wenn dann eine neue Datei `file6.php` aktiviert wird und die Aktualisierungsseite alle Dateien erneut sortiert, sollte das Ergebnis so aussehen:

```YAML
modules: |
 aaa:file3.php
 file1.php
 file2.php
 file4.php
 file5.php
 file6.php
```

Dasselbe gilt, wenn eine Datei deaktiviert wird. Umgekehrt könnten Sie, wenn die Datei als Letzte ausgeführt werden soll, vor dem Namen der Datei etwas wie `zzz:` hinzufügen. In jedem Fall müssen Sie die betreffende Datei nicht umbenennen.

#### <a name="HOW_TO_USE_PDO"></a>Was ist ein „PDO DSN“? Wie kann ich PDO mit CIDRAM verwenden?

„PDO“ ist ein Akronym für „[PHP Data Objects](https://www.php.net/manual/de/intro.pdo.php)“. Es bietet PHP eine Schnittstelle, um sich mit einigen Datenbanksystemen zu verbinden, die häufig von verschiedenen PHP-Anwendungen verwendet werden.

„DSN“ ist ein Akronym für „[data source name](https://de.wikipedia.org/wiki/Data_Source_Name)“. Der „PDO DSN“ beschreibt PDO, wie es sich mit einer Datenbank verbinden soll.

CIDRAM bietet die Option, PDO für Caching-Zwecke zu verwenden. Damit dies ordnungsgemäß funktioniert, müssen Sie CIDRAM entsprechend konfigurieren (PDO aktivieren), eine neue Datenbank für CIDRAM erstellen (falls Sie noch keine Datenbank für CIDRAM vorgesehen haben) und in Ihrer Datenbank eine neue Tabelle gemäß der unten beschriebenen Struktur erstellen.

Wenn eine Datenbankverbindung erfolgreich hergestellt wurde, die erforderliche Tabelle jedoch nicht vorhanden ist, versucht CIDRAM, sie automatisch zu erstellen. Dieses Verhalten wurde jedoch nicht ausführlich getestet, und der Erfolg kann nicht garantiert werden.

Dies gilt natürlich nur, wenn CIDRAM tatsächlich PDO verwenden soll. Wenn es für Sie in Ordnung ist, dass CIDRAM Flatfile-Caching (gemäß Standardkonfiguration) oder eine der anderen angebotenen Caching-Optionen verwendet, müssen Sie sich nicht mit dem Einrichten von Datenbanken, Tabellen usw. befassen.

Die unten beschriebene Struktur verwendet „cidram“ als Datenbanknamen, aber Sie können für Ihre Datenbank einen beliebigen Namen verwenden, sofern derselbe Name in Ihrer DSN-Konfiguration verwendet wird.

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

Die Konfigurationsdirektive `pdo_dsn` von CIDRAM sollte wie folgt konfiguriert werden.

```
Abhängig davon, welcher Datenbanktreiber verwendet wird...
├─4d (Warnung: Experimentell, ungetestet, nicht empfohlen!)
│ │
│ │         ╔═══════╗
│ └─4D:host=localhost;charset=UTF-8
│           ╚╤══════╝
│            └Der Host, auf dem sich die Datenbank befindet.
├─cubrid
│ │
│ │             ╔═══════╗      ╔═══╗        ╔═════╗
│ └─cubrid:host=localhost;port=33000;dbname=example
│               ╚╤══════╝      ╚╤══╝        ╚╤════╝
│                │              │            └Der Name der Datenbank.
│                │              │
│                │              └Die Portnummer, die beim Herstellen der
│                │               Verbindung verwendet werden soll.
│                │
│                └Der Host, auf dem sich die Datenbank befindet.
├─dblib
│ │
│ │ ╔═══╗      ╔═══════╗        ╔═════╗
│ └─dblib:host=localhost;dbname=example
│   ╚╤══╝      ╚╤══════╝        ╚╤════╝
│    │          │                └Der Name der Datenbank.
│    │          │
│    │          └Der Host, auf dem sich die Datenbank befindet.
│    │
│    └Mögliche Werte: "mssql", "sybase", "dblib".
├─firebird
│ │
│ │                 ╔═══════════════════╗
│ └─firebird:dbname=/path/to/database.fdb
│                   ╚╤══════════════════╝
│                    ├Kann ein Pfad zu einer lokalen Datenbankdatei sein.
│                    │
│                    ├Kann eine Verbindung mit einem Host und einer Portnummer
│                    │herstellen.
│                    │
│                    └Sie sollten die Firebird-Dokumentation lesen, wenn Sie
│                     diese verwenden möchten.
├─ibm
│ │
│ │         ╔═════╗
│ └─ibm:DSN=example
│           ╚╤════╝
│            └Die katalogisierte Datenbank, mit der eine Verbindung hergestellt
│             werden soll.
├─informix
│ │
│ │              ╔═════╗
│ └─informix:DSN=example
│                ╚╤════╝
│                 └Die katalogisierte Datenbank, mit der eine Verbindung
│                  hergestellt werden soll.
├─mysql (Am meisten empfohlen!)
│ │
│ │              ╔═════╗      ╔═══════╗      ╔══╗
│ └─mysql:dbname=example;host=localhost;port=3306
│                ╚╤════╝      ╚╤══════╝      ╚╤═╝
│                 │            │              └Die Portnummer, die beim
│                 │            │               Herstellen der Verbindung
│                 │            │               verwendet werden soll.
│                 │            │
│                 │            └Der Host, auf dem sich die Datenbank befindet.
│                 │
│                 └Der Name der Datenbank.
├─oci
│ │
│ │            ╔═════╗
│ └─oci:dbname=example
│              ╚╤════╝
│               ├Kann auf die spezifische katalogisierte Datenbank verweisen.
│               │
│               ├Kann eine Verbindung mit einem Host und einer Portnummer
│               │herstellen.
│               │
│               └Sie sollten die Oracle-Dokumentation lesen, wenn Sie diese
│                verwenden möchten.
├─odbc
│ │
│ │      ╔═════╗
│ └─odbc:example
│        ╚╤════╝
│         ├Kann auf die spezifische katalogisierte Datenbank verweisen.
│         │
│         ├Kann eine Verbindung mit einem Host und einer Portnummer herstellen.
│         │
│         └Sie sollten die ODBC/DB2-Dokumentation lesen, wenn Sie diese
│          verwenden möchten.
├─pgsql
│ │
│ │            ╔═══════╗      ╔══╗        ╔═════╗
│ └─pgsql:host=localhost;port=5432;dbname=example
│              ╚╤══════╝      ╚╤═╝        ╚╤════╝
│               │              │           └Der Name der Datenbank.
│               │              │
│               │              └Die Portnummer, die beim Herstellen der
│               │               Verbindung verwendet werden soll.
│               │
│               └Der Host, auf dem sich die Datenbank befindet.
├─sqlite
│ │
│ │        ╔════════╗
│ └─sqlite:example.db
│          ╚╤═══════╝
│           └Der Pfad zur lokalen Datenbankdatei, die verwendet werden soll.
└─sqlsrv
  │
  │               ╔═══════╗ ╔══╗          ╔═════╗
  └─sqlsrv:Server=localhost,1521;Database=example
                  ╚╤══════╝ ╚╤═╝          ╚╤════╝
                   │         │             └Der Name der Datenbank.
                   │         │
                   │         └Die Portnummer, die beim Herstellen der
                   │          Verbindung verwendet werden soll.
                   │
                   └Der Host, auf dem sich die Datenbank befindet.
```

Wenn Sie sich nicht sicher sind, was Sie für einen bestimmten Teil Ihres DSN verwenden sollen, prüfen Sie zunächst, ob der DSN so funktioniert, wie er ist, ohne etwas zu ändern.

Beachten Sie, dass `pdo_username` und `pdo_password` mit dem Benutzernamen und dem Passwort übereinstimmen sollten, die Sie für Ihre Datenbank ausgewählt haben.

#### <a name="BLOCK_CRON"></a>CIDRAM blockiert Cronjobs; Wie kann das behoben werden?

Wenn Sie eine dedizierte Datei für Cronjobs verwenden und diese Datei bei normalen Benutzeranfragen (d.h. außerhalb des Kontexts von Cronjobs) nicht aufgerufen werden muss, besteht die einfachste Lösung darin, sicherzustellen, dass CIDRAM während Ihrer Cronjobs überhaupt nicht ausgeführt wird (d.h. binden Sie CIDRAM nicht in die Datei ein, die für die Verarbeitung Ihrer Cronjobs zuständig ist).

Alternativ, wenn das nicht möglich ist, die IP-Adresse Ihres Cron-Servers aber relativ konstant und vorhersehbar ist, können Sie versuchen, die IP-Adresse Ihres Cron-Servers auf die Whitelist zu setzen, entweder indem Sie dafür in einer benutzerdefinierten Signaturdatei eine Whitelist-Signatur erstellen oder indem Sie eine Hilfsregel erstellen, die sie auf die Whitelist setzt. Wenn die IP-Adresse Ihres Cron-Servers regelmäßig wechselt und nicht besonders vorhersehbar ist, aber innerhalb desselben Netzwerks bleibt, können Sie versuchen, in Ihrer Datei `ignore.dat` den Namen der Signatursektion aufzuführen, die für die Blockierung verantwortlich ist.

Wenn Sie all diese Ideen ausprobiert haben und keine davon für Sie funktioniert hat oder wenn Sie Hilfe brauchen, um herauszufinden, wie es geht, können Sie auf der Issues-Seite von CIDRAM ein neues Issue erstellen, um um Hilfe zu bitten.

#### <a name="SIGNATURE_LIMIT_AND_MARKED"></a>Was bedeuten „innerhalb des Signaturlimits“ und „zur Verwendung markiert“ bei CAPTCHAs?

Diese Begriffe kommen in den Beschreibungen der Optionen von `captcha➡usemode` vor.

Jedes Mal, wenn eine Signatur ausgelöst wird, erhöht sich die „Signaturanzahl“ der Anfrage um eins (Bypasses verringern sie). Eine Anfrage liegt __innerhalb des Signaturlimits__, wenn ihre Signaturanzahl `captcha➡signature_limit` nicht überschreitet. Bei einem Limit von `1` kann beispielsweise einer blockierten Anfrage, die eine Signatur ausgelöst hat, ein CAPTCHA angeboten werden, einer blockierten Anfrage, die zwei ausgelöst hat, jedoch nicht. So können CAPTCHAs Anfragen angeboten werden, die nur leicht verdächtig sind, nicht aber Anfragen, die aus mehreren Gründen blockiert werden.

Eine Anfrage ist für ein CAPTCHA __zur Verwendung markiert__, wenn sie gezielt für dieses CAPTCHA ausgewählt wurde, beispielsweise durch eine Hilfsregel, bei der die Option **Zur Verwendung mit … markieren** für dieses CAPTCHA aktiviert ist. Bei `usemode` 2 wird blockierten Anfragen das CAPTCHA nur angeboten, wenn sie zur Verwendung markiert sind. Bei `usemode` 5 gilt dasselbe für blockierte Anfragen, und nicht blockierten Anfragen wird das CAPTCHA ebenfalls angeboten.

---


### 9. <a name="SECTION9"></a>RECHTSINFORMATION

#### 9.0 ABSCHNITT VORWORT

Dieser Abschnitt der Dokumentation soll mögliche rechtliche Überlegungen zur Verwendung und Implementierung des Pakets beschreiben und einige grundlegende damit verbundene Informationen bereitstellen. Dies kann für einige Benutzer wichtig sein, um die Einhaltung gesetzlicher Anforderungen in den Ländern sicherzustellen, in denen sie tätig sind, und einige Benutzer müssen möglicherweise ihre Website-Richtlinien entsprechend diesen Informationen anpassen.

Bitte beachten Sie zunächst, dass ich (der Autor des Pakets) weder Rechtsanwalt noch ein qualifizierter Jurist irgendeiner Art bin. Daher bin ich nicht rechtlich qualifiziert, Rechtsberatung zu erteilen. Außerdem können die genauen rechtlichen Anforderungen in einigen Fällen zwischen verschiedenen Ländern und Rechtsordnungen variieren, und diese unterschiedlichen rechtlichen Anforderungen können sich manchmal widersprechen (wie zum Beispiel bei Ländern, die [Privatsphäre](https://de.wikipedia.org/wiki/Privatsph%C3%A4re) und das [Recht auf Vergessenwerden](https://de.wikipedia.org/wiki/Recht_auf_Vergessenwerden) bevorzugen, gegenüber Ländern, die eine ausgedehnte [Vorratsdatenspeicherung](https://de.wikipedia.org/wiki/Vorratsdatenspeicherung) bevorzugen). Bedenken Sie auch, dass der Zugriff auf das Paket nicht auf bestimmte Länder oder Rechtsordnungen beschränkt ist und die Nutzerbasis des Pakets daher wahrscheinlich geografisch vielfältig ist. Vor diesem Hintergrund bin ich nicht in der Lage zu sagen, was es für alle Nutzer in jeder Hinsicht bedeutet, „rechtskonform“ zu sein. Ich hoffe jedoch, dass die hier enthaltenen Informationen Ihnen helfen, selbst zu entscheiden, was Sie tun müssen, um im Kontext des Pakets rechtskonform zu bleiben. Wenn Sie Zweifel oder Bedenken hinsichtlich der hier enthaltenen Informationen haben oder aus rechtlicher Sicht zusätzliche Hilfe und Beratung benötigen, würde ich Ihnen empfehlen, einen qualifizierten Rechtsberater zu konsultieren.

#### 9.1 HAFTUNG UND VERANTWORTUNG

Wie bereits in der Lizenz des Pakets angegeben, wird das Paket ohne jegliche Gewährleistung bereitgestellt. Dies schließt (ist aber nicht beschränkt auf) den gesamten Umfang der Haftung ein. Das Paket wird Ihnen zu Ihrer Bequemlichkeit zur Verfügung gestellt, in der Hoffnung, dass es nützlich ist und Ihnen einen Nutzen bringt. Ob Sie das Paket verwenden oder implementieren, ist jedoch Ihre eigene Entscheidung. Sie sind nicht gezwungen, das Paket zu verwenden oder zu implementieren, aber wenn Sie es tun, sind Sie für diese Entscheidung verantwortlich. Weder ich noch andere Mitwirkende am Paket sind rechtlich für die Folgen der Entscheidungen verantwortlich, die Sie treffen, unabhängig davon, ob direkt, indirekt, stillschweigend oder anderweitig.

#### 9.2 DRITTE

Abhängig von seiner genauen Konfiguration und Implementierung kann das Paket in einigen Fällen mit Dritten kommunizieren und Informationen mit ihnen teilen. Diese Informationen können in einigen Kontexten von einigen Rechtsordnungen als „[personenbezogene Daten](https://de.wikipedia.org/wiki/Personenbezogene_Daten)“ (oder „PII“) definiert werden.

Wie diese Informationen von diesen Dritten verwendet werden können, unterliegt den verschiedenen Richtlinien dieser Dritten und liegt außerhalb des Anwendungsbereichs dieser Dokumentation. In allen diesen Fällen kann das Teilen von Informationen mit diesen Dritten jedoch deaktiviert werden. Wenn Sie sich dafür entscheiden, es zu aktivieren, liegt es in allen diesen Fällen in Ihrer Verantwortung, Ihre Bedenken hinsichtlich des Datenschutzes, der Sicherheit und der Verwendung personenbezogener Daten durch diese Dritten zu prüfen. Wenn Zweifel bestehen oder wenn Sie mit dem Umgang dieser Dritten mit personenbezogenen Daten nicht zufrieden sind, ist es möglicherweise am besten, das Teilen von Informationen mit diesen Dritten ganz zu deaktivieren.

Aus Gründen der Transparenz wird im Folgenden beschrieben, welche Art von Informationen mit wem geteilt wird.

##### 9.2.0 HOSTNAMEN-ABFRAGE

Wenn Sie Funktionen oder Module verwenden, die mit Hostnamen arbeiten (z.B. das „Bad-Hosts-Blocker-Modul“, das „Tor-Project-Exit-Nodes-Block-Modul“ oder die „Suchmaschinen-Verifizierung“), muss CIDRAM den Hostnamen eingehender Anfragen irgendwie ermitteln können. Typischerweise geschieht dies, indem der Hostname der IP-Adresse eingehender Anfragen bei einem DNS-Server abgefragt wird oder indem die Informationen über Funktionen des Systems abgefragt werden, auf dem CIDRAM installiert ist (dies wird typischerweise als „Hostnamen-Abfrage“ bezeichnet). Die standardmäßig definierten DNS-Server gehören zum Dienst [Google DNS](https://dns.google.com/) (dies kann jedoch einfach über die Konfiguration geändert werden). Die genauen Dienste, mit denen kommuniziert wird, sind konfigurierbar und hängen davon ab, wie Sie das Paket konfigurieren. Wenn Sie Funktionen des Systems verwenden, auf dem CIDRAM installiert ist, müssen Sie sich an Ihren Systemadministrator wenden, um zu ermitteln, welche Routen Hostnamen-Abfragen verwenden. Hostnamen-Abfragen können in CIDRAM verhindert werden, indem die betroffenen Module vermieden werden oder die Paketkonfiguration entsprechend Ihren Anforderungen geändert wird.

*Relevante Konfigurationsdirektiven:*
- `general` -> `allow_gethostbyaddr_lookup`
- `general` -> `default_dns`
- `general` -> `force_hostname_lookup`
- `verification` -> `other`
- `verification` -> `search_engines`
- `verification` -> `social_media`

##### 9.2.1 VERIFIZIERUNG VON SUCHMASCHINEN UND SOCIAL MEDIA

Wenn die Verifizierung von Suchmaschinen aktiviert ist, versucht CIDRAM, „Forward-DNS-Lookups“ durchzuführen, um zu überprüfen, ob Anfragen, die vorgeben, von Suchmaschinen zu stammen, authentisch sind. Ebenso führt CIDRAM, wenn die Verifizierung von Social Media aktiviert ist, dasselbe für scheinbare Social-Media-Anfragen durch. Dazu verwendet es den Dienst [Google DNS](https://dns.google.com/), um IP-Adressen aus den Hostnamen dieser eingehenden Anfragen aufzulösen (bei diesem Vorgang werden die Hostnamen dieser eingehenden Anfragen mit dem Dienst geteilt).

*Relevante Konfigurationsdirektiven:*
- `verification` -> `other`
- `verification` -> `search_engines`
- `verification` -> `social_media`

##### 9.2.2 CAPTCHAs

CIDRAM unterstützt CAPTCHAs. Sie benötigen API-Schlüssel, um ordnungsgemäß zu funktionieren. Sie sind standardmäßig deaktiviert, können aber aktiviert werden, indem die erforderlichen API-Schlüssel konfiguriert werden. Wenn sie aktiviert sind, kann es zu Kommunikation zwischen dem Dienst und CIDRAM oder dem Browser kommen. Dabei können möglicherweise Informationen wie die IP-Adresse des Browsers, der User Agent, das Betriebssystem und andere Details übermittelt werden, die zur Anfrage verfügbar sind.

##### 9.2.3 STOP FORUM SPAM

[Stop Forum Spam](https://www.stopforumspam.com/) ist ein fantastischer, frei verfügbarer Dienst, der helfen kann, Foren, Blogs und Websites vor Spammern zu schützen. Er tut dies, indem er eine Datenbank bekannter Spammer und eine API bereitstellt, mit der überprüft werden kann, ob eine IP-Adresse, ein Benutzername oder eine E-Mail-Adresse in der Datenbank aufgeführt ist.

CIDRAM bietet ein optionales Modul, das diese API nutzt, um zu prüfen, ob die IP-Adresse eingehender Anfragen zu einem mutmaßlichen Spammer gehört. Wenn das Modul installiert und aktiviert ist, können die IP-Adressen eingehender Anfragen entsprechend der Konfiguration und dem Verwendungszweck des Moduls mit dem Dienst geteilt werden.

##### 9.2.4 ABUSEIPDB

CIDRAM bietet ein optionales Modul zum Blockieren missbräuchlicher IP-Adressen mithilfe der [AbuseIPDB](https://www.abuseipdb.com/)-API. Wenn das Modul installiert und aktiviert ist, können die IP-Adressen eingehender Anfragen entsprechend der Konfiguration und dem Verwendungszweck des Moduls mit dem Dienst geteilt werden.

##### 9.2.5 BGPVIEW, IP2LOCATION.IO, IP-API, VPNDETECTION

CIDRAM bietet optionale Module für die Suche nach ASNs und Ländercodes mithilfe der [BGPView](https://bgpview.io/)-API, der [IP2Location.io](https://www.ip2location.io/)-API, der [IP-API](https://ip-api.com/)-API, und der [VPNDetection](https://app.vpndetection.io/)-API. Diese Abfragen bieten die Möglichkeit, Anfragen anhand ihres ASN oder ihres Herkunftslandes zu blockieren oder auf die Whitelist zu setzen. Wenn eines der Module installiert und aktiviert ist, können die IP-Adressen eingehender Anfragen entsprechend der Konfiguration und dem Verwendungszweck des Moduls mit dem Dienst geteilt werden.

##### 9.2.6 PROJECT HONEYPOT

CIDRAM bietet ein optionales Modul zum Blockieren missbräuchlicher IP-Adressen mithilfe der [Project Honeypot](https://www.projecthoneypot.org/)-API. Wenn das Modul installiert und aktiviert ist, können die IP-Adressen eingehender Anfragen entsprechend der Konfiguration und dem Verwendungszweck des Moduls mit dem Dienst geteilt werden.

#### 9.3 PROTOKOLLIERUNG

Die Protokollierung ist aus mehreren Gründen ein wichtiger Teil von CIDRAM. Es kann schwierig sein, falsch positive Ergebnisse zu diagnostizieren und zu beheben, wenn die Blockereignisse, die sie verursachen, nicht protokolliert werden. Ohne die Protokollierung von Blockereignissen kann es schwierig sein, genau festzustellen, wie gut CIDRAM in einem bestimmten Kontext funktioniert, wo seine Schwächen liegen könnten und welche Änderungen an der Konfiguration oder den Signaturen erforderlich sein könnten, damit es weiterhin wie beabsichtigt funktioniert. Dennoch ist die Protokollierung möglicherweise nicht für alle Benutzer wünschenswert und bleibt vollständig optional. In CIDRAM ist die Protokollierung standardmäßig deaktiviert. Um sie zu aktivieren, muss CIDRAM entsprechend konfiguriert werden.

Außerdem kann es je nach Rechtsordnung und dem Kontext, in dem CIDRAM eingesetzt wird (z.B. ob Sie als Einzelperson oder als juristische Person tätig sind und ob auf kommerzieller oder nichtkommerzieller Basis), variieren, ob und in welchem Umfang die Protokollierung rechtlich zulässig ist (z.B. welche Arten von Informationen protokolliert werden dürfen, wie lange und unter welchen Umständen). Es kann daher sinnvoll sein, diesen Abschnitt sorgfältig durchzulesen.

CIDRAM kann auf mehrere Arten protokollieren. Verschiedene Arten der Protokollierung betreffen verschiedene Arten von Informationen, aus verschiedenen Gründen.

##### 9.3.0 BLOCKEREIGNISSE

Die primäre Art der Protokollierung, die CIDRAM durchführen kann, bezieht sich auf „Blockereignisse“. Diese Art der Protokollierung betrifft den Fall, dass CIDRAM eine Anfrage blockiert, und kann in drei verschiedenen Formaten bereitgestellt werden:
- Menschenlesbare Protokolldateien.
- Protokolldateien im Apache-Stil.
- Serialisierte Protokolldateien.

Ein Blockereignis, das in einer menschenlesbaren Protokolldatei protokolliert wird, sieht in etwa so aus (als Beispiel):

```
ID: 1234
Skriptversion: CIDRAM v1.6.0
Datum/Uhrzeit: Day, dd Mon 20xx hh:ii:ss +0000
IP-Adresse: x.x.x.x
Hostname: dns.hostname.tld
Anzahl der Signaturen: 1
Signaturreferenz: x.x.x.x/xx
Warum blockiert: Cloud-Service ("Netzwerkname", Lxx:Fx, [XX])!
Benutzeragent: Mozilla/5.0 (Windows NT 6.1; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/66.0.3359.181 Safari/537.36
Rekonstruierte URI: https://your-site.tld/index.php
CAPTCHA-Status: Aktiviert.
```

Das gleiche Blockereignis, das in einer Protokolldatei im Apache-Stil protokolliert wird, würde ungefähr so aussehen:

```
x.x.x.x - - [Day, dd Mon 20xx hh:ii:ss +0000] "GET /index.php HTTP/1.1" 200 xxxx „-“ "Mozilla/5.0 (Windows NT 6.1; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/66.0.3359.181 Safari/537.36"
```

Ein protokolliertes Blockereignis enthält normalerweise die folgenden Informationen:
- Eine ID-Nummer, die auf das Blockereignis verweist.
- Die derzeit verwendete Version von CIDRAM.
- Datum und Uhrzeit des Auftretens des Blockereignisses.
- Die IP-Adresse der blockierten Anfrage.
- Der Hostname der IP-Adresse der blockierten Anfrage (falls verfügbar).
- Die Anzahl der Signaturen, die von der Anfrage ausgelöst wurden.
- Verweise auf die ausgelösten Signaturen.
- Verweise auf die Gründe für das Blockereignis und einige grundlegende zugehörige Debug-Informationen.
- Der Benutzeragent der blockierten Anfrage (d.h. wie sich die anfragende Instanz in der Anfrage identifiziert hat).
- Eine Rekonstruktion des Bezeichners der ursprünglich angeforderten Ressource.
- Der CAPTCHA-Status für die aktuelle Anfrage (falls relevant).

*Die Konfigurationsdirektiven, die für diese Art der Protokollierung und für jedes der drei verfügbaren Formate verantwortlich sind, lauten:*
- `logging` -> `apache_style_log`
- `logging` -> `serialised_log`
- `logging` -> `standard_log`

Wenn diese Direktiven leer bleiben, bleibt diese Art der Protokollierung deaktiviert.

##### 9.3.1 CAPTCHA-PROTOKOLLIERUNG

Diese Art der Protokollierung bezieht sich speziell auf CAPTCHA-Instanzen und tritt nur auf, wenn ein Benutzer versucht, eine CAPTCHA-Instanz abzuschließen.

Ein CAPTCHA-Protokolleintrag enthält die IP-Adresse des Benutzers, der versucht, eine CAPTCHA-Instanz abzuschließen, das Datum und die Uhrzeit des Versuchs und den Status des CAPTCHAs. Ein CAPTCHA-Protokolleintrag sieht in etwa so aus (als Beispiel):

```
IP-Adresse: x.x.x.x - Datum/Uhrzeit: Day, dd Mon 20xx hh:ii:ss +0000 - CAPTCHA-Status: Gelungen!
```

*Die Konfigurationsdirektive, die für die CAPTCHA-Protokollierung verantwortlich ist, lautet:*
- `captcha` -> `log`

##### 9.3.2 FRONTEND-PROTOKOLLIERUNG

Diese Art der Protokollierung betrifft Anmeldeversuche am Frontend und tritt nur auf, wenn ein Benutzer versucht, sich am Frontend anzumelden (vorausgesetzt, der Frontend-Zugriff ist aktiviert).

Ein Frontend-Protokolleintrag enthält die IP-Adresse des Benutzers, der sich anzumelden versucht, das Datum und die Uhrzeit des Versuchs und das Ergebnis des Versuchs (erfolgreich angemeldet oder Anmeldung fehlgeschlagen). Ein Frontend-Protokolleintrag sieht in etwa so aus (als Beispiel):

```
x.x.x.x - Day, dd Mon 20xx hh:ii:ss +0000 - „admin“ - Eingeloggt.
```

*Die Konfigurationsdirektive, die für die Frontend-Protokollierung verantwortlich ist, lautet:*
- `frontend` -> `frontend_log`

##### 9.3.3 PROTOKOLLROTATION

Möglicherweise möchten Sie Protokolle nach einer bestimmten Zeit löschen oder sind gesetzlich dazu verpflichtet (d.h. die Zeitspanne, für die Sie Protokolle rechtmäßig aufbewahren dürfen, kann gesetzlich begrenzt sein). Sie können dies erreichen, indem Sie Datums-/Zeitmarkierungen in die Namen Ihrer Protokolldateien aufnehmen, wie in Ihrer Paketkonfiguration angegeben (z.B. `{yyyy}-{mm}-{dd}.log`), und dann die Protokollrotation aktivieren (mit der Protokollrotation können Sie eine Aktion auf Protokolldateien ausführen, wenn festgelegte Limits überschritten werden).

Beispielsweise: Wenn ich gesetzlich dazu verpflichtet wäre, Protokolle nach 30 Tagen zu löschen, könnte ich `{dd}.log` in den Namen meiner Protokolldateien angeben (`{dd}` steht für Tage), den Wert von `log_rotation_limit` auf 30 und den Wert von `log_rotation_action` auf `Delete` setzen.

Umgekehrt können Sie, wenn Sie Protokolle über einen längeren Zeitraum aufbewahren müssen, entweder überhaupt keine Protokollrotation verwenden oder den Wert von `log_rotation_action` auf `Archive` setzen, um Protokolldateien zu komprimieren und so den insgesamt belegten Speicherplatz zu verringern.

*Relevante Konfigurationsdirektiven:*
- `logging` -> `log_rotation_action`
- `logging` -> `log_rotation_limit`

##### 9.3.4 PROTOKOLL-KÜRZUNG

Es ist auch möglich, einzelne Protokolldateien zu kürzen, wenn sie eine bestimmte Größe überschreiten, falls Sie dies benötigen oder möchten.

*Relevante Konfigurationsdirektiven:*
- `logging` -> `truncate`

##### 9.3.5 PSEUDONYMISIERUNG VON IP-ADRESSEN

Zunächst, falls Ihnen der Begriff nicht vertraut ist: „Pseudonymisierung“ bezeichnet die Verarbeitung personenbezogener Daten in einer Weise, dass sie ohne Hinzuziehung zusätzlicher Informationen nicht mehr einer bestimmten Person zugeordnet werden können, sofern diese zusätzlichen Informationen gesondert aufbewahrt werden und technischen und organisatorischen Maßnahmen unterliegen, die gewährleisten, dass die personenbezogenen Daten keiner natürlichen Person zugewiesen werden können.

Die folgenden Ressourcen können helfen, sie genauer zu erklären:
- [[johner-institut.de] Anonymisierung und Pseudonymisierung](https://www.johner-institut.de/blog/gesundheitswesen/anonymisierung-und-pseudonymisierung/)
- [[datenschutzbeauftragter-info.de] Pseudonymisierung – was ist das eigentlich?](https://www.dr-datenschutz.de/pseudonymisierung-wie-funktioniert-das-eigentlich/)
- [[Wikipedia] Anonymisierung und Pseudonymisierung](https://de.wikipedia.org/wiki/Anonymisierung_und_Pseudonymisierung)

Unter bestimmten Umständen können Sie gesetzlich verpflichtet sein, alle erhobenen, verarbeiteten oder gespeicherten personenbezogenen Daten zu anonymisieren oder zu pseudonymisieren. Obwohl dieses Konzept schon seit einiger Zeit existiert, erwähnt die GDPR/DSGVO die „Pseudonymisierung“ ausdrücklich und fördert sie besonders.

CIDRAM ist in der Lage, IP-Adressen beim Protokollieren zu pseudonymisieren, falls Sie dies benötigen oder möchten. Wenn CIDRAM IP-Adressen beim Protokollieren pseudonymisiert, werden das letzte Oktett von IPv4-Adressen und alles nach dem zweiten Teil von IPv6-Adressen durch ein „x“ ersetzt (wodurch IPv4-Adressen effektiv auf die Anfangsadresse des 24er-Subnetzes, zu dem sie gehören, und IPv6-Adressen auf die Anfangsadresse des 32er-Subnetzes, zu dem sie gehören, abgerundet werden).

*Hinweis: Der IP-Adress-Pseudonymisierungsprozess von CIDRAM hat keinen Einfluss auf die IP-Tracking-Funktion von CIDRAM. Wenn dies ein Problem für Sie darstellt, ist es möglicherweise am besten, das IP-Tracking vollständig zu deaktivieren.*

*Relevante Konfigurationsdirektiven:*
- `legal` -> `pseudonymise_ip_addresses`

##### 9.3.6 WEGLASSUNG VON PROTOKOLLINFORMATIONEN

Wenn Sie noch einen Schritt weiter gehen und verhindern möchten, dass bestimmte Arten von Informationen überhaupt protokolliert werden, ist dies ebenfalls möglich. Sehen Sie auf der Konfigurationsseite die Konfigurationsdirektive `fields` ein, um zu steuern, welche Felder in Protokolleinträgen und auf der Seite „Zugriff verweigert“ erscheinen.

![fields](https://raw.githubusercontent.com/CIDRAM/Docs/master/assets/fields.png)

*Hinweis: Es gibt keinen Grund, IP-Adressen zu pseudonymisieren, wenn sie vollständig aus den Protokollen weggelassen werden.*

*Relevante Konfigurationsdirektiven:*
- `general` -> `fields`

##### 9.3.7 STATISTIKEN

CIDRAM kann optional Statistiken erfassen, z.B. die Gesamtzahl der Blockereignisse oder CAPTCHA-Instanzen, die seit einem bestimmten Zeitpunkt aufgetreten sind. Diese Funktion ist standardmäßig deaktiviert, kann aber über die Paketkonfiguration aktiviert werden. Diese Funktion erfasst nur die Gesamtzahl der aufgetretenen Ereignisse und enthält keine Informationen zu bestimmten Ereignissen (und sollte daher nicht als PII betrachtet werden).

*Relevante Konfigurationsdirektiven:*
- `general` -> `statistics`

##### 9.3.8 VERSCHLÜSSELUNG

CIDRAM verschlüsselt weder den Cache noch Protokollinformationen. Eine [Verschlüsselung](https://de.wikipedia.org/wiki/Verschl%C3%BCsselung) von Cache und Protokollen wird möglicherweise in Zukunft eingeführt, aber derzeit gibt es dafür keine konkreten Pläne. Wenn Sie befürchten, dass unbefugte Dritte Zugriff auf Teile von CIDRAM erhalten, die PII oder vertrauliche Informationen wie den Cache oder die Protokolle enthalten können, würde ich empfehlen, CIDRAM nicht an einem öffentlich zugänglichen Ort zu installieren (z.B. installieren Sie CIDRAM außerhalb des Standardverzeichnisses `public_html` oder des Äquivalents dazu, das den meisten Standard-Webservern zur Verfügung steht), und dass für das Verzeichnis, in dem es sich befindet (insbesondere für das Vault-Verzeichnis), entsprechend restriktive Berechtigungen durchgesetzt werden. Wenn das nicht ausreicht, um Ihre Bedenken auszuräumen, konfigurieren Sie CIDRAM so, dass die Arten von Informationen, die Ihre Bedenken verursachen, gar nicht erst erfasst oder protokolliert werden (z.B. durch Deaktivieren der Protokollierung).

#### 9.4 COOKIES

CIDRAM setzt an zwei Stellen in seiner Codebasis [Cookies](https://de.wikipedia.org/wiki/HTTP-Cookie). Erstens kann CIDRAM, je nachdem, wie `lockto` konfiguriert wurde, ein Cookie setzen, um sich zu merken, wann ein Benutzer ein CAPTCHA abgeschlossen hat. Zweitens setzt CIDRAM, wenn sich ein Benutzer erfolgreich am Frontend anmeldet, ein Cookie, um sich den Benutzer für nachfolgende Anfragen merken zu können (d.h. Cookies werden verwendet, um den Benutzer für eine Anmeldesitzung zu authentifizieren).

In beiden Fällen werden Cookie-Warnungen gut sichtbar angezeigt (falls zutreffend), die den Benutzer darauf hinweisen, dass Cookies gesetzt werden, wenn er die entsprechenden Aktionen ausführt. An anderen Stellen in der Codebasis werden keine Cookies gesetzt.

*Hinweis: Die „unsichtbaren“ CAPTCHA-APIs sind in einigen Rechtsordnungen möglicherweise nicht mit den Cookie-Gesetzen vereinbar und sollten von Websites, die solchen Gesetzen unterliegen, vermieden werden. Es kann vorzuziehen sein, stattdessen die anderen bereitgestellten APIs zu verwenden oder CAPTCHAs ganz zu deaktivieren.*

*Relevante Konfigurationsdirektiven:*
- `captcha` -> `lockto`
- `captcha` -> `api`

#### 9.5 VERMARKTUNG UND WERBUNG

CIDRAM erhebt oder verarbeitet keine Informationen für Marketing- oder Werbezwecke und verkauft erhobene oder protokollierte Informationen weder, noch zieht es daraus Gewinn. CIDRAM ist kein kommerzielles Unternehmen und steht auch in keinem Zusammenhang mit kommerziellen Interessen, daher wäre es sinnlos, diese Dinge zu tun. Dies war seit Beginn des Projekts der Fall und ist es bis heute. Außerdem wäre es kontraproduktiv für den Geist und den beabsichtigten Zweck des Projekts als Ganzes, diese Dinge zu tun, und solange ich das Projekt weiter betreue, wird es nie dazu kommen.

#### 9.6 DATENSCHUTZERKLÄRUNG

Unter bestimmten Umständen können Sie gesetzlich verpflichtet sein, auf allen Seiten und Abschnitten Ihrer Website deutlich einen Link zu Ihrer Datenschutzerklärung anzuzeigen. Dies kann wichtig sein, um sicherzustellen, dass die Benutzer über Ihre genauen Datenschutzpraktiken, die Arten von personenbezogenen Daten, die Sie erheben, und die beabsichtigte Verwendung gut informiert sind. Um einen solchen Link auf der Seite „Zugriff verweigert“ von CIDRAM einbinden zu können, steht eine Konfigurationsdirektive zur Verfügung, mit der die URL Ihrer Datenschutzerklärung angegeben wird.

*Hinweis: Es wird dringend empfohlen, Ihre Seite mit der Datenschutzerklärung nicht hinter den Schutz von CIDRAM zu stellen. Wenn CIDRAM Ihre Seite mit der Datenschutzerklärung schützt und ein von CIDRAM blockierter Benutzer auf den Link zu Ihrer Datenschutzerklärung klickt, wird er einfach erneut blockiert und kann Ihre Datenschutzerklärung nicht sehen. Idealerweise sollten Sie auf eine statische Kopie Ihrer Datenschutzerklärung verlinken, z.B. eine HTML-Seite oder eine Nur-Text-Datei, die nicht durch CIDRAM geschützt ist.*

*Relevante Konfigurationsdirektiven:*
- `legal` -> `privacy_policy`

#### 9.7 GDPR/DSGVO

Die Datenschutz-Grundverordnung (DSGVO, englisch GDPR) ist eine Verordnung der Europäischen Union, die am 25. Mai 2018 in Kraft getreten ist. Das Hauptziel der Verordnung besteht darin, EU-Bürgern und -Einwohnern die Kontrolle über ihre eigenen personenbezogenen Daten zu geben und die Regelungen innerhalb der EU zu Privatsphäre und personenbezogenen Daten zu vereinheitlichen.

Die Verordnung enthält spezifische Bestimmungen zur Verarbeitung „[personenbezogener Daten](https://de.wikipedia.org/wiki/Personenbezogene_Daten)“ (PII) von „betroffenen Personen“ (jede identifizierte oder identifizierbare natürliche Person) aus oder innerhalb der EU. Um der Verordnung zu entsprechen, müssen „Unternehmen“ (im Sinne der Verordnung) und alle relevanten Systeme und Prozesse standardmäßig „[Datenschutz durch Technikgestaltung](https://digitalcourage.de/blog/2015/was-ist-privacy-design)“ umsetzen, die höchstmöglichen Datenschutzeinstellungen verwenden, die erforderlichen Schutzmaßnahmen für alle gespeicherten oder verarbeiteten Informationen umsetzen (einschließlich, aber nicht beschränkt auf die Pseudonymisierung oder vollständige Anonymisierung von Daten), klar und eindeutig angeben, welche Arten von Daten sie erheben, wie sie diese verarbeiten, aus welchen Gründen, wie lange sie diese speichern und ob sie diese Daten an Dritte weitergeben, welche Arten von Daten an Dritte weitergegeben werden, wie, warum und so weiter.

Daten dürfen nur verarbeitet werden, wenn dafür eine Rechtsgrundlage im Sinne der Verordnung besteht. Im Allgemeinen bedeutet dies, dass die Daten einer betroffenen Person nur dann rechtmäßig verarbeitet werden können, wenn dies in Erfüllung rechtlicher Verpflichtungen geschieht oder erst nachdem die betroffene Person ihre ausdrückliche, in Kenntnis der Sachlage erteilte und eindeutige Einwilligung gegeben hat.

Da sich Aspekte der Verordnung im Laufe der Zeit weiterentwickeln können, ist es, um die Verbreitung veralteter Informationen zu vermeiden, möglicherweise besser, sich über die Verordnung aus einer maßgeblichen Quelle zu informieren, anstatt die relevanten Informationen einfach hier in die Paketdokumentation aufzunehmen (die mit der Weiterentwicklung der Verordnung irgendwann veralten könnte).

[EUR-Lex](https://eur-lex.europa.eu/) (ein Teil der offiziellen Website der Europäischen Union, der Informationen zum EU-Recht bietet) stellt umfangreiche Informationen zur GDPR/DSGVO bereit, die (zum Zeitpunkt der Erstellung dieses Textes) in 24 Sprachen verfügbar sind und im PDF-Format heruntergeladen werden können. Ich empfehle auf jeden Fall, die dort bereitgestellten Informationen zu lesen, um mehr über die GDPR/DSGVO zu erfahren:
- [VERORDNUNG (EU) 2016/679 DES EUROPÄISCHEN PARLAMENTS UND DES RATES](https://eur-lex.europa.eu/legal-content/DE/TXT/?uri=celex:32016R0679)

[Intersoft Consulting](https://www.intersoft-consulting.de/) bietet ebenfalls umfangreiche Informationen zur DSGVO, die auf Deutsch und Englisch verfügbar sind und nützlich sein könnten, um mehr über die GDPR/DSGVO zu erfahren:
- [Datenschutz-Grundverordnung (EU-DSGVO) als übersichtliche Website](https://dsgvo-gesetz.de/)

Alternativ gibt es bei Wikipedia einen kurzen (nicht maßgeblichen) Überblick über die GDPR/DSGVO:
- [Datenschutz-Grundverordnung](https://de.wikipedia.org/wiki/Datenschutz-Grundverordnung)

---


### 10. <a name="SECTION10"></a>UPGRADE VON FRÜHEREN HAUPTVERSIONEN

#### 10.0 Upgrade auf CIDRAM v3

Es gibt erhebliche Unterschiede zwischen v3 und früheren Hauptversionen. Wichtig ist, dass sich die Funktionsweise der Einstiegspunkte, der Aufbau der Module und die Funktionsweise des Updaters in v3 von denen in früheren Hauptversionen unterscheiden. Aufgrund dieser Unterschiede wäre eine Neuinstallation die beste Möglichkeit, von früheren Hauptversionen auf v3 zu aktualisieren.

Wenn Sie Ihre Konfiguration und Ihre Hilfsregeln behalten möchten, rufen Sie vor Beginn des Upgrade-Vorgangs die Datensicherungsseite des Frontends auf. Von dort aus können Konfiguration und Hilfsregeln exportiert werden. Beim Exportieren wird eine Datei heruntergeladen. Nach dem Upgrade auf die neue Hauptversion können mit dieser Datei die zuvor exportierten Daten in die Installation importiert werden.

Aufgrund von Änderungen am Aufbau der Module müssten Module, die für frühere Hauptversionen vorgesehen waren, umgeschrieben werden, damit sie in v3 ordnungsgemäß funktionieren. Eine direkte Migration funktioniert nicht. Dasselbe gilt für Ereignisse.

Der Aufbau der Signaturdateien hat sich nicht geändert, sodass Signaturdateien, die für frühere Hauptversionen gedacht waren, ohne zu erwartende Probleme direkt nach v3 migriert werden können.

Seit v3 haben Module, Signaturdateien und Ereignisse jeweils eigene Verzeichnisse (in v3 würden sie also jeweils in ihre eigenen Verzeichnisse und nicht in das Stammverzeichnis des Vaults gehören).

Einige der für frühere Hauptversionen öffentlich verfügbaren Signaturdateien, Module und Blocklisten sind veraltet, sodass nicht alles für v3 verfügbar sein wird. In den meisten Fällen werden sie aufgrund neuer Funktionen und Kernfunktionalität, die seit v3 hinzugefügt wurden, ohnehin nicht benötigt.

Es gibt einige subtile Änderungen am Aufbau der Hilfsregeln und an der Konfiguration, aber wenn Sie die Import-/Export-Funktion auf der Datensicherungsseite des Frontends verwenden, müssen Sie nichts manuell umschreiben, anpassen oder neu erstellen. Beim Import weiß CIDRAM, was benötigt wird, und erledigt dies automatisch für Sie.

Eine Liste der mit v3 eingeführten Änderungen (z.B. hinzugefügte oder entfernte Funktionen) finden Sie im [Änderungsprotokoll von v3](https://github.com/CIDRAM/CIDRAM/blob/v3/Changelog.md#v300).

#### 10.1 Upgrade auf CIDRAM v4 von einer Version vor CIDRAM v3

Siehe oben: Eine Neuinstallation wird empfohlen.

#### 10.2 Upgrade auf CIDRAM v4 von CIDRAM v3

1. Gehen Sie zunächst zur Aktualisierungsseite des Frontends und installieren Sie alle verfügbaren Aktualisierungen. Dadurch wird sichergestellt, dass kürzlich geschriebener Code, der für ein korrektes Upgrade der Hauptversionen erforderlich sein könnte, dem Updater zur Verfügung steht, und es verringert auch den Arbeitsaufwand, den der Updater beim späteren Upgrade der Hauptversionen leisten muss.

2. Gehen Sie zur Konfigurationsseite des Frontends und suchen Sie nach __`frontend➡remotes`__. Ändern Sie in der Liste `/v3/` in `/v4/`. Klicken Sie auf „Aktualisieren“, um Ihre Konfiguration zu speichern. Diese Änderung weist den Updater an, bei der Suche nach Updates die gewünschte Hauptversion anzusteuern.

3. Gehen Sie zur Datensicherungsseite des Frontends. Wählen Sie „Exportieren“, aktivieren Sie die Kontrollkästchen für Konfiguration, Statistiken und Hilfsregeln und drücken Sie anschließend „OK“, um eine Sicherung herunterzuladen. Es gab einige Änderungen. Z.B. wurde die Aktion „nicht protokollieren“ aus den Hilfsregeln entfernt (die Option „Protokollierung unterdrücken“ kann stattdessen verwendet werden, um dasselbe zu erreichen). Sie müssen diese Sicherung nach dem Upgrade wieder in CIDRAM importieren.

4. Gehen Sie zurück zur Aktualisierungsseite des Frontends. Aktualisierungen für die neue Hauptversion sollten nun erscheinen. Um Zeitüberschreitungen zu vermeiden, versuchen Sie, vor dem Aktualisieren aller Komponenten zunächst nur den CIDRAM-Core oder das CIDRAM-Frontend zu aktualisieren (da beide voneinander abhängig sind, sollte die Aktualisierung eines davon ohnehin automatisch beide aktualisieren). Da sich die Seitenstruktur und das CSS-Styling des Frontends zwischen den Hauptversionen erheblich geändert haben, kann es nach der Aktualisierung zunächst kaputt aussehen; das ist zu erwarten. Gehen Sie zu einer beliebigen anderen Seite des Frontends und drücken Sie Strg+F5, um einen Hard-Refresh durchzuführen (d.h. eine Aktualisierung, bei der der Browser eine neue Kopie des CSS-Stylings und anderer Dateien abruft, anstatt sich auf seinen Cache zu verlassen). Die Seitenstruktur und das CSS-Styling sollten dann korrekt angezeigt werden. Wenn dies nicht der Fall ist, leeren Sie den Cache Ihres Browsers.

5. Nachdem der Core und das Frontend aktualisiert wurden und die Seitenstruktur und das CSS-Styling korrekt angezeigt werden, können Sie alles andere aktualisieren. Gehen Sie zurück zur Aktualisierungsseite des Frontends und klicken Sie, wenn Sie die Schaltfläche oben auf der Seite sehen, auf „Aktualisieren alles“.

6. Um sicherzustellen, dass keine fehlerhaften Aktualisierungen oder beschädigten Dateien in der Installation verbleiben und alles so ist, wie es sein sollte, klicken Sie auf „Reparieren alles“. Dies ist selten wirklich notwendig, aber eine sinnvolle Vorsichtsmaßnahme.

7. Gehen Sie zurück zur Datensicherungsseite des Frontends. Wählen Sie „Importieren“, aktivieren Sie die Kontrollkästchen für Konfiguration, Statistiken und Hilfsregeln, klicken Sie auf die Schaltfläche zum Auswählen einer Datei, suchen und wählen Sie die zuvor heruntergeladene Sicherung aus und drücken Sie „OK“, um diese Sicherung zu importieren. CIDRAM nimmt automatisch alle erforderlichen Anpassungen vor, um die Änderungen zu berücksichtigen.

8. Nachdem Sie die Hauptversionen erfolgreich aktualisiert haben, möchten Sie möglicherweise kurz die Konfigurationsseite des Frontends erkunden, da die neue Hauptversion Änderungen eingeführt hat (z.B. neu eingeführte Funktionen). Davon abgesehen haben Sie das Upgrade abgeschlossen. Die neue Hauptversion führt keine Änderungen an Signaturdateien, Modulen oder Ereignissen ein, sodass Sie sich darüber beim Upgrade keine Sorgen machen müssen.

Eine Liste der mit v4 eingeführten Änderungen (z.B. hinzugefügte oder entfernte Funktionen) finden Sie im [Änderungsprotokoll von v4](https://github.com/CIDRAM/CIDRAM/blob/v4/Changelog.md#v400).

---


Zuletzt aktualisiert: 2. Januar 2027 (2027.01.02).

## Documentatie voor CIDRAM v4 (Nederlands).

### Inhoud
- 1. [PREAMBULE](#user-content-SECTION1)
- 2. [HOE TE INSTALLEREN](#user-content-SECTION2)
- 3. [HOE TE GEBRUIKEN](#user-content-SECTION3)
- 4. [FRONT-ENDBEHEER](#user-content-SECTION4)
- 5. [CONFIGURATIEOPTIES](#user-content-SECTION5)
- 6. [SIGNATUREFORMAAT](#user-content-SECTION6)
- 7. [BEKENDE COMPATIBILITEITSPROBLEMEN](#user-content-SECTION7)
- 8. [VEELGESTELDE VRAGEN (FAQ)](#user-content-SECTION8)
- 9. [JURIDISCHE INFORMATIE](#user-content-SECTION9)
- 10. [UPGRADEN VAN EERDERE HOOFDVERSIES](#user-content-SECTION10)

*Regarding translations: My native language is English. Because this is a free and open-source hobby project which generates zero income, and translatable content is likely to change as the features and functionality supported by the project change, it doesn't make sense for me to spend money on translations. Because I'm the sole author/developer/maintainer for the project and I'm not a polyglot, any translations I produce are very likely to contain errors. Unfortunately, that isn't likely to change. If you find any such errors, your help in correcting them would be very much appreciated. Pull requests are invited and encouraged. Otherwise, if you find these errors too difficult to work with, please refer to the original English source. If a translation is incomprehensible beyond repair, let me know which, and I can delete it. If you're not sure how to create a pull request, please ask; I can help.*

---


### 1. <a name="SECTION1"></a>PREAMBULE

CIDRAM (Classless Inter-Domain Routing Access Manager) is een PHP-script dat is ontworpen om websites te beschermen door verzoeken te blokkeren die afkomstig zijn van IP-adressen die worden beschouwd als bronnen van ongewenst verkeer, waaronder (maar niet beperkt tot) verkeer van niet-menselijke toegangspunten, clouddiensten, spambots, scrapers, enz. Het doet dit door de mogelijke CIDR's te berekenen van de IP-adressen van binnenkomende verzoeken, en vervolgens te proberen deze mogelijke CIDR's te vergelijken met zijn signatuurbestanden (deze signatuurbestanden bevatten lijsten van CIDR's van IP-adressen die worden beschouwd als bronnen van ongewenst verkeer); Als er overeenkomsten worden gevonden, worden de verzoeken geblokkeerd.

[CIDRAM](https://cidram.github.io/) COPYRIGHT 2016 en verder GNU/GPLv2 van [Caleb M (Maikuolan)](https://github.com/Maikuolan).

Dit script is vrije software; u kunt het herdistribueren en/of wijzigen onder de voorwaarden van de GNU General Public License zoals gepubliceerd door de Free Software Foundation; ofwel versie 2 van de Licentie, of (naar uw keuze) enige latere versie. Dit script wordt gedistribueerd in de hoop dat het nuttig zal zijn, maar ZONDER ENIGE GARANTIE; zonder zelfs de impliciete garantie van VERKOOPBAARHEID of GESCHIKTHEID VOOR EEN BEPAALD DOEL. Zie de GNU General Public License voor meer informatie, die te vinden is in het bestand `LICENSE.txt` en ook beschikbaar is via:
- <https://www.gnu.org/licenses/>.
- <https://opensource.org/licenses/>.

CIDRAM kan hier gratis worden gedownload:
- [GitHub](https://github.com/CIDRAM/CIDRAM).
- [Bitbucket](https://bitbucket.org/Maikuolan/cidram).
- [Codeberg](https://codeberg.org/Maikuolan/CIDRAM).

Dit document en verschillende vertalingen ervan kunnen hier gevonden worden:
- [GitHub](https://github.com/CIDRAM/Docs).
- [Bitbucket](https://bitbucket.org/Maikuolan/cidram-docs).
- [Codeberg](https://codeberg.org/Maikuolan/CIDRAM-Docs).

---


### 2. <a name="SECTION2"></a>HOE TE INSTALLEREN

#### 2.0 HANDMATIG INSTALLEREN

Ten eerste hebt u een nieuwe kopie van CIDRAM nodig. U kunt een archief van de nieuwste versie van CIDRAM downloaden uit de [CIDRAM/CIDRAM](https://github.com/CIDRAM/CIDRAM)-repository. In het bijzonder hebt u een nieuwe kopie van de "vault"-map nodig (alles uit het archief behalve de "vault"-map en de inhoud ervan kan veilig worden verwijderd of genegeerd).

Vóór v3 was het nodig om CIDRAM ergens in uw openbare root te installeren om toegang te krijgen tot de CIDRAM-front-end. Vanaf v3 is dat echter niet meer nodig, en om de veiligheid te maximaliseren en ongeoorloofde toegang tot CIDRAM en zijn bestanden te voorkomen, wordt aanbevolen om CIDRAM in plaats daarvan *buiten* uw openbare root te installeren. U kunt CIDRAM installeren waar u wilt, zolang de locatie toegankelijk is voor PHP en redelijk veilig is. Het is ook niet meer nodig om de naam van de "vault"-map te behouden, dus u kunt de "vault"-map hernoemen naar elke gewenste naam (maar voor het gemak zal de documentatie ernaar blijven verwijzen als de "vault"-map).

Wanneer u klaar bent, uploadt u de "vault"-map naar de gekozen locatie en zorgt u ervoor dat deze de benodigde machtigingen heeft, zodat PHP naar de map kan schrijven (afhankelijk van het systeem hoeft u soms niets te doen, soms moet u CHMOD 755 op de map instellen, of als er problemen zijn met 755, kunt u 777 proberen, maar 777 wordt niet aanbevolen omdat het minder veilig is).

Om CIDRAM in staat te stellen uw codebase of CMS te beschermen, moet u vervolgens een "ingangspunt" maken. Zo'n ingangspunt bestaat uit drie dingen:

1. Opname van het "loader.php"-bestand op een geschikt punt in uw codebase of CMS.
2. Instantiatie van de CIDRAM core.
3. Aanroepen van de "protect"-methode.

Een eenvoudig voorbeeld:

```PHP
<?php
require_once '/path/to/the/vault/directory/loader.php';
(new \CIDRAM\CIDRAM\Core())->protect();
```

Als u een Apache-webserver gebruikt en toegang hebt tot `php.ini`, kunt u de `auto_prepend_file`-richtlijn gebruiken om CIDRAM uit te voeren vóór elk PHP-verzoek. In dat geval is de meest geschikte plaats om uw ingangspunt te maken een eigen bestand, en u verwijst dan naar dat bestand in de `auto_prepend_file`-richtlijn.

Voorbeeld:

`auto_prepend_file = "/path/to/your/entrypoint.php"`

Of dit in het `.htaccess`-bestand:

`php_value auto_prepend_file "/path/to/your/entrypoint.php"`

In andere gevallen is de meest geschikte plaats om uw ingangspunt te maken zo vroeg mogelijk in uw codebase of CMS, zodat het altijd wordt geladen wanneer iemand een willekeurige pagina op uw website opvraagt. Als uw codebase een "bootstrap" gebruikt, is helemaal aan het begin van uw "bootstrap"-bestand een goed voorbeeld. Als uw codebase een centraal bestand heeft dat verantwoordelijk is voor de verbinding met uw database, is helemaal aan het begin van dat centrale bestand een ander goed voorbeeld.

#### 2.1 INSTALLEREN MET COMPOSER

[CIDRAM is geregistreerd bij Packagist](https://packagist.org/packages/cidram/cidram), en dus, als u bekend bent met Composer, kunt u Composer gebruiken om CIDRAM te installeren.

`composer require cidram/cidram`

#### 2.2 INSTALLEREN VOOR WORDPRESS

[CIDRAM is geregistreerd als plugin in de WordPress-plugindatabase](https://wordpress.org/plugins/cidram/), en u kunt CIDRAM rechtstreeks vanaf het plugin-dashboard installeren. U kunt het op dezelfde manier installeren als elke andere plugin, en er zijn geen extra stappen nodig.

*Waarschuwing: Het bijwerken van CIDRAM via het plugin-dashboard resulteert in een schone installatie! Als u uw installatie hebt aangepast (uw configuratie hebt gewijzigd, modules hebt geïnstalleerd, enz.), gaan deze aanpassingen verloren bij het bijwerken via het plugin-dashboard! Logbestanden gaan ook verloren bij het bijwerken via het plugin-dashboard! Om logbestanden en aanpassingen te bewaren, werkt u bij via de updates-pagina van de CIDRAM-front-end.*

#### 2.3 CONFIGURATIE EN PERSONALISATIE

Het wordt ten zeerste aanbevolen om de configuratie van uw nieuwe installatie te bekijken en deze aan uw behoeften aan te passen. Mogelijk wilt u ook aanvullende modules of signatuurbestanden installeren, aanvullende regels maken, of andere aanpassingen doorvoeren, zodat uw installatie het beste aansluit bij uw wensen. Ik raad aan om de front-end te gebruiken om deze dingen te doen.

Overweeg als voorzorgsmaatregel om vóór ingrijpende wijzigingen uw eigen IP-adres op de witte lijst te zetten en een back-up van uw configuratie te exporteren. Als u uzelf ooit blokkeert of buitensluit, zie dan [Ik heb mezelf geblokkeerd of buitengesloten van mijn eigen CIDRAM-installatie! Hoe kan ik herstellen?](#user-content-RECOVERY)

---


### 3. <a name="SECTION3"></a>HOE TE GEBRUIKEN

CIDRAM zou ongewenste verzoeken aan uw website automatisch moeten blokkeren zonder enige handmatige hulp, afgezien van de eerste installatie.

U kunt uw configuratie aanpassen, en ook welke CIDR's worden geblokkeerd, door uw configuratiebestand en/of uw signatuurbestanden te wijzigen.

CIDRAM kan handmatig of via de frontend worden bijgewerkt. CIDRAM kan ook worden bijgewerkt via Composer of WordPress, indien oorspronkelijk via die middelen geïnstalleerd.

---


### 4. <a name="SECTION4"></a>FRONT-ENDBEHEER

#### 4.0 WAT IS DE FRONT-END?

De front-end biedt een gemakkelijke manier om uw CIDRAM-installatie te onderhouden, beheren en bij te werken. U kunt logbestanden bekijken, delen en downloaden via de logs-pagina, u kunt de configuratie wijzigen via de configuratiepagina, u kunt componenten installeren en verwijderen via de updates-pagina, en u kunt bestanden in uw vault uploaden, downloaden en wijzigen via de bestandsbeheerder.

#### 4.1 HOE TOEGANG TE KRIJGEN TOT DE FRONT-END.

Net als bij het beschermen van uw website moet u ook een ingangspunt maken om toegang te krijgen tot de front-end. Zo'n ingangspunt bestaat uit drie dingen:

1. Opname van het "loader.php"-bestand op een geschikt punt in uw codebase of CMS.
2. Instantiatie van de CIDRAM-front-end.
3. Aanroepen van de "view"-methode.

Een eenvoudig voorbeeld:

```PHP
<?php
require_once '/path/to/the/vault/directory/loader.php';
(new \CIDRAM\CIDRAM\FrontEnd())->view();
```

De "FrontEnd"-klasse breidt de "Core"-klasse uit, wat inhoudt dat u desgewenst de "protect"-methode kunt aanroepen vóór de "view"-methode, om te voorkomen dat mogelijk ongewenst verkeer toegang krijgt tot de front-end. Dit is geheel optioneel.

Een eenvoudig voorbeeld:

```PHP
<?php
require_once '/path/to/the/vault/directory/loader.php';
$CIDRAM = new \CIDRAM\CIDRAM\FrontEnd();
$CIDRAM->protect();
$CIDRAM->view();
```

De meest geschikte plaats om een ingangspunt voor de front-end te maken is in een eigen, speciaal bestand. In tegenstelling tot uw eerder gemaakte ingangspunt, wilt u dat uw front-end-ingangspunt alleen toegankelijk is door rechtstreeks het bestand op te vragen waarin het zich bevindt, dus in dit geval wilt u geen `auto_prepend_file` of `.htaccess` gebruiken.

Nadat u uw front-end-ingangspunt hebt gemaakt, opent u het met uw browser. Er moet een inlogpagina worden weergegeven. Voer op de inlogpagina de standaard gebruikersnaam en het standaard wachtwoord (admin/password) in en druk op de inlogknop.

Notitie: Nadat u voor de eerste keer bent ingelogd, moet u onmiddellijk uw gebruikersnaam en wachtwoord wijzigen, om ongeautoriseerde toegang tot de front-end te voorkomen! Dit is zeer belangrijk, want het is mogelijk om via de front-end willekeurige PHP-code naar uw website te uploaden.

Voor optimale beveiliging wordt het ook ten zeerste aanbevolen om "tweefactorauthenticatie" voor alle front-end-accounts in te schakelen (instructies hieronder).

#### 4.2 HOE DE FRONT-END TE GEBRUIKEN.

Op elke pagina van de front-end staan instructies die uitleggen hoe u deze correct gebruikt en waarvoor deze bedoeld is. Als u meer uitleg of speciale hulp nodig hebt, neem dan contact op met de ondersteuning. Als alternatief zijn er enkele demonstratievideo's beschikbaar op YouTube.

#### 4.3 TWEEFACTORAUTHENTICATIE

Het is mogelijk om de front-end veiliger te maken door tweefactorauthenticatie ("2FA") in te schakelen. Bij het inloggen met een account waarvoor 2FA is ingeschakeld, wordt een e-mail verzonden naar het e-mailadres dat aan dat account is gekoppeld. Deze e-mail bevat een "2FA-code", die de gebruiker vervolgens moet invoeren, naast de gebruikersnaam en het wachtwoord, om met dat account te kunnen inloggen. Dit betekent dat het verkrijgen van een accountwachtwoord niet genoeg is voor een aanvaller om zich bij dat account aan te melden, omdat deze ook toegang moet hebben tot het e-mailadres dat aan dat account is gekoppeld om de aan de sessie gekoppelde 2FA-code te ontvangen, wat de front-end veiliger maakt.

Om tweefactorauthenticatie in te schakelen, installeert u eerst de PHPMailer-component via de updates-pagina van de front-end. CIDRAM gebruikt PHPMailer voor het verzenden van e-mails.

Nadat u PHPMailer hebt geïnstalleerd, moet u de configuratierichtlijnen voor PHPMailer invullen via de configuratiepagina of het configuratiebestand van CIDRAM. Meer informatie over deze configuratierichtlijnen is opgenomen in de configuratiesectie van dit document. Nadat u de configuratierichtlijnen voor PHPMailer hebt ingevuld, stelt u `enable_two_factor` in op `true`. Tweefactorauthenticatie zou nu moeten zijn ingeschakeld.

Vervolgens moet u een e-mailadres koppelen aan een account, zodat CIDRAM weet waar 2FA-codes naartoe moeten worden verzonden bij het inloggen met dat account. Gebruik hiervoor het e-mailadres als gebruikersnaam voor het account (bijv. `foo@bar.tld`), of neem het e-mailadres op als onderdeel van de gebruikersnaam, op dezelfde manier als bij het normaal verzenden van een e-mail (bijv. `Foo Bar <foo@bar.tld>`).

Notitie: Het beschermen van uw vault tegen ongeautoriseerde toegang (bijv. door de beveiliging van uw server en de openbare toegangsrechten te versterken) is hier bijzonder belangrijk, omdat ongeautoriseerde toegang tot uw configuratiebestand (dat in uw vault is opgeslagen) uw uitgaande SMTP-instellingen (inclusief SMTP-gebruikersnaam en -wachtwoord) zou kunnen blootstellen. U moet ervoor zorgen dat uw vault goed is beveiligd voordat u tweefactorauthenticatie inschakelt. Als u dit niet kunt doen, moet u op zijn minst een nieuw e-mailaccount speciaal voor dit doel aanmaken, om de risico's van blootgestelde SMTP-instellingen te verminderen.

---


### 5. <a name="SECTION5"></a>CONFIGURATIEOPTIES

Hieronder volgt een lijst van de richtlijnen die voor CIDRAM beschikbaar zijn in het configuratiebestand `config.yml`, samen met een beschrijving van het doel van deze richtlijnen.

```
Configuratie (v4)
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

#### "general" (Categorie)
Algemene configuratie (elke kernconfiguratie die niet tot andere categorieën behoort).

##### "stages" `[string]`
- Controles voor de fasen van de uitvoeringsketen (of ze zijn ingeschakeld, of fouten worden geregistreerd, enz.).

```
stages───[Deze fase inschakelen?]─[Moeten fouten die tijdens deze fase worden gegenereerd, worden gelogd?]─[Moeten overtredingen die tijdens deze fase worden gegenereerd, meetellen voor IP-tracking?]
├─BanCheck ("Controleer of verbannen")
├─Tests ("Signatuurbestandtests uitvoeren")
├─Modules ("Modules uitvoeren")
├─SearchEngineVerification ("Zoekmachineverificatie uitvoeren")
├─SocialMediaVerification ("Verificatie van sociale media uitvoeren")
├─OtherVerification ("Andere verificatie uitvoeren")
├─Aux ("Aanvullende regels uitvoeren")
├─Tracking ("IP-tracking uitvoeren")
├─RL ("Rate limiting uitvoeren")
├─CAPTCHA ("CAPTCHA's inzetten (geblokkeerde verzoeken)")
├─Reporting ("Rapportage uitvoeren")
├─Statistics ("Statistieken bijwerken")
├─Webhooks ("Webhooks uitvoeren")
├─TriggerNotifications ("Verwerk de wachtrij van triggermelding e-mails")
├─PrepareFields ("Velden voorbereiden voor uitvoer en logs")
├─Output ("Uitvoer genereren (geblokkeerde verzoeken)")
├─WriteLogs ("Schrijf naar logs (geblokkeerde verzoeken)")
├─Terminate ("Beëindig het verzoek (geblokkeerde verzoeken)")
├─AuxRedirect ("Omleiden volgens aanvullende regels")
└─NonBlockedCAPTCHA ("CAPTCHA's inzetten (niet-geblokkeerde verzoeken)")
```

##### "fields" `[string]`
- Controles voor de velden tijdens blokgebeurtenissen (wanneer een verzoek wordt geblokkeerd).

```
fields───[Moet dit veld in logs verschijnen?]─[Moet dit veld verschijnen op de pagina "Toegang Geweigerd"?]─[Dit veld weglaten als het leeg is?]
├─ID ("ID")
├─ScriptIdent ("Scriptversie")
├─DateTime ("Datum/Tijd")
├─IPAddr ("IP-adres")
├─IPAddrResolved ("IP-adres (opgelost)")
├─Query ("Query")
├─Referrer ("Verwijzer")
├─UA ("Gebruikersagent")
├─UALC ("Gebruikersagent (kleine letters)")
├─SignatureCount ("Aantal signatures")
├─Signatures ("Verwijzing naar signatures")
├─WhyReason ("Waarom geblokkeerd")
├─ReasonMessage ("Waarom geblokkeerd (gedetailleerd)")
├─rURI ("Gereconstrueerde URI")
├─Infractions ("Overtredingen")
├─ASNLookup ("** ASN opzoeken")
├─CCLookup ("** Landcode opzoeken")
├─Verified ("Geverifieerde identiteit")
├─Expired ("Verlopen")
├─Ignored ("Genegeerd")
├─Request_Method ("Verzoekmethode")
├─Protocol ("Protocol")
├─SEC_CH_UA_PLATFORM ("!! SEC_CH_UA_PLATFORM")
├─SEC_CH_UA_MOBILE ("!! SEC_CH_UA_MOBILE")
├─SEC_CH_UA ("!! SEC_CH_UA")
├─Hostname ("Hostname")
├─CAPTCHA ("CAPTCHA-status")
├─Inspection ("* Inspectie van de voorwaarden")
└─ClientL10NAccepted ("Taalresolutie")
```

* Alleen bedoeld voor het debuggen van aanvullende regels. Niet weergegeven voor geblokkeerde gebruikers.

** Vereist ASN-opzoekfunctionaliteit (bijv. via de BGPView-module, de IP-API-module, de IP2Location.io-module, or de VPNDetection-module).

!! Dit is een clienthint met een lage entropie. Clienthints zijn een nieuwe, experimentele webtechnologie die nog niet breed wordt ondersteund door alle browsers en grote clients. *Zie: <a href="https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Sec-CH-UA#browser_compatibility" dir="ltr" hreflang="en-US" rel="noopener noreferrer external" target="_blank">Sec-CH-UA - HTTP | MDN</a>.* Clienthints kunnen nuttig zijn voor het nemen van vingerafdrukken, maar omdat ze niet breed worden ondersteund, mag er niet van worden uitgegaan of op worden vertrouwd dat ze in verzoeken aanwezig zullen zijn (d.w.z. blokkeren op basis van hun afwezigheid is een slecht idee).

##### "timezone" `[string]`
- Dit wordt gebruikt om de te gebruiken tijdzone op te geven (bijv. Africa/Cairo, America/New_York, Asia/Tokyo, Australia/Perth, Europe/Berlin, Pacific/Guam, enz.). Geef "SYSTEM" op om PHP dit automatisch voor u te laten afhandelen.

```
timezone
├─SYSTEM ("De standaardtijdzone van het systeem gebruiken.")
├─UTC ("UTC")
└─…Anders
```

##### "time_offset" `[int]`
- Tijdzone-offset in minuten.

##### "time_format" `[string]`
- De datumnotatie die door CIDRAM wordt gebruikt. Extra opties kunnen op aanvraag worden toegevoegd.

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
└─…Anders
```

__*Tijdelijke aanduiding – Uitleg – Voorbeeld gebaseerd op 2024-04-30T18:27:49+08:00.*__<br />
`{yyyy}` – Het jaartal – B.v., 2024.<br />
`{yy}` – Het afgekorte jaartal – B.v., 24.<br />
`{Mon}` – De afgekorte naam van de maand (in het Engels) – B.v., Apr.<br />
`{mm}` – De maand met voorloopnullen – B.v., 04.<br />
`{m}` – De maand – B.v., 4.<br />
`{Day}` – De afgekorte naam van de dag (in het Engels) – B.v., Tue.<br />
`{dd}` – De dag met voorloopnullen – B.v., 30.<br />
`{d}` – De dag – B.v., 30.<br />
`{hh}` – Het uur met voorloopnullen (gebruikt 24-uurs tijd) – B.v., 18.<br />
`{h}` – Het uur (gebruikt 24-uurs tijd) – B.v., 18.<br />
`{ii}` – De minuut met voorloopnullen – B.v., 27.<br />
`{i}` – De minuut – B.v., 27.<br />
`{ss}` – De seconde met voorloopnullen – B.v., 49.<br />
`{s}` – De seconde – B.v., 49.<br />
`{tz}` – De tijdzone (zonder dubbele punt) – B.v., +0800.<br />
`{t:z}` – De tijdzone (met dubbele punt) – B.v., +08:00.

##### "ipaddr" `[string]`
- Waar is het IP-adres van inkomende verzoeken te vinden? Handig voor diensten zoals Cloudflare. Standaard = REMOTE_ADDR. WAARSCHUWING: Verander dit niet, tenzij u de gevolgen begrijpt.

```
ipaddr
├─HTTP_INCAP_CLIENT_IP ("HTTP_INCAP_CLIENT_IP (Incapsula)")
├─HTTP_CF_CONNECTING_IP ("HTTP_CF_CONNECTING_IP (Cloudflare)")
├─CF-Connecting-IP ("CF-Connecting-IP (Cloudflare)")
├─HTTP_X_FORWARDED_FOR ("HTTP_X_FORWARDED_FOR (Cloudbric)")
├─X-Forwarded-For ("X-Forwarded-For (Squid)")
├─Forwarded ("Forwarded")
├─REMOTE_ADDR ("REMOTE_ADDR (Standaard)")
└─…Anders
```

Zie ook:
- [NGINX Reverse Proxy](https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/)
- [Squid forwarded_for configuration directive](https://www.squid-cache.org/Doc/config/forwarded_for/)
- [Forwarded - HTTP \| MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Forwarded)

##### "http_response_header_code" `[int]`
- Welk HTTP-statusbericht moet CIDRAM verzenden bij het blokkeren van verzoeken?

```
http_response_header_code───[Standaard]─[Wettelijke]─[Verbannen]
├─200 ("200 OK"): Minst robuust, maar meest gebruiksvriendelijk. Geautomatiseerde verzoeken
│ zullen dit antwoord hoogstwaarschijnlijk interpreteren als een indicatie dat
│ het verzoek succesvol was. Aanbevolen voor niet-geblokkeerde verzoeken.
├─403 ("403 Forbidden (Verboden)"): Robuuster, maar minder gebruiksvriendelijk. Aanbevolen voor de meeste
│ algemene omstandigheden.
├─410 ("410 Gone (Weg)"): Kan problemen veroorzaken bij het oplossen van valse positieven, omdat
│ sommige browsers dit statusbericht in de cache opslaan en geen volgende
│ verzoeken verzenden, zelfs niet nadat de blokkering is opgeheven. Kan in
│ sommige contexten, voor bepaalde soorten verkeer, de meeste voorkeur
│ verdienen.
├─418 ("418 I'm a teapot (Ik ben een theepot)"): Verwijst naar een 1-aprilgrap (<a href="https://tools.ietf.org/html/rfc2324"
│ dir="ltr" hreflang="en-US" rel="noopener noreferrer external"
│ target="_blank">RFC 2324</a>). Het is zeer onwaarschijnlijk dat deze door
│ een client, bot, browser, of anderszins wordt begrepen. Geleverd voor
│ amusement en gemak, maar over het algemeen niet aanbevolen.
├─451 ("451 Unavailable For Legal Reasons (Om juridische redenen onbeschikbaar)"): Aanbevolen bij blokkering voornamelijk om juridische redenen. Niet
│ aanbevolen in andere contexten.
└─503 ("503 Service Unavailable (Dienst onbeschikbaar)"): Meest robuust, maar minst gebruiksvriendelijk. Aanbevolen wanneer u wordt
  aangevallen, of wanneer u te maken hebt met extreem hardnekkig ongewenst
  verkeer.
```

__1.__ Wanneer de "stille modus" actief is, wordt het door `general➡silent_mode_response_header_code` gedefinieerde HTTP-statusbericht gebruikt (dit heeft de hoogste prioriteit).

__2.__ Wanneer de aanvragende entiteit is verbannen vanwege overschrijding van de overtredingslimiet, wordt het HTTP-statusbericht voor "verbannen" gebruikt.

__3.__ Wanneer geblokkeerd vanwege rate limiting, wordt 429 gebruikt, of wanneer geblokkeerd vanwege resourceconflicten, wordt het HTTP-statusbericht gedefinieerd door `signatures➡conflict_response` gebruikt (rate limiting en resourceconflicten hebben in deze context gelijke prioriteit).

__4.__ Wanneer geblokkeerd vanwege een aanvullende regel die een "HTTP-statuscode overschrijven" instelt, wordt die HTTP-statuscode overschrijven gebruikt.

__5.__ Wanneer geblokkeerd vanwege juridische redenen (d.w.z. wanneer geblokkeerd vanwege een aangepaste signature die het stenowoord "wettelijke" gebruikt), wordt het HTTP-statusbericht voor "wettelijke" gebruikt.

__6.__ Voor alle andere geblokkeerde verzoeken wordt het HTTP-statusbericht voor "standaard" gebruikt (dit heeft de laagste prioriteit).

##### "silent_mode" `[string]`
- Moet CIDRAM geblokkeerde toegangspogingen stilzwijgend omleiden in plaats van de pagina "Toegang Geweigerd" weer te geven? Zo ja, geef de locatie op waarnaar geblokkeerde toegangspogingen moeten worden omgeleid. Zo nee, laat deze variabele leeg.

##### "silent_mode_response_header_code" `[int]`
- Welk HTTP-statusbericht moet CIDRAM verzenden bij het stilzwijgend omleiden van geblokkeerde toegangspogingen?

```
silent_mode_response_header_code
├─301 ("301 Moved Permanently (Permanent verhuisd)"): Instrueert de client dat de omleiding PERMANENT is, en dat de verzoekmethode
│ die wordt gebruikt voor de omleiding KAN verschillen van de verzoekmethode
│ die wordt gebruikt voor het oorspronkelijke verzoek.
├─302 ("302 Found (Gevonden)"): Instrueert de client dat de omleiding TIJDELIJK is, en dat de verzoekmethode
│ die wordt gebruikt voor de omleiding KAN verschillen van de verzoekmethode
│ die wordt gebruikt voor het oorspronkelijke verzoek.
├─307 ("307 Temporary Redirect (Tijdelijke omleiding)"): Instrueert de client dat de omleiding TIJDELIJK is, en dat de verzoekmethode
│ die wordt gebruikt voor de omleiding NIET mag verschillen van de
│ verzoekmethode die wordt gebruikt voor het oorspronkelijke verzoek.
└─308 ("308 Permanent Redirect (Permanente omleiding)"): Instrueert de client dat de omleiding PERMANENT is, en dat de verzoekmethode
  die wordt gebruikt voor de omleiding NIET mag verschillen van de
  verzoekmethode die wordt gebruikt voor het oorspronkelijke verzoek.
```

Ongeacht hoe we de client instrueren, is het belangrijk om te onthouden dat we uiteindelijk geen controle hebben over wat de client verkiest te doen, en dat er geen enkele garantie is dat de client onze instructies zal opvolgen.

##### "lang" `[string]`
- Geef de standaardtaal voor CIDRAM op.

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

##### "lang_override" `[bool]`
- Waar mogelijk lokaliseren volgens HTTP_ACCEPT_LANGUAGE? True = Ja [Standaard]; False = Nee.

##### "numbers" `[string]`
- Hoe wilt u dat getallen worden weergegeven? Selecteer het voorbeeld dat u het meest correct lijkt.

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

##### "emailaddr" `[string]`
- Als u wilt, kunt u hier een e-mailadres opgeven dat aan gebruikers wordt getoond wanneer ze worden geblokkeerd, zodat ze contact kunnen opnemen voor ondersteuning wanneer ze ten onrechte worden geblokkeerd. WAARSCHUWING: Elk e-mailadres dat u hier opgeeft, zal vrijwel zeker door spambots en scrapers worden verzameld. Als u een adres opgeeft, wordt ten zeerste aanbevolen een wegwerpadres te gebruiken, of een adres waarbij het ontvangen van spam geen probleem is (d.w.z. niet uw primaire persoonlijke of zakelijke adres).

##### "emailaddr_display_style" `[string]`
- Hoe zou u het e-mailadres voor gebruikers willen aanbieden?

```
emailaddr_display_style
├─default ("Klikbare link")
└─noclick ("Niet-klikbare tekst")
```

##### "default_dns" `[string]`
- Een lijst met DNS-servers die worden gebruikt voor hostnaamlookups. WAARSCHUWING: Verander dit niet, tenzij u de gevolgen begrijpt.

__FAQ.__ *<a href="https://github.com/CIDRAM/Docs/blob/master/readme.nl.md#user-content-WHAT_CAN_I_USE_FOR_DEFAULT_DNS" hreflang="nl-NL">Wat kan ik gebruiken voor "default_dns"?</a>*

##### "default_algo" `[string]`
- Definieert welk algoritme u wilt gebruiken voor alle toekomstige wachtwoorden en sessies.

```
default_algo
├─PASSWORD_DEFAULT ("PASSWORD_DEFAULT")
├─PASSWORD_BCRYPT ("PASSWORD_BCRYPT")
├─PASSWORD_ARGON2I ("PASSWORD_ARGON2I")
└─PASSWORD_ARGON2ID ("PASSWORD_ARGON2ID (PHP >= 7.3.0)")
```

##### "statistics" `[string]`
- Bepaalt welke statistische informatie moet worden bijgehouden.

```
statistics───[IPv4]─[IPv6]─[Anders]
├─Blocked ("Verzoeken geblokkeerd")
├─Banned ("Verzoeken verbannen")
├─Passed ("Verzoeken toegestaan")
├─ReportOK ("Verzoeken gerapporteerd aan externe API's – OK")
└─ReportFailed ("Verzoeken gerapporteerd aan externe API's – Mislukt")
```

Opmerking: Het bijhouden van statistieken voor aanvullende regels kan worden beheerd vanaf de pagina met aanvullende regels.

##### "statistics_captchas" `[string]`
- Bepaalt welke statistische informatie moet worden bijgehouden voor CAPTCHA's.

```
statistics_captchas───[Mislukt]─[Geslaagd]─[Geserveerd]
├─HCaptcha ("hCaptcha")
├─FriendlyCaptcha ("Friendly Captcha")
└─CloudflareTurnstile ("Cloudflare Turnstile")
```

Opmerking: Het bijhouden van statistieken voor aanvullende regels kan worden beheerd vanaf de pagina met aanvullende regels.

##### "force_hostname_lookup" `[bool]`
- Hostnaamlookups afdwingen? True = Ja; False = Nee [Standaard]. Hostnaamlookups worden normaal gesproken alleen uitgevoerd wanneer dat nodig is, maar kunnen voor alle verzoeken worden afgedwongen. Dit kan nuttig zijn om meer gedetailleerde informatie in de logbestanden te verstrekken, maar kan ook een licht negatief effect hebben op de prestaties.

##### "allow_gethostbyaddr_lookup" `[bool]`
- Lookups met gethostbyaddr toestaan als UDP niet beschikbaar is? True = Ja [Standaard]; False = Nee.

Opmerking: IPv6-lookups werken mogelijk niet correct op sommige 32-bits systemen.

##### "disabled_channels" `[string]`
- Dit kan worden gebruikt om te voorkomen dat CIDRAM bepaalde kanalen gebruikt bij het verzenden van verzoeken (bijv. bij het bijwerken, bij het ophalen van metagegevens van componenten, enzovoort).

```
disabled_channels
├─GitHub ("<span class="origin bgHRdBl">US</span> GitHub")
├─BitBucket ("<span class="origin bgHRdBl">US</span> BitBucket")
├─Codeberg ("<span class="origin bgVBkRd fgYlw">DE</span> Codeberg")
└─GoogleDNS ("<span class="origin bgHRdBl">US</span> GoogleDNS")
```

##### "request_proxy" `[string]`
- Als u wilt dat uitgaande verzoeken via een proxy worden verzonden, geeft u hier die proxy op. Indien dit niet het geval is, laat u dit veld leeg.

##### "request_proxyauth" `[string]`
- Als u uitgaande verzoeken via een proxy verzendt en als die proxy een gebruikersnaam en wachtwoord vereist, geeft u die gebruikersnaam en dat wachtwoord hier op (bijv. `user:pass`). Indien dit niet het geval is, laat u dit veld leeg.

##### "default_timeout" `[int]`
- Standaard time-out om te gebruiken voor externe verzoeken? Standaard = 12 seconden.

##### "sensitive" `[string]`
- Een lijst met paden die als gevoelige pagina's moeten worden beschouwd. Elk vermeld pad wordt indien nodig gecontroleerd aan de hand van de gereconstrueerde URI. Een pad dat begint met een schuine streep naar voren wordt behandeld als een letterlijke waarde en wordt gematcht vanaf de padcomponent van het verzoek. Anders wordt een pad dat begint met een niet-alfanumeriek teken en eindigt met datzelfde teken (of datzelfde teken plus een optionele "i"-vlag) behandeld als een reguliere expressie. Elk ander pad wordt behandeld als een letterlijk pad en kan overeenkomen met elk deel van de URI. Of een pad als een gevoelige pagina wordt beschouwd, kan van invloed zijn op het gedrag van sommige modules, maar heeft verder geen effect.

##### "email_notification_address" `[string]`
- Als u ervoor heeft gekozen om meldingen van CIDRAM via e-mail te ontvangen, bijv. wanneer specifieke aanvullende regels worden geactiveerd, kunt u hier het adres van de ontvanger voor deze meldingen opgeven.

##### "email_notification_name" `[string]`
- Als u ervoor heeft gekozen om meldingen van CIDRAM via e-mail te ontvangen, bijv. wanneer specifieke aanvullende regels worden geactiveerd, kunt u hier de naam van de ontvanger voor die meldingen opgeven.

##### "email_notification_when" `[string]`
- Wanneer meldingen na het genereren ervan moeten worden verzonden.

```
email_notification_when
├─Immediately ("Onmiddellijk.")
├─After24Hours ("Na 24 uur, gebundeld (of wanneer handmatig getriggerd, bijv. via cron).")
└─ManuallyOnly ("Alleen wanneer handmatig getriggerd (bijv. via cron).")
```

#### "components" (Categorie)
Configuratie voor het activeren en het deactiveren van de door CIDRAM gebruikte componenten. Meestal gevuld door de updates-pagina, maar kan ook vanaf hier worden beheerd voor fijnere controle en voor aangepaste componenten die niet worden herkend door de updates-pagina.

##### "ipv4" `[string]`
- IPv4-signatuurbestanden.

##### "ipv6" `[string]`
- IPv6-signatuurbestanden.

##### "modules" `[string]`
- Modules.

##### "imports" `[string]`
- Import. Meestal gebruikt om de configuratie-informatie van een component aan CIDRAM te leveren.

##### "events" `[string]`
- Gebeurtenisafhandelaars. Meestal gebruikt om de manier waarop CIDRAM zich intern gedraagt te wijzigen of om extra functionaliteit te bieden.

#### "logging" (Categorie)
Configuratie gerelateerd aan logging (met uitzondering van wat onder andere categorieën valt).

##### "standard_log" `[string]`
- Een voor mensen leesbaar bestand om alle geblokkeerde toegangspogingen te loggen. Geef een bestandsnaam op, of laat leeg om uit te schakelen.

Handige tip: U kunt datum-/tijdinformatie aan de namen van logbestanden toevoegen door tijdelijke aanduidingen voor de tijdnotatie te gebruiken. Beschikbare tijdelijke aanduidingen voor tijdnotatie worden weergegeven bij <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a>.

##### "apache_style_log" `[string]`
- Een bestand in Apache-stijl om alle geblokkeerde toegangspogingen te loggen. Geef een bestandsnaam op, of laat leeg om uit te schakelen.

Handige tip: U kunt datum-/tijdinformatie aan de namen van logbestanden toevoegen door tijdelijke aanduidingen voor de tijdnotatie te gebruiken. Beschikbare tijdelijke aanduidingen voor tijdnotatie worden weergegeven bij <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a>.

##### "serialised_log" `[string]`
- Een geserialiseerd bestand om alle geblokkeerde toegangspogingen te loggen. Geef een bestandsnaam op, of laat leeg om uit te schakelen.

Handige tip: U kunt datum-/tijdinformatie aan de namen van logbestanden toevoegen door tijdelijke aanduidingen voor de tijdnotatie te gebruiken. Beschikbare tijdelijke aanduidingen voor tijdnotatie worden weergegeven bij <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a>.

##### "error_log" `[string]`
- Een bestand voor het vastleggen van gedetecteerde niet-fatale fouten. Geef een bestandsnaam op, of laat leeg om uit te schakelen.

Handige tip: U kunt datum-/tijdinformatie aan de namen van logbestanden toevoegen door tijdelijke aanduidingen voor de tijdnotatie te gebruiken. Beschikbare tijdelijke aanduidingen voor tijdnotatie worden weergegeven bij <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a>.

##### "outbound_request_log" `[string]`
- Een bestand voor het loggen van de resultaten van eventuele uitgaande verzoeken. Geef een bestandsnaam op, of laat leeg om uit te schakelen.

Handige tip: U kunt datum-/tijdinformatie aan de namen van logbestanden toevoegen door tijdelijke aanduidingen voor de tijdnotatie te gebruiken. Beschikbare tijdelijke aanduidingen voor tijdnotatie worden weergegeven bij <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a>.

##### "report_log" `[string]`
- Een bestand voor het loggen van rapporten die naar externe API's zijn verzonden. Geef een bestandsnaam op, of laat leeg om uit te schakelen.

Handige tip: U kunt datum-/tijdinformatie aan de namen van logbestanden toevoegen door tijdelijke aanduidingen voor de tijdnotatie te gebruiken. Beschikbare tijdelijke aanduidingen voor tijdnotatie worden weergegeven bij <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a>.

##### "truncate" `[string]`
- Logbestanden afkappen wanneer ze een bepaalde grootte bereiken? Waarde is de maximale grootte in B/KB/MB/GB/TB waartoe een logbestand kan groeien voordat het wordt afgekapt. De standaardwaarde van 0KB schakelt het afkappen uit (logbestanden kunnen onbeperkt groeien). Notitie: Van toepassing op individuele logbestanden! De groottes van logbestanden worden niet bij elkaar opgeteld.

##### "log_rotation_limit" `[int]`
- Logrotatie beperkt het aantal logbestanden dat op elk moment zou moeten bestaan. Wanneer nieuwe logbestanden worden gemaakt en het totale aantal logbestanden de opgegeven limiet overschrijdt, wordt de opgegeven actie uitgevoerd. U kunt hier de gewenste limiet opgeven. Een waarde van 0 zal logrotatie uitschakelen.

##### "log_rotation_action" `[string]`
- Logrotatie beperkt het aantal logbestanden dat op elk moment zou moeten bestaan. Wanneer nieuwe logbestanden worden gemaakt en het totale aantal logbestanden de opgegeven limiet overschrijdt, wordt de opgegeven actie uitgevoerd. U kunt hier de gewenste actie opgeven.

```
log_rotation_action
├─Delete ("De oudste logbestanden verwijderen, totdat de limiet niet langer wordt overschreden.")
└─Archive ("Eerst de oudste logbestanden archiveren en vervolgens verwijderen, totdat de limiet niet langer wordt overschreden.")
```

##### "log_banned_ips" `[bool]`
- Geblokkeerde verzoeken van verbannen IP-adressen opnemen in de logbestanden? True = Ja [Standaard]; False = Nee.

##### "log_sanitisation" `[bool]`
- Bij gebruik van de logs-pagina van de front-end om loggegevens te bekijken, sanitiseert CIDRAM de loggegevens voordat deze worden weergegeven, om gebruikers te beschermen tegen XSS-aanvallen en andere potentiële bedreigingen die logboekgegevens kunnen bevatten. Standaard worden gegevens echter niet gesanitiseerd wanneer ze worden opgenomen. Dit is om ervoor te zorgen dat loggegevens nauwkeurig worden bewaard, om eventuele heuristische of forensische analyses te ondersteunen die in de toekomst nodig kunnen zijn. Als een gebruiker echter loggegevens leest met externe hulpmiddelen die hun eigen sanitatieproces niet uitvoeren, kan de gebruiker worden blootgesteld aan XSS-aanvallen. Indien nodig kunt u het standaardgedrag wijzigen met behulp van deze configuratierichtlijn. True = Gegevens sanitiseren bij het opnemen (gegevens worden minder nauwkeurig bewaard, maar het XSS-risico is lager). False = Gegevens niet sanitiseren bij het opnemen (gegevens worden nauwkeuriger bewaard, maar het XSS-risico is hoger) [Standaard].

#### "frontend" (Categorie)
Configuratie voor de front-end.

##### "frontend_log" `[string]`
- Bestand om de inlogpogingen bij de front-end te loggen. Geef een bestandsnaam op, of laat leeg om uit te schakelen.

Handige tip: U kunt datum-/tijdinformatie aan de namen van logbestanden toevoegen door tijdelijke aanduidingen voor de tijdnotatie te gebruiken. Beschikbare tijdelijke aanduidingen voor tijdnotatie worden weergegeven bij <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a>.

##### "signatures_update_event_log" `[string]`
- Een bestand om te loggen wanneer signatures worden bijgewerkt via de front-end. Geef een bestandsnaam op, of laat leeg om uit te schakelen.

Handige tip: U kunt datum-/tijdinformatie aan de namen van logbestanden toevoegen door tijdelijke aanduidingen voor de tijdnotatie te gebruiken. Beschikbare tijdelijke aanduidingen voor tijdnotatie worden weergegeven bij <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a>.

##### "max_login_attempts" `[int]`
- Maximaal aantal inlogpogingen bij de front-end. Standaard = 5.

##### "theme" `[string]`
- Het thema dat voor de front-end gebruikt moet worden.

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
└─…Anders
```

##### "theme_mode" `[string]`
- De modus voor het thema dat voor de front-end gebruikt moet worden.

```
theme_mode
├─normal ("Normaal")
└─inverted ("Omgekeerd")
```

##### "magnification" `[float]`
- Vergroting van de lettergrootte. Standaard = 1.

##### "custom_header" `[string]`
- Ingevoegd als HTML aan het begin van alle pagina's van de front-end. Dit kan handig zijn als u op al dergelijke pagina's een websitelogo, gepersonaliseerde koptekst, scripts, of iets dergelijks wilt opnemen.

##### "custom_footer" `[string]`
- Ingevoegd als HTML onderaan alle pagina's van de front-end. Dit kan handig zijn als u op al dergelijke pagina's een juridische kennisgeving, een contactlink, bedrijfsinformatie, of iets dergelijks wilt opnemen.

##### "remotes" `[string]`
- Een lijst met de adressen die door de updater worden gebruikt om metagegevens van componenten op te halen. Dit moet mogelijk worden aangepast bij het upgraden naar een nieuwe hoofdversie, of bij het verkrijgen van een nieuwe bron voor updates, maar onder normale omstandigheden moet dit met rust worden gelaten.

##### "enable_two_factor" `[bool]`
- Deze richtlijn bepaalt of 2FA wordt gebruikt voor accounts van de front-end.

#### "signatures" (Categorie)
Configuratie voor signatures, signatuurbestanden, modules, enz.

##### "shorthand" `[string]`
- Controles voor wat te doen met een verzoek wanneer er een positieve overeenkomst is met een signature die de gegeven stenowoorden gebruikt.

```
shorthand───[Blokkeer het.]─[Profileer het.]─[Wanneer geblokkeerd, het uitvoersjabloon onderdrukken.]
├─Attacks ("Aanvallen")
├─Bogon ("⁰ Bogon IP")
├─Cloud ("Cloud Service")
├─Generic ("Algemeen")
├─Legal ("¹ Wettelijke")
├─Malware ("Malware")
├─Proxy ("² Proxy")
├─Spam ("Spam")
├─Banned ("³ Verbannen")
├─BadIP ("³ Ongeldig IP")
├─RL ("³ Verzoeklimiet")
├─Conflict ("³ Conflict")
└─Other ("⁴ Anders")
```

__0.__ Als uw website toegang via LAN of localhost nodig heeft, blokkeer dit dan niet. Anders kunt u dit blokkeren.

__1.__ Geen van de standaard signatuurbestanden gebruikt dit, maar het wordt ondersteund voor het geval sommige gebruikers het nuttig vinden.

__2.__ Als uw gebruikers via proxy's toegang tot uw website nodig hebben, blokkeer dit dan niet. Anders kunt u dit blokkeren.

__3.__ Direct gebruik in signatures wordt niet ondersteund, maar kan in bepaalde omstandigheden op andere manieren worden aangeroepen.

__4.__ Verwijst naar gevallen waarin stenowoorden helemaal niet worden gebruikt, of niet worden herkend door CIDRAM.

__Eén per signature.__ Een signature kan meerdere profielen oproepen, maar kan slechts één stenowoord gebruiken. Het is mogelijk dat meerdere stenowoorden geschikt zijn, maar aangezien er maar één kan worden gebruikt, streven we ernaar altijd alleen de meest geschikte te gebruiken.

__Prioriteit.__ Een geselecteerde optie heeft altijd voorrang op een niet geselecteerde optie. B.v., als er meerdere stenowoorden in het spel zijn, maar slechts één ervan als geblokkeerd is ingesteld, wordt het verzoek nog steeds geblokkeerd.

__Menselijke eindpunten en cloud services.__ Cloudservice kan verwijzen naar webhosting providers, serverfarms, datacenters of vergelijkbare aanbieders. Menselijk eindpunt verwijst naar de manier waarop een mens toegang krijgt tot internet, bijvoorbeeld via een internetprovider. Een netwerk biedt meestal slechts een of het ander, maar kan soms beide bieden. We streven ernaar om potentiële menselijke eindpunten nooit als cloudservices te identificeren. Daarom kan een cloudservice als iets anders worden geïdentificeerd als het bereik ervan wordt gedeeld door bekende menselijke eindpunten. Omgekeerd streven we ernaar om cloudservices waarvan het bereik niet wordt gedeeld door bekende menselijke eindpunten, altijd als cloudservices te identificeren. Daarom deelt een verzoek dat expliciet als cloudservice wordt geïdentificeerd, zijn bereik waarschijnlijk niet met bekende menselijke eindpunten. Evenzo doet een verzoek dat expliciet als aanvallen of spam wordt geïdentificeerd, dit waarschijnlijk wel. Het internet verandert echter voortdurend, de doeleinden van netwerken veranderen in de loop van de tijd, en bereiken worden regelmatig gekocht en verkocht, dus blijf waakzaam met betrekking tot valse positieven.

##### "default_tracktime" `[string]`
- Hoe lang IP-adressen moeten worden gevolgd. Standaard = 7d0°0′0″ (1 week).

##### "infraction_limit" `[int]`
- Maximaal aantal overtredingen dat een IP-adres mag begaan voordat het door IP-tracking wordt verbannen. Standaard = 10.

##### "tracking_override" `[bool]`
- Mogen modules opties voor tracking overschrijven? True = Ja [Standaard]; False = Nee.

##### "conflict_response" `[int]`
- Wanneer er te veel gelijktijdige pogingen worden gedaan om toegang te krijgen tot dezelfde bronnen (bijv. gelijktijdige verzoeken aan meerdere PHP-processen op dezelfde machine voor dezelfde bronnen), kunnen sommige van die pogingen mislukken. In het zeldzame en onwaarschijnlijke geval dat dit gevolgen heeft voor signatuurbestanden of modules, kan CIDRAM mogelijk geen effectieve beslissing nemen over het verzoek. Als dit gebeurt, moet het verzoek dan worden geblokkeerd, en welk HTTP-statusbericht moet CIDRAM verzenden?

```
conflict_response
├─0 ("Blokkeer het verzoek niet."): Als u liever wilt dat verzoeken alleen worden geblokkeerd als u zeker weet
│ dat ze kwaadaardig zijn, of als u valse positieven zoveel mogelijk wilt
│ vermijden (ten koste van ongewenst verkeer dat af en toe doorkomt), kiest u
│ dit. Als u liever wilt dat verzoeken worden geblokkeerd als u niet zeker
│ weet of ze goedaardig zijn, of als u strengere blokkering verkiest (ten
│ koste van incidentele valse positieven), kiest u een van de andere
│ beschikbare opties.
├─409 ("409 Conflict"): Aanbevolen bij resourceconflicten (bijv. conflicten bij samenvoegingen,
│ conflicten bij bestandstoegang, enz.). Niet aanbevolen in andere contexten.
└─429 ("429 Too Many Requests (Te veel verzoeken)"): Aanbevolen voor rate limiting, bij het omgaan met DDoS-aanvallen, en voor
  het voorkomen van overstromingen. Niet aanbevolen in andere contexten.
```

#### "verification" (Categorie)
Configuratie om te verifiëren waar verzoeken vandaan komen.

##### "search_engines" `[string]`
- Controles voor het verifiëren van verzoeken van zoekmachines.

```
search_engines───[Proberen te verifiëren?]─[Negatieven blokkeren?]─[Niet-geverifieerde verzoeken blokkeren?]─[Enkele-treffer bypasses toestaan?]─[Tracking van positieven opheffen?]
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

__Wat zijn "positieven" en "negatieven"?__ Bij het verifiëren van de identiteit die door een verzoek wordt gepresenteerd, kan een succesvol resultaat worden omschreven als "positief" of "negatief". Als wordt bevestigd dat de gepresenteerde identiteit de ware identiteit is, wordt deze als "positief" beschreven. Als wordt bevestigd dat de gepresenteerde identiteit vervalst is, wordt deze als "negatief" beschreven. Een niet-geslaagde uitkomst (bijv. verificatie mislukt, of de juistheid van de gepresenteerde identiteit kan niet worden vastgesteld) wordt echter niet als "positief" of "negatief" beschreven. In plaats daarvan zou een mislukte uitkomst eenvoudigweg als niet-geverifieerd worden beschreven. Als er geen poging wordt gedaan om de identiteit van het verzoek te verifiëren, wordt het verzoek eveneens als niet-geverifieerd beschreven. De termen hebben alleen zin in de context waarin de identiteit van het verzoek wordt herkend, en dus waar verificatie mogelijk is. In gevallen waarin de gepresenteerde identiteit niet overeenkomt met de bovenstaande opties, of waar geen identiteit wordt gepresenteerd, worden de bovenstaande opties irrelevant.

__Wat zijn "enkele-treffer bypasses"?__ In sommige gevallen kan een positief-geverifieerd verzoek nog steeds worden geblokkeerd als gevolg van de signatuurbestanden, modules, of andere voorwaarden van het verzoek, en bypasses kunnen nodig zijn om valse positieven te voorkomen. Als een bypass bedoeld is om precies één overtreding af te handelen, zou een dergelijke bypass kunnen worden omschreven als een "enkele-treffer bypass".

* Deze optie heeft een bijbehorende bypass onder `bypasses➡used`. Ongeacht of het selectievakje om te proberen deze optie te verifiëren is ingeschakeld, het wordt aanbevolen om ervoor te zorgen dat het selectievakje voor de corresponderende bypass hetzelfde is.

##### "social_media" `[string]`
- Controles voor het verifiëren van verzoeken van sociale mediaplatforms.

```
social_media───[Proberen te verifiëren?]─[Negatieven blokkeren?]─[Niet-geverifieerde verzoeken blokkeren?]─[Enkele-treffer bypasses toestaan?]─[Tracking van positieven opheffen?]
├─Embedly ("* Embedly")
├─Facebook ("** Facebook")
├─Pinterest ("* Pinterest")
├─Snapchat ("* Snapchat")
└─Twitterbot ("*!! Twitterbot")
```

__Wat zijn "positieven" en "negatieven"?__ Bij het verifiëren van de identiteit die door een verzoek wordt gepresenteerd, kan een succesvol resultaat worden omschreven als "positief" of "negatief". Als wordt bevestigd dat de gepresenteerde identiteit de ware identiteit is, wordt deze als "positief" beschreven. Als wordt bevestigd dat de gepresenteerde identiteit vervalst is, wordt deze als "negatief" beschreven. Een niet-geslaagde uitkomst (bijv. verificatie mislukt, of de juistheid van de gepresenteerde identiteit kan niet worden vastgesteld) wordt echter niet als "positief" of "negatief" beschreven. In plaats daarvan zou een mislukte uitkomst eenvoudigweg als niet-geverifieerd worden beschreven. Als er geen poging wordt gedaan om de identiteit van het verzoek te verifiëren, wordt het verzoek eveneens als niet-geverifieerd beschreven. De termen hebben alleen zin in de context waarin de identiteit van het verzoek wordt herkend, en dus waar verificatie mogelijk is. In gevallen waarin de gepresenteerde identiteit niet overeenkomt met de bovenstaande opties, of waar geen identiteit wordt gepresenteerd, worden de bovenstaande opties irrelevant.

__Wat zijn "enkele-treffer bypasses"?__ In sommige gevallen kan een positief-geverifieerd verzoek nog steeds worden geblokkeerd als gevolg van de signatuurbestanden, modules, of andere voorwaarden van het verzoek, en bypasses kunnen nodig zijn om valse positieven te voorkomen. Als een bypass bedoeld is om precies één overtreding af te handelen, zou een dergelijke bypass kunnen worden omschreven als een "enkele-treffer bypass".

* Deze optie heeft een bijbehorende bypass onder `bypasses➡used`. Ongeacht of het selectievakje om te proberen deze optie te verifiëren is ingeschakeld, het wordt aanbevolen om ervoor te zorgen dat het selectievakje voor de corresponderende bypass hetzelfde is.

** Vereist ASN-opzoekfunctionaliteit (bijv. via de BGPView-module, de IP-API-module, de IP2Location.io-module, or de VPNDetection-module).

*!! Grote kans op het veroorzaken van valse positieven vanwege iMessage.

##### "other" `[string]`
- Controles voor het verifiëren van andere soorten verzoeken waar mogelijk.

```
other───[Proberen te verifiëren?]─[Negatieven blokkeren?]─[Niet-geverifieerde verzoeken blokkeren?]─[Enkele-treffer bypasses toestaan?]─[Tracking van positieven opheffen?]
├─AdSense ("AdSense")
├─AmazonAdBot ("* AmazonAdBot")
├─ChatGPT-User ("!! ChatGPT-User")
├─GPTBot ("!! GPTBot")
├─OAI-SearchBot ("!! OAI-SearchBot")
└─UptimeRobot ("UptimeRobot")
```

__Wat zijn "positieven" en "negatieven"?__ Bij het verifiëren van de identiteit die door een verzoek wordt gepresenteerd, kan een succesvol resultaat worden omschreven als "positief" of "negatief". Als wordt bevestigd dat de gepresenteerde identiteit de ware identiteit is, wordt deze als "positief" beschreven. Als wordt bevestigd dat de gepresenteerde identiteit vervalst is, wordt deze als "negatief" beschreven. Een niet-geslaagde uitkomst (bijv. verificatie mislukt, of de juistheid van de gepresenteerde identiteit kan niet worden vastgesteld) wordt echter niet als "positief" of "negatief" beschreven. In plaats daarvan zou een mislukte uitkomst eenvoudigweg als niet-geverifieerd worden beschreven. Als er geen poging wordt gedaan om de identiteit van het verzoek te verifiëren, wordt het verzoek eveneens als niet-geverifieerd beschreven. De termen hebben alleen zin in de context waarin de identiteit van het verzoek wordt herkend, en dus waar verificatie mogelijk is. In gevallen waarin de gepresenteerde identiteit niet overeenkomt met de bovenstaande opties, of waar geen identiteit wordt gepresenteerd, worden de bovenstaande opties irrelevant.

__Wat zijn "enkele-treffer bypasses"?__ In sommige gevallen kan een positief-geverifieerd verzoek nog steeds worden geblokkeerd als gevolg van de signatuurbestanden, modules, of andere voorwaarden van het verzoek, en bypasses kunnen nodig zijn om valse positieven te voorkomen. Als een bypass bedoeld is om precies één overtreding af te handelen, zou een dergelijke bypass kunnen worden omschreven als een "enkele-treffer bypass".

* Deze optie heeft een bijbehorende bypass onder `bypasses➡used`. Ongeacht of het selectievakje om te proberen deze optie te verifiëren is ingeschakeld, het wordt aanbevolen om ervoor te zorgen dat het selectievakje voor de corresponderende bypass hetzelfde is.

!! De meeste gebruikers zullen waarschijnlijk willen dat dit wordt geblokkeerd, ongeacht of het echt of vervalst is. Laat daarvoor "proberen te verifiëren" niet geselecteerd en selecteer "niet-geverifieerde verzoeken blokkeren". Omdat sommige gebruikers dergelijke verzoeken echter willen kunnen verifiëren (om negatieven te blokkeren en positieven toe te staan), in plaats van dergelijke verzoeken via modules te blokkeren, worden hier opties geboden voor het afhandelen van dergelijke verzoeken.

##### "adjust" `[string]`
- Controles om andere functionaliteit aan te passen in de context van verificatie.

```
adjust───[hCaptcha onderdrukken]─[Friendly Captcha onderdrukken]─[Cloudflare Turnstile onderdrukken]
├─Negatives ("Geblokkeerde negatieven")
└─NonVerified ("Geblokkeerde niet-geverifieerde")
```

#### "captcha" (Categorie)
Configuratie voor CAPTCHA (biedt een manier voor mensen om toegang te krijgen wanneer ze worden geblokkeerd).

##### "usemode" `[int]`
- Wanneer moeten CAPTCHA's worden aangeboden? Hier kunt u het gewenste gedrag voor elke ondersteunde provider opgeven.

```
usemode───[hCaptcha]─[Friendly Captcha]─[Cloudflare Turnstile]
├─0 (Nooit.)
├─1 (Alleen wanneer geblokkeerd, binnen de signaturelimiet, en niet verbannen.)
├─2 (Alleen wanneer geblokkeerd, speciaal gemarkeerd voor gebruik, binnen de signaturelimiet, en niet verbannen.)
├─3 (Alleen binnen de signaturelimiet en niet verbannen (ongeacht of deze is geblokkeerd).)
├─4 (Alleen wanneer niet geblokkeerd.)
├─5 (Alleen wanneer niet geblokkeerd, of wanneer speciaal gemarkeerd voor gebruik, binnen de signaturelimiet, en niet verbannen.)
└─6 (Alleen wanneer niet geblokkeerd, bij verzoeken om gevoelige pagina's.)
```

Opmerking: Op de witte lijst geplaatste of geverifieerde en niet-geblokkeerde verzoeken hoeven nooit een CAPTCHA in te vullen.

Let ook op: CAPTCHA's kunnen een nuttige, extra beschermingslaag bieden tegen bots en verschillende soorten kwaadwillende geautomatiseerde verzoeken, maar bieden geen enkele bescherming tegen kwaadwillende mensen.

Verzoeken kunnen via aanvullende regels worden "gemarkeerd voor gebruik".

Of een verzoek als "gevoelig" wordt beschouwd, wordt bepaald door <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_sensitive">`general➡sensitive`</a>.

De "signaturelimiet" wordt bepaald door <a onclick="javascript:toggleconfigNav('captchaRow','captchaShowLink')" href="#config_captcha_signature_limit">`captcha➡signature_limit`</a>.

##### "nonblocked_status_code" `[int]`
- Welke statuscode moet worden gebruikt bij het weergeven van CAPTCHA's voor niet-geblokkeerde verzoeken?

```
nonblocked_status_code───[hCaptcha]─[Friendly Captcha]─[Cloudflare Turnstile]
├─200 ("200 OK"): Minst robuust, maar meest gebruiksvriendelijk. Geautomatiseerde verzoeken
│ zullen dit antwoord hoogstwaarschijnlijk interpreteren als een indicatie dat
│ het verzoek succesvol was. Aanbevolen voor niet-geblokkeerde verzoeken.
├─403 ("403 Forbidden (Verboden)"): Robuuster, maar minder gebruiksvriendelijk. Aanbevolen voor de meeste
│ algemene omstandigheden.
├─418 ("418 I'm a teapot (Ik ben een theepot)"): Verwijst naar een 1-aprilgrap (<a href="https://tools.ietf.org/html/rfc2324"
│ dir="ltr" hreflang="en-US" rel="noopener noreferrer external"
│ target="_blank">RFC 2324</a>). Het is zeer onwaarschijnlijk dat deze door
│ een client, bot, browser, of anderszins wordt begrepen. Geleverd voor
│ amusement en gemak, maar over het algemeen niet aanbevolen.
├─429 ("429 Too Many Requests (Te veel verzoeken)"): Aanbevolen voor rate limiting, bij het omgaan met DDoS-aanvallen, en voor
│ het voorkomen van overstromingen. Niet aanbevolen in andere contexten.
└─451 ("451 Unavailable For Legal Reasons (Om juridische redenen onbeschikbaar)"): Aanbevolen bij blokkering voornamelijk om juridische redenen. Niet
  aanbevolen in andere contexten.
```

##### "api" `[string]`
- Welke API gebruiken?

```
api───[hCaptcha]─[Friendly Captcha]─[Cloudflare Turnstile]
├─v0 ("v0")
├─v1 ("v1")
├─Invisible ("v1 (Onzichtbaar)")
└─v2 ("v2")
```

##### "messages" `[string]`
- Berichten die naast CAPTCHA's worden weergegeven.

```
messages───[hCaptcha]─[Friendly Captcha]─[Cloudflare Turnstile]
├─cookie_warning ("Cookiewaarschuwing weergeven?"): Afhankelijk van de privacywetgeving van uw land of staat (bijv.
│ GDPR/DSGVO/AVG in de EU, LGPD in Brazilië, enz.) kan dit wettelijk
│ verplicht zijn.
└─api_message ("API-bericht weergeven?"): Instructies voor de gebruiker, passend bij de gebruikte API, met betrekking
  tot het invullen van de CAPTCHA.
```

##### "lockto" `[string]`
- Waaraan CAPTCHA's gekoppeld moeten worden.

```
lockto───[hCaptcha]─[Friendly Captcha]─[Cloudflare Turnstile]
├─ip ("Koppel CAPTCHA's aan het IP-adres van de gebruiker die de CAPTCHA invult, maar niet aan de gebruiker zelf."): Cookies worden NIET gebruikt om gebruikers te identificeren. Wanneer de
│ toegang wordt hersteld doordat een CAPTCHA succesvol is voltooid, geldt dit
│ voor iedereen die verbinding maakt vanaf hetzelfde IP-adres.
├─user ("Koppel CAPTCHA's aan de gebruiker die de CAPTCHA invult, maar niet aan zijn/haar IP-adres."): Cookies worden gebruikt om gebruikers te identificeren. Wanneer de toegang
│ wordt hersteld doordat een CAPTCHA succesvol is voltooid, geldt dit alleen
│ voor de gebruiker die de CAPTCHA heeft voltooid, en blijft dit behouden
│ zolang de cookie geldig is, zelfs als het IP-adres verandert.
└─both ("Koppel CAPTCHA's aan de gebruiker die de CAPTCHA invult en aan zijn/haar IP-adres."): Cookies worden gebruikt om gebruikers te identificeren. Wanneer de toegang
  wordt hersteld doordat een CAPTCHA succesvol is voltooid, geldt dit alleen
  voor de gebruiker die de CAPTCHA heeft voltooid, en blijft niet behouden als
  zijn/haar IP-adres verandert.
```

##### "hcaptcha_sitekey" `[string]`
- Als u hCaptcha met CIDRAM wilt gebruiken, moet u hier een waarde invoeren. Zo niet, dan kunt u deze negeren.

Deze waarde is te vinden in het dashboard voor uw CAPTCHA-service.

Zie ook:
- [HCaptcha Dashboard](https://dashboard.hcaptcha.com/overview)

##### "hcaptcha_secret" `[string]`
- Als u hCaptcha met CIDRAM wilt gebruiken, moet u hier een waarde invoeren. Zo niet, dan kunt u deze negeren.

Deze waarde is te vinden in het dashboard voor uw CAPTCHA-service.

Zie ook:
- [HCaptcha Dashboard](https://dashboard.hcaptcha.com/overview)

##### "friendly_sitekey" `[string]`
- Als u Friendly Captcha met CIDRAM wilt gebruiken, moet u hier een waarde invoeren. Zo niet, dan kunt u deze negeren.

Deze waarde is te vinden in het dashboard voor uw CAPTCHA-service.

Zie ook:
- [Friendly Captcha Dashboard](https://app.friendlycaptcha.eu/dashboard)

##### "friendly_apikey" `[string]`
- Als u Friendly Captcha met CIDRAM wilt gebruiken, moet u hier een waarde invoeren. Zo niet, dan kunt u deze negeren.

Deze waarde is te vinden in het dashboard voor uw CAPTCHA-service.

Zie ook:
- [Friendly Captcha Dashboard](https://app.friendlycaptcha.eu/dashboard)

##### "turnstile_sitekey" `[string]`
- Als u Cloudflare Turnstile met CIDRAM wilt gebruiken, moet u hier een waarde invoeren. Zo niet, dan kunt u deze negeren.

Deze waarde is te vinden in het dashboard voor uw CAPTCHA-service.

Zie ook:
- [Cloudflare Dashboard](https://dash.cloudflare.com/)

##### "turnstile_secret" `[string]`
- Als u Cloudflare Turnstile met CIDRAM wilt gebruiken, moet u hier een waarde invoeren. Zo niet, dan kunt u deze negeren.

Deze waarde is te vinden in het dashboard voor uw CAPTCHA-service.

Zie ook:
- [Cloudflare Dashboard](https://dash.cloudflare.com/)

##### "expiry" `[float]`
- Aantal uren dat CAPTCHA-instanties moeten worden onthouden. Standaard = 720 (1 maand).

##### "signature_limit" `[int]`
- Maximaal aantal toegestane signatures voordat een CAPTCHA-aanbieding wordt ingetrokken. Standaard = 1.

##### "log" `[string]`
- Alle CAPTCHA-pogingen loggen? Zo ja, geef de naam op die voor het logbestand moet worden gebruikt. Zo nee, laat u deze variabele leeg.

Handige tip: U kunt datum-/tijdinformatie aan de namen van logbestanden toevoegen door tijdelijke aanduidingen voor de tijdnotatie te gebruiken. Beschikbare tijdelijke aanduidingen voor tijdnotatie worden weergegeven bij <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a>.

#### "legal" (Categorie)
Configuratie voor wettelijke vereisten.

##### "pseudonymise_ip_addresses" `[bool]`
- IP-adressen pseudonimiseren bij het schrijven van logbestanden? True = Ja [Standaard]; False = Nee.

Zie ook:
- [9.3.5 IP ADDRESS PSEUDONYMISATION](https://github.com/CIDRAM/Docs/blob/master/readme.en.md#935-ip-address-pseudonymisation)

##### "privacy_policy" `[string]`
- Het adres van een relevant privacybeleid dat moet worden weergegeven in de voettekst van eventuele gegenereerde pagina's. Geef een URL, of laat leeg om uit te schakelen.

#### "template_data" (Categorie)
Configuratie voor sjablonen en thema's.

##### "theme" `[string]`
- Het thema dat gebruikt moet worden voor blokgebeurtenissen en CAPTCHA-verzoeken.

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
└─…Anders
```

##### "theme_mode" `[string]`
- De modus voor het thema dat gebruikt moet worden voor blokgebeurtenissen en CAPTCHA-verzoeken.

```
theme_mode
├─normal ("Normaal")
└─inverted ("Omgekeerd")
```

##### "magnification" `[float]`
- Vergroting van de lettergrootte. Standaard = 1.

##### "css_url" `[string]`
- URL van het CSS-bestand voor aangepaste thema's.

##### "block_event_title" `[string]`
- De paginatitel die moet worden weergegeven voor blokgebeurtenissen.

```
block_event_title
├─CIDRAM ("CIDRAM")
├─denied ("Toegang geweigerd!")
└─…Anders
```

##### "captcha_title" `[string]`
- De paginatitel die moet worden weergegeven voor CAPTCHA-verzoeken.

```
captcha_title
├─CIDRAM ("CIDRAM")
└─…Anders
```

##### "custom_header" `[string]`
- Ingevoegd als HTML aan het begin van alle "toegang geweigerd" pagina's. Dit kan handig zijn als u op al dergelijke pagina's een websitelogo, gepersonaliseerde koptekst, scripts, of iets dergelijks wilt opnemen.

##### "custom_footer" `[string]`
- Ingevoegd als HTML onderaan alle "toegang geweigerd" pagina's. Dit kan handig zijn als u op al dergelijke pagina's een juridische kennisgeving, een contactlink, bedrijfsinformatie, of iets dergelijks wilt opnemen.

#### "rate_limiting" (Categorie)
Configuratie voor rate limiting (niet aanbevolen voor algemeen gebruik).

Houd er rekening mee dat de rate-limitingfunctionaliteit van CIDRAM, net als alle andere CIDRAM-functies, alleen kan worden toegepast op de pagina's en bronnen waarmee CIDRAM is verbonden. Dat betekent over het algemeen dat niet-PHP-bronnen niet worden gedekt, tenzij ze expliciet worden bediend door aangesloten PHP-bronnen. Als u een servermodule, cPanel, of een ander netwerkhulpmiddel kunt gebruiken om rate limiting af te dwingen, zou het beter zijn om dat te gebruiken in plaats van de rate-limitingfunctionaliteit van CIDRAM. Houd er ook rekening mee dat een vastberaden gebruiker de rate-limitingfunctionaliteit gemakkelijk kan omzeilen door zijn IP-adres te roteren of door over te schakelen naar een proxy of VPN-provider waarvan CIDRAM nog niet op de hoogte is, en dat rate limiting erg frustrerend kan zijn voor legitieme eindgebruikers. Soms kan het nodig zijn, maar zelden is het wenselijk.

##### "max_bandwidth" `[string]`
- De maximale hoeveelheid toegestane bandbreedte binnen de toegestane periode voordat rate limiting op toekomstige verzoeken wordt toegepast. Een waarde van 0 schakelt dit type rate limiting uit. Standaard = 0KB.

##### "max_requests" `[int]`
- Het maximale aantal toegestane verzoeken binnen de toegestane periode voordat rate limiting op toekomstige verzoeken wordt toegepast. Een waarde van 0 schakelt dit type rate limiting uit. Standaard = 0.

##### "precision_ipv4" `[int]`
- De precisie om te gebruiken bij het monitoren van het gebruik van IPv4. Waarde weerspiegelt de CIDR-blokgrootte. Stel in op 32 voor de beste precisie. Standaard = 32.

##### "precision_ipv6" `[int]`
- De precisie om te gebruiken bij het monitoren van het gebruik van IPv6. Waarde weerspiegelt de CIDR-blokgrootte. Stel in op 128 voor de beste precisie. Standaard = 128.

##### "allowance_period" `[string]`
- De periode waarover het gebruik wordt gemonitord. Standaard = 0°0′0″.

##### "exceptions" `[string]`
- Uitzonderingen (d.w.z. verzoeken die niet moeten worden beperkt). Alleen relevant wanneer rate limiting is ingeschakeld.

```
exceptions
├─Whitelisted ("Verzoeken gemarkeerd als op de witte lijst")
├─Verified ("Geverifieerde verzoeken van zoekmachines en sociale media")
└─FE ("Verzoeken aan de front-end van CIDRAM")
```

##### "segregate" `[bool]`
- Moeten quota voor verschillende domeinen en hosts worden gescheiden of gedeeld? True = Quota zullen worden gescheiden. False = Quota zullen worden gedeeld [Standaard].

#### "supplementary_cache_options" (Categorie)
Aanvullende cache-opties. Opmerking: Als u deze waarden wijzigt, wordt u mogelijk uitgelogd.

##### "prefix" `[string]`
- De hier opgegeven waarde wordt toegevoegd aan alle cache-invoersleutels. Standaard = "CIDRAM_". Als er meerdere installaties op dezelfde server staan, kan dit handig zijn om hun caches gescheiden van elkaar te houden.

##### "enable_apcu" `[bool]`
- Dit geeft aan of APCu moet worden gebruikt voor caching. Standaard = True.

##### "enable_memcached" `[bool]`
- Dit geeft aan of Memcached moet worden gebruikt voor caching. Standaard = False.

##### "enable_redis" `[bool]`
- Dit geeft aan of Redis moet worden gebruikt voor caching. Standaard = False.

##### "enable_pdo" `[bool]`
- Dit geeft aan of PDO moet worden gebruikt voor caching. Standaard = False.

##### "memcached_host" `[string]`
- Memcached hostwaarde. Standaard = localhost.

##### "memcached_port" `[int]`
- Memcached poortwaarde. Standaard = "11211".

##### "redis_host" `[string]`
- Redis hostwaarde. Standaard = localhost.

##### "redis_port" `[int]`
- Redis poortwaarde. Standaard = "6379".

##### "redis_timeout" `[float]`
- Redis timeoutwaarde. Standaard = "2.5".

##### "redis_database_number" `[int]`
- Redis-databasenummer. Standaard = 0. Opmerking: Kan geen andere waarden dan 0 gebruiken met Redis Cluster.

##### "pdo_dsn" `[string]`
- PDO DSN-waarde. Standaard = "mysql:dbname=cidram;host=localhost;port=3306".

__FAQ.__ *<a href="https://github.com/CIDRAM/Docs/blob/master/readme.nl.md#user-content-HOW_TO_USE_PDO" hreflang="nl-NL">Wat is een "PDO DSN"? Hoe kan ik PDO gebruiken met CIDRAM?</a>*

##### "pdo_username" `[string]`
- PDO gebruikersnaam.

##### "pdo_password" `[string]`
- PDO wachtwoord.

#### "bypasses" (Categorie)
Configuratie voor de standaard bypasses voor signatures.

##### "used" `[string]`
- Welke bypasses moeten worden gebruikt?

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


### 6. <a name="SECTION6"></a>SIGNATUREFORMAAT

#### 6.0 BASICS (VOOR SIGNATUURBESTANDEN)

Alle IPv4-signatures volgen het formaat: `xxx.xxx.xxx.xxx/yy [Function] [Param]`.
- `xxx.xxx.xxx.xxx` vertegenwoordigt het begin van het CIDR-blok (de octetten van het eerste IP-adres in het blok).
- `yy` vertegenwoordigt de CIDR-blokgrootte [1-32].
- `[Function]` instrueert het script wat te doen met de signature (hoe de signature moet worden beschouwd).
- `[Param]` vertegenwoordigt alle aanvullende informatie die door `[Function]` kan worden vereist.

Alle IPv6-signatures volgen het formaat: `xxxx:xxxx:xxxx:xxxx::xxxx/yy [Function] [Param]`.
- `xxxx:xxxx:xxxx:xxxx::xxxx` vertegenwoordigt het begin van het CIDR-blok (de octetten van het eerste IP-adres in het blok). De volledige notatie en de verkorte notatie zijn beide aanvaardbaar (en elk MOET de juiste en relevante normen van de IPv6-notatie volgen, maar met één uitzondering: een IPv6-adres mag nooit met een afkorting beginnen wanneer het in een signature voor dit script wordt gebruikt, vanwege de manier waarop CIDR's door het script worden gereconstrueerd; Bijvoorbeeld, `::1/128` moet in een signature worden uitgedrukt als `0::1/128`, en `::0/128` als `0::/128`).
- `yy` vertegenwoordigt de CIDR-blokgrootte [1-128].
- `[Function]` instrueert het script wat te doen met de signature (hoe de signature moet worden beschouwd).
- `[Param]` vertegenwoordigt alle aanvullende informatie die door `[Function]` kan worden vereist.

De signatuurbestanden voor CIDRAM MOETEN Unix-stijl regeleinden gebruiken (`%0A`, of `\n`)! Andere soorten/stijlen regeleinden (bijv. Windows-regeleinden `%0D%0A` of `\r\n`, Mac-regeleinden `%0D` of `\r`, enz.) KUNNEN worden gebruikt, maar hebben NIET de voorkeur. Regeleinden die niet in Unix-stijl zijn, worden door het script genormaliseerd naar Unix-stijl regeleinden.

Een nauwkeurige en correcte CIDR-notatie is vereist, anders zal het script de signatures NIET herkennen. Bovendien MOETEN alle CIDR-signatures van dit script beginnen met een IP-adres waarvan het IP-nummer gelijkmatig kan worden verdeeld in de blokindeling die door de CIDR-blokgrootte wordt vertegenwoordigd (bijv. als u alle IP-adressen van `10.128.0.0` tot en met `11.127.255.255` wilt blokkeren, zou `10.128.0.0/8` NIET door het script worden herkend, maar `10.128.0.0/9` en `11.0.0.0/9` in combinatie ZOUDEN door het script worden herkend).

Alles in de signatuurbestanden dat door het script niet als signature of als signature-gerelateerde syntaxis wordt herkend, wordt GENEGEERD, wat betekent dat u veilig alle gewenste niet-signaturegegevens in de signatuurbestanden kunt plaatsen zonder de signatuurbestanden of het script te breken. Commentaar is toegestaan in de signatuurbestanden, en hiervoor is geen speciale opmaak of indeling vereist. Commentaar in Shell-stijl (met een hekje) heeft de voorkeur, maar wordt niet afgedwongen; functioneel maakt het voor het script geen verschil, maar het gebruik van Shell-stijl helpt IDE's en teksteditors om de verschillende delen van de signatuurbestanden correct te markeren (en dus kan het dienen als visueel hulpmiddel tijdens het bewerken).

Mogelijke waarden van `[Function]` zijn als volgt:
- Run
- Whitelist
- Greylist
- Deny

Als "Run" wordt gebruikt en de signature wordt getriggerd, zal het script proberen (met een `require_once`-statement) een extern PHP-script uit te voeren, gespecificeerd door de `[Param]`-waarde (de werkmap moet de map "/vault/" van het script zijn).

Voorbeeld: `127.0.0.0/8 Run example.php`

Dit kan handig zijn als u voor bepaalde IP-adressen en/of CIDR's specifieke PHP-code wilt uitvoeren.

Als "Whitelist" wordt gebruikt en de signature wordt getriggerd, zal het script alle detecties resetten (als er detecties zijn geweest) en de testfunctie afbreken. `[Param]` wordt genegeerd. Deze functie werkt als een whitelist, om te voorkomen dat bepaalde IP-adressen en/of CIDR's worden gedetecteerd.

Voorbeeld: `127.0.0.1/32 Whitelist`

Als "Greylist" wordt gebruikt en de signature wordt getriggerd, zal het script alle detecties resetten (als er detecties zijn geweest) en doorgaan met het verwerken van het volgende signatuurbestand. `[Param]` wordt genegeerd.

Voorbeeld: `127.0.0.1/32 Greylist`

Als "Deny" wordt gebruikt en de signature wordt getriggerd, wordt de toegang tot de beveiligde pagina geweigerd, ervan uitgaande dat er geen whitelist-signature is getriggerd voor het opgegeven IP-adres en/of de opgegeven CIDR. "Deny" is wat u wilt gebruiken om een IP-adres en/of CIDR-bereik daadwerkelijk te blokkeren. Wanneer signatures worden getriggerd die "Deny" gebruiken, wordt de pagina "Toegang Geweigerd" van het script gegenereerd en wordt het verzoek aan de beveiligde pagina afgebroken.

De `[Param]`-waarde die door "Deny" wordt geaccepteerd, wordt doorgegeven aan de uitvoer van de pagina "Toegang Geweigerd", en aan de klant/gebruiker getoond als de genoemde reden waarom de toegang tot de gevraagde pagina is geweigerd. Het kan een korte en eenvoudige zin zijn die uitlegt waarom u ervoor hebt gekozen om ze te blokkeren (alles volstaat, zelfs een eenvoudig "Toegang tot deze website is niet toegestaan"), of een van een klein aantal steekwoorden die door het script worden geleverd; als zo'n steekwoord wordt gebruikt, vervangt het script het door een vooraf opgestelde uitleg waarom de klant/gebruiker is geblokkeerd.

De vooraf opgestelde uitleg heeft L10N-ondersteuning en kan door het script worden vertaald op basis van de taal die u opgeeft bij de richtlijn `lang` van de scriptconfiguratie. Daarnaast kunt u het script instrueren om "Deny"-signatures te negeren op basis van hun `[Param]`-waarde (als ze deze steekwoorden gebruiken), via de richtlijnen in de scriptconfiguratie (elk steekwoord heeft een overeenkomstige richtlijn om de bijbehorende signatures te verwerken of te negeren). `[Param]`-waarden die deze steekwoorden niet gebruiken, hebben echter geen L10N-ondersteuning en zullen daarom NIET door het script worden vertaald, en zijn bovendien niet rechtstreeks te beheren via de scriptconfiguratie.

De beschikbare steekwoorden zijn:
- Attacks
- Bogon
- Cloud
- Generic
- Legal
- Malware
- Proxy
- Spam

#### 6.1 TAGS

##### 6.1.0 SECTIETAGS

Als u uw aangepaste signatures in afzonderlijke secties wilt splitsen, kunt u deze afzonderlijke secties voor het script identificeren door onmiddellijk na de signatures van elke sectie een "sectietag" toe te voegen, samen met de naam van uw signatuursectie (zie het onderstaande voorbeeld).

```
# Sectie 1.
1.2.3.4/32 Deny Bogon
2.3.4.5/32 Deny Cloud
4.5.6.7/32 Deny Generic
5.6.7.8/32 Deny Spam
6.7.8.9/32 Deny Proxy
Tag: Sectie 1
```

Om sectietagging te onderbreken en ervoor te zorgen dat tags niet ten onrechte worden gekoppeld aan signatuursecties van eerder in de signatuurbestanden, zorgt u er gewoon voor dat er ten minste twee opeenvolgende regeleinden staan tussen uw tag en uw eerdere signatuursecties. Signatures zonder tag krijgen standaard "IPv4" of "IPv6" (afhankelijk van welke soorten signatures worden getriggerd).

```
1.2.3.4/32 Deny Bogon
2.3.4.5/32 Deny Cloud

4.5.6.7/32 Deny Generic
5.6.7.8/32 Deny Spam
Tag: Sectie 1
```

In het bovenstaande voorbeeld worden `1.2.3.4/32` en `2.3.4.5/32` getagd als "IPv4", terwijl `4.5.6.7/32` en `5.6.7.8/32` worden getagd als "Sectie 1".

Dezelfde logica kan ook worden toegepast om andere soorten tags te scheiden.

In het bijzonder kunnen sectietags erg handig zijn voor foutopsporing wanneer valse positieven optreden, doordat ze een eenvoudige manier bieden om de exacte oorzaak van het probleem te vinden. Ze kunnen ook erg handig zijn om logboekvermeldingen te filteren bij het bekijken van logbestanden via de logs-pagina van de front-end (sectienamen kunnen daar worden aangeklikt en als filtercriterium worden gebruikt). Als sectietags voor bepaalde signatures zijn weggelaten, gebruikt CIDRAM, wanneer die signatures worden getriggerd, de naam van het signatuurbestand samen met het type van het geblokkeerde IP-adres (IPv4 of IPv6) als terugvaloptie, en dus zijn sectietags volledig optioneel. In sommige gevallen kunnen ze echter wel aan te raden zijn, bijvoorbeeld wanneer signatuurbestanden vage namen hebben of wanneer het anders moeilijk zou zijn om duidelijk vast te stellen welke signatures een verzoek hebben geblokkeerd.

##### 6.1.1 VERVALTIJDTAGS

Als u wilt dat signatures na verloop van tijd vervallen, kunt u, op vergelijkbare wijze als bij sectietags, een "vervaltijdtag" gebruiken om aan te geven wanneer signatures niet meer geldig moeten zijn. Vervaltijdtags gebruiken het formaat `JJJJ.MM.DD` (zie het onderstaande voorbeeld).

```
# Sectie 1.
1.2.3.4/32 Deny Generic
2.3.4.5/32 Deny Generic
Expires: 2016.12.31
```

Verlopen signatures worden nooit getriggerd.

##### 6.1.2 HERKOMSTTAGS

Als u het land van herkomst voor een bepaalde signature wilt opgeven, kunt u dit doen met een "herkomsttag". Een herkomsttag accepteert een "[ISO 3166-1 2-letterige](https://nl.wikipedia.org/wiki/ISO_3166-1)" code die overeenkomt met het land van herkomst van de signatures waarop deze van toepassing is. Deze codes moeten in hoofdletters worden geschreven (kleine letters worden niet correct weergegeven). Wanneer een herkomsttag wordt gebruikt, wordt deze toegevoegd aan het logveld "Waarom geblokkeerd" voor alle verzoeken die zijn geblokkeerd door de signatures waarop de tag is toegepast.

Als de optionele component "flags CSS" is geïnstalleerd, wordt bij het bekijken van logbestanden via de front-end de informatie die door herkomsttags is toegevoegd, vervangen door de vlag van het overeenkomstige land. Deze informatie, in ruwe vorm of als landvlag, kan worden aangeklikt, waarna de logboekvermeldingen worden gefilterd op andere, vergelijkbaar geïdentificeerde vermeldingen (waardoor bezoekers van de logs-pagina in feite kunnen filteren op land van herkomst).

Notitie: Technisch gezien is dit geen vorm van geolocatie, omdat er geen specifieke informatie over binnenkomende IP-adressen wordt opgezocht; in plaats daarvan kunnen we expliciet een land van herkomst opgeven voor verzoeken die door specifieke signatures worden geblokkeerd. Meerdere herkomsttags zijn toegestaan binnen dezelfde signatuursectie.

Hypothetisch voorbeeld:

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

Alle tags kunnen samen worden gebruikt, en alle tags zijn optioneel (zie het onderstaande voorbeeld).

```
# Voorbeeld Sectie.
1.2.3.4/32 Deny Generic
Origin: US
Tag: Voorbeeld Sectie.
Expires: 2016.12.31
```

##### 6.1.3 UITSTELTAGS

Wanneer grote aantallen signatuurbestanden zijn geïnstalleerd en actief worden gebruikt, kunnen installaties behoorlijk complex worden, en kunnen er signatures zijn die elkaar overlappen. Om in deze gevallen te voorkomen dat meerdere, overlappende signatures bij blokgebeurtenissen worden getriggerd, kunnen uitsteltags worden gebruikt om specifieke signatuursecties uit te stellen wanneer een ander specifiek signatuurbestand is geïnstalleerd en actief wordt gebruikt. Dit kan handig zijn wanneer sommige signatures vaker worden bijgewerkt dan andere, om de minder vaak bijgewerkte signatures uit te stellen ten gunste van de vaker bijgewerkte.

Uitsteltags worden op dezelfde manier gebruikt als andere soorten tags. De waarde van de tag moet overeenkomen met een geïnstalleerd en actief gebruikt signatuurbestand, waarvoor moet worden uitgesteld.

Voorbeeld:

```
1.2.3.4/32 Deny Generic
Origin: AA
2.3.4.5/32 Deny Generic
Origin: BB
Defers to: preferred_signatures.dat
```

##### 6.1.4 PROFIELTAGS

Profieltags bieden een manier om aanvullende informatie op de IP-testpagina weer te geven, en kunnen door modules en aanvullende regels worden gebruikt voor complexer gedrag en nauwkeurigere besluitvorming.

Profieltags worden op dezelfde manier gebruikt als andere soorten tags. De waarden van profieltags kunnen worden gebruikt als voorwaarde voor modules en aanvullende regels. Profieltags kunnen meerdere waarden bevatten door deze waarden met een puntkomma te scheiden. De eindgebruiker ziet de waarden van profieltags nooit.

Voorbeeld:

```
1.2.3.4/32 Deny Generic
2.3.4.5/32 Deny Generic
Profile: Example;Just some generic stuff;Foo;Bar
Origin: BB
```

##### 6.1.5 DATUMBEREIKEN VOOR AFZONDERLIJKE SIGNATURES

Vervaltijdtags gelden voor een hele signatuursectie. Om een afzonderlijke signature tot een datumbereik te beperken, voegt u `from`, `until` of beide toe aan het einde van de signatureregel.

```
# Actief vanaf het begin van 1 januari 2027.
1.2.3.4/32 Deny Generic from 2027.01.01

# Actief tot het begin van 1 februari 2027.
2.3.4.5/32 Deny Generic until 2027.02.01

# Alleen actief in januari 2027.
4.5.6.7/32 Deny Generic from 2027.01.01 until 2027.02.01
```

- Datums moeten het formaat `JJJJ.MM.DD` of `JJJJ-MM-DD` gebruiken.
- Een signature wordt actief om 00:00 uur op de `from`-datum, en is niet meer actief vanaf 00:00 uur op de `until`-datum (de `until`-datum zelf valt er niet onder). De tijdzone wordt bepaald door de configuratierichtlijn `general➡timezone`.
- Als u beide gebruikt, moet `from` vóór `until` staan. In de omgekeerde volgorde wordt `until` niet herkend als datumbeperking, en blijft het onderdeel van de `[Param]`-waarde.
- Vanaf CIDRAM v4.2.4 werken datumbeperkingen met of zonder `[Param]`-waarde (bijv. `1.2.3.4/32 Whitelist until 2027.02.01`). In eerdere versies worden ze genegeerd bij signatures zonder `[Param]`-waarde, waardoor een `Whitelist`- of `Greylist`-signature met een datum altijd actief is. Voeg voor die versies een willekeurig woord toe als `[Param]`-waarde (bijv. `1.2.3.4/32 Whitelist Temporary until 2027.02.01`).

Aanvullende regels ondersteunen ook datumbeperkingen (zie [start- en vervaldatums van aanvullende regels](#user-content-AUX_DATES)).

#### 6.2 YAML

##### 6.2.0 YAML-BASICS

Een vereenvoudigde vorm van YAML-markup kan in signatuurbestanden worden gebruikt om gedrag en instellingen te bepalen die specifiek zijn voor afzonderlijke signatuursecties. Dit kan handig zijn als u de waarde van uw configuratierichtlijnen wilt laten afwijken op basis van afzonderlijke signatures en signatuursecties (bijvoorbeeld; als u een e-mailadres voor supporttickets wilt aanbieden aan gebruikers die door een bepaalde signature zijn geblokkeerd, maar niet aan gebruikers die door andere signatures zijn geblokkeerd; als u wilt dat bepaalde signatures een doorverwijzing naar een pagina activeren; als u een signatuursectie wilt markeren voor gebruik met hCaptcha; als u geblokkeerde toegangspogingen in afzonderlijke bestanden wilt loggen op basis van afzonderlijke signatures en/of signatuursecties).

Het gebruik van YAML-markup in de signatuurbestanden is volledig optioneel (d.w.z. u kunt het gebruiken als u dat wenst, maar u bent daartoe niet verplicht), en het kan gebruikmaken van de meeste (maar niet alle) configuratierichtlijnen.

Notitie: De implementatie van YAML-markup in CIDRAM is zeer simplistisch en zeer beperkt; Deze is bedoeld om aan de specifieke eisen van CIDRAM te voldoen op een manier die vertrouwd aanvoelt voor wie YAML-markup kent, maar volgt noch voldoet aan de officiële specificaties (en zal zich daarom niet op dezelfde manier gedragen als grondigere implementaties elders, en is misschien niet geschikt voor andere projecten).

In CIDRAM worden YAML-markupsegmenten voor het script geïdentificeerd door drie streepjes ("---"), en eindigen ze samen met de signatuursecties waarin ze staan bij een dubbel regeleinde. Een typisch YAML-markupsegment binnen een signatuursectie bestaat uit drie streepjes op een regel onmiddellijk na de lijst van CIDR's en eventuele tags, gevolgd door een tweedimensionale lijst van sleutel-waardeparen (eerste dimensie, categorieën van configuratierichtlijnen; tweede dimensie, configuratierichtlijnen) die aangeeft welke configuratierichtlijnen moeten worden gewijzigd (en naar welke waarden) wanneer een signature in die signatuursectie wordt getriggerd (zie de onderstaande voorbeelden).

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

#### 6.3 EXTRA INFORMATIE

##### 6.3.0 SIGNATUURSECTIES NEGEREN

Als u wilt dat CIDRAM bepaalde secties in de signatuurbestanden volledig negeert, kunt u het bestand `ignore.dat` gebruiken om op te geven welke secties moeten worden genegeerd. Schrijf op een nieuwe regel `Ignore`, gevolgd door een spatie, gevolgd door de naam van de sectie die CIDRAM moet negeren (zie het onderstaande voorbeeld).

```
Ignore Sectie 1
```

Dit kan ook via de interface op de pagina "sectielijst" van de front-end van CIDRAM.

##### 6.3.1 AANVULLENDE REGELS

Als u het schrijven van uw eigen aangepaste signatuurbestanden of aangepaste modules te ingewikkeld vindt, is een eenvoudiger alternatief mogelijk om de interface te gebruiken op de pagina "aanvullende regels" van de front-end van CIDRAM. Door de juiste opties te selecteren en gegevens over specifieke soorten verzoeken op te geven, kunt u CIDRAM instrueren hoe op die verzoeken moet worden gereageerd. "Aanvullende regels" worden uitgevoerd nadat alle signatuurbestanden en modules al zijn uitgevoerd.

###### 6.3.1.1 VOORWAARDEN VAN AANVULLENDE REGELS

Elke aanvullende regel kan waarden van een verzoek testen, zoals het IP-adres, de gebruikersagent, de URI, het aantal signatures, of de reden voor blokkering. Kies voor elke voorwaarde een vergelijkingsmethode en voer een of meer waarden in. Een voorwaarde kan ook worden omgekeerd door de optie "niet gelijk" (≠) te kiezen in plaats van de optie "gelijk" (=) (bij andere vergelijkingsmethoden kunnen deze worden weergegeven als ≇ en ≅, of als ≉ en ≈). In de gegevens van aanvullende regels staan deze onder respectievelijk `But not if matches` en `If matches`.

De volgende vergelijkingsmethoden zijn beschikbaar:

- **Directe stringvergelijking** vergelijkt de waarde van de voorwaarde rechtstreeks met de opgegeven waarde. Numerieke vergelijkingen worden ook ondersteund wanneer de opgegeven waarde begint met `>`, `>=`, `<`, of `<=`, gevolgd door een getal. Voorbeelden zijn `>1000`, `>=100`, `<10`, en `<=1`. Directe en numerieke vergelijkingen zijn nuttig voor waarden zoals `SignatureCount` en `Infractions`.
- **Wildcards in Windows-stijl** gebruiken `*` om met nul of meer tekens overeen te komen. Zo komt `Mozilla*Firefox*` overeen met gebruikersagenten die zowel de aanduiding Mozilla als Firefox bevatten. De vergelijking is hoofdlettergevoelig en geldt voor de hele waarde. Deze methode gebruikt geen `?` of andere wildcardtekens.
- **Reguliere expressies** gebruiken PHP/PCRE-patronen. Het patroon moet scheidingstekens bevatten en kan vlaggen bevatten, bijvoorbeeld `/^Cloud service.*$/i`. Vanggroepen kunnen in de naam van de regel of in de gedetailleerde reden voor blokkering worden gebruikt met terugverwijzingen zoals `\1`.
- **Automatisch detecteren** herkent de syntaxis van reguliere expressies wanneer de opgegeven waarde de vorm heeft van een geldig patroon met scheidingstekens. Anders worden wildcards in Windows-stijl gebruikt als de waarde `*` bevat, of een directe of numerieke vergelijking als dat niet zo is. Gebruik deze methode wanneer de waarden van een regel waarschijnlijk verschillende formaten vereisen, of kies uitdrukkelijk een methode wanneer voorspelbare, ondubbelzinnige vergelijking belangrijk is.

De vergelijkingsvelden gebruiken **Waarom geblokkeerd** en **Waarom geblokkeerd (gedetailleerd)** voor verschillende soorten informatie:

- **Waarom geblokkeerd** is de korte, cumulatieve reden die in de logboeken wordt vastgelegd. Deze kan de korte naam van de reden, gegevens over herkomst of aanbieder, en gegevens over de locatie van de signature bevatten. Bijvoorbeeld: `Cloud service ("UK-2 Limited", L19762:F0, [AE])`.
- **Waarom geblokkeerd (gedetailleerd)** is het langere bericht dat de blokkering aan de gebruiker moet uitleggen. Het kan gewone tekst of HTML bevatten en kan per taal of signature verschillen.

Om bijvoorbeeld overeen te komen met het voorvoegsel `Cloud service` van de gedetailleerde reden, kiest u **Wildcards in Windows-stijl** en voert u `Cloud service*` in. Om alleen met de exacte tekst van de korte reden overeen te komen, kiest u **Directe stringvergelijking** en voert u de volledige korte reden in zonder de afsluitende `!`, omdat de interface dat leesteken buiten de opgeslagen veldwaarde kan toevoegen.

De vergelijkingslogica bepaalt of een regel wordt geactiveerd:

- **Any** activeert de regel wanneer aan ten minste één `If matches`-voorwaarde wordt voldaan. `But not if matches`-voorwaarden waaraan wordt voldaan, sluiten de regel uit.
- **All** vereist dat aan elke `If matches`-voorwaarde wordt voldaan en dat aan geen enkele `But not if matches`-voorwaarde wordt voldaan.

Een regel zonder `If matches`-voorwaarden en met alleen `But not if matches`-voorwaarden kan met de logica **All** ook als uitsluitingsregel werken: de regel wordt geactiveerd als aan geen van de uitgesloten voorwaarden wordt voldaan.

De volgende gegevens van een aanvullende regel komen bijvoorbeeld overeen met een verzoek met een hoog aantal signatures van een niet-strikt profiel, en blokkeren het:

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

De regel combineert een profielvoorwaarde met de numerieke voorwaarde `>=3` voor het aantal signatures. Omdat de regel de logica **All** gebruikt, moet aan beide voorwaarden worden voldaan.

###### 6.3.1.2 <a name="AUX_DATES"></a>START- EN VERVALDATUMS VAN AANVULLENDE REGELS

Een aanvullende regel kan optioneel een startdatum, een vervaldatum, of beide krijgen. Op de pagina met aanvullende regels zijn dit de velden voor wanneer de regel moet beginnen en wanneer deze moet verlopen. In de gegevens van aanvullende regels heten ze `From` en `Expiry`:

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

Net als bij de datumbeperkingen voor signatures is het formaat `JJJJ.MM.DD` of `JJJJ-MM-DD`, en is de regel actief vanaf het begin van de `From`-datum tot het begin van de `Expiry`-datum.

*`Method` bepaalt de vergelijkingsmethode: `RegEx` voor reguliere expressies, `WinEx` voor wildcards in Windows-stijl, of `Auto` voor automatische detectie. Als u dit weglaat, wordt directe stringvergelijking gebruikt.*

###### 6.3.1.3 VANGGROEPEN EN TERUGVERWIJZINGEN

Tekst die door een reguliere expressie is opgevangen, kan worden ingevoegd in de naam van de regel (die de korte reden wordt) en in de gedetailleerde reden voor blokkering. Gebruik `\1` voor de eerste vanggroep, `\2` voor de tweede, enzovoort.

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

Bij een verzoek met de gebruikersagent `Mozilla EvilBot/2.1` is de korte reden `Unwanted agent EvilBot`, en de gedetailleerde reden `Requests from EvilBot (version 2.1) aren't permitted.`.

Welke voorwaarde de opgevangen tekst levert, hangt af van de vergelijkingslogica:

- **Any**: De eerste voorwaarde waaraan wordt voldaan, levert de opgevangen tekst.
- **All**: Alleen de voorwaarde die als laatste wordt geëvalueerd, levert de opgevangen tekst. CIDRAM evalueert voorwaarden in een eigen, vaste volgorde, niet in de volgorde waarin ze in de regel staan (bijv. de query wordt vóór de referrer geëvalueerd, en de referrer vóór de gebruikersagent). Als de laatst geëvalueerde voorwaarde geen reguliere expressie met vanggroepen is, worden de terugverwijzingen niet vervangen.

Opgevangen tekst is afkomstig uit het verzoek, en kan daarom vrij worden gekozen door wie het verzoek verstuurt. Vanaf CIDRAM v4.2.4 worden speciale HTML-tekens in opgevangen tekst ge-escaped (ze kunnen daarom in de logboeken als entiteiten verschijnen, zoals `&lt;`). Eerdere versies voegen opgevangen tekst ongewijzigd in, ook in de pagina die aan geblokkeerde gebruikers wordt getoond. In beide gevallen kunt u vanggroepen het beste beperken tot de tekens die u verwacht (zoals `[0-9.]+`), in plaats van alles op te vangen (zoals `.+`).

###### 6.3.1.4 <a name="AUX_EMAIL"></a>E-MAILMELDINGEN

Een aanvullende regel kan u een e-mail sturen wanneer deze wordt geactiveerd.

1. Installeer de component PHPMailer via de updates-pagina van de front-end, en vul de bijbehorende configuratierichtlijnen in.
2. Vul zowel `general➡email_notification_address` als `general➡email_notification_name` in. Als een van beide leeg is, worden er geen meldingen aangemaakt.
3. Schakel op de pagina met aanvullende regels voor de regel de optie **Stuur een triggermelding naar het geconfigureerde e-mailmeldingsadres** in. In de gegevens van aanvullende regels is dit `Email: true`.
4. Houd de fase **Verwerk de wachtrij van triggermelding e-mails** ingeschakeld bij `general➡stages`.

De richtlijn `general➡email_notification_when` bepaalt wanneer meldingen worden verzonden:

Waarde | Gedrag
:--|:--
`Immediately` | Voor elk verzoek dat een melding activeert, wordt één e-mail verzonden.
`After24Hours` | Meldingen worden in een wachtrij geplaatst, en gebundeld verzonden door het eerste verzoek dat ten minste 24 uur na de vorige verzending wordt verwerkt.
`ManuallyOnly` | Meldingen blijven in de wachtrij totdat de verzending handmatig wordt gestart.

*Waarschuwing: `Immediately` kent geen limiet. Een regel die vaak overeenkomt, kan zeer veel e-mails genereren. Gebruik dit alleen voor regels die naar verwachting zelden overeenkomen.*

Elke melding bevat gegevens over het verzoek, waaronder het volledige IP-adres, ook wanneer pseudonimisering van IP-adressen is ingeschakeld.

**Meldingen in de wachtrij handmatig verzenden.** Meldingen in de wachtrij kunnen ook vanuit uw eigen PHP-script worden verzonden, bijvoorbeeld via cron. Dit werkt met zowel `After24Hours` als `ManuallyOnly`.

```PHP
<?php
require_once '/path/to/the/vault/directory/loader.php';
$CIDRAM = new \CIDRAM\CIDRAM\Core();
$CIDRAM->initialiseCache();
$CIDRAM->manuallyTrigger();
```

Vóór CIDRAM v4.2.4 moet `initialiseCache` vóór `manuallyTrigger` worden aangeroepen (latere versies doen dit automatisch). Als uw configuratie- of cachebestand niet op de standaardlocatie staat (bijvoorbeeld wanneer u voor elk domein een apart configuratiebestand gebruikt), geef dan de paden door aan de constructor: `new \CIDRAM\CIDRAM\Core($ConfigurationPath, $CachePath)`.

Bij `ManuallyOnly` wordt de wachtrij verwijderd als er zeven dagen lang geen nieuwe melding aan wordt toegevoegd. Plan het script daarom zo in dat het vaker wordt uitgevoerd (bijv. dagelijks):

```
0 6 * * * php /path/to/your/send-notifications.php
```

###### 6.3.1.5 WEBHOOKS

Een webhook is een URL waarnaar CIDRAM gegevens verzendt wanneer een regel wordt geactiveerd, zodat andere software over de gebeurtenis kan worden geïnformeerd. Gebruik op de pagina met aanvullende regels de optie **Webhook toevoegen**. In de gegevens van aanvullende regels:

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

- CIDRAM verzendt een `POST`-verzoek met informatie over het verzoek, zoals `ID`, `DateTime`, `IPAddr`, `UA`, `rURI`, `SignatureCount`, en `WhyReason`.
- Plaatsaanduidingen zoals `{IPAddr}` of `{UA}` in de URL worden vervangen door de bijbehorende waarden (URL-gecodeerd).
- Webhooks worden toegepast ongeacht of het verzoek wordt geblokkeerd.
- De fase **Webhooks uitvoeren** moet zijn ingeschakeld bij `general➡stages` (standaard is deze ingeschakeld).
- Webhooks worden aangeroepen terwijl het verzoek van de bezoeker wordt verwerkt, waardoor een traag eindpunt het antwoord vertraagt. De standaardtijdslimiet wordt bepaald door `general➡default_timeout`.
- De verzonden gegevens bevatten het volledige IP-adres van de bezoeker, ook wanneer pseudonimisering van IP-adressen is ingeschakeld. Verzend ze alleen naar eindpunten die u vertrouwt, bij voorkeur via HTTPS, en houd rekening met uw privacyverplichtingen.

Signatuursecties kunnen ook een webhook definiëren, via [YAML](#user-content-SECTION6):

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

`Params` voegt extra velden toe aan de verzonden gegevens, en plaatsaanduidingen in de waarden ervan worden vervangen door de bijbehorende waarden. Hiervoor is CIDRAM v4.2.4 of later vereist (in eerdere versies veroorzaakt het gebruik ervan een fatale fout).

##### 6.3.2 AANGEPASTE SIGNATUURBESTANDEN OPSLAAN EN ACTIVEREN

Bij CIDRAM v2 en eerder vindt u in de vault twee bestanden: `ipv4_custom.dat.RenameMe` en `ipv6_custom.dat.RenameMe`. U kunt uw aangepaste signatures in die bestanden opslaan, of, als u dat liever hebt, nieuwe bestanden voor uw aangepaste signatures aanmaken en ze een naam naar keuze geven. Bij CIDRAM v2 en eerder moeten aangepaste signatuurbestanden in de basismap van de vault worden opgeslagen.

Bij CIDRAM v3 en later zijn er geen vooraf meegeleverde bestanden voor aangepaste signatures, maar u kunt wel zelf nieuwe bestanden voor uw aangepaste signatures aanmaken en deze naar wens benoemen. Bij CIDRAM v3 en later moeten aangepaste signatuurbestanden worden opgeslagen in de daarvoor bestemde map "signatures" van uw CIDRAM-installatie.

Om aangepaste signatuurbestanden te "activeren", moeten ze worden vermeld in de configuratierichtlijn "ipv4" of "ipv6" van uw configuratiebestand (afhankelijk van of de aangepaste signatuurbestanden bedoeld zijn voor IPv4- of IPv6-signatures).

Bij CIDRAM v2 en eerder zijn "ipv4" en "ipv6" te vinden onder de configuratiecategorie "signatures".

Bij CIDRAM v3 en later zijn "ipv4" en "ipv6" te vinden onder de configuratiecategorie "components".

#### 6.4 <a name="MODULE_BASICS"></a>BASICS (VOOR MODULES)

Modules kunnen worden gebruikt om de functionaliteit van CIDRAM uit te breiden, extra taken uit te voeren, of aanvullende logica te verwerken.

Omdat modules als PHP-bestanden worden geschreven, kunt u, als u voldoende bekend bent met de CIDRAM-codebase, uw modules structureren zoals u wilt, en uw module-signatures schrijven zoals u wilt (binnen de grenzen van wat met PHP mogelijk is).

*Notitie: Als u niet vertrouwd bent met het werken met PHP-code, wordt het niet aanbevolen om uw eigen modules te schrijven.*

CIDRAM biedt een aantal functies die modules kunnen gebruiken, waardoor het eenvoudiger wordt om uw eigen modules te schrijven. Informatie over deze functionaliteit wordt hieronder beschreven.

#### 6.5 MODULEFUNCTIONALITEIT

##### 6.5.0 "$this->trigger"

Module-signatures worden meestal geschreven met `$this->trigger`. In de meeste gevallen is deze methode belangrijker dan al het andere voor het schrijven van modules.

`$this->trigger` accepteert 4 parameters: `$Condition`, `$ReasonShort`, `$ReasonLong` (optioneel), en `$DefineOptions` (optioneel).

De waarheidswaarde van `$Condition` wordt geëvalueerd, en indien waar (true), wordt de signature "getriggerd". Indien onwaar (false), wordt de signature *niet* "getriggerd". `$Condition` bevat meestal PHP-code die een voorwaarde evalueert die ertoe moet leiden dat een verzoek wordt geblokkeerd.

`$ReasonShort` wordt vermeld in het veld "Waarom geblokkeerd" wanneer de signature wordt "getriggerd".

`$ReasonLong` is een optioneel bericht dat aan de gebruiker/client wordt getoond wanneer deze wordt geblokkeerd, om uit te leggen waarom. Als dit wordt weggelaten, wordt standaard het bericht "Toegang Geweigerd" gebruikt.

`$DefineOptions` is een optionele array met sleutel/waarde-paren, die wordt gebruikt om configuratieopties te definiëren die specifiek zijn voor de instantie. De configuratieopties worden toegepast wanneer de signature wordt "getriggerd".

`$this->trigger` retourneert true als de signature is "getriggerd", en false als dat niet het geval is.

##### 6.5.1 "$this->bypass"

Signature-bypasses worden meestal geschreven met `$this->bypass`.

`$this->bypass` accepteert 3 parameters: `$Condition`, `$ReasonShort`, en `$DefineOptions` (optioneel).

De waarheidswaarde van `$Condition` wordt geëvalueerd, en indien waar (true), wordt de bypass "getriggerd". Indien onwaar (false), wordt de bypass *niet* "getriggerd". `$Condition` bevat meestal PHP-code die een voorwaarde evalueert die ertoe moet leiden dat een verzoek *niet* wordt geblokkeerd.

`$ReasonShort` wordt vermeld in het veld "Waarom geblokkeerd" wanneer de bypass wordt "getriggerd".

`$DefineOptions` is een optionele array met sleutel/waarde-paren, die wordt gebruikt om configuratieopties te definiëren die specifiek zijn voor de instantie. De configuratieopties worden toegepast wanneer de bypass wordt "getriggerd".

`$this->bypass` retourneert true als de bypass is "getriggerd", en false als dat niet het geval is.

##### 6.5.2 "$this->dnsReverse"

Dit kan worden gebruikt om de hostnaam van een IP-adres op te halen. Als u een module wilt maken om hostnamen te blokkeren, kan deze methode nuttig zijn.

Voorbeeld:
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

#### 6.6 MODULEVARIABELEN

Modules worden in hun eigen bereik (scope) uitgevoerd, en variabelen die door een module zijn gedefinieerd, zijn niet toegankelijk voor andere modules of voor het bovenliggende script, tenzij ze zijn opgeslagen in de array `$CIDRAM` (al het andere wordt gewist nadat de uitvoering van de module is voltooid).

Hieronder vindt u enkele veelvoorkomende variabelen die handig kunnen zijn voor uw module:

Variabele | Beschrijving
----|----
`$this->BlockInfo['DateTime']` | De huidige datum en tijd.
`$this->BlockInfo['IPAddr']` | IP-adres van het huidige verzoek.
`$this->BlockInfo['IPAddrResolved']` | Als het IP-adres van het huidige verzoek een 6to4-, Teredo- of ISATAP-adres is, wordt dit omgezet naar het IPv4-equivalent. Zo niet, dan het IP-adres van het huidige verzoek.
`$this->BlockInfo['ScriptIdent']` | CIDRAM-scriptversie.
`$this->BlockInfo['Query']` | De query van het huidige verzoek.
`$this->BlockInfo['Referrer']` | De referrer van het huidige verzoek (indien aanwezig).
`$this->BlockInfo['UA']` | De user-agent van het huidige verzoek.
`$this->BlockInfo['UALC']` | De user-agent van het huidige verzoek (in kleine letters).
`$this->BlockInfo['ReasonMessage']` | Het bericht dat aan de gebruiker/client van het huidige verzoek wordt getoond als deze wordt geblokkeerd.
`$this->BlockInfo['SignatureCount']` | Het aantal signatures dat voor het huidige verzoek is getriggerd.
`$this->BlockInfo['Signatures']` | Referentie-informatie over alle signatures die voor het huidige verzoek zijn getriggerd.
`$this->BlockInfo['WhyReason']` | Referentie-informatie over alle signatures die voor het huidige verzoek zijn getriggerd.
`$this->BlockInfo['Request_Method']` | De aanvraagmethode van het huidige verzoek.
`$this->BlockInfo['Protocol']` | Het protocol van het huidige verzoek.

#### 6.7 <a name="REPORTING"></a>RAPPORTAGE

Modules kunnen IP-adressen rapporteren, en kunnen "rapporthandlers" registreren om te bepalen wat er met die rapporten gebeurt (bijv. ze naar een externe dienst verzenden).

##### 6.7.0 EEN RAPPORT INDIENEN

`$this->Reporter->report` accepteert 3 parameters: `$Categories` (een geheel getal of een array van gehele getallen), `$Comments` (een string of een array van strings), en `$IP` (het IP-adres dat wordt gerapporteerd). De categorienummers volgen de [rapportcategorieën van AbuseIPDB](https://www.abuseipdb.com/categories).

Rapporten voor hetzelfde IP-adres worden tijdens een verzoek samengevoegd.

##### 6.7.1 EEN RAPPORTHANDLER REGISTREREN

`$this->Reporter->addHandler` accepteert een `callable`, die 2 parameters ontvangt:

- `array $Report`, met `Categories` (een array van categorienummers), `Comments` (één string, die begint met `Automated report` en de datum en tijd), en `IP`.
- `string $DateTime`, het tijdstip van het rapport in ISO 8601-formaat.

Deze voorbeeldmodule blokkeert verzoeken om een bepaald bestand, rapporteert ze, en schrijft elk rapport naar een bestand:

```PHP
<?php
$this->Reporter->addHandler(function (array $Report, string $DateTime) {
    \file_put_contents($this->Vault . 'my-reports.log', $Report['IP'] . ' ' . $Report['Comments'] . "\n", \FILE_APPEND);
});

if ($this->trigger(\strpos($this->BlockInfo['rURI'], '/secret.sql') !== false, 'Probe')) {
    $this->Reporter->report([15, 21], ['Probe for SQL dumps detected.'], $this->BlockInfo['IPAddr']);
}
```

##### 6.7.2 WANNEER HANDLERS WORDEN AANGEROEPEN

Handlers worden eenmaal aangeroepen voor elk gerapporteerd IP-adres, nadat de modules en aanvullende regels zijn uitgevoerd. Let op:

- Een rapport wordt alleen aan handlers doorgegeven als het ten minste één categorie en ten minste één opmerking bevat.
- Er worden geen handlers aangeroepen voor verzoeken op de witte lijst, wanneer een aanvullende regel rapporten onderdrukt, of wanneer de fase **Rapportage uitvoeren** is uitgeschakeld.
- Als er geen handler is geregistreerd, worden rapporten nergens naartoe verzonden. Als `logging➡report_log` is ingesteld, worden rapporten met opmerkingen toch gelogd (gemarkeerd als mislukt).

#### 6.8 <a name="READING_IP_TRACKING"></a>IP-TRACKINGGEGEVENS LEZEN VANUIT ANDERE PHP-CODE

Andere PHP-code kan de IP-trackinggegevens van CIDRAM lezen via de cache ervan (CIDRAM v4+):

```PHP
<?php
require_once '/path/to/the/vault/directory/loader.php';
$CIDRAM = new \CIDRAM\CIDRAM\Core();
$CIDRAM->initialiseCache();

// Het aantal overtredingen van één IP-adres, of false als het niet wordt getrackt.
$Infractions = $CIDRAM->Cache->getEntry('Tracking-192.0.2.1');

// Alle getrackte IP-adressen.
$Entries = $CIDRAM->Cache->getAllEntriesWhere('~^Tracking-(?!.*-MinimumTime$)(.+)$~', '\1');
foreach ($Entries as $IPAddr => $Entry) {
    echo $IPAddr . ': ' . $Entry['Data'] . ' infractions, expires ' . date('c', $Entry['Time']) . "\n";
}
```

Een IP-adres wordt verbannen wanneer het aantal overtredingen ervan `signatures➡infraction_limit` bereikt. Als uw configuratie- of cachebestand niet op de standaardlocatie staat, geef dan de paden door aan de constructor, zoals beschreven bij [e-mailmeldingen](#user-content-AUX_EMAIL).

---


### 7. <a name="SECTION7"></a>BEKENDE COMPATIBILITEITSPROBLEMEN

De volgende pakketten en producten zijn incompatibel met CIDRAM gebleken:
- __[Endurance Page Cache](https://github.com/CIDRAM/CIDRAM/issues/52)__
- __[Mix.com](https://github.com/CIDRAM/CIDRAM/issues/80)__

Er zijn modules beschikbaar gesteld om ervoor te zorgen dat de volgende pakketten en producten compatibel zijn met CIDRAM:
- __[BunnyCDN](https://github.com/CIDRAM/CIDRAM/issues/56)__
- __[Quic cloud](https://wordpress.org/support/topic/quic-dot-cloud-requires-all-ips-allowed/)__

*Zie ook: [Compatibiliteitskaarten](https://maikuolan.github.io/Compatibility-Charts/).*

---


### 8. <a name="SECTION8"></a>VEELGESTELDE VRAGEN (FAQ)

- [Kan CIDRAM hele landen blokkeren?](#user-content-BLOCK_ENTIRE_COUNTRIES)
- [Hoe vaak worden signatures bijgewerkt?](#user-content-SIGNATURE_UPDATE_FREQUENCY)
- [Ik ben een probleem tegengekomen tijdens het gebruik van CIDRAM en ik weet niet wat ik eraan moet doen! Help alstublieft!](#user-content-ENCOUNTERED_PROBLEM_WHAT_TO_DO)
- [Ik ben door CIDRAM geblokkeerd van een website die ik wil bezoeken! Help alstublieft!](#user-content-BLOCKED_WHAT_TO_DO)
- [Ik heb mezelf geblokkeerd of buitengesloten van mijn eigen CIDRAM-installatie! Hoe kan ik herstellen?](#user-content-RECOVERY)
- [Ik wil CIDRAM v2~v4 gebruiken met een PHP-versie ouder dan 7.2; Kunt u helpen?](#user-content-MINIMUM_PHP_VERSION_V3)
- [Kan ik een enkele CIDRAM-installatie gebruiken om meerdere domeinen te beschermen?](#user-content-PROTECT_MULTIPLE_DOMAINS)
- [Ik wil dit niet zelf installeren en configureren; Kan ik u betalen om alles voor mij te doen?](#user-content-PAY_YOU_TO_DO_IT)
- [Kan ik u of een van de ontwikkelaars van dit project inhuren voor privéwerk?](#user-content-HIRE_FOR_PRIVATE_WORK)
- [Ik heb speciale aanpassingen nodig; Kunt u helpen?](#user-content-SPECIALIST_MODIFICATIONS)
- [Ik ben een ontwikkelaar, websiteontwerper of programmeur. Kan ik werk met betrekking tot dit project aannemen of aanbieden?](#user-content-ACCEPT_OR_OFFER_WORK)
- [Ik wil bijdragen aan het project; Kan ik dit doen?](#user-content-WANT_TO_CONTRIBUTE)
- [Kan ik cron gebruiken om automatisch bij te werken?](#user-content-CRON_TO_UPDATE_AUTOMATICALLY)
- [Wat zijn "overtredingen"?](#user-content-WHAT_ARE_INFRACTIONS)
- [Kan CIDRAM hostnamen blokkeren?](#user-content-BLOCK_HOSTNAMES)
- [Wat kan ik gebruiken voor "default_dns"?](#user-content-WHAT_CAN_I_USE_FOR_DEFAULT_DNS)
- [Kan ik CIDRAM gebruiken om andere dingen dan websites te beschermen (bijv. e-mailservers, FTP, SSH, IRC, enz.)?](#user-content-PROTECT_OTHER_THINGS)
- [Zullen er problemen optreden als ik CIDRAM tegelijk gebruik met CDN's of cachingservices?](#user-content-CDN_CACHING_PROBLEMS)
- [Zal CIDRAM mijn website beschermen tegen DDoS-aanvallen?](#user-content-DDOS_ATTACKS)
- [Wanneer ik modules of signatuurbestanden activeer of deactiveer via de updates-pagina, sorteert deze ze alfanumeriek in de configuratie. Kan ik de manier wijzigen waarop ze worden gesorteerd?](#user-content-CHANGE_COMPONENT_SORT_ORDER)
- [Wat is een "PDO DSN"? Hoe kan ik PDO gebruiken met CIDRAM?](#user-content-HOW_TO_USE_PDO)
- [CIDRAM blokkeert cronjobs; Hoe is dit op te lossen?](#user-content-BLOCK_CRON)
- [Wat betekenen "binnen de signaturelimiet" en "gemarkeerd voor gebruik" bij CAPTCHA's?](#user-content-SIGNATURE_LIMIT_AND_MARKED)

#### <a name="BLOCK_ENTIRE_COUNTRIES"></a>Kan CIDRAM hele landen blokkeren?

Ja. De eenvoudigste manier om dit te doen is door de BGPView-module of de IP-API-module te installeren en deze naar uw behoeften te configureren.

#### <a name="SIGNATURE_UPDATE_FREQUENCY"></a>Hoe vaak worden signatures bijgewerkt?

Hoe vaak signatures worden bijgewerkt, verschilt per signatuurbestand. Alle beheerders van CIDRAM-signatuurbestanden proberen hun signatures over het algemeen zo actueel mogelijk te houden, maar omdat we allemaal andere verplichtingen en levens buiten het project hebben, en niemand van ons wordt betaald voor ons werk eraan, kan een nauwkeurig updateschema niet worden gegarandeerd. Over het algemeen worden signatures bijgewerkt wanneer er genoeg tijd is om dit te doen, en proberen beheerders prioriteiten te stellen op basis van noodzaak en van hoe vaak er veranderingen in bereiken optreden. Hulp wordt altijd gewaardeerd, als u die wilt bieden.

#### <a name="ENCOUNTERED_PROBLEM_WHAT_TO_DO"></a>Ik ben een probleem tegengekomen tijdens het gebruik van CIDRAM en ik weet niet wat ik eraan moet doen! Help alstublieft!

- Gebruikt u de nieuwste versie van de software? Gebruikt u de nieuwste versies van uw signatuurbestanden? Als het antwoord op een van deze twee vragen nee is, probeer dan eerst alles bij te werken, en controleer of het probleem zich blijft voordoen. Als het aanhoudt, lees dan verder.
- Hebt u alle documentatie doorgenomen? Zo niet, doe dat dan. Als het probleem niet met behulp van de documentatie kan worden opgelost, lees dan verder.
- Hebt u de **[issues-pagina](https://github.com/CIDRAM/CIDRAM/issues)** gecontroleerd, om te zien of het probleem al eerder is gemeld? Als het al eerder is gemeld, controleer dan of er suggesties, ideeën en/of oplossingen zijn gegeven, en volg deze zo nodig om te proberen het probleem op te lossen.
- Als het probleem blijft bestaan, vraag dan hulp door een nieuw issue op de issues-pagina aan te maken.

#### <a name="BLOCKED_WHAT_TO_DO"></a>Ik ben door CIDRAM geblokkeerd van een website die ik wil bezoeken! Help alstublieft!

CIDRAM biedt website-eigenaren een manier om ongewenst verkeer te blokkeren, maar het is de verantwoordelijkheid van de website-eigenaren om zelf te beslissen hoe ze CIDRAM willen gebruiken. In het geval van valse positieven met betrekking tot de signatuurbestanden die normaliter met CIDRAM worden meegeleverd, kunnen correcties worden aangebracht, maar om door specifieke websites te worden gedeblokkeerd, moet u contact opnemen met de eigenaren van de websites in kwestie. In gevallen waarin correcties worden aangebracht, moeten zij op zijn minst hun signatuurbestanden en/of installatie bijwerken, en in andere gevallen (zoals bijvoorbeeld wanneer zij hun installatie hebben aangepast, hun eigen aangepaste signatures hebben gemaakt, enz.) is de verantwoordelijkheid om uw probleem op te lossen geheel de hunne, omdat dit buiten onze controle ligt.

#### <a name="RECOVERY"></a>Ik heb mezelf geblokkeerd of buitengesloten van mijn eigen CIDRAM-installatie! Hoe kan ik herstellen?

*Dit item is bedoeld voor website-eigenaren en beheerders. Als u een bezoeker bent die van de website van iemand anders is geblokkeerd, zie dan in plaats daarvan [het item hierboven](#user-content-BLOCKED_WHAT_TO_DO).*

Kies de situatie die het best bij de uwe past.

__Ik ben geblokkeerd van mijn website, maar ik kan nog wel bij de front-end.__ Het ingangspunt van de front-end is normaal gesproken niet beschermd (zie paragraaf 4.1), dus u kunt meestal nog gewoon inloggen.
- Gebruik de pagina "IP-testen" om uw IP-adres te testen. Het veld "Waarom geblokkeerd" vertelt u waarom het wordt geblokkeerd.
- Als uw IP-adres is verbannen vanwege overtredingen, open dan de pagina "IP-tracking" en verwijder de vermelding ervan (zie ook [Wat zijn "overtredingen"?](#user-content-WHAT_ARE_INFRACTIONS)).
- Maak anders op de pagina "Aanvullende regels" een regel aan met de actie "zet het verzoek op de witte lijst" en een voorwaarde voor uw IP-adres.

__Ik ben geblokkeerd en ik kan niet bij de front-end.__
- Probeer de front-end te bereiken vanaf een ander IP-adres (bijv. via mobiele data of een ander netwerk), en ga daarna verder zoals hierboven. Let op dat ook een VPN geblokkeerd kan zijn.
- U kunt uw IP-adres ook op de witte lijst zetten door bestanden rechtstreeks te bewerken. Maak in de map "signatures" een nieuw aangepast signatuurbestand aan met een regel zoals `203.0.113.45/32 Whitelist` (met uw eigen IP-adres; gebruik voor IPv6 `/128`), en vermeld het in de richtlijn `ipv4` (of `ipv6`) van de categorie `components` in uw configuratiebestand (zie paragraaf 6.3.2).

__Ik ben buitengesloten van de front-end vanwege te veel mislukte inlogpogingen__ ("Maximaal aantal inlogpogingen overschreden"). Na `frontend➡max_login_attempts` mislukte pogingen (standaard = 5) weigert CIDRAM verdere inlogpogingen vanaf dat IP-adres gedurende ten minste één dag (langer als u `max_login_attempts` hoger hebt ingesteld dan de standaardwaarde).
- U kunt wachten, of inloggen vanaf een ander IP-adres.
- U kunt ook de cache wissen. Als u flatfile-caching gebruikt (de standaard wanneer er geen andere cache in gebruik is), verwijder dan het bestand `cache.dat` uit uw vault. Hierdoor worden ook andere gecachete gegevens (bijv. statistieken en IP-tracking) verwijderd, wat de werking niet beïnvloedt. Als u APCu, Memcached, Redis of PDO gebruikt, verwijder dan, afhankelijk van uw opzet, de vermeldingen die beginnen met uw waarde voor `supplementary_cache_options➡prefix` (standaard = `CIDRAM_`) uit de betreffende cache, of leeg die cache.

__Ik ben mijn front-end-wachtwoord vergeten.__ Front-end-accounts worden opgeslagen in uw configuratiebestand, als vermeldingen met de naam `user.` gevolgd door de gebruikersnaam, die elk een wachtwoord-hash en een machtigingswaarde bevatten (`1` betekent volledige toegang). Om een wachtwoord te vervangen, genereert u een nieuwe hash (bijv. met onderstaand commando) en vervangt u de waarde van `password` in de vermelding door het resultaat. Wijzig het zo snel mogelijk opnieuw in iets wat alleen u weet, en laat het standaardwachtwoord niet staan.

```
php -r 'echo password_hash("uw-nieuwe-wachtwoord", PASSWORD_DEFAULT), "\n";'
```

__Mijn configuratiebestand ontbreekt, is beschadigd of is overschreven (bijv. door een update).__
- CIDRAM blijft werken met de standaardwaarden uit `defaults.yml`, maar uw aanpassingen worden niet toegepast, en niemand kan inloggen op de front-end: om veiligheidsredenen is de standaardlogin `admin`/`password` niet opgenomen in `defaults.yml`.
- Als u een back-up hebt (bijv. een die is geëxporteerd via de pagina "Back-up"), zet die dan terug. Maak anders in uw vault een nieuw `config.yml` aan dat alleen een accountvermelding bevat, zoals hieronder (vervang de hash door uw eigen hash), log daarna in en configureer opnieuw naar wens:

```YAML
user.admin:
 password: "$2y$10$..."
 permissions: 1
```

- Als `defaults.yml` zelf ontbreekt of onleesbaar is, stopt CIDRAM volledig met werken en toont het "[CIDRAM] Can't read the defaults file! Can't continue until this is resolved." (alleen in het Engels). Zet `defaults.yml` terug vanuit een verse kopie van dezelfde versie van het pakket.
- Om deze situatie te voorkomen, exporteert u vóór updates of ingrijpende wijzigingen een back-up van uw configuratie.

__Testen vanaf de opdrachtregel.__ Als u de front-end niet kunt gebruiken, kunt u via de CLI-modus nog steeds controleren of een IP-adres wordt geblokkeerd. Maak een script met de volgende inhoud, voer het uit in uw terminal (bijv. `php /path/to/script.php`) en voer `test` in, gevolgd door het IP-adres (de CLI-modus is niet bereikbaar via een webserver).

```PHP
<?php
require_once '/path/to/the/vault/directory/loader.php';
(new \CIDRAM\CIDRAM\FrontEnd())->cli();
```

__Als laatste redmiddel__ kunt u uw beschermende ingangspunt (bijv. de regel `auto_prepend_file`, of de code die de methode "protect" aanroept) tijdelijk verwijderen of uitcommentariëren, zodat CIDRAM niets meer blokkeert terwijl u het probleem oplost. Uw website is onbeschermd totdat u het herstelt.

Als uw situatie hier niet wordt behandeld, of als u meer uitleg nodig hebt, maak dan een nieuw issue aan op de **[issues-pagina](https://github.com/CIDRAM/CIDRAM/issues)**.
#### <a name="MINIMUM_PHP_VERSION_V3"></a>Ik wil CIDRAM v2~v4 gebruiken met een PHP-versie ouder dan 7.2; Kunt u helpen?

Nee. PHP≥7.2 is een minimale vereiste voor CIDRAM v2~v4.

*Zie ook: [Compatibiliteitskaarten](https://maikuolan.github.io/Compatibility-Charts/).*

#### <a name="PROTECT_MULTIPLE_DOMAINS"></a>Kan ik een enkele CIDRAM-installatie gebruiken om meerdere domeinen te beschermen?

Ja. CIDRAM-installaties zijn niet van nature aan specifieke domeinen gebonden, en kunnen daarom worden gebruikt om meerdere domeinen te beschermen. Over het algemeen noemen we CIDRAM-installaties die slechts één domein beschermen "single-domain-installaties", en CIDRAM-installaties die meerdere domeinen en/of subdomeinen beschermen "multi-domain-installaties". Als u een multi-domain-installatie beheert en voor verschillende domeinen verschillende signatuurbestanden moet gebruiken, of CIDRAM voor verschillende domeinen anders moet configureren, is dit mogelijk. Na het laden van het configuratiebestand (`config.yml`) controleert CIDRAM of er een "configuratie-overschrijvingsbestand" bestaat dat specifiek is voor het opgevraagde domein (of subdomein) (`het-domein-dat-wordt-aangevraagd.tld.config.yml`), en als dat wordt gevonden, worden de configuratiewaarden die in het configuratie-overschrijvingsbestand zijn gedefinieerd, gebruikt in plaats van de waarden die in het configuratiebestand zijn gedefinieerd. Configuratie-overschrijvingsbestanden zijn identiek aan het configuratiebestand, en mogen naar eigen goeddunken alle configuratierichtlijnen bevatten die voor CIDRAM beschikbaar zijn, of slechts het kleine onderdeel dat nodig is en afwijkt van de waarden die normaliter door het configuratiebestand worden gedefinieerd. Configuratie-overschrijvingsbestanden worden genoemd naar het domein waarvoor ze bedoeld zijn (als u bijvoorbeeld een configuratie-overschrijvingsbestand nodig hebt voor het domein `https://www.some-domain.tld/`, moet het bestand `some-domain.tld.config.yml` worden genoemd, en moet het naast het configuratiebestand, `config.yml`, in de vault worden geplaatst). De domeinnaam wordt afgeleid van de header `HTTP_HOST` van het verzoek; "www" wordt genegeerd.

#### <a name="PAY_YOU_TO_DO_IT"></a>Ik wil dit niet zelf installeren en configureren; Kan ik u betalen om alles voor mij te doen?

Misschien. Dit wordt per geval beoordeeld. Laat ons weten wat u nodig hebt en wat u aanbiedt, en wij laten u weten of we kunnen helpen.

#### <a name="HIRE_FOR_PRIVATE_WORK"></a>Kan ik u of een van de ontwikkelaars van dit project inhuren voor privéwerk?

*Zie hierboven.*

#### <a name="SPECIALIST_MODIFICATIONS"></a>Ik heb speciale aanpassingen nodig; Kunt u helpen?

*Zie hierboven.*

#### <a name="ACCEPT_OR_OFFER_WORK"></a>Ik ben een ontwikkelaar, websiteontwerper of programmeur. Kan ik werk met betrekking tot dit project aannemen of aanbieden?

Ja. Onze licentie verbiedt dit niet.

#### <a name="WANT_TO_CONTRIBUTE"></a>Ik wil bijdragen aan het project; Kan ik dit doen?

Ja. Bijdragen aan het project zijn zeer welkom. Zie "CONTRIBUTING.md" voor meer informatie.

#### <a name="CRON_TO_UPDATE_AUTOMATICALLY"></a>Kan ik cron gebruiken om automatisch bij te werken?

Ja. Er is een API in de front-end ingebouwd voor interactie met de updates-pagina via externe scripts. Een apart script, "[Cronable](https://github.com/Maikuolan/Cronable)", is beschikbaar, en kan door uw cronmanager of cronscheduler worden gebruikt om dit en andere ondersteunde pakketten automatisch bij te werken (dit script heeft zijn eigen documentatie).

#### <a name="WHAT_ARE_INFRACTIONS"></a>Wat zijn "overtredingen"?

"Aantal signatures" en "overtredingen" hebben beide betrekking op de ernst en het aantal signatures dat tijdens een bepaald verzoek is getriggerd, ongeacht of dit door signatuurbestanden, modules, aanvullende regels of iets anders komt, maar terwijl het "aantal signatures" alleen voor dat specifieke verzoek blijft bestaan, kunnen "overtredingen" over een willekeurig aantal verzoeken blijven bestaan, zolang als wordt bepaald door `default_tracktime`.

Dit biedt een mechanisme om ervoor te zorgen dat verzoeken van potentieel gevaarlijke bronnen kunnen worden geblokkeerd bij volgende verzoeken van zo'n bron, wanneer die bron al tijdens een eerder verzoek is geblokkeerd met een voldoende aantal overtredingen.

#### <a name="BLOCK_HOSTNAMES"></a>Kan CIDRAM hostnamen blokkeren?

Ja. Dit kan worden bereikt door een aanvullende regel of aangepaste module te maken.

![Een aanvullende regel voor het blokkeren van hostnamen](https://raw.githubusercontent.com/CIDRAM/Docs/master/assets/auxrule_block_hostname.png)

#### <a name="WHAT_CAN_I_USE_FOR_DEFAULT_DNS"></a>Wat kan ik gebruiken voor "default_dns"?

Over het algemeen zou het IP-adres van een betrouwbare DNS-server voldoende moeten zijn. Als u op zoek bent naar suggesties, bieden [public-dns.info](https://public-dns.info/) en [OpenNIC](https://servers.opennic.org/) uitgebreide lijsten met bekende, openbare DNS-servers. Of kijk in de onderstaande tabel:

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

*Notitie: Ik doe geen beweringen en geef geen garanties met betrekking tot de privacypraktijken, beveiliging, werkzaamheid of betrouwbaarheid van enige DNS-service, vermeld of niet. Doe uw eigen onderzoek wanneer u hierover beslissingen neemt.*

#### <a name="PROTECT_OTHER_THINGS"></a>Kan ik CIDRAM gebruiken om andere dingen dan websites te beschermen (bijv. e-mailservers, FTP, SSH, IRC, enz.)?

In juridische zin kan dat, maar om technische en praktische redenen wordt het niet aanbevolen. Onze licentie beperkt niet welke technologieën CIDRAM implementeren, maar CIDRAM is een WAF (Web Application Firewall) en is altijd bedoeld geweest om websites te beschermen. Omdat het niet met andere technologieën in het achterhoofd is ontworpen, is het onwaarschijnlijk dat het effectief is of betrouwbare bescherming biedt voor andere technologieën, zal implementatie waarschijnlijk moeilijk zijn, en is het risico op valse positieven en gemiste detecties zeer hoog.

#### <a name="CDN_CACHING_PROBLEMS"></a>Zullen er problemen optreden als ik CIDRAM tegelijk gebruik met CDN's of cachingservices?

Mogelijk. Dit hangt af van de aard van de service in kwestie en hoe u deze gebruikt. Over het algemeen zouden er geen problemen moeten zijn als u alleen statische bestanden cachet (afbeeldingen, CSS, enz.; alles wat in de loop van de tijd over het algemeen niet verandert). Er kunnen echter problemen zijn als u gegevens cachet die anders gewoonlijk dynamisch zouden worden gegenereerd wanneer erom wordt gevraagd, of als u de resultaten van POST-verzoeken cachet (dit zou uw website en de omgeving ervan in wezen noodgedwongen statisch maken, en het is onwaarschijnlijk dat CIDRAM in een noodgedwongen statische omgeving een zinvol voordeel biedt). Er kunnen ook specifieke configuratievereisten voor CIDRAM zijn, afhankelijk van welke CDN of cachingservice u gebruikt (u moet ervoor zorgen dat CIDRAM correct is geconfigureerd voor de specifieke CDN of cachingservice die u gebruikt). Als CIDRAM niet correct wordt geconfigureerd, kan dit leiden tot aanzienlijk problematische valse positieven en gemiste detecties.

#### <a name="DDOS_ATTACKS"></a>Zal CIDRAM mijn website beschermen tegen DDoS-aanvallen?

Kort antwoord: Nee.

Iets langer antwoord: CIDRAM helpt de impact van ongewenst verkeer op uw website te verminderen (waardoor de bandbreedtekosten van uw website dalen), helpt de impact van ongewenst verkeer op uw hardware te verminderen (bijv. het vermogen van uw server om verzoeken te verwerken en te bedienen), en kan helpen om verschillende andere mogelijke negatieve effecten van ongewenst verkeer te verminderen. Er zijn echter twee belangrijke dingen die u moet onthouden om deze vraag te begrijpen.

Ten eerste is CIDRAM een PHP-pakket, en werkt het daarom op de machine waarop PHP is geïnstalleerd. Dit betekent dat CIDRAM een verzoek pas kan zien en blokkeren *nadat* de server het al heeft ontvangen. Ten tweede moet effectieve DDoS-mitigatie verzoeken filteren *voordat* ze de server bereiken waarop de DDoS-aanval is gericht. Idealiter worden DDoS-aanvallen gedetecteerd en beperkt door oplossingen die verkeer dat met aanvallen is verbonden, kunnen weggooien of omleiden, nog voordat het de aangevallen server bereikt.

Dit kan worden gerealiseerd met speciale hardwareoplossingen op locatie, en/of cloudgebaseerde oplossingen zoals speciale diensten voor DDoS-mitigatie, het routeren van de DNS van een domein via DDoS-bestendige netwerken, cloudgebaseerde filtering, of een combinatie daarvan. Dit onderwerp is in elk geval een beetje te ingewikkeld om in slechts een paar alinea's grondig uit te leggen, dus ik raad u aan verder onderzoek te doen als dit een onderwerp is waarin u zich wilt verdiepen. Wanneer de ware aard van DDoS-aanvallen goed wordt begrepen, zal dit antwoord logischer zijn.

#### <a name="CHANGE_COMPONENT_SORT_ORDER"></a>Wanneer ik modules of signatuurbestanden activeer of deactiveer via de updates-pagina, sorteert deze ze alfanumeriek in de configuratie. Kan ik de manier wijzigen waarop ze worden gesorteerd?

Ja. Als u bepaalde bestanden in een specifieke volgorde wilt laten uitvoeren, kunt u vóór hun namen willekeurige gegevens toevoegen in de configuratierichtlijn waarin ze worden vermeld, gescheiden door een dubbele punt. Wanneer de updates-pagina de bestanden vervolgens opnieuw sorteert, beïnvloeden deze toegevoegde gegevens de sorteervolgorde, waardoor de bestanden in de gewenste volgorde worden uitgevoerd, zonder dat u ze hoeft te hernoemen.

Stel bijvoorbeeld dat in een configuratierichtlijn de volgende bestanden zijn vermeld:

```YAML
modules: |
 file1.php
 file2.php
 file3.php
 file4.php
 file5.php
```

Als u wilt dat `file3.php` als eerste wordt uitgevoerd, kunt u iets als `aaa:` vóór de naam van het bestand toevoegen:

```YAML
modules: |
 file1.php
 file2.php
 aaa:file3.php
 file4.php
 file5.php
```

Als er daarna een nieuw bestand, `file6.php`, wordt geactiveerd en de updates-pagina alles opnieuw sorteert, zou het er zo uit moeten zien:

```YAML
modules: |
 aaa:file3.php
 file1.php
 file2.php
 file4.php
 file5.php
 file6.php
```

Hetzelfde geldt wanneer een bestand wordt gedeactiveerd. Omgekeerd, als u wilt dat het bestand als laatste wordt uitgevoerd, kunt u iets als `zzz:` vóór de naam van het bestand toevoegen. In geen geval hoeft u het betreffende bestand te hernoemen.

#### <a name="HOW_TO_USE_PDO"></a>Wat is een "PDO DSN"? Hoe kan ik PDO gebruiken met CIDRAM?

"PDO" is een acroniem voor "[PHP Data Objects](https://www.php.net/manual/en/intro.pdo.php)". Het biedt PHP een interface om verbinding te maken met enkele databasesystemen die vaak door verschillende PHP-applicaties worden gebruikt.

"DSN" is een acroniem voor "[data source name](https://en.wikipedia.org/wiki/Data_source_name)". De "PDO DSN" beschrijft aan PDO hoe verbinding met een database moet worden gemaakt.

CIDRAM biedt de optie om PDO te gebruiken voor cachingdoeleinden. Om dit correct te laten werken, moet u CIDRAM dienovereenkomstig configureren (PDO inschakelen), een nieuwe database voor CIDRAM maken (als u nog geen database voor CIDRAM in gedachten hebt), en een nieuwe tabel in uw database maken volgens de hieronder beschreven structuur.

Als de databaseverbinding lukt, maar de benodigde tabel niet bestaat, zal CIDRAM proberen de tabel automatisch aan te maken. Dit gedrag is echter niet uitgebreid getest, en succes kan niet worden gegarandeerd.

Dit geldt natuurlijk alleen als u daadwerkelijk wilt dat CIDRAM PDO gebruikt. Als u tevreden bent dat CIDRAM flatfile-caching gebruikt (volgens de standaardconfiguratie), of een van de andere aangeboden cachingopties, hoeft u geen databases of tabellen op te zetten.

De hieronder beschreven structuur gebruikt "cidram" als databasenaam, maar u kunt elke gewenste naam voor uw database gebruiken, zolang dezelfde naam in uw DSN-configuratie wordt gebruikt.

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

CIDRAM's configuratierichtlijn `pdo_dsn` moet worden geconfigureerd zoals hieronder beschreven.

```
Afhankelijk van welk databasestuurprogramma wordt gebruikt...
├─4d (Waarschuwing: Experimenteel, niet getest, niet aanbevolen!)
│ │
│ │         ╔═══════╗
│ └─4D:host=localhost;charset=UTF-8
│           ╚╤══════╝
│            └De host waarmee verbinding wordt gemaakt om de database te
│             vinden.
├─cubrid
│ │
│ │             ╔═══════╗      ╔═══╗        ╔═════╗
│ └─cubrid:host=localhost;port=33000;dbname=example
│               ╚╤══════╝      ╚╤══╝        ╚╤════╝
│                │              │            └De naam van de te gebruiken
│                │              │             database.
│                │              │
│                │              └Het poortnummer waarmee verbinding moet worden
│                │               gemaakt met de host.
│                │
│                └De host waarmee verbinding wordt gemaakt om de database te
│                 vinden.
├─dblib
│ │
│ │ ╔═══╗      ╔═══════╗        ╔═════╗
│ └─dblib:host=localhost;dbname=example
│   ╚╤══╝      ╚╤══════╝        ╚╤════╝
│    │          │                └De naam van de te gebruiken database.
│    │          │
│    │          └De host waarmee verbinding wordt gemaakt om de database te
│    │           vinden.
│    │
│    └Mogelijke waarden: "mssql", "sybase", "dblib".
├─firebird
│ │
│ │                 ╔═══════════════════╗
│ └─firebird:dbname=/path/to/database.fdb
│                   ╚╤══════════════════╝
│                    ├Kan een pad zijn naar een lokaal databasebestand.
│                    │
│                    ├Kan verbinding maken met een host en poortnummer.
│                    │
│                    └Raadpleeg de Firebird-documentatie als u hiervan gebruik
│                     wilt maken.
├─ibm
│ │
│ │         ╔═════╗
│ └─ibm:DSN=example
│           ╚╤════╝
│            └De gecatalogiseerde database waarmee verbinding wordt gemaakt.
├─informix
│ │
│ │              ╔═════╗
│ └─informix:DSN=example
│                ╚╤════╝
│                 └De gecatalogiseerde database waarmee verbinding wordt
│                  gemaakt.
├─mysql (Meest aanbevolen!)
│ │
│ │              ╔═════╗      ╔═══════╗      ╔══╗
│ └─mysql:dbname=example;host=localhost;port=3306
│                ╚╤════╝      ╚╤══════╝      ╚╤═╝
│                 │            │              └Het poortnummer waarmee
│                 │            │               verbinding moet worden gemaakt
│                 │            │               met de host.
│                 │            │
│                 │            └De host waarmee verbinding wordt gemaakt om de
│                 │             database te vinden.
│                 │
│                 └De naam van de te gebruiken database.
├─oci
│ │
│ │            ╔═════╗
│ └─oci:dbname=example
│              ╚╤════╝
│               ├Kan verwijzen naar de specifieke gecatalogiseerde database.
│               │
│               ├Kan verbinding maken met een host en poortnummer.
│               │
│               └Raadpleeg de Oracle-documentatie als u hiervan gebruik wilt
│                maken.
├─odbc
│ │
│ │      ╔═════╗
│ └─odbc:example
│        ╚╤════╝
│         ├Kan verwijzen naar de specifieke gecatalogiseerde database.
│         │
│         ├Kan verbinding maken met een host en poortnummer.
│         │
│         └Raadpleeg de ODBC/DB2-documentatie als u hiervan gebruik wilt maken.
├─pgsql
│ │
│ │            ╔═══════╗      ╔══╗        ╔═════╗
│ └─pgsql:host=localhost;port=5432;dbname=example
│              ╚╤══════╝      ╚╤═╝        ╚╤════╝
│               │              │           └De naam van de te gebruiken
│               │              │            database.
│               │              │
│               │              └Het poortnummer waarmee verbinding moet worden
│               │               gemaakt met de host.
│               │
│               └De host waarmee verbinding wordt gemaakt om de database te
│                vinden.
├─sqlite
│ │
│ │        ╔════════╗
│ └─sqlite:example.db
│          ╚╤═══════╝
│           └Het pad naar het te gebruiken lokale databasebestand.
└─sqlsrv
  │
  │               ╔═══════╗ ╔══╗          ╔═════╗
  └─sqlsrv:Server=localhost,1521;Database=example
                  ╚╤══════╝ ╚╤═╝          ╚╤════╝
                   │         │             └De naam van de te gebruiken database.
                   │         │
                   │         └Het poortnummer waarmee verbinding moet worden
                   │          gemaakt met de host.
                   │
                   └De host waarmee verbinding wordt gemaakt om de database te
                    vinden.
```

Als u niet zeker weet wat u voor een bepaald deel van uw DSN moet gebruiken, controleer dan eerst of het werkt zoals het is, zonder iets te veranderen.

Merk op dat `pdo_username` en `pdo_password` hetzelfde moeten zijn als de gebruikersnaam en het wachtwoord die u voor uw database hebt gekozen.

#### <a name="BLOCK_CRON"></a>CIDRAM blokkeert cronjobs; Hoe is dit op te lossen?

Als u een speciaal bestand gebruikt voor cronjobs, en als dat bestand niet tijdens normale gebruikersverzoeken hoeft te worden aangeroepen (d.w.z. buiten de context van cronjobs), is de eenvoudigste oplossing ervoor te zorgen dat CIDRAM helemaal niet wordt uitgevoerd tijdens uw cronjobs (d.w.z. koppel CIDRAM niet aan het bestand dat uw cronjobs afhandelt).

Als dat niet mogelijk is, maar het IP-adres van uw cronserver relatief consistent en voorspelbaar is, kunt u ook proberen het IP-adres van uw cronserver op de witte lijst te zetten, door er in een aangepast signatuurbestand een whitelist-signature voor te maken, of door een aanvullende regel te maken die het op de witte lijst zet. Als het IP-adres van uw cronserver regelmatig wisselt en niet bijzonder voorspelbaar is, maar wel binnen hetzelfde netwerk blijft, kunt u proberen in uw bestand `ignore.dat` de naam te vermelden van de signatuursectie die verantwoordelijk is voor de blokkering.

Als u al deze ideeën hebt geprobeerd en geen ervan voor u werkte, of als u hulp nodig hebt om uit te zoeken hoe u dit moet doen, kunt u op de issues-pagina van CIDRAM een nieuw issue aanmaken om hulp te vragen.

#### <a name="SIGNATURE_LIMIT_AND_MARKED"></a>Wat betekenen "binnen de signaturelimiet" en "gemarkeerd voor gebruik" bij CAPTCHA's?

Deze termen komen voor in de beschrijvingen van de opties van `captcha➡usemode`.

Telkens wanneer een signature wordt getriggerd, neemt het "aantal signatures" van het verzoek met één toe (bypasses verlagen het). Een verzoek valt __binnen de signaturelimiet__ wanneer het aantal signatures niet hoger is dan `captcha➡signature_limit`. Bij een limiet van `1` kan bijvoorbeeld een geblokkeerd verzoek dat één signature heeft getriggerd een CAPTCHA aangeboden krijgen, maar een geblokkeerd verzoek dat er twee heeft getriggerd niet. Zo kunnen CAPTCHA's worden aangeboden aan verzoeken die slechts licht verdacht zijn, maar niet aan verzoeken die om meerdere redenen worden geblokkeerd.

Een verzoek is __gemarkeerd voor gebruik__ met een CAPTCHA wanneer iets het specifiek voor die CAPTCHA heeft geselecteerd, zoals een aanvullende regel waarbij de optie **Markeer voor gebruik met …** voor die CAPTCHA is ingeschakeld. Met `usemode` 2 krijgen geblokkeerde verzoeken de CAPTCHA alleen aangeboden als ze gemarkeerd zijn voor gebruik. Met `usemode` 5 geldt hetzelfde voor geblokkeerde verzoeken, en krijgen niet-geblokkeerde verzoeken de CAPTCHA ook aangeboden.

---


### 9. <a name="SECTION9"></a>JURIDISCHE INFORMATIE

#### 9.0 SECTIE PREAMBULE

Deze sectie van de documentatie is bedoeld om mogelijke juridische overwegingen met betrekking tot het gebruik en de implementatie van het pakket te beschrijven, en om wat daarmee verband houdende basisinformatie te verstrekken. Dit kan voor sommige gebruikers belangrijk zijn om te voldoen aan eventuele wettelijke vereisten in de landen waarin zij actief zijn, en sommige gebruikers moeten mogelijk hun websitebeleid aanpassen in overeenstemming met deze informatie.

Houd er rekening mee dat ik (de auteur van het pakket) geen advocaat ben, en geen gekwalificeerde juridische professional van welke aard dan ook. Daarom ben ik niet juridisch bevoegd om juridisch advies te geven. Ook kunnen in sommige gevallen de exacte wettelijke vereisten per land en rechtsgebied verschillen, en deze uiteenlopende vereisten kunnen soms met elkaar in strijd zijn (zoals bijvoorbeeld in het geval van landen die voorrang geven aan [privacyrechten](https://nl.wikipedia.org/wiki/Privacy) en het [recht om te worden vergeten](https://nl.wikipedia.org/wiki/Recht_om_vergeten_te_worden), tegenover landen die voorrang geven aan uitgebreide [dataretentie](https://nl.wikipedia.org/wiki/Dataretentie)). Houd er ook rekening mee dat de toegang tot het pakket niet beperkt is tot specifieke landen of rechtsgebieden, en dat de gebruikers van het pakket daarom waarschijnlijk geografisch verspreid zijn. Gezien deze punten ben ik niet in de positie om te zeggen wat het voor alle gebruikers in alle opzichten betekent om "aan de wet te voldoen". Ik hoop echter dat de informatie hierin u zal helpen om zelf te beslissen wat u moet doen om in de context van het pakket aan de wet te blijven voldoen. Als u twijfels of zorgen hebt over de informatie hierin, of als u aanvullende juridische hulp en advies nodig hebt, raad ik u aan een gekwalificeerde juridische professional te raadplegen.

#### 9.1 AANSPRAKELIJKHEID EN VERANTWOORDELIJKHEID

Zoals al vermeld in de licentie van het pakket, wordt het pakket geleverd zonder enige garantie. Dit omvat (maar is niet beperkt tot) elke vorm van aansprakelijkheid. Het pakket wordt u voor uw gemak aangeboden, in de hoop dat het nuttig zal zijn, en dat het u enig voordeel oplevert. Of u het pakket gebruikt of implementeert, is echter uw eigen keuze. U bent niet verplicht om het pakket te gebruiken of te implementeren, maar als u dat doet, bent u verantwoordelijk voor die beslissing. Noch ik, noch andere bijdragers aan het pakket, zijn juridisch aansprakelijk voor de gevolgen van de beslissingen die u neemt, ongeacht of deze direct, indirect, impliciet of anderszins zijn.

#### 9.2 DERDEN

Afhankelijk van de precieze configuratie en implementatie, kan het pakket in sommige gevallen communiceren en informatie delen met derden. Deze informatie kan in sommige contexten door sommige rechtsgebieden worden gedefinieerd als "[persoonsgegevens](https://nl.wikipedia.org/wiki/Persoonsgegevens)".

Hoe deze informatie door deze derden kan worden gebruikt, is onderworpen aan de verschillende beleidsregels van deze derden, en valt buiten het bestek van deze documentatie. In al deze gevallen kan het delen van informatie met deze derden echter worden uitgeschakeld. Als u ervoor kiest om het in te schakelen, is het in al deze gevallen uw verantwoordelijkheid om eventuele zorgen die u hebt over de privacy, de veiligheid en het gebruik van persoonsgegevens door deze derden te onderzoeken. Als er twijfels bestaan, of als u niet tevreden bent met de manier waarop deze derden met persoonsgegevens omgaan, is het wellicht het beste om het delen van informatie met deze derden volledig uit te schakelen.

Met het oog op transparantie wordt hieronder beschreven welke soort informatie wordt gedeeld, en met wie.

##### 9.2.0 HOSTNAAMLOOKUPS

Als u functies of modules gebruikt die bedoeld zijn om met hostnamen te werken (zoals bijvoorbeeld de "slechte hosts blokkermodule", "tor project exit nodes block module", of "zoekmachineverificatie"), moet CIDRAM op de een of andere manier de hostnaam van inkomende verzoeken kunnen verkrijgen. Meestal doet het dit door de hostnaam van het IP-adres van inkomende verzoeken bij een DNS-server op te vragen, of door de informatie op te vragen via functionaliteit van het systeem waarop CIDRAM is geïnstalleerd (dit wordt meestal een "hostnaamlookup" genoemd). De DNS-servers die standaard zijn gedefinieerd, behoren tot de [Google DNS](https://dns.google.com/)-service (maar dit kan eenvoudig via de configuratie worden gewijzigd). Met welke services precies wordt gecommuniceerd, is configureerbaar en hangt af van hoe u het pakket configureert. Als u functionaliteit gebruikt van het systeem waarop CIDRAM is geïnstalleerd, moet u contact opnemen met uw systeembeheerder om te bepalen welke routes hostnaamlookups gebruiken. Hostnaamlookups kunnen in CIDRAM worden voorkomen door de betreffende modules te vermijden, of door de pakketconfiguratie aan uw behoeften aan te passen.

*Relevante configuratierichtlijnen:*
- `general` -> `allow_gethostbyaddr_lookup`
- `general` -> `default_dns`
- `general` -> `force_hostname_lookup`
- `verification` -> `other`
- `verification` -> `search_engines`
- `verification` -> `social_media`

##### 9.2.1 VERIFICATIE VAN ZOEKMACHINES EN SOCIALE MEDIA

Wanneer verificatie van zoekmachines is ingeschakeld, probeert CIDRAM "forward DNS-lookups" uit te voeren om te controleren of verzoeken die beweren van zoekmachines afkomstig te zijn, authentiek zijn. Wanneer verificatie van sociale media is ingeschakeld, doet CIDRAM hetzelfde voor ogenschijnlijke verzoeken van sociale media. Hiervoor gebruikt het de [Google DNS](https://dns.google.com/)-service om te proberen IP-adressen op te zoeken op basis van de hostnamen van deze inkomende verzoeken (in dit proces worden de hostnamen van deze inkomende verzoeken met de service gedeeld).

*Relevante configuratierichtlijnen:*
- `verification` -> `other`
- `verification` -> `search_engines`
- `verification` -> `social_media`

##### 9.2.2 CAPTCHA's

CIDRAM ondersteunt CAPTCHA's. Deze hebben API-sleutels nodig om correct te werken. Ze zijn standaard uitgeschakeld, maar kunnen worden ingeschakeld door de vereiste API-sleutels te configureren. Wanneer ze zijn ingeschakeld, kan er communicatie plaatsvinden tussen de service en CIDRAM of de browser. Hierbij kan mogelijk informatie worden overgedragen zoals het IP-adres van de browser, de user-agent, het besturingssysteem, en andere gegevens die bij het verzoek beschikbaar zijn.

##### 9.2.3 STOP FORUM SPAM

[Stop Forum Spam](https://www.stopforumspam.com/) is een fantastische, vrij beschikbare service die kan helpen om forums, blogs en websites tegen spammers te beschermen. Dit doet het door een database met bekende spammers aan te bieden, en een API die kan worden gebruikt om te controleren of een IP-adres, gebruikersnaam of e-mailadres in de database voorkomt.

CIDRAM biedt een optionele module die deze API gebruikt om te controleren of het IP-adres van inkomende verzoeken van een vermoedelijke spammer is. Wanneer de module is geïnstalleerd en geactiveerd, kunnen IP-adressen van inkomende verzoeken met de service worden gedeeld, in overeenstemming met de configuratie en het beoogde doel van de module.

##### 9.2.4 ABUSEIPDB

CIDRAM biedt een optionele module om misbruikende IP-adressen te blokkeren met behulp van de [AbuseIPDB](https://www.abuseipdb.com/) API. Wanneer de module is geïnstalleerd en geactiveerd, kunnen IP-adressen van inkomende verzoeken met de service worden gedeeld, in overeenstemming met de configuratie en het beoogde doel van de module.

##### 9.2.5 BGPVIEW, IP2LOCATION.IO, IP-API, VPNDETECTION

CIDRAM biedt optionele modules om ASN- en landcode-lookups uit te voeren met behulp van de [BGPView](https://bgpview.io/) API, de [IP2Location.io](https://www.ip2location.io/) API, de [IP-API](https://ip-api.com/) API en de [VPNDetection](https://app.vpndetection.io/) API. Deze lookups maken het mogelijk om verzoeken te blokkeren of op de witte lijst te zetten op basis van hun ASN of land van herkomst. Wanneer een van deze modules is geïnstalleerd en geactiveerd, kunnen IP-adressen van inkomende verzoeken met de service worden gedeeld, in overeenstemming met de configuratie en het beoogde doel van de module.

##### 9.2.6 PROJECT HONEYPOT

CIDRAM biedt een optionele module om misbruikende IP-adressen te blokkeren met behulp van de [Project Honeypot](https://www.projecthoneypot.org/) API. Wanneer de module is geïnstalleerd en geactiveerd, kunnen IP-adressen van inkomende verzoeken met de service worden gedeeld, in overeenstemming met de configuratie en het beoogde doel van de module.

#### 9.3 LOGGING

Logging is om een aantal redenen een belangrijk onderdeel van CIDRAM. Het kan moeilijk zijn om valse positieven te diagnosticeren en op te lossen wanneer de blokgebeurtenissen die ze veroorzaken niet worden gelogd. Zonder blokgebeurtenissen te loggen, kan het moeilijk zijn om precies vast te stellen hoe goed CIDRAM in een bepaalde context presteert, en om te bepalen waar de tekortkomingen kunnen liggen, en welke wijzigingen in de configuratie of signatures nodig kunnen zijn, zodat het blijft functioneren zoals bedoeld. Desondanks is logging misschien niet voor alle gebruikers wenselijk, en blijft het volledig optioneel. In CIDRAM is logging standaard uitgeschakeld. Om dit in te schakelen, moet CIDRAM dienovereenkomstig worden geconfigureerd.

Daarnaast kan het, afhankelijk van het rechtsgebied en de context waarin CIDRAM wordt geïmplementeerd (bijvoorbeeld of u als individu of als rechtspersoon opereert, en al dan niet op commerciële basis), verschillen of logging wettelijk is toegestaan, en in welke mate (bijv. welke soorten informatie mogen worden gelogd, hoe lang, en onder welke omstandigheden). Het kan daarom nuttig zijn om dit gedeelte zorgvuldig door te lezen.

CIDRAM kan op meerdere manieren loggen. Verschillende soorten logging betreffen verschillende soorten informatie, om verschillende redenen.

##### 9.3.0 BLOKGEBEURTENISSEN

Het belangrijkste type logging dat CIDRAM kan uitvoeren, heeft betrekking op "blokgebeurtenissen". Dit type logging vindt plaats wanneer CIDRAM een verzoek blokkeert, en kan in drie verschillende indelingen worden aangeboden:
- Door mensen leesbare logbestanden.
- Logbestanden in Apache-stijl.
- Geserialiseerde logbestanden.

Een blokgebeurtenis die in een voor mensen leesbaar logbestand is vastgelegd, ziet er bijvoorbeeld meestal zo uit:

```
ID: 1234
Scriptversie: CIDRAM v1.6.0
Datum/Tijd: Day, dd Mon 20xx hh:ii:ss +0000
IP-adres: x.x.x.x
Hostname: dns.hostname.tld
Aantal signatures: 1
Verwijzing naar signatures: x.x.x.x/xx
Waarom geblokkeerd: Cloud Service ("Netwerknaam", Lxx:Fx, [XX])!
Gebruikersagent: Mozilla/5.0 (Windows NT 6.1; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/66.0.3359.181 Safari/537.36
Gereconstrueerde URI: https://your-site.tld/index.php
CAPTCHA-status: Geactiveerd.
```

Dezelfde blokgebeurtenis, vastgelegd in een logbestand in Apache-stijl, zou er ongeveer zo uitzien:

```
x.x.x.x - - [Day, dd Mon 20xx hh:ii:ss +0000] "GET /index.php HTTP/1.1" 200 xxxx "-" "Mozilla/5.0 (Windows NT 6.1; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/66.0.3359.181 Safari/537.36"
```

Een gelogde blokgebeurtenis bevat meestal de volgende informatie:
- Een ID-nummer dat verwijst naar de blokgebeurtenis.
- De versie van CIDRAM die momenteel wordt gebruikt.
- De datum en tijd waarop de blokgebeurtenis plaatsvond.
- Het IP-adres van het geblokkeerde verzoek.
- De hostnaam van het IP-adres van het geblokkeerde verzoek (indien beschikbaar).
- Het aantal signatures dat door het verzoek is geactiveerd.
- Verwijzingen naar de getriggerde signatures.
- Verwijzingen naar de redenen voor de blokgebeurtenis, en enige bijbehorende basisinformatie voor foutopsporing.
- De user-agent van het geblokkeerde verzoek (d.w.z. hoe de verzoekende entiteit zichzelf in het verzoek identificeerde).
- Een reconstructie van de identifier van de oorspronkelijk aangevraagde bron.
- De CAPTCHA-status van het huidige verzoek (indien relevant).

*De configuratierichtlijnen die verantwoordelijk zijn voor dit type logging, en voor elk van de drie beschikbare indelingen, zijn:*
- `logging` -> `apache_style_log`
- `logging` -> `serialised_log`
- `logging` -> `standard_log`

Wanneer deze richtlijnen leeg worden gelaten, blijft dit type logging uitgeschakeld.

##### 9.3.1 CAPTCHA-LOGGING

Dit type logging heeft specifiek betrekking op CAPTCHA-instanties, en vindt alleen plaats wanneer een gebruiker een CAPTCHA-instantie probeert te voltooien.

Een CAPTCHA-logvermelding bevat het IP-adres van de gebruiker die een CAPTCHA-instantie probeert te voltooien, de datum en tijd van de poging, en de CAPTCHA-status. Een CAPTCHA-logvermelding ziet er bijvoorbeeld meestal zo uit:

```
IP-adres: x.x.x.x - Datum/Tijd: Day, dd Mon 20xx hh:ii:ss +0000 - CAPTCHA-status: Succes!
```

*De configuratierichtlijn die verantwoordelijk is voor CAPTCHA-logging is:*
- `captcha` -> `log`

##### 9.3.2 FRONT-END-LOGGING

Dit type logging heeft betrekking op inlogpogingen bij de front-end, en vindt alleen plaats wanneer een gebruiker probeert in te loggen bij de front-end (ervan uitgaande dat de toegang tot de front-end is ingeschakeld).

Een front-end-logvermelding bevat het IP-adres van de gebruiker die probeert in te loggen, de datum en tijd van de poging, en het resultaat van de poging (met succes ingelogd, of inloggen mislukt). Een front-end-logvermelding ziet er bijvoorbeeld meestal zo uit:

```
x.x.x.x - Day, dd Mon 20xx hh:ii:ss +0000 - "admin" - Ingelogd.
```

*De configuratierichtlijn die verantwoordelijk is voor front-end-logging is:*
- `frontend` -> `frontend_log`

##### 9.3.3 LOGROTATIE

Mogelijk wilt u logbestanden na een bepaalde periode opschonen, of bent u daartoe wettelijk verplicht (d.w.z. de tijd dat u logbestanden wettelijk mag bewaren, kan bij wet beperkt zijn). U kunt dit bereiken door datum/tijd-markeringen op te nemen in de namen van uw logbestanden, zoals gespecificeerd in uw pakketconfiguratie (bijv. `{yyyy}-{mm}-{dd}.log`), en vervolgens logrotatie in te schakelen (met logrotatie kunt u een actie op logbestanden uitvoeren wanneer opgegeven limieten worden overschreden).

Bijvoorbeeld: Als ik wettelijk verplicht was om logbestanden na 30 dagen te verwijderen, zou ik `{dd}.log` in de namen van mijn logbestanden kunnen opgeven (`{dd}` staat voor dagen), de waarde van `log_rotation_limit` op 30 kunnen zetten, en de waarde van `log_rotation_action` op `Delete` kunnen zetten.

Omgekeerd, als u verplicht bent om logbestanden gedurende lange tijd te bewaren, kunt u ofwel helemaal geen logrotatie gebruiken, ofwel de waarde van `log_rotation_action` op `Archive` zetten om logbestanden te comprimeren, waardoor ze in totaal minder schijfruimte innemen.

*Relevante configuratierichtlijnen:*
- `logging` -> `log_rotation_action`
- `logging` -> `log_rotation_limit`

##### 9.3.4 LOGTRUNCATIE

Het is ook mogelijk om afzonderlijke logbestanden af te kappen wanneer ze een bepaalde grootte overschrijden, als dit iets is dat u misschien nodig hebt of zou willen doen.

*Relevante configuratierichtlijnen:*
- `logging` -> `truncate`

##### 9.3.5 PSEUDONIMISERING VAN IP-ADRESSEN

Ten eerste, als u niet bekend bent met de term: "pseudonimisering" verwijst naar het zodanig verwerken van persoonsgegevens dat ze zonder aanvullende informatie niet meer aan een specifieke betrokkene kunnen worden gekoppeld, op voorwaarde dat die aanvullende informatie afzonderlijk wordt bewaard en onderworpen is aan technische en organisatorische maatregelen om ervoor te zorgen dat persoonsgegevens niet aan een natuurlijke persoon kunnen worden gekoppeld.

De volgende bronnen kunnen helpen om dit in meer detail uit te leggen:
- [[privacycompany.eu] Wat is het verschil tussen pseudonimiseren en anonimiseren van persoonsgegevens en wat zijn de gevolgen?](https://www.privacycompany.eu/blog-wat-is-het-verschil-tussen-pseudonimiseren-en-anonimiseren-van-persoonsgegevens-en-wat-zijn-de-gevolgen/)
- [[nen.nl] Pseudonimisatie](https://www.nen.nl/Normontwikkeling/Pseudonimisatie.htm)
- [[considerati.com] Anonimiseren en pseudonimiseren: wat is het verschil en wat is het belang ervan?](https://www.considerati.com/nl/publicaties/blog/anonimiseren-en-pseudonimiseren-wat-is-het-verschil-en-wat-is-het-belang-ervan/)
- [[Wikipedia] Pseudonimiseren](https://nl.wikipedia.org/wiki/Pseudonimiseren)

In sommige omstandigheden kunt u wettelijk verplicht zijn om PII die is verzameld, verwerkt of opgeslagen, te anonimiseren of te pseudonimiseren. Hoewel dit concept al geruime tijd bestaat, wordt "pseudonimisering" met name in de GDPR/DSGVO/AVG genoemd en specifiek aangemoedigd.

CIDRAM kan IP-adressen pseudonimiseren wanneer ze worden gelogd, als dit iets is dat u misschien nodig hebt of zou willen doen. Wanneer CIDRAM IP-adressen bij het loggen pseudonimiseert, worden het laatste octet van IPv4-adressen, en alles na het tweede deel van IPv6-adressen, weergegeven als een "x" (waarmee IPv4-adressen in feite worden afgerond naar het beginadres van het 24e subnet waarvan ze deel uitmaken, en IPv6-adressen naar het beginadres van het 32e subnet waarvan ze deel uitmaken).

*Notitie: De pseudonimisering van IP-adressen door CIDRAM heeft geen invloed op de IP-trackingfunctie van CIDRAM. Als dit een probleem voor u is, is het misschien het beste om IP-tracking volledig uit te schakelen.*

*Relevante configuratierichtlijnen:*
- `legal` -> `pseudonymise_ip_addresses`

##### 9.3.6 LOGINFORMATIE WEGLATEN

Als u nog een stap verder wilt gaan door te voorkomen dat bepaalde soorten informatie überhaupt worden gelogd, is dit ook mogelijk. Raadpleeg op de configuratiepagina de configuratierichtlijn `fields` om te bepalen welke velden in logboekvermeldingen en op de pagina "Toegang Geweigerd" verschijnen.

![fields](https://raw.githubusercontent.com/CIDRAM/Docs/master/assets/fields.png)

*Notitie: Er is geen reden om IP-adressen te pseudonimiseren wanneer ze helemaal niet in logbestanden worden opgenomen.*

*Relevante configuratierichtlijnen:*
- `general` -> `fields`

##### 9.3.7 STATISTIEKEN

CIDRAM kan optioneel statistieken bijhouden, zoals het totale aantal blokgebeurtenissen of CAPTCHA-instanties die sinds een bepaald tijdstip hebben plaatsgevonden. Deze functie is standaard uitgeschakeld, maar kan via de pakketconfiguratie worden ingeschakeld. Deze functie houdt alleen het totale aantal gebeurtenissen bij, en bevat geen informatie over specifieke gebeurtenissen (en moet daarom niet als PII worden beschouwd).

*Relevante configuratierichtlijnen:*
- `general` -> `statistics`

##### 9.3.8 ENCRYPTIE

CIDRAM versleutelt de cache of logboekinformatie niet. [Encryptie](https://nl.wikipedia.org/wiki/Encryptie) van de cache en logbestanden wordt mogelijk in de toekomst ingevoerd, maar er zijn momenteel geen specifieke plannen voor. Als u zich zorgen maakt over onbevoegde derden die toegang krijgen tot delen van CIDRAM die PII of gevoelige informatie kunnen bevatten, zoals de cache of logbestanden, raad ik u aan CIDRAM niet op een openbaar toegankelijke locatie te installeren (installeer CIDRAM bijv. buiten de standaard map `public_html`, of het equivalent daarvan bij de meeste standaard webservers), en op de map waarin het zich bevindt (in het bijzonder de vault-map) passende, beperkende machtigingen af te dwingen. Als dat niet voldoende is om uw zorgen weg te nemen, configureer CIDRAM dan zo dat de soorten informatie die uw zorgen veroorzaken, überhaupt niet worden verzameld of gelogd (zoals door logging uit te schakelen).

#### 9.4 COOKIES

CIDRAM plaatst op twee punten in zijn codebase [cookies](https://nl.wikipedia.org/wiki/Cookie_(internet)). Ten eerste kan CIDRAM, afhankelijk van hoe `lockto` is geconfigureerd, een cookie plaatsen om te onthouden wanneer een gebruiker een CAPTCHA heeft voltooid. Ten tweede plaatst CIDRAM, wanneer een gebruiker met succes inlogt bij de front-end, een cookie om de gebruiker bij volgende verzoeken te kunnen onthouden (d.w.z. cookies worden gebruikt om de gebruiker voor een inlogsessie te authenticeren).

In beide gevallen worden cookiewaarschuwingen duidelijk weergegeven (indien van toepassing), die de gebruiker waarschuwen dat er cookies worden geplaatst als deze de betreffende handelingen verricht. Op andere punten in de codebase worden geen cookies geplaatst.

*Notitie: De "onzichtbare" CAPTCHA-API's zijn in sommige rechtsgebieden mogelijk niet verenigbaar met de cookiewetgeving, en moeten worden vermeden door websites die onder dergelijke wetgeving vallen. Het kan de voorkeur hebben om in plaats daarvan de andere aangeboden API's te gebruiken, of CAPTCHA's gewoon volledig uit te schakelen.*

*Relevante configuratierichtlijnen:*
- `captcha` -> `lockto`
- `captcha` -> `api`

#### 9.5 MARKETING EN ADVERTEREN

CIDRAM verzamelt of verwerkt geen informatie voor marketing- of advertentiedoeleinden, en verkoopt verzamelde of gelogde informatie niet en verdient er niets aan. CIDRAM is geen commerciële onderneming, en houdt geen verband met commerciële belangen, dus het zou geen zin hebben om deze dingen te doen. Dit is al sinds het begin van het project het geval, en is nog steeds het geval. Bovendien zou het doen van deze dingen indruisen tegen de geest en het beoogde doel van het project als geheel, en zolang ik het project blijf onderhouden, zal dit nooit gebeuren.

#### 9.6 PRIVACYBELEID

In sommige omstandigheden kunt u wettelijk verplicht zijn om op alle pagina's en onderdelen van uw website duidelijk een link naar uw privacybeleid weer te geven. Dit kan belangrijk zijn om ervoor te zorgen dat gebruikers goed geïnformeerd zijn over uw exacte privacypraktijken, de soorten PII die u verzamelt, en hoe u van plan bent deze te gebruiken. Om zo'n link op de pagina "Toegang Geweigerd" van CIDRAM te kunnen opnemen, is er een configuratierichtlijn waarmee u de URL van uw privacybeleid kunt opgeven.

*Notitie: Het wordt ten zeerste aanbevolen om uw pagina met het privacybeleid niet achter de bescherming van CIDRAM te plaatsen. Als CIDRAM uw privacybeleidspagina beschermt, en een door CIDRAM geblokkeerde gebruiker op de link naar uw privacybeleid klikt, wordt deze gewoon opnieuw geblokkeerd, en kan uw privacybeleid niet zien. Idealiter linkt u naar een statische kopie van uw privacybeleid, zoals een HTML-pagina of een plattetekstbestand dat niet door CIDRAM wordt beschermd.*

*Relevante configuratierichtlijnen:*
- `legal` -> `privacy_policy`

#### 9.7 GDPR/DSGVO/AVG

De Algemene Verordening Gegevensbescherming (AVG, of GDPR/DSGVO) is een verordening van de Europese Unie, die op 25 mei 2018 van toepassing is geworden. Het primaire doel van de verordening is om burgers en inwoners van de EU controle te geven over hun eigen persoonsgegevens, en om de regelgeving binnen de EU met betrekking tot privacy en persoonsgegevens te harmoniseren.

De verordening bevat specifieke bepalingen over de verwerking van "[persoonsgegevens](https://nl.wikipedia.org/wiki/Persoonsgegevens)" (PII) van "betrokkenen" (elke geïdentificeerde of identificeerbare natuurlijke persoon) vanuit of binnen de EU. Om aan de verordening te voldoen, moeten "ondernemingen" (zoals gedefinieerd door de verordening), en alle relevante systemen en processen, standaard "[privacy by design](https://autoriteitpersoonsgegevens.nl/nl/zelf-doen/privacycheck/privacy-design)" implementeren, de hoogst mogelijke privacy-instellingen gebruiken, de nodige waarborgen implementeren voor alle opgeslagen of verwerkte informatie (inclusief, maar niet beperkt tot, pseudonimisering of volledige anonimisering van gegevens), en duidelijk en ondubbelzinnig verklaren welke soorten gegevens zij verzamelen, hoe zij deze verwerken, om welke redenen, hoe lang zij deze bewaren, en of zij deze gegevens met derden delen, welke soorten gegevens met derden worden gedeeld, hoe, waarom, enzovoort.

Gegevens mogen niet worden verwerkt, tenzij daarvoor een wettelijke grondslag bestaat, zoals gedefinieerd door de verordening. In het algemeen betekent dit dat de gegevens van een betrokkene alleen rechtmatig kunnen worden verwerkt om aan wettelijke verplichtingen te voldoen, of nadat de betrokkene uitdrukkelijke, goed geïnformeerde en ondubbelzinnige toestemming heeft gegeven.

Omdat aspecten van de verordening in de loop van de tijd kunnen veranderen, is het, om de verspreiding van verouderde informatie te voorkomen, wellicht beter om via een gezaghebbende bron kennis te nemen van de verordening, in plaats van de relevante informatie simpelweg hier in de documentatie van het pakket op te nemen (die uiteindelijk verouderd kan raken naarmate de verordening verandert).

[EUR-Lex](https://eur-lex.europa.eu/) (een onderdeel van de officiële website van de Europese Unie dat informatie biedt over EU-wetgeving) biedt uitgebreide informatie over GDPR/DSGVO/AVG, beschikbaar in 24 verschillende talen (op het moment van schrijven), en te downloaden in PDF-formaat. Ik raad zeker aan om de informatie die zij bieden te lezen, om meer te leren over GDPR/DSGVO/AVG:
- [VERORDENING (EU) 2016/679 VAN HET EUROPEES PARLEMENT EN DE RAAD](https://eur-lex.europa.eu/legal-content/NL/TXT/?uri=celex:32016R0679)

[Intersoft Consulting](https://www.intersoft-consulting.de/) biedt ook uitgebreide informatie over GDPR/DSGVO/AVG, beschikbaar in het Duits en Engels, die nuttig kan zijn om meer te leren over GDPR/DSGVO/AVG:
- [General Data Protection Regulation (GDPR) – Final text neatly arranged](https://gdpr-info.eu/)

Als alternatief is er op Wikipedia een kort (niet-gezaghebbend) overzicht van GDPR/DSGVO/AVG beschikbaar:
- [Algemene verordening gegevensbescherming](https://nl.wikipedia.org/wiki/Algemene_verordening_gegevensbescherming)

---


### 10. <a name="SECTION10"></a>UPGRADEN VAN EERDERE HOOFDVERSIES

#### 10.0 Upgraden naar CIDRAM v3

Er zijn aanzienlijke verschillen tussen v3 en eerdere hoofdversies. Belangrijk is dat de manier waarop ingangspunten werken, de manier waarop modules zijn gestructureerd, en de manier waarop de updater werkt, in v3 anders zijn dan in eerdere hoofdversies. Vanwege deze verschillen is een nieuwe installatie de beste manier om van eerdere hoofdversies naar v3 te upgraden.

Als u uw configuratie en uw aanvullende regels wilt behouden, gaat u, voordat u met het upgraden begint, naar de back-up-pagina van de front-end. Van daaruit kunnen de configuratie en aanvullende regels worden geëxporteerd. Bij het exporteren wordt een bestand gedownload. Na het upgraden naar de nieuwe hoofdversie kan dat bestand worden gebruikt om de eerder geëxporteerde gegevens in de installatie te importeren.

Vanwege wijzigingen in de manier waarop modules zijn gestructureerd, moeten modules die voor eerdere hoofdversies bedoeld waren, worden herschreven om correct te werken in v3. Directe migratie werkt niet. Hetzelfde geldt voor gebeurtenissen.

De manier waarop signatuurbestanden zijn gestructureerd, is niet veranderd, dus signatuurbestanden die voor eerdere hoofdversies bedoeld zijn, kunnen rechtstreeks naar v3 worden gemigreerd, zonder dat er problemen worden verwacht.

Sinds v3 hebben modules, signatuurbestanden en gebeurtenissen elk hun eigen speciale map (in v3 gaan ze dus elk naar hun eigen map, in plaats van naar de root van de vault).

Sommige signatuurbestanden, modules en blokkeerlijsten die openbaar beschikbaar waren voor eerdere hoofdversies, zijn verouderd, dus niet alles zal beschikbaar zijn voor v3. In de meeste gevallen zullen ze toch niet nodig zijn, vanwege de nieuwe functies en kernfunctionaliteit die sinds v3 zijn toegevoegd.

Er zijn enkele subtiele wijzigingen in de manier waarop aanvullende regels zijn gestructureerd, en er zijn wijzigingen in de configuratie, maar als u de import/export-functie op de back-up-pagina van de front-end gebruikt, hoeft u niets handmatig te herschrijven, aan te passen of opnieuw te maken. Bij het importeren weet CIDRAM wat er nodig is, en regelt het dit automatisch voor u.

Raadpleeg de [v3-changelog](https://github.com/CIDRAM/CIDRAM/blob/v3/Changelog.md#v300) voor een lijst met de wijzigingen die door v3 zijn geïntroduceerd (bijv. toegevoegde functies, verwijderde functies, enz.).

#### 10.1 Upgraden naar CIDRAM v4 vanaf een versie ouder dan CIDRAM v3

Zie hierboven: Een nieuwe installatie wordt aanbevolen.

#### 10.2 Upgraden naar CIDRAM v4 vanaf CIDRAM v3

1. Ga eerst naar de updates-pagina van de front-end, en als er updates beschikbaar zijn, installeer deze dan allemaal. Zo is recenter geschreven code die nodig kan zijn om hoofdversies correct te upgraden, beschikbaar voor de updater, en wordt ook de hoeveelheid werk verminderd die de updater later bij het upgraden van hoofdversies moet verrichten.

2. Ga naar de configuratiepagina van de front-end en zoek __`frontend➡remotes`__. Verander in de lijst `/v3/` in `/v4/`. Klik op "Bijwerken" om uw configuratie op te slaan. Deze wijziging vertelt de updater dat hij bij het zoeken naar updates de bedoelde hoofdversie moet gebruiken.

3. Ga naar de back-up-pagina van de front-end. Selecteer "Exporteer", vink de selectievakjes voor configuratie, statistieken en aanvullende regels aan, en druk vervolgens op OK om een back-up te downloaden. Er zijn enkele wijzigingen. B.v., de actie "log niet het verzoek" is uit de aanvullende regels verwijderd (de optie "Onderdrukken logboekregistratie" kan in plaats daarvan worden gebruikt om hetzelfde te bereiken). U moet deze back-up na het upgraden weer in CIDRAM importeren.

4. Ga terug naar de updates-pagina van de front-end. Nu zouden de updates voor de nieuwe hoofdversie moeten verschijnen. Om time-outs te voorkomen, probeert u eerst alleen de CIDRAM Core of de CIDRAM Front-End bij te werken voordat u alles bijwerkt (omdat beide van elkaar afhankelijk zijn, zou het bijwerken van één ervan hoe dan ook automatisch beide moeten bijwerken). Omdat de paginastructuur en CSS-opmaak van de front-end tussen de hoofdversies aanzienlijk zijn veranderd, kan deze na het bijwerken in eerste instantie kapot lijken; dit is te verwachten. Ga naar een andere pagina van de front-end en druk op Ctrl+F5 om te proberen een harde vernieuwing uit te voeren (d.w.z. een vernieuwing waarbij de browser een nieuwe kopie van de CSS-opmaak en andere bestanden ophaalt, in plaats van op de cache te vertrouwen). De paginastructuur en CSS-opmaak zouden dan correct moeten worden weergegeven. Als dat niet het geval is, probeer dan de cache van uw browser te wissen.

5. Nu de core en de front-end zijn bijgewerkt, en de paginastructuur en CSS-opmaak correct worden weergegeven, kunt u al het overige bijwerken. Ga terug naar de updates-pagina van de front-end, en als u de knop bovenaan de pagina ziet, klik dan op "Bijwerken alles".

6. Om er zeker van te zijn dat er geen slechte updates of corrupte bestanden in de installatie zijn achtergebleven, en dat alles in orde is, klikt u op "Repareren alles". Dit is zelden nodig, maar het is een zinvolle voorzorgsmaatregel.

7. Ga terug naar de back-up-pagina van de front-end. Selecteer "Importeer", vink de selectievakjes voor configuratie, statistieken en aanvullende regels aan, klik op de knop om een bestand te selecteren, zoek en selecteer de back-up die u eerder hebt gedownload, en druk op OK om die back-up te importeren. CIDRAM voert automatisch de nodige aanpassingen uit om de wijzigingen te verwerken.

8. Nu u met succes van hoofdversie bent geüpgraded, wilt u wellicht kort de configuratiepagina van de front-end bekijken vanwege de wijzigingen die de nieuwe hoofdversie met zich meebrengt (bijv. voor nieuw geïntroduceerde functies). Dat terzijde, u hebt de upgrade voltooid. De nieuwe hoofdversie brengt geen wijzigingen aan in signatuurbestanden, modules of gebeurtenissen, dus daar hoeft u zich bij het upgraden geen zorgen over te maken.

Raadpleeg de [v4-changelog](https://github.com/CIDRAM/CIDRAM/blob/v4/Changelog.md#v400) voor een lijst met de wijzigingen die door v4 zijn geïntroduceerd (bijv. toegevoegde functies, verwijderde functies, enz.).

---


Laatst Bijgewerkt: 27 December 2026 (2026.12.27).

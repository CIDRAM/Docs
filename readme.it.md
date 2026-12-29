## Documentazione per CIDRAM v4 (Italiano).

### Contenuti
- 1. [PREAMBOLO](#user-content-SECTION1)
- 2. [COME INSTALLARE](#user-content-SECTION2)
- 3. [COME USARE](#user-content-SECTION3)
- 4. [GESTIONE DEL FRONT-END](#user-content-SECTION4)
- 5. [OPZIONI DI CONFIGURAZIONE](#user-content-SECTION5)
- 6. [FORMATO DELLE FIRME](#user-content-SECTION6)
- 7. [PROBLEMI DI COMPATIBILITÀ NOTI](#user-content-SECTION7)
- 8. [DOMANDE FREQUENTI (FAQ)](#user-content-SECTION8)
- 9. [INFORMAZIONI LEGALI](#user-content-SECTION9)
- 10. [AGGIORNAMENTO DALLE VERSIONI PRINCIPALI PRECEDENTI](#user-content-SECTION10)

*Regarding translations: My native language is English. Because this is a free and open-source hobby project which generates zero income, and translatable content is likely to change as the features and functionality supported by the project change, it doesn't make sense for me to spend money on translations. Because I'm the sole author/developer/maintainer for the project and I'm not a polyglot, any translations I produce are very likely to contain errors. Unfortunately, that isn't likely to change. If you find any such errors, your help in correcting them would be very much appreciated. Pull requests are invited and encouraged. Otherwise, if you find these errors too difficult to work with, please refer to the original English source. If a translation is incomprehensible beyond repair, let me know which, and I can delete it. If you're not sure how to create a pull request, please ask; I can help.*

---


### 1. <a name="SECTION1"></a>PREAMBOLO

CIDRAM (Classless Inter-Domain Routing Access Manager) è uno script PHP progettato per proteggere i siti web bloccando le richieste provenienti da indirizzi IP considerati fonti di traffico indesiderato, incluso (ma non solo) il traffico proveniente da punti di accesso non umani, servizi cloud, spambot, scraper, ecc. Ciò avviene calcolando i possibili CIDR degli indirizzi IP delle richieste in entrata e confrontandoli poi con i file di firme (questi file contengono elenchi di CIDR di indirizzi IP considerati fonti di traffico indesiderato); se viene trovata una corrispondenza, le richieste vengono bloccate.

[CIDRAM](https://cidram.github.io/) COPYRIGHT 2016 e oltre GNU/GPLv2 [Caleb M (Maikuolan)](https://github.com/Maikuolan).

Questo script è un software "libero"; è possibile ridistribuirlo e/o modificarlo secondo i termini della GNU General Public License come pubblicata dalla Free Software Foundation, nella versione 2 della licenza o (a propria scelta) in una versione successiva. Questo script è distribuito nella speranza che possa essere utile, ma SENZA ALCUNA GARANZIA; senza nemmeno l'implicita garanzia di COMMERCIABILITÀ o IDONEITÀ PER UN PARTICOLARE SCOPO. Per ulteriori dettagli, vedere la GNU General Public License, contenuta nel file `LICENSE.txt` e disponibile anche presso:
- <https://www.gnu.org/licenses/>.
- <https://opensource.org/licenses/>.

CIDRAM può essere scaricato gratuitamente da qui:
- [GitHub](https://github.com/CIDRAM/CIDRAM).
- [Bitbucket](https://bitbucket.org/Maikuolan/cidram).
- [Codeberg](https://codeberg.org/Maikuolan/CIDRAM).

Questo documento e le sue varie traduzioni possono essere trovati qui:
- [GitHub](https://github.com/CIDRAM/Docs).
- [Bitbucket](https://bitbucket.org/Maikuolan/cidram-docs).
- [Codeberg](https://codeberg.org/Maikuolan/CIDRAM-Docs).

---


### 2. <a name="SECTION2"></a>COME INSTALLARE

#### 2.0 INSTALLAZIONE MANUALE

In primo luogo, avrai bisogno di una nuova copia di CIDRAM. È possibile scaricare un archivio dell'ultima versione di CIDRAM dal repository [CIDRAM/CIDRAM](https://github.com/CIDRAM/CIDRAM). In particolare, avrai bisogno di una nuova copia della directory "vault" (tutto dall'archivio tranne la directory "vault" e il suo contenuto può essere tranquillamente cancellato o ignorato).

Prima della v3, era necessario installare CIDRAM da qualche parte all'interno della radice pubblica per poter accedere al front-end CIDRAM. Tuttavia, dalla v3 in poi, non è necessario, e per massimizzare la sicurezza e prevenire l'accesso non autorizzato a CIDRAM e ai suoi file, si consiglia invece di installare CIDRAM al di *fuori* della tua root pubblica. Puoi installare CIDRAM dove preferisci, purché il luogo sia accessibile da PHP e ragionevolmente sicuro. Inoltre non è più necessario mantenere il nome della directory "vault", quindi puoi rinominare "vault" con il nome che preferisci (ma per comodità, la documentazione continuerà a riferirsi ad essa come alla directory "vault").

Quando sei pronto, carica la directory "vault" nel luogo scelto e assicurati che abbia i permessi necessari affinché PHP possa scriverci (a seconda del sistema, a volte non dovrai fare nulla, altre volte dovrai impostare CHMOD 755 sulla directory; se ci sono problemi con 755, puoi provare 777, ma 777 non è raccomandato perché meno sicuro).

Successivamente, affinché CIDRAM sia in grado di proteggere la tua base di codice o CMS, dovrai creare un "punto di ingresso". Un tale punto di ingresso è costituito da tre cose:

1. Inclusione del file "loader.php" in un punto appropriato nella tua codebase o CMS.
2. Istanziazione del core di CIDRAM.
3. Chiamata del metodo "protect".

Un semplice esempio:

```PHP
<?php
require_once '/path/to/the/vault/directory/loader.php';
(new \CIDRAM\CIDRAM\Core())->protect();
```

Se stai usando un server web Apache e hai accesso a `php.ini`, puoi usare la direttiva `auto_prepend_file` per anteporre CIDRAM ogni volta che viene effettuata una richiesta PHP. In tal caso, il posto più appropriato per creare il tuo punto di ingresso sarebbe un file a sé stante, che indicheresti poi nella direttiva `auto_prepend_file`.

Esempio:

`auto_prepend_file = "/path/to/your/entrypoint.php"`

Oppure questo nel file `.htaccess`:

`php_value auto_prepend_file "/path/to/your/entrypoint.php"`

In altri casi, il posto più appropriato per creare il tuo punto di ingresso sarebbe il più presto possibile all'interno della tua base di codice o CMS per essere sempre caricato ogni volta che qualcuno accede a qualsiasi pagina dell'intero sito web. Se la tua base di codice utilizza un "bootstrap", un buon esempio sarebbe proprio all'inizio del tuo file "bootstrap". Se la tua base di codice ha un file centrale responsabile della connessione al tuo database, un altro buon esempio sarebbe proprio all'inizio di quel file centrale.

#### 2.1 INSTALLARE CON COMPOSER

[CIDRAM è registrato su Packagist](https://packagist.org/packages/cidram/cidram), e così, se si ha familiarità con Composer, è possibile utilizzare Composer per installare CIDRAM.

`composer require cidram/cidram`

#### 2.2 INSTALLARE PER WORDPRESS

[CIDRAM è registrato come plugin nel repository dei plugin di WordPress](https://wordpress.org/plugins/cidram/), ed è possibile installarlo direttamente dalla pagina dei plugin. Puoi installarlo come qualsiasi altro plugin, senza ulteriori interventi.

*Avvertenza: L'aggiornamento di CIDRAM tramite la dashboard dei plugin provoca un'installazione pulita! Se hai personalizzato l'installazione (cambiato la configurazione, installato dei moduli, ecc.), queste personalizzazioni andranno perse quando aggiorni tramite la pagina dei plugin! Anche i file di log andranno persi! Per preservare i file di log e le personalizzazioni, aggiorna tramite la pagina degli aggiornamenti del front-end di CIDRAM.*

#### 2.3 CONFIGURAZIONE E PERSONALIZZAZIONE

Si consiglia vivamente di rivedere la configurazione della nuova installazione e adattarla alle proprie esigenze. Potresti anche voler installare moduli aggiuntivi, file di firme, creare regole ausiliarie, o implementare altre personalizzazioni in modo che la tua installazione soddisfi al meglio le tue esigenze. Consiglio di usare il front-end per questo.

Per precauzione, valuta di inserire il tuo indirizzo IP in lista bianca e di esportare un backup della tua configurazione prima di apportare modifiche importanti. Se dovessi mai bloccarti da solo o rimanere escluso, consulta [Mi sono bloccato da solo, o sono rimasto escluso dalla mia installazione di CIDRAM! Come posso recuperare l'accesso?](#user-content-RECOVERY)

---


### 3. <a name="SECTION3"></a>COME USARE

CIDRAM dovrebbe bloccare automaticamente le richieste indesiderate al tuo sito senza richiedere alcun intervento manuale, a parte l'installazione iniziale.

È possibile personalizzare la configurazione e decidere quali CIDR bloccare modificando il file di configurazione e/o i file di firme.

CIDRAM può essere aggiornato manualmente o tramite il front-end. CIDRAM può anche essere aggiornato tramite Composer o WordPress, se originariamente installato tramite tali mezzi.

---


### 4. <a name="SECTION4"></a>GESTIONE DEL FRONT-END

#### 4.0 COS'È IL FRONT-END.

Il front-end fornisce un modo comodo per mantenere, gestire e aggiornare l'installazione di CIDRAM. È possibile visualizzare, condividere e scaricare file di log attraverso la pagina di log, è possibile modificare la configurazione attraverso la pagina di configurazione, installare e disinstallare componenti attraverso la pagina degli aggiornamenti, e caricare, scaricare e modificare i file nel vault tramite il file manager.

#### 4.1 COME ACCEDERE AL FRONT-END.

Come per la protezione del tuo sito web, dovrai creare un punto di ingresso per accedere al front-end. Un tale punto di ingresso è costituito da tre cose:

1. Inclusione del file "loader.php" in un punto appropriato nella tua codebase o CMS.
2. Istanziazione del front-end di CIDRAM.
3. Chiamata del metodo "view".

Un semplice esempio:

```PHP
<?php
require_once '/path/to/the/vault/directory/loader.php';
(new \CIDRAM\CIDRAM\FrontEnd())->view();
```

La classe "FrontEnd" estende la classe "Core", il che significa che se lo si desidera, è possibile chiamare il metodo "protect" prima di chiamare il metodo "view" per impedire al traffico potenzialmente indesiderato di accedere al front-end. Farlo è del tutto facoltativo.

Un semplice esempio:

```PHP
<?php
require_once '/path/to/the/vault/directory/loader.php';
$CIDRAM = new \CIDRAM\CIDRAM\FrontEnd();
$CIDRAM->protect();
$CIDRAM->view();
```

Il posto più appropriato per creare un punto di ingresso per il front-end è nel proprio file dedicato. A differenza del punto di ingresso creato in precedenza, vorrai che il punto di ingresso del front-end sia accessibile solo richiedendo direttamente il file specifico in cui si trova, quindi in questo caso non vorrai usare `auto_prepend_file` o `.htaccess`.

Dopo aver creato il tuo punto di ingresso del front-end, utilizza il tuo browser per accedervi. Dovrebbe essere presentata una pagina di accesso. Nella pagina di accesso, inserisci il nome utente e la password predefiniti (admin/password) e premi il pulsante di accesso.

Nota: Dopo aver effettuato l'accesso per la prima volta, al fine di impedire l'accesso non autorizzato al front-end, è consigliabile cambiare immediatamente il nome utente e la password! Questo è molto importante, perché attraverso il front-end è possibile caricare codice PHP arbitrario sul tuo sito web.

Inoltre, per una sicurezza ottimale, si consiglia vivamente di abilitare "l'autenticazione a due fattori" per tutti gli account del front-end (istruzioni fornite di seguito).

#### 4.2 COME UTILIZZARE IL FRONT-END.

Le istruzioni sono fornite in ciascuna pagina del front-end, per spiegarne il corretto utilizzo e lo scopo. Se hai bisogno di ulteriori spiegazioni o di assistenza particolare, contatta il supporto. In alternativa, su YouTube sono disponibili alcuni video dimostrativi.

#### 4.3 AUTENTICAZIONE A DUE FATTORI

È possibile rendere il front-end più sicuro attivando l'autenticazione a due fattori ("2FA"). Quando si accede a un account con 2FA attivata, viene inviata un'e-mail all'indirizzo e-mail associato a tale account. Questa e-mail contiene un "codice 2FA", che l'utente deve inserire, oltre al nome utente e alla password, per accedere con tale account. Ciò significa che ottenere la password di un account non sarebbe sufficiente a consentire a un malintenzionato di accedervi, poiché avrebbe bisogno anche di accedere all'indirizzo e-mail associato all'account per ricevere il codice 2FA della sessione, rendendo così il front-end più sicuro.

Innanzitutto, per attivare l'autenticazione a due fattori, installa il componente PHPMailer utilizzando la pagina degli aggiornamenti del front-end. CIDRAM utilizza PHPMailer per l'invio delle e-mail.

Dopo aver installato PHPMailer, dovrai compilare le direttive di configurazione per PHPMailer tramite la pagina di configurazione di CIDRAM o il file di configurazione. Ulteriori informazioni su queste direttive sono incluse nella sezione sulla configurazione di questo documento. Dopo aver compilato le direttive di configurazione di PHPMailer, imposta `enable_two_factor` su `true`. L'autenticazione a due fattori dovrebbe ora essere attiva.

Successivamente, dovrai associare un indirizzo e-mail a un account, in modo che CIDRAM sappia dove inviare i codici 2FA quando si accede con quell'account. Per farlo, usa l'indirizzo e-mail come nome utente dell'account (come `foo@bar.tld`), oppure includi l'indirizzo e-mail come parte del nome utente, come si farebbe normalmente inviando un'e-mail (come `Foo Bar <foo@bar.tld>`).

Nota: Proteggere il vault dall'accesso non autorizzato (ad esempio, rafforzando i permessi di accesso e le impostazioni di sicurezza del server) è particolarmente importante qui, perché l'accesso non autorizzato al file di configurazione (che è memorizzato nel vault) potrebbe esporre le impostazioni SMTP in uscita (compresi il nome utente e la password del tuo SMTP). È meglio assicurarsi che il vault sia adeguatamente protetto prima di attivare l'autenticazione a due fattori. Se non sei in grado di farlo, dovresti almeno creare un nuovo account e-mail dedicato a questo scopo, per ridurre i rischi associati all'esposizione delle impostazioni SMTP.

---


### 5. <a name="SECTION5"></a>OPZIONI DI CONFIGURAZIONE

Di seguito è riportato un elenco delle direttive presenti nel file di configurazione `config.yml` di CIDRAM, insieme a una descrizione del loro scopo e della loro funzione.

```
Configurazione (v4)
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

#### "general" (Categoria)
Configurazione generale (eventuali direttive di configurazione di base non appartenenti ad altre categorie).

##### "stages" `[string]`
- Controlli per le fasi della catena di esecuzione (se abilitato, se gli errori sono registrati, ecc.).

```
stages───[Abilitare questa fase?]─[Gli errori generati durante questa fase devono essere registrati?]─[Le infrazioni generate durante questa fase devono essere conteggiate ai fini del tracciamento IP?]
├─BanCheck ("Controlla se è vietato")
├─Tests ("Esegui test sui file di firme")
├─Modules ("Esegui moduli")
├─SearchEngineVerification ("Esegui la verifica dei motori di ricerca")
├─SocialMediaVerification ("Esegui la verifica dei social media")
├─OtherVerification ("Esegui altre verifiche")
├─Aux ("Esegui regole ausiliarie")
├─Tracking ("Esegui il tracciamento IP")
├─RL ("Esegui la limitazione della velocità")
├─CAPTCHA ("Presenta i CAPTCHA (richieste bloccate)")
├─Reporting ("Esegui rapporti")
├─Statistics ("Aggiorna le statistiche")
├─Webhooks ("Esegui webhook")
├─TriggerNotifications ("Elabora la coda delle notifiche di innesco via e-mail")
├─PrepareFields ("Prepara i campi per l'output e i registri")
├─Output ("Genera output (richieste bloccate)")
├─WriteLogs ("Scrivi nei file di log (richieste bloccate)")
├─Terminate ("Termina la richiesta (richieste bloccate)")
├─AuxRedirect ("Reindirizza secondo le regole ausiliarie")
└─NonBlockedCAPTCHA ("Presenta i CAPTCHA (richieste non bloccate)")
```

##### "fields" `[string]`
- Controlli per i campi durante gli eventi di blocco (quando una richiesta è bloccata).

```
fields───[Questo campo dovrebbe apparire nelle voci dei registri?]─[Questo campo dovrebbe apparire nella pagina "accesso negato"?]─[Ometti questo campo quando è vuoto?]
├─ID ("ID")
├─ScriptIdent ("Versione dello script")
├─DateTime ("Data/ora")
├─IPAddr ("Indirizzo IP")
├─IPAddrResolved ("Indirizzo IP (risolto)")
├─Query ("Query")
├─Referrer ("Referrer")
├─UA ("Agente utente")
├─UALC ("Agente utente (minuscolo)")
├─SignatureCount ("Conteggio delle firme")
├─Signatures ("Riferimento delle firme")
├─WhyReason ("Motivo del blocco")
├─ReasonMessage ("Motivo del blocco (dettagliato)")
├─rURI ("URI ricostruito")
├─Infractions ("Infrazioni")
├─ASNLookup ("** Ricerca per ASN")
├─CCLookup ("** Ricerca per codice paese")
├─Verified ("Identità verificata")
├─Expired ("Scaduto")
├─Ignored ("Ignorato")
├─Request_Method ("Metodo di richiesta")
├─Protocol ("Protocollo")
├─SEC_CH_UA_PLATFORM ("!! SEC_CH_UA_PLATFORM")
├─SEC_CH_UA_MOBILE ("!! SEC_CH_UA_MOBILE")
├─SEC_CH_UA ("!! SEC_CH_UA")
├─Hostname ("Nome host")
├─CAPTCHA ("Stato CAPTCHA")
├─Inspection ("* Ispezione delle condizioni")
└─ClientL10NAccepted ("Risoluzione della lingua")
```

* Destinato solo al debug delle regole ausiliarie. Non mostrato agli utenti bloccati.

** Richiede la funzionalità di ricerca ASN (ad es., tramite il modulo BGPView, IP-API, IP2Location.io o VPNDetection).

!! Questo è un suggerimento client a bassa entropia. I suggerimenti client sono una nuova tecnologia web sperimentale che non è ancora ampiamente supportata in tutti i browser e nei principali client. *Guarda anche: <a href="https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Sec-CH-UA#browser_compatibility" dir="ltr" hreflang="en-US" rel="noopener noreferrer external" target="_blank">Sec-CH-UA - HTTP | MDN</a>.* Sebbene i suggerimenti client possano essere utili per il rilevamento delle impronte digitali, poiché non sono ampiamente supportati, la loro presenza nelle richieste non deve essere presupposta né considerata attendibile (cioè, bloccare in base alla loro assenza è una cattiva idea).

##### "timezone" `[string]`
- Serve a specificare il fuso orario da utilizzare (per esempio, Africa/Cairo, America/New_York, Asia/Tokyo, Australia/Perth, Europe/Berlin, Pacific/Guam, ecc.). Specifica "SYSTEM" per consentire a PHP di gestirlo automaticamente.

```
timezone
├─SYSTEM ("Utilizza il fuso orario predefinito del sistema.")
├─UTC ("UTC")
└─…Altro
```

##### "time_offset" `[int]`
- Scostamento del fuso orario in minuti.

##### "time_format" `[string]`
- Il formato di notazione della data/ora usato da CIDRAM. Ulteriori opzioni possono essere aggiunte su richiesta.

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
└─…Altro
```

__*Segnaposto – Spiegazione – Esempio basato sul 2024-04-30T18:27:49+08:00.*__<br />
`{yyyy}` – L'anno – Per esempio, 2024.<br />
`{yy}` – L'anno abbreviato – Per esempio, 24.<br />
`{Mon}` – Il nome abbreviato del mese (in inglese) – Per esempio, Apr.<br />
`{mm}` – Il mese con gli zeri iniziali – Per esempio, 04.<br />
`{m}` – Il mese – Per esempio, 4.<br />
`{Day}` – Il nome abbreviato del giorno (in inglese) – Per esempio, Tue.<br />
`{dd}` – Il giorno con gli zeri iniziali – Per esempio, 30.<br />
`{d}` – Il giorno – Per esempio, 30.<br />
`{hh}` – L'ora con gli zeri iniziali (utilizza il formato 24 ore) – Per esempio, 18.<br />
`{h}` – L'ora (utilizza il formato 24 ore) – Per esempio, 18.<br />
`{ii}` – I minuti con gli zeri iniziali – Per esempio, 27.<br />
`{i}` – I minuti – Per esempio, 27.<br />
`{ss}` – Il secondo con zeri iniziali – Per esempio, 49.<br />
`{s}` – Il secondo – Per esempio, 49.<br />
`{tz}` – Il fuso orario (senza i due punti) – Per esempio, +0800.<br />
`{t:z}` – Il fuso orario (con i due punti) – Per esempio, +08:00.

##### "ipaddr" `[string]`
- Dove trovare l'indirizzo IP da cui proviene la richiesta? Utile per servizi come Cloudflare. Predefinito = REMOTE_ADDR. AVVISO: non modificare questa direttiva se non ne comprendi le conseguenze.

```
ipaddr
├─HTTP_INCAP_CLIENT_IP ("HTTP_INCAP_CLIENT_IP (Incapsula)")
├─HTTP_CF_CONNECTING_IP ("HTTP_CF_CONNECTING_IP (Cloudflare)")
├─CF-Connecting-IP ("CF-Connecting-IP (Cloudflare)")
├─HTTP_X_FORWARDED_FOR ("HTTP_X_FORWARDED_FOR (Cloudbric)")
├─X-Forwarded-For ("X-Forwarded-For (Squid)")
├─Forwarded ("Forwarded")
├─REMOTE_ADDR ("REMOTE_ADDR (Predefinito)")
└─…Altro
```

Guarda anche:
- [NGINX Reverse Proxy](https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/)
- [Squid forwarded_for configuration directive](https://www.squid-cache.org/Doc/config/forwarded_for/)
- [Forwarded - HTTP \| MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Forwarded)

##### "http_response_header_code" `[int]`
- Quale messaggio di stato HTTP dovrebbe inviare CIDRAM durante il blocco delle richieste?

```
http_response_header_code───[Predefinito]─[Legale]─[Vietato]
├─200 ("200 OK"): Meno robusto, ma più facile da usare. Molto probabilmente le richieste
│ automatiche interpreteranno questa risposta come un'indicazione che la
│ richiesta è riuscita. Consigliato per richieste non bloccate.
├─403 ("403 Forbidden (Vietato)"): Un po' più robusto, ma un po' meno facile da usare. Consigliato per la
│ maggior parte delle circostanze generali.
├─410 ("410 Gone (Andato)"): Potrebbe causare problemi durante la risoluzione dei falsi positivi, perché
│ alcuni browser memorizzano nella cache questo messaggio di stato e non
│ inviano richieste successive, anche dopo essere stati sbloccati. Può essere
│ la scelta preferibile in alcuni contesti, per specifici tipi di traffico.
├─418 ("418 I'm a teapot (Sono una teiera)"): Fa riferimento a uno scherzo di pesce d'aprile (<a
│ href="https://tools.ietf.org/html/rfc2324" dir="ltr" hreflang="en-US"
│ rel="noopener noreferrer external" target="_blank">RFC 2324</a>). È molto
│ improbabile che venga compreso da nessun client, bot, browser o altro.
│ Fornito per divertimento, ma generalmente non consigliato.
├─451 ("451 Unavailable For Legal Reasons (Non disponibile per motivi legali)"): Consigliato in caso di blocco principalmente per motivi legali. Non
│ consigliato in altri contesti.
└─503 ("503 Service Unavailable (Servizio non disponibile)"): Più robusto, ma meno facile da usare. Consigliato quando si è sotto
  attacco, o per gestire traffico indesiderato estremamente persistente.
```

__1.__ Quando è attiva la "modalità silenziosa", verrà utilizzato il messaggio di stato HTTP definito da `general➡silent_mode_response_header_code` (questo ha la precedenza più alta).

__2.__ Se l'entità richiedente è stata vietata a causa del superamento del limite di infrazione, verrà utilizzato il messaggio di stato HTTP per "vietato".

__3.__ Se bloccato a causa della limitazione della velocità, verrà utilizzato 429 oppure, in caso di blocco a causa di conflitti di risorse, verrà utilizzato il messaggio di stato HTTP definito da `signatures➡conflict_response` (in questo contesto, la limitazione della velocità e i conflitti di risorse hanno pari precedenza).

__4.__ Se bloccato a causa di una regola ausiliaria che imposta una "sostituzione del codice di stato HTTP", verrà utilizzata tale sostituzione del codice di stato HTTP.

__5.__ Se bloccato per motivi legali (ad esempio, se bloccato a causa di una firma personalizzata che utilizza la parola abbreviata "legale"), verrà utilizzato il messaggio di stato HTTP per "legale".

__6.__ Per tutte le altre richieste bloccate, verrà utilizzato il messaggio di stato HTTP per "default" (questo ha la precedenza più bassa).

##### "silent_mode" `[string]`
- CIDRAM dovrebbe reindirizzare silenziosamente tutti i tentativi di accesso bloccati invece di visualizzare la pagina "accesso negato"? Se sì, specifica l'indirizzo a cui reindirizzare i tentativi di accesso bloccati. Se no, lascia vuota questa direttiva.

##### "silent_mode_response_header_code" `[int]`
- Quale messaggio di stato HTTP dovrebbe inviare CIDRAM quando reindirizza silenziosamente i tentativi di accesso bloccati?

```
silent_mode_response_header_code
├─301 ("301 Moved Permanently (Spostato definitivamente)"): Indica al client che il reindirizzamento è PERMANENTE, e che il metodo di
│ richiesta utilizzato per il reindirizzamento PUÒ essere diverso dal metodo
│ di richiesta utilizzato per la richiesta iniziale.
├─302 ("302 Found (Trovato)"): Indica al client che il reindirizzamento è TEMPORANEO, e che il metodo di
│ richiesta utilizzato per il reindirizzamento PUÒ essere diverso dal metodo
│ di richiesta utilizzato per la richiesta iniziale.
├─307 ("307 Temporary Redirect (Reindirizzamento temporaneo)"): Indica al client che il reindirizzamento è TEMPORANEO, e che il metodo di
│ richiesta utilizzato per il reindirizzamento NON può essere diverso dal
│ metodo di richiesta utilizzato per la richiesta iniziale.
└─308 ("308 Permanent Redirect (Reindirizzamento permanente)"): Indica al client che il reindirizzamento è PERMANENTE, e che il metodo di
  richiesta utilizzato per il reindirizzamento NON può essere diverso dal
  metodo di richiesta utilizzato per la richiesta iniziale.
```

Indipendentemente da come istruiamo il client, è importante ricordare che alla fine non abbiamo alcun controllo su ciò che il client sceglie di fare, e non c'è alcuna garanzia che il client rispetti le nostre istruzioni.

##### "lang" `[string]`
- Specifica la lingua predefinita per CIDRAM.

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
- Localizzare secondo HTTP_ACCEPT_LANGUAGE quando possibile? True = Sì [Predefinito]; False = No.

##### "numbers" `[string]`
- Come preferisci che i numeri siano visualizzati? Seleziona l'esempio che ti sembra più corretto.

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
- Se lo desideri, puoi fornire qui un indirizzo e-mail da mostrare agli utenti quando vengono bloccati, da usare come punto di contatto per richiedere supporto nel caso in cui siano stati bloccati per errore. AVVERTENZA: qualsiasi indirizzo e-mail inserito qui sarà quasi certamente raccolto da spambot e scraper. Se scegli di fornirne uno, è fortemente consigliato usare un indirizzo usa e getta o un indirizzo per cui ricevere spam non sia un problema (ovvero non il tuo indirizzo personale o aziendale principale).

##### "emailaddr_display_style" `[string]`
- Come preferisci che l'indirizzo e-mail venga presentato agli utenti?

```
emailaddr_display_style
├─default ("Link cliccabile")
└─noclick ("Testo non cliccabile")
```

##### "default_dns" `[string]`
- Un elenco di server DNS da utilizzare per le ricerche dei nomi host. AVVISO: non modificare questa direttiva se non ne comprendi le conseguenze.

__FAQ.__ *<a href="https://github.com/CIDRAM/Docs/blob/master/readme.it.md#user-content-WHAT_CAN_I_USE_FOR_DEFAULT_DNS" hreflang="it-IT">Cosa posso usare per "default_dns"?</a>*

##### "default_algo" `[string]`
- Definisce quale algoritmo utilizzare per tutte le password e le sessioni future.

```
default_algo
├─PASSWORD_DEFAULT ("PASSWORD_DEFAULT")
├─PASSWORD_BCRYPT ("PASSWORD_BCRYPT")
├─PASSWORD_ARGON2I ("PASSWORD_ARGON2I")
└─PASSWORD_ARGON2ID ("PASSWORD_ARGON2ID (PHP >= 7.3.0)")
```

##### "statistics" `[string]`
- Controlla quali informazioni statistiche tracciare.

```
statistics───[IPv4]─[IPv6]─[Altro]
├─Blocked ("Richieste bloccate")
├─Banned ("Richieste vietate")
├─Passed ("Richieste accettate")
├─ReportOK ("Richieste segnalate ad API esterne – OK")
└─ReportFailed ("Richieste segnalate ad API esterne – Fallito")
```

Nota: È possibile controllare se tenere traccia delle statistiche per le regole ausiliarie dalla pagina delle regole ausiliarie.

##### "statistics_captchas" `[string]`
- Controlla quali informazioni statistiche tracciare per i CAPTCHA.

```
statistics_captchas───[Fallito]─[Superato]─[Servito]
├─HCaptcha ("hCaptcha")
├─FriendlyCaptcha ("Friendly Captcha")
└─CloudflareTurnstile ("Cloudflare Turnstile")
```

Nota: È possibile controllare se tenere traccia delle statistiche per le regole ausiliarie dalla pagina delle regole ausiliarie.

##### "force_hostname_lookup" `[bool]`
- Forzare la ricerca dei nomi host? True = Sì; False = No [Predefinito]. Le ricerche dei nomi host vengono normalmente eseguite solo quando necessario, ma possono essere forzate per tutte le richieste. Ciò può essere utile come mezzo per fornire informazioni più dettagliate nei file di log, ma può anche avere un effetto leggermente negativo sulle prestazioni.

##### "allow_gethostbyaddr_lookup" `[bool]`
- Consenti ricerche gethostbyaddr quando UDP non è disponibile? True = Sì [Predefinito]; False = No.

Nota: Le ricerche IPv6 potrebbero non funzionare correttamente su alcuni sistemi a 32 bit.

##### "disabled_channels" `[string]`
- Questo può essere usato per impedire a CIDRAM di usare canali particolari quando si inviano richieste (ad esempio, quando si aggiorna, quando si recuperano i metadati del componente, ecc.).

```
disabled_channels
├─GitHub ("<span class="origin bgHRdBl">US</span> GitHub")
├─BitBucket ("<span class="origin bgHRdBl">US</span> BitBucket")
├─Codeberg ("<span class="origin bgVBkRd fgYlw">DE</span> Codeberg")
└─GoogleDNS ("<span class="origin bgHRdBl">US</span> GoogleDNS")
```

##### "request_proxy" `[string]`
- Se si desidera che le richieste in uscita vengano inviate tramite un proxy, specificalo qui. In caso contrario, lascia vuoto questo campo.

##### "request_proxyauth" `[string]`
- Se si inviano richieste in uscita tramite un proxy e se tale proxy richiede un nome utente e una password, specificare qui il nome utente e la password (per esempio, `user:pass`). In caso contrario, lascia vuoto questo campo.

##### "default_timeout" `[int]`
- Il timeout predefinito da utilizzare per le richieste esterne? Predefinito = 12 secondi.

##### "sensitive" `[string]`
- Un elenco di percorsi da considerare come pagine sensibili. Ogni percorso elencato verrà confrontato con l'URI ricostruito quando necessario. Un percorso che inizia con una barra verrà trattato come letterale, e confrontato dal componente del percorso della richiesta in poi. In alternativa, un percorso che inizia con un carattere non alfanumerico, e termina con lo stesso carattere (o lo stesso carattere più un flag "i" facoltativo) verrà trattato come un'espressione regolare. Qualsiasi altro tipo di percorso verrà trattato come letterale, e può corrispondere a qualsiasi parte dell'URI. Il fatto che un percorso sia considerato una pagina sensibile può influire sul comportamento di alcuni moduli, ma non ha alcun effetto in altri casi.

##### "email_notification_address" `[string]`
- Se hai scelto di ricevere notifiche da CIDRAM via e-mail, ad esempio, quando vengono innescate regole ausiliarie specifiche, puoi specificare l'indirizzo del destinatario per tali notifiche qui.

##### "email_notification_name" `[string]`
- Se hai scelto di ricevere notifiche da CIDRAM via e-mail, ad esempio, quando vengono innescate regole ausiliarie specifiche, puoi specificare il nome del destinatario per tali notifiche qui.

##### "email_notification_when" `[string]`
- Quando inviare le notifiche dopo la loro generazione.

```
email_notification_when
├─Immediately ("Immediatamente.")
├─After24Hours ("Dopo 24 ore, raggruppati insieme (o quando innescate manualmente, ad es., tramite cron).")
└─ManuallyOnly ("Solo quando innescate manualmente (ad es., tramite cron).")
```

#### "components" (Categoria)
Configurazione per l'attivazione e la disattivazione dei componenti utilizzati da CIDRAM. Tipicamente popolato dalla pagina degli aggiornamenti, ma può anche essere gestito da qui per un controllo più accurato e per componenti personalizzati non riconosciuti dalla pagina degli aggiornamenti.

##### "ipv4" `[string]`
- File di firma IPv4.

##### "ipv6" `[string]`
- File di firma IPv6.

##### "modules" `[string]`
- Moduli.

##### "imports" `[string]`
- Importazioni. Tipicamente utilizzato per fornire le informazioni di configurazione di un componente a CIDRAM.

##### "events" `[string]`
- Gestori di eventi. Tipicamente utilizzato per modificare il modo in cui CIDRAM si comporta internamente o per fornire funzionalità aggiuntive.

#### "logging" (Categoria)
Configurazione relativa alla registrazione (escluse le direttive applicabili alle altre categorie).

##### "standard_log" `[string]`
- Un file leggibile da un essere umano per la registrazione di tutti i tentativi di accesso bloccati. Specifica un nome di file, o lascia vuoto per disabilitare.

Consiglio utile: È possibile allegare informazioni su data/ora ai nomi dei file di registro utilizzando i segnaposto del formato ora. I segnaposto del formato ora disponibili vengono visualizzati in <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a>.

##### "apache_style_log" `[string]`
- Un file in stile Apache per la registrazione di tutti i tentativi di accesso bloccati. Specifica un nome di file, o lascia vuoto per disabilitare.

Consiglio utile: È possibile allegare informazioni su data/ora ai nomi dei file di registro utilizzando i segnaposto del formato ora. I segnaposto del formato ora disponibili vengono visualizzati in <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a>.

##### "serialised_log" `[string]`
- Un file serializzato per la registrazione di tutti i tentativi di accesso bloccati. Specifica un nome di file, o lascia vuoto per disabilitare.

Consiglio utile: È possibile allegare informazioni su data/ora ai nomi dei file di registro utilizzando i segnaposto del formato ora. I segnaposto del formato ora disponibili vengono visualizzati in <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a>.

##### "error_log" `[string]`
- Un file per la registrazione di eventuali errori non fatali rilevati. Specifica un nome di file, o lascia vuoto per disabilitare.

Consiglio utile: È possibile allegare informazioni su data/ora ai nomi dei file di registro utilizzando i segnaposto del formato ora. I segnaposto del formato ora disponibili vengono visualizzati in <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a>.

##### "outbound_request_log" `[string]`
- Un file per la registrazione dei risultati di eventuali richieste in uscita. Specifica un nome di file, o lascia vuoto per disabilitare.

Consiglio utile: È possibile allegare informazioni su data/ora ai nomi dei file di registro utilizzando i segnaposto del formato ora. I segnaposto del formato ora disponibili vengono visualizzati in <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a>.

##### "report_log" `[string]`
- Un file per la registrazione di tutti i rapporti inviati ad API esterne. Specifica un nome di file, o lascia vuoto per disabilitare.

Consiglio utile: È possibile allegare informazioni su data/ora ai nomi dei file di registro utilizzando i segnaposto del formato ora. I segnaposto del formato ora disponibili vengono visualizzati in <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a>.

##### "truncate" `[string]`
- Troncare i file di log quando raggiungono una determinata dimensione? Il valore è la dimensione massima in B/KB/MB/GB/TB che un file di log può crescere prima di essere troncato. Il valore predefinito di 0KB disattiva il troncamento (i file di log possono crescere indefinitamente). Nota: Si applica ai singoli file di log! La dimensione dei file di log non viene considerata collettivamente.

##### "log_rotation_limit" `[int]`
- La rotazione dei log limita il numero di file di log che dovrebbero esistere in qualsiasi momento. Quando vengono creati nuovi file di log, se il numero totale di file di log supera il limite specificato, verrà eseguita l'azione specificata. Qui puoi specificare il limite desiderato. Un valore di 0 disabiliterà la rotazione dei log.

##### "log_rotation_action" `[string]`
- La rotazione dei log limita il numero di file di log che dovrebbero esistere in qualsiasi momento. Quando vengono creati nuovi file di log, se il numero totale di file di log supera il limite specificato, verrà eseguita l'azione specificata. Qui puoi specificare l'azione desiderata.

```
log_rotation_action
├─Delete ("Elimina i file di log più vecchi, finché il limite non viene più superato.")
└─Archive ("Archivia e poi elimina i file di log più vecchi, finché il limite non viene più superato.")
```

##### "log_banned_ips" `[bool]`
- Includi richieste bloccate da IP vietati nei file di log? True = Sì [Predefinito]; False = No.

##### "log_sanitisation" `[bool]`
- Quando si utilizza la pagina dei file di log del front-end per visualizzare i dati di log, CIDRAM sanificherà i dati del registro prima di visualizzarli, per proteggere gli utenti dagli attacchi XSS e altre potenziali minacce che i dati di log potrebbero contenere. Tuttavia, per impostazione predefinita, i dati non vengono sanificati durante la registrazione. Questo è per garantire che i dati siano conservati in modo accurato, per aiutare qualsiasi analisi euristica che potrebbe essere necessaria in futuro. Se un utente legge i dati utilizzando strumenti esterni che non eseguono il proprio processo di sanificazione, potrebbe essere esposto agli attacchi XSS. Se necessario, è possibile modificare il comportamento predefinito utilizzando questa direttiva di configurazione. True = Sanificare i dati durante la registrazione (i dati vengono conservati in modo meno accurato, ma il rischio XSS è inferiore). False = Non sanificare i dati durante la registrazione (i dati vengono conservati in modo più accurato, ma il rischio XSS è più alto) [Predefinito].

#### "frontend" (Categoria)
Configurazione per il front-end.

##### "frontend_log" `[string]`
- File per la registrazione di tentativi di accesso al front-end. Specifica un nome di file, o lascia vuoto per disabilitare.

Consiglio utile: È possibile allegare informazioni su data/ora ai nomi dei file di registro utilizzando i segnaposto del formato ora. I segnaposto del formato ora disponibili vengono visualizzati in <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a>.

##### "signatures_update_event_log" `[string]`
- Un file per la registrazione degli aggiornamenti delle firme effettuati tramite il front-end. Specifica un nome di file, o lascia vuoto per disabilitare.

Consiglio utile: È possibile allegare informazioni su data/ora ai nomi dei file di registro utilizzando i segnaposto del formato ora. I segnaposto del formato ora disponibili vengono visualizzati in <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a>.

##### "max_login_attempts" `[int]`
- Numero massimo di tentativi di accesso al front-end. Predefinito = 5.

##### "theme" `[string]`
- Il tema da utilizzare per il front-end.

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
└─…Altro
```

##### "theme_mode" `[string]`
- La modalità per il tema da utilizzare per il front-end.

```
theme_mode
├─normal ("Normale")
└─inverted ("Invertito")
```

##### "magnification" `[float]`
- Ingrandimento del carattere. Predefinito = 1.

##### "custom_header" `[string]`
- Inserito come HTML all'inizio di tutte le pagine del front-end. Questo potrebbe essere utile nel caso in cui desideri includere il logo di un sito web, un'intestazione personalizzata, script, o simili in tutte queste pagine.

##### "custom_footer" `[string]`
- Inserito come HTML alla fine di tutte le pagine del front-end. Questo potrebbe essere utile nel caso in cui desideri includere un avviso legale, un link di contatto, informazioni commerciali, o simili in tutte queste pagine.

##### "remotes" `[string]`
- Un elenco degli indirizzi utilizzati dal sistema di aggiornamenti per recuperare i metadati dei componenti. Potrebbe essere necessario modificarlo durante l'aggiornamento a una nuova versione principale, o quando si aggiunge una nuova fonte di aggiornamenti, ma in circostanze normali dovrebbe essere lasciato invariato.

##### "enable_two_factor" `[bool]`
- Questa direttiva determina se utilizzare 2FA per gli account del front-end.

#### "signatures" (Categoria)
Configurazione per firme, file di firme, moduli, ecc.

##### "shorthand" `[string]`
- Controlla cosa fare con una richiesta quando c'è una corrispondenza positiva con una firma che utilizza le parole abbreviate fornite.

```
shorthand───[Bloccalo.]─[Profilalo.]─[Quando bloccato, sopprimi il modello di output.]
├─Attacks ("Attacchi")
├─Bogon ("⁰ Bogon IP")
├─Cloud ("Servizio cloud")
├─Generic ("Generico")
├─Legal ("¹ Legale")
├─Malware ("Malware")
├─Proxy ("² Proxy")
├─Spam ("Spam")
├─Banned ("³ Vietato")
├─BadIP ("³ IP non valido")
├─RL ("³ Velocità limitata")
├─Conflict ("³ Conflitto")
└─Other ("⁴ Altro")
```

__0.__ Se il tuo sito web necessita di accesso tramite LAN o localhost, non bloccarlo. Altrimenti, puoi bloccarlo.

__1.__ Nessuno dei file di firme predefiniti lo utilizza, ma è comunque supportato nel caso in cui possa essere utile per alcuni utenti.

__2.__ Se hai bisogno che gli utenti possano accedere al tuo sito web tramite proxy, non bloccarlo. Altrimenti, puoi bloccarlo.

__3.__ L'utilizzo diretto nelle firme non è supportato, ma può essere invocato con altri mezzi in circostanze particolari.

__4.__ Si riferisce a casi in cui le parole abbreviate non vengono utilizzate affatto, o non vengono riconosciute da CIDRAM.

__Uno per firma.__ Una firma può invocare più profili, ma può utilizzare solo una parola abbreviata. È possibile che più parole abbreviate possano essere adatte, ma poiché solo una può essere utilizzata, miriamo a utilizzare sempre solo quella più adatta.

__Priorità.__ Un'opzione selezionata ha sempre la priorità su un'opzione non selezionata. Ad esempio, se sono in gioco più parole abbreviate ma solo una di esse è impostata come bloccata, la richiesta sarà comunque bloccata.

__Endpoint umani e servizi cloud.__ Il servizio cloud può fare riferimento a provider di web hosting, server farm, data center, o altri provider simili. L'endpoint umano si riferisce ai mezzi con cui un umano accede a internet, ad esempio tramite un provider di servizi internet. Una rete di solito fornisce solo l'uno o l'altro, ma a volte può fornire entrambi. Miriamo a non identificare mai potenziali endpoint umani come servizi cloud. Pertanto, un servizio cloud può essere identificato come qualcos'altro se i suoi intervalli sono condivisi da endpoint umani noti. Allo stesso modo, miriamo a identificare sempre i servizi cloud, i cui intervalli non sono condivisi da alcun endpoint umano noto, come servizi cloud. Pertanto, una richiesta identificata esplicitamente come servizio cloud probabilmente non condivide i propri intervalli con alcun endpoint umano noto. Allo stesso modo, una richiesta identificata esplicitamente da attacchi o rischio per lo spam probabilmente li condivide. Tuttavia, internet è sempre in evoluzione, gli scopi delle reti cambiano nel tempo, e gli intervalli vengono continuamente acquistati e venduti, quindi presta attenzione ai falsi positivi.

##### "default_tracktime" `[string]`
- La durata per la quale devono essere tracciati gli indirizzi IP. Predefinito = 7d0°0′0″ (1 settimana).

##### "infraction_limit" `[int]`
- Numero massimo di infrazioni che un IP può accumulare prima di essere vietato dal tracciamento IP. Predefinito = 10.

##### "tracking_override" `[bool]`
- I moduli dovrebbero essere autorizzati a sostituire le opzioni di tracciamento? True = Sì [Predefinito]; False = No.

##### "conflict_response" `[int]`
- Quando ci sono troppi tentativi simultanei di accedere alle stesse risorse (ad esempio, richieste simultanee a più processi PHP sulla stessa macchina per le stesse risorse), alcuni di questi tentativi potrebbero fallire. Nel raro e improbabile caso in cui ciò influisca sui file di firme o sui moduli, CIDRAM potrebbe non essere in grado di prendere una decisione effettiva in merito alla richiesta. In tal caso, la richiesta dovrebbe essere bloccata e, in caso affermativo, quale messaggio di stato HTTP dovrebbe inviare CIDRAM?

```
conflict_response
├─0 ("Non bloccare la richiesta."): Se preferisci che le richieste vengano bloccate solo quando sei certo che
│ siano maligne, o se preferisci ridurre al minimo i falsi positivi (a costo
│ di far passare occasionalmente traffico indesiderato), scegli questa
│ opzione. Se preferisci che le richieste vengano bloccate quando non sei
│ certo che siano benigne, o preferisci un blocco più rigoroso (a costo di
│ occasionali falsi positivi), scegli una delle altre opzioni disponibili.
├─409 ("409 Conflict (Conflitto)"): Consigliato per conflitti di risorse (ad esempio, conflitti di unione,
│ conflitti di accesso ai file, ecc.). Non consigliato in altri contesti.
└─429 ("429 Too Many Requests (Troppe richieste)"): Consigliato per la limitazione della velocità, quando si tratta di attacchi
  DDoS, e per la prevenzione delle inondazioni. Non consigliato in altri
  contesti.
```

#### "verification" (Categoria)
Configurazione per verificare da dove provengono le richieste.

##### "search_engines" `[string]`
- Controlli per la verifica delle richieste dai motori di ricerca.

```
search_engines───[Prova a verificare?]─[Blocca i negativi?]─[Blocca le richieste non verificate?]─[Consenti bypass a colpo singolo?]─[Annulla il tracciamento per i positivi?]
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

__Cosa sono "positivi" e "negativi"?__ Nel verificare l'identità presentata da una richiesta, un esito di successo potrebbe essere descritto come "positivo" o "negativo". Nel caso in cui l'identità presentata fosse confermata come la vera identità, sarebbe descritto come "positivo". Nel caso in cui l'identità presentata fosse confermata come falsificata, sarebbe descritto come "negativo". Tuttavia, un esito senza successo (ad esempio, la verifica è fallita, o non è possibile determinare la veridicità dell'identità presentata) non sarebbe descritto come "positivo" o "negativo". Invece, un esito senza successo verrebbe descritto semplicemente come non verificato. Quando non viene effettuato alcun tentativo di verificare l'identità presentata da una richiesta, la richiesta verrebbe ugualmente descritta come non verificata. I termini hanno senso solo nel contesto in cui viene riconosciuta l'identità presentata da una richiesta e, quindi, dove è possibile la verifica. Nei casi in cui l'identità presentata non corrisponda alle opzioni fornite sopra, o in cui non venga presentata alcuna identità, le opzioni sopra fornite diventano irrilevanti.

__Cosa sono i "bypass a colpo singolo"?__ In alcuni casi, una richiesta verificata positivamente potrebbe comunque essere bloccata a causa dei file di firme, dei moduli, o di altre condizioni della richiesta, e potrebbero essere necessari bypass per evitare falsi positivi. Nel caso in cui un bypass sia destinato a trattare esattamente un'infrazione, tale bypass potrebbe essere descritto come un "bypass a colpo singolo".

* Questa opzione ha un bypass corrispondente sotto `bypasses➡used`. Si consiglia di assicurarsi che la casella di controllo per il bypass corrispondente sia contrassegnata allo stesso modo della casella di controllo per tentare di verificare questa opzione.

##### "social_media" `[string]`
- Controlli per la verifica delle richieste dalle piattaforme dei social media.

```
social_media───[Prova a verificare?]─[Blocca i negativi?]─[Blocca le richieste non verificate?]─[Consenti bypass a colpo singolo?]─[Annulla il tracciamento per i positivi?]
├─Embedly ("* Embedly")
├─Facebook ("** Facebook")
├─Pinterest ("* Pinterest")
├─Snapchat ("* Snapchat")
└─Twitterbot ("*!! Twitterbot")
```

__Cosa sono "positivi" e "negativi"?__ Nel verificare l'identità presentata da una richiesta, un esito di successo potrebbe essere descritto come "positivo" o "negativo". Nel caso in cui l'identità presentata fosse confermata come la vera identità, sarebbe descritto come "positivo". Nel caso in cui l'identità presentata fosse confermata come falsificata, sarebbe descritto come "negativo". Tuttavia, un esito senza successo (ad esempio, la verifica è fallita, o non è possibile determinare la veridicità dell'identità presentata) non sarebbe descritto come "positivo" o "negativo". Invece, un esito senza successo verrebbe descritto semplicemente come non verificato. Quando non viene effettuato alcun tentativo di verificare l'identità presentata da una richiesta, la richiesta verrebbe ugualmente descritta come non verificata. I termini hanno senso solo nel contesto in cui viene riconosciuta l'identità presentata da una richiesta e, quindi, dove è possibile la verifica. Nei casi in cui l'identità presentata non corrisponda alle opzioni fornite sopra, o in cui non venga presentata alcuna identità, le opzioni sopra fornite diventano irrilevanti.

__Cosa sono i "bypass a colpo singolo"?__ In alcuni casi, una richiesta verificata positivamente potrebbe comunque essere bloccata a causa dei file di firme, dei moduli, o di altre condizioni della richiesta, e potrebbero essere necessari bypass per evitare falsi positivi. Nel caso in cui un bypass sia destinato a trattare esattamente un'infrazione, tale bypass potrebbe essere descritto come un "bypass a colpo singolo".

* Questa opzione ha un bypass corrispondente sotto `bypasses➡used`. Si consiglia di assicurarsi che la casella di controllo per il bypass corrispondente sia contrassegnata allo stesso modo della casella di controllo per tentare di verificare questa opzione.

** Richiede la funzionalità di ricerca ASN (ad es., tramite il modulo BGPView, IP-API, IP2Location.io o VPNDetection).

*!! Alta probabilità di causare falsi positivi a causa di iMessage.

##### "other" `[string]`
- Controlli per la verifica di altri tipi di richieste ove possibile.

```
other───[Prova a verificare?]─[Blocca i negativi?]─[Blocca le richieste non verificate?]─[Consenti bypass a colpo singolo?]─[Annulla il tracciamento per i positivi?]
├─AdSense ("AdSense")
├─AmazonAdBot ("* AmazonAdBot")
├─ChatGPT-User ("!! ChatGPT-User")
├─GPTBot ("!! GPTBot")
├─OAI-SearchBot ("!! OAI-SearchBot")
└─UptimeRobot ("UptimeRobot")
```

__Cosa sono "positivi" e "negativi"?__ Nel verificare l'identità presentata da una richiesta, un esito di successo potrebbe essere descritto come "positivo" o "negativo". Nel caso in cui l'identità presentata fosse confermata come la vera identità, sarebbe descritto come "positivo". Nel caso in cui l'identità presentata fosse confermata come falsificata, sarebbe descritto come "negativo". Tuttavia, un esito senza successo (ad esempio, la verifica è fallita, o non è possibile determinare la veridicità dell'identità presentata) non sarebbe descritto come "positivo" o "negativo". Invece, un esito senza successo verrebbe descritto semplicemente come non verificato. Quando non viene effettuato alcun tentativo di verificare l'identità presentata da una richiesta, la richiesta verrebbe ugualmente descritta come non verificata. I termini hanno senso solo nel contesto in cui viene riconosciuta l'identità presentata da una richiesta e, quindi, dove è possibile la verifica. Nei casi in cui l'identità presentata non corrisponda alle opzioni fornite sopra, o in cui non venga presentata alcuna identità, le opzioni sopra fornite diventano irrilevanti.

__Cosa sono i "bypass a colpo singolo"?__ In alcuni casi, una richiesta verificata positivamente potrebbe comunque essere bloccata a causa dei file di firme, dei moduli, o di altre condizioni della richiesta, e potrebbero essere necessari bypass per evitare falsi positivi. Nel caso in cui un bypass sia destinato a trattare esattamente un'infrazione, tale bypass potrebbe essere descritto come un "bypass a colpo singolo".

* Questa opzione ha un bypass corrispondente sotto `bypasses➡used`. Si consiglia di assicurarsi che la casella di controllo per il bypass corrispondente sia contrassegnata allo stesso modo della casella di controllo per tentare di verificare questa opzione.

!! La maggior parte degli utenti probabilmente vorrà che questo venga bloccato, indipendentemente dal fatto che sia reale o falsificato. Per farlo, lascia deselezionato "prova a verificare" e seleziona "blocca le richieste non verificate". Tuttavia, poiché alcuni utenti potrebbero voler essere in grado di verificare tali richieste (per bloccare le richieste negative pur consentendo quelle positive), invece di bloccare tali richieste tramite moduli, qui vengono fornite le opzioni per la gestione di tali richieste.

##### "adjust" `[string]`
- Controlli per regolare altre funzionalità nel contesto della verifica.

```
adjust───[Sopprimi hCaptcha]─[Sopprimi Friendly Captcha]─[Sopprimi Cloudflare Turnstile]
├─Negatives ("I negativi che sono bloccati")
└─NonVerified ("I non verificati che sono bloccati")
```

#### "captcha" (Categoria)
Configurazione per CAPTCHA (fornisce un modo per gli umani di riottenere l'accesso quando bloccati).

##### "usemode" `[int]`
- Quando dovrebbero essere offerti i CAPTCHA? Qui puoi specificare il comportamento preferito per ciascun provider supportato.

```
usemode───[hCaptcha]─[Friendly Captcha]─[Cloudflare Turnstile]
├─0 (Mai.)
├─1 (Solo quando bloccato, entro il limite di firme, e non vietato.)
├─2 (Solo quando bloccato, appositamente contrassegnato per l'uso, entro il limite di firme, e non vietato.)
├─3 (Solo quando entro il limite di firme, e non vietato (indipendentemente dal fatto che sia bloccato).)
├─4 (Solo quando non è bloccato.)
├─5 (Solo quando non è bloccato, o quando è appositamente contrassegnato per l'uso, entro il limite di firme, e non è vietato.)
└─6 (Solo quando non è bloccato, in caso di richieste di pagine sensibili.)
```

Nota: Le richieste nella lista bianca o verificate e non bloccate non devono mai completare un CAPTCHA.

Nota anche: I CAPTCHA possono fornire un utile livello aggiuntivo di protezione contro i bot e vari tipi di richieste automatizzate e dannose, ma non forniscono alcuna protezione contro umani dannosi.

Le richieste possono essere "contrassegnate per l'uso" tramite regole ausiliarie.

Se una richiesta è considerata "sensibile" è determinato da <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_sensitive">`general➡sensitive`</a>.

Il "limite di firme" è determinato da <a onclick="javascript:toggleconfigNav('captchaRow','captchaShowLink')" href="#config_captcha_signature_limit">`captcha➡signature_limit`</a>.

##### "nonblocked_status_code" `[int]`
- Quale codice di stato deve essere utilizzato quando si visualizzano i CAPTCHA per le richieste non bloccate?

```
nonblocked_status_code───[hCaptcha]─[Friendly Captcha]─[Cloudflare Turnstile]
├─200 ("200 OK"): Meno robusto, ma più facile da usare. Molto probabilmente le richieste
│ automatiche interpreteranno questa risposta come un'indicazione che la
│ richiesta è riuscita. Consigliato per richieste non bloccate.
├─403 ("403 Forbidden (Vietato)"): Un po' più robusto, ma un po' meno facile da usare. Consigliato per la
│ maggior parte delle circostanze generali.
├─418 ("418 I'm a teapot (Sono una teiera)"): Fa riferimento a uno scherzo di pesce d'aprile (<a
│ href="https://tools.ietf.org/html/rfc2324" dir="ltr" hreflang="en-US"
│ rel="noopener noreferrer external" target="_blank">RFC 2324</a>). È molto
│ improbabile che venga compreso da nessun client, bot, browser o altro.
│ Fornito per divertimento, ma generalmente non consigliato.
├─429 ("429 Too Many Requests (Troppe richieste)"): Consigliato per la limitazione della velocità, quando si tratta di attacchi
│ DDoS, e per la prevenzione delle inondazioni. Non consigliato in altri
│ contesti.
└─451 ("451 Unavailable For Legal Reasons (Non disponibile per motivi legali)"): Consigliato in caso di blocco principalmente per motivi legali. Non
  consigliato in altri contesti.
```

##### "api" `[string]`
- Quale API usare?

```
api───[hCaptcha]─[Friendly Captcha]─[Cloudflare Turnstile]
├─v0 ("v0")
├─v1 ("v1")
├─Invisible ("v1 (Invisibile)")
└─v2 ("v2")
```

##### "messages" `[string]`
- Messaggi da visualizzare insieme ai CAPTCHA.

```
messages───[hCaptcha]─[Friendly Captcha]─[Cloudflare Turnstile]
├─cookie_warning ("Mostra avviso sui cookie?"): A seconda delle leggi sulla privacy del tuo Paese o Stato (ad esempio,
│ GDPR/DSGVO nell'UE, LGPD in Brasile, ecc.), ciò potrebbe essere richiesto
│ per legge.
└─api_message ("Mostra messaggio API?"): Istruzioni all'utente, appropriate all'API utilizzata, in merito al
  completamento del CAPTCHA.
```

##### "lockto" `[string]`
- A cosa associare i CAPTCHA.

```
lockto───[hCaptcha]─[Friendly Captcha]─[Cloudflare Turnstile]
├─ip ("Associare i CAPTCHA all'indirizzo IP dell'utente che completa il CAPTCHA, ma non all'utente effettivo."): I cookie NON vengono utilizzati per identificare gli utenti. Quando
│ l'accesso viene ripristinato grazie al completamento con successo di un
│ CAPTCHA, questo si applica a chiunque si connetta dallo stesso indirizzo IP.
├─user ("Associare i CAPTCHA all'utente che completa il CAPTCHA, ma non al suo indirizzo IP."): I cookie vengono utilizzati per identificare gli utenti. Quando l'accesso
│ viene ripristinato grazie al completamento con successo di un CAPTCHA,
│ questo si applica solo all'utente che ha completato il CAPTCHA e, finché il
│ suo cookie rimane valido, persisterà, anche se il tuo indirizzo IP cambia.
└─both ("Associare i CAPTCHA all'utente che completa il CAPTCHA e al suo indirizzo IP."): I cookie vengono utilizzati per identificare gli utenti. Quando l'accesso
  viene ripristinato grazie al completamento con successo di un CAPTCHA,
  questo si applica solo all'utente che ha completato il CAPTCHA e non
  persisterà se il tuo indirizzo IP cambia.
```

##### "hcaptcha_sitekey" `[string]`
- Se vuoi usare hCaptcha con CIDRAM, dovrai inserire un valore qui. In caso contrario, puoi ignorarlo.

Questo valore può essere trovato nella dashboard del tuo servizio CAPTCHA.

Guarda anche:
- [HCaptcha Dashboard](https://dashboard.hcaptcha.com/overview)

##### "hcaptcha_secret" `[string]`
- Se vuoi usare hCaptcha con CIDRAM, dovrai inserire un valore qui. In caso contrario, puoi ignorarlo.

Questo valore può essere trovato nella dashboard del tuo servizio CAPTCHA.

Guarda anche:
- [HCaptcha Dashboard](https://dashboard.hcaptcha.com/overview)

##### "friendly_sitekey" `[string]`
- Se vuoi usare Friendly Captcha con CIDRAM, dovrai inserire un valore qui. In caso contrario, puoi ignorarlo.

Questo valore può essere trovato nella dashboard del tuo servizio CAPTCHA.

Guarda anche:
- [Friendly Captcha Dashboard](https://app.friendlycaptcha.eu/dashboard)

##### "friendly_apikey" `[string]`
- Se vuoi usare Friendly Captcha con CIDRAM, dovrai inserire un valore qui. In caso contrario, puoi ignorarlo.

Questo valore può essere trovato nella dashboard del tuo servizio CAPTCHA.

Guarda anche:
- [Friendly Captcha Dashboard](https://app.friendlycaptcha.eu/dashboard)

##### "turnstile_sitekey" `[string]`
- Se vuoi usare Cloudflare Turnstile con CIDRAM, dovrai inserire un valore qui. In caso contrario, puoi ignorarlo.

Questo valore può essere trovato nella dashboard del tuo servizio CAPTCHA.

Guarda anche:
- [Cloudflare Dashboard](https://dash.cloudflare.com/)

##### "turnstile_secret" `[string]`
- Se vuoi usare Cloudflare Turnstile con CIDRAM, dovrai inserire un valore qui. In caso contrario, puoi ignorarlo.

Questo valore può essere trovato nella dashboard del tuo servizio CAPTCHA.

Guarda anche:
- [Cloudflare Dashboard](https://dash.cloudflare.com/)

##### "expiry" `[float]`
- Numero di ore per ricordare le istanze CAPTCHA. Predefinito = 720 (1 mese).

##### "signature_limit" `[int]`
- Il numero massimo di firme consentito prima che l'offerta di CAPTCHA venga ritirata. Predefinito = 1.

##### "log" `[string]`
- Registrare tutti i tentativi per CAPTCHA? Se sì, specificare il nome da usare per il file di registrazione. Se no, lascia vuota questa direttiva.

Consiglio utile: È possibile allegare informazioni su data/ora ai nomi dei file di registro utilizzando i segnaposto del formato ora. I segnaposto del formato ora disponibili vengono visualizzati in <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a>.

#### "legal" (Categoria)
Configurazione per requisiti legali.

##### "pseudonymise_ip_addresses" `[bool]`
- Pseudonimizzare gli indirizzi IP durante la scrittura dei file di registro? True = Sì [Predefinito]; False = No.

Guarda anche:
- [9.3.5 IP ADDRESS PSEUDONYMISATION](https://github.com/CIDRAM/Docs/blob/master/readme.en.md#935-ip-address-pseudonymisation)

##### "privacy_policy" `[string]`
- L'indirizzo di una politica sulla privacy pertinente da visualizzare nel piè di pagina delle pagine generate. Specifica un URL, o lascia vuoto per disabilitare.

#### "template_data" (Categoria)
Configurazione per modelli e temi.

##### "theme" `[string]`
- Il tema da utilizzare per gli eventi di blocco e le richieste CAPTCHA.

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
└─…Altro
```

##### "theme_mode" `[string]`
- La modalità per il tema da utilizzare per gli eventi di blocco e le richieste CAPTCHA.

```
theme_mode
├─normal ("Normale")
└─inverted ("Invertito")
```

##### "magnification" `[float]`
- Ingrandimento del carattere. Predefinito = 1.

##### "css_url" `[string]`
- URL del file CSS per i temi personalizzati.

##### "block_event_title" `[string]`
- Il titolo della pagina da visualizzare per gli eventi di blocco.

```
block_event_title
├─CIDRAM ("CIDRAM")
├─denied ("Accesso negato!")
└─…Altro
```

##### "captcha_title" `[string]`
- Il titolo della pagina da visualizzare per le richieste CAPTCHA.

```
captcha_title
├─CIDRAM ("CIDRAM")
└─…Altro
```

##### "custom_header" `[string]`
- Inserito come HTML all'inizio di tutte le pagine di "accesso negato". Questo potrebbe essere utile nel caso in cui desideri includere il logo di un sito web, un'intestazione personalizzata, script, o simili in tutte queste pagine.

##### "custom_footer" `[string]`
- Inserito come HTML alla fine di tutte le pagine di "accesso negato". Questo potrebbe essere utile nel caso in cui desideri includere un avviso legale, un link di contatto, informazioni commerciali, o simili in tutte queste pagine.

#### "rate_limiting" (Categoria)
Configurazione per la limitazione della velocità (non raccomandato per uso generale).

Tieni presente che, come per tutte le altre funzionalità di CIDRAM, la limitazione della velocità di CIDRAM può essere applicata solo alle pagine e alle risorse a cui CIDRAM è connesso. Ciò significherebbe in genere che le risorse non PHP non sarebbero coperte, se non nei casi in cui fossero esplicitamente fornite da risorse PHP connesse. Se è possibile utilizzare un modulo server, cPanel, o qualche altro strumento di rete per imporre la limitazione della velocità, sarebbe meglio utilizzare quello anziché la funzionalità di limitazione della velocità di CIDRAM. Tieni presente inoltre che un utente determinato potrebbe facilmente aggirare la limitazione della velocità ruotando il proprio indirizzo IP o passando a un provider proxy o VPN di cui CIDRAM non è ancora a conoscenza, e che la limitazione della velocità può essere molto frustrante per gli utenti legittimi. A volte può essere necessario, ma raramente è auspicabile.

##### "max_bandwidth" `[string]`
- La quantità massima di larghezza di banda consentita entro il periodo di tolleranza prima di abilitare la limitazione della velocità per le richieste future. Un valore pari a 0 disabilita questo tipo di limitazione della velocità. Predefinito = 0KB.

##### "max_requests" `[int]`
- Il numero massimo di richieste consentite entro il periodo di tolleranza prima di abilitare la limitazione della velocità per le richieste future. Un valore pari a 0 disabilita questo tipo di limitazione della velocità. Predefinito = 0.

##### "precision_ipv4" `[int]`
- La precisione da utilizzare durante il monitoraggio dell'utilizzo di IPv4. Il valore riflette la dimensione del blocco CIDR. Imposta su 32 per la massima precisione. Predefinito = 32.

##### "precision_ipv6" `[int]`
- La precisione da utilizzare durante il monitoraggio dell'utilizzo di IPv6. Il valore riflette la dimensione del blocco CIDR. Imposta su 128 per la massima precisione. Predefinito = 128.

##### "allowance_period" `[string]`
- Il periodo durante il quale monitorare l'utilizzo. Predefinito = 0°0′0″.

##### "exceptions" `[string]`
- Eccezioni (cioè, richieste che non dovrebbero essere limitate). Rilevante solo quando è abilitata la limitazione della velocità.

```
exceptions
├─Whitelisted ("Richieste nella lista bianca")
├─Verified ("Richieste verificate da motori di ricerca e social media")
└─FE ("Richieste al front-end di CIDRAM")
```

##### "segregate" `[bool]`
- Le quote per domini e host diversi devono essere segregate o condivise? True = Le quote saranno segregate. False = Le quote saranno condivise [Predefinito].

#### "supplementary_cache_options" (Categoria)
Opzioni di cache supplementari. Nota: La modifica di questi valori potrebbe causare la tua disconnessione.

##### "prefix" `[string]`
- Il valore specificato qui verrà anteposto a tutte le chiavi di ingresso della cache. Predefinito = "CIDRAM_". Quando esistono più installazioni sullo stesso server, questo può essere utile per mantenere le loro cache separate l'una dall'altra.

##### "enable_apcu" `[bool]`
- Specifica se provare a utilizzare APCu per la memorizzazione nella cache. Predefinito = True.

##### "enable_memcached" `[bool]`
- Specifica se provare a utilizzare Memcached per la memorizzazione nella cache. Predefinito = False.

##### "enable_redis" `[bool]`
- Specifica se provare a utilizzare Redis per la memorizzazione nella cache. Predefinito = False.

##### "enable_pdo" `[bool]`
- Specifica se provare a utilizzare PDO per la memorizzazione nella cache. Predefinito = False.

##### "memcached_host" `[string]`
- Il valore dell'host Memcached. Predefinito = localhost.

##### "memcached_port" `[int]`
- Il valore della porta Memcached. Predefinito = "11211".

##### "redis_host" `[string]`
- Il valore dell'host Redis. Predefinito = localhost.

##### "redis_port" `[int]`
- Il valore della porta Redis. Predefinito = "6379".

##### "redis_timeout" `[float]`
- Il valore del timeout per Redis. Predefinito = "2.5".

##### "redis_database_number" `[int]`
- Il numero del database Redis. Predefinito = 0. Nota: Non è possibile utilizzare valori diversi da 0 con Redis Cluster.

##### "pdo_dsn" `[string]`
- Il valore della DSN per PDO. Predefinito = "mysql:dbname=cidram;host=localhost;port=3306".

__FAQ.__ *<a href="https://github.com/CIDRAM/Docs/blob/master/readme.it.md#user-content-HOW_TO_USE_PDO" hreflang="it-IT">Che cos'è un "DSN PDO"? Come posso usare PDO con CIDRAM?</a>*

##### "pdo_username" `[string]`
- Il nome utente per PDO.

##### "pdo_password" `[string]`
- La password per PDO.

#### "bypasses" (Categoria)
Configurazione per i bypass di firma predefiniti.

##### "used" `[string]`
- Quali bypass dovrebbero essere usati?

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


### 6. <a name="SECTION6"></a>FORMATO DELLE FIRME

#### 6.0 NOZIONI DI BASE (PER I FILE DI FIRME)

Tutte le firme IPv4 seguono il formato: `xxx.xxx.xxx.xxx/yy [Function] [Param]`.
- `xxx.xxx.xxx.xxx` rappresenta l'inizio del blocco CIDR (gli ottetti dell'indirizzo IP iniziale nel blocco).
- `yy` rappresenta la dimensione del blocco CIDR [1-32].
- `[Function]` indica allo script cosa fare con la firma (come deve essere trattata la firma).
- `[Param]` rappresenta qualsiasi ulteriore informazione richiesta da `[Function]`.

Tutte le firme IPv6 seguono il formato: `xxxx:xxxx:xxxx:xxxx::xxxx/yy [Function] [Param]`.
- `xxxx:xxxx:xxxx:xxxx::xxxx` rappresenta l'inizio del blocco CIDR (gli ottetti dell'indirizzo IP iniziale nel blocco). Sono accettabili sia la notazione completa sia quella abbreviata (e ciascuna DEVE seguire gli standard di notazione IPv6 appropriati e pertinenti, con una sola eccezione: un indirizzo IPv6 non può mai iniziare con l'abbreviazione quando viene usato in una firma per questo script, a causa del modo in cui lo script ricostruisce i CIDR; ad esempio, `::1/128` dovrebbe essere espresso, quando usato in una firma, come `0::1/128`, e `::0/128` come `0::/128`).
- `yy` rappresenta la dimensione del blocco CIDR [1-128].
- `[Function]` indica allo script cosa fare con la firma (come deve essere trattata la firma).
- `[Param]` rappresenta qualsiasi ulteriore informazione richiesta da `[Function]`.

I file di firme per CIDRAM DOVREBBERO usare interruzioni di riga in stile Unix (`%0A`, o `\n`)! Altri tipi/stili di interruzioni di riga (ad esempio, le interruzioni di riga Windows `%0D%0A` o `\r\n`, le interruzioni di riga Mac `%0D` o `\r`, ecc.) POSSONO essere usati, ma NON sono preferibili. Lo script normalizzerà in interruzioni di riga in stile Unix quelle che non lo sono.

È richiesta una notazione CIDR precisa e corretta, altrimenti lo script non riconoscerà le firme. Inoltre, tutte le firme CIDR di questo script DEVONO iniziare con un indirizzo IP il cui numero possa essere diviso in modo uniforme per la dimensione del blocco rappresentata dalla sua dimensione CIDR (ad esempio, se si desidera bloccare tutti gli IP da `10.128.0.0` a `11.127.255.255`, `10.128.0.0/8` NON sarebbe riconosciuto dallo script, ma `10.128.0.0/9` e `11.0.0.0/9` usati insieme SAREBBERO riconosciuti dallo script).

Tutto ciò che nei file di firme non viene riconosciuto dallo script come firma né come sintassi correlata alle firme verrà IGNORATO; si può quindi inserire tranquillamente nei file di firme qualsiasi dato si desideri, senza rovinarli e senza rompere lo script. I commenti sono accettabili nei file di firme, senza bisogno di alcuna formattazione speciale. L'uso dell'hash in stile Shell per i commenti è preferibile, ma non obbligatorio; funzionalmente, per lo script non fa alcuna differenza se si sceglie di non usarlo, ma usare l'hash in stile Shell aiuta gli IDE e i normali editor di testo a evidenziare correttamente le varie parti dei file di firme (e quindi può essere utile come aiuto visivo durante la modifica).

I valori possibili di `[Function]` sono i seguenti:
- Run
- Whitelist
- Greylist
- Deny

Se viene utilizzato "Run", quando la firma viene innescata lo script tenterà di eseguire (tramite un'istruzione `require_once`) uno script PHP esterno, specificato dal valore di `[Param]` (la directory di lavoro dovrebbe essere la directory dello script, "/vault/").

Esempio: `127.0.0.0/8 Run example.php`

Questo può essere utile se si desidera eseguire codice PHP specifico per determinati IP e/o CIDR.

Se viene utilizzato "Whitelist", quando la firma viene innescata lo script azzera tutti i rilevamenti (se ce ne sono stati) e interrompe la funzione di test. `[Param]` viene ignorato. Questa funzione garantisce che un particolare IP o CIDR non venga rilevato.

Esempio: `127.0.0.1/32 Whitelist`

Se viene utilizzato "Greylist", quando la firma viene innescata lo script azzera tutti i rilevamenti (se ce ne sono stati) e passa al file di firme successivo per continuare l'elaborazione. `[Param]` viene ignorato.

Esempio: `127.0.0.1/32 Greylist`

Se viene utilizzato "Deny", quando la firma viene innescata, supponendo che per l'indirizzo IP e/o il CIDR in questione non sia stata innescata alcuna firma Whitelist, l'accesso alla pagina protetta verrà negato. "Deny" è ciò che si desidera utilizzare per bloccare effettivamente un indirizzo IP e/o un intervallo CIDR. Quando viene innescata una qualsiasi firma che utilizza "Deny", verrà generata la pagina "Accesso negato" dello script e la richiesta alla pagina protetta verrà terminata.

Il valore di `[Param]` accettato da "Deny" verrà elaborato per l'output della pagina "Accesso negato" e fornito al cliente/utente come motivo per cui gli è stato negato l'accesso alla pagina richiesta. Può essere una frase breve e semplice che spiega perché si è scelto di bloccarlo (qualsiasi cosa dovrebbe bastare, anche un semplice "L'accesso a questo sito non è consentito"), oppure una delle poche parole brevi fornite dallo script che, se usate, vengono sostituite dallo script con una spiegazione predefinita del motivo per cui il cliente/utente è stato bloccato.

Le spiegazioni predefinite supportano L10N e possono essere tradotte dallo script in base alla lingua specificata nella direttiva di configurazione `lang`. Inoltre, è possibile istruire lo script a ignorare le firme "Deny" in base al loro valore di `[Param]` (se si usano queste parole brevi) tramite le direttive specificate dalla configurazione dello script (ogni parola breve ha una direttiva corrispondente per elaborare o ignorare le firme corrispondenti). I valori di `[Param]` che non usano queste parole brevi, invece, non hanno il supporto L10N e quindi NON verranno tradotti dallo script, e inoltre non sono controllabili direttamente dalla configurazione dello script.

Le parole brevi disponibili sono:
- Attacks
- Bogon
- Cloud
- Generic
- Legal
- Malware
- Proxy
- Spam

#### 6.1 ETICHETTE

##### 6.1.0 ETICHETTE DI SEZIONE

Se si desidera dividere le proprie firme personalizzate in sezioni singole, è possibile identificare tali sezioni per lo script aggiungendo un'"etichetta di sezione" subito dopo le firme di ciascuna sezione, insieme al nome della sezione di firme (vedere l'esempio qui sotto).

```
# Sezione 1.
1.2.3.4/32 Deny Bogon
2.3.4.5/32 Deny Cloud
4.5.6.7/32 Deny Generic
5.6.7.8/32 Deny Spam
6.7.8.9/32 Deny Proxy
Tag: Sezione 1
```

Per interrompere l'etichetta di sezione e assicurarsi che non venga attribuita per errore alle sezioni di firme precedenti nei file di firme, è sufficiente assicurarsi che ci siano almeno due interruzioni di riga consecutive tra l'etichetta e le sezioni di firme precedenti. Qualsiasi firma senza un'etichetta verrà etichettata per impostazione predefinita come "IPv4" o "IPv6" (a seconda dei tipi di firme innescate).

```
1.2.3.4/32 Deny Bogon
2.3.4.5/32 Deny Cloud

4.5.6.7/32 Deny Generic
5.6.7.8/32 Deny Spam
Tag: Sezione 1
```

Nell'esempio precedente, `1.2.3.4/32` e `2.3.4.5/32` saranno etichettati come "IPv4", mentre `4.5.6.7/32` e `5.6.7.8/32` saranno etichettati come "Sezione 1".

La stessa logica può essere applicata anche per separare altri tipi di etichette.

In particolare, le etichette di sezione possono essere molto utili per il debug in caso di falsi positivi, fornendo un mezzo semplice per individuare l'origine esatta del problema, e possono essere molto utili per filtrare le voci dei file di log quando si visualizzano tramite la pagina dei log del front-end (i nomi delle sezioni sono selezionabili nella pagina dei log del front-end e possono essere usati come criteri di filtro). Se l'etichetta di sezione viene omessa per alcune firme, quando tali firme vengono innescate CIDRAM usa come ripiego il nome del file di firme insieme al tipo di indirizzo IP bloccato (IPv4 o IPv6); le etichette di sezione sono quindi del tutto facoltative. In alcuni casi, tuttavia, possono essere consigliate, ad esempio quando i file di firme hanno nomi vaghi o quando potrebbe essere difficile identificare con chiarezza l'origine delle firme che causano il blocco di una richiesta.

##### 6.1.1 ETICHETTE DI SCADENZA

Se si desidera che le firme scadano dopo un certo periodo, in modo analogo alle etichette di sezione, è possibile usare un'"etichetta di scadenza" per specificare quando le firme devono cessare di essere valide. Le etichette di scadenza usano il formato `AAAA.MM.GG` (vedere l'esempio qui sotto).

```
# Sezione 1.
1.2.3.4/32 Deny Generic
2.3.4.5/32 Deny Generic
Expires: 2016.12.31
```

Le firme scadute non vengono mai innescate.

##### 6.1.2 ETICHETTE DI ORIGINE

Se si desidera specificare il paese di origine per alcune firme, è possibile farlo usando un'"etichetta di origine". Un'etichetta di origine accetta un codice "[ISO 3166-1 Alpha-2](https://it.wikipedia.org/wiki/ISO_3166-1_alpha-2)" corrispondente al paese di origine delle firme a cui si applica. Questi codici devono essere scritti in maiuscolo (le minuscole non verranno visualizzate correttamente). Quando viene usata un'etichetta di origine, essa viene aggiunta alla voce del campo di log "Motivo del blocco" per tutte le richieste bloccate a causa delle firme a cui l'etichetta si applica.

Se è installato il componente opzionale "flags CSS", quando si visualizzano i file di log tramite la pagina dei log del front-end, le informazioni aggiunte dalle etichette di origine vengono sostituite dalla bandiera del paese corrispondente. Questa informazione, sia in forma grezza sia come bandiera, è cliccabile e, quando viene cliccata, filtra le voci di log in base ad altre voci di log identificate in modo analogo (consentendo di fatto agli utenti che accedono alla pagina dei log di filtrare in base al paese di origine).

Nota: Tecnicamente, questa non è una forma di geolocalizzazione, poiché non comporta la ricerca di informazioni specifiche sugli IP in entrata, ma ci consente semplicemente di dichiarare esplicitamente un paese di origine per le richieste bloccate da firme specifiche. All'interno della stessa sezione di firme sono consentite più etichette di origine.

Esempio ipotetico:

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

Tutte le etichette possono essere usate insieme e sono tutte facoltative (vedere l'esempio qui sotto).

```
# Sezione Esempio.
1.2.3.4/32 Deny Generic
Origin: US
Tag: Sezione Esempio
Expires: 2016.12.31
```

##### 6.1.3 ETICHETTE DI DEFERENZA

Quando si installano e si utilizzano attivamente molti file di firme, le installazioni possono diventare piuttosto complesse e possono esserci firme che si sovrappongono. In questi casi, per evitare che più firme sovrapposte vengano innescate durante gli eventi di blocco, le etichette di deferenza possono essere usate per differire specifiche sezioni di firme nei casi in cui sia installato e attivamente utilizzato un altro specifico file di firme. Questo può essere utile quando alcune firme vengono aggiornate più frequentemente di altre, per differire le firme aggiornate meno di frequente a favore di quelle aggiornate più spesso.

Le etichette di deferenza si usano in modo simile agli altri tipi di etichette. Il valore dell'etichetta deve corrispondere a un file di firme installato e attivamente utilizzato a cui differire.

Esempio:

```
1.2.3.4/32 Deny Generic
Origin: AA
2.3.4.5/32 Deny Generic
Origin: BB
Defers to: preferred_signatures.dat
```

##### 6.1.4 ETICHETTE DI PROFILO

Le etichette del profilo forniscono un mezzo per visualizzare informazioni aggiuntive nella pagina di test IP e possono essere sfruttate da moduli e regole ausiliarie per comportamenti più complessi e processi decisionali ottimizzati.

Le etichette del profilo vengono utilizzate in modo simile ad altri tipi di etichette. I valori delle etichette del profilo possono essere utilizzati come condizione per moduli e regole ausiliarie. Le etichette del profilo possono fornire più valori separando tali valori con un punto e virgola. L'utente finale non vede mai i valori delle etichette del profilo.

Esempio:

```
1.2.3.4/32 Deny Generic
2.3.4.5/32 Deny Generic
Profile: Example;Just some generic stuff;Foo;Bar
Origin: BB
```

##### 6.1.5 INTERVALLI DI DATE PER SINGOLE FIRME

Le etichette di scadenza si applicano a un'intera sezione di firme. Per limitare una singola firma a un intervallo di date, aggiungere `from`, `until` o entrambi alla fine della riga della firma.

```
# Attiva dall'inizio del 1° gennaio 2027.
1.2.3.4/32 Deny Generic from 2027.01.01

# Attiva fino all'inizio del 1° febbraio 2027.
2.3.4.5/32 Deny Generic until 2027.02.01

# Attiva solo durante gennaio 2027.
4.5.6.7/32 Deny Generic from 2027.01.01 until 2027.02.01
```

- Le date devono usare il formato `AAAA.MM.GG` o `AAAA-MM-GG`.
- Una firma diventa attiva alle 00:00 della sua data `from` e smette di esserlo alle 00:00 della sua data `until` (la data `until` stessa non è inclusa). Il fuso orario è impostato dalla direttiva di configurazione `general➡timezone`.
- Quando si usano entrambi, `from` deve essere scritto prima di `until`. Nell'ordine inverso, `until` non viene riconosciuto come limite di data e rimane parte del valore di `[Param]`.
- A partire da CIDRAM v4.2.4, i limiti di data funzionano con o senza un valore `[Param]` (ad es., `1.2.3.4/32 Whitelist until 2027.02.01`). Nelle versioni precedenti vengono ignorati sulle firme senza un valore `[Param]`, quindi una firma `Whitelist` o `Greylist` con data è sempre attiva. Per tali versioni, aggiungere una parola qualsiasi come valore di `[Param]` (ad es., `1.2.3.4/32 Whitelist Temporary until 2027.02.01`).

Anche le regole ausiliarie supportano i limiti di data (vedere [date di inizio e di scadenza delle regole ausiliarie](#user-content-AUX_DATES)).

#### 6.2 YAML

##### 6.2.0 NOZIONI DI BASE DI YAML

Nei file di firme può essere usata una forma semplificata di markup YAML per definire comportamenti e impostazioni specifici per singole sezioni di firme. Questo può essere utile se si desidera che il valore delle direttive di configurazione differisca in base alle singole firme e sezioni di firme (ad esempio: se si desidera fornire un indirizzo e-mail per i ticket di supporto a tutti gli utenti bloccati da una particolare firma, ma non a quelli bloccati da altre firme; se si desidera che alcune firme specifiche inneschino un reindirizzamento di pagina; se si desidera contrassegnare una sezione di firme per l'uso con hCaptcha; se si desidera registrare i tentativi di accesso bloccati in file separati in base alle singole firme e/o sezioni di firme).

L'uso del markup YAML nei file di firme è del tutto facoltativo (cioè, lo si può usare se lo si desidera, ma non è obbligatorio) e può sfruttare la maggior parte (ma non tutte) delle direttive di configurazione.

Nota: L'implementazione del markup YAML in CIDRAM è molto semplice e molto limitata; è pensata per soddisfare i requisiti specifici di CIDRAM, mantenendo la familiarità del markup YAML, ma non segue né è conforme alle specifiche ufficiali (e quindi non si comporterà allo stesso modo di implementazioni più approfondite altrove, e potrebbe non essere adatta ad altri progetti).

In CIDRAM, i segmenti di markup YAML sono identificati dallo script da tre trattini ("---") e terminano, insieme alla sezione di firme che li contiene, con due interruzioni di riga. Un tipico segmento di markup YAML all'interno di una sezione di firme consiste in tre trattini su una riga subito dopo l'elenco dei CIDR ed eventuali etichette, seguiti da un elenco bidimensionale di coppie chiave-valore (prima dimensione: categorie di direttive di configurazione; seconda dimensione: direttive di configurazione) per le direttive di configurazione che devono essere modificate (e con quali valori) ogni volta che viene innescata una firma di tale sezione (vedere gli esempi qui sotto).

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

#### 6.3 AUSILIARIO

##### 6.3.0 IGNORARE LE SEZIONI DI FIRME

Se si desidera che CIDRAM ignori completamente alcune sezioni specifiche in uno qualsiasi dei file di firme, è possibile usare il file `ignore.dat` per specificare quali sezioni ignorare. Su una nuova riga, scrivere `Ignore`, seguito da uno spazio, seguito dal nome della sezione che CIDRAM deve ignorare (vedere l'esempio qui sotto).

```
Ignore Sezione 1
```

Lo stesso risultato si può ottenere usando l'interfaccia fornita dalla pagina "lista delle sezioni" del front-end di CIDRAM.

##### 6.3.1 REGOLE AUSILIARIE

Se ritieni che scrivere file di firme o moduli personalizzati sia troppo complicato, un'alternativa più semplice può essere usare l'interfaccia fornita dalla pagina "regole ausiliarie" del front-end di CIDRAM. Selezionando le opzioni appropriate e specificando i dettagli sui tipi specifici di richieste, è possibile istruire CIDRAM su come rispondere a tali richieste. Le "regole ausiliarie" vengono eseguite dopo che tutti i file di firme e i moduli hanno già terminato l'esecuzione.

###### 6.3.1.1 CONDIZIONI DELLE REGOLE AUSILIARIE

Ogni regola ausiliaria può controllare valori di una richiesta, come il suo indirizzo IP, l'agente utente, l'URI, il conteggio delle firme o il motivo del blocco. Per ogni condizione, scegliere un metodo di corrispondenza e inserire uno o più valori. Una condizione può anche essere invertita scegliendo la sua opzione "non è uguale a" (≠) invece della sua opzione "è uguale a" (=) (con altri metodi di corrispondenza, queste possono essere visualizzate come ≇ e ≅, oppure ≉ e ≈). Nei dati delle regole ausiliarie, sono elencate rispettivamente sotto `But not if matches` e `If matches`.

I metodi di corrispondenza disponibili sono:

- **Confronto diretto di stringhe** confronta direttamente il valore della condizione con il valore fornito. Sono supportati anche i confronti numerici quando il valore fornito inizia con `>`, `>=`, `<` o `<=` seguito da un numero. Alcuni esempi sono `>1000`, `>=100`, `<10` e `<=1`. I confronti diretti e numerici sono utili per valori come `SignatureCount` e `Infractions`.
- **Caratteri jolly in stile Windows** usano `*` per corrispondere a zero o più caratteri. Ad esempio, `Mozilla*Firefox*` corrisponde alle stringhe dell'agente utente che contengono sia l'identificatore Mozilla sia l'identificatore Firefox. La corrispondenza distingue tra maiuscole e minuscole e si applica all'intero valore. Questo metodo non usa `?` né altri caratteri jolly.
- **Espressioni regolari** usano pattern PHP/PCRE. Il pattern deve includere i delimitatori e può includere modificatori, ad esempio `/^Cloud service.*$/i`. I gruppi di cattura possono essere usati nel nome della regola o nel motivo dettagliato del blocco tramite riferimenti all'indietro come `\1`.
- **Rilevamento automatico** rileva la sintassi dell'espressione regolare quando il valore fornito ha la forma di un pattern delimitato valido. In caso contrario, usa i caratteri jolly in stile Windows se il valore contiene `*`, oppure il confronto diretto/numerico se non lo contiene. Usare questo metodo quando è probabile che i valori di una regola richiedano formati diversi, oppure selezionare esplicitamente un metodo quando è importante una corrispondenza prevedibile e non ambigua.

I campi di corrispondenza usano **Motivo del blocco** e **Motivo del blocco (dettagliato)** per diversi tipi di informazioni:

- **Motivo del blocco** è il motivo breve e cumulativo registrato nei log. Può includere il nome breve del motivo, dati di origine o del provider e dati sulla posizione delle firme. Ad esempio: `Cloud service ("UK-2 Limited", L19762:F0, [AE])`.
- **Motivo del blocco (dettagliato)** è il messaggio più lungo destinato a spiegare il blocco all'utente. Può contenere testo o HTML e può variare da una lingua o da una firma all'altra.

Ad esempio, per far corrispondere il prefisso `Cloud service` del motivo dettagliato, scegliere **Caratteri jolly in stile Windows** e inserire `Cloud service*`. Per far corrispondere il motivo breve solo per testo esatto, scegliere **Confronto diretto di stringhe** e inserire il motivo breve completo senza il `!` finale, perché l'interfaccia può aggiungere tale punteggiatura al di fuori del valore memorizzato del campo.

La logica di corrispondenza determina se una regola si attiva:

- **Qualsiasi** (`Any`) si attiva quando corrisponde almeno una condizione `If matches`. Le condizioni `But not if matches` escludono la regola.
- **Tutte** (`All`) richiede che ogni condizione `If matches` corrisponda e che nessuna condizione `But not if matches` corrisponda.

Una regola senza condizioni `If matches` e solo con condizioni `But not if matches` può anche funzionare come regola di esclusione con la logica **Tutte**: si attiva se nessuna delle condizioni escluse corrisponde.

Ad esempio, questi dati di regola ausiliaria corrispondono a una richiesta con un numero elevato di firme proveniente da un profilo non rigoroso e la bloccano:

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

La regola combina una condizione di profilo e una condizione numerica `>=3` sul conteggio delle firme. Poiché usa la logica **Tutte**, entrambe le condizioni devono corrispondere.

###### 6.3.1.2 <a name="AUX_DATES"></a>DATE DI INIZIO E DI SCADENZA DELLE REGOLE AUSILIARIE

A una regola ausiliaria si può facoltativamente assegnare una data di inizio, una data di scadenza o entrambe. Nella pagina delle regole ausiliarie, sono i campi che indicano quando la regola deve iniziare e quando deve scadere. Nei dati delle regole ausiliarie, si chiamano `From` ed `Expiry`:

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

Come per i limiti di data delle firme, il formato è `AAAA.MM.GG` o `AAAA-MM-GG`, e la regola è attiva dall'inizio della data `From` fino all'inizio della data `Expiry`.

*`Method` imposta il metodo di corrispondenza: `RegEx` per le espressioni regolari, `WinEx` per i caratteri jolly in stile Windows, oppure `Auto` per il rilevamento automatico. Se omesso, viene usato il confronto diretto di stringhe.*

###### 6.3.1.3 GRUPPI DI CATTURA E RIFERIMENTI ALL'INDIETRO

Il testo catturato da un'espressione regolare può essere inserito nel nome della regola (che diventa il motivo breve) e nel motivo dettagliato del blocco. Usare `\1` per il primo gruppo di cattura, `\2` per il secondo, e così via.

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

Per una richiesta con agente utente `Mozilla EvilBot/2.1`, il motivo breve è `Unwanted agent EvilBot` e il motivo dettagliato è `Requests from EvilBot (version 2.1) aren't permitted.`.

La condizione che fornisce il testo catturato dipende dalla logica di corrispondenza:

- **Qualsiasi** (`Any`): la prima condizione che corrisponde fornisce il testo catturato.
- **Tutte** (`All`): solo la condizione valutata per ultima fornisce il testo catturato. CIDRAM valuta le condizioni secondo un proprio ordine fisso, non secondo l'ordine in cui sono scritte nella regola (ad es., la query viene valutata prima del referrer, che viene valutato prima dell'agente utente). Se la condizione valutata per ultima non è un'espressione regolare con gruppi di cattura, i riferimenti all'indietro non vengono sostituiti.

Il testo catturato proviene dalla richiesta e può quindi essere scelto da chi la invia. A partire da CIDRAM v4.2.4, i caratteri speciali HTML nel testo catturato vengono sottoposti a escape (quindi nei log possono apparire come entità, ad esempio `&lt;`). Le versioni precedenti inseriscono il testo catturato così com'è, anche nella pagina mostrata agli utenti bloccati. In entrambi i casi, è meglio limitare i gruppi di cattura ai caratteri previsti (come `[0-9.]+`), anziché catturare qualsiasi cosa (come `.+`).

###### 6.3.1.4 <a name="AUX_EMAIL"></a>NOTIFICHE VIA E-MAIL

Una regola ausiliaria può inviarvi un'e-mail quando si attiva.

1. Installare il componente PHPMailer tramite la pagina degli aggiornamenti del front-end e compilarne le direttive di configurazione.
2. Compilare sia `general➡email_notification_address` sia `general➡email_notification_name`. Non viene generata alcuna notifica se uno dei due è vuoto.
3. Nella pagina delle regole ausiliarie, abilita per la regola l'opzione **Invia la notifica di innesco all'indirizzo e-mail configurato per le notifiche**. Nei dati delle regole ausiliarie, questo corrisponde a `Email: true`.
4. Mantieni abilitata la fase **Elabora la coda delle notifiche di innesco via e-mail** in `general➡stages`.

La direttiva `general➡email_notification_when` controlla quando vengono inviate le notifiche:

Valore | Comportamento
:--|:--
`Immediately` | Viene inviata un'e-mail per ogni richiesta che innesca una notifica.
`After24Hours` | Le notifiche vengono messe in coda e inviate raggruppate dalla prima richiesta elaborata almeno 24 ore dopo l'invio precedente.
`ManuallyOnly` | Le notifiche restano in coda finché non vengono innescate manualmente.

*Avvertenza: `Immediately` non ha alcun limite di frequenza. Una regola che corrisponde spesso può generare un volume molto elevato di e-mail. Usarlo solo per regole che si prevede corrispondano raramente.*

Ogni notifica include i dettagli della richiesta, compreso il suo indirizzo IP completo, anche quando la pseudonimizzazione degli indirizzi IP è abilitata.

**Innescare manualmente le notifiche in coda.** Le notifiche in coda possono essere inviate anche dal proprio script PHP, ad esempio tramite cron. Questo funziona sia con `After24Hours` sia con `ManuallyOnly`.

```PHP
<?php
require_once '/path/to/the/vault/directory/loader.php';
$CIDRAM = new \CIDRAM\CIDRAM\Core();
$CIDRAM->initialiseCache();
$CIDRAM->manuallyTrigger();
```

Prima di CIDRAM v4.2.4, `initialiseCache` deve essere chiamato prima di `manuallyTrigger` (le versioni successive lo fanno automaticamente). Se il file di configurazione o di cache non si trova nella posizione predefinita (ad esempio, quando si usa un file di configurazione separato per ogni dominio), passare i relativi percorsi al costruttore: `new \CIDRAM\CIDRAM\Core($ConfigurationPath, $CachePath)`.

Con `ManuallyOnly`, la coda viene scartata se passano sette giorni senza che vi venga aggiunta una nuova notifica, quindi pianificare l'esecuzione dello script con una frequenza maggiore (ad es., ogni giorno):

```
0 6 * * * php /path/to/your/send-notifications.php
```

###### 6.3.1.5 WEBHOOK

Un webhook è un URL a cui CIDRAM invia dati quando una regola si attiva, e può essere usato per notificare l'evento ad altro software. Nella pagina delle regole ausiliarie, usare **Aggiungi webhook**. Nei dati delle regole ausiliarie:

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

- CIDRAM invia una richiesta `POST` contenente informazioni sulla richiesta, come `ID`, `DateTime`, `IPAddr`, `UA`, `rURI`, `SignatureCount` e `WhyReason`.
- I segnaposto come `{IPAddr}` o `{UA}` nell'URL vengono sostituiti dai valori corrispondenti (codificati per URL).
- I webhook si applicano indipendentemente dal fatto che la richiesta sia bloccata o meno.
- La fase **Esegui webhook** deve essere abilitata in `general➡stages` (lo è per impostazione predefinita).
- I webhook vengono chiamati durante l'elaborazione della richiesta del visitatore, quindi un endpoint lento ritarda la risposta. Il timeout predefinito è impostato da `general➡default_timeout`.
- I dati inviati includono l'indirizzo IP completo del visitatore, anche quando la pseudonimizzazione degli indirizzi IP è abilitata. Inviarli solo a endpoint di cui ci si fida, preferibilmente tramite HTTPS, e tenere conto dei propri obblighi in materia di privacy.

Anche le sezioni di firme possono definire un webhook, tramite [YAML](#user-content-SECTION6):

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

`Params` aggiunge campi extra ai dati inviati, e i segnaposto nei loro valori vengono sostituiti dai valori corrispondenti. Richiede CIDRAM v4.2.4 o successivo (nelle versioni precedenti, il suo uso causa un errore irreversibile).

##### 6.3.2 SALVATAGGIO E ATTIVAZIONE DEI FILE DI FIRME PERSONALIZZATI

Per CIDRAM v2 e precedenti, nel vault troverai due file: `ipv4_custom.dat.RenameMe` e `ipv6_custom.dat.RenameMe`. Puoi salvare le firme personalizzate in questi file oppure, se preferisci, puoi creare nuovi file per le tue firme personalizzate, assegnando loro il nome desiderato. Per CIDRAM v2 e precedenti, i file di firme personalizzati devono essere salvati nella directory base del vault.

Per CIDRAM v3 e successive, non sono presenti file predefiniti per le firme personalizzate, ma è possibile creare nuovi file per le firme personalizzate, assegnando loro il nome desiderato. Per CIDRAM v3 e successive, i file di firme personalizzati devono essere salvati nella directory "signatures" dell'installazione di CIDRAM.

Per "attivare" i file di firme personalizzati, è necessario che siano citati dalle direttive di configurazione "ipv4" o "ipv6" del file di configurazione (a seconda che i file di firme personalizzati siano destinati alle firme IPv4 o IPv6).

Per CIDRAM v2 e precedenti, "ipv4" e "ipv6" si trovano nella categoria di configurazione "signatures".

Per CIDRAM v3 e successive, "ipv4" e "ipv6" si trovano nella categoria di configurazione "components".

#### 6.4 <a name="MODULE_BASICS"></a>NOZIONI DI BASE (PER MODULI)

I moduli possono essere utilizzati per estendere la funzionalità di CIDRAM, eseguire attività aggiuntive o elaborare una logica aggiuntiva.

Poiché i moduli sono scritti come file PHP, se hai familiarità con il codice di CIDRAM puoi strutturarli come preferisci e scrivere le firme dei moduli nel modo che ritieni più opportuno (entro i limiti di ciò che è possibile in PHP).

*Nota: Se non ti piace lavorare con il codice PHP, non è consigliabile scrivere i tuoi moduli.*

CIDRAM fornisce alcune funzionalità da usare nei moduli, che dovrebbero rendere più semplice e agevole scriverli. Le informazioni su tali funzionalità sono descritte di seguito.

#### 6.5 FUNZIONALITÀ DEL MODULO

##### 6.5.0 "$this->trigger"

Le firme dei moduli sono scritte tipicamente con `$this->trigger`. Nella maggior parte dei casi, questo metodo sarà più importante di qualsiasi altro ai fini della scrittura di moduli.

`$this->trigger` accetta 4 parametri: `$Condition`, `$ReasonShort`, `$ReasonLong` (opzionale) e `$DefineOptions` (opzionale).

La veridicità di `$Condition` viene valutata e, se è true, la firma viene "innescata". Se è false, la firma *non* viene "innescata". `$Condition` contiene tipicamente codice PHP per valutare una condizione che dovrebbe causare il blocco di una richiesta.

`$ReasonShort` viene citato nel campo "Motivo del blocco" quando la firma viene "innescata".

`$ReasonLong` è un messaggio facoltativo da mostrare all'utente/cliente quando viene bloccato, per spiegare perché è stato bloccato. Quando omesso, viene usato il messaggio standard "Accesso negato".

`$DefineOptions` è un array facoltativo contenente coppie chiave/valore, usato per definire opzioni di configurazione specifiche dell'istanza della richiesta. Le opzioni di configurazione verranno applicate quando la firma viene "innescata".

`$this->trigger` restituisce true quando la firma viene "innescata" e false in caso contrario.

##### 6.5.1 "$this->bypass"

I bypass delle firme vengono scritti tipicamente con `$this->bypass`.

`$this->bypass` accetta 3 parametri: `$Condition`, `$ReasonShort` e `$DefineOptions` (opzionale).

La veridicità di `$Condition` viene valutata e, se è true, il bypass viene "innescato". Se è false, il bypass *non* viene "innescato". `$Condition` contiene tipicamente codice PHP per valutare una condizione che *non* dovrebbe causare il blocco di una richiesta.

`$ReasonShort` viene citato nel campo "Motivo del blocco" quando il bypass viene "innescato".

`$DefineOptions` è un array facoltativo contenente coppie chiave/valore, usato per definire opzioni di configurazione specifiche dell'istanza della richiesta. Le opzioni di configurazione verranno applicate quando il bypass viene "innescato".

`$this->bypass` restituisce true quando il bypass viene "innescato" e false in caso contrario.

##### 6.5.2 "$this->dnsReverse"

Questo può essere usato per recuperare il nome host di un indirizzo IP. Se vuoi creare un modulo per bloccare i nomi host, questo metodo potrebbe esserti utile.

Esempio:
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

#### 6.6 VARIABILI DEL MODULO

I moduli vengono eseguiti all'interno del proprio ambito e qualsiasi variabile definita da un modulo non sarà accessibile ad altri moduli o allo script principale, a meno che non sia memorizzata nell'array `$CIDRAM` (tutto il resto viene svuotato al termine dell'esecuzione del modulo).

Di seguito sono elencate alcune variabili comuni che potrebbero essere utili per il tuo modulo:

Variabile | Descrizione
----|----
`$this->BlockInfo['DateTime']` | La data e l'ora correnti.
`$this->BlockInfo['IPAddr']` | L'indirizzo IP per la richiesta corrente.
`$this->BlockInfo['IPAddrResolved']` | Se l'indirizzo IP per la richiesta corrente è un indirizzo 6to4, Teredo, o ISATAP, tale indirizzo viene risolto nel suo equivalente IPv4. In caso contrario, l'indirizzo IP per la richiesta corrente.
`$this->BlockInfo['ScriptIdent']` | Versione di CIDRAM.
`$this->BlockInfo['Query']` | La query per la richiesta corrente.
`$this->BlockInfo['Referrer']` | Il referrer per la richiesta corrente (se esiste).
`$this->BlockInfo['UA']` | L'agente utente (user agent) per la richiesta corrente.
`$this->BlockInfo['UALC']` | L'agente utente (user agent) per la richiesta corrente (in minuscolo).
`$this->BlockInfo['ReasonMessage']` | Il messaggio visualizzato all'utente/cliente per la richiesta corrente, se bloccato.
`$this->BlockInfo['SignatureCount']` | Il numero di firme innescate per la richiesta corrente.
`$this->BlockInfo['Signatures']` | Informazioni di riferimento per eventuali firme innescate per la richiesta corrente.
`$this->BlockInfo['WhyReason']` | Informazioni di riferimento per eventuali firme innescate per la richiesta corrente.
`$this->BlockInfo['Request_Method']` | Il metodo di richiesta per la richiesta corrente.
`$this->BlockInfo['Protocol']` | Il protocollo per la richiesta corrente.

#### 6.7 <a name="REPORTING"></a>RAPPORTI

I moduli possono segnalare indirizzi IP e possono registrare "gestori di rapporti" per decidere cosa accade a tali rapporti (ad es., inviarli a un servizio esterno).

##### 6.7.0 INVIARE UN RAPPORTO

`$this->Reporter->report` accetta 3 parametri: `$Categories` (un intero o un array di interi), `$Comments` (una stringa o un array di stringhe) e `$IP` (l'indirizzo IP segnalato). I numeri di categoria seguono le [categorie di segnalazione di AbuseIPDB](https://www.abuseipdb.com/categories).

I rapporti relativi allo stesso indirizzo IP vengono combinati durante una richiesta.

##### 6.7.1 REGISTRARE UN GESTORE DI RAPPORTI

`$this->Reporter->addHandler` accetta un callable, che riceve 2 parametri:

- `array $Report`, contenente `Categories` (un array di numeri di categoria), `Comments` (una singola stringa, che inizia con `Automated report` seguito da data e ora) e `IP`.
- `string $DateTime`, l'ora del rapporto in formato ISO 8601.

Questo modulo di esempio blocca le richieste per un file particolare, le segnala e scrive ogni rapporto in un file:

```PHP
<?php
$this->Reporter->addHandler(function (array $Report, string $DateTime) {
    \file_put_contents($this->Vault . 'my-reports.log', $Report['IP'] . ' ' . $Report['Comments'] . "\n", \FILE_APPEND);
});

if ($this->trigger(\strpos($this->BlockInfo['rURI'], '/secret.sql') !== false, 'Probe')) {
    $this->Reporter->report([15, 21], ['Probe for SQL dumps detected.'], $this->BlockInfo['IPAddr']);
}
```

##### 6.7.2 QUANDO VENGONO CHIAMATI I GESTORI

I gestori vengono chiamati una volta per ogni indirizzo IP segnalato, dopo che i moduli e le regole ausiliarie hanno terminato l'esecuzione. Da notare:

- Un rapporto viene passato ai gestori solo se ha almeno una categoria e almeno un commento.
- Nessun gestore viene chiamato per le richieste in whitelist, quando una regola ausiliaria sopprime i rapporti o quando la fase **Esegui rapporti** è disabilitata.
- Quando non è registrato alcun gestore, i rapporti non vengono inviati da nessuna parte. Se `logging➡report_log` è impostato, i rapporti con commenti vengono comunque registrati (contrassegnati come non riusciti).

#### 6.8 <a name="READING_IP_TRACKING"></a>LEGGERE I DATI DI TRACCIAMENTO IP DA ALTRO CODICE PHP

Altro codice PHP può leggere i dati di tracciamento IP di CIDRAM tramite la sua cache (CIDRAM v4+):

```PHP
<?php
require_once '/path/to/the/vault/directory/loader.php';
$CIDRAM = new \CIDRAM\CIDRAM\Core();
$CIDRAM->initialiseCache();

// Il numero di infrazioni per un indirizzo IP, oppure false se non è tracciato.
$Infractions = $CIDRAM->Cache->getEntry('Tracking-192.0.2.1');

// Tutti gli indirizzi IP tracciati.
$Entries = $CIDRAM->Cache->getAllEntriesWhere('~^Tracking-(?!.*-MinimumTime$)(.+)$~', '\1');
foreach ($Entries as $IPAddr => $Entry) {
    echo $IPAddr . ': ' . $Entry['Data'] . ' infractions, expires ' . date('c', $Entry['Time']) . "\n";
}
```

Un indirizzo IP viene bandito quando il suo numero di infrazioni raggiunge `signatures➡infraction_limit`. Se il file di configurazione o di cache non si trova nella posizione predefinita, passare i relativi percorsi al costruttore, come descritto per le [notifiche via e-mail](#user-content-AUX_EMAIL).

---


### 7. <a name="SECTION7"></a>PROBLEMI DI COMPATIBILITÀ NOTI

I seguenti pacchetti e prodotti sono stati trovati incompatibili con CIDRAM:
- __[Endurance Page Cache](https://github.com/CIDRAM/CIDRAM/issues/52)__
- __[Mix.com](https://github.com/CIDRAM/CIDRAM/issues/80)__

I moduli sono stati resi disponibili per garantire che i seguenti pacchetti e prodotti siano compatibili con CIDRAM:
- __[BunnyCDN](https://github.com/CIDRAM/CIDRAM/issues/56)__
- __[Quic cloud](https://wordpress.org/support/topic/quic-dot-cloud-requires-all-ips-allowed/)__

*Guarda anche: [Grafici di Compatibilità](https://maikuolan.github.io/Compatibility-Charts/).*

---


### 8. <a name="SECTION8"></a>DOMANDE FREQUENTI (FAQ)

- [CIDRAM può bloccare interi paesi?](#user-content-BLOCK_ENTIRE_COUNTRIES)
- [Con quale frequenza vengono aggiornate le firme?](#user-content-SIGNATURE_UPDATE_FREQUENCY)
- [Ho riscontrato un problema utilizzando CIDRAM e non so cosa fare! Aiutami!](#user-content-ENCOUNTERED_PROBLEM_WHAT_TO_DO)
- [CIDRAM mi ha bloccato l'accesso a un sito web che voglio visitare! Aiutami!](#user-content-BLOCKED_WHAT_TO_DO)
- [Mi sono bloccato da solo, o sono rimasto escluso dalla mia installazione di CIDRAM! Come posso recuperare l'accesso?](#user-content-RECOVERY)
- [Voglio usare CIDRAM v2~v4 con una versione di PHP precedente alla 7.2; puoi aiutarmi?](#user-content-MINIMUM_PHP_VERSION_V3)
- [Posso utilizzare un'installazione singola di CIDRAM per proteggere più domini?](#user-content-PROTECT_MULTIPLE_DOMAINS)
- [Non voglio installarlo e configurarlo da solo; posso pagarti perché lo faccia per me?](#user-content-PAY_YOU_TO_DO_IT)
- [Posso assumere te o uno degli sviluppatori di questo progetto per lavori privati?](#user-content-HIRE_FOR_PRIVATE_WORK)
- [Ho bisogno di modifiche specialistiche, personalizzazioni, ecc. Puoi aiutarmi?](#user-content-SPECIALIST_MODIFICATIONS)
- [Sono uno sviluppatore, un designer di siti web o un programmatore. Posso accettare o offrire lavori relativi a questo progetto?](#user-content-ACCEPT_OR_OFFER_WORK)
- [Voglio contribuire al progetto. Posso farlo?](#user-content-WANT_TO_CONTRIBUTE)
- [Posso usare cron per aggiornare automaticamente?](#user-content-CRON_TO_UPDATE_AUTOMATICALLY)
- [Cosa sono le "infrazioni"?](#user-content-WHAT_ARE_INFRACTIONS)
- [CIDRAM può bloccare i nomi host?](#user-content-BLOCK_HOSTNAMES)
- [Cosa posso usare per "default_dns"?](#user-content-WHAT_CAN_I_USE_FOR_DEFAULT_DNS)
- [Posso usare CIDRAM per proteggere cose diverse dai siti web (per esempio, server di posta elettronica, FTP, SSH, IRC, ecc.)?](#user-content-PROTECT_OTHER_THINGS)
- [Avrò problemi se utilizzo CIDRAM contemporaneamente all'utilizzo di CDN o servizi di cache?](#user-content-CDN_CACHING_PROBLEMS)
- [CIDRAM proteggerà il mio sito web dagli attacchi DDoS?](#user-content-DDOS_ATTACKS)
- [Quando attivo o disattivo moduli o file di firme tramite la pagina degli aggiornamenti, questi vengono ordinati in ordine alfanumerico nella configurazione. Posso cambiare il modo in cui vengono ordinati?](#user-content-CHANGE_COMPONENT_SORT_ORDER)
- [Che cos'è un "DSN PDO"? Come posso usare PDO con CIDRAM?](#user-content-HOW_TO_USE_PDO)
- [CIDRAM sta bloccando i miei cronjob; come posso risolvere il problema?](#user-content-BLOCK_CRON)
- [Cosa significano "entro il limite di firme" e "contrassegnata per l'uso" per i CAPTCHA?](#user-content-SIGNATURE_LIMIT_AND_MARKED)

#### <a name="BLOCK_ENTIRE_COUNTRIES"></a>CIDRAM può bloccare interi paesi?

Sì. Il modo più semplice per farlo sarebbe installare il modulo BGPView o il modulo IP-API e configurarlo in base alle proprie esigenze.

#### <a name="SIGNATURE_UPDATE_FREQUENCY"></a>Con quale frequenza vengono aggiornate le firme?

La frequenza di aggiornamento varia a seconda dei file di firme in questione. In genere tutti i manutentori dei file di firme per CIDRAM cercano di mantenere le proprie firme il più aggiornate possibile, ma poiché tutti noi abbiamo altri impegni e una vita al di fuori del progetto, e poiché nessuno di noi è retribuito per il proprio lavoro nel progetto, non è possibile garantire un calendario di aggiornamento preciso. In genere, le firme vengono aggiornate ogni volta che c'è abbastanza tempo per farlo, e i manutentori cercano generalmente di dare la priorità in base alla necessità e alla frequenza con cui si verificano cambiamenti negli intervalli. L'aiuto è sempre gradito, se sei disposto a offrirlo.

#### <a name="ENCOUNTERED_PROBLEM_WHAT_TO_DO"></a>Ho riscontrato un problema utilizzando CIDRAM e non so cosa fare! Aiutami!

- Stai utilizzando la versione più recente del software? Stai utilizzando le ultime versioni dei file di firme? Se la risposta a una di queste due domande è no, prova prima ad aggiornare tutto e verifica se il problema persiste. Se persiste, continua a leggere.
- Hai consultato tutta la documentazione? In caso contrario, ti preghiamo di farlo. Se il problema non può essere risolto utilizzando la documentazione, continua a leggere.
- Hai controllato la **[pagina delle issue](https://github.com/CIDRAM/CIDRAM/issues)** per vedere se il problema è già stato segnalato? Se è già stato segnalato, verifica se sono stati forniti suggerimenti, idee e/o soluzioni, e seguili se necessario per cercare di risolvere il problema.
- Se il problema persiste, chiedi aiuto creando una nuova issue nella pagina delle issue.

#### <a name="BLOCKED_WHAT_TO_DO"></a>CIDRAM mi ha bloccato l'accesso a un sito web che voglio visitare! Aiutami!

CIDRAM fornisce ai proprietari di siti web un mezzo per bloccare il traffico indesiderato, ma spetta ai proprietari dei siti web decidere autonomamente come vogliono usare CIDRAM. Nel caso di falsi positivi relativi ai file di firme normalmente inclusi con CIDRAM, è possibile apportare correzioni; ma per essere sbloccato da siti web specifici, dovrai contattare i proprietari dei siti web in questione. Quando vengono apportate correzioni, questi dovranno, come minimo, aggiornare i propri file di firme e/o la propria installazione; in altri casi (ad esempio, quando hanno modificato la propria installazione, creato firme personalizzate, ecc.), la responsabilità di risolvere il problema è interamente loro, poiché è al di fuori del nostro controllo.

#### <a name="RECOVERY"></a>Mi sono bloccato da solo, o sono rimasto escluso dalla mia installazione di CIDRAM! Come posso recuperare l'accesso?

*Questa voce è destinata ai proprietari di siti web e agli amministratori. Se sei un visitatore a cui è stato bloccato l'accesso al sito web di qualcun altro, consulta invece [la voce qui sopra](#user-content-BLOCKED_WHAT_TO_DO).*

Scegli la situazione che descrive meglio la tua.

__Sono bloccato dal mio sito web, ma riesco ancora ad accedere al front-end.__ Il punto di ingresso del front-end normalmente non è protetto (vedi la sezione 4.1), quindi di solito puoi ancora effettuare l'accesso.
- Usa la pagina "Test di IP" per testare il tuo indirizzo IP. Il campo "Motivo del blocco" ti dirà perché viene bloccato.
- Se il tuo indirizzo IP è stato bandito a causa di infrazioni, apri la pagina "Tracciamento IP" e revoca la sua voce (vedi anche [Cosa sono le "infrazioni"?](#user-content-WHAT_ARE_INFRACTIONS)).
- Altrimenti, nella pagina "Regole ausiliarie" crea una regola che usi l'azione "inserire nella lista bianca la richiesta", con una condizione per il tuo indirizzo IP.

__Sono bloccato e non riesco ad accedere al front-end.__
- Prova ad accedere al front-end da un altro indirizzo IP (ad es., tramite dati mobili o un'altra rete), poi continua come sopra. Tieni presente che anche una VPN potrebbe essere bloccata.
- In alternativa, puoi inserire il tuo indirizzo IP in lista bianca modificando direttamente dei file. Crea nella directory "signatures" un nuovo file di firme personalizzato contenente una riga come `203.0.113.45/32 Whitelist` (con il tuo indirizzo IP; per IPv6, usa `/128`), e citalo nella direttiva `ipv4` (o `ipv6`) della categoria `components` del tuo file di configurazione (vedi la sezione 6.3.2).

__Sono escluso dal front-end a causa di troppi tentativi di accesso falliti__ ("Numero massimo di tentativi di accesso superato"). Dopo `frontend➡max_login_attempts` tentativi falliti (predefinito = 5), CIDRAM rifiuta ulteriori tentativi di accesso da quell'indirizzo IP per almeno un giorno (più a lungo se hai impostato `max_login_attempts` a un valore superiore a quello predefinito).
- Puoi attendere, oppure accedere da un altro indirizzo IP.
- In alternativa, svuota la cache. Se usi la cache su file singolo (flatfile; il valore predefinito quando non viene usata un'altra cache), elimina il file `cache.dat` dal tuo vault. Questo scarta anche altri dati in cache (ad es., statistiche e tracciamento IP), senza conseguenze sul funzionamento. Se usi APCu, Memcached, Redis o PDO, elimina dalla cache interessata, in base alla tua configurazione, le voci che iniziano con il valore di `supplementary_cache_options➡prefix` (predefinito = `CIDRAM_`), oppure svuota quella cache.

__Ho dimenticato la password del front-end.__ Gli account del front-end sono memorizzati nel tuo file di configurazione, come voci chiamate `user.` seguito dal nome utente, ciascuna contenente un hash della password e un valore di permessi (`1` significa accesso completo). Per sostituire una password, genera un nuovo hash (ad es., con il comando qui sotto) e sostituisci il valore di `password` nella voce con il risultato. Cambiala di nuovo il prima possibile con qualcosa che conosci solo tu, e non lasciare la password predefinita.

```
php -r 'echo password_hash("la-tua-nuova-password", PASSWORD_DEFAULT), "\n";'
```

__Il mio file di configurazione manca, è danneggiato o è stato sovrascritto (ad es., da un aggiornamento).__
- CIDRAM continua a funzionare con i valori predefiniti di `defaults.yml`, ma le tue personalizzazioni non verranno applicate e nessuno potrà accedere al front-end: per motivi di sicurezza, l'accesso predefinito `admin`/`password` non è incluso in `defaults.yml`.
- Se hai un backup (ad es., uno esportato dalla pagina "Backup"), ripristinalo. Altrimenti, crea nel tuo vault un nuovo `config.yml` contenente solo una voce di account, come qui sotto (sostituendo l'hash con il tuo), poi accedi e riconfigura secondo necessità:

```YAML
user.admin:
 password: "$2y$10$..."
 permissions: 1
```

- Se `defaults.yml` stesso manca o non è leggibile, CIDRAM smette completamente di funzionare e mostra "[CIDRAM] Can't read the defaults file! Can't continue until this is resolved." (solo in inglese). Ripristina `defaults.yml` da una copia nuova della stessa versione del pacchetto.
- Per evitare questa situazione, esporta un backup della tua configurazione prima di aggiornare o di apportare modifiche importanti.

__Testare dalla riga di comando.__ Se non puoi usare il front-end, puoi comunque verificare se un indirizzo IP è bloccato usando la modalità CLI. Crea uno script con il seguente contenuto, eseguilo dal tuo terminale (ad es., `php /path/to/script.php`) e inserisci `test` seguito dall'indirizzo IP (alla modalità CLI non si può accedere tramite un server web).

```PHP
<?php
require_once '/path/to/the/vault/directory/loader.php';
(new \CIDRAM\CIDRAM\FrontEnd())->cli();
```

__Come ultima risorsa__, puoi rimuovere o commentare temporaneamente il tuo punto di ingresso protettivo (ad es., la voce `auto_prepend_file`, o il codice che chiama il metodo "protect") per impedire a CIDRAM di bloccare qualsiasi cosa mentre risolvi il problema. Il tuo sito web resterà privo di protezione finché non lo ripristini.

Se la tua situazione non è trattata qui, o se hai bisogno di ulteriori chiarimenti, crea una nuova issue nella **[pagina delle issue](https://github.com/CIDRAM/CIDRAM/issues)**.
#### <a name="MINIMUM_PHP_VERSION_V3"></a>Voglio usare CIDRAM v2~v4 con una versione di PHP precedente alla 7.2; puoi aiutarmi?

No. PHP≥7.2 è un requisito minimo per CIDRAM v2~v4.

*Guarda anche: [Grafici di Compatibilità](https://maikuolan.github.io/Compatibility-Charts/).*

#### <a name="PROTECT_MULTIPLE_DOMAINS"></a>Posso utilizzare un'installazione singola di CIDRAM per proteggere più domini?

Sì. Le installazioni di CIDRAM non sono legate per natura a domini specifici e possono quindi essere utilizzate per proteggere più domini. In genere, chiamiamo "installazioni a dominio singolo" le installazioni di CIDRAM che proteggono un solo dominio e "installazioni multidominio" quelle che proteggono più domini e/o sottodomini. Se utilizzi un'installazione multidominio e hai bisogno di usare insiemi diversi di file di firme per domini diversi, oppure hai bisogno che CIDRAM sia configurato in modo diverso per domini diversi, è possibile farlo. Dopo aver caricato il file di configurazione (`config.yml`), CIDRAM verifica l'esistenza di un "file di sovrascrittura della configurazione" specifico per il dominio (o sottodominio) richiesto (`il-dominio-richiesto.tld.config.yml`) e, se ne trova uno, i valori di configurazione da esso definiti verranno utilizzati per l'istanza di esecuzione al posto dei valori di configurazione definiti dal file di configurazione. I file di sovrascrittura della configurazione sono identici al file di configurazione e, a tua discrezione, possono contenere l'insieme di tutte le direttive di configurazione disponibili in CIDRAM, oppure soltanto la piccola parte che differisce dai valori normalmente definiti dal file di configurazione. I file di sovrascrittura della configurazione sono denominati in base al dominio a cui sono destinati (quindi, ad esempio, se hai bisogno di un file di sovrascrittura della configurazione per il dominio `https://www.some-domain.tld/`, questo deve essere denominato `some-domain.tld.config.yml` e collocato nel vault accanto al file di configurazione `config.yml`). Il nome di dominio per l'istanza di esecuzione è derivato dall'intestazione `HTTP_HOST` della richiesta; "www" viene ignorato.

#### <a name="PAY_YOU_TO_DO_IT"></a>Non voglio installarlo e configurarlo da solo; posso pagarti perché lo faccia per me?

Forse. Viene valutato caso per caso. Dicci di cosa hai bisogno e cosa offri, e ti diremo se possiamo aiutarti.

#### <a name="HIRE_FOR_PRIVATE_WORK"></a>Posso assumere te o uno degli sviluppatori di questo progetto per lavori privati?

*Vedi la risposta precedente.*

#### <a name="SPECIALIST_MODIFICATIONS"></a>Ho bisogno di modifiche specialistiche, personalizzazioni, ecc. Puoi aiutarmi?

*Vedi la risposta precedente.*

#### <a name="ACCEPT_OR_OFFER_WORK"></a>Sono uno sviluppatore, un designer di siti web o un programmatore. Posso accettare o offrire lavori relativi a questo progetto?

Sì. La nostra licenza non lo vieta.

#### <a name="WANT_TO_CONTRIBUTE"></a>Voglio contribuire al progetto. Posso farlo?

Sì. I contributi al progetto sono molto graditi. Per ulteriori informazioni, vedere "CONTRIBUTING.md".

#### <a name="CRON_TO_UPDATE_AUTOMATICALLY"></a>Posso usare cron per aggiornare automaticamente?

Sì. Nel front-end è integrata un'API per interagire con la pagina degli aggiornamenti tramite script esterni. È disponibile uno script separato, "[Cronable](https://github.com/Maikuolan/Cronable)", che può essere utilizzato dal tuo gestore cron o dal tuo scheduler cron per aggiornare automaticamente questo e altri pacchetti supportati (questo script fornisce la propria documentazione).

#### <a name="WHAT_ARE_INFRACTIONS"></a>Cosa sono le "infrazioni"?

"Conteggio delle firme" e "infrazioni" si riferiscono entrambi alla gravità e al numero di firme innescate durante una particolare richiesta, a causa di file di firme, moduli, regole ausiliarie o altro; ma mentre il "conteggio delle firme" non persiste oltre quella particolare richiesta, le "infrazioni" possono persistere su un numero qualsiasi di richieste, per il tempo determinato dalla direttiva `default_tracktime`.

Ciò fornisce un meccanismo per garantire che le richieste provenienti da fonti potenzialmente pericolose possano essere bloccate nelle richieste successive provenienti dalla stessa fonte, quando questa è già stata bloccata durante una richiesta precedente a causa di un numero sufficiente di infrazioni.

#### <a name="BLOCK_HOSTNAMES"></a>CIDRAM può bloccare i nomi host?

Sì. Ciò può essere ottenuto creando una regola ausiliaria o un modulo personalizzato.

![Una regola ausiliaria per bloccare i nomi host](https://raw.githubusercontent.com/CIDRAM/Docs/master/assets/auxrule_block_hostname.png)

#### <a name="WHAT_CAN_I_USE_FOR_DEFAULT_DNS"></a>Cosa posso usare per "default_dns"?

Se stai cercando suggerimenti, [public-dns.info](https://public-dns.info/) e [OpenNIC](https://servers.opennic.org/) forniscono elenchi di server DNS pubblici noti. In alternativa, consulta la tabella seguente:

IP | Operatore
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

*Nota: Non faccio alcuna dichiarazione né offro alcuna garanzia riguardo alle pratiche di privacy, alla sicurezza, all'efficacia o all'affidabilità di alcun servizio DNS, elencato o meno. Fai le tue ricerche prima di prendere decisioni su di essi.*

#### <a name="PROTECT_OTHER_THINGS"></a>Posso usare CIDRAM per proteggere cose diverse dai siti web (per esempio, server di posta elettronica, FTP, SSH, IRC, ecc.)?

Legalmente è possibile, ma non è consigliato, per ragioni tecniche e pratiche. La nostra licenza non limita le tecnologie in cui CIDRAM può essere implementato, ma CIDRAM è un WAF (Web Application Firewall) ed è sempre stato concepito per proteggere i siti web. Poiché non è stato progettato pensando ad altre tecnologie, è improbabile che sia efficace o fornisca una protezione affidabile per queste ultime, la sua implementazione rischia di essere difficile e il rischio di falsi positivi e di rilevamenti mancati è molto alto.

#### <a name="CDN_CACHING_PROBLEMS"></a>Avrò problemi se utilizzo CIDRAM contemporaneamente all'utilizzo di CDN o servizi di cache?

Forse. Dipende dalla natura del servizio in questione e da come lo stai usando. In genere, se memorizzi nella cache solo risorse statiche (immagini, CSS, ecc.; tutto ciò che generalmente non cambia nel tempo), non dovrebbero esserci problemi. Tuttavia, potrebbero verificarsi problemi se memorizzi nella cache dati che altrimenti verrebbero generati dinamicamente su richiesta, o se memorizzi nella cache i risultati di richieste POST (questo renderebbe essenzialmente statici il tuo sito web e il suo ambiente, e CIDRAM difficilmente fornirebbe un beneficio significativo in un ambiente obbligatoriamente statico). Potrebbero inoltre esserci requisiti di configurazione specifici per CIDRAM, in base al servizio CDN o di cache che stai utilizzando (dovrai assicurarti che CIDRAM sia configurato correttamente per lo specifico servizio CDN o di cache che stai utilizzando). Una configurazione scorretta di CIDRAM può causare falsi positivi e rilevamenti mancati significativi.

#### <a name="DDOS_ATTACKS"></a>CIDRAM proteggerà il mio sito web dagli attacchi DDoS?

Risposta breve: No.

Risposta leggermente più lunga: CIDRAM aiuterà a ridurre l'impatto che il traffico indesiderato può avere sul tuo sito web (riducendo così i suoi costi di larghezza di banda), a ridurre l'impatto che può avere sul tuo hardware (ad esempio, la capacità del tuo server di elaborare e servire richieste), e può aiutare a ridurre vari altri potenziali effetti negativi associati al traffico indesiderato. Tuttavia, ci sono due cose importanti da tenere a mente per comprendere questa domanda.

In primo luogo, CIDRAM è un pacchetto PHP e pertanto opera sulla macchina in cui è installato PHP. Ciò significa che CIDRAM può vedere e bloccare una richiesta solo *dopo* che il server l'ha già ricevuta. In secondo luogo, un'efficace mitigazione DDoS dovrebbe filtrare le richieste *prima* che raggiungano il server bersaglio dell'attacco. Idealmente, gli attacchi DDoS dovrebbero essere rilevati e mitigati da soluzioni in grado di scartare o reindirizzare il traffico associato agli attacchi, prima che raggiunga in primo luogo il server di destinazione.

Ciò può essere implementato utilizzando soluzioni hardware dedicate on-premise e/o soluzioni basate su cloud, come servizi dedicati di mitigazione DDoS, l'instradamento del DNS di un dominio attraverso reti resistenti agli attacchi DDoS, il filtraggio basato su cloud, o una combinazione di questi. In ogni caso, questo argomento è troppo complesso per essere spiegato a fondo in un paio di paragrafi, quindi consiglio di approfondire se è un argomento che ti interessa. Quando la vera natura degli attacchi DDoS è ben compresa, questa risposta risulta più sensata.

#### <a name="CHANGE_COMPONENT_SORT_ORDER"></a>Quando attivo o disattivo moduli o file di firme tramite la pagina degli aggiornamenti, questi vengono ordinati in ordine alfanumerico nella configurazione. Posso cambiare il modo in cui vengono ordinati?

Sì. Se hai bisogno di forzare l'esecuzione di alcuni file in un ordine specifico, puoi aggiungere dei dati arbitrari prima dei loro nomi nella direttiva di configurazione in cui sono elencati, separati da due punti. Quando la pagina degli aggiornamenti riordina i file, questi dati arbitrari aggiunti influenzeranno l'ordinamento, facendo sì che vengano eseguiti nell'ordine desiderato, senza dover rinominare nessuno di essi.

Ad esempio, data una direttiva di configurazione con i file elencati come segue:

```YAML
modules: |
 file1.php
 file2.php
 file3.php
 file4.php
 file5.php
```

Se vuoi che `file3.php` venga eseguito per primo, puoi aggiungere qualcosa come `aaa:` prima del nome del file:

```YAML
modules: |
 file1.php
 file2.php
 aaa:file3.php
 file4.php
 file5.php
```

Poi, se viene attivato un nuovo file, `file6.php`, quando la pagina degli aggiornamenti li riordina tutti, il risultato dovrebbe essere il seguente:

```YAML
modules: |
 aaa:file3.php
 file1.php
 file2.php
 file4.php
 file5.php
 file6.php
```

Lo stesso vale quando un file viene disattivato. Viceversa, se vuoi che un file venga eseguito per ultimo, puoi aggiungere qualcosa come `zzz:` prima del suo nome. In ogni caso, non dovrai rinominare il file in questione.

#### <a name="HOW_TO_USE_PDO"></a>Che cos'è un "DSN PDO"? Come posso usare PDO con CIDRAM?

"PDO" è l'acronimo di "[PHP Data Objects](https://www.php.net/manual/en/intro.pdo.php)" (oggetti dati PHP). Fornisce a PHP un'interfaccia per connettersi ad alcuni sistemi di database comunemente utilizzati da varie applicazioni PHP.

"DSN" è l'acronimo di "[data source name](https://it.wikipedia.org/wiki/Database_Source_Name)" (nome dell'origine dati). Il "PDO DSN" indica a PDO come connettersi a un database.

CIDRAM offre la possibilità di utilizzare PDO per la memorizzazione nella cache. Affinché ciò funzioni correttamente, dovrai configurare CIDRAM di conseguenza abilitando PDO, creare un nuovo database da utilizzare per CIDRAM (se non ne hai già in mente uno) e creare una nuova tabella nel database in base alla struttura descritta di seguito.

Quando la connessione al database riesce ma la tabella necessaria non esiste, CIDRAM tenterà di crearla automaticamente. Tuttavia, questo comportamento non è stato ampiamente testato e il suo funzionamento non può essere garantito.

Questo, ovviamente, si applica solo se vuoi che CIDRAM utilizzi PDO. Se la cache su file flat (la configurazione predefinita) o una qualsiasi delle altre opzioni di cache fornite è sufficiente per te, non dovrai creare database, tabelle e così via.

La struttura descritta di seguito utilizza "cidram" come nome del database, ma puoi usare il nome che preferisci, purché lo stesso nome venga riportato nella configurazione del DSN.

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

La direttiva di configurazione `pdo_dsn` di CIDRAM deve essere impostata come descritto di seguito.

```
A seconda del driver del database utilizzato...
├─4d (Avvertimento: Sperimentale, non testato, non raccomandato!)
│ │
│ │         ╔═══════╗
│ └─4D:host=localhost;charset=UTF-8
│           ╚╤══════╝
│            └L'host con cui connettersi per trovare il database.
├─cubrid
│ │
│ │             ╔═══════╗      ╔═══╗        ╔═════╗
│ └─cubrid:host=localhost;port=33000;dbname=example
│               ╚╤══════╝      ╚╤══╝        ╚╤════╝
│                │              │            └Il nome del database da
│                │              │             utilizzare.
│                │              │
│                │              └Il numero di porta con cui connettersi
│                │               all'host.
│                │
│                └L'host con cui connettersi per trovare il database.
├─dblib
│ │
│ │ ╔═══╗      ╔═══════╗        ╔═════╗
│ └─dblib:host=localhost;dbname=example
│   ╚╤══╝      ╚╤══════╝        ╚╤════╝
│    │          │                └Il nome del database da utilizzare.
│    │          │
│    │          └L'host con cui connettersi per trovare il database.
│    │
│    └Valori possibili: "mssql", "sybase", "dblib".
├─firebird
│ │
│ │                 ╔═══════════════════╗
│ └─firebird:dbname=/path/to/database.fdb
│                   ╚╤══════════════════╝
│                    ├Può essere un percorso per un file di database locale.
│                    │
│                    ├Può connettersi con un host e un numero di porta.
│                    │
│                    └Dovresti leggi la documentazione di Firebird se si
│                     desidera utilizzare questo.
├─ibm
│ │
│ │         ╔═════╗
│ └─ibm:DSN=example
│           ╚╤════╝
│            └Il database catalogato con cui connettersi.
├─informix
│ │
│ │              ╔═════╗
│ └─informix:DSN=example
│                ╚╤════╝
│                 └Il database catalogato con cui connettersi.
├─mysql (Più raccomandato!)
│ │
│ │              ╔═════╗      ╔═══════╗      ╔══╗
│ └─mysql:dbname=example;host=localhost;port=3306
│                ╚╤════╝      ╚╤══════╝      ╚╤═╝
│                 │            │              └Il numero di porta con cui
│                 │            │               connettersi all'host.
│                 │            │
│                 │            └L'host con cui connettersi per trovare il
│                 │             database.
│                 │
│                 └Il nome del database da utilizzare.
├─oci
│ │
│ │            ╔═════╗
│ └─oci:dbname=example
│              ╚╤════╝
│               ├Può fare riferimento al database catalogato specifico.
│               │
│               ├Può connettersi con un host e un numero di porta.
│               │
│               └Dovresti leggi la documentazione di Oracle se si desidera
│                utilizzare questo.
├─odbc
│ │
│ │      ╔═════╗
│ └─odbc:example
│        ╚╤════╝
│         ├Può fare riferimento al database catalogato specifico.
│         │
│         ├Può connettersi con un host e un numero di porta.
│         │
│         └Dovresti leggi la documentazione di ODBC/DB2 se si desidera
│          utilizzare questo.
├─pgsql
│ │
│ │            ╔═══════╗      ╔══╗        ╔═════╗
│ └─pgsql:host=localhost;port=5432;dbname=example
│              ╚╤══════╝      ╚╤═╝        ╚╤════╝
│               │              │           └Il nome del database da utilizzare.
│               │              │
│               │              └Il numero di porta con cui connettersi
│               │               all'host.
│               │
│               └L'host con cui connettersi per trovare il database.
├─sqlite
│ │
│ │        ╔════════╗
│ └─sqlite:example.db
│          ╚╤═══════╝
│           └Il percorso del file di database locale da utilizzare.
└─sqlsrv
  │
  │               ╔═══════╗ ╔══╗          ╔═════╗
  └─sqlsrv:Server=localhost,1521;Database=example
                  ╚╤══════╝ ╚╤═╝          ╚╤════╝
                   │         │             └Il nome del database da utilizzare.
                   │         │
                   │         └Il numero di porta con cui connettersi all'host.
                   │
                   └L'host con cui connettersi per trovare il database.
```

Se non sei sicuro di cosa utilizzare per una parte particolare del tuo DSN, prova innanzitutto a vedere se funziona così com'è, senza cambiare nulla.

Nota che `pdo_username` e `pdo_password` devono corrispondere al nome utente e alla password che hai scelto per il tuo database.

#### <a name="BLOCK_CRON"></a>CIDRAM sta bloccando i miei cronjob; come posso risolvere il problema?

Se utilizzi un file dedicato ai cronjob, e se quel file non ha bisogno di essere chiamato durante le normali richieste degli utenti (cioè, al di fuori del contesto dei cronjob), il modo più semplice per risolvere il problema sarebbe assicurarsi che CIDRAM non venga eseguito durante i tuoi cronjob (cioè, non collegare CIDRAM al file responsabile della gestione dei tuoi cronjob).

In alternativa, se ciò non è possibile ma l'indirizzo IP del tuo server cron è relativamente costante e prevedibile, potresti provare a inserirlo in whitelist, creando una firma whitelist in un file di firme personalizzato oppure una regola ausiliaria a tale scopo. Se l'indirizzo IP del tuo server cron cambia regolarmente e non è particolarmente prevedibile, ma rimane comunque all'interno della stessa rete, potresti provare ad aggiungere al tuo file `ignore.dat` il nome della sezione di firme che lo blocca in primo luogo.

Se hai provato tutte queste idee e nessuna ha funzionato, o se hai bisogno di aiuto per capire come fare, puoi creare una nuova issue nella pagina delle issue di CIDRAM per chiedere aiuto.

#### <a name="SIGNATURE_LIMIT_AND_MARKED"></a>Cosa significano "entro il limite di firme" e "contrassegnata per l'uso" per i CAPTCHA?

Questi termini compaiono nelle descrizioni delle opzioni di `captcha➡usemode`.

Ogni volta che una firma viene innescata, il "conteggio delle firme" della richiesta aumenta di uno (i bypass lo riducono). Una richiesta è __entro il limite di firme__ quando il suo conteggio delle firme non supera `captcha➡signature_limit`. Ad esempio, con un limite di `1`, a una richiesta bloccata che ha innescato una firma può essere offerto un CAPTCHA, ma a una richiesta bloccata che ne ha innescate due no. Questo consente di offrire i CAPTCHA alle richieste solo leggermente sospette, ma non alle richieste bloccate per più motivi.

Una richiesta è __contrassegnata per l'uso__ con un CAPTCHA quando qualcosa l'ha selezionata specificamente per quel CAPTCHA, ad esempio una regola ausiliaria con l'opzione **Contrassegnare per l'uso con** abilitata per quel CAPTCHA. Con `usemode` 2, alle richieste bloccate il CAPTCHA viene offerto solo se sono contrassegnate per l'uso. Con `usemode` 5, lo stesso vale per le richieste bloccate, e il CAPTCHA viene offerto anche alle richieste non bloccate.

---


### 9. <a name="SECTION9"></a>INFORMAZIONI LEGALI

#### 9.0 PREAMBOLO DELLA SEZIONE

Questa sezione della documentazione ha lo scopo di descrivere le possibili considerazioni legali riguardanti l'uso e l'implementazione del pacchetto e di fornire alcune informazioni di base correlate. Per alcuni utenti può essere importante come mezzo per garantire la conformità ai requisiti legali che possono esistere nei paesi in cui operano, e alcuni utenti potrebbero dover modificare le politiche del proprio sito web in base a queste informazioni.

Tieni presente che io (l'autore del pacchetto) non sono un avvocato, né un professionista legale qualificato di alcun tipo. Pertanto, non sono legalmente qualificato per fornire consulenza legale. Inoltre, in alcuni casi, i requisiti legali esatti possono variare a seconda dei paesi e delle giurisdizioni, e tali requisiti possono talvolta entrare in conflitto (come, per esempio, nel caso di paesi che favoriscono i [diritti alla privacy](https://it.wikipedia.org/wiki/Privacy) e il [diritto all'oblio](https://it.wikipedia.org/wiki/Diritto_all%27oblio), rispetto ai paesi che favoriscono la [conservazione estesa dei dati](https://it.wikipedia.org/wiki/Direttiva_sulla_conservazione_dei_dati)). Considera inoltre che l'accesso al pacchetto non è limitato a specifici paesi o giurisdizioni, e che quindi la base di utenti del pacchetto è probabilmente geograficamente diversificata. Tenuto conto di questi punti, non sono in grado di dire cosa significhi essere "conformi alla legge" per tutti gli utenti, sotto ogni aspetto. Tuttavia, spero che le informazioni qui contenute ti aiutino a decidere autonomamente cosa devi fare per rispettare la legge nel contesto del pacchetto. In caso di dubbi o preoccupazioni riguardo alle informazioni qui contenute, o se hai bisogno di ulteriore aiuto e consigli da un punto di vista legale, ti consiglio di rivolgerti a un professionista legale qualificato.

#### 9.1 RESPONSABILITÀ

Come già indicato dalla licenza del pacchetto, il pacchetto è fornito senza alcuna garanzia. Ciò include (ma non si limita a) qualsiasi responsabilità. Il pacchetto ti viene fornito per tua comodità, nella speranza che sia utile e che ti porti qualche vantaggio. Tuttavia, utilizzare o implementare il pacchetto è una tua scelta personale. Non sei obbligato a utilizzarlo o implementarlo, ma quando lo fai, sei responsabile di tale decisione. Né io né alcun altro contributore al pacchetto siamo legalmente responsabili delle conseguenze delle decisioni che prendi, siano esse dirette, indirette, implicite o di altro tipo.

#### 9.2 TERZE PARTI

A seconda della sua esatta configurazione e implementazione, in alcuni casi il pacchetto può comunicare e condividere informazioni con terze parti. Queste informazioni possono essere considerate come "[dati personali](https://it.wikipedia.org/wiki/Dati_personali)" (PII) in alcuni contesti, da alcune giurisdizioni.

Il modo in cui queste informazioni possono essere utilizzate da tali terze parti è soggetto alle varie politiche da esse stabilite e non rientra nell'ambito di questa documentazione. Tuttavia, in tutti questi casi, la condivisione di informazioni con queste terze parti può essere disabilitata. In tutti questi casi, se scegli di abilitarlo, è tua responsabilità esaminare eventuali dubbi relativi alla privacy, alla sicurezza e all'utilizzo delle PII da parte di queste terze parti. In caso di dubbi, o se non sei soddisfatto della condotta di queste terze parti in merito alle PII, è meglio disabilitare la condivisione di qualsiasi informazione con queste terze parti.

Ai fini della trasparenza, il tipo di informazioni condivise e con chi è descritto di seguito.

##### 9.2.0 RICERCA DEL NOME HOST

Se si utilizzano funzioni o moduli destinati a funzionare con nomi host (come ad esempio il "modulo di blocco degli host cattivi", il "modulo di blocco dei nodi di uscita di Tor Project" o la "verifica dei motori di ricerca"), CIDRAM deve essere in grado di ottenere in qualche modo il nome host delle richieste in entrata. In genere, lo fa richiedendo a un server DNS il nome host dell'indirizzo IP delle richieste in entrata, oppure richiedendo le informazioni tramite la funzionalità fornita dal sistema su cui è installato CIDRAM (questa operazione viene generalmente chiamata "ricerca del nome host"). I server DNS definiti per impostazione predefinita appartengono al servizio di [Google DNS](https://dns.google.com/) (ma possono essere facilmente modificati tramite la configurazione). I servizi esatti con cui si comunica sono configurabili e dipendono da come è configurato il pacchetto. Nel caso in cui si utilizzi la funzionalità fornita dal sistema in cui è installato CIDRAM, è necessario contattare l'amministratore di sistema per determinare quali percorsi utilizzano le ricerche del nome host. Le ricerche del nome host possono essere evitate in CIDRAM evitando i moduli interessati o modificando la configurazione del pacchetto in base alle proprie esigenze.

*Direttive di configurazione rilevanti:*
- `general` -> `allow_gethostbyaddr_lookup`
- `general` -> `default_dns`
- `general` -> `force_hostname_lookup`
- `verification` -> `other`
- `verification` -> `search_engines`
- `verification` -> `social_media`

##### 9.2.1 VERIFICA DEI MOTORI DI RICERCA E DEI SOCIAL MEDIA

Quando la verifica dei motori di ricerca è abilitata, CIDRAM tenta di eseguire "ricerche DNS dirette" per verificare se le richieste che provengono presumibilmente dai motori di ricerca sono autentiche. Allo stesso modo, quando la verifica dei social media è abilitata, CIDRAM fa lo stesso per le richieste che sembrano provenire dai social media. Per fare ciò, utilizza il servizio [Google DNS](https://dns.google.com/) per tentare di risolvere gli indirizzi IP dai nomi host di queste richieste in entrata (in questo processo, i nomi host di queste richieste in entrata sono condivisi con il servizio).

*Direttive di configurazione rilevanti:*
- `verification` -> `other`
- `verification` -> `search_engines`
- `verification` -> `social_media`

##### 9.2.2 CAPTCHA

CIDRAM supporta i CAPTCHA. Richiedono chiavi API per funzionare correttamente. Sono disabilitati per impostazione predefinita, ma possono essere abilitati configurando le chiavi API richieste. Se abilitati, può avvenire una comunicazione tra il servizio e CIDRAM o il browser. Ciò può potenzialmente comportare la comunicazione di informazioni come l'indirizzo IP del browser, l'agente utente, il sistema operativo, e altri dettagli disponibili per la richiesta.

##### 9.2.3 STOP FORUM SPAM

[Stop Forum Spam](https://www.stopforumspam.com/) è un servizio fantastico, disponibile gratuitamente, che può aiutare a proteggere forum, blog e siti web dagli spammer. Lo fa fornendo un database di spammer conosciuti e un'API che può essere sfruttata per verificare se un indirizzo IP, un nome utente, o un indirizzo e-mail è elencato nel suo database.

CIDRAM fornisce un modulo opzionale che sfrutta questa API per verificare se l'indirizzo IP delle richieste in entrata appartiene a un presunto spammer. Quando il modulo è installato e attivato, gli indirizzi IP delle richieste in entrata possono essere condivisi con il servizio in conformità con la configurazione e allo scopo previsto del modulo.

##### 9.2.4 ABUSEIPDB

CIDRAM fornisce un modulo opzionale per bloccare indirizzi IP offensivi utilizzando l'API [AbuseIPDB](https://www.abuseipdb.com/). Quando il modulo è installato e attivato, gli indirizzi IP delle richieste in entrata possono essere condivisi con il servizio in conformità con la configurazione e allo scopo previsto del modulo.

##### 9.2.5 BGPVIEW, IP2LOCATION.IO, IP-API, VPNDETECTION

CIDRAM fornisce moduli opzionali per eseguire ricerche di ASN e codice paese utilizzando l'API [BGPView](https://bgpview.io/), l'API [IP2Location.io](https://www.ip2location.io/), l'API [IP-API](https://ip-api.com/) e l'API [VPNDetection](https://app.vpndetection.io/). Queste ricerche offrono la possibilità di bloccare o evitare di bloccare le richieste in base al loro ASN o paese di origine. Quando uno di essi è installato e attivato, gli indirizzi IP delle richieste in entrata possono essere condivisi con il servizio in conformità con la configurazione e allo scopo previsto del modulo.

##### 9.2.6 PROJECT HONEYPOT

CIDRAM fornisce un modulo opzionale per bloccare indirizzi IP offensivi utilizzando l'API [Project Honeypot](https://www.projecthoneypot.org/). Quando il modulo è installato e attivato, gli indirizzi IP delle richieste in entrata possono essere condivisi con il servizio in conformità con la configurazione e allo scopo previsto del modulo.

#### 9.3 REGISTRAZIONE

La registrazione è una parte importante di CIDRAM per una serie di motivi. Potrebbe essere difficile diagnosticare e risolvere i falsi positivi quando gli eventi di blocco che li causano non vengono registrati. Senza registrare gli eventi di blocco, potrebbe essere difficile accertare con precisione quanto sia efficace CIDRAM in un particolare contesto, individuarne le carenze e stabilire quali modifiche possano essere necessarie alla sua configurazione o alle sue firme affinché continui a funzionare come previsto. Ciò nonostante, la registrazione potrebbe non essere auspicabile per tutti gli utenti, e rimane del tutto facoltativa. In CIDRAM, la registrazione è disabilitata per impostazione predefinita. Per abilitarlo, CIDRAM deve essere configurato di conseguenza.

Inoltre, la liceità della registrazione e la sua misura (ad esempio, i tipi di informazioni che possono essere registrati, per quanto tempo e in quali circostanze) possono variare a seconda della giurisdizione e del contesto in cui CIDRAM è implementato (ad esempio, se operi come individuo o come entità aziendale, e a fini commerciali o non commerciali). Potrebbe quindi essere utile leggere attentamente questa sezione.

Esistono diversi tipi di registrazione che CIDRAM può eseguire. Diversi tipi di registrazione coinvolgono diversi tipi di informazioni, per diversi motivi.

##### 9.3.0 EVENTI DI BLOCCO

Il tipo principale di registrazione che CIDRAM può eseguire riguarda gli "eventi di blocco". Questo tipo di registrazione avviene quando CIDRAM blocca una richiesta, e può essere fornita in tre formati diversi:
- File di log leggibili da un umano.
- File di log in stile Apache.
- File di log serializzati.

Un evento di blocco, registrato in un file di log leggibile da un umano, in genere ha un aspetto simile a questo (ad esempio):

```
ID: 1234
Versione dello script: CIDRAM v1.6.0
Data/ora: Day, dd Mon 20xx hh:ii:ss +0000
Indirizzo IP: x.x.x.x
Nome host: dns.hostname.tld
Conteggio delle firme: 1
Riferimento delle firme: x.x.x.x/xx
Motivo del blocco: Servizio cloud ("Nome della rete", Lxx:Fx, [XX])!
Agente utente: Mozilla/5.0 (Windows NT 6.1; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/66.0.3359.181 Safari/537.36
URI ricostruito: https://your-site.tld/index.php
Stato CAPTCHA: Attivato.
```

Lo stesso evento di blocco, registrato in un file di log in stile Apache, sarebbe simile a questo:

```
x.x.x.x - - [Day, dd Mon 20xx hh:ii:ss +0000] "GET /index.php HTTP/1.1" 200 xxxx "-" "Mozilla/5.0 (Windows NT 6.1; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/66.0.3359.181 Safari/537.36"
```

Un evento di blocco registrato include in genere le seguenti informazioni:
- Un numero ID che fa riferimento all'evento di blocco.
- La versione di CIDRAM attualmente in uso.
- La data e l'ora in cui si è verificato l'evento di blocco.
- L'indirizzo IP della richiesta bloccata.
- Il nome host dell'indirizzo IP della richiesta bloccata (se disponibile).
- Il numero di firme innescate dalla richiesta.
- Riferimenti alle firme innescate.
- Riferimenti ai motivi dell'evento di blocco e alcune informazioni di debug di base correlate.
- L'agente utente della richiesta bloccata (cioè, come l'entità richiedente si è identificata nella richiesta).
- Una ricostruzione dell'identificatore per la risorsa originariamente richiesta.
- Lo stato CAPTCHA per la richiesta corrente (se pertinente).

*Le direttive di configurazione responsabili di questo tipo di registrazione, e per ciascuno dei tre formati disponibili sono:*
- `logging` -> `apache_style_log`
- `logging` -> `serialised_log`
- `logging` -> `standard_log`

Quando queste direttive vengono lasciate vuote, questo tipo di registrazione rimarrà disabilitato.

##### 9.3.1 REGISTRI DI CAPTCHA

Questo tipo di registrazione è specifico per le istanze di CAPTCHA, e si verifica solo quando un utente tenta di completare un'istanza di CAPTCHA.

Una voce di registro CAPTCHA contiene l'indirizzo IP dell'utente che tenta di completare un'istanza di CAPTCHA, la data e l'ora in cui si è verificato il tentativo, e lo stato CAPTCHA. Una voce di registro CAPTCHA in genere ha un aspetto simile a questo (ad esempio):

```
Indirizzo IP: x.x.x.x - Date/Time: Day, dd Mon 20xx hh:ii:ss +0000 - Stato CAPTCHA: Successo!
```

*La direttiva di configurazione responsabile dei registri di CAPTCHA è:*
- `captcha` -> `log`

##### 9.3.2 REGISTRI DEL FRONT-END

Questo tipo di registrazione riguarda i tentativi di accesso al front-end e avviene solo quando un utente tenta di accedervi (supponendo che l'accesso al front-end sia abilitato).

Una voce di registro front-end contiene l'indirizzo IP dell'utente che tenta di accedere, la data e l'ora in cui si è verificato il tentativo, e i risultati del tentativo (se il tentativo è fallito o è riuscito). Una voce di registro front-end in genere ha un aspetto simile a questo (ad esempio):

```
x.x.x.x - Day, dd Mon 20xx hh:ii:ss +0000 - "admin" - Connesso.
```

*La direttiva di configurazione responsabile dei registri del front-end è:*
- `frontend` -> `frontend_log`

##### 9.3.3 ROTAZIONE DEL REGISTRO

Potresti voler eliminare i log dopo un certo periodo di tempo, oppure potresti essere obbligato a farlo per legge (cioè, il periodo per cui è legalmente ammesso conservare i log può essere limitato dalla legge). Puoi ottenere ciò includendo indicatori di data/ora nei nomi dei file di log, come specificato dalla configurazione del pacchetto (ad esempio, `{yyyy}-{mm}-{dd}.log`), e abilitando poi la rotazione dei log (la rotazione dei log consente di eseguire alcune azioni sui file di log quando vengono superati i limiti specificati).

Ad esempio: se fossi legalmente tenuto a eliminare i log dopo 30 giorni, potrei specificare `{dd}.log` nei nomi dei miei file di log (`{dd}` rappresenta i giorni), impostare il valore di `log_rotation_limit` su 30, e impostare il valore di `log_rotation_action` su `Delete`.

Al contrario, se hai bisogno di conservare i log per un lungo periodo, potresti scegliere di non usare affatto la rotazione dei log, oppure puoi impostare il valore di `log_rotation_action` su `Archive`, per comprimere i file di log, riducendo in tal modo la quantità totale di spazio su disco che occupano.

*Direttive di configurazione rilevanti:*
- `logging` -> `log_rotation_action`
- `logging` -> `log_rotation_limit`

##### 9.3.4 TRONCAMENTO DEL REGISTRO

È anche possibile troncare i singoli file di registro quando superano una dimensione predeterminata, se è necessario o desiderato.

*Direttive di configurazione rilevanti:*
- `logging` -> `truncate`

##### 9.3.5 PSEUDONIMIZZAZIONE DELL'INDIRIZZO IP

Innanzitutto, se non hai familiarità con il termine, la "pseudonimizzazione" indica il trattamento dei dati personali in modo tale che questi non possano più essere attribuiti a un interessato specifico senza l'utilizzo di informazioni aggiuntive, a condizione che tali informazioni aggiuntive siano conservate separatamente e soggette a misure tecniche e organizzative intese a garantire che i dati personali non siano attribuiti a una persona fisica identificata o identificabile.

In alcune circostanze, potresti essere legalmente tenuto ad anonimizzare o pseudonimizzare qualsiasi PII raccolta, elaborata o memorizzata. Sebbene questo concetto esista da tempo, il GDPR/DSGVO menziona espressamente la "pseudonimizzazione" e la incoraggia in modo particolare.

CIDRAM è in grado di pseudonimizzare gli indirizzi IP durante la registrazione, se ne hai bisogno o lo desideri. Quando CIDRAM pseudonimizza gli indirizzi IP durante la registrazione, l'ultimo ottetto degli indirizzi IPv4 e tutto ciò che segue la seconda parte degli indirizzi IPv6 vengono rappresentati da una "x" (di fatto arrotondando gli indirizzi IPv4 all'indirizzo iniziale della sottorete /24 in cui si trovano e gli indirizzi IPv6 all'indirizzo iniziale della sottorete /32 in cui si trovano).

*Nota: Il processo di pseudonimizzazione degli indirizzi IP in CIDRAM non influisce sulla funzionalità di tracciamento IP in CIDRAM. Se questo è un problema per te, potrebbe essere meglio disabilitare completamente il tracciamento IP.*

*Direttive di configurazione rilevanti:*
- `legal` -> `pseudonymise_ip_addresses`

##### 9.3.6 OMISSIONE DELLE INFORMAZIONI DEL REGISTRO

Se si desidera andare oltre impedendo che determinati tipi di informazioni vengano registrati del tutto, è anche possibile farlo. Nella pagina di configurazione, fare riferimento alla direttiva di configurazione `fields` per controllare quali campi vengono visualizzati nelle voci di registro e nella pagina "Accesso negato".

![fields](https://raw.githubusercontent.com/CIDRAM/Docs/master/assets/fields.png)

*Nota: Non c'è motivo di pseudonimizzare gli indirizzi IP quando li si omette completamente dai log.*

*Direttive di configurazione rilevanti:*
- `general` -> `fields`

##### 9.3.7 STATISTICHE

CIDRAM può facoltativamente tracciare statistiche come il numero totale di eventi di blocco o istanze di CAPTCHA che si sono verificati da un certo punto nel tempo. Questa funzione è disabilitata per impostazione predefinita, ma può essere abilitata tramite la configurazione del pacchetto. Questa funzione traccia solo il numero totale di eventi verificatisi e non include alcuna informazione su eventi specifici (e quindi non dovrebbe essere considerata PII).

*Direttive di configurazione rilevanti:*
- `general` -> `statistics`

##### 9.3.8 CRITTOGRAFIA

CIDRAM non crittografa né la propria cache né alcuna informazione di registro. La [crittografia](https://it.wikipedia.org/wiki/Crittografia) della cache e del registro potrebbe essere introdotta in futuro, ma al momento non sono previsti piani specifici. Se sei preoccupato che terze parti non autorizzate accedano a parti di CIDRAM che potrebbero contenere informazioni personali o riservate quali la cache o i registri, ti consiglio di non installare CIDRAM in una posizione accessibile al pubblico (per esempio, installa CIDRAM al di fuori della directory `public_html` standard o equivalente disponibile sulla maggior parte dei server web standard) e di applicare permessi adeguatamente restrittivi alla directory in cui risiede (in particolare, per la directory del vault). Se ciò non è sufficiente per risolvere i tuoi dubbi, allora configura CIDRAM in modo che i tipi di informazioni che ti preoccupano non vengano raccolti né registrati in primo luogo (ad esempio, disabilitando la registrazione).

#### 9.4 COOKIE

CIDRAM imposta i [cookie](https://it.wikipedia.org/wiki/Cookie) in due punti del suo codice. Innanzitutto, a seconda di come è configurata la direttiva `lockto`, CIDRAM può impostare un cookie per ricordare quando un utente ha completato un CAPTCHA. In secondo luogo, quando un utente accede con successo al front-end, CIDRAM imposta un cookie per poter ricordare l'utente nelle richieste successive (cioè, i cookie vengono utilizzati per autenticare l'utente durante una sessione di accesso).

In entrambi i casi, gli avvisi sui cookie vengono visualizzati in modo ben visibile (se applicabile), avvisando l'utente che verranno impostati dei cookie se compie le azioni in questione. I cookie non vengono impostati in altri punti del codice.

*Nota: Le API CAPTCHA "invisibili" potrebbero essere incompatibili con le leggi sui cookie in alcune giurisdizioni e dovrebbero essere evitate da qualsiasi sito web soggetto a tali leggi. Potrebbe essere preferibile utilizzare invece le altre API fornite, o semplicemente disabilitare del tutto il CAPTCHA.*

*Direttive di configurazione rilevanti:*
- `captcha` -> `lockto`
- `captcha` -> `api`

#### 9.5 MARKETING E PUBBLICITÀ

CIDRAM non raccoglie né elabora alcuna informazione per scopi di marketing o pubblicitari, e non vende né trae profitto da alcuna informazione raccolta o registrata. CIDRAM non è un'impresa commerciale, né è collegata ad alcun interesse commerciale, quindi fare queste cose non avrebbe alcun senso. Questo è stato il caso dall'inizio del progetto e continua ad esserlo oggi. Inoltre, fare queste cose sarebbe contrario allo spirito e allo scopo del progetto nel suo insieme e, finché continuerò a mantenere il progetto, non accadrà mai.

#### 9.6 POLITICA SULLA PRIVACY

In alcune circostanze, potresti essere legalmente obbligato a mostrare chiaramente un link alla tua politica sulla privacy su tutte le pagine e sezioni del tuo sito web. Questo può essere importante come mezzo per garantire che gli utenti siano ben informati delle tue esatte pratiche sulla privacy, i tipi di PII che raccogli e come intendi usarle. Per poter includere tale link nella pagina "Accesso negato" di CIDRAM, viene fornita una direttiva di configurazione per specificare l'URL della tua politica sulla privacy.

*Nota: Si raccomanda vivamente che la pagina della politica sulla privacy non sia posizionata dietro la protezione di CIDRAM. Se CIDRAM protegge la tua politica sulla privacy, e un utente bloccato da CIDRAM fa clic sul link alla tua politica sulla privacy, verrà semplicemente bloccato di nuovo e non sarà in grado di vedere la tua politica sulla privacy. Idealmente, dovresti collegare una copia statica della tua politica sulla privacy, come una pagina HTML o un file di testo semplice non protetto da CIDRAM.*

*Direttive di configurazione rilevanti:*
- `legal` -> `privacy_policy`

#### 9.7 GDPR/DSGVO

Il regolamento generale sulla protezione dei dati (GDPR) è un regolamento dell'Unione europea, entrato in vigore il 25 maggio 2018. L'obiettivo principale del regolamento è di dare ai cittadini e ai residenti dell'UE il controllo sui propri dati personali e di uniformare la normativa all'interno dell'UE in materia di privacy e dati personali.

Il regolamento contiene disposizioni specifiche relative al trattamento di "[dati personali](https://it.wikipedia.org/wiki/Dati_personali)" (PII) di qualsiasi "interessato" (qualsiasi persona fisica identificata o identificabile) nell'UE o proveniente dall'UE. Per essere conformi al regolamento, le "imprese" (come definite dal regolamento) e tutti i sistemi e i processi rilevanti devono attuare la "[privacy by design](https://it.wikipedia.org/wiki/Privacy_by_design)" per impostazione predefinita, devono utilizzare le impostazioni di privacy più elevate possibili, devono attuare le necessarie salvaguardie per qualsiasi informazione archiviata o elaborata (inclusa, ma non solo, l'attuazione della pseudonimizzazione o della completa anonimizzazione dei dati) e devono dichiarare in modo chiaro e inequivocabile i tipi di dati che raccolgono, come li elaborano, per quali ragioni, per quanto tempo li conservano, se condividono tali dati con terze parti, quali tipi di dati condividono con terze parti, come, perché e così via.

I dati non possono essere elaborati a meno che non vi sia una base legale per farlo, come definito dal regolamento. In generale, ciò significa che, per trattare legittimamente i dati di un interessato, il trattamento deve avvenire in conformità con gli obblighi legali, oppure solo dopo aver ottenuto dall'interessato un consenso esplicito, informato e inequivocabile.

Poiché gli aspetti del regolamento possono evolversi nel tempo, per evitare di propagare informazioni obsolete, potrebbe essere meglio informarsi sul regolamento da una fonte autorevole, piuttosto che limitarsi a includere le informazioni rilevanti qui nella documentazione del pacchetto (che potrebbe diventare obsoleta con l'evolversi del regolamento).

[EUR-Lex](https://eur-lex.europa.eu/) (una parte del sito web ufficiale dell'Unione europea che fornisce informazioni sul diritto dell'UE) fornisce ampie informazioni sul GDPR/DSGVO, disponibili in 24 lingue diverse (al momento della stesura di questo documento) e scaricabili in formato PDF. Consiglio vivamente di leggere le informazioni che forniscono per saperne di più sul GDPR/DSGVO:
- [REGOLAMENTO (UE) 2016/679 DEL PARLAMENTO EUROPEO E DEL CONSIGLIO](https://eur-lex.europa.eu/legal-content/IT/TXT/?uri=celex:32016R0679)

In alternativa, su Wikipedia è disponibile una breve panoramica (non ufficiale) del GDPR/DSGVO:
- [Regolamento generale sulla protezione dei dati](https://it.wikipedia.org/wiki/Regolamento_generale_sulla_protezione_dei_dati)

---


### 10. <a name="SECTION10"></a>AGGIORNAMENTO DALLE VERSIONI PRINCIPALI PRECEDENTI

#### 10.0 Aggiornamento a CIDRAM v3

Esistono differenze significative tra la v3 e le versioni principali precedenti. Il modo in cui funzionano i punti di ingresso, il modo in cui sono strutturati i moduli e il modo in cui funziona il programma di aggiornamento nella v3 sono diversi da come funzionavano nelle versioni principali precedenti. A causa di queste differenze, il modo migliore per passare alla v3 dalle versioni principali precedenti è eseguire una nuova installazione.

Se vuoi mantenere la tua configurazione e le tue regole ausiliarie, prima di iniziare il processo di aggiornamento, vai alla pagina di backup del front-end. Da qui è possibile esportare la configurazione e le regole ausiliarie. L'esportazione causerà il download di un file. Dopo l'aggiornamento alla nuova versione principale, tale file può essere utilizzato per importare nell'installazione i dati precedentemente esportati.

A causa delle modifiche al modo in cui i moduli sono strutturati, i moduli destinati alle versioni principali precedenti dovrebbero essere riscritti per funzionare correttamente nella v3. La migrazione diretta non funzionerà. Lo stesso vale per gli eventi.

Il modo in cui sono strutturati i file di firme non è cambiato, quindi i file di firme destinati alle versioni principali precedenti possono essere migrati direttamente nella v3 senza problemi prevedibili.

I moduli, i file di firme, e gli eventi hanno ciascuno le proprie directory dedicate, che è una novità della v3 (quindi, nella v3, andrebbero ciascuno nella rispettiva directory dedicata, anziché nella radice del vault).

Alcuni dei file di firme, dei moduli, e delle liste di blocco disponibili pubblicamente per le versioni principali precedenti sono stati deprecati, quindi non tutto sarà disponibile per la v3. Nella maggior parte dei casi, non saranno comunque necessari, a causa delle nuove funzionalità introdotte con la v3.

Ci sono alcune sottili modifiche al modo in cui sono strutturate le regole ausiliarie, e ci sono modifiche alla configurazione, ma se utilizzi la funzione di importazione/esportazione nella pagina di backup del front-end, non avrai bisogno di riscrivere, regolare, o ricreare manualmente nulla. Durante l'importazione, CIDRAM sa cosa è necessario e lo gestirà automaticamente per te.

Per un elenco delle modifiche introdotte dalla v3 (ad esempio, funzionalità aggiunte, funzionalità rimosse, ecc.), fare riferimento al [changelog della v3](https://github.com/CIDRAM/CIDRAM/blob/v3/Changelog.md#v300).

#### 10.1 Aggiornamento a CIDRAM v4 da una versione precedente a CIDRAM v3

Vedi sopra: si consiglia una nuova installazione.

#### 10.2 Aggiornamento a CIDRAM v4 da CIDRAM v3

1. Per prima cosa, vai alla pagina degli aggiornamenti del front-end e, se sono disponibili aggiornamenti, assicurati di installarli tutti. Ciò garantisce che qualsiasi codice scritto più di recente, che potrebbe essere necessario per aggiornare correttamente le versioni principali, sarà disponibile per l'aggiornamento e aiuta anche a ridurre la quantità di lavoro che l'aggiornamento dovrà svolgere quando aggiornerà le versioni principali in un secondo momento.

2. Vai alla pagina di configurazione del front-end e cerca __`frontend➡remotes`__. Nell'elenco, dove vedi `/v3/`, cambialo in `/v4/`. Fai clic su "aggiorna" per salvare la configurazione. Questa modifica indica all'aggiornamento di prendere di mira la versione principale prevista quando cerca aggiornamenti.

3. Vai alla pagina di backup del front-end. Seleziona "esporta", spunta le caselle di controllo per la configurazione, le statistiche e le regole ausiliarie, quindi premi OK per scaricare un backup. Sono state apportate alcune modifiche. Ad esempio, l'azione "non registrare" è stata rimossa dalle regole ausiliarie (per ottenere lo stesso risultato è possibile utilizzare l'opzione "sopprimi la registrazione"). Dopo l'aggiornamento, sarà necessario importare nuovamente questo backup in CIDRAM.

4. Vai alla pagina degli aggiornamenti del front-end. Ora dovrebbero apparire gli aggiornamenti per la nuova versione principale. Per evitare timeout, prima di aggiornare tutto, prova ad aggiornare solo il core di CIDRAM o il front-end di CIDRAM (poiché sono interdipendenti, aggiornandone uno dovrebbero comunque essere aggiornati automaticamente entrambi). Poiché la struttura della pagina e lo stile CSS del front-end sono cambiati in modo significativo tra le versioni principali, il front-end potrebbe inizialmente sembrare non funzionante dopo l'aggiornamento; è normale. Vai a qualsiasi altra pagina front-end e premi Ctrl+F5 per provare a eseguire un aggiornamento forzato (ovvero un aggiornamento in cui il browser recupera una nuova copia dello stile CSS e di altre risorse invece di affidarsi alla propria cache). La struttura della pagina e lo stile CSS dovrebbero ora apparire correttamente. In caso contrario, prova a svuotare la cache del browser.

5. Ora che il core e il front-end sono stati aggiornati, e la struttura della pagina e lo stile CSS appaiono correttamente, puoi aggiornare tutto il resto. Vai alla pagina degli aggiornamenti del front-end e, se vedi il pulsante nella parte superiore della pagina, fai clic su "aggiorna tutto".

6. Per assicurarti che non ci siano aggiornamenti errati persistenti, passati o presenti, o file corrotti nell'installazione, e per assicurarti che tutto sia come dovrebbe essere, fai clic su "ripara tutto". Raramente è necessario, ma è una precauzione utile.

7. Vai alla pagina di backup del front-end. Seleziona "importa", spunta le caselle di controllo per la configurazione, le statistiche e le regole ausiliarie, fai clic sul pulsante per selezionare un file, individua e seleziona il backup scaricato in precedenza e premi OK per importarlo. CIDRAM apporterà automaticamente tutte le modifiche necessarie per adattarlo ai cambiamenti.

8. Ora che hai aggiornato con successo le versioni principali, potresti voler esplorare brevemente la pagina di configurazione del front-end a causa delle modifiche introdotte dalla nuova versione principale (ad esempio, per le nuove funzionalità introdotte). A parte questo, hai completato l'aggiornamento. La nuova versione principale non introduce alcuna modifica ai file di firme, ai moduli, o agli eventi, quindi non devi preoccuparti di questo durante l'aggiornamento.

Per un elenco delle modifiche introdotte dalla v4 (ad esempio, funzionalità aggiunte, funzionalità rimosse, ecc.), fare riferimento al [changelog della v4](https://github.com/CIDRAM/CIDRAM/blob/v4/Changelog.md#v400).

---


Ultimo Aggiornamento: 27 Dicembre 2026 (2026.12.27).

## Documentation pour CIDRAM v4 (Français).

### Contenu
- 1. [PRÉAMBULE](#user-content-SECTION1)
- 2. [COMMENT INSTALLER](#user-content-SECTION2)
- 3. [COMMENT UTILISER](#user-content-SECTION3)
- 4. [GESTION DE L'ACCÈS FRONTAL](#user-content-SECTION4)
- 5. [OPTIONS DE CONFIGURATION](#user-content-SECTION5)
- 6. [FORMATS DE SIGNATURES](#user-content-SECTION6)
- 7. [PROBLÈMES DE COMPATIBILITÉ CONNUS](#user-content-SECTION7)
- 8. [QUESTIONS FRÉQUEMMENT POSÉES (FAQ)](#user-content-SECTION8)
- 9. [INFORMATION LÉGALE](#user-content-SECTION9)
- 10. [MISE À NIVEAU À PARTIR DES VERSIONS MAJEURES PRÉCÉDENTES](#user-content-SECTION10)

*Regarding translations: My native language is English. Because this is a free and open-source hobby project which generates zero income, and translatable content is likely to change as the features and functionality supported by the project change, it doesn't make sense for me to spend money on translations. Because I'm the sole author/developer/maintainer for the project and I'm not a polyglot, any translations I produce are very likely to contain errors. Unfortunately, that isn't likely to change. If you find any such errors, your help in correcting them would be very much appreciated. Pull requests are invited and encouraged. Otherwise, if you find these errors too difficult to work with, please refer to the original English source. If a translation is incomprehensible beyond repair, let me know which, and I can delete it. If you're not sure how to create a pull request, please ask; I can help.*

---


### 1. <a name="SECTION1"></a>PRÉAMBULE

CIDRAM (Classless Inter-Domain Routing Access Manager) est un script PHP conçu pour protéger les sites web en bloquant les requêtes provenant d'adresses IP considérées comme des sources de trafic indésirable, y compris (mais sans s'y limiter) le trafic provenant de terminaux d'accès non humains, de services de cloud computing, de spambots, de scrapers, etc. Il le fait en calculant les CIDR possibles des adresses IP fournies par les requêtes entrantes, puis en essayant de faire correspondre ces CIDR possibles à ses fichiers de signatures (ces fichiers de signatures contiennent des listes de CIDR d'adresses IP considérées comme des sources de trafic indésirable) ; si des correspondances sont trouvées, les requêtes sont bloquées.

[CIDRAM](https://cidram.github.io/) COPYRIGHT 2016 et années suivantes GNU/GPLv2 par [Caleb M (Maikuolan)](https://github.com/Maikuolan).

Ce script est un logiciel libre ; vous pouvez le redistribuer et/ou le modifier selon les termes de la GNU General Public License telle que publiée par la Free Software Foundation, soit la version 2 de la licence, soit (à votre choix) toute version ultérieure. Ce script est distribué dans l'espoir qu'il sera utile, mais SANS AUCUNE GARANTIE, sans même la garantie implicite de COMMERCIALISATION ou d'ADÉQUATION À UN USAGE PARTICULIER. Consultez la GNU General Public License pour plus de détails ; elle se trouve dans le fichier `LICENSE.txt` et est également disponible aux adresses suivantes :
- <https://www.gnu.org/licenses/>.
- <https://opensource.org/licenses/>.

CIDRAM peut être téléchargé gratuitement à partir d'ici :
- [GitHub](https://github.com/CIDRAM/CIDRAM).
- [Bitbucket](https://bitbucket.org/Maikuolan/cidram).
- [Codeberg](https://codeberg.org/Maikuolan/CIDRAM).

Ce document et diverses traductions de celui-ci peuvent être trouvés ici :
- [GitHub](https://github.com/CIDRAM/Docs).
- [Bitbucket](https://bitbucket.org/Maikuolan/cidram-docs).
- [Codeberg](https://codeberg.org/Maikuolan/CIDRAM-Docs).

---


### 2. <a name="SECTION2"></a>COMMENT INSTALLER

#### 2.0 INSTALLATION MANUELLE

Tout d'abord, vous aurez besoin d'une nouvelle copie de CIDRAM. Vous pouvez télécharger une archive de la dernière version de CIDRAM à partir du référentiel [CIDRAM/CIDRAM](https://github.com/CIDRAM/CIDRAM). Plus précisément, vous aurez besoin d'une nouvelle copie du répertoire "vault" (tout ce qui se trouve dans l'archive autre que le répertoire "vault" et son contenu peut être supprimé ou ignoré sans problème).

Avant la v3, il était nécessaire d'installer CIDRAM quelque part dans votre racine publique afin de pouvoir accéder au frontal de CIDRAM. Cependant, à partir de la v3, ce n'est plus nécessaire, et afin de maximiser la sécurité et d'empêcher tout accès non autorisé à CIDRAM et à ses fichiers, il est plutôt recommandé d'installer CIDRAM *en dehors* de votre racine publique. Vous pouvez installer CIDRAM où vous le souhaitez, pourvu que l'emplacement soit accessible par PHP et raisonnablement sécurisé. Il n'est également plus nécessaire de conserver le nom du répertoire « vault » ; vous pouvez donc le renommer comme vous le préférez (mais par commodité, la documentation continuera à s'y référer en tant que répertoire « vault »).

Lorsque vous êtes prêt, téléversez le répertoire « vault » à l'emplacement de votre choix, et assurez-vous qu'il dispose des autorisations nécessaires pour que PHP puisse écrire dans le répertoire (selon le système, vous n'aurez parfois rien à faire ; d'autres fois, vous devrez définir CHMOD 755 sur le répertoire et, en cas de problème avec 755, vous pouvez essayer 777, mais 777 n'est pas recommandé car il est moins sécurisé).

Ensuite, pour que CIDRAM puisse protéger votre base de code ou votre CMS, vous devrez créer un « point d'entrée ». Un tel point d'entrée se compose de trois éléments :

1. Inclusion du fichier « loader.php » à un endroit approprié dans votre base de code ou votre CMS.
2. Instanciation du « core » de CIDRAM.
3. Appel de la méthode « protect ».

Un exemple simple :

```PHP
<?php
require_once '/path/to/the/vault/directory/loader.php';
(new \CIDRAM\CIDRAM\Core())->protect();
```

Si vous utilisez un serveur web Apache et que vous avez accès à `php.ini`, vous pouvez utiliser la directive `auto_prepend_file` pour exécuter CIDRAM en amont chaque fois qu'une requête PHP est effectuée. Dans un tel cas, l'endroit le plus approprié pour créer votre point d'entrée serait dans son propre fichier, que vous indiqueriez ensuite dans la directive `auto_prepend_file`.

Exemple :

`auto_prepend_file = "/path/to/your/entrypoint.php"`

Ou ceci dans le fichier `.htaccess` :

`php_value auto_prepend_file "/path/to/your/entrypoint.php"`

Dans d'autres cas, l'endroit le plus approprié pour créer votre point d'entrée serait le plus tôt possible dans votre base de code ou votre CMS pour qu'il soit toujours chargé chaque fois que quelqu'un accède à une page sur l'ensemble de votre site web. Si votre base de code utilise un « bootstrap », un bon exemple serait au tout début de votre fichier « bootstrap ». Si votre base de code a un fichier central responsable de la connexion à votre base de données, un autre bon exemple serait au tout début de ce fichier central.

#### 2.1 INSTALLATION AVEC COMPOSER

[CIDRAM est enregistré sur Packagist](https://packagist.org/packages/cidram/cidram), et donc, si vous êtes familier avec Composer, vous pouvez utiliser Composer pour installer CIDRAM.

`composer require cidram/cidram`

#### 2.2 INSTALLATION POUR WORDPRESS

[CIDRAM est enregistré comme un plugin dans le répertoire des plugins WordPress](https://wordpress.org/plugins/cidram/), et vous pouvez installer CIDRAM directement à partir du tableau de bord des plugins. Vous pouvez l'installer de la même manière que n'importe quel autre plugin, et aucune étape supplémentaire n'est requise.

*Avertissement : La mise à jour de CIDRAM via le tableau de bord des plugins entraîne une installation propre. Si vous avez personnalisé votre installation (modifié votre configuration, installé des modules, etc.), ces personnalisations seront perdues lors de la mise à jour via le tableau de bord des plugins ! Les fichiers journaux seront également perdus lors de la mise à jour via le tableau de bord des plugins ! Pour conserver les fichiers journaux et les personnalisations, mettez à jour via la page de mise à jour de l'accès frontal de CIDRAM.*

#### 2.3 CONFIGURATION ET PERSONNALISATION

Il vous est fortement recommandé de revoir la configuration de votre nouvelle installation et de l'ajuster selon vos besoins. Vous voudrez peut-être aussi installer des modules supplémentaires ou des fichiers de signatures, créer des règles auxiliaires ou implémenter d'autres personnalisations afin que votre installation réponde au mieux à vos besoins. Je recommande d'utiliser l'accès frontal pour cela.

Par précaution, envisagez de placer votre propre adresse IP en liste blanche et d'exporter une sauvegarde de votre configuration avant d'effectuer des modifications importantes. Si vous vous bloquez un jour vous-même ou si vous êtes verrouillé, consultez [Je me suis bloqué moi-même, ou je suis verrouillé hors de ma propre installation de CIDRAM ! Comment puis-je récupérer l'accès ?](#user-content-RECOVERY)

---


### 3. <a name="SECTION3"></a>COMMENT UTILISER

CIDRAM devrait bloquer automatiquement les requêtes indésirables vers votre site web sans nécessiter d'intervention manuelle, en dehors de son installation initiale.

Vous pouvez personnaliser votre configuration, ainsi que les CIDR qui sont bloqués, en modifiant le fichier de configuration et/ou vos fichiers de signatures.

CIDRAM peut être mis à jour manuellement ou via le frontal. CIDRAM peut également être mis à jour via Composer ou WordPress, si initialement installé via ces moyens.

---


### 4. <a name="SECTION4"></a>GESTION DE L'ACCÈS FRONTAL

#### 4.0 QU'EST-CE QUE L'ACCÈS FRONTAL ?

L'accès frontal fournit un moyen pratique de gérer, de maintenir et de mettre à jour votre installation de CIDRAM. Vous pouvez afficher, partager et télécharger des fichiers journaux via la page des journaux, vous pouvez modifier la configuration via la page de configuration, vous pouvez installer et désinstaller des composants via la page des mises à jour, et vous pouvez télécharger et modifier des fichiers dans votre vault via le gestionnaire de fichiers.

#### 4.1 COMMENT ACCÉDER AU FRONTAL.

Comme pour la protection de votre site web, vous devrez créer un point d'entrée pour l'accès frontal. Un tel point d'entrée se compose de trois éléments :

1. Inclusion du fichier « loader.php » à un endroit approprié dans votre base de code ou votre CMS.
2. Instanciation du frontal de CIDRAM.
3. Appel de la méthode « view ».

Un exemple simple :

```PHP
<?php
require_once '/path/to/the/vault/directory/loader.php';
(new \CIDRAM\CIDRAM\FrontEnd())->view();
```

La classe "FrontEnd" étend la classe "Core", ce qui signifie que si vous le souhaitez, vous pouvez appeler la méthode "protect" avant d'appeler la méthode "view" afin d'empêcher le trafic potentiellement indésirable d'accéder à l'accès frontal. Cela est entièrement facultatif.

Un exemple simple :

```PHP
<?php
require_once '/path/to/the/vault/directory/loader.php';
$CIDRAM = new \CIDRAM\CIDRAM\FrontEnd();
$CIDRAM->protect();
$CIDRAM->view();
```

L'endroit le plus approprié pour créer un point d'entrée pour l'accès frontal est dans son propre fichier dédié. Contrairement à votre point d'entrée créé précédemment, vous voulez que votre point d'entrée frontal soit accessible uniquement en demandant directement le fichier où se trouve le point d'entrée ; dans ce cas, vous ne voudrez donc pas utiliser `auto_prepend_file` ni `.htaccess`.

Après avoir créé votre point d'entrée frontal, utilisez votre navigateur pour y accéder. Une page de connexion devrait s'afficher. Sur cette page, entrez le nom d'utilisateur et le mot de passe par défaut (admin/password) et appuyez sur le bouton de connexion.

Remarque : Après vous être connecté pour la première fois, afin d'empêcher tout accès frontal non autorisé, vous devez immédiatement changer votre nom d'utilisateur et votre mot de passe ! C'est très important, car il est possible de téléverser du code PHP arbitraire sur votre site web via l'accès frontal.

Par ailleurs, pour une sécurité optimale, il est fortement recommandé d'activer « l'authentification à deux facteurs » pour tous les comptes frontaux (instructions fournies ci-dessous).

#### 4.2 COMMENT UTILISER L'ACCÈS FRONTAL.

Des instructions sont fournies sur chaque page de l'accès frontal, pour expliquer la manière correcte de l'utiliser et son but. Si vous avez besoin d'autres explications ou d'une assistance spéciale, veuillez contacter le support technique. Alternativement, quelques vidéos de démonstration sont disponibles sur YouTube.

#### 4.3 AUTHENTIFICATION À DEUX FACTEURS

Il est possible de sécuriser l'accès frontal en activant l'authentification à deux facteurs (« 2FA »). Lors de la connexion à l'aide d'un compte sur lequel 2FA est activé, un e-mail est envoyé à l'adresse électronique associée à ce compte. Cet e-mail contient un « code 2FA », que l'utilisateur doit alors entrer, en plus du nom d'utilisateur et du mot de passe, afin de se connecter avec ce compte. Cela signifie que l'obtention du mot de passe d'un compte ne suffirait pas à un attaquant pour se connecter avec ce compte, car il aurait également besoin d'accéder à l'adresse électronique associée à ce compte afin de recevoir le code 2FA de la session, ce qui rend l'accès frontal plus sécurisé.

Avant toute chose, pour activer l'authentification à deux facteurs, installez le composant PHPMailer à l'aide de la page des mises à jour du frontal. CIDRAM utilise PHPMailer pour envoyer des e-mails.

Après avoir installé PHPMailer, vous devez renseigner les directives de configuration de PHPMailer via la page de configuration ou le fichier de configuration de CIDRAM. Plus d'informations sur ces directives de configuration sont incluses dans la section de configuration de ce document. Après avoir rempli les directives de configuration de PHPMailer, mettez `enable_two_factor` à `true`. L'authentification à deux facteurs devrait maintenant être activée.

Ensuite, vous devrez associer une adresse e-mail à un compte afin que CIDRAM sache où envoyer les codes 2FA lorsque vous vous connectez avec ce compte. Pour ce faire, utilisez l'adresse e-mail comme nom d'utilisateur du compte (comme `foo@bar.tld`), ou incluez l'adresse e-mail dans le nom d'utilisateur de la même manière que lorsqu'un e-mail est envoyé normalement (comme `Foo Bar <foo@bar.tld>`).

Remarque : Il est particulièrement important de protéger votre vault contre les accès non autorisés (par exemple, en renforçant la sécurité de votre serveur et les autorisations d'accès public), car un accès non autorisé à votre fichier de configuration (qui est stocké dans votre vault) risquerait d'exposer vos paramètres SMTP sortants (y compris le nom d'utilisateur et le mot de passe SMTP). Vous devez vous assurer que votre vault est correctement sécurisé avant d'activer l'authentification à deux facteurs. Si vous ne pouvez pas le faire, vous devez au moins créer un nouveau compte e-mail dédié à cet effet, afin de réduire les risques associés à l'exposition des paramètres SMTP.

---


### 5. <a name="SECTION5"></a>OPTIONS DE CONFIGURATION

Ce qui suit est une liste des directives disponibles pour CIDRAM dans le fichier de configuration `config.yml`, avec une description de leur objectif et de leur fonction.

```
Configuration (v4)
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

#### « general » (Catégorie)
Configuration générale (toute configuration de base n'appartenant pas à d'autres catégories).

##### « stages » `[string]`
- Contrôles des étapes de la chaîne d'exécution (s'il est activé, si les erreurs sont enregistrées, etc.).

```
stages───[Activer cette étape ?]─[Enregistrer les erreurs générées lors de cette étape ?]─[Compter les infractions générées lors de cette étape dans la surveillance d'IP ?]
├─BanCheck ("Vérifier si l'adresse est interdite")
├─Tests ("Exécuter les tests des fichiers de signatures")
├─Modules ("Exécuter les modules")
├─SearchEngineVerification ("Exécuter la vérification des moteurs de recherche")
├─SocialMediaVerification ("Exécuter la vérification des médias sociaux")
├─OtherVerification ("Exécuter une autre vérification")
├─Aux ("Exécuter les règles auxiliaires")
├─Tracking ("Exécuter la surveillance d'IP")
├─RL ("Exécuter la limitation du débit")
├─CAPTCHA ("Déployer les CAPTCHA (requêtes bloquées)")
├─Reporting ("Traiter les rapports")
├─Statistics ("Mettre à jour les statistiques")
├─Webhooks ("Exécuter les webhooks")
├─TriggerNotifications ("Traiter la file d'attente des e-mails de notification de déclenchement")
├─PrepareFields ("Préparer les champs pour la sortie et les journaux")
├─Output ("Générer une sortie (requêtes bloquées)")
├─WriteLogs ("Enregistrer dans les journaux (requêtes bloquées)")
├─Terminate ("Terminer la requête (requêtes bloquées)")
├─AuxRedirect ("Rediriger selon les règles auxiliaires")
└─NonBlockedCAPTCHA ("Déployer les CAPTCHA (requêtes non bloquées)")
```

##### « fields » `[string]`
- Contrôles des champs lors d'un événement de blocage (lorsqu'une requête est bloquée).

```
fields───[Inclure ce champ dans les journaux ?]─[Inclure ce champ sur la page « accès refusé » ?]─[Omettre ce champ lorsqu'il est vide ?]
├─ID ("ID")
├─ScriptIdent ("Version du script")
├─DateTime ("Date/Heure")
├─IPAddr ("Adresse IP")
├─IPAddrResolved ("Adresse IP (résolue)")
├─Query ("Chaîne de requête")
├─Referrer ("Referrer")
├─UA ("Agent utilisateur")
├─UALC ("Agent utilisateur (minuscule)")
├─SignatureCount ("Nombre de signatures")
├─Signatures ("Références des signatures")
├─WhyReason ("Motif du blocage")
├─ReasonMessage ("Motif du blocage (détaillé)")
├─rURI ("URI reconstruit")
├─Infractions ("Infractions")
├─ASNLookup ("** Recherche d'ASN")
├─CCLookup ("** Recherche de code de pays")
├─Verified ("Identité vérifiée")
├─Expired ("Expiré")
├─Ignored ("Ignoré")
├─Request_Method ("Méthode de requête")
├─Protocol ("Protocole")
├─SEC_CH_UA_PLATFORM ("!! SEC_CH_UA_PLATFORM")
├─SEC_CH_UA_MOBILE ("!! SEC_CH_UA_MOBILE")
├─SEC_CH_UA ("!! SEC_CH_UA")
├─Hostname ("Nom d'hôte")
├─CAPTCHA ("État du CAPTCHA")
├─Inspection ("* Inspection des conditions")
└─ClientL10NAccepted ("Résolution linguistique")
```

* Destiné uniquement au débogage des règles auxiliaires. Non affiché pour les utilisateurs bloqués.

** La fonctionnalité de recherche ASN est nécessaire (par exemple, via le module BGPView, IP-API, IP2Location.io ou VPNDetection).

!! Il s'agit d'une indication client à faible entropie. Les indications client sont une technologie web expérimentale récente qui n'est pas encore largement prise en charge par tous les navigateurs et les principaux clients. *Voir : <a href="https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Sec-CH-UA#browser_compatibility" dir="ltr" hreflang="en-US" rel="noopener noreferrer external" target="_blank">Sec-CH-UA - HTTP | MDN</a>.* Bien que les indications client puissent être utiles pour la prise d'empreinte numérique, comme elles ne sont pas largement prises en charge, leur présence dans les requêtes ne doit être ni présumée ni jugée fiable (c'est-à-dire que bloquer en fonction de leur absence est une mauvaise idée).

##### « timezone » `[string]`
- Ceci est utilisé pour spécifier le fuseau horaire à utiliser (par exemple, Africa/Cairo, America/New_York, Asia/Tokyo, Australia/Perth, Europe/Berlin, Pacific/Guam, etc.). Spécifiez « SYSTEM » pour laisser PHP gérer cela automatiquement pour vous.

```
timezone
├─SYSTEM ("Utilisez le fuseau horaire par défaut du système.")
├─UTC ("UTC")
└─…Autre
```

##### « time_offset » `[int]`
- Décalage horaire en minutes.

##### « time_format » `[string]`
- Le format de notation de la date/heure utilisé par CIDRAM. Des options supplémentaires peuvent être ajoutées sur demande.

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
└─…Autre
```

__*Espace réservé – Explication – Exemple basé sur 2024-04-30T18:27:49+08:00.*__<br />
`{yyyy}` – L'année – Par exemple, 2024.<br />
`{yy}` – L'année abrégée – Par exemple, 24.<br />
`{Mon}` – Le nom abrégé du mois (en anglais) – Par exemple, Apr.<br />
`{mm}` – Le mois avec des zéros non significatifs – Par exemple, 04.<br />
`{m}` – Le mois – Par exemple, 4.<br />
`{Day}` – Le nom abrégé du jour (en anglais) – Par exemple, Tue.<br />
`{dd}` – Le jour avec des zéros non significatifs – Par exemple, 30.<br />
`{d}` – Le jour – Par exemple, 30.<br />
`{hh}` – L'heure avec des zéros non significatifs (utilise le format 24 heures) – Par exemple, 18.<br />
`{h}` – L'heure (utilise le format 24 heures) – Par exemple, 18.<br />
`{ii}` – La minute avec des zéros non significatifs – Par exemple, 27.<br />
`{i}` – La minute – Par exemple, 27.<br />
`{ss}` – La seconde avec des zéros non significatifs – Par exemple, 49.<br />
`{s}` – La seconde – Par exemple, 49.<br />
`{tz}` – Le fuseau horaire (sans deux points) – Par exemple, +0800.<br />
`{t:z}` – Le fuseau horaire (avec deux points) – Par exemple, +08:00.

##### « ipaddr » `[string]`
- Où trouver l'adresse IP des requêtes ? Utile pour des services tels que Cloudflare. Défaut = REMOTE_ADDR. AVERTISSEMENT : Ne modifiez pas ceci si vous ne comprenez pas les conséquences.

```
ipaddr
├─HTTP_INCAP_CLIENT_IP ("HTTP_INCAP_CLIENT_IP (Incapsula)")
├─HTTP_CF_CONNECTING_IP ("HTTP_CF_CONNECTING_IP (Cloudflare)")
├─CF-Connecting-IP ("CF-Connecting-IP (Cloudflare)")
├─HTTP_X_FORWARDED_FOR ("HTTP_X_FORWARDED_FOR (Cloudbric)")
├─X-Forwarded-For ("X-Forwarded-For (Squid)")
├─Forwarded ("Forwarded")
├─REMOTE_ADDR ("REMOTE_ADDR (Défaut)")
└─…Autre
```

Voir également :
- [NGINX Reverse Proxy](https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/)
- [Squid forwarded_for configuration directive](https://www.squid-cache.org/Doc/config/forwarded_for/)
- [Forwarded - HTTP \| MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Forwarded)

##### « http_response_header_code » `[int]`
- Quel message d'état HTTP devrait être envoyé par CIDRAM lors du blocage des requêtes ?

```
http_response_header_code───[Défaut]─[Légal]─[Interdit]
├─200 ("200 OK"): Le moins robuste, mais le plus convivial. Les requêtes automatisées
│ interpréteront très probablement cette réponse comme une indication de
│ réussite de la requête. Recommandé pour les requêtes non bloquées.
├─403 ("403 Forbidden (Interdit)"): Plus robuste, mais moins convivial. Recommandé pour la plupart des
│ circonstances générales.
├─410 ("410 Gone (Disparu)"): Peut causer des problèmes lors de la résolution des faux positifs, car
│ certains navigateurs mettront en cache ce message d'état et n'enverront pas
│ de requêtes ultérieures, même après avoir été débloquées. Peut être
│ le plus préférable dans certains contextes, pour certains types de trafic.
├─418 ("418 I'm a teapot (Je suis une théière)"): Fait référence à une blague du poisson d'avril (<a
│ href="https://tools.ietf.org/html/rfc2324" dir="ltr" hreflang="en-US"
│ rel="noopener noreferrer external" target="_blank">RFC 2324</a>). Il est
│ très peu probable qu'il soit compris par un client, un bot, un navigateur,
│ ou autre. Fourni pour le divertissement et la commodité, mais
│ généralement pas recommandé.
├─451 ("451 Unavailable For Legal Reasons (Indisponible pour des raisons légales)"): Recommandé en cas de blocage principalement pour des raisons légales. Non
│ recommandé dans d'autres contextes.
└─503 ("503 Service Unavailable (Service indisponible)"): Le plus robuste, mais le moins convivial. Recommandé en cas d'attaque, ou
  face à un trafic indésirable extrêmement persistant.
```

__1.__ Lorsque le « mode silencieux » est activé, le message d'état HTTP défini par `general➡silent_mode_response_header_code` sera utilisé (ceci a la plus haute priorité).

__2.__ Lorsque l'entité requérante a été interdit en raison d'un dépassement de la limite d'infraction, le message d'état HTTP pour « interdit » sera utilisé.

__3.__ En cas de blocage dû à une limitation du débit, 429 sera utilisé, ou en cas de blocage dû à des conflits de ressources, le message d'état HTTP défini par `signatures➡conflict_response` sera utilisé (la limitation du débit et les conflits de ressources ont la même priorité dans ce contexte).

__4.__ Lorsqu'il est bloqué en raison d'une règle auxiliaire qui définit un « remplacement du code d'état HTTP », ce remplacement du code d'état HTTP sera utilisé.

__5.__ Lorsqu'il est bloqué pour des raisons juridiques (c'est-à-dire lorsqu'il est bloqué en raison d'une signature personnalisée qui utilise le mot abrégé « légal »), le message d'état HTTP pour « légal » sera utilisé.

__6.__ Pour toutes les autres requêtes bloquées, le message d'état HTTP pour « défaut » sera utilisé (ceci a la plus basse priorité).

##### « silent_mode » `[string]`
- CIDRAM doit-il rediriger silencieusement les tentatives d'accès bloquées au lieu d'afficher la page « accès refusé » ? Si oui, spécifiez l'emplacement pour rediriger les tentatives d'accès bloquées. Sinon, laissez cette variable vide.

##### « silent_mode_response_header_code » `[int]`
- Quel message d'état HTTP devrait être envoyé par CIDRAM lors de la redirection silencieuse des tentatives d'accès bloquées ?

```
silent_mode_response_header_code
├─301 ("301 Moved Permanently (Déplacé définitivement)"): Indique au client que la redirection est PERMANENTE, et que la méthode de
│ requête utilisée pour la redirection PEUT être différente de la méthode
│ de requête utilisée pour la requête initiale.
├─302 ("302 Found (Trouvé)"): Indique au client que la redirection est TEMPORAIRE, et que la méthode de
│ requête utilisée pour la redirection PEUT être différente de la méthode
│ de requête utilisée pour la requête initiale.
├─307 ("307 Temporary Redirect (Redirection temporaire)"): Indique au client que la redirection est TEMPORAIRE, et que la méthode de
│ requête utilisée pour la redirection ne peut PAS être différente de la
│ méthode de requête utilisée pour la requête initiale.
└─308 ("308 Permanent Redirect (Redirection permanente)"): Indique au client que la redirection est PERMANENTE, et que la méthode de
  requête utilisée pour la redirection ne peut PAS être différente de la
  méthode de requête utilisée pour la requête initiale.
```

Quelle que soit la manière dont nous donnons des instructions au client, il est important de se rappeler que nous n'avons aucun contrôle sur ce que le client choisit de faire, et qu'il n'y a aucune garantie que le client honorera nos instructions.

##### « lang » `[string]`
- Spécifiez la langue par défaut pour CIDRAM.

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

##### « lang_override » `[bool]`
- Localiser selon HTTP_ACCEPT_LANGUAGE autant que possible ? True = Oui [Défaut] ; False = Non.

##### « numbers » `[string]`
- Comment préférez-vous que les nombres soient affichés ? Sélectionnez l'exemple qui vous paraît le plus approprié.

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

##### « emailaddr » `[string]`
- Si vous le souhaitez, vous pouvez fournir ici une adresse e-mail à communiquer aux utilisateurs lorsqu'ils sont bloqués, afin qu'ils l'utilisent comme point de contact pour obtenir de l'aide au cas où ils seraient bloqués par erreur. AVERTISSEMENT : toute adresse e-mail que vous fournissez ici sera presque certainement récupérée par des robots de spam et des scrapers. Si vous choisissez d'en fournir une, il est fortement recommandé d'utiliser une adresse jetable ou une adresse pour laquelle la réception de spam n'a pas d'importance (c'est-à-dire pas votre adresse personnelle ou professionnelle principale).

##### « emailaddr_display_style » `[string]`
- Comment préférez-vous que l'adresse électronique soit présentée aux utilisateurs ?

```
emailaddr_display_style
├─default ("Lien cliquable")
└─noclick ("Texte non cliquable")
```

##### « default_dns » `[string]`
- Une liste de serveurs DNS à utiliser pour les recherches de noms d'hôte. AVERTISSEMENT : Ne modifiez pas ceci si vous ne comprenez pas les conséquences.

__FAQ.__ *<a href="https://github.com/CIDRAM/Docs/blob/master/readme.fr.md#user-content-WHAT_CAN_I_USE_FOR_DEFAULT_DNS" hreflang="fr-FR">Que puis-je utiliser pour « default_dns » ?</a>*

##### « default_algo » `[string]`
- Définit quel algorithme utiliser pour tous les mots de passe et les sessions à l'avenir.

```
default_algo
├─PASSWORD_DEFAULT ("PASSWORD_DEFAULT")
├─PASSWORD_BCRYPT ("PASSWORD_BCRYPT")
├─PASSWORD_ARGON2I ("PASSWORD_ARGON2I")
└─PASSWORD_ARGON2ID ("PASSWORD_ARGON2ID (PHP >= 7.3.0)")
```

##### « statistics » `[string]`
- Contrôle les informations statistiques à suivre.

```
statistics───[IPv4]─[IPv6]─[Autre]
├─Blocked ("Requêtes bloquées")
├─Banned ("Requêtes interdites")
├─Passed ("Requêtes passées")
├─ReportOK ("Requêtes signalées aux API externes – D'accord")
└─ReportFailed ("Requêtes signalées aux API externes – Échec")
```

Remarque : Le suivi des statistiques pour les règles auxiliaires peut être contrôlé à partir de la page des règles auxiliaires.

##### « statistics_captchas » `[string]`
- Contrôle les informations statistiques à suivre pour les CAPTCHA.

```
statistics_captchas───[Échec]─[Passé]─[Servi]
├─HCaptcha ("hCaptcha")
├─FriendlyCaptcha ("Friendly Captcha")
└─CloudflareTurnstile ("Cloudflare Turnstile")
```

Remarque : Le suivi des statistiques pour les règles auxiliaires peut être contrôlé à partir de la page des règles auxiliaires.

##### « force_hostname_lookup » `[bool]`
- Forcer les recherches de nom d'hôte ? True = Oui ; False = Non [Défaut]. Les recherches de nom d'hôte sont normalement effectuées « au besoin », mais peuvent être forcées pour toutes les requêtes. Cela peut être utile pour fournir des informations plus détaillées dans les fichiers journaux, mais peut également avoir un effet légèrement négatif sur les performances.

##### « allow_gethostbyaddr_lookup » `[bool]`
- Autoriser les recherches par gethostbyaddr lorsque UDP est indisponible ? True = Oui [Défaut] ; False = Non.

Remarque : Les recherches IPv6 peuvent ne pas fonctionner correctement sur certains systèmes 32 bits.

##### « disabled_channels » `[string]`
- Ceci peut être utilisé pour empêcher CIDRAM d'utiliser des canaux particuliers lors de l'envoi de requêtes (par exemple, lors de la mise à jour, lors de l'extraction de métadonnées de composant, etc.).

```
disabled_channels
├─GitHub ("<span class="origin bgHRdBl">US</span> GitHub")
├─BitBucket ("<span class="origin bgHRdBl">US</span> BitBucket")
├─Codeberg ("<span class="origin bgVBkRd fgYlw">DE</span> Codeberg")
└─GoogleDNS ("<span class="origin bgHRdBl">US</span> GoogleDNS")
```

##### « request_proxy » `[string]`
- Si vous souhaitez que les requêtes sortantes soient envoyées via un proxy, spécifiez ce proxy ici. Sinon, laissez ce champ vide.

##### « request_proxyauth » `[string]`
- Si vous envoyez des requêtes sortantes via un proxy et si ce proxy nécessite un nom d'utilisateur et un mot de passe, spécifiez ce nom d'utilisateur et ce mot de passe ici (par exemple, `user:pass`). Sinon, laissez ce champ vide.

##### « default_timeout » `[int]`
- Délai d'attente par défaut à utiliser pour les requêtes externes ? Défaut = 12 secondes.

##### « sensitive » `[string]`
- Une liste de chemins à considérer comme des pages sensibles. Chaque chemin listé sera vérifié par rapport à l'URI reconstruit si nécessaire. Un chemin qui commence par une barre oblique sera traité comme un littéral, et mis en correspondance à partir du composant de chemin de la requête. Sinon, un chemin qui commence par un caractère non alphanumérique, et se termine par ce même caractère (ou ce même caractère plus un indicateur « i » facultatif) sera traité comme une expression régulière. Tout autre type de chemin sera traité comme un littéral, et peut correspondre à partir de n'importe quelle partie de l'URI. Le fait qu'un chemin soit considéré comme une page sensible peut affecter le comportement de certains modules, mais n'a aucun effet autrement.

##### « email_notification_address » `[string]`
- Si vous avez choisi de recevoir des notifications de CIDRAM par e-mail, par exemple, lorsque des règles auxiliaires spécifiques sont déclenchées, vous pouvez spécifier ici l'adresse du destinataire de ces notifications.

##### « email_notification_name » `[string]`
- Si vous avez choisi de recevoir des notifications de CIDRAM par e-mail, par exemple, lorsque des règles auxiliaires spécifiques sont déclenchées, vous pouvez spécifier ici le nom du destinataire de ces notifications.

##### « email_notification_when » `[string]`
- Quand envoyer les notifications après leur génération.

```
email_notification_when
├─Immediately ("Immédiatement.")
├─After24Hours ("Après 24 heures, regroupées (ou lorsqu'elles sont déclenchées manuellement, par exemple via cron).")
└─ManuallyOnly ("Seulement lorsqu'elles sont déclenchées manuellement (par exemple via cron).")
```

#### « components » (Catégorie)
Configuration pour l'activation et la désactivation des composants utilisés par le CIDRAM. Généralement rempli par la page des mises à jour, mais peut également être géré à partir d'ici pour un contrôle plus précis et pour les composants personnalisés non reconnus par la page des mises à jour.

##### « ipv4 » `[string]`
- Fichiers de signatures IPv4.

##### « ipv6 » `[string]`
- Fichiers de signatures IPv6.

##### « modules » `[string]`
- Modules.

##### « imports » `[string]`
- Importations. Généralement utilisé pour fournir les informations de configuration d'un composant à CIDRAM.

##### « events » `[string]`
- Gestionnaires d'événements. Généralement utilisé pour modifier la façon dont CIDRAM se comporte en interne ou pour fournir des fonctionnalités supplémentaires.

#### « logging » (Catégorie)
Configuration liée à la journalisation (à l'exclusion de ce qui est applicable aux autres catégories).

##### « standard_log » `[string]`
- Un fichier lisible par un humain pour l'enregistrement de toutes les tentatives d'accès bloquées. Spécifiez un fichier, ou laissez vide pour désactiver.

Conseil utile : vous pouvez joindre des informations de date et d'heure aux noms des fichiers journaux à l'aide d'espaces réservés du format horaire. Les espaces réservés du format horaire disponibles sont affichés dans <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a>.

##### « apache_style_log » `[string]`
- Un fichier dans le style d'Apache pour l'enregistrement de toutes les tentatives d'accès bloquées. Spécifiez un fichier, ou laissez vide pour désactiver.

Conseil utile : vous pouvez joindre des informations de date et d'heure aux noms des fichiers journaux à l'aide d'espaces réservés du format horaire. Les espaces réservés du format horaire disponibles sont affichés dans <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a>.

##### « serialised_log » `[string]`
- Un fichier sérialisé pour l'enregistrement de toutes les tentatives d'accès bloquées. Spécifiez un fichier, ou laissez vide pour désactiver.

Conseil utile : vous pouvez joindre des informations de date et d'heure aux noms des fichiers journaux à l'aide d'espaces réservés du format horaire. Les espaces réservés du format horaire disponibles sont affichés dans <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a>.

##### « error_log » `[string]`
- Un fichier pour l'enregistrement des erreurs non fatales détectées. Spécifiez un fichier, ou laissez vide pour désactiver.

Conseil utile : vous pouvez joindre des informations de date et d'heure aux noms des fichiers journaux à l'aide d'espaces réservés du format horaire. Les espaces réservés du format horaire disponibles sont affichés dans <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a>.

##### « outbound_request_log » `[string]`
- Un fichier pour l'enregistrement des résultats de toutes les requêtes sortantes. Spécifiez un fichier, ou laissez vide pour désactiver.

Conseil utile : vous pouvez joindre des informations de date et d'heure aux noms des fichiers journaux à l'aide d'espaces réservés du format horaire. Les espaces réservés du format horaire disponibles sont affichés dans <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a>.

##### « report_log » `[string]`
- Un fichier pour l'enregistrement des rapports envoyés aux API externes. Spécifiez un fichier, ou laissez vide pour désactiver.

Conseil utile : vous pouvez joindre des informations de date et d'heure aux noms des fichiers journaux à l'aide d'espaces réservés du format horaire. Les espaces réservés du format horaire disponibles sont affichés dans <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a>.

##### « truncate » `[string]`
- Tronquer les fichiers journaux lorsqu'ils atteignent une certaine taille ? La valeur est la taille maximale en o/Ko/Mo/Go/To que peut atteindre un fichier journal avant d'être tronqué. La valeur par défaut de 0Ko désactive la troncature (les fichiers journaux peuvent croître indéfiniment). Remarque : S'applique aux fichiers journaux individuels ! La taille des fichiers journaux n'est pas considérée collectivement.

##### « log_rotation_limit » `[int]`
- La rotation du journal limite le nombre de fichiers journaux qui doivent exister à un moment donné. Lorsque de nouveaux fichiers journaux sont créés, si le nombre total de fichiers journaux dépasse la limite spécifiée, l'action spécifiée sera effectuée. Vous pouvez spécifier la limite souhaitée ici. Une valeur de 0 désactivera la rotation du journal.

##### « log_rotation_action » `[string]`
- La rotation du journal limite le nombre de fichiers journaux qui doivent exister à un moment donné. Lorsque de nouveaux fichiers journaux sont créés, si le nombre total de fichiers journaux dépasse la limite spécifiée, l'action spécifiée sera effectuée. Vous pouvez spécifier l'action souhaitée ici.

```
log_rotation_action
├─Delete ("Supprimer les fichiers journaux les plus anciens, jusqu'à ce que la limite ne soit plus dépassée.")
└─Archive ("Archiver d'abord, puis supprimer les fichiers journaux les plus anciens, jusqu'à ce que la limite ne soit plus dépassée.")
```

##### « log_banned_ips » `[bool]`
- Inclure les requêtes bloquées provenant d'IP interdites dans les fichiers journaux ? True = Oui [Défaut] ; False = Non.

##### « log_sanitisation » `[bool]`
- Lorsque vous utilisez la page des fichiers journaux pour afficher les données de journaux, CIDRAM assainit les données de journaux avant de les afficher, pour protéger les utilisateurs contre les attaques XSS et autres menaces potentielles que les données de journalisation peuvent contenir. Cependant, par défaut, les données ne sont pas assainies lors de la journalisation. Cela garantit que les données de journalisation sont conservées avec précision, pour faciliter toute analyse heuristique qui pourrait être nécessaire à l'avenir. Si un utilisateur lit les données de journalisation à l'aide d'outils externes qui n'effectuent pas leur propre processus d'assainissement, il pourrait être exposé à des attaques XSS. Si nécessaire, vous pouvez modifier le comportement par défaut à l'aide de cette directive de configuration. True = Assainir les données lors de la journalisation (les données sont moins bien préservées, mais le risque XSS est plus faible). False = Ne pas assainir les données lors de la journalisation (les données sont mieux préservées, mais le risque XSS est plus élevé) [Défaut].

#### « frontend » (Catégorie)
Configuration pour l'accès frontal.

##### « frontend_log » `[string]`
- Fichier pour l'enregistrement des tentatives de connexion à l'accès frontal. Spécifiez un fichier, ou laissez vide pour désactiver.

Conseil utile : vous pouvez joindre des informations de date et d'heure aux noms des fichiers journaux à l'aide d'espaces réservés du format horaire. Les espaces réservés du format horaire disponibles sont affichés dans <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a>.

##### « signatures_update_event_log » `[string]`
- Un fichier pour la journalisation lorsque les signatures sont mises à jour via la page des mises à jour. Spécifiez un fichier, ou laissez vide pour désactiver.

Conseil utile : vous pouvez joindre des informations de date et d'heure aux noms des fichiers journaux à l'aide d'espaces réservés du format horaire. Les espaces réservés du format horaire disponibles sont affichés dans <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a>.

##### « max_login_attempts » `[int]`
- Nombre maximal de tentatives de connexion (l'accès frontal). Défaut = 5.

##### « theme » `[string]`
- Le thème à utiliser pour l'accès frontal.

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
└─…Autre
```

##### « theme_mode » `[string]`
- Le mode pour le thème à utiliser pour l'accès frontal.

```
theme_mode
├─normal ("Normal")
└─inverted ("Inversé")
```

##### « magnification » `[float]`
- Grossissement des polices. Défaut = 1.

##### « custom_header » `[string]`
- Inséré en tant que HTML au tout début de toutes les pages frontales. Cela peut être utile si vous souhaitez inclure un logo de site web, un en-tête personnalisé, des scripts, ou similaires sur toutes ces pages.

##### « custom_footer » `[string]`
- Inséré en tant que HTML au tout bas de toutes les pages frontales. Cela peut être utile si vous souhaitez inclure une mention légale, un lien de contact, des informations commerciales, ou similaires sur toutes ces pages.

##### « remotes » `[string]`
- Une liste des adresses utilisées par la page des mises à jour pour obtenir les métadonnées des composants. Cela peut devoir être ajusté lors du passage à une nouvelle version majeure, ou lors de l'ajout d'une nouvelle source de mises à jour, mais dans des circonstances normales, il doit être laissé tel quel.

##### « enable_two_factor » `[bool]`
- Cette directive détermine s'il faut utiliser 2FA pour les comptes frontaux.

#### « signatures » (Catégorie)
Configuration pour les signatures, fichiers de signatures, modules, etc.

##### « shorthand » `[string]`
- Contrôle ce qu'il faut faire avec une requête lorsqu'il y a une correspondance positive avec une signature qui utilise les mots abrégés donnés.

```
shorthand───[Bloquez-le.]─[Profilez-le.]─[Lorsqu'il est bloqué, supprime le modèle de sortie.]
├─Attacks ("Attaques")
├─Bogon ("⁰ IP bogon")
├─Cloud ("Service de cloud")
├─Generic ("Générique")
├─Legal ("¹ Légal")
├─Malware ("Logiciels malveillants")
├─Proxy ("² Proxy")
├─Spam ("Spam")
├─Banned ("³ Interdit")
├─BadIP ("³ IP invalide")
├─RL ("³ Débit limité")
├─Conflict ("³ Conflit")
└─Other ("⁴ Autre")
```

__0.__ Si votre site web a besoin d'accès via LAN ou localhost, ne bloquez pas cela. Sinon, vous pouvez bloquer cela.

__1.__ Aucun des fichiers de signatures par défaut n'utilise cela, mais il est néanmoins pris en charge au cas où cela serait utile à certains utilisateurs.

__2.__ Si vous avez besoin que les utilisateurs puissent accéder à votre site web via des proxys, ne bloquez pas cela. Sinon, vous pouvez bloquer cela.

__3.__ L'utilisation directe dans les signatures n'est pas prise en charge, mais il peut être invoqué par d'autres moyens dans des circonstances particulières.

__4.__ Fait référence aux cas où les mots abrégés ne sont pas du tout utilisés, ou ne sont pas reconnus par le CIDRAM.

__Un par signature.__ Une signature peut invoquer plusieurs profils, mais ne peut utiliser qu'un seul mot abrégé. Il est possible que plusieurs mots abrégés soient appropriés, mais comme un seul peut être utilisé, nous nous efforçons de toujours n'utiliser que le plus approprié.

__Priorité.__ Une option sélectionnée est toujours prioritaire sur une option non sélectionnée. Par exemple, si plusieurs mots abrégés sont en jeu mais qu'un seul d'entre eux est défini comme étant bloqué, la requête sera toujours bloquée.

__Points de terminaison humains et services de cloud.__ Service de cloud peut faire référence aux fournisseurs d'hébergement web, aux fermes de serveurs, aux centres de données ou à d'autres fournisseurs similaires. Un point de terminaison humain désigne un moyen par lequel un humain accède à Internet, par exemple via un fournisseur d'accès à Internet. Un réseau ne fournit généralement que l'un ou l'autre, mais peut parfois fournir les deux. Nous visons à ne jamais identifier de points de terminaison humains potentiels comme des services de cloud. Par conséquent, un service de cloud peut être identifié comme autre chose si sa plage est partagée avec des points de terminaison humains connus. À l'inverse, nous visons à toujours identifier comme services de cloud ceux dont les plages ne sont partagées avec aucun point de terminaison humain connu. Par conséquent, une requête explicitement identifiée comme provenant d'un service de cloud ne partage probablement pas sa plage avec des points de terminaison humains connus. De même, une requête explicitement identifiée comme relevant des attaques ou du spam risque fort de la partager. Cela dit, Internet est toujours en mouvement, les objectifs des réseaux changent avec le temps et les plages sont constamment achetées ou vendues ; soyez donc attentif aux faux positifs.

##### « default_tracktime » `[string]`
- La durée pendant laquelle les adresses IP doivent être suivies. Défaut = 7d0°0′0″ (1 semaine).

##### « infraction_limit » `[int]`
- Nombre maximal d'infractions qu'une IP est autorisée à engager avant d'être interdite par la surveillance des IP. Défaut = 10.

##### « tracking_override » `[bool]`
- Autoriser les modules à remplacer les options de suivi ? True = Oui [Défaut] ; False = Non.

##### « conflict_response » `[int]`
- Lorsqu'il y a trop de tentatives simultanées pour accéder aux mêmes ressources (par exemple, des requêtes simultanées à plusieurs processus PHP sur la même machine pour les mêmes ressources), certaines de ces tentatives peuvent échouer. Dans le cas rare et peu probable où cela affecte les fichiers de signatures ou les modules, CIDRAM peut être empêché de prendre une décision efficace concernant la requête. Dans un tel cas, la requête doit-elle être bloquée, et quel message d'état HTTP CIDRAM doit-il envoyer ?

```
conflict_response
├─0 ("Ne bloquez pas la requête."): Si vous préférez que les requêtes ne soient bloquées que lorsque vous
│ êtes certain qu'elles sont malveillantes, ou si vous préférez minimiser
│ les faux positifs (au prix d'un trafic indésirable qui passe
│ occasionnellement), choisissez cette option. Si vous préférez que les
│ requêtes soient bloquées si vous n'êtes pas certain qu'elles sont
│ bénignes, ou si vous préférez un blocage plus strict (au prix de faux
│ positifs occasionnels), choisissez l'une des autres options disponibles.
├─409 ("409 Conflit"): Recommandé pour les conflits de ressources (par exemple, conflits de
│ fusion, conflits d'accès aux fichiers, etc.). Non recommandé dans d'autres
│ contextes.
└─429 ("429 Too Many Requests (Trop de requêtes)"): Recommandé pour la limitation du débit, en cas d'attaques DDoS, et pour la
  prévention des attaques par inondation. Non recommandé dans d'autres
  contextes.
```

#### « verification » (Catégorie)
Configuration pour vérifier d'où proviennent les requêtes.

##### « search_engines » `[string]`
- Contrôles pour vérifier les requêtes des moteurs de recherche.

```
search_engines───[Essayer de vérifier ?]─[Bloquer les négatifs ?]─[Bloquer les requêtes non vérifiées ?]─[Autoriser les contournements en un seul coup ?]─[Annuler la surveillance des positifs ?]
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

__Que sont les « positifs » et les « négatifs » ?__ Lors de la vérification de l'identité présentée par une requête, un résultat réussi peut être qualifié de « positif » ou de « négatif ». Lorsque l'identité présentée est confirmée comme étant la véritable identité, le résultat est qualifié de « positif ». Lorsque l'identité présentée s'avère falsifiée, il est qualifié de « négatif ». Cependant, un résultat infructueux (par exemple, la vérification échoue, ou la véracité de l'identité présentée ne peut pas être déterminée) n'est qualifié ni de « positif » ni de « négatif » ; il est simplement qualifié de non vérifié. Lorsqu'aucune tentative de vérification de l'identité présentée par une requête n'est effectuée, la requête est également qualifiée de non vérifiée. Ces termes n'ont de sens que dans le contexte où l'identité présentée par une requête est reconnue, et où la vérification est donc possible. Lorsque l'identité présentée ne correspond pas aux options décrites ci-dessus, ou lorsqu'aucune identité n'est présentée, ces options deviennent sans objet.

__Que sont les « contournements en un seul coup » ?__ Dans certains cas, une requête vérifiée positivement peut tout de même être bloquée en raison des fichiers de signatures, des modules ou d'autres conditions de la requête, et des contournements peuvent être nécessaires pour éviter les faux positifs. Lorsqu'un contournement est destiné à traiter exactement une infraction, il peut être qualifié de « contournement en un seul coup ».

* Cette option a un contournement correspondant sous `bypasses➡used`. Il est recommandé de s'assurer que la case à cocher pour le contournement correspondant est cochée de la même manière que la case à cocher pour tenter de vérifier cette option.

##### « social_media » `[string]`
- Contrôles pour vérifier les requêtes des plateformes de médias sociaux.

```
social_media───[Essayer de vérifier ?]─[Bloquer les négatifs ?]─[Bloquer les requêtes non vérifiées ?]─[Autoriser les contournements en un seul coup ?]─[Annuler la surveillance des positifs ?]
├─Embedly ("* Embedly")
├─Facebook ("** Facebook")
├─Pinterest ("* Pinterest")
├─Snapchat ("* Snapchat")
└─Twitterbot ("*!! Twitterbot")
```

__Que sont les « positifs » et les « négatifs » ?__ Lors de la vérification de l'identité présentée par une requête, un résultat réussi peut être qualifié de « positif » ou de « négatif ». Lorsque l'identité présentée est confirmée comme étant la véritable identité, le résultat est qualifié de « positif ». Lorsque l'identité présentée s'avère falsifiée, il est qualifié de « négatif ». Cependant, un résultat infructueux (par exemple, la vérification échoue, ou la véracité de l'identité présentée ne peut pas être déterminée) n'est qualifié ni de « positif » ni de « négatif » ; il est simplement qualifié de non vérifié. Lorsqu'aucune tentative de vérification de l'identité présentée par une requête n'est effectuée, la requête est également qualifiée de non vérifiée. Ces termes n'ont de sens que dans le contexte où l'identité présentée par une requête est reconnue, et où la vérification est donc possible. Lorsque l'identité présentée ne correspond pas aux options décrites ci-dessus, ou lorsqu'aucune identité n'est présentée, ces options deviennent sans objet.

__Que sont les « contournements en un seul coup » ?__ Dans certains cas, une requête vérifiée positivement peut tout de même être bloquée en raison des fichiers de signatures, des modules ou d'autres conditions de la requête, et des contournements peuvent être nécessaires pour éviter les faux positifs. Lorsqu'un contournement est destiné à traiter exactement une infraction, il peut être qualifié de « contournement en un seul coup ».

* Cette option a un contournement correspondant sous `bypasses➡used`. Il est recommandé de s'assurer que la case à cocher pour le contournement correspondant est cochée de la même manière que la case à cocher pour tenter de vérifier cette option.

** La fonctionnalité de recherche ASN est nécessaire (par exemple, via le module BGPView, IP-API, IP2Location.io ou VPNDetection).

*!! Forte probabilité de provoquer des faux positifs en raison de iMessage.

##### « other » `[string]`
- Contrôles pour vérifier d'autres types de requêtes lorsque cela est possible.

```
other───[Essayer de vérifier ?]─[Bloquer les négatifs ?]─[Bloquer les requêtes non vérifiées ?]─[Autoriser les contournements en un seul coup ?]─[Annuler la surveillance des positifs ?]
├─AdSense ("AdSense")
├─AmazonAdBot ("* AmazonAdBot")
├─ChatGPT-User ("!! ChatGPT-User")
├─GPTBot ("!! GPTBot")
├─OAI-SearchBot ("!! OAI-SearchBot")
└─UptimeRobot ("UptimeRobot")
```

__Que sont les « positifs » et les « négatifs » ?__ Lors de la vérification de l'identité présentée par une requête, un résultat réussi peut être qualifié de « positif » ou de « négatif ». Lorsque l'identité présentée est confirmée comme étant la véritable identité, le résultat est qualifié de « positif ». Lorsque l'identité présentée s'avère falsifiée, il est qualifié de « négatif ». Cependant, un résultat infructueux (par exemple, la vérification échoue, ou la véracité de l'identité présentée ne peut pas être déterminée) n'est qualifié ni de « positif » ni de « négatif » ; il est simplement qualifié de non vérifié. Lorsqu'aucune tentative de vérification de l'identité présentée par une requête n'est effectuée, la requête est également qualifiée de non vérifiée. Ces termes n'ont de sens que dans le contexte où l'identité présentée par une requête est reconnue, et où la vérification est donc possible. Lorsque l'identité présentée ne correspond pas aux options décrites ci-dessus, ou lorsqu'aucune identité n'est présentée, ces options deviennent sans objet.

__Que sont les « contournements en un seul coup » ?__ Dans certains cas, une requête vérifiée positivement peut tout de même être bloquée en raison des fichiers de signatures, des modules ou d'autres conditions de la requête, et des contournements peuvent être nécessaires pour éviter les faux positifs. Lorsqu'un contournement est destiné à traiter exactement une infraction, il peut être qualifié de « contournement en un seul coup ».

* Cette option a un contournement correspondant sous `bypasses➡used`. Il est recommandé de s'assurer que la case à cocher pour le contournement correspondant est cochée de la même manière que la case à cocher pour tenter de vérifier cette option.

!! La plupart des utilisateurs voudront probablement que cela soit bloqué, indépendamment du fait qu'il soit réel ou falsifié. Pour cela, laissez « essayer de vérifier » non sélectionné et sélectionnez « bloquer les requêtes non vérifiées ». Cependant, étant donné que certains utilisateurs peuvent souhaiter pouvoir vérifier ces requêtes (afin de bloquer les négatifs tout en autorisant les positifs), au lieu de bloquer ces requêtes via des modules, des options de traitement de ces requêtes sont fournies ici.

##### « adjust » `[string]`
- Contrôles pour ajuster d'autres fonctionnalités dans le contexte de la vérification.

```
adjust───[Supprimer hCaptcha]─[Supprimer Friendly Captcha]─[Supprimer Cloudflare Turnstile]
├─Negatives ("Négatifs bloqués")
└─NonVerified ("Non vérifiés bloqués")
```

#### « captcha » (Catégorie)
Configuration pour les CAPTCHA (fournit un moyen pour les humains de retrouver l'accès lorsqu'ils sont bloqués).

##### « usemode » `[int]`
- Quand faut-il offrir des CAPTCHA ? Vous pouvez spécifier ici le comportement préféré pour chaque fournisseur supporté.

```
usemode───[hCaptcha]─[Friendly Captcha]─[Cloudflare Turnstile]
├─0 (Jamais.)
├─1 (Seulement lorsqu'il est bloqué, dans la limite de signatures, et non interdit.)
├─2 (Seulement lorsqu'il est bloqué, spécialement marqué pour l'utilisation, dans la limite de signatures, et non interdit.)
├─3 (Seulement dans la limite de signatures, et non interdite (qu'elle soit bloquée ou non).)
├─4 (Seulement lorsqu'il n'est pas bloqué.)
├─5 (Seulement lorsqu'il n'est pas bloqué, ou lorsqu'il est spécialement marqué pour l'utilisation, dans la limite de signatures, et non interdit.)
└─6 (Seulement lorsqu'il n'est pas bloqué, lors de requêtes de pages sensibles.)
```

Remarque : Les requêtes sur liste blanche ou vérifiées et non bloquées n'ont jamais besoin de compléter un CAPTCHA.

À noter également : Les CAPTCHA peuvent fournir une couche de protection utile contre les bots et divers types de requêtes automatisées et malveillantes, mais ne fourniront aucune protection contre un humain malveillant.

Les requêtes peuvent être « marquées pour l'utilisation » via des règles auxiliaires.

Le caractère « sensible » d'une requête est déterminé par <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_sensitive">`general➡sensitive`</a>.

La « limite de signatures » est déterminée par <a onclick="javascript:toggleconfigNav('captchaRow','captchaShowLink')" href="#config_captcha_signature_limit">`captcha➡signature_limit`</a>.

##### « nonblocked_status_code » `[int]`
- Quel code d'état doit être utilisé lors de l'affichage des CAPTCHA sur des requêtes non bloquées ?

```
nonblocked_status_code───[hCaptcha]─[Friendly Captcha]─[Cloudflare Turnstile]
├─200 ("200 OK"): Le moins robuste, mais le plus convivial. Les requêtes automatisées
│ interpréteront très probablement cette réponse comme une indication de
│ réussite de la requête. Recommandé pour les requêtes non bloquées.
├─403 ("403 Forbidden (Interdit)"): Plus robuste, mais moins convivial. Recommandé pour la plupart des
│ circonstances générales.
├─418 ("418 I'm a teapot (Je suis une théière)"): Fait référence à une blague du poisson d'avril (<a
│ href="https://tools.ietf.org/html/rfc2324" dir="ltr" hreflang="en-US"
│ rel="noopener noreferrer external" target="_blank">RFC 2324</a>). Il est
│ très peu probable qu'il soit compris par un client, un bot, un navigateur,
│ ou autre. Fourni pour le divertissement et la commodité, mais
│ généralement pas recommandé.
├─429 ("429 Too Many Requests (Trop de requêtes)"): Recommandé pour la limitation du débit, en cas d'attaques DDoS, et pour la
│ prévention des attaques par inondation. Non recommandé dans d'autres
│ contextes.
└─451 ("451 Unavailable For Legal Reasons (Indisponible pour des raisons légales)"): Recommandé en cas de blocage principalement pour des raisons légales. Non
  recommandé dans d'autres contextes.
```

##### « api » `[string]`
- Quelle API utiliser ?

```
api───[hCaptcha]─[Friendly Captcha]─[Cloudflare Turnstile]
├─v0 ("v0")
├─v1 ("v1")
├─Invisible ("v1 (Invisible)")
└─v2 ("v2")
```

##### « messages » `[string]`
- Messages à afficher à côté des CAPTCHA.

```
messages───[hCaptcha]─[Friendly Captcha]─[Cloudflare Turnstile]
├─cookie_warning ("Afficher l'avertissement concernant les cookies ?"): Selon les lois sur la confidentialité de votre pays ou État (par exemple,
│ GDPR/DSGVO dans l'UE, LGPD au Brésil, etc.), cela peut être légalement
│ requis.
└─api_message ("Afficher le message de l'API ?"): Instructions à l'utilisateur, adaptées à l'API utilisée, concernant la
  réalisation du CAPTCHA.
```

##### « lockto » `[string]`
- À quoi verrouiller les CAPTCHA.

```
lockto───[hCaptcha]─[Friendly Captcha]─[Cloudflare Turnstile]
├─ip ("Verrouiller les CAPTCHA sur l'adresse IP de l'utilisateur qui remplit le CAPTCHA, mais pas sur l'utilisateur réel."): Les cookies ne sont PAS utilisés pour identifier les utilisateurs. Lorsque
│ l'accès est rétabli après la réussite d'un CAPTCHA, il s'applique à
│ toute personne se connectant à partir de la même adresse IP.
├─user ("Verrouiller les CAPTCHA sur l'utilisateur qui remplit le CAPTCHA, mais pas sur son adresse IP."): Les cookies sont utilisés pour identifier les utilisateurs. Lorsque
│ l'accès est rétabli après la réussite d'un CAPTCHA, il s'applique
│ uniquement à l'utilisateur qui a rempli le CAPTCHA et, tant que son cookie
│ reste valide, il persistera, même si son adresse IP change.
└─both ("Verrouiller les CAPTCHA sur l'utilisateur remplissant le CAPTCHA ainsi que sur son adresse IP."): Les cookies sont utilisés pour identifier les utilisateurs. Lorsque
  l'accès est rétabli après la réussite d'un CAPTCHA, il s'applique
  uniquement à l'utilisateur qui a rempli le CAPTCHA et ne persistera pas si
  son adresse IP change.
```

##### « hcaptcha_sitekey » `[string]`
- Si vous souhaitez utiliser hCaptcha avec CIDRAM, vous devrez entrer une valeur ici. Sinon, vous pouvez l'ignorer.

Cette valeur se trouve dans le tableau de bord de votre service CAPTCHA.

Voir également :
- [HCaptcha Dashboard](https://dashboard.hcaptcha.com/overview)

##### « hcaptcha_secret » `[string]`
- Si vous souhaitez utiliser hCaptcha avec CIDRAM, vous devrez entrer une valeur ici. Sinon, vous pouvez l'ignorer.

Cette valeur se trouve dans le tableau de bord de votre service CAPTCHA.

Voir également :
- [HCaptcha Dashboard](https://dashboard.hcaptcha.com/overview)

##### « friendly_sitekey » `[string]`
- Si vous souhaitez utiliser Friendly Captcha avec CIDRAM, vous devrez entrer une valeur ici. Sinon, vous pouvez l'ignorer.

Cette valeur se trouve dans le tableau de bord de votre service CAPTCHA.

Voir également :
- [Friendly Captcha Dashboard](https://app.friendlycaptcha.eu/dashboard)

##### « friendly_apikey » `[string]`
- Si vous souhaitez utiliser Friendly Captcha avec CIDRAM, vous devrez entrer une valeur ici. Sinon, vous pouvez l'ignorer.

Cette valeur se trouve dans le tableau de bord de votre service CAPTCHA.

Voir également :
- [Friendly Captcha Dashboard](https://app.friendlycaptcha.eu/dashboard)

##### « turnstile_sitekey » `[string]`
- Si vous souhaitez utiliser Cloudflare Turnstile avec CIDRAM, vous devrez entrer une valeur ici. Sinon, vous pouvez l'ignorer.

Cette valeur se trouve dans le tableau de bord de votre service CAPTCHA.

Voir également :
- [Cloudflare Dashboard](https://dash.cloudflare.com/)

##### « turnstile_secret » `[string]`
- Si vous souhaitez utiliser Cloudflare Turnstile avec CIDRAM, vous devrez entrer une valeur ici. Sinon, vous pouvez l'ignorer.

Cette valeur se trouve dans le tableau de bord de votre service CAPTCHA.

Voir également :
- [Cloudflare Dashboard](https://dash.cloudflare.com/)

##### « expiry » `[float]`
- Nombre d'heures de conservation des instances de CAPTCHA. Défaut = 720 (1 mois).

##### « signature_limit » `[int]`
- Nombre maximum de signatures autorisé avant le retrait de l'offre de CAPTCHA. Défaut = 1.

##### « log » `[string]`
- Enregistrez toutes les tentatives du CAPTCHA ? Si oui, indiquez le nom à utiliser pour le fichier d'enregistrement. Sinon, laissez cette variable vide.

Conseil utile : vous pouvez joindre des informations de date et d'heure aux noms des fichiers journaux à l'aide d'espaces réservés du format horaire. Les espaces réservés du format horaire disponibles sont affichés dans <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a>.

#### « legal » (Catégorie)
Configuration pour les exigences légales.

##### « pseudonymise_ip_addresses » `[bool]`
- Pseudonymiser les adresses IP lors de la journalisation ? True = Oui [Défaut] ; False = Non.

Voir également :
- [9.3.5 IP ADDRESS PSEUDONYMISATION](https://github.com/CIDRAM/Docs/blob/master/readme.en.md#935-ip-address-pseudonymisation)

##### « privacy_policy » `[string]`
- L'adresse d'une politique de confidentialité pertinente à afficher dans le pied de page des pages générées. Spécifiez une URL, ou laissez vide pour désactiver.

#### « template_data » (Catégorie)
Configuration pour les modèles et thèmes.

##### « theme » `[string]`
- Le thème à utiliser pour les événements de blocage et les requêtes d'un CAPTCHA.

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
└─…Autre
```

##### « theme_mode » `[string]`
- Le mode pour le thème à utiliser pour les événements de blocage et les requêtes d'un CAPTCHA.

```
theme_mode
├─normal ("Normal")
└─inverted ("Inversé")
```

##### « magnification » `[float]`
- Grossissement des polices. Défaut = 1.

##### « css_url » `[string]`
- URL de fichier CSS pour les thèmes personnalisés.

##### « block_event_title » `[string]`
- Le titre de la page à afficher pour les événements de blocage.

```
block_event_title
├─CIDRAM ("CIDRAM")
├─denied ("Accès refusé !")
└─…Autre
```

##### « captcha_title » `[string]`
- Le titre de la page à afficher pour les requêtes d'un CAPTCHA.

```
captcha_title
├─CIDRAM ("CIDRAM")
└─…Autre
```

##### « custom_header » `[string]`
- Inséré en tant que HTML au tout début de toutes les pages « accès refusé ». Cela peut être utile si vous souhaitez inclure un logo de site web, un en-tête personnalisé, des scripts, ou similaires sur toutes ces pages.

##### « custom_footer » `[string]`
- Inséré en tant que HTML au tout bas de toutes les pages « accès refusé ». Cela peut être utile si vous souhaitez inclure une mention légale, un lien de contact, des informations commerciales, ou similaires sur toutes ces pages.

#### « rate_limiting » (Catégorie)
Configuration pour la limitation du débit (non recommandé pour une utilisation générale).

Gardez à l'esprit que, comme pour toutes les autres fonctionnalités de CIDRAM, la fonctionnalité de limitation du débit de CIDRAM ne peut être appliquée qu'aux pages et ressources auxquelles CIDRAM est connecté. Cela signifie généralement que les ressources non PHP ne seraient pas couvertes, sauf si elles sont explicitement servies par des ressources PHP connectées. Si vous pouvez utiliser un module serveur, cPanel, ou un autre outil réseau pour appliquer la limitation du débit, il serait préférable de l'utiliser plutôt que la fonctionnalité de limitation du débit de CIDRAM. Gardez également à l'esprit qu'un utilisateur déterminé pourrait facilement contourner la limitation du débit en faisant tourner son adresse IP ou en passant à un fournisseur de proxy ou de VPN dont CIDRAM n'a pas encore connaissance, et que la limitation du débit peut être très frustrante pour les utilisateurs légitimes. Cela peut parfois être nécessaire, mais c'est rarement souhaitable.

##### « max_bandwidth » `[string]`
- La quantité maximale de bande passante autorisée dans la période de tolérance avant de permettre la limitation du débit pour les requêtes futures. Une valeur de 0 désactive ce type de limitation du débit. Défaut = 0KB.

##### « max_requests » `[int]`
- Le nombre maximal de requêtes autorisées dans la période de tolérance avant de permettre la limitation du débit pour les requêtes futures. Une valeur de 0 désactive ce type de limitation du débit. Défaut = 0.

##### « precision_ipv4 » `[int]`
- La précision à utiliser lors de la surveillance de l'utilisation d'IPv4. La valeur reflète la taille du bloc CIDR. Réglez sur 32 pour une meilleure précision. Défaut = 32.

##### « precision_ipv6 » `[int]`
- La précision à utiliser lors de la surveillance de l'utilisation d'IPv6. La valeur reflète la taille du bloc CIDR. Réglez sur 128 pour une meilleure précision. Défaut = 128.

##### « allowance_period » `[string]`
- La durée de surveillance de l'utilisation. Défaut = 0°0′0″.

##### « exceptions » `[string]`
- Exceptions (c'est-à-dire les requêtes qui ne doivent pas être limitées). Pertinent uniquement lorsque la limitation du débit est activée.

```
exceptions
├─Whitelisted ("Requêtes mises en liste blanche")
├─Verified ("Requêtes vérifiées de moteurs de recherche et de médias sociaux")
└─FE ("Requêtes vers l'accès frontal de CIDRAM")
```

##### « segregate » `[bool]`
- Les quotas pour différents domaines et hôtes doivent-ils être séparés ou partagés ? True = Les quotas seront séparés. False = Les quotas seront partagés [Défaut].

#### « supplementary_cache_options » (Catégorie)
Options de cache supplémentaires. Remarque : La modification de ces valeurs peut potentiellement vous déconnecter.

##### « prefix » `[string]`
- La valeur spécifiée ici sera ajoutée au début de toutes les clés d'entrée du cache. Défaut = « CIDRAM_ ». Lorsque plusieurs installations existent sur le même serveur, cela peut être utile pour séparer leurs caches les uns des autres.

##### « enable_apcu » `[bool]`
- Spécifie s'il faut essayer d'utiliser APCu pour la mise en cache. Défaut = True.

##### « enable_memcached » `[bool]`
- Spécifie s'il faut essayer d'utiliser Memcached pour la mise en cache. Défaut = False.

##### « enable_redis » `[bool]`
- Spécifie s'il faut essayer d'utiliser Redis pour la mise en cache. Défaut = False.

##### « enable_pdo » `[bool]`
- Spécifie s'il faut essayer d'utiliser PDO pour la mise en cache. Défaut = False.

##### « memcached_host » `[string]`
- Valeur de l'hôte Memcached. Défaut = localhost.

##### « memcached_port » `[int]`
- Valeur du port Memcached. Défaut = « 11211 ».

##### « redis_host » `[string]`
- Valeur de l'hôte Redis. Défaut = localhost.

##### « redis_port » `[int]`
- Valeur du port Redis. Défaut = « 6379 ».

##### « redis_timeout » `[float]`
- Valeur du délai d'attente Redis. Défaut = « 2.5 ».

##### « redis_database_number » `[int]`
- Numéro de base de données Redis. Défaut = 0. Remarque : Impossible d'utiliser des valeurs autres que 0 avec Redis Cluster.

##### « pdo_dsn » `[string]`
- Valeur de DSN de PDO. Défaut = « mysql:dbname=cidram;host=localhost;port=3306 ».

__FAQ.__ *<a href="https://github.com/CIDRAM/Docs/blob/master/readme.fr.md#user-content-HOW_TO_USE_PDO" hreflang="fr-FR">Qu'est-ce qu'un « PDO DSN » ? Comment utiliser PDO avec CIDRAM ?</a>*

##### « pdo_username » `[string]`
- Nom d'utilisateur PDO.

##### « pdo_password » `[string]`
- Mot de passe PDO.

#### « bypasses » (Catégorie)
Configuration pour les contournements de signatures par défaut.

##### « used » `[string]`
- Quels contournements faut-il utiliser ?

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


### 6. <a name="SECTION6"></a>FORMATS DE SIGNATURES

#### 6.0 BASES (POUR LES FICHIERS DE SIGNATURE)

Toutes les signatures IPv4 suivent le format : `xxx.xxx.xxx.xxx/yy [Function] [Param]`.
- `xxx.xxx.xxx.xxx` représente le début du bloc (les octets de l'adresse IP initiale dans le bloc).
- `yy` représente la taille du bloc [1-32].
- `[Function]` indique au script ce qu'il doit faire avec la signature (la façon dont la signature doit être traitée).
- `[Param]` représente les informations complémentaires qui peuvent être exigées par `[Function]`.

Toutes les signatures IPv6 suivent le format : `xxxx:xxxx:xxxx:xxxx::xxxx/yy [Function] [Param]`.
- `xxxx:xxxx:xxxx:xxxx::xxxx` représente le début du bloc (les octets de l'adresse IP initiale dans le bloc). La notation complète comme la notation abrégée sont acceptables (et chacune DOIT suivre les normes appropriées et pertinentes de la notation IPv6, mais avec une exception : une adresse IPv6 ne peut jamais commencer par une abréviation lorsqu'elle est utilisée dans une signature pour ce script, en raison de la façon dont les CIDR sont reconstruits par le script ; par exemple, `::1/128` doit être exprimée, lorsqu'elle est utilisée dans une signature, sous la forme `0::1/128`, et `::0/128` sous la forme `0::/128`).
- `yy` représente la taille du bloc [1-128].
- `[Function]` indique au script ce qu'il doit faire avec la signature (la façon dont la signature doit être traitée).
- `[Param]` représente les informations complémentaires qui peuvent être exigées par `[Function]`.

Les fichiers de signatures pour CIDRAM DEVRAIENT utiliser les sauts de ligne de type Unix (`%0A`, ou `\n`) ! D'autres types/styles de sauts de ligne (par exemple, les sauts de ligne Windows `%0D%0A` ou `\r\n`, ou Mac `%0D` ou `\r`, etc.) PEUVENT être utilisés, mais ne sont PAS préférés. Les sauts de ligne qui ne sont pas de type Unix seront normalisés en sauts de ligne de type Unix par le script.

Une notation CIDR précise et correcte est exigée ; autrement, le script ne reconnaîtra PAS les signatures. En outre, toutes les signatures CIDR de ce script DOIVENT commencer par une adresse IP dont le numéro IP est divisible de manière égale par la taille du bloc représentée par son préfixe CIDR (par exemple, si vous voulez bloquer toutes les adresses IP de `10.128.0.0` à `11.127.255.255`, `10.128.0.0/8` ne serait PAS reconnu par le script, mais `10.128.0.0/9` et `11.0.0.0/9` utilisés ensemble SERAIENT reconnus par le script).

Tout ce qui, dans les fichiers de signatures, n'est pas reconnu par le script comme une signature ou comme une syntaxe liée aux signatures sera IGNORÉ ; vous pouvez donc, sans risque, placer dans les fichiers de signatures toutes les données non liées aux signatures que vous voulez, sans les casser ni casser le script. Les commentaires sont acceptables dans les fichiers de signatures et ne nécessitent aucun formatage spécial. Les commentaires précédés d'un dièse, dans le style de Shell, sont préférés mais pas obligatoires ; fonctionnellement, il est indifférent pour le script que vous choisissiez ou non d'utiliser le dièse dans le style de Shell pour les commentaires, mais cela aide les IDE et les éditeurs de texte brut à mettre correctement en évidence les différentes parties des fichiers de signatures (et peut donc servir d'aide visuelle lors de l'édition).

Les valeurs possibles de `[Function]` sont les suivantes :
- Run
- Whitelist
- Greylist
- Deny

Si « Run » est utilisé, lorsque la signature est déclenchée, le script tentera d'exécuter (au moyen d'une instruction `require_once`) un script PHP externe, spécifié par la valeur de `[Param]` (le répertoire de travail devrait être le répertoire « /vault/ » du script).

Exemple : `127.0.0.0/8 Run example.php`

Cela peut être utile si vous voulez exécuter du code PHP spécifique pour certaines adresses IP et/ou certains CIDR spécifiques.

Si « Whitelist » est utilisé, lorsque la signature est déclenchée, le script réinitialisera toutes les détections (s'il y en a eu) et interrompra la fonction de test. `[Param]` est ignoré. Cette fonction équivaut à placer une adresse IP ou un CIDR particulier sur une liste blanche afin d'empêcher sa détection.

Exemple : `127.0.0.1/32 Whitelist`

Si « Greylist » est utilisé, lorsque la signature est déclenchée, le script réinitialisera toutes les détections (s'il y en a eu) et passera au fichier de signatures suivant pour poursuivre le traitement. `[Param]` est ignoré.

Exemple : `127.0.0.1/32 Greylist`

Si « Deny » est utilisé, lorsque la signature est déclenchée, en supposant qu'aucune signature de liste blanche n'a été déclenchée pour l'adresse IP et/ou le CIDR donnés, l'accès à la page protégée sera refusé. « Deny » est ce qu'il faut utiliser pour bloquer effectivement une adresse IP et/ou un CIDR. Lorsque des signatures utilisant « Deny » sont déclenchées, le script génère sa page « Accès refusé » et la requête vers la page protégée est interrompue.

La valeur de `[Param]` acceptée par « Deny » sera affichée sur la page « Accès refusé » et présentée au client/utilisateur comme la raison invoquée du refus d'accès à la page demandée. Il peut s'agir d'une phrase courte et simple expliquant pourquoi vous avez choisi de le bloquer (n'importe quoi devrait suffire, même un simple « L'accès à ce site n'est pas autorisé »), ou de l'un des quelques mots abrégés fournis par le script qui, s'il est utilisé, sera remplacé par le script par une explication préparée à l'avance des raisons pour lesquelles le client/utilisateur a été bloqué.

Les explications préparées à l'avance prennent en charge la L10N et peuvent être traduites par le script selon la langue que vous spécifiez dans la directive `lang` de la configuration du script. En outre, vous pouvez demander au script d'ignorer les signatures « Deny » en fonction de leur valeur de `[Param]` (si elles utilisent ces mots abrégés) au moyen des directives indiquées par la configuration du script (chaque mot abrégé possède une directive correspondante pour traiter ou ignorer les signatures correspondantes). Les valeurs de `[Param]` qui n'utilisent pas ces mots abrégés ne prennent toutefois pas en charge la L10N et ne seront donc PAS traduites par le script ; de plus, elles ne sont pas directement contrôlables par la configuration du script.

Les mots abrégés disponibles sont :
- Attacks
- Bogon
- Cloud
- Generic
- Legal
- Malware
- Proxy
- Spam

#### 6.1 ÉTIQUETTES

##### 6.1.0 ÉTIQUETTE DE SECTION

Si vous voulez diviser vos signatures personnalisées en sections individuelles, vous pouvez identifier ces sections auprès du script en ajoutant une « étiquette de section » immédiatement après les signatures de chaque section, accompagnée du nom de votre section de signatures (voir l'exemple ci-dessous).

```
# Section 1.
1.2.3.4/32 Deny Bogon
2.3.4.5/32 Deny Cloud
4.5.6.7/32 Deny Generic
5.6.7.8/32 Deny Spam
6.7.8.9/32 Deny Proxy
Tag: Section 1
```

Pour interrompre les étiquettes de section et vous assurer qu'elles ne sont pas attribuées par erreur à des sections de signatures situées plus haut dans les fichiers, assurez-vous simplement qu'il y a au moins deux sauts de ligne consécutifs entre votre étiquette et la section de signatures précédente. Les signatures sans étiquette seront par défaut balisées « IPv4 » ou « IPv6 » (selon les types de signatures déclenchés).

```
1.2.3.4/32 Deny Bogon
2.3.4.5/32 Deny Cloud

4.5.6.7/32 Deny Generic
5.6.7.8/32 Deny Spam
Tag: Section 1
```

Dans l'exemple ci-dessus `1.2.3.4/32` et `2.3.4.5/32` seront balisés comme « IPv4 », tandis que `4.5.6.7/32` et `5.6.7.8/32` seront balisés comme « Section 1 ».

La même logique peut également être appliquée pour séparer d'autres types d'étiquettes.

En particulier, les étiquettes de section peuvent être très utiles pour le débogage lorsque des faux positifs se produisent, en fournissant un moyen facile de trouver la source exacte du problème, et peuvent être très utiles pour filtrer les entrées des fichiers journaux lors de leur affichage via la page des journaux du frontal (les noms de section sont cliquables via la page des journaux du frontal et peuvent être utilisés comme critères de filtrage). Si les étiquettes de section sont omises pour certaines signatures particulières, lorsque ces signatures sont déclenchées, CIDRAM utilise le nom du fichier de signatures avec le type d'adresse IP bloqué (IPv4 ou IPv6) comme solution de repli, et donc, les étiquettes de section sont entièrement facultatives. Cependant, elles peuvent être recommandées dans certains cas, par exemple lorsque les fichiers de signatures sont nommés de façon vague ou lorsqu'il peut être difficile d'identifier clairement la source des signatures provoquant le blocage d'une requête.

##### 6.1.1 ÉTIQUETTES D'EXPIRATION

Si vous voulez que des signatures expirent après un certain temps, d'une manière similaire aux étiquettes de section, vous pouvez utiliser une « étiquette d'expiration » pour spécifier quand les signatures cesseront d'être valides. Les étiquettes d'expiration utilisent le format `AAAA.MM.JJ` (voir l'exemple ci-dessous).

```
# Section 1.
1.2.3.4/32 Deny Generic
2.3.4.5/32 Deny Generic
Expires: 2016.12.31
```

Les signatures expirées ne sont jamais déclenchées.

##### 6.1.2 ÉTIQUETTES D'ORIGINE

Si vous souhaitez spécifier le pays d'origine pour une signature particulière, vous pouvez le faire en utilisant une « étiquette d'origine ». Une étiquette d'origine accepte un code « [ISO 3166-1 Alpha-2](https://fr.wikipedia.org/wiki/ISO_3166-1) » correspondant au pays d'origine pour les signatures auxquelles elle s'applique. Ces codes doivent être écrits en majuscules (les minuscules ne seront pas rendues correctement). Lorsqu'une étiquette d'origine est utilisée, elle est ajoutée au champ « Motif du blocage » de l'entrée du fichier journal pour toutes les requêtes bloquées en raison des signatures auxquelles l'étiquette est appliquée.

Si le composant facultatif « flags CSS » est installé, lors de l'affichage des fichiers journaux via la page des journaux du frontal, les informations ajoutées par les étiquettes d'origine sont remplacées par le drapeau du pays correspondant à ces informations. Cette information, sous sa forme brute ou sous forme de drapeau de pays, est cliquable et, lorsqu'on clique dessus, filtre les entrées du journal pour afficher d'autres entrées d'identification similaire (permettant ainsi à ceux qui accèdent à la page des journaux de filtrer par pays d'origine).

Remarque : Techniquement, il ne s'agit pas d'une forme de géolocalisation, car cela ne nécessite pas de rechercher des informations spécifiques relatives aux adresses IP entrantes, mais plutôt, nous permet simplement d'indiquer explicitement un pays d'origine pour toutes les requêtes bloquées par des signatures spécifiques. Plusieurs étiquettes d'origine sont autorisées dans la même section de signatures.

Exemple hypothétique :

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

Toutes les étiquettes peuvent être utilisées conjointement et toutes les étiquettes sont facultatives (voir l'exemple ci-dessous).

```
# Section Exemple.
1.2.3.4/32 Deny Generic
Origin: US
Tag: Section Exemple
Expires: 2016.12.31
```

##### 6.1.3 ÉTIQUETTES DE DÉFÉRENCE

Lorsque de nombreux fichiers de signatures sont installés et utilisés activement, les installations peuvent devenir très complexes et certaines signatures peuvent se chevaucher. Dans ces cas, afin d'éviter que plusieurs signatures qui se chevauchent soient déclenchées pendant des événements de blocage, des étiquettes de déférence peuvent être utilisées pour différer des sections de signature spécifiques dans les cas où un autre fichier de signatures spécifique est installé et utilisé activement. Cela peut être utile dans les cas où certaines signatures sont mises à jour plus fréquemment que d'autres, afin de différer les signatures moins fréquemment mises à jour en faveur des signatures les plus fréquemment mises à jour.

Les étiquettes de déférence sont utilisées de la même manière que les autres types d'étiquettes. La valeur de l'étiquette doit correspondre au nom d'un fichier de signatures installé et activement utilisé, auquel les signatures seront différées.

Exemple :

```
1.2.3.4/32 Deny Generic
Origin: AA
2.3.4.5/32 Deny Generic
Origin: BB
Defers to: preferred_signatures.dat
```

##### 6.1.4 ÉTIQUETTES DE PROFIL

Les étiquettes de profil permettent d'afficher des informations supplémentaires sur la page de test et peuvent être exploitées par des modules et des règles auxiliaires pour un comportement plus complexe et une prise de décision affinée.

Les étiquettes de profil sont utilisées de la même manière que les autres types d'étiquettes. Les valeurs des étiquettes de profil peuvent être utilisées comme une condition pour les modules et les règles auxiliaires. Les étiquettes de profil peuvent fournir plusieurs valeurs en séparant ces valeurs par un point-virgule. L'utilisateur final ne voit jamais les valeurs des étiquettes de profil.

Exemple :

```
1.2.3.4/32 Deny Generic
2.3.4.5/32 Deny Generic
Profile: Example;Just some generic stuff;Foo;Bar
Origin: BB
```

##### 6.1.5 PLAGES DE DATES POUR LES SIGNATURES INDIVIDUELLES

Les étiquettes d'expiration s'appliquent à une section de signatures entière. Pour limiter une seule signature à une plage de dates, ajoutez `from`, `until`, ou les deux à la fin de la ligne de la signature.

```
# Active à partir du début du 1er janvier 2027.
1.2.3.4/32 Deny Generic from 2027.01.01

# Active jusqu'au début du 1er février 2027.
2.3.4.5/32 Deny Generic until 2027.02.01

# Active uniquement pendant janvier 2027.
4.5.6.7/32 Deny Generic from 2027.01.01 until 2027.02.01
```

- Les dates doivent utiliser le format `AAAA.MM.JJ` ou `AAAA-MM-JJ`.
- Une signature devient active à 00:00 à sa date `from`, et cesse de l'être à 00:00 à sa date `until` (la date `until` elle-même n'est pas incluse). Le fuseau horaire est défini par la directive de configuration `general➡timezone`.
- Lorsque les deux sont utilisés, `from` doit être écrit avant `until`. Dans l'ordre inverse, `until` n'est pas reconnu comme une limite de date et reste une partie de la valeur de `[Param]`.
- À partir de CIDRAM v4.2.4, les limites de date fonctionnent avec ou sans valeur `[Param]` (par exemple, `1.2.3.4/32 Whitelist until 2027.02.01`). Dans les versions antérieures, elles sont ignorées sur les signatures sans valeur `[Param]`, de sorte qu'une signature `Whitelist` ou `Greylist` datée est toujours active. Pour ces versions, ajoutez n'importe quel mot comme valeur de `[Param]` (par exemple, `1.2.3.4/32 Whitelist Temporary until 2027.02.01`).

Les règles auxiliaires prennent également en charge les limites de date (voir [dates de début et d'expiration des règles auxiliaires](#user-content-AUX_DATES)).

#### 6.2 YAML

##### 6.2.0 BASES DE YAML

Une forme simplifiée de YAML peut être utilisée dans les fichiers de signatures dans le but de définir des comportements et des paramètres spécifiques aux différentes sections de signatures. Cela peut être utile si vous voulez que la valeur de vos directives de configuration diffère selon les signatures et sections de signatures individuelles (par exemple : si vous voulez fournir une adresse e-mail pour les tickets de support à tous les utilisateurs bloqués par une signature particulière, mais pas aux utilisateurs bloqués par d'autres signatures ; si vous voulez que certaines signatures déclenchent une redirection de page ; si vous voulez marquer une section de signatures pour une utilisation avec hCaptcha ; si vous voulez enregistrer les tentatives d'accès bloquées dans des fichiers séparés selon les signatures et/ou sections de signatures individuelles).

L'utilisation de YAML dans les fichiers de signatures est entièrement facultative (c'est-à-dire que vous pouvez l'utiliser si vous le souhaitez, mais vous n'êtes pas obligé de le faire), et elle peut agir sur la plupart (mais pas la totalité) des directives de configuration.

Note : L'implémentation de YAML dans CIDRAM est très simpliste et très limitée ; l'intention est de satisfaire aux exigences spécifiques de CIDRAM d'une manière familière à qui connaît YAML, mais elle ne suit pas les spécifications officielles et n'y est pas conforme (elle ne se comportera donc pas de la même manière que des implémentations plus complètes ailleurs, et peut ne pas convenir à d'autres projets).

Dans CIDRAM, les segments YAML sont identifiés auprès du script par trois tirets (« --- ») et se terminent, avec les sections de signatures qui les contiennent, par un double saut de ligne. Un segment YAML typique dans une section de signatures se compose de trois tirets sur une ligne immédiatement après la liste des CIDR et des étiquettes, suivis d'une liste bidimensionnelle de paires clé-valeur (première dimension, catégories de directives de configuration ; deuxième dimension, directives de configuration) pour les directives de configuration qui doivent être modifiées (et leurs valeurs) chaque fois qu'une signature de cette section de signatures est déclenchée (voir les exemples ci-dessous).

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

#### 6.3 AUXILIAIRE

##### 6.3.0 IGNORER LES SECTIONS DE SIGNATURE

En outre, si vous voulez que CIDRAM ignore complètement certaines sections spécifiques dans n'importe lequel des fichiers de signatures, vous pouvez utiliser le fichier `ignore.dat` pour spécifier les sections à ignorer. Sur une nouvelle ligne, écrivez `Ignore`, suivi d'un espace, suivi du nom de la section que vous souhaitez que CIDRAM ignore (voir l'exemple ci-dessous).

```
Ignore Section 1
```

Cela peut également être réalisé en utilisant l'interface fournie par la page de la « liste des sections » de l'accès frontal.

##### 6.3.1 RÈGLES AUXILIAIRES

Si vous trouvez l'écriture de vos propres fichiers de signatures ou de modules personnalisés trop compliquée, une alternative plus simple peut être d'utiliser l'interface fournie par la page « règles auxiliaires » de l'accès frontal. En sélectionnant les options appropriées et en spécifiant des détails sur des types spécifiques de requêtes, vous pouvez indiquer à CIDRAM comment répondre à ces requêtes. Les « règles auxiliaires » sont exécutées après que tous les fichiers de signatures et modules ont déjà été exécutés.

###### 6.3.1.1 CONDITIONS DES RÈGLES AUXILIAIRES

Chaque règle auxiliaire peut tester des valeurs d'une requête, telles que son adresse IP, son agent utilisateur, son URI, son nombre de signatures ou son motif de blocage. Pour chaque condition, choisissez une méthode de correspondance et saisissez une ou plusieurs valeurs. Une condition peut également être inversée en choisissant son option « n'est pas égal à » (≠) au lieu de son option « est égal à » (=) (avec d'autres méthodes de correspondance, celles-ci peuvent être affichées sous la forme ≇ et ≅, ou ≉ et ≈). Dans les données des règles auxiliaires, elles sont répertoriées respectivement sous `But not if matches` et `If matches`.

Les méthodes de correspondance disponibles sont :

- **Comparaison directe de chaînes** compare directement la valeur de la condition à la valeur fournie. Les comparaisons numériques sont également prises en charge lorsque la valeur fournie commence par `>`, `>=`, `<` ou `<=` suivi d'un nombre. Exemples : `>1000`, `>=100`, `<10` et `<=1`. Les comparaisons directes et numériques sont utiles pour des valeurs telles que `SignatureCount` et `Infractions`.
- **Caractères génériques de style Windows** utilisent `*` pour correspondre à zéro ou plusieurs caractères. Par exemple, `Mozilla*Firefox*` correspond aux chaînes d'agent utilisateur contenant à la fois l'identifiant Mozilla et l'identifiant Firefox. La correspondance est sensible à la casse et s'applique à la valeur entière. Cette méthode n'utilise pas `?` ni d'autres caractères génériques.
- **Expressions régulières** utilisent des motifs PHP/PCRE. Le motif doit inclure des délimiteurs et peut inclure des modificateurs, par exemple `/^Cloud service.*$/i`. Les groupes de capture peuvent être utilisés dans le nom de la règle ou dans le motif de blocage détaillé au moyen de références arrière telles que `\1`.
- **Détecter automatiquement** détecte la syntaxe d'expression régulière lorsque la valeur fournie a la forme d'un motif délimité valide. Sinon, il utilise des caractères génériques de style Windows lorsque la valeur contient `*`, ou une comparaison directe/numérique dans le cas contraire. Utilisez cette méthode lorsque les valeurs d'une règle risquent d'exiger des formats différents, ou sélectionnez explicitement une méthode lorsqu'une correspondance prévisible et non ambiguë est importante.

Les champs de correspondance utilisent **Motif du blocage** et **Motif du blocage (détaillé)** pour différents types d'informations :

- **Motif du blocage** est le motif court et cumulatif enregistré dans les journaux. Il peut inclure le nom court du motif, des données d'origine ou de fournisseur, et des données d'emplacement des signatures. Par exemple : `Cloud service ("UK-2 Limited", L19762:F0, [AE])`.
- **Motif du blocage (détaillé)** est le message plus long destiné à expliquer le blocage à l'utilisateur. Il peut contenir du texte ou du HTML et peut différer d'une langue ou d'une signature à l'autre.

Par exemple, pour faire correspondre le préfixe `Cloud service` du motif détaillé, choisissez **Caractères génériques de style Windows** et saisissez `Cloud service*`. Pour faire correspondre le motif court uniquement par texte exact, choisissez **Comparaison directe de chaînes** et saisissez le motif court complet sans le `!` final, car l'interface peut ajouter cette ponctuation en dehors de la valeur stockée du champ.

La logique de correspondance détermine si une règle se déclenche :

- **N'importe laquelle** (`Any`) se déclenche lorsqu'au moins une condition `If matches` correspond. Les conditions `But not if matches` excluent la règle.
- **Toutes** (`All`) exige que chaque condition `If matches` corresponde et qu'aucune condition `But not if matches` ne corresponde.

Une règle sans condition `If matches` et avec uniquement des conditions `But not if matches` peut également fonctionner comme règle d'exclusion avec la logique **Toutes** : elle se déclenche si aucune des conditions exclues ne correspond.

Par exemple, ces données de règle auxiliaire correspondent à une requête ayant un nombre élevé de signatures provenant d'un profil non strict, et la bloquent :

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

La règle combine une condition de profil et une condition numérique `>=3` sur le nombre de signatures. Comme elle utilise la logique **Toutes**, les deux conditions doivent correspondre.

###### 6.3.1.2 <a name="AUX_DATES"></a>DATES DE DÉBUT ET D'EXPIRATION DES RÈGLES AUXILIAIRES

Une règle auxiliaire peut éventuellement recevoir une date de début, une date d'expiration, ou les deux. Sur la page des règles auxiliaires, ce sont les champs indiquant quand la règle doit commencer et quand elle doit expirer. Dans les données des règles auxiliaires, ils s'appellent `From` et `Expiry` :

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

Comme pour les limites de date des signatures, le format est `AAAA.MM.JJ` ou `AAAA-MM-JJ`, et la règle est active du début de la date `From` jusqu'au début de la date `Expiry`.

*`Method` définit la méthode de correspondance : `RegEx` pour les expressions régulières, `WinEx` pour les caractères génériques de style Windows, ou `Auto` pour la détection automatique. Lorsqu'il est omis, la comparaison directe de chaînes est utilisée.*

###### 6.3.1.3 GROUPES DE CAPTURE ET RÉFÉRENCES ARRIÈRE

Le texte capturé par une expression régulière peut être inséré dans le nom de la règle (qui devient le motif court) et dans le motif de blocage détaillé. Utilisez `\1` pour le premier groupe de capture, `\2` pour le deuxième, et ainsi de suite.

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

Pour une requête dont l'agent utilisateur est `Mozilla EvilBot/2.1`, le motif court est `Unwanted agent EvilBot`, et le motif détaillé est `Requests from EvilBot (version 2.1) aren't permitted.`.

La condition qui fournit le texte capturé dépend de la logique de correspondance :

- **N'importe laquelle** (`Any`) : la première condition qui correspond fournit le texte capturé.
- **Toutes** (`All`) : seule la condition évaluée en dernier fournit le texte capturé. CIDRAM évalue les conditions dans son propre ordre fixe, et non dans l'ordre où elles sont écrites dans la règle (par exemple, la chaîne de requête est évaluée avant le referrer, lui-même évalué avant l'agent utilisateur). Si la condition évaluée en dernier n'est pas une expression régulière avec des groupes de capture, les références arrière ne sont pas remplacées.

Le texte capturé provient de la requête et peut donc être choisi par l'expéditeur de celle-ci. À partir de CIDRAM v4.2.4, les caractères spéciaux HTML du texte capturé sont échappés (ils peuvent donc apparaître sous forme d'entités, telles que `&lt;`, dans les journaux). Les versions antérieures insèrent le texte capturé tel quel, y compris dans la page affichée aux utilisateurs bloqués. Dans les deux cas, il est préférable de restreindre les groupes de capture aux caractères attendus (tels que `[0-9.]+`), plutôt que de capturer n'importe quoi (tel que `.+`).

###### 6.3.1.4 <a name="AUX_EMAIL"></a>NOTIFICATIONS PAR E-MAIL

Une règle auxiliaire peut vous envoyer un e-mail lorsqu'elle se déclenche.

1. Installez le composant PHPMailer via la page des mises à jour du frontal, et renseignez ses directives de configuration.
2. Renseignez à la fois `general➡email_notification_address` et `general➡email_notification_name`. Aucune notification n'est générée si l'une des deux est vide.
3. Sur la page des règles auxiliaires, activez pour la règle l'option **Envoyez une notification de déclenchement à l'adresse e-mail configurée pour les notifications**. Dans les données des règles auxiliaires, cela correspond à `Email: true`.
4. Laissez activée l'étape **Traiter la file d'attente des e-mails de notification de déclenchement** dans `general➡stages`.

La directive `general➡email_notification_when` détermine quand les notifications sont envoyées :

Valeur | Comportement
:--|:--
`Immediately` | Un e-mail est envoyé pour chaque requête qui déclenche une notification.
`After24Hours` | Les notifications sont mises en file d'attente, et envoyées regroupées par la première requête traitée au moins 24 heures après le précédent envoi.
`ManuallyOnly` | Les notifications sont mises en file d'attente jusqu'à ce qu'elles soient déclenchées manuellement.

*Avertissement : `Immediately` n'a aucune limitation de débit. Une règle qui correspond fréquemment peut générer un très grand volume d'e-mails. Utilisez-le uniquement pour les règles dont on s'attend à ce qu'elles correspondent rarement.*

Chaque notification inclut les détails de la requête, y compris son adresse IP complète, même lorsque la pseudonymisation des adresses IP est activée.

**Déclenchement manuel des notifications en file d'attente.** Les notifications en file d'attente peuvent également être envoyées depuis votre propre script PHP, par exemple via cron. Cela fonctionne aussi bien avec `After24Hours` qu'avec `ManuallyOnly`.

```PHP
<?php
require_once '/path/to/the/vault/directory/loader.php';
$CIDRAM = new \CIDRAM\CIDRAM\Core();
$CIDRAM->initialiseCache();
$CIDRAM->manuallyTrigger();
```

Avant CIDRAM v4.2.4, `initialiseCache` doit être appelé avant `manuallyTrigger` (les versions ultérieures le font automatiquement). Si votre fichier de configuration ou de cache ne se trouve pas à son emplacement par défaut (par exemple, lorsque vous utilisez un fichier de configuration distinct pour chaque domaine), transmettez leurs chemins au constructeur : `new \CIDRAM\CIDRAM\Core($ConfigurationPath, $CachePath)`.

Avec `ManuallyOnly`, la file d'attente est supprimée si sept jours s'écoulent sans qu'une nouvelle notification y soit ajoutée ; planifiez donc l'exécution du script plus souvent que cela (par exemple, quotidiennement) :

```
0 6 * * * php /path/to/your/send-notifications.php
```

###### 6.3.1.5 WEBHOOKS

Un webhook est une URL à laquelle CIDRAM envoie des données lorsqu'une règle se déclenche, ce qui peut servir à notifier un autre logiciel de l'événement. Sur la page des règles auxiliaires, utilisez **Ajoutez un webhook**. Dans les données des règles auxiliaires :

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

- CIDRAM envoie une requête `POST` contenant des informations sur la requête, telles que `ID`, `DateTime`, `IPAddr`, `UA`, `rURI`, `SignatureCount` et `WhyReason`.
- Les espaces réservés tels que `{IPAddr}` ou `{UA}` dans l'URL sont remplacés par les valeurs correspondantes (encodées pour une URL).
- Les webhooks s'appliquent que la requête soit bloquée ou non.
- L'étape **Exécuter les webhooks** doit être activée dans `general➡stages` (elle l'est par défaut).
- Les webhooks sont appelés pendant le traitement de la requête du visiteur ; un point de terminaison lent retarde donc la réponse. Le délai d'attente par défaut est défini par `general➡default_timeout`.
- Les données envoyées incluent l'adresse IP complète du visiteur, même lorsque la pseudonymisation des adresses IP est activée. Ne les envoyez qu'à des points de terminaison de confiance, de préférence via HTTPS, et tenez compte de vos obligations en matière de confidentialité.

Les sections de signatures peuvent également définir un webhook, via [YAML](#user-content-SECTION6) :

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

`Params` ajoute des champs supplémentaires aux données envoyées, et les espaces réservés dans leurs valeurs sont remplacés par les valeurs correspondantes. Cela nécessite CIDRAM v4.2.4 ou ultérieur (dans les versions antérieures, son utilisation provoque une erreur fatale).

##### 6.3.2 ENREGISTREMENT ET ACTIVATION DES FICHIERS DE SIGNATURE PERSONNALISÉS

Pour CIDRAM v2 et antérieures, vous trouverez deux fichiers dans le vault : `ipv4_custom.dat.RenameMe` et `ipv6_custom.dat.RenameMe`. Vous pouvez enregistrer des signatures personnalisées dans ces fichiers, ou, si vous préférez, vous pouvez créer de nouveaux fichiers pour vos signatures personnalisées, en les nommant comme vous le souhaitez. Pour CIDRAM v2 et antérieures, les fichiers de signatures personnalisés doivent être enregistrés à la racine du répertoire du vault.

Pour CIDRAM v3 et ultérieures, il n'existe pas de fichiers pré-fournis pour les signatures personnalisées, mais vous pouvez créer de nouveaux fichiers pour vos signatures personnalisées, en les nommant comme vous le souhaitez. Pour CIDRAM v3 et ultérieures, les fichiers de signatures personnalisés doivent être enregistrés dans le répertoire « signatures » prévu à cet effet dans votre installation CIDRAM.

Pour « activer » les fichiers de signatures personnalisés, ils doivent être indiqués dans les directives de configuration « ipv4 » ou « ipv6 » de votre fichier de configuration (selon que les fichiers de signatures personnalisés sont destinés aux signatures IPv4 ou IPv6).

Pour CIDRAM v2 et versions antérieures, « ipv4 » et « ipv6 » se trouvent dans la catégorie de configuration « signatures ».

Pour CIDRAM v3 et versions ultérieures, « ipv4 » et « ipv6 » se trouvent dans la catégorie de configuration « components ».

#### 6.4 <a name="MODULE_BASICS"></a>BASES (POUR LES MODULES)

Les modules peuvent être utilisés pour étendre les fonctionnalités de CIDRAM, effectuer des tâches supplémentaires ou traiter des logiques supplémentaires.

Comme les modules sont écrits sous forme de fichiers PHP, si vous connaissez bien la base de code de CIDRAM, vous pouvez structurer vos modules comme vous le souhaitez et écrire les signatures de vos modules comme vous le souhaitez (dans les limites de ce que PHP permet).

*Remarque : Si vous n'êtes pas à l'aise de travailler avec du code PHP, il n'est pas recommandé d'écrire vos propres modules.*

Certaines fonctionnalités sont fournies par CIDRAM pour les modules à utiliser, ce qui devrait simplifier et faciliter l'écriture de vos propres modules. Des informations sur cette fonctionnalité sont décrites ci-dessous.

#### 6.5 FONCTIONNALITÉS DES MODULES

##### 6.5.0 « $this->trigger »

Les signatures de module sont typiquement écrites avec `$this->trigger`. Dans la plupart des cas, cette méthode sera plus importante que toute autre chose pour écrire des modules.

`$this->trigger` accepte 4 paramètres : `$Condition`, `$ReasonShort`, `$ReasonLong` (optionnel), et `$DefineOptions` (optionnel).

La véracité de `$Condition` est évaluée, et si elle est true/vraie, la signature est « déclenchée ». Si false/faux, la signature *n'est pas* « déclenchée ». `$Condition` contient typiquement du code PHP pour évaluer une condition qui devrait entraîner le blocage d'une requête.

`$ReasonShort` est cité dans le champ « Motif du blocage » lorsque la signature est « déclenchée ».

`$ReasonLong` est un message facultatif à afficher à l'utilisateur/client lorsqu'il est bloqué, pour lui expliquer pourquoi il l'a été. Le message standard « Accès refusé » est utilisé lorsqu'il est omis.

`$DefineOptions` est un tableau optionnel contenant des paires clé/valeur, utilisé pour définir les options de configuration spécifiques à l'instance de requête. Les options de configuration seront appliquées lorsque la signature est « déclenchée ».

`$this->trigger` retourne true/vrai lorsque la signature est « déclenchée », et false/faux quand ce n'est pas le cas.

##### 6.5.1 « $this->bypass »

Les contournements pour les signatures sont typiquement écrits avec `$this->bypass`.

`$this->bypass` accepte 3 paramètres : `$Condition`, `$ReasonShort`, et `$DefineOptions` (optionnel).

La véracité de `$Condition` est évaluée, et si elle est true/vraie, le contournement est « déclenché ». Si false/faux, le contournement *n'est pas* « déclenché ». `$Condition` contient typiquement du code PHP pour évaluer une condition qui ne devrait *pas* entraîner le blocage d'une requête.

`$ReasonShort` est cité dans le champ « Motif du blocage » lorsque le contournement est « déclenché ».

`$DefineOptions` est un tableau optionnel contenant des paires clé/valeur, utilisé pour définir les options de configuration spécifiques à l'instance de requête. Les options de configuration seront appliquées lorsque le contournement est « déclenché ».

`$this->bypass` retourne true/vrai lorsque le contournement est « déclenché », et false/faux quand ce n'est pas le cas.

##### 6.5.2 « $this->dnsReverse »

Cela peut être utilisé pour récupérer le nom d'hôte d'une adresse IP. Si vous voulez créer un module pour bloquer des noms d'hôte, cette méthode pourrait être utile.

Exemple :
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

#### 6.6 VARIABLES DES MODULES

Les modules s'exécutent dans leur propre portée, et toutes les variables définies par un module ne seront pas accessibles aux autres modules, ni au script principal, sauf s'ils sont stockés dans le tableau `$CIDRAM` (tout le reste est vidé après la fin de l'exécution du module).

Voici quelques variables communes qui pourraient être utiles pour votre module :

Variable | Description
----|----
`$this->BlockInfo['DateTime']` | La date et l'heure actuelles.
`$this->BlockInfo['IPAddr']` | L'adresse IP pour la requête actuelle.
`$this->BlockInfo['IPAddrResolved']` | Si l'adresse IP pour la requête actuelle est une adresse 6to4, Teredo, ou ISATAP, cette adresse est résolue en son équivalent IPv4. Sinon, ce sera l'adresse IP pour la requête actuelle.
`$this->BlockInfo['ScriptIdent']` | Version de CIDRAM.
`$this->BlockInfo['Query']` | La chaîne de requête.
`$this->BlockInfo['Referrer']` | Le référent pour la requête actuelle (s'il existe).
`$this->BlockInfo['UA']` | L'agent utilisateur (user agent) pour la requête actuelle.
`$this->BlockInfo['UALC']` | L'agent utilisateur (user agent) pour la requête actuelle (en minuscules).
`$this->BlockInfo['ReasonMessage']` | Le message à afficher à l'utilisateur/client pour la requête actuelle s'ils sont bloqués.
`$this->BlockInfo['SignatureCount']` | Le nombre de signatures déclenchées pour la requête actuelle.
`$this->BlockInfo['Signatures']` | Informations de référence pour toutes les signatures déclenchées pour la requête actuelle.
`$this->BlockInfo['WhyReason']` | Informations de référence pour toutes les signatures déclenchées pour la requête actuelle.
`$this->BlockInfo['Request_Method']` | La méthode de requête pour la requête actuelle.
`$this->BlockInfo['Protocol']` | Le protocole pour la requête actuelle.

#### 6.7 <a name="REPORTING"></a>RAPPORTS

Les modules peuvent signaler des adresses IP, et peuvent enregistrer des « gestionnaires de rapports » pour décider de ce qu'il advient de ces rapports (par exemple, les envoyer à un service externe).

##### 6.7.0 SOUMETTRE UN RAPPORT

`$this->Reporter->report` accepte 3 paramètres : `$Categories` (un entier ou un tableau d'entiers), `$Comments` (une chaîne ou un tableau de chaînes) et `$IP` (l'adresse IP signalée). Les numéros de catégorie suivent les [catégories de rapports d'AbuseIPDB](https://www.abuseipdb.com/categories).

Les rapports concernant la même adresse IP sont combinés au cours d'une requête.

##### 6.7.1 ENREGISTRER UN GESTIONNAIRE DE RAPPORTS

`$this->Reporter->addHandler` accepte un callable, qui reçoit 2 paramètres :

- `array $Report`, contenant `Categories` (un tableau de numéros de catégorie), `Comments` (une seule chaîne, commençant par `Automated report` suivi de la date et de l'heure) et `IP`.
- `string $DateTime`, l'heure du rapport au format ISO 8601.

Cet exemple de module bloque les requêtes visant un fichier particulier, les signale, et écrit chaque rapport dans un fichier :

```PHP
<?php
$this->Reporter->addHandler(function (array $Report, string $DateTime) {
    \file_put_contents($this->Vault . 'my-reports.log', $Report['IP'] . ' ' . $Report['Comments'] . "\n", \FILE_APPEND);
});

if ($this->trigger(\strpos($this->BlockInfo['rURI'], '/secret.sql') !== false, 'Probe')) {
    $this->Reporter->report([15, 21], ['Probe for SQL dumps detected.'], $this->BlockInfo['IPAddr']);
}
```

##### 6.7.2 QUAND LES GESTIONNAIRES SONT APPELÉS

Les gestionnaires sont appelés une fois pour chaque adresse IP signalée, après la fin de l'exécution des modules et des règles auxiliaires. À noter :

- Un rapport n'est transmis aux gestionnaires que s'il comporte au moins une catégorie et au moins un commentaire.
- Aucun gestionnaire n'est appelé pour les requêtes sur liste blanche, lorsqu'une règle auxiliaire supprime les rapports, ou lorsque l'étape **Traiter les rapports** est désactivée.
- Lorsqu'aucun gestionnaire n'est enregistré, les rapports ne sont envoyés nulle part. Si `logging➡report_log` est défini, les rapports comportant des commentaires sont tout de même journalisés (marqués comme échoués).

#### 6.8 <a name="READING_IP_TRACKING"></a>LIRE LES DONNÉES DE SURVEILLANCE DES IP DEPUIS UN AUTRE CODE PHP

Un autre code PHP peut lire les données de surveillance des IP de CIDRAM via son cache (CIDRAM v4+) :

```PHP
<?php
require_once '/path/to/the/vault/directory/loader.php';
$CIDRAM = new \CIDRAM\CIDRAM\Core();
$CIDRAM->initialiseCache();

// Le nombre d'infractions pour une adresse IP, ou false si elle n'est pas surveillée.
$Infractions = $CIDRAM->Cache->getEntry('Tracking-192.0.2.1');

// Toutes les adresses IP surveillées.
$Entries = $CIDRAM->Cache->getAllEntriesWhere('~^Tracking-(?!.*-MinimumTime$)(.+)$~', '\1');
foreach ($Entries as $IPAddr => $Entry) {
    echo $IPAddr . ': ' . $Entry['Data'] . ' infractions, expires ' . date('c', $Entry['Time']) . "\n";
}
```

Une adresse IP est interdite lorsque son nombre d'infractions atteint `signatures➡infraction_limit`. Si votre fichier de configuration ou de cache ne se trouve pas à son emplacement par défaut, transmettez leurs chemins au constructeur, comme décrit pour les [notifications par e-mail](#user-content-AUX_EMAIL).

---


### 7. <a name="SECTION7"></a>PROBLÈMES DE COMPATIBILITÉ CONNUS

Les paquets et produits suivants ont été jugés incompatibles avec CIDRAM :
- __[Endurance Page Cache](https://github.com/CIDRAM/CIDRAM/issues/52)__
- __[Mix.com](https://github.com/CIDRAM/CIDRAM/issues/80)__

Des modules ont été mis à disposition pour garantir que les paquets et produits suivants soient compatibles avec CIDRAM :
- __[BunnyCDN](https://github.com/CIDRAM/CIDRAM/issues/56)__
- __[Quic cloud](https://wordpress.org/support/topic/quic-dot-cloud-requires-all-ips-allowed/)__

*Voir également : [Tableaux de Compatibilité](https://maikuolan.github.io/Compatibility-Charts/).*

---


### 8. <a name="SECTION8"></a>QUESTIONS FRÉQUEMMENT POSÉES (FAQ)

- [CIDRAM peut-il bloquer des pays entiers ?](#user-content-BLOCK_ENTIRE_COUNTRIES)
- [À quelle fréquence les signatures sont-elles mises à jour ?](#user-content-SIGNATURE_UPDATE_FREQUENCY)
- [J'ai rencontré un problème lors de l'utilisation de CIDRAM et je ne sais pas quoi faire à ce sujet ! Aidez-moi !](#user-content-ENCOUNTERED_PROBLEM_WHAT_TO_DO)
- [CIDRAM m'a bloqué l'accès à un site web que je veux visiter ! Aidez-moi !](#user-content-BLOCKED_WHAT_TO_DO)
- [Je me suis bloqué moi-même, ou je suis verrouillé hors de ma propre installation de CIDRAM ! Comment puis-je récupérer l'accès ?](#user-content-RECOVERY)
- [Je veux utiliser CIDRAM v2~v4 avec une version de PHP antérieure à 7.2 ; pouvez-vous m'aider ?](#user-content-MINIMUM_PHP_VERSION_V3)
- [Puis-je utiliser une seule installation de CIDRAM pour protéger plusieurs domaines ?](#user-content-PROTECT_MULTIPLE_DOMAINS)
- [Je ne veux pas l'installer et le configurer moi-même ; puis-je vous payer pour tout faire à ma place ?](#user-content-PAY_YOU_TO_DO_IT)
- [Puis-je vous embaucher, ou embaucher l'un des développeurs de ce projet, pour un travail privé ?](#user-content-HIRE_FOR_PRIVATE_WORK)
- [J'ai besoin de modifications spécialisées, de personnalisations, etc. Pouvez-vous m'aider ?](#user-content-SPECIALIST_MODIFICATIONS)
- [Je suis développeur, concepteur de sites web ou programmeur. Puis-je accepter ou proposer des travaux liés à ce projet ?](#user-content-ACCEPT_OR_OFFER_WORK)
- [Je veux contribuer au projet. Puis-je le faire ?](#user-content-WANT_TO_CONTRIBUTE)
- [Puis-je utiliser cron pour mettre à jour automatiquement ?](#user-content-CRON_TO_UPDATE_AUTOMATICALLY)
- [Quelles sont les « infractions » ?](#user-content-WHAT_ARE_INFRACTIONS)
- [Est-ce que CIDRAM peut bloquer les noms d'hôte ?](#user-content-BLOCK_HOSTNAMES)
- [Que puis-je utiliser pour « default_dns » ?](#user-content-WHAT_CAN_I_USE_FOR_DEFAULT_DNS)
- [Puis-je utiliser CIDRAM pour protéger des éléments autres que des sites web (par exemple, serveurs de messagerie, FTP, SSH, IRC, etc.) ?](#user-content-PROTECT_OTHER_THINGS)
- [Des problèmes surviendront-ils si j'utilise CIDRAM en même temps que des CDN ou des services de cache ?](#user-content-CDN_CACHING_PROBLEMS)
- [Est-ce que CIDRAM va protéger mon site web contre les attaques DDoS ?](#user-content-DDOS_ATTACKS)
- [Lorsque j'active ou désactive des modules ou des fichiers de signatures via la page des mises à jour, ils sont triés par ordre alphanumérique dans la configuration. Puis-je changer la façon dont ils sont triés ?](#user-content-CHANGE_COMPONENT_SORT_ORDER)
- [Qu'est-ce qu'un « PDO DSN » ? Comment utiliser PDO avec CIDRAM ?](#user-content-HOW_TO_USE_PDO)
- [CIDRAM bloque mes cronjobs ; comment y remédier ?](#user-content-BLOCK_CRON)
- [Que signifient « dans la limite de signatures » et « marqué pour l'utilisation » pour les CAPTCHA ?](#user-content-SIGNATURE_LIMIT_AND_MARKED)

#### <a name="BLOCK_ENTIRE_COUNTRIES"></a>CIDRAM peut-il bloquer des pays entiers ?

Oui. La façon la plus simple de le faire serait d'installer le module BGPView ou le module IP-API et de le configurer en fonction de vos besoins.

#### <a name="SIGNATURE_UPDATE_FREQUENCY"></a>À quelle fréquence les signatures sont-elles mises à jour ?

La fréquence de mise à jour varie selon les fichiers de signatures en question. Tous les mainteneurs de fichiers de signatures pour CIDRAM tentent généralement de conserver leurs signatures aussi à jour que possible, mais comme nous avons tous d'autres engagements et une vie en dehors du projet, et comme aucun de nous n'est rémunéré pour son travail sur le projet, un calendrier de mise à jour précis ne peut être garanti. Généralement, les signatures sont mises à jour chaque fois qu'il y a suffisamment de temps pour le faire, et les mainteneurs tentent généralement de prioriser en fonction de la nécessité et de la fréquence à laquelle des changements se produisent entre les plages. L'aide est toujours appréciée si vous êtes prêt à en offrir.

#### <a name="ENCOUNTERED_PROBLEM_WHAT_TO_DO"></a>J'ai rencontré un problème lors de l'utilisation de CIDRAM et je ne sais pas quoi faire à ce sujet ! Aidez-moi !

- Utilisez-vous la dernière version du logiciel ? Utilisez-vous les dernières versions de vos fichiers de signatures ? Si la réponse à l'une ou l'autre de ces deux questions est non, essayez d'abord de tout mettre à jour, puis vérifiez si le problème persiste. Si elle persiste, continuez à lire.
- Avez-vous vérifié toute la documentation ? Si non, veuillez le faire. Si le problème ne peut être résolu en utilisant la documentation, continuez à lire.
- Avez-vous vérifié la **[page des issues](https://github.com/CIDRAM/CIDRAM/issues)**, pour voir si le problème a déjà été mentionné ? S'il a déjà été mentionné, vérifiez si des suggestions, des idées et/ou des solutions ont été fournies, et suivez-les si nécessaire pour essayer de résoudre le problème.
- Si le problème persiste, demandez de l'aide en créant un nouveau issue sur la page des issues.

#### <a name="BLOCKED_WHAT_TO_DO"></a>CIDRAM m'a bloqué l'accès à un site web que je veux visiter ! Aidez-moi !

CIDRAM fournit un moyen pour les propriétaires de sites web de bloquer le trafic indésirable, mais il revient aux propriétaires de sites web de décider eux-mêmes comment ils veulent utiliser CIDRAM. Dans le cas des faux positifs relatifs aux fichiers de signatures normalement inclus dans CIDRAM, des corrections peuvent être apportées ; mais pour être débloqué sur des sites web spécifiques, vous devrez contacter les propriétaires des sites web en question. Lorsque des corrections sont apportées, ils devront, à tout le moins, mettre à jour leurs fichiers de signatures et/ou leur installation ; et dans d'autres cas (par exemple, lorsqu'ils ont modifié leur installation, créé leurs propres signatures personnalisées, etc.), la responsabilité de résoudre votre problème leur revient entièrement, car elle échappe à notre contrôle.

#### <a name="RECOVERY"></a>Je me suis bloqué moi-même, ou je suis verrouillé hors de ma propre installation de CIDRAM ! Comment puis-je récupérer l'accès ?

*Cette entrée s'adresse aux propriétaires de sites web et aux administrateurs. Si vous êtes un visiteur à qui l'accès au site web de quelqu'un d'autre est bloqué, consultez plutôt [l'entrée ci-dessus](#user-content-BLOCKED_WHAT_TO_DO).*

Choisissez la situation qui décrit le mieux la vôtre.

__Je suis bloqué sur mon site web, mais je peux encore accéder à l'accès frontal.__ Le point d'entrée de l'accès frontal n'est normalement pas protégé (voir la section 4.1), vous pouvez donc généralement encore vous connecter.
- Utilisez la page « Test IP » pour tester votre adresse IP. Le champ « Motif du blocage » vous indiquera pourquoi elle est bloquée.
- Si votre adresse IP a été bannie à cause d'infractions, ouvrez la page « Surveillance IP » et effacez son entrée (voir aussi [Quelles sont les « infractions » ?](#user-content-WHAT_ARE_INFRACTIONS)).
- Sinon, créez sur la page « Règles auxiliaires » une règle utilisant l'action « mettre la requête sur la liste blanche », avec une condition portant sur votre adresse IP.

__Je suis bloqué et je ne peux pas accéder à l'accès frontal.__
- Essayez d'accéder à l'accès frontal depuis une autre adresse IP (p. ex., via les données mobiles ou un autre réseau), puis continuez comme ci-dessus. Notez qu'un VPN peut lui aussi être bloqué.
- Vous pouvez aussi placer votre adresse IP en liste blanche en modifiant directement des fichiers. Créez dans le répertoire « signatures » un nouveau fichier de signatures personnalisé contenant une ligne telle que `203.0.113.45/32 Whitelist` (avec votre propre adresse IP ; pour IPv6, utilisez `/128`), et citez-le dans la directive `ipv4` (ou `ipv6`) de la catégorie `components` de votre fichier de configuration (voir la section 6.3.2).

__Je suis verrouillé hors de l'accès frontal à cause de trop nombreuses tentatives de connexion échouées__ (« Nombre maximal de tentatives de connexion dépassé »). Après `frontend➡max_login_attempts` tentatives échouées (défaut = 5), CIDRAM refuse toute nouvelle tentative de connexion depuis cette adresse IP pendant au moins un jour (plus longtemps si vous avez défini `max_login_attempts` au-dessus de la valeur par défaut).
- Vous pouvez attendre, ou vous connecter depuis une autre adresse IP.
- Vous pouvez aussi vider le cache. Si vous utilisez la mise en cache par fichier plat (flatfile ; le défaut quand aucun autre cache n'est utilisé), supprimez le fichier `cache.dat` de votre vault. Cela supprime aussi d'autres données mises en cache (p. ex., les statistiques et la surveillance IP), ce qui n'affecte pas le fonctionnement. Si vous utilisez APCu, Memcached, Redis ou PDO, supprimez du cache concerné, selon votre configuration, les entrées commençant par la valeur de `supplementary_cache_options➡prefix` (défaut = `CIDRAM_`), ou videz ce cache.

__J'ai oublié mon mot de passe de l'accès frontal.__ Les comptes de l'accès frontal sont stockés dans votre fichier de configuration, sous forme d'entrées nommées `user.` suivi du nom d'utilisateur, contenant chacune un hash de mot de passe et une valeur de permissions (`1` signifie un accès complet). Pour remplacer un mot de passe, générez un nouveau hash (p. ex., avec la commande ci-dessous) et remplacez la valeur de `password` dans l'entrée par le résultat. Changez-le de nouveau dès que possible pour quelque chose que vous seul connaissez, et ne laissez pas le mot de passe par défaut en place.

```
php -r 'echo password_hash("votre-nouveau-mot-de-passe", PASSWORD_DEFAULT), "\n";'
```

__Mon fichier de configuration est manquant, corrompu ou a été écrasé (p. ex., par une mise à jour).__
- CIDRAM continue de fonctionner avec les valeurs par défaut de `defaults.yml`, mais vos personnalisations ne seront pas appliquées et personne ne peut se connecter à l'accès frontal : pour des raisons de sécurité, l'identifiant par défaut `admin`/`password` n'est pas inclus dans `defaults.yml`.
- Si vous avez une sauvegarde (p. ex., une exportée depuis la page « Sauvegarde de données »), restaurez-la. Sinon, créez dans votre vault un nouveau `config.yml` ne contenant qu'une entrée de compte, comme ci-dessous (en remplaçant le hash par le vôtre), puis connectez-vous et reconfigurez selon vos besoins :

```YAML
user.admin:
 password: "$2y$10$..."
 permissions: 1
```

- Si `defaults.yml` lui-même est manquant ou illisible, CIDRAM cesse complètement de fonctionner et affiche « [CIDRAM] Can't read the defaults file! Can't continue until this is resolved. » (en anglais uniquement). Restaurez `defaults.yml` à partir d'une copie neuve de la même version du paquet.
- Pour éviter cette situation, exportez une sauvegarde de votre configuration avant de mettre à jour ou d'effectuer des modifications importantes.

__Tester depuis la ligne de commande.__ Si vous ne pouvez pas utiliser l'accès frontal, vous pouvez quand même vérifier si une adresse IP est bloquée grâce au mode CLI. Créez un script contenant ce qui suit, exécutez-le depuis votre terminal (p. ex., `php /path/to/script.php`) et saisissez `test` suivi de l'adresse IP (le mode CLI n'est pas accessible via un serveur web).

```PHP
<?php
require_once '/path/to/the/vault/directory/loader.php';
(new \CIDRAM\CIDRAM\FrontEnd())->cli();
```

__En dernier recours__, vous pouvez retirer ou commenter temporairement votre point d'entrée protecteur (p. ex., la ligne `auto_prepend_file`, ou le code qui appelle la méthode « protect ») afin que CIDRAM ne bloque plus rien pendant que vous réglez le problème. Votre site web restera sans protection jusqu'à ce que vous le rétablissiez.

Si votre situation n'est pas couverte ici, ou si vous avez besoin d'éclaircissements, veuillez créer une nouvelle issue sur la **[page des issues](https://github.com/CIDRAM/CIDRAM/issues)**.
#### <a name="MINIMUM_PHP_VERSION_V3"></a>Je veux utiliser CIDRAM v2~v4 avec une version de PHP antérieure à 7.2 ; pouvez-vous m'aider ?

Non. PHP≥7.2 est une exigence minimale pour CIDRAM v2~v4.

*Voir également : [Tableaux de Compatibilité](https://maikuolan.github.io/Compatibility-Charts/).*

#### <a name="PROTECT_MULTIPLE_DOMAINS"></a>Puis-je utiliser une seule installation de CIDRAM pour protéger plusieurs domaines ?

Oui. Les installations de CIDRAM ne sont pas naturellement liées à des domaines spécifiques et peuvent donc être utilisées pour protéger plusieurs domaines. Généralement, nous appelons « installations à un seul domaine » (« single-domain installations ») les installations de CIDRAM qui protègent un seul domaine, et « installations multi-domaines » (« multi-domain installations ») celles qui protègent plusieurs domaines et/ou sous-domaines. Si vous utilisez une installation multi-domaines et que vous avez besoin d'utiliser différents ensembles de fichiers de signatures pour différents domaines, ou que CIDRAM soit configuré différemment selon les domaines, c'est possible. Après avoir chargé le fichier de configuration (`config.yml`), CIDRAM vérifiera l'existence d'un « fichier de substitution de configuration » spécifique au domaine (ou sous-domaine) demandé (`le-domaine-requêté.tld.config.yml`) et, s'il en trouve un, les valeurs de configuration qu'il définit seront utilisées pour l'instance d'exécution à la place des valeurs de configuration définies par le fichier de configuration. Les fichiers de substitution de configuration sont identiques au fichier de configuration et, à votre discrétion, peuvent contenir l'intégralité des directives de configuration disponibles pour CIDRAM, ou seulement la petite partie qui diffère des valeurs normalement définies par le fichier de configuration. Les fichiers de substitution de configuration sont nommés selon le domaine auquel ils sont destinés (ainsi, par exemple, si vous avez besoin d'un fichier de substitution de configuration pour le domaine `https://www.some-domain.tld/`, il doit être nommé `some-domain.tld.config.yml` et placé dans la vault à côté du fichier de configuration `config.yml`). Le nom de domaine pour l'instance d'exécution est dérivé de l'en-tête `HTTP_HOST` de la requête ; « www » est ignoré.

#### <a name="PAY_YOU_TO_DO_IT"></a>Je ne veux pas l'installer et le configurer moi-même ; puis-je vous payer pour tout faire à ma place ?

Peut-être. Ceci est examiné au cas par cas. Faites-nous savoir ce dont vous avez besoin et ce que vous proposez, et nous vous dirons si nous pouvons vous aider.

#### <a name="HIRE_FOR_PRIVATE_WORK"></a>Puis-je vous embaucher, ou embaucher l'un des développeurs de ce projet, pour un travail privé ?

*Voir la réponse précédente.*

#### <a name="SPECIALIST_MODIFICATIONS"></a>J'ai besoin de modifications spécialisées, de personnalisations, etc. Pouvez-vous m'aider ?

*Voir la réponse précédente.*

#### <a name="ACCEPT_OR_OFFER_WORK"></a>Je suis développeur, concepteur de sites web ou programmeur. Puis-je accepter ou proposer des travaux liés à ce projet ?

Oui. Notre licence ne l'interdit pas.

#### <a name="WANT_TO_CONTRIBUTE"></a>Je veux contribuer au projet. Puis-je le faire ?

Oui. Les contributions au projet sont les bienvenues. Consultez « CONTRIBUTING.md » pour plus d'informations.

#### <a name="CRON_TO_UPDATE_AUTOMATICALLY"></a>Puis-je utiliser cron pour mettre à jour automatiquement ?

Oui. Une API est intégrée au frontal pour interagir avec la page des mises à jour via des scripts externes. Un script séparé, « [Cronable](https://github.com/Maikuolan/Cronable) », est disponible et peut être utilisé par votre gestionnaire de tâches cron ou votre planificateur pour mettre à jour automatiquement ce paquet et d'autres paquets pris en charge (ce script fournit sa propre documentation).

#### <a name="WHAT_ARE_INFRACTIONS"></a>Quelles sont les « infractions » ?

Le « compte des signatures » et les « infractions » se rapportent tous deux à la gravité et au nombre de signatures déclenchées lors d'une requête particulière, que ce soit en raison de fichiers de signatures, de modules, de règles auxiliaires ou autres ; mais alors que le « compte des signatures » ne persiste pas au-delà de cette requête particulière, les « infractions » peuvent persister sur un nombre quelconque de requêtes, aussi longtemps que le détermine la directive `default_tracktime`.

Cela fournit un mécanisme pour garantir que les requêtes provenant de sources potentiellement dangereuses puissent être bloquées lors de requêtes ultérieures provenant de cette même source, lorsqu'elle a déjà été bloquée lors d'une requête antérieure en raison d'un nombre suffisant d'infractions.

#### <a name="BLOCK_HOSTNAMES"></a>Est-ce que CIDRAM peut bloquer les noms d'hôte ?

Oui. Ceci peut être réalisé en créant une règle auxiliaire ou un module personnalisé.

![Une règle auxiliaire pour bloquer les noms d'hôte](https://raw.githubusercontent.com/CIDRAM/Docs/master/assets/auxrule_block_hostname.png)

#### <a name="WHAT_CAN_I_USE_FOR_DEFAULT_DNS"></a>Que puis-je utiliser pour « default_dns » ?

Généralement, l'adresse IP de tout serveur DNS fiable devrait suffire. Si vous recherchez des suggestions, [public-dns.info](https://public-dns.info/) et [OpenNIC](https://servers.opennic.org/) fournissent des listes détaillées de serveurs DNS publics connus. Sinon, consultez le tableau ci-dessous :

IP | Opérateur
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

*Remarque : Je ne donne aucune garantie et ne fais aucune déclaration concernant les pratiques de confidentialité, la sécurité, l'efficacité ou la fiabilité des services DNS listés ou d'autres. Veuillez faire vos propres recherches avant de prendre des décisions à leur sujet.*

#### <a name="PROTECT_OTHER_THINGS"></a>Puis-je utiliser CIDRAM pour protéger des éléments autres que des sites web (par exemple, serveurs de messagerie, FTP, SSH, IRC, etc.) ?

Légalement, c'est possible, mais ce n'est pas recommandé, pour des raisons techniques et pratiques. Notre licence ne limite pas les technologies dans lesquelles CIDRAM peut être mis en œuvre, mais CIDRAM est un WAF (Web Application Firewall) et a toujours été conçu pour protéger les sites web. Parce qu'il n'a pas été conçu pour d'autres technologies, il est improbable qu'il soit efficace ou qu'il offre une protection fiable pour celles-ci, sa mise en œuvre risque d'être difficile, et le risque de faux positifs et de détections manquées est très élevé.

#### <a name="CDN_CACHING_PROBLEMS"></a>Des problèmes surviendront-ils si j'utilise CIDRAM en même temps que des CDN ou des services de cache ?

Peut-être. Cela dépend de la nature du service en question et de la façon dont vous l'utilisez. Généralement, si vous mettez en cache seulement des ressources statiques (images, CSS, etc. ; tout ce qui ne change généralement pas au fil du temps), il ne devrait pas y avoir de problèmes. Mais il peut y avoir des problèmes si vous mettez en cache des données qui seraient normalement générées dynamiquement à la demande, ou si vous mettez en cache les résultats des requêtes POST (cela rendrait essentiellement votre site web et son environnement obligatoirement statiques, et CIDRAM est peu susceptible d'apporter un bénéfice significatif dans un environnement obligatoirement statique). Il peut également exister des exigences de configuration spécifiques pour CIDRAM, selon le service CDN ou le service de mise en cache que vous utilisez (vous devez vous assurer que CIDRAM est correctement configuré pour le service CDN ou le service de mise en cache spécifique que vous utilisez). Si CIDRAM n'est pas correctement configuré, vous risquez d'obtenir des faux positifs et des détections manquées.

#### <a name="DDOS_ATTACKS"></a>Est-ce que CIDRAM va protéger mon site web contre les attaques DDoS ?

Réponse courte : Non.

Réponse légèrement plus longue : CIDRAM vous aidera à réduire l'impact que le trafic indésirable peut avoir sur votre site web (réduisant ainsi les coûts de bande passante de votre site web), à réduire l'impact que le trafic indésirable peut avoir sur votre matériel (par exemple, la capacité de votre serveur à traiter et à servir des requêtes), et peut aider à réduire les autres effets négatifs potentiels associés au trafic indésirable. Cependant, il y a deux choses importantes à garder à l'esprit pour comprendre cette question.

Premièrement, CIDRAM est un paquet PHP, et fonctionne donc sur la machine où PHP est installé. Cela signifie que CIDRAM peut seulement voir et bloquer une requête *après* que le serveur l'a déjà reçue. Deuxièmement, une [atténuation des attaques DDoS](https://fr.wikipedia.org/wiki/Mitigation_de_DDoS) efficace devrait filtrer les requêtes *avant* qu'elles n'atteignent le serveur ciblé par l'attaque DDoS. Idéalement, les attaques DDoS devraient être détectées et atténuées par des solutions capables de supprimer ou de réacheminer le trafic associé aux attaques, avant même qu'elles n'atteignent le serveur ciblé.

Cela peut être mis en œuvre en utilisant des solutions matérielles sur site dédiées, et/ou des solutions basées sur le cloud, telles que des services dédiés d'atténuation DDoS, l'acheminement du DNS d'un domaine via des réseaux résistants aux attaques DDoS, le filtrage basé sur le cloud, ou une combinaison de ceux-ci. En tout cas, ce sujet est trop complexe pour être expliqué en détail en un paragraphe ou deux ; je recommande donc de faire d'autres recherches si c'est un sujet qui vous intéresse. Lorsque la véritable nature des attaques DDoS est bien comprise, cette réponse prend tout son sens.

#### <a name="CHANGE_COMPONENT_SORT_ORDER"></a>Lorsque j'active ou désactive des modules ou des fichiers de signatures via la page des mises à jour, ils sont triés par ordre alphanumérique dans la configuration. Puis-je changer la façon dont ils sont triés ?

Oui. Si vous devez forcer l'exécution de certains fichiers dans un ordre spécifique, vous pouvez ajouter des données arbitraires avant leurs noms dans la directive de configuration où elles sont listées, séparées par un signe deux-points. Lorsque la page des mises à jour trie à nouveau les fichiers, ces données arbitraires ajoutées affectent l'ordre de tri, de sorte qu'ils s'exécutent dans l'ordre que vous souhaitez, sans avoir besoin de renommer l'un d'entre eux.

Par exemple, en supposant une directive de configuration avec des fichiers listés comme suit :

```YAML
modules: |
 file1.php
 file2.php
 file3.php
 file4.php
 file5.php
```

Si vous voulez que `file3.php` s'exécute en premier, vous pouvez ajouter quelque chose comme `aaa:` avant le nom du fichier :

```YAML
modules: |
 file1.php
 file2.php
 aaa:file3.php
 file4.php
 file5.php
```

Ensuite, si un nouveau fichier, `file6.php`, est activé, lorsque la page des mises à jour les trie à nouveau, le résultat devrait être le suivant :

```YAML
modules: |
 aaa:file3.php
 file1.php
 file2.php
 file4.php
 file5.php
 file6.php
```

Inversement, si vous voulez qu'un fichier s'exécute en dernier, vous pouvez ajouter quelque chose comme `zzz:` avant son nom. Dans tous les cas, vous n'aurez pas besoin de renommer le fichier en question.

#### <a name="HOW_TO_USE_PDO"></a>Qu'est-ce qu'un « PDO DSN » ? Comment utiliser PDO avec CIDRAM ?

« PDO » est un acronyme pour « [PHP Data Objects](https://www.php.net/manual/fr/intro.pdo.php) » (objets de données PHP). Il fournit une interface permettant à PHP de se connecter à certains systèmes de base de données couramment utilisés par diverses applications PHP.

« DSN » est un acronyme pour « [data source name](https://fr.wikipedia.org/wiki/Data_Source_Name) » (nom de source de données). Le « PDO DSN » explique à PDO comment se connecter à une base de données.

CIDRAM offre la possibilité d'utiliser PDO à des fins de mise en cache. Pour que cela fonctionne correctement, vous devez configurer CIDRAM en conséquence (en activant PDO), créer une nouvelle base de données à utiliser par CIDRAM (si vous n'en avez pas déjà une en tête), puis créer une nouvelle table dans votre base de données conformément à la structure décrite ci-dessous.

Lorsqu'une connexion à la base de données réussit mais que la table nécessaire n'existe pas, CIDRAM tentera de la créer automatiquement. Cependant, ce comportement n'a pas été testé de manière approfondie et le succès ne peut pas être garanti.

Bien sûr, cela ne s'applique que si vous souhaitez réellement que CIDRAM utilise PDO. Si vous êtes satisfait que CIDRAM utilise la mise en cache en fichiers plats (son option par défaut), ou l'une des autres options de mise en cache proposées, vous n'aurez pas besoin de configurer des bases de données, des tables, etc.

La structure décrite ci-dessous utilise « cidram » comme nom de base de données, mais vous pouvez utiliser le nom que vous souhaitez pour votre base de données, tant que ce même nom est reproduit dans votre configuration DSN.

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

La directive de configuration `pdo_dsn` de CIDRAM doit être définie comme décrit ci-dessous.

```
En fonction du pilote de base de données utilisé ...
├─4d (Avertissement : Expérimental, non testé, non recommandé !)
│ │
│ │         ╔═══════╗
│ └─4D:host=localhost;charset=UTF-8
│           ╚╤══════╝
│            └L'hôte avec lequel se connecter pour trouver la base de données.
├─cubrid
│ │
│ │             ╔═══════╗      ╔═══╗        ╔═════╗
│ └─cubrid:host=localhost;port=33000;dbname=example
│               ╚╤══════╝      ╚╤══╝        ╚╤════╝
│                │              │            └Le nom de la base de données à
│                │              │             utiliser.
│                │              │
│                │              └Le numéro de port auquel se connecter.
│                │
│                └L'hôte avec lequel se connecter pour trouver la base de
│                 données.
├─dblib
│ │
│ │ ╔═══╗      ╔═══════╗        ╔═════╗
│ └─dblib:host=localhost;dbname=example
│   ╚╤══╝      ╚╤══════╝        ╚╤════╝
│    │          │                └Le nom de la base de données à utiliser.
│    │          │
│    │          └L'hôte avec lequel se connecter pour trouver la base de
│    │           données.
│    │
│    └Valeurs possibles : « mssql », « sybase », « dblib ».
├─firebird
│ │
│ │                 ╔═══════════════════╗
│ └─firebird:dbname=/path/to/database.fdb
│                   ╚╤══════════════════╝
│                    ├Peut être un chemin d'accès à un fichier de base de
│                    │données local.
│                    │
│                    ├Peut se connecter avec un hôte et un numéro de port.
│                    │
│                    └Vous devriez vous référer à la documentation Firebird si
│                     vous voulez l'utiliser.
├─ibm
│ │
│ │         ╔═════╗
│ └─ibm:DSN=example
│           ╚╤════╝
│            └Avec quelle base de données cataloguée vous connecter.
├─informix
│ │
│ │              ╔═════╗
│ └─informix:DSN=example
│                ╚╤════╝
│                 └Avec quelle base de données cataloguée vous connecter.
├─mysql (Le plus recommandé !)
│ │
│ │              ╔═════╗      ╔═══════╗      ╔══╗
│ └─mysql:dbname=example;host=localhost;port=3306
│                ╚╤════╝      ╚╤══════╝      ╚╤═╝
│                 │            │              └Le numéro de port auquel se
│                 │            │               connecter.
│                 │            │
│                 │            └L'hôte avec lequel se connecter pour trouver la
│                 │             base de données.
│                 │
│                 └Le nom de la base de données à utiliser.
├─oci
│ │
│ │            ╔═════╗
│ └─oci:dbname=example
│              ╚╤════╝
│               ├Peut faire référence à la base de données cataloguée
│               │spécifique.
│               │
│               ├Peut se connecter avec un hôte et un numéro de port.
│               │
│               └Vous devriez vous référer à la documentation Oracle si vous
│                voulez l'utiliser.
├─odbc
│ │
│ │      ╔═════╗
│ └─odbc:example
│        ╚╤════╝
│         ├Peut faire référence à la base de données cataloguée spécifique.
│         │
│         ├Peut se connecter avec un hôte et un numéro de port.
│         │
│         └Vous devriez vous référer à la documentation ODBC/DB2 si vous voulez
│          l'utiliser.
├─pgsql
│ │
│ │            ╔═══════╗      ╔══╗        ╔═════╗
│ └─pgsql:host=localhost;port=5432;dbname=example
│              ╚╤══════╝      ╚╤═╝        ╚╤════╝
│               │              │           └Le nom de la base de données à
│               │              │            utiliser.
│               │              │
│               │              └Le numéro de port auquel se connecter.
│               │
│               └L'hôte avec lequel se connecter pour trouver la base de
│                données.
├─sqlite
│ │
│ │        ╔════════╗
│ └─sqlite:example.db
│          ╚╤═══════╝
│           └Le chemin d'accès au fichier de base de données local à utiliser.
└─sqlsrv
  │
  │               ╔═══════╗ ╔══╗          ╔═════╗
  └─sqlsrv:Server=localhost,1521;Database=example
                  ╚╤══════╝ ╚╤═╝          ╚╤════╝
                   │         │             └Le nom de la base de données à
                   │         │              utiliser.
                   │         │
                   │         └Le numéro de port auquel se connecter.
                   │
                   └L'hôte avec lequel se connecter pour trouver la base de
                    données.
```

Si vous ne savez pas quoi utiliser pour une partie particulière de votre DSN, essayez d'abord la valeur telle quelle, sans rien changer, et vérifiez si cela fonctionne.

Notez que `pdo_username` et `pdo_password` doivent être identiques au nom d'utilisateur et au mot de passe que vous avez choisis pour votre base de données.

#### <a name="BLOCK_CRON"></a>CIDRAM bloque mes cronjobs ; comment y remédier ?

Si vous utilisez un fichier dédié aux cronjobs, et si ce fichier n'a pas besoin d'être appelé lors de requêtes utilisateur normales (c'est-à-dire en dehors du contexte de cronjobs), le moyen le plus simple de résoudre ce problème serait de vous assurer que CIDRAM n'est pas exécuté du tout pendant vos cronjobs (c'est-à-dire ne rattachez pas CIDRAM au fichier chargé de gérer vos cronjobs).

Sinon, si ce n'est pas possible, mais que l'adresse IP de votre serveur cron est relativement stable et prévisible, vous pouvez essayer de la mettre en liste blanche, soit en créant une signature de liste blanche dans un fichier de signatures personnalisé, soit en créant une règle auxiliaire à cet effet. Si l'adresse IP de votre serveur cron change régulièrement et n'est pas particulièrement prévisible, mais reste néanmoins au sein du même réseau, vous pouvez essayer d'ajouter à votre fichier `ignore.dat` le nom de la section de signatures qui le bloque en premier lieu.

Si vous avez essayé toutes ces idées et qu'aucune d'elles n'a fonctionné pour vous, ou si vous avez besoin d'aide pour savoir comment le faire, vous pouvez créer un nouveau issue sur la page des issues de CIDRAM pour demander de l'aide.

#### <a name="SIGNATURE_LIMIT_AND_MARKED"></a>Que signifient « dans la limite de signatures » et « marqué pour l'utilisation » pour les CAPTCHA ?

Ces termes apparaissent dans les descriptions des options de `captcha➡usemode`.

Chaque fois qu'une signature se déclenche, le « nombre de signatures » de la requête augmente de un (les bypasses le réduisent). Une requête est __dans la limite de signatures__ lorsque son nombre de signatures ne dépasse pas `captcha➡signature_limit`. Par exemple, avec une limite de `1`, un CAPTCHA peut être proposé à une requête bloquée ayant déclenché une signature, mais pas à une requête bloquée ayant déclenché deux signatures. Cela permet de proposer des CAPTCHA aux requêtes seulement légèrement suspectes, mais pas à celles qui sont bloquées pour plusieurs raisons.

Une requête est __marquée pour l'utilisation__ avec un CAPTCHA lorsque quelque chose l'a spécifiquement sélectionnée pour ce CAPTCHA, par exemple une règle auxiliaire pour laquelle l'option **Marquez pour une utilisation avec** est activée pour ce CAPTCHA. Avec `usemode` 2, les requêtes bloquées ne se voient proposer le CAPTCHA que si elles sont marquées pour l'utilisation. Avec `usemode` 5, il en va de même pour les requêtes bloquées, et le CAPTCHA est également proposé aux requêtes non bloquées.

---


### 9. <a name="SECTION9"></a>INFORMATION LÉGALE

#### 9.0 PRÉAMBULE DE LA SECTION

Cette section de la documentation est destinée à décrire les considérations juridiques possibles concernant l'utilisation et la mise en œuvre du paquet, et à fournir quelques informations de base connexes. Cela peut être important pour certains utilisateurs afin de garantir le respect des exigences légales qui peuvent exister dans les pays où ils opèrent, et certains utilisateurs peuvent avoir besoin d'ajuster leurs politiques de site web conformément à ces informations.

Veuillez noter que je (l'auteur du paquet) ne suis ni avocat ni professionnel du droit qualifié, de quelque nature que ce soit. Par conséquent, je ne suis pas légalement qualifié pour fournir des conseils juridiques. De plus, dans certains cas, les exigences légales peuvent varier selon les pays et les juridictions, et ces différentes exigences juridiques peuvent parfois entrer en conflit (comme, par exemple, dans le cas des pays qui favorisent le droit à la [vie privée](https://fr.wikipedia.org/wiki/Vie_priv%C3%A9e) et le [droit à l'oubli](https://fr.wikipedia.org/wiki/Droit_%C3%A0_l%27oubli), par rapport aux pays qui favorisent la [conservation des données](https://fr.wikipedia.org/wiki/Conservation_des_donn%C3%A9es) étendue). Considérez également que l'accès au paquet n'est pas limité à des pays ou des juridictions spécifiques, et que la base d'utilisateurs du paquet est donc susceptible d'être géographiquement diversifiée. Ces points pris en compte, je ne suis pas en mesure de dire ce que signifie être « conforme à la loi » pour tous les utilisateurs, à tous égards. Cependant, j'espère que les informations contenues dans le présent document vous aideront à décider de ce que vous devez faire pour respecter la loi dans le cadre du paquet. Si vous avez des doutes ou des préoccupations concernant les informations contenues dans le présent document, ou si vous avez besoin d'aide supplémentaire et de conseils d'un point de vue juridique, je vous recommande de consulter un professionnel du droit qualifié.

#### 9.1 RESPONSABILITÉ

Comme l'indique la licence du paquet, le paquet est fourni sans aucune garantie. Cela inclut (mais n'est pas limité à) toute responsabilité. Le paquet est fourni pour votre commodité, dans l'espoir qu'il vous sera utile et qu'il vous apportera un certain avantage. Cependant, utiliser ou mettre en œuvre le paquet est votre propre décision. Vous n'êtes pas obligé de l'utiliser ou de le mettre en œuvre, mais lorsque vous le faites, vous êtes responsable de cette décision. Ni moi, ni aucun autre contributeur au paquet, ne sommes légalement responsables des conséquences des décisions que vous prenez, qu'elles soient directes, indirectes, implicites ou autres.

#### 9.2 TIERS

En fonction de sa configuration et de son implémentation exactes, le paquet peut communiquer et partager des informations avec des tiers dans certains cas. Ces informations peuvent être considérées comme des « [données personnelles](https://fr.wikipedia.org/wiki/Donn%C3%A9es_personnelles) » (PII) dans certains contextes, par certaines juridictions.

La manière dont ces informations peuvent être utilisées par ces tiers est soumise aux différentes politiques énoncées par ces tiers et ne relève pas de cette documentation. Cependant, dans tous ces cas, le partage d'informations avec ces tiers peut être désactivé. Dans tous ces cas, si vous choisissez de l'activer, il vous incombe d'examiner toute préoccupation que vous pourriez avoir concernant la confidentialité, la sécurité et l'utilisation des PII par ces tiers. Si des doutes existent, ou si vous n'êtes pas satisfait de la conduite de ces tiers en ce qui concerne les PII, il peut être préférable de désactiver tout partage d'informations avec ces tiers.

Dans un souci de transparence, le type d'informations partagées, et avec qui, est décrit ci-dessous.

##### 9.2.0 RECHERCHE DE NOM D'HÔTE

Si vous utilisez des fonctionnalités ou des modules destinés à fonctionner avec des noms d'hôte (tel que le « module de blocage des mauvais hôtes », « module de blocage des nœuds de sortie de Tor Project », ou la « vérification des moteurs de recherche », par exemple), CIDRAM doit pouvoir obtenir d'une manière ou d'une autre le nom d'hôte des requêtes entrantes. Généralement, il le fait en demandant à un serveur DNS le nom d'hôte de l'adresse IP des requêtes entrantes, ou en demandant l'information via la fonctionnalité fournie par le système sur lequel CIDRAM est installé (ceci est généralement appelé « recherche de nom d'hôte »). Les serveurs DNS définis par défaut appartiennent au [service DNS de Google](https://dns.google.com/) (mais cela peut être facilement modifié via la configuration). Les services précis avec lesquels il communique sont configurables et dépendent de la configuration du paquet. Dans le cas de l'utilisation des fonctionnalités fournies par le système sur lequel CIDRAM est installé, vous devrez contacter votre administrateur système pour déterminer les routes qu'utilisent les recherches de nom d'hôte. Les recherches de noms d'hôte peuvent être évitées dans CIDRAM en évitant les modules affectés ou en modifiant la configuration du paquet en fonction de vos besoins.

*Directives de configuration pertinentes :*
- `general` -> `allow_gethostbyaddr_lookup`
- `general` -> `default_dns`
- `general` -> `force_hostname_lookup`
- `verification` -> `other`
- `verification` -> `search_engines`
- `verification` -> `social_media`

##### 9.2.1 VÉRIFICATION DES MOTEURS DE RECHERCHE ET DES MÉDIAS SOCIAUX

Lorsque la vérification des moteurs de recherche est activée, CIDRAM tente d'effectuer des « recherches DNS directes » pour vérifier si les requêtes qui prétendent provenir des moteurs de recherche sont authentiques. Également, lorsque la vérification des médias sociaux est activée, CIDRAM fait de même pour les requêtes semblant provenir de médias sociaux. Pour ce faire, il utilise le service [Google DNS](https://dns.google.com/) pour tenter de résoudre les adresses IP à partir des noms d'hôte de ces requêtes entrantes (dans ce processus, les noms d'hôte de ces requêtes entrantes sont partagés avec le service).

*Directives de configuration pertinentes :*
- `verification` -> `other`
- `verification` -> `search_engines`
- `verification` -> `social_media`

##### 9.2.2 CAPTCHA

CIDRAM prend en charge les CAPTCHA. Ils nécessitent des clés API pour fonctionner correctement. Ils sont désactivés par défaut, mais peuvent être activés en configurant les clés API requises. Lorsqu'ils sont activés, une communication peut avoir lieu entre le service et CIDRAM ou le navigateur. Cela peut éventuellement impliquer la communication d'informations telles que l'adresse IP du navigateur, l'agent utilisateur, le système d'exploitation et d'autres détails disponibles pour la requête.

##### 9.2.3 STOP FORUM SPAM

[Stop Forum Spam](https://www.stopforumspam.com/) est un service fantastique et gratuit qui peut aider à protéger les forums, les blogs et les sites web contre les spammeurs. Il le fait en fournissant une base de données de spammeurs connus, et une API qui peut être utilisée pour vérifier si une adresse IP, un nom d'utilisateur, ou une adresse e-mail est répertoriée dans sa base de données.

CIDRAM fournit un module facultatif qui exploite cette API pour vérifier si l'adresse IP des requêtes entrantes appartient à un spammeur présumé. Lorsque le module est installé et activé, les adresses IP des requêtes entrantes peuvent être partagées avec le service conformément à la configuration et à l'usage prévu du module.

##### 9.2.4 ABUSEIPDB

CIDRAM fournit un module optionnel permettant de bloquer les adresses IP abusives à l'aide de l'API [AbuseIPDB](https://www.abuseipdb.com/). Lorsque le module est installé et activé, les adresses IP des requêtes entrantes peuvent être partagées avec le service conformément à la configuration et à l'usage prévu du module.

##### 9.2.5 BGPVIEW, IP2LOCATION.IO, IP-API, VPNDETECTION

CIDRAM fournit des modules optionnels pour effectuer des recherches d'ASN et de code de pays à l'aide de l'API [BGPView](https://bgpview.io/), de l'API [IP2Location.io](https://www.ip2location.io/), de l'API [IP-API](https://ip-api.com/), et de l'API [VPNDetection](https://app.vpndetection.io/). Ces recherches permettent de bloquer ou de mettre en liste blanche les requêtes en fonction de leur ASN ou de leur pays d'origine. Lorsque l'un d'eux est installé et activé, les adresses IP des requêtes entrantes peuvent être partagées avec le service conformément à la configuration et à l'usage prévu du module.

##### 9.2.6 PROJECT HONEYPOT

CIDRAM fournit un module optionnel permettant de bloquer les adresses IP abusives à l'aide de l'API [Project Honeypot](https://www.projecthoneypot.org/). Lorsque le module est installé et activé, les adresses IP des requêtes entrantes peuvent être partagées avec le service conformément à la configuration et à l'usage prévu du module.

#### 9.3 JOURNALISATION

La journalisation est une partie importante de CIDRAM pour un certain nombre de raisons. Il peut être difficile de diagnostiquer et de résoudre les faux positifs lorsque les événements de blocage qui les provoquent ne sont pas journalisés. Sans journaliser les événements de blocage, il peut être difficile de déterminer avec précision l'efficacité de CIDRAM dans un contexte particulier, où se situent ses lacunes, et quels changements peuvent être nécessaires dans sa configuration ou ses signatures pour qu'il continue à fonctionner comme prévu. Cependant, la journalisation peut ne pas être souhaitable pour tous les utilisateurs, et reste entièrement facultative. Dans CIDRAM, la journalisation est désactivée par défaut. Pour l'activer, CIDRAM doit être configuré en conséquence.

En outre, la licéité de la journalisation et son étendue (par exemple, les types d'informations pouvant être journalisées, pendant combien de temps et dans quelles circonstances) peuvent varier selon la juridiction et le contexte dans lequel CIDRAM est mis en œuvre (par exemple, selon que vous opérez en tant qu'individu ou en tant qu'entreprise, et sur une base commerciale ou non commerciale). Il peut donc vous être utile de lire attentivement cette section.

Il existe plusieurs types de journalisation que CIDRAM peut effectuer. Différents types de journalisation impliquent différents types d'informations, pour différentes raisons.

##### 9.3.0 ÉVÉNEMENTS DE BLOCAGE

Le principal type de journalisation que CIDRAM peut effectuer concerne les « événements de blocage ». Ce type de journalisation intervient lorsque CIDRAM bloque une requête, et peut être fourni sous trois formats différents :
- Fichiers journaux lisibles par l'homme.
- Fichiers journaux de style Apache.
- Fichiers journaux sérialisés.

Un événement de blocage, journalisé dans un fichier journal lisible par un humain, ressemble généralement à ceci (à titre d'exemple) :

```
ID : 1234
Version du script : CIDRAM v1.6.0
Date/Heure : Day, dd Mon 20xx hh:ii:ss +0000
Adresse IP : x.x.x.x
Nom d'hôte : dns.hostname.tld
Nombre de signatures : 1
Références des signatures : x.x.x.x/xx
Motif du blocage : Service de cloud ("Nom de réseau", Lxx:Fx, [XX])!
Agent utilisateur : Mozilla/5.0 (Windows NT 6.1; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/66.0.3359.181 Safari/537.36
URI reconstruit : https://your-site.tld/index.php
État du CAPTCHA : Activée.
```

Ce même événement de blocage, journalisé dans un fichier journal de style Apache, ressemblerait à ceci :

```
x.x.x.x - - [Day, dd Mon 20xx hh:ii:ss +0000] "GET /index.php HTTP/1.1" 200 xxxx "-" "Mozilla/5.0 (Windows NT 6.1; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/66.0.3359.181 Safari/537.36"
```

Un événement de blocage journalisé inclut généralement les informations suivantes :
- Un numéro d'identification référençant l'événement de blocage.
- La version de CIDRAM actuellement utilisée.
- La date et l'heure auxquelles l'événement de blocage s'est produit.
- L'adresse IP de la requête bloquée.
- Le nom d'hôte de l'adresse IP de la requête bloquée (si disponible).
- Le nombre de signatures déclenchées par la requête.
- Références aux signatures déclenchées.
- Références aux raisons de l'événement de blocage et à certaines informations de débogage de base associées.
- L'agent utilisateur de la requête bloquée (comment l'entité requérante s'est identifiée à la requête).
- Une reconstruction de l'identifiant de la ressource initialement demandée.
- L'état CAPTCHA pour la requête actuelle (le cas échéant).

*Les directives de configuration responsables de ce type de journalisation, et pour chacun des trois formats disponibles, sont :*
- `logging` -> `apache_style_log`
- `logging` -> `serialised_log`
- `logging` -> `standard_log`

Lorsque ces directives sont laissées vides, ce type de journalisation reste désactivé.

##### 9.3.1 JOURNALISATION CAPTCHA

Ce type de journalisation concerne spécifiquement les instances de CAPTCHA, et se produit uniquement lorsqu'un utilisateur tente de remplir une instance de CAPTCHA.

Une entrée de journal CAPTCHA contient l'adresse IP de l'utilisateur qui tente de remplir une instance de CAPTCHA, la date et l'heure auxquelles la tentative s'est produite, et l'état CAPTCHA. Une entrée de journal CAPTCHA ressemble généralement à ceci (à titre d'exemple) :

```
Adresse IP : x.x.x.x - Date/Heure : Day, dd Mon 20xx hh:ii:ss +0000 - État CAPTCHA : Passé !
```

*La directive de configuration responsable de la journalisation CAPTCHA est :*
- `captcha` -> `log`

##### 9.3.2 JOURNALISATION FRONTALE

Ce type de journalisation concerne les tentatives de connexion au front-end et ne se produit que lorsqu'un utilisateur tente de se connecter au front-end (en supposant que l'accès au front-end soit activé).

Une entrée de journal du front-end contient l'adresse IP de l'utilisateur qui tente de se connecter, la date et l'heure de la tentative, et les résultats de la tentative (connexion réussie ou échouée). Une entrée de journal du front-end ressemble généralement à ceci (à titre d'exemple) :

```
x.x.x.x - Day, dd Mon 20xx hh:ii:ss +0000 - "admin" - Connecté.
```

*La directive de configuration responsable de la journalisation frontale est :*
- `frontend` -> `frontend_log`

##### 9.3.3 ROTATION DES JOURNAUX

Vous voudrez peut-être purger les journaux après un certain temps, ou la loi peut vous y obliger (c'est-à-dire que la durée pendant laquelle il est légalement permis de conserver les journaux peut être limitée par la loi). Vous pouvez y parvenir en incluant des marqueurs de date/heure dans les noms de vos fichiers journaux (par exemple, `{yyyy}-{mm}-{dd}.log`), conformément à la configuration de votre paquet, puis en activant la rotation des journaux (la rotation des journaux vous permet d'effectuer certaines actions sur les fichiers journaux lorsque les limites spécifiées sont dépassées).

Par exemple, si j'étais légalement tenu de supprimer les journaux après 30 jours, je pourrais spécifier `{dd}.log` dans les noms de mes fichiers journaux (`{dd}` représente les jours), définir la valeur de `log_rotation_limit` sur 30, et définir la valeur de `log_rotation_action` sur `Delete`.

À l'inverse, si vous devez conserver les journaux pendant une période prolongée, vous pouvez soit ne pas utiliser la rotation des journaux, soit définir la valeur de `log_rotation_action` sur `Archive`, pour compresser les fichiers journaux, réduisant ainsi la quantité totale d'espace disque qu'ils occupent.

*Directives de configuration pertinentes :*
- `logging` -> `log_rotation_action`
- `logging` -> `log_rotation_limit`

##### 9.3.4 TRONCATURE DES JOURNAUX

Il est également possible de tronquer des fichiers journaux individuels lorsqu'ils dépassent une certaine taille, si vous en avez besoin ou si vous le souhaitez.

*Directives de configuration pertinentes :*
- `logging` -> `truncate`

##### 9.3.5 PSEUDONYMISATION D'ADRESSE IP

Tout d'abord, si vous n'êtes pas familier avec le terme, « pseudonymisation » désigne le traitement de données à caractère personnel de telle façon que celles-ci ne puissent plus être attribuées à une personne concernée précise sans avoir recours à des informations supplémentaires, pour autant que ces informations supplémentaires soient conservées séparément et soumises à des mesures techniques et organisationnelles afin de garantir que les données à caractère personnel ne soient pas attribuées à une personne physique identifiée ou identifiable.

Les ressources suivantes peuvent aider à l'expliquer plus en détail :
- [[les-infostrateges.com] RGPD : entre anonymisation et pseudonymisation](https://www.les-infostrateges.com/actu/18012505/rgpd-entre-anonymisation-et-pseudonymisation)
- [[Wikipedia] Pseudonymisation](https://fr.wikipedia.org/wiki/Pseudonymisation)

Dans certaines circonstances, vous pouvez être légalement tenu d'anonymiser ou de pseudonymiser toute PII collectée, traitée ou stockée. Bien que ce concept existe depuis longtemps, le GDPR/DSGVO mentionne expressément la « pseudonymisation » et l'encourage spécifiquement.

CIDRAM est capable de pseudonymiser les adresses IP lors de leur journalisation, si vous en avez besoin ou si vous le souhaitez. Lorsque CIDRAM pseudonymise les adresses IP lors de leur journalisation, l'octet final des adresses IPv4 et tout ce qui suit la deuxième partie des adresses IPv6 sont remplacés par un « x » (ce qui revient, en pratique, à arrondir les adresses IPv4 à l'adresse initiale du sous-réseau /24 dans lequel elles se trouvent, et les adresses IPv6 à l'adresse initiale du sous-réseau /32 dans lequel elles se trouvent).

*Remarque : Le processus dans CIDRAM pour la pseudonymisation des adresses IP n'affecte pas la fonction de suivi des adresses IP dans CIDRAM. Si cela vous pose un problème, il est préférable de désactiver entièrement le suivi des adresses IP.*

*Directives de configuration pertinentes :*
- `legal` -> `pseudonymise_ip_addresses`

##### 9.3.6 OMISSION D'INFORMATIONS DE JOURNAL

Si vous voulez aller plus loin en empêchant complètement la journalisation de certains types d'informations, c'est également possible. Sur la page de configuration, veuillez vous référer à la directive de configuration `fields` pour contrôler quels champs apparaissent dans les entrées de journal et sur la page « Accès refusé ».

![fields](https://raw.githubusercontent.com/CIDRAM/Docs/master/assets/fields.png)

*Remarque : Il n'y a aucune raison de pseudonymiser les adresses IP si vous les omettez complètement des journaux.*

*Directives de configuration pertinentes :*
- `general` -> `fields`

##### 9.3.7 STATISTIQUES

CIDRAM peut, facultativement, suivre des statistiques telles que le nombre total d'événements de blocage ou d'instances de CAPTCHA survenus depuis un certain moment. Cette fonctionnalité est désactivée par défaut, mais peut être activée via la configuration du paquet. Elle suit uniquement le nombre total d'événements survenus et n'inclut aucune information sur des événements spécifiques (et ne devrait donc pas être considérée comme des PII).

*Directives de configuration pertinentes :*
- `general` -> `statistics`

##### 9.3.8 CHIFFREMENT

CIDRAM ne chiffre ni son cache ni aucune information de journal. Le [chiffrement](https://fr.wikipedia.org/wiki/Chiffrement) du cache et des journaux pourrait être introduit à l'avenir, mais il n'existe actuellement aucun plan en ce sens. Si vous craignez que des tiers non autorisés puissent accéder à des parties de CIDRAM pouvant contenir des informations personnelles/sensibles telles que son cache ou ses journaux, je recommande de ne pas installer CIDRAM dans un endroit accessible au public (par exemple, installez CIDRAM en dehors du répertoire `public_html` ou équivalent disponible sur la plupart des serveurs web standard) et d'appliquer des autorisations suffisamment restrictives au répertoire où il réside (en particulier au répertoire vault). Si cela ne suffit pas à répondre à vos préoccupations, configurez CIDRAM de telle sorte que les types d'informations à l'origine de vos préoccupations ne soient ni collectés ni journalisés en premier lieu (par exemple, en désactivant la journalisation).

#### 9.4 COOKIES

CIDRAM définit des [cookies](https://fr.wikipedia.org/wiki/Cookie_(informatique)) à deux endroits dans son code. Premièrement, selon la configuration de `lockto`, CIDRAM peut créer un cookie pour se souvenir du moment où un utilisateur a rempli un CAPTCHA. Deuxièmement, lorsqu'un utilisateur se connecte avec succès à l'accès frontal, CIDRAM définit un cookie afin de pouvoir se souvenir de l'utilisateur lors des requêtes suivantes (c'est-à-dire que les cookies sont utilisés pour authentifier l'utilisateur au cours d'une session).

Dans les deux cas, les avertissements relatifs aux cookies sont affichés de manière visible (le cas échéant), avertissant l'utilisateur que des cookies seront définis s'il effectue les actions correspondantes. Les cookies ne sont définis à aucun autre endroit du code.

*Remarque : Les API CAPTCHA « invisibles » peuvent être incompatibles avec les lois sur les cookies dans certaines juridictions, et devraient être évitées par tous les sites web soumis à ces lois. Il peut être préférable d'utiliser plutôt les autres API fournies, ou simplement de désactiver complètement CAPTCHA.*

*Directives de configuration pertinentes :*
- `captcha` -> `lockto`
- `captcha` -> `api`

#### 9.5 COMMERCIALISATION ET PUBLICITÉ

CIDRAM ne collecte ni ne traite aucune information à des fins de commercialisation ou de publicité, et ne vend ni ne tire profit d'aucune information collectée ou journalisée. CIDRAM n'est pas une entreprise commerciale et n'est pas lié à des intérêts commerciaux ; faire ces choses n'aurait donc aucun sens. Cela a été le cas depuis le début du projet, et continue d'être le cas aujourd'hui. En outre, faire ces choses serait contraire à l'esprit et à l'objectif du projet dans son ensemble, et tant que je continuerai à maintenir le projet, cela n'arrivera jamais.

#### 9.6 POLITIQUE DE CONFIDENTIALITÉ

Dans certaines circonstances, vous pouvez être légalement tenu d'afficher clairement un lien vers votre politique de confidentialité sur toutes les pages et sections de votre site web. Cela peut être important pour s'assurer que les utilisateurs sont bien informés de vos pratiques exactes en matière de confidentialité, des types de PII que vous collectez et de la manière dont vous avez l'intention de les utiliser. Afin de pouvoir inclure un lien sur la page « Accès refusé » de CIDRAM, une directive de configuration est fournie pour spécifier l'URL de votre politique de confidentialité.

*Remarque : Il est fortement recommandé que votre page de politique de confidentialité ne soit pas placée derrière la protection de CIDRAM. Si CIDRAM protège votre page de politique de confidentialité, et qu'un utilisateur bloqué par CIDRAM clique sur le lien de votre politique de confidentialité, il sera simplement à nouveau bloqué et ne pourra pas voir votre politique de confidentialité. Idéalement, vous devriez créer un lien vers une copie statique de votre politique de confidentialité, telle qu'une page HTML, ou un fichier en texte brut qui n'est pas protégé par CIDRAM.*

*Directives de configuration pertinentes :*
- `legal` -> `privacy_policy`

#### 9.7 GDPR/DSGVO

Le règlement général sur la protection des données (GDPR) est un règlement de l'Union européenne entré en vigueur le 25 mai 2018. L'objectif principal de ce règlement est de donner aux citoyens et aux résidents de l'UE le contrôle de leurs propres données personnelles et d'unifier la réglementation au sein de l'UE en matière de vie privée et de données personnelles.

Le règlement contient des dispositions spécifiques relatives au traitement des « [informations personnelles identifiables](https://fr.wikipedia.org/wiki/Donn%C3%A9es_personnelles) » (PII) de toute « personne concernée » (toute personne physique identifiée ou identifiable) située dans l'UE ou originaire de l'UE. Pour être conforme au règlement, les « entreprises » (telles que définies par le règlement) et tous les systèmes et processus pertinents doivent mettre en œuvre la « [protection de la vie privée dès la conception](https://fr.wikipedia.org/wiki/Protection_de_la_vie_priv%C3%A9e_d%C3%A8s_la_conception) » par défaut, doivent utiliser les paramètres de confidentialité les plus élevés possibles, doivent mettre en œuvre les garanties nécessaires pour toute information stockée ou traitée (y compris, mais sans s'y limiter, la mise en œuvre de la pseudonymisation ou de l'anonymisation complète des données), et doivent déclarer clairement et sans ambiguïté les types de données qu'elles collectent, comment elles les traitent, pour quelles raisons, pendant combien de temps elles les conservent, et si elles partagent ces données avec des tiers, les types de données partagés avec des tiers, comment, pourquoi, et ainsi de suite.

Les données ne peuvent être traitées que s'il existe une base légale pour le faire, telle que définie par le règlement. En général, cela signifie que pour traiter les données d'une personne concernée sur une base légale, cela doit être fait conformément à des obligations légales, ou uniquement après avoir obtenu un consentement explicite, bien informé et sans ambiguïté de la personne concernée.

Étant donné que certains aspects du règlement peuvent évoluer avec le temps, afin d'éviter la diffusion d'informations obsolètes, il peut être préférable de s'informer sur le règlement auprès d'une source faisant autorité, plutôt que de simplement inclure les informations pertinentes ici dans la documentation du paquet (qui peut devenir obsolète à mesure que le règlement évolue).

[EUR-Lex](https://eur-lex.europa.eu/) (une partie du site officiel de l'Union européenne qui fournit des informations sur le droit de l'UE) fournit des informations détaillées sur le GDPR/DSGVO, disponibles en 24 langues différentes (au moment de la rédaction de ce document) et proposées au téléchargement au format PDF. Je recommande vivement de lire les informations qu'ils fournissent pour en savoir plus sur le GDPR/DSGVO :
- [RÈGLEMENT (UE) 2016/679 DU PARLEMENT EUROPÉEN ET DU CONSEIL](https://eur-lex.europa.eu/legal-content/FR/TXT/?uri=celex:32016R0679)

Sinon, un bref aperçu (non officiel) du GDPR/DSGVO est disponible sur Wikipedia :
- [Règlement général sur la protection des données](https://fr.wikipedia.org/wiki/R%C3%A8glement_g%C3%A9n%C3%A9ral_sur_la_protection_des_donn%C3%A9es)

---


### 10. <a name="SECTION10"></a>MISE À NIVEAU À PARTIR DES VERSIONS MAJEURES PRÉCÉDENTES

#### 10.0 Mise à niveau vers CIDRAM v3

Il existe des différences significatives entre la v3 et les versions majeures précédentes. Il est important de noter que la façon dont les points d'entrée fonctionnent, la façon dont les modules sont structurés et la façon dont le programme de mise à jour fonctionne dans la v3 sont différentes de ce qu'elles étaient dans les versions majeures précédentes. En raison de ces différences, la meilleure façon de mettre à niveau vers la v3 à partir des versions majeures précédentes serait d'effectuer une nouvelle installation.

Si vous souhaitez conserver votre configuration et vos règles auxiliaires, avant de commencer le processus de mise à niveau, rendez-vous sur la page de sauvegarde de données frontale. De là, la configuration et les règles auxiliaires peuvent être exportées. L'exportation entraînera le téléchargement d'un fichier. Après la mise à niveau vers la nouvelle version majeure, ce fichier peut être utilisé pour importer les données précédemment exportées vers l'installation.

En raison des changements apportés à la façon dont les modules sont structurés, les modules destinés aux versions majeures précédentes devraient être réécrits afin de fonctionner correctement pour la v3. La migration directe ne fonctionnera pas. Il en est de même pour les événements.

La façon dont les fichiers de signatures sont structurés n'a pas changé, de sorte que les fichiers de signatures destinés aux versions majeures précédentes peuvent être directement migrés vers la v3 sans problème prévisible.

Les modules, les fichiers de signatures et les événements ont chacun leur propre répertoire dédié, ce qui est nouveau depuis la v3 (ainsi, pour la v3, ils iraient chacun dans leur répertoire dédié, au lieu de la racine du vault).

Certains des fichiers de signatures, des modules et des listes de blocage disponibles publiquement pour les versions majeures précédentes sont devenus obsolètes, donc tout ne sera pas disponible pour la v3. Dans la plupart des cas, ils ne seront de toute façon pas nécessaires, en raison des nouvelles fonctionnalités de base ajoutées dans la v3.

Il y a quelques changements subtils dans la façon dont les règles auxiliaires sont structurées, et il y a des changements dans la configuration, mais si vous utilisez la fonction d'importation/exportation sur la page de sauvegarde de données frontale, vous n'aurez pas besoin de réécrire, d'ajuster ni de recréer quoi que ce soit manuellement. Lors de l'importation, CIDRAM sait ce dont il a besoin et le gère automatiquement.

Pour une liste des modifications introduites par la v3 (par exemple, fonctionnalités ajoutées, fonctionnalités supprimées, etc.), reportez-vous au [journal des modifications de la v3](https://github.com/CIDRAM/CIDRAM/blob/v3/Changelog.md#v300).

#### 10.1 Mise à niveau vers CIDRAM v4 à partir d'une version antérieure à CIDRAM v3

Voir ci-dessus : une nouvelle installation est recommandée.

#### 10.2 Mise à niveau vers CIDRAM v4 à partir de CIDRAM v3

1. Tout d'abord, accédez à la page des mises à jour du frontal et, s'il y a des mises à jour disponibles, assurez-vous de les installer toutes. Cela garantit que tout code écrit plus récemment et qui pourrait être nécessaire pour mettre à niveau correctement les versions majeures sera disponible pour le programme de mise à jour, et contribue également à réduire la quantité de travail que le programme de mise à jour devra effectuer lors de la mise à niveau ultérieure des versions majeures.

2. Accédez à la page de configuration frontale et recherchez __`frontend➡remotes`__. Dans la liste, là où vous voyez `/v3/`, remplacez-la par `/v4/`. Cliquez sur mettre à jour pour enregistrer votre configuration. Cette modification indique au programme de mise à jour de cibler la version majeure prévue lors de la recherche de mises à jour.

3. Accédez à la page de sauvegarde frontale. Sélectionnez exporter, cochez les cases de la configuration, des statistiques et des règles auxiliaires, puis appuyez sur OK pour télécharger une sauvegarde. Il y a eu quelques changements. Par exemple, l'action « n'enregistrez pas » a été supprimée des règles auxiliaires (l'option « supprimer la journalisation » peut être utilisée à la place pour obtenir le même résultat). Vous devrez réimporter cette sauvegarde dans CIDRAM après la mise à niveau.

4. Accédez à la page des mises à jour du frontal. Les mises à jour pour la nouvelle version majeure devraient maintenant apparaître. Pour éviter les délais d'expiration, avant de tout mettre à jour, essayez d'abord de mettre à jour uniquement le cœur CIDRAM ou le frontal CIDRAM (car les deux sont des dépendances mutuelles, la mise à jour de l'un devrait automatiquement mettre à jour les deux de toute façon). Étant donné que la structure de la page et le style CSS du frontal ont considérablement changé entre les versions majeures, le frontal peut sembler cassé au début après la mise à jour ; c'est normal. Accédez à n'importe quelle autre page du frontal et appuyez sur Ctrl+F5 pour essayer d'effectuer un rafraîchissement complet (c'est-à-dire un rafraîchissement par lequel le navigateur récupère une nouvelle copie du style CSS et d'autres ressources au lieu de s'appuyer sur son cache). La structure de la page et le style CSS devraient alors s'afficher correctement. Si ce n'est pas le cas, essayez de vider le cache de votre navigateur.

5. Maintenant que le cœur et le frontal ont été mis à jour, et que la structure de la page et le style CSS apparaissent correctement, vous pouvez mettre à jour tout le reste. Revenez à la page des mises à jour du frontal et si vous voyez le bouton en haut de la page, cliquez sur « tout mettre à jour ».

6. Pour vous assurer qu'il ne reste aucune mauvaise mise à jour, passée ou présente, ni aucun fichier corrompu dans l'installation, et que tout est comme il se doit, cliquez sur « réparer tout ». C'est rarement nécessaire, mais c'est une précaution utile.

7. Revenez à la page de sauvegarde frontale. Sélectionnez importer, cochez les cases de la configuration, des statistiques et des règles auxiliaires, cliquez sur le bouton pour sélectionner un fichier, recherchez et sélectionnez la sauvegarde que vous avez téléchargée précédemment, puis appuyez sur OK pour importer cette sauvegarde. CIDRAM effectuera automatiquement tous les ajustements nécessaires pour s'adapter aux changements.

8. Maintenant que vous avez mis à niveau avec succès les versions majeures, vous souhaiterez peut-être explorer brièvement la page de configuration frontale en raison des modifications introduites par la nouvelle version majeure (par exemple, pour les fonctionnalités nouvellement introduites). Cela mis à part, vous avez terminé la mise à niveau. La nouvelle version majeure n'introduit aucune modification dans les fichiers de signatures, les modules ou les événements, vous n'avez donc pas à vous en soucier lors de la mise à niveau.

Pour une liste des modifications introduites par la v4 (par exemple, fonctionnalités ajoutées, fonctionnalités supprimées, etc.), reportez-vous au [journal des modifications de la v4](https://github.com/CIDRAM/CIDRAM/blob/v4/Changelog.md#v400).

---


Dernière mise à jour : 2 janvier 2027 (2027.01.02).

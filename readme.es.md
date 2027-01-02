## Documentación para CIDRAM v4 (Español).

### Contenidos
- 1. [PREÁMBULO](#user-content-SECTION1)
- 2. [CÓMO INSTALAR](#user-content-SECTION2)
- 3. [CÓMO USAR](#user-content-SECTION3)
- 4. [GESTIÓN DEL FRONT-END](#user-content-SECTION4)
- 5. [OPCIONES DE CONFIGURACIÓN](#user-content-SECTION5)
- 6. [FORMATO DE FIRMAS](#user-content-SECTION6)
- 7. [PROBLEMAS DE COMPATIBILIDAD CONOCIDOS](#user-content-SECTION7)
- 8. [PREGUNTAS MÁS FRECUENTES (FAQ)](#user-content-SECTION8)
- 9. [INFORMACIÓN LEGAL](#user-content-SECTION9)
- 10. [ACTUALIZACIÓN DE VERSIONES PRINCIPALES ANTERIORES](#user-content-SECTION10)

*Regarding translations: My native language is English. Because this is a free and open-source hobby project which generates zero income, and translatable content is likely to change as the features and functionality supported by the project change, it doesn't make sense for me to spend money on translations. Because I'm the sole author/developer/maintainer for the project and I'm not a polyglot, any translations I produce are very likely to contain errors. Unfortunately, that isn't likely to change. If you find any such errors, your help in correcting them would be very much appreciated. Pull requests are invited and encouraged. Otherwise, if you find these errors too difficult to work with, please refer to the original English source. If a translation is incomprehensible beyond repair, let me know which, and I can delete it. If you're not sure how to create a pull request, please ask; I can help.*

---


### 1. <a name="SECTION1"></a>PREÁMBULO

CIDRAM (Classless Inter-Domain Routing Access Manager) es un script PHP diseñado para proteger sitios web bloqueando las solicitudes procedentes de direcciones IP consideradas fuentes de tráfico no deseado, incluido (pero no limitado a) el tráfico procedente de puntos de acceso no humanos, servicios en la nube, spambots, scrapers, etc. Esto se hace calculando los posibles CIDR de las direcciones IP suministradas en las solicitudes entrantes e intentando hacer coincidir esos posibles CIDR con sus archivos de firmas (estos archivos de firmas contienen listas de CIDR de direcciones IP consideradas fuentes de tráfico no deseado); si se encuentran coincidencias, las solicitudes se bloquean.

[CIDRAM](https://cidram.github.io/) COPYRIGHT 2016 y años posteriores GNU/GPLv2 por [Caleb M (Maikuolan)](https://github.com/Maikuolan).

Este script es software libre; puede redistribuirlo y/o modificarlo según los términos de la GNU General Public License, publicada por la Free Software Foundation, ya sea la versión 2 de la licencia o cualquier versión posterior. Este script se distribuye con la esperanza de que sea útil, pero SIN NINGUNA GARANTÍA; ni siquiera la garantía implícita de COMERCIALIZACIÓN o IDONEIDAD PARA UN PROPÓSITO PARTICULAR. Consulte la GNU General Public License para más detalles; se encuentra en el archivo `LICENSE.txt` y también está disponible en:
- <https://www.gnu.org/licenses/>.
- <https://opensource.org/licenses/>.

CIDRAM se puede descargar gratuitamente desde aquí:
- [GitHub](https://github.com/CIDRAM/CIDRAM).
- [Bitbucket](https://bitbucket.org/Maikuolan/cidram).
- [Codeberg](https://codeberg.org/Maikuolan/CIDRAM).

Este documento y varias traducciones del mismo se pueden encontrar aquí:
- [GitHub](https://github.com/CIDRAM/Docs).
- [Bitbucket](https://bitbucket.org/Maikuolan/cidram-docs).
- [Codeberg](https://codeberg.org/Maikuolan/CIDRAM-Docs).

---


### 2. <a name="SECTION2"></a>CÓMO INSTALAR

#### 2.0 INSTALACIÓN MANUAL

En primer lugar, necesitará una copia nueva de CIDRAM para trabajar. Puede descargar la última versión de CIDRAM desde el repositorio [CIDRAM/CIDRAM](https://github.com/CIDRAM/CIDRAM). Específicamente, necesitará una copia nueva del directorio "vault" (todo lo que esté fuera del directorio "vault" y su contenido se puede eliminar o descartar sin preocupaciones).

Antes de v3, era necesario instalar CIDRAM en algún lugar dentro de su raíz pública para poder acceder al front-end de CIDRAM. Sin embargo, a partir de v3 eso ya no es necesario y, para maximizar la seguridad y evitar el acceso no autorizado a CIDRAM y sus archivos, se recomienda instalar CIDRAM *fuera* de su raíz pública. Puede instalar CIDRAM donde prefiera, siempre que el lugar sea accesible para PHP y razonablemente seguro. Tampoco es necesario mantener el nombre del directorio "vault", por lo que puede renombrarlo como prefiera (pero, por comodidad, la documentación continuará refiriéndose a él como el directorio "vault").

Cuando esté listo, cargue el directorio "vault" en la ubicación elegida y asegúrese de que tenga los permisos necesarios para que PHP pueda escribir en él (dependiendo del sistema, a veces no necesitará hacer nada; otras veces deberá establecer CHMOD 755 en el directorio y, si hay problemas con 755, puede probar con 777, aunque 777 no se recomienda porque es menos seguro).

A continuación, para que CIDRAM pueda proteger su base de código o CMS, deberá crear un "punto de entrada". Tal punto de entrada consta de tres cosas:

1. Inclusión del archivo "loader.php" en un punto apropiado en su base de código o CMS.
2. Instanciación del CIDRAM core.
3. Llamada al método "protect".

Un ejemplo sencillo:

```PHP
<?php
require_once '/path/to/the/vault/directory/loader.php';
(new \CIDRAM\CIDRAM\Core())->protect();
```

Si está utilizando un servidor web Apache y tiene acceso a `php.ini`, puede usar la directiva `auto_prepend_file` para anteponer CIDRAM cada vez que se realice una solicitud PHP. En tal caso, el lugar más apropiado para crear su punto de entrada sería en su propio archivo, que luego indicaría en la directiva `auto_prepend_file`.

Ejemplo:

`auto_prepend_file = "/path/to/your/entrypoint.php"`

O esto en el archivo `.htaccess`:

`php_value auto_prepend_file "/path/to/your/entrypoint.php"`

En otros casos, el lugar más apropiado para crear su punto de entrada sería lo antes posible dentro de su base de código o CMS para que siempre se cargue cada vez que alguien acceda a cualquier página en todo su sitio web. Si su base de código utiliza un "bootstrap", un buen ejemplo sería al principio de su archivo "bootstrap". Si su base de código tiene un archivo central responsable de conectarse a su base de datos, otro buen ejemplo sería al principio de ese archivo central.

#### 2.1 INSTALACIÓN CON COMPOSER

[CIDRAM está registrado en Packagist](https://packagist.org/packages/cidram/cidram), y por lo tanto, si está familiarizado con Composer, puede utilizar Composer para instalar CIDRAM.

`composer require cidram/cidram`

#### 2.2 INSTALACIÓN PARA WORDPRESS

[CIDRAM está registrado como un plugin en el directorio de plugins de WordPress](https://wordpress.org/plugins/cidram/), y puede instalarlo directamente desde el panel de plugins. Puede instalarlo de la misma manera que cualquier otro plugin, y no se requieren pasos adicionales.

*¡Advertencia: Actualizar CIDRAM a través del panel de plugins da como resultado una instalación limpia! Si ha personalizado su instalación (configuración modificada, módulos instalados, etc.), ¡estas personalizaciones se perderán al actualizar a través del panel de plugins! ¡Los archivos de registro también se perderán al actualizar a través del panel de plugins! Para conservar los archivos de registro y las personalizaciones, actualice a través de la página de actualizaciones del front-end de CIDRAM.*

#### 2.3 CONFIGURACIÓN Y PERSONALIZACIÓN

Se recomienda encarecidamente que revise la configuración de su nueva instalación y la ajuste según sus necesidades. También es posible que desee instalar módulos adicionales o archivos de firmas, crear reglas auxiliares o implementar otras personalizaciones para que su instalación se adapte mejor a sus necesidades. Recomiendo usar el front-end para ello.

Como precaución, considere incluir su propia dirección IP en la lista blanca y exportar una copia de seguridad de su configuración antes de realizar cambios importantes. Si alguna vez se bloquea a sí mismo o se queda fuera, consulte [¡Me he bloqueado a mí mismo, o me han dejado fuera de mi propia instalación de CIDRAM! ¿Cómo puedo recuperarla?](#user-content-RECOVERY)

---


### 3. <a name="SECTION3"></a>CÓMO USAR

CIDRAM debe bloquear automáticamente las solicitudes indeseables a su sitio web sin requerir intervención manual, aparte de la instalación inicial.

Puede personalizar su configuración, y también qué CIDR se bloquean, modificando su archivo de configuración y/o sus archivos de firmas.

CIDRAM se puede actualizar manualmente o a través del front-end. CIDRAM también se puede actualizar a través de Composer o WordPress, si se instaló originalmente por esos medios.

---


### 4. <a name="SECTION4"></a>GESTIÓN DEL FRONT-END

#### 4.0 CUÁL ES EL FRONT-END.

El front-end proporciona una manera cómoda de mantener, administrar y actualizar la instalación de CIDRAM. Puede ver, compartir y descargar archivos de registro a través de la página de registros, puede modificar la configuración a través de la página de configuración, puede instalar y desinstalar componentes a través de la página de actualizaciones, y puede cargar, descargar y modificar archivos en su vault a través del administrador de archivos.

#### 4.1 CÓMO ACCEDER AL FRONT-END.

Al igual que para proteger su sitio web, deberá crear un punto de entrada para acceder al front-end. Tal punto de entrada consta de tres cosas:

1. Inclusión del archivo "loader.php" en un punto apropiado en su base de código o CMS.
2. Instanciación del front-end de CIDRAM.
3. Llamada al método "view".

Un ejemplo sencillo:

```PHP
<?php
require_once '/path/to/the/vault/directory/loader.php';
(new \CIDRAM\CIDRAM\FrontEnd())->view();
```

La clase "FrontEnd" amplía la clase "Core", lo que significa que, si lo desea, puede llamar al método "protect" antes de llamar al método "view" para bloquear el acceso del tráfico potencialmente no deseado al front-end. Hacerlo es totalmente opcional.

Un ejemplo sencillo:

```PHP
<?php
require_once '/path/to/the/vault/directory/loader.php';
$CIDRAM = new \CIDRAM\CIDRAM\FrontEnd();
$CIDRAM->protect();
$CIDRAM->view();
```

El lugar más apropiado para crear un punto de entrada para el front-end es su propio archivo dedicado. A diferencia del punto de entrada creado anteriormente, desea que el punto de entrada del front-end sea accesible solo solicitando directamente el archivo donde se encuentra, por lo que en este caso no querrá usar `auto_prepend_file` ni `.htaccess`.

Después de crear el punto de entrada del front-end, use su navegador para acceder a él. Debería aparecer una página de inicio de sesión. En ella, ingrese el nombre de usuario y la contraseña predeterminados (admin/password) y pulse el botón de inicio de sesión.

Nota: Después de iniciar sesión por primera vez, para impedir el acceso no autorizado al front-end, ¡debe cambiar inmediatamente su nombre de usuario y su contraseña! Esto es muy importante, ya que es posible cargar código PHP arbitrario en su sitio web a través del front-end.

Además, para una seguridad óptima, se recomienda encarecidamente habilitar la "autenticación de dos factores" para todas las cuentas del front-end (se proporcionan instrucciones a continuación).

#### 4.2 CÓMO UTILIZAR EL FRONT-END.

Las instrucciones se proporcionan en cada página del front-end, para explicar la manera correcta de usarlo y su propósito. Si necesita más explicaciones o cualquier ayuda especial, póngase en contacto con el soporte. Alternativamente, hay algunos videos de demostración disponibles en YouTube.

#### 4.3 AUTENTICACIÓN DE DOS FACTORES

Es posible hacer que el front-end sea más seguro habilitando la autenticación de dos factores ("2FA"). Al iniciar sesión con una cuenta con 2FA habilitada, se envía un correo electrónico a la dirección de correo electrónico asociada con esa cuenta. Este correo electrónico contiene un "código 2FA", que el usuario debe ingresar, además del nombre de usuario y la contraseña, para iniciar sesión con esa cuenta. Esto significa que obtener la contraseña de una cuenta no sería suficiente para que un atacante pueda iniciar sesión en ella, ya que también necesitaría acceso a la dirección de correo electrónico asociada con esa cuenta para recibir el código 2FA de la sesión, lo que hace que el front-end sea más seguro.

En primer lugar, para habilitar la autenticación de dos factores, instale el componente PHPMailer mediante la página de actualizaciones del front-end. CIDRAM utiliza PHPMailer para enviar correos electrónicos.

Después de instalar PHPMailer, deberá completar las directivas de configuración de PHPMailer a través de la página de configuración de CIDRAM o del archivo de configuración. Se incluye más información sobre estas directivas de configuración en la sección de configuración de este documento. Después de completarlas, establezca `enable_two_factor` en `true`. La autenticación de dos factores ahora debería estar habilitada.

A continuación, deberá asociar una dirección de correo electrónico con una cuenta, para que CIDRAM sepa a dónde enviar los códigos 2FA cuando inicie sesión con esa cuenta. Para hacer esto, use la dirección de correo electrónico como nombre de usuario de la cuenta (como `foo@bar.tld`), o incluya la dirección de correo electrónico como parte del nombre de usuario de la misma manera que lo haría al enviar un correo electrónico normalmente (como `Foo Bar <foo@bar.tld>`).

Nota: Proteger su vault contra el acceso no autorizado (p. ej., reforzando la seguridad de su servidor y los permisos de acceso público) es particularmente importante aquí, porque el acceso no autorizado a su archivo de configuración (que se almacena en su vault) podría exponer la configuración de SMTP saliente (incluidos el nombre de usuario y la contraseña de SMTP). Debe asegurarse de que su vault esté correctamente protegida antes de habilitar la autenticación de dos factores. Si no puede hacer esto, al menos debe crear una nueva cuenta de correo electrónico dedicada a tal fin, para reducir los riesgos asociados con la configuración SMTP expuesta.

---


### 5. <a name="SECTION5"></a>OPCIONES DE CONFIGURACIÓN

A continuación se muestra una lista de las variables que se encuentran en el archivo de configuración `config.yml` de CIDRAM, junto con una descripción de su propósito y función.

```
Configuración (v4)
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

#### «general» (Categoría)
Configuración general (cualquier configuración que no pertenezca a otras categorías).

##### «stages» `[string]`
- Controles para las etapas de la cadena de ejecución (si está habilitado, si se registran errores, etc.).

```
stages───[¿Habilitar esta etapa?]─[¿Registrar los errores generados durante esta etapa?]─[¿Las infracciones generadas durante esta etapa deben contar para el seguimiento de IP?]
├─BanCheck ("Comprobar si está prohibido")
├─Tests ("Ejecutar pruebas de los archivos de firmas")
├─Modules ("Ejecutar módulos")
├─SearchEngineVerification ("Ejecutar la verificación del motor de búsqueda")
├─SocialMediaVerification ("Ejecutar la verificación de las redes sociales")
├─OtherVerification ("Ejecutar otra verificación")
├─Aux ("Ejecutar reglas auxiliares")
├─Tracking ("Ejecutar seguimiento de IP")
├─RL ("Ejecutar la limitación de tasa")
├─CAPTCHA ("Desplegar CAPTCHA (solicitudes bloqueadas)")
├─Reporting ("Ejecutar informes")
├─Statistics ("Actualizar estadísticas")
├─Webhooks ("Ejecutar webhooks")
├─TriggerNotifications ("Procesar la cola de notificaciones de desencadenamiento por correo electrónico")
├─PrepareFields ("Preparar campos para salida y registros")
├─Output ("Generar salida (solicitudes bloqueadas)")
├─WriteLogs ("Escribir en registros (solicitudes bloqueadas)")
├─Terminate ("Terminar la solicitud (solicitudes bloqueadas)")
├─AuxRedirect ("Redirigir según reglas auxiliares")
└─NonBlockedCAPTCHA ("Desplegar CAPTCHA (solicitudes no bloqueadas)")
```

##### «fields» `[string]`
- Controles para los campos durante eventos de bloqueo (cuando se bloquea una solicitud).

```
fields───[¿Debería aparecer este campo en las entradas de registro?]─[¿Debería aparecer este campo en la página "acceso denegado"?]─[¿Omitir este campo cuando está vacío?]
├─ID ("ID")
├─ScriptIdent ("Versión del script")
├─DateTime ("Fecha/Hora")
├─IPAddr ("Dirección IP")
├─IPAddrResolved ("Dirección IP (resuelta)")
├─Query ("Consulta")
├─Referrer ("Referente")
├─UA ("Agente de usuario")
├─UALC ("Agente de usuario (minúscula)")
├─SignatureCount ("Recuento de firmas")
├─Signatures ("Referencias de firmas")
├─WhyReason ("Motivo del bloqueo")
├─ReasonMessage ("Motivo del bloqueo (detallado)")
├─rURI ("URI reconstruido")
├─Infractions ("Infracciones")
├─ASNLookup ("** Búsqueda de ASN")
├─CCLookup ("** Búsqueda de código de país")
├─Verified ("Identidad verificada")
├─Expired ("Expirado")
├─Ignored ("Ignorado")
├─Request_Method ("Método de solicitud")
├─Protocol ("Protocolo")
├─SEC_CH_UA_PLATFORM ("!! SEC_CH_UA_PLATFORM")
├─SEC_CH_UA_MOBILE ("!! SEC_CH_UA_MOBILE")
├─SEC_CH_UA ("!! SEC_CH_UA")
├─Hostname ("Nombre de host")
├─CAPTCHA ("Estado CAPTCHA")
├─Inspection ("* Inspección de condiciones")
└─ClientL10NAccepted ("Resolución de idioma")
```

* Destinado solo para reglas auxiliares. No se muestra a los usuarios bloqueados.

** Requiere la funcionalidad de búsqueda de ASN (por ejemplo, a través del módulo BGPView, IP-API, IP2Location.io o VPNDetection).

!! Esta es una sugerencia de cliente de baja entropía. Las sugerencias de cliente son una tecnología web nueva y experimental que aún no es compatible de forma amplia con todos los navegadores y clientes principales. *Ver: <a href="https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Sec-CH-UA#browser_compatibility" dir="ltr" hreflang="en-US" rel="noopener noreferrer external" target="_blank">Sec-CH-UA - HTTP | MDN</a>.* Aunque las sugerencias de los clientes pueden ser útiles para la elaboración de huellas digitales, como no cuentan con un amplio soporte, no se debe dar por sentada ni confiar en su presencia en las solicitudes (es decir, bloquear por su ausencia es una mala idea).

##### «timezone» `[string]`
- Esto se usa para especificar la zona horaria a usar (por ejemplo, Africa/Cairo, America/New_York, Asia/Tokyo, Australia/Perth, Europe/Berlin, Pacific/Guam, etc.). Especifique «SYSTEM» para que PHP lo gestione automáticamente.

```
timezone
├─SYSTEM ("Usar la zona horaria predefinida del sistema.")
├─UTC ("UTC")
└─…Otro
```

##### «time_offset» `[int]`
- Desplazamiento de la zona horaria en minutos.

##### «time_format» `[string]`
- El formato de notación de fecha/hora usado por CIDRAM. Se pueden añadir opciones adicionales bajo petición.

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
└─…Otro
```

__*Marcador de posición – Explicación – Ejemplo basado en 2024-04-30T18:27:49+08:00.*__<br />
`{yyyy}` – El año – P.ej. 2024.<br />
`{yy}` – El año abreviado – P.ej. 24.<br />
`{Mon}` – El nombre abreviado del mes (en inglés) – P.ej. Apr.<br />
`{mm}` – El mes con ceros a la izquierda – P.ej. 04.<br />
`{m}` – El mes – P.ej. 4.<br />
`{Day}` – El nombre abreviado del día (en inglés) – P.ej. Tue.<br />
`{dd}` – El día con ceros a la izquierda – P.ej. 30.<br />
`{d}` – El día – P.ej. 30.<br />
`{hh}` – La hora con ceros a la izquierda (utiliza el formato de 24 horas) – P.ej. 18.<br />
`{h}` – La hora (utiliza el formato de 24 horas) – P.ej. 18.<br />
`{ii}` – El minuto con ceros a la izquierda – P.ej. 27.<br />
`{i}` – El minuto – P.ej. 27.<br />
`{ss}` – El segundo con ceros a la izquierda – P.ej. 49.<br />
`{s}` – El segundo – P.ej. 49.<br />
`{tz}` – La zona horaria (sin dos puntos) – P.ej. +0800.<br />
`{t:z}` – La zona horaria (con dos puntos) – P.ej. +08:00.

##### «ipaddr» `[string]`
- ¿Dónde puedo encontrar la dirección IP de las solicitudes entrantes? Útil para servicios como Cloudflare. Predefinido = REMOTE_ADDR. ¡AVISO: No cambie esto a menos que comprenda las consecuencias!

```
ipaddr
├─HTTP_INCAP_CLIENT_IP ("HTTP_INCAP_CLIENT_IP (Incapsula)")
├─HTTP_CF_CONNECTING_IP ("HTTP_CF_CONNECTING_IP (Cloudflare)")
├─CF-Connecting-IP ("CF-Connecting-IP (Cloudflare)")
├─HTTP_X_FORWARDED_FOR ("HTTP_X_FORWARDED_FOR (Cloudbric)")
├─X-Forwarded-For ("X-Forwarded-For (Squid)")
├─Forwarded ("Forwarded")
├─REMOTE_ADDR ("REMOTE_ADDR (Predefinido)")
└─…Otro
```

Véase también:
- [NGINX Reverse Proxy](https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/)
- [Squid forwarded_for configuration directive](https://www.squid-cache.org/Doc/config/forwarded_for/)
- [Forwarded - HTTP \| MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Forwarded)

##### «http_response_header_code» `[int]`
- ¿Qué mensaje de estado HTTP debe enviar CIDRAM cuando se bloquean las solicitudes?

```
http_response_header_code───[Predefinido]─[Legal]─[Prohibido]
├─200 ("200 OK"): Menos robusto, pero más fácil de usar. Es probable que las solicitudes
│ automatizadas interpreten esta respuesta como una indicación de que la
│ solicitud tuvo éxito. Recomendado para solicitudes no bloqueadas.
├─403 ("403 Forbidden (Prohibido)"): Un poco más robusto, pero un poco menos fácil de usar. Recomendado para la
│ mayoría de las circunstancias generales.
├─410 ("410 Gone (Desaparecido)"): Podría causar problemas a la hora de resolver falsos positivos, ya que
│ algunos navegadores almacenan en caché este mensaje de estado y no envían
│ solicitudes posteriores, incluso después de haberse desbloqueado el acceso.
│ Puede ser la opción preferible en algunos contextos, para ciertos tipos de
│ tráfico.
├─418 ("418 I'm a teapot (Soy una tetera)"): Hace referencia a una broma del 1 de abril (<a
│ href="https://tools.ietf.org/html/rfc2324" dir="ltr" hreflang="en-US"
│ rel="noopener noreferrer external" target="_blank">RFC 2324</a>). Es muy
│ poco probable que algún cliente, bot, navegador u otro lo entienda. Se
│ ofrece por diversión y comodidad, pero generalmente no se recomienda.
├─451 ("451 Unavailable For Legal Reasons (No disponible por razones legales)"): Recomendado cuando se bloquea principalmente por razones legales. No
│ recomendado en otros contextos.
└─503 ("503 Service Unavailable (Servicio no disponible)"): Más robusto, pero menos fácil de usar. Recomendado cuando está bajo
  ataque, o al tratar con tráfico no deseado extremadamente persistente.
```

__1.__ Cuando el "modo silencioso" está activo, se utilizará el mensaje de estado HTTP definido por `general➡silent_mode_response_header_code` (esto tiene la mayor precedencia).

__2.__ Cuando la entidad solicitante haya sido prohibida por exceder el límite de infracciones, se utilizará el mensaje de estado HTTP "prohibido".

__3.__ Cuando se bloquea debido a una limitación de tasa, se utilizará 429, o cuando se bloquea debido a conflictos de recursos, se utilizará el mensaje de estado HTTP definido por `signatures➡conflict_response` (la limitación de tasa y los conflictos por los recursos tienen igual precedencia en este contexto).

__4.__ Cuando se bloquea debido a una regla auxiliar que establece un "reemplazo del código de estado HTTP", se utilizará ese reemplazo del código de estado HTTP.

__5.__ Cuando se bloquea debido a razones legales (es decir, cuando se bloquea debido a una firma personalizada que utiliza la palabra abreviada "legal"), se utilizará el mensaje de estado HTTP para "legal".

__6.__ Para todas las demás solicitudes bloqueadas, se utilizará el mensaje de estado HTTP "predefinido" (este tiene la precedencia más baja).

##### «silent_mode» `[string]`
- ¿Debe CIDRAM redirigir silenciosamente los intentos de acceso bloqueados en lugar de mostrar la página "acceso denegado"? En caso afirmativo, especifique la ubicación a la que redirigirlos. En caso contrario, deje esta variable en blanco.

##### «silent_mode_response_header_code» `[int]`
- ¿Qué mensaje de estado HTTP debe enviar CIDRAM al redirigir silenciosamente los intentos de acceso bloqueados?

```
silent_mode_response_header_code
├─301 ("301 Moved Permanently (Movido permanentemente)"): Indica al cliente que la redirección es PERMANENTE, y que el método de
│ solicitud utilizado para la redirección PUEDE ser diferente del método de
│ solicitud utilizado para la solicitud inicial.
├─302 ("302 Found (Encontrado)"): Indica al cliente que la redirección es TEMPORAL, y que el método de
│ solicitud utilizado para la redirección PUEDE ser diferente del método de
│ solicitud utilizado para la solicitud inicial.
├─307 ("307 Temporary Redirect (Redirección temporal)"): Indica al cliente que la redirección es TEMPORAL, y que el método de
│ solicitud utilizado para la redirección NO puede ser diferente del método
│ de solicitud utilizado para la solicitud inicial.
└─308 ("308 Permanent Redirect (Redirección permanente)"): Indica al cliente que la redirección es PERMANENTE, y que el método de
  solicitud utilizado para la redirección NO puede ser diferente del método
  de solicitud utilizado para la solicitud inicial.
```

Independientemente de cómo instruyamos al cliente, es importante recordar que no tenemos control sobre lo que el cliente decide hacer, y no hay garantía de que el cliente cumpla nuestras instrucciones.

##### «lang» `[string]`
- Especifique el idioma predefinido para CIDRAM.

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

##### «lang_override» `[bool]`
- ¿Localizar según HTTP_ACCEPT_LANGUAGE siempre que sea posible? True = Sí [Predefinido]; False = No.

##### «numbers» `[string]`
- ¿Cómo prefiere que se muestren los números? Seleccione el ejemplo que le parezca más correcto.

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

##### «emailaddr» `[string]`
- Si lo desea, puede suministrar aquí una dirección de correo electrónico que se mostrará a los usuarios cuando sean bloqueados, para que la utilicen como punto de contacto para soporte en caso de que hayan sido bloqueados por error. ADVERTENCIA: Cualquier dirección de correo electrónico que suministre aquí será casi con seguridad recopilada por spambots y scrapers. Si decide suministrar una, se recomienda encarecidamente usar una dirección desechable o una dirección para la que recibir correo no deseado no sea un problema (es decir, no use su dirección personal o comercial principal).

##### «emailaddr_display_style» `[string]`
- ¿Cómo prefiere que se presente la dirección de correo electrónico a los usuarios?

```
emailaddr_display_style
├─default ("Enlace en el que se puede hacer clic")
└─noclick ("Texto en el que no se puede hacer clic")
```

##### «default_dns» `[string]`
- Una lista de los servidores DNS que se utilizarán para las búsquedas de nombres de host. ¡AVISO: No cambie esto a menos que comprenda las consecuencias!

__FAQ.__ *<a href="https://github.com/CIDRAM/Docs/blob/master/readme.es.md#user-content-WHAT_CAN_I_USE_FOR_DEFAULT_DNS" hreflang="es-ES">¿Qué puedo usar para "default_dns"?</a>*

##### «default_algo» `[string]`
- Define qué algoritmo utilizar para todas las contraseñas y sesiones en el futuro.

```
default_algo
├─PASSWORD_DEFAULT ("PASSWORD_DEFAULT")
├─PASSWORD_BCRYPT ("PASSWORD_BCRYPT")
├─PASSWORD_ARGON2I ("PASSWORD_ARGON2I")
└─PASSWORD_ARGON2ID ("PASSWORD_ARGON2ID (PHP >= 7.3.0)")
```

##### «statistics» `[string]`
- Controla qué información estadística rastrear.

```
statistics───[IPv4]─[IPv6]─[Otro]
├─Blocked ("Solicitudes bloqueadas")
├─Banned ("Solicitudes prohibidas")
├─Passed ("Solicitudes aprobadas")
├─ReportOK ("Solicitudes informadas a API externas – OK")
└─ReportFailed ("Solicitudes informadas a API externas – Fallido")
```

Nota: Desde la página de reglas auxiliares se puede controlar si realizar un rastreo de las estadísticas de las reglas auxiliares.

##### «statistics_captchas» `[string]`
- Controla qué información estadística rastrear para los CAPTCHA.

```
statistics_captchas───[Fallido]─[Superado]─[Servido]
├─HCaptcha ("hCaptcha")
├─FriendlyCaptcha ("Friendly Captcha")
└─CloudflareTurnstile ("Cloudflare Turnstile")
```

Nota: Desde la página de reglas auxiliares se puede controlar si realizar un rastreo de las estadísticas de las reglas auxiliares.

##### «force_hostname_lookup» `[bool]`
- ¿Forzar búsquedas de nombres de host? True = Sí; False = No [Predefinido]. Las búsquedas de nombres de host normalmente se realizan según sea necesario, pero se pueden forzar para todas las solicitudes. Hacerlo puede ser útil como un medio para proporcionar información más detallada en los archivos de registro, pero también puede tener un efecto ligeramente negativo en el rendimiento.

##### «allow_gethostbyaddr_lookup» `[bool]`
- ¿Permitir búsquedas gethostbyaddr cuando UDP no está disponible? True = Sí [Predefinido]; False = No.

Nota: Es posible que las búsquedas de IPv6 no funcionen correctamente en algunos sistemas de 32 bits.

##### «disabled_channels» `[string]`
- Esto se puede usar para evitar que CIDRAM use canales particulares al enviar solicitudes (por ejemplo, al actualizar, al obtener metadatos de componentes, etc.).

```
disabled_channels
├─GitHub ("<span class="origin bgHRdBl">US</span> GitHub")
├─BitBucket ("<span class="origin bgHRdBl">US</span> BitBucket")
├─Codeberg ("<span class="origin bgVBkRd fgYlw">DE</span> Codeberg")
└─GoogleDNS ("<span class="origin bgHRdBl">US</span> GoogleDNS")
```

##### «request_proxy» `[string]`
- Si desea que las solicitudes salientes se envíen a través de un proxy, especifique ese proxy aquí. En caso contrario, deje esto en blanco.

##### «request_proxyauth» `[string]`
- Si envía solicitudes salientes a través de un proxy y ese proxy requiere un nombre de usuario y una contraseña, especifique ese nombre de usuario y contraseña aquí (p. ej., `user:pass`). En caso contrario, deje esto en blanco.

##### «default_timeout» `[int]`
- ¿Tiempo de espera predefinido para usar en solicitudes externas? Predefinido = 12 segundos.

##### «sensitive» `[string]`
- Una lista de rutas para considerar como páginas confidenciales. Cada ruta listada se comparará con el URI reconstruido cuando sea necesario. Una ruta que comienza con una barra inclinada se tratará como un literal, y se comparará desde el componente de ruta de la solicitud en adelante. Alternativamente, una ruta que comienza con un carácter no alfanumérico, y termina con ese mismo carácter (o ese mismo carácter más un indicador "i" opcional) se tratará como una expresión regular. Cualquier otro tipo de ruta se tratará como un literal, y puede coincidir con cualquier parte del URI. Si una ruta se considera una página confidencial puede afectar el comportamiento de algunos módulos, pero no tiene ningún efecto en otros casos.

##### «email_notification_address» `[string]`
- Si ha optado por recibir notificaciones de CIDRAM por correo electrónico, por ejemplo, cuando se activan reglas auxiliares específicas, puede especificar la dirección del destinatario de esas notificaciones aquí.

##### «email_notification_name» `[string]`
- Si ha optado por recibir notificaciones de CIDRAM por correo electrónico, por ejemplo, cuando se activan reglas auxiliares específicas, puede especificar el nombre del destinatario de esas notificaciones aquí.

##### «email_notification_when» `[string]`
- Cuándo enviar las notificaciones una vez generadas.

```
email_notification_when
├─Immediately ("Inmediatamente.")
├─After24Hours ("Después de 24 horas, agrupadas (o cuando se desencadenen manualmente, por ejemplo, a través de cron).")
└─ManuallyOnly ("Solo cuando se desencadenen manualmente (por ejemplo, a través de cron).")
```

#### «components» (Categoría)
Configuración para la activación y la desactivación de los componentes utilizados por CIDRAM. Normalmente se administra desde la página de actualizaciones, pero también se puede administrar desde aquí para un control más preciso y para los componentes personalizados que la página de actualizaciones no reconoce.

##### «ipv4» `[string]`
- Archivos de firmas IPv4.

##### «ipv6» `[string]`
- Archivos de firmas IPv6.

##### «modules» `[string]`
- Módulos.

##### «imports» `[string]`
- Importaciones. Normalmente se utiliza para proporcionar información de configuración de un componente a CIDRAM.

##### «events» `[string]`
- Manejadores de eventos. Normalmente se usa para modificar la forma en que CIDRAM se comporta internamente o para proporcionar funcionalidad adicional.

#### «logging» (Categoría)
Configuración relacionada con el registro (excluyendo lo que es aplicable a otras categorías).

##### «standard_log» `[string]`
- Un archivo legible por humanos para el registro de todos los intentos de acceso bloqueados. Especifique el nombre del archivo, o déjelo en blanco para desactivarlo.

Consejo útil: Puede adjuntar información de fecha/hora a los nombres de los archivos de registro utilizando marcadores de posición de formato de hora. Los marcadores de posición de formato de hora disponibles se muestran en <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a>.

##### «apache_style_log» `[string]`
- Un archivo al estilo de Apache para el registro de todos los intentos de acceso bloqueados. Especifique el nombre del archivo, o déjelo en blanco para desactivarlo.

Consejo útil: Puede adjuntar información de fecha/hora a los nombres de los archivos de registro utilizando marcadores de posición de formato de hora. Los marcadores de posición de formato de hora disponibles se muestran en <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a>.

##### «serialised_log» `[string]`
- Un archivo serializado para el registro de todos los intentos de acceso bloqueados. Especifique el nombre del archivo, o déjelo en blanco para desactivarlo.

Consejo útil: Puede adjuntar información de fecha/hora a los nombres de los archivos de registro utilizando marcadores de posición de formato de hora. Los marcadores de posición de formato de hora disponibles se muestran en <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a>.

##### «error_log» `[string]`
- Un archivo para registrar cualquier error detectado que no sea fatal. Especifique el nombre del archivo, o déjelo en blanco para desactivarlo.

Consejo útil: Puede adjuntar información de fecha/hora a los nombres de los archivos de registro utilizando marcadores de posición de formato de hora. Los marcadores de posición de formato de hora disponibles se muestran en <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a>.

##### «outbound_request_log» `[string]`
- Un archivo para registrar los resultados de cualquier solicitud saliente. Especifique el nombre del archivo, o déjelo en blanco para desactivarlo.

Consejo útil: Puede adjuntar información de fecha/hora a los nombres de los archivos de registro utilizando marcadores de posición de formato de hora. Los marcadores de posición de formato de hora disponibles se muestran en <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a>.

##### «report_log» `[string]`
- Un archivo para registrar cualquier informe enviado a las API externas. Especifique el nombre del archivo, o déjelo en blanco para desactivarlo.

Consejo útil: Puede adjuntar información de fecha/hora a los nombres de los archivos de registro utilizando marcadores de posición de formato de hora. Los marcadores de posición de formato de hora disponibles se muestran en <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a>.

##### «truncate» `[string]`
- ¿Truncar archivos de registro cuando alcanzan cierto tamaño? El valor es el tamaño máximo, en B/KB/MB/GB/TB, que puede alcanzar un archivo de registro antes de ser truncado. El valor predefinido de 0KB deshabilita el truncamiento (los archivos de registro pueden crecer indefinidamente). Nota: ¡Se aplica a los archivos de registro individuales! El tamaño de los archivos de registro no se considera de forma colectiva.

##### «log_rotation_limit» `[int]`
- La rotación de registros limita la cantidad de archivos de registro que deberían existir al mismo tiempo. Cuando se crean nuevos archivos de registro, si la cantidad total de archivos de registro excede el límite especificado, se realizará la acción especificada. Puede especificar el límite deseado aquí. Un valor de 0 deshabilitará la rotación de registros.

##### «log_rotation_action» `[string]`
- La rotación de registros limita la cantidad de archivos de registro que deberían existir al mismo tiempo. Cuando se crean nuevos archivos de registro, si la cantidad total de archivos de registro excede el límite especificado, se realizará la acción especificada. Puede especificar la acción deseada aquí.

```
log_rotation_action
├─Delete ("Eliminar los archivos de registro más antiguos, hasta que ya no se supere el límite.")
└─Archive ("Primero archivar y luego eliminar los archivos de registro más antiguos, hasta que ya no se supere el límite.")
```

##### «log_banned_ips» `[bool]`
- ¿Incluir las solicitudes bloqueadas de IP prohibidas en los archivos de registro? True = Sí [Predefinido]; False = No.

##### «log_sanitisation» `[bool]`
- Cuando se utiliza la página de archivos de registro del front-end para ver los datos de registro, CIDRAM sanea los datos de registro antes de mostrarlos, para proteger a los usuarios de los ataques XSS y otras amenazas potenciales que podrían estar contenidas en ellos. Sin embargo, de forma predefinida, los datos no se sanean durante el registro. Esto es para asegurar que los datos de registro se conserven con precisión, para ayudar a cualquier análisis heurístico o forense que pueda ser necesario en el futuro. Si un usuario lee los datos de registro con herramientas externas que no realizan su propio saneamiento, podría quedar expuesto a ataques XSS. Si es necesario, puede cambiar el comportamiento predefinido con esta directiva de configuración. True = Sanear los datos al registrarlos (los datos se conservan con menos precisión, pero el riesgo de XSS es menor). False = No sanear los datos al registrarlos (los datos se conservan con mayor precisión, pero el riesgo de XSS es mayor) [Predefinido].

#### «frontend» (Categoría)
Configuración para el front-end.

##### «frontend_log» `[string]`
- Archivo para registrar los intentos de inicio de sesión en el front-end. Especifique el nombre del archivo, o déjelo en blanco para desactivarlo.

Consejo útil: Puede adjuntar información de fecha/hora a los nombres de los archivos de registro utilizando marcadores de posición de formato de hora. Los marcadores de posición de formato de hora disponibles se muestran en <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a>.

##### «signatures_update_event_log» `[string]`
- Un archivo para registrar las actualizaciones de firmas realizadas a través del front-end. Especifique el nombre del archivo, o déjelo en blanco para desactivarlo.

Consejo útil: Puede adjuntar información de fecha/hora a los nombres de los archivos de registro utilizando marcadores de posición de formato de hora. Los marcadores de posición de formato de hora disponibles se muestran en <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a>.

##### «max_login_attempts» `[int]`
- Número máximo de intentos de inicio de sesión en el front-end. Predefinido = 5.

##### «theme» `[string]`
- El tema a utilizar para el front-end.

```
theme
├─default ("Predefinido")
├─bluemetal ("Blue Metal")
├─fullmoon ("Full Moon")
├─moss ("Moss")
├─primer ("Primer")
├─primerdark ("Primer Dark")
├─rbi ("Red-Blue Inverted")
├─slate ("Slate")
└─…Otro
```

##### «theme_mode» `[string]`
- El modo para el tema a utilizar para el front-end.

```
theme_mode
├─normal ("Normal")
└─inverted ("Invertido")
```

##### «magnification» `[float]`
- Ampliación de fuente. Predefinido = 1.

##### «custom_header» `[string]`
- Se inserta como HTML al principio de todas las páginas del front-end. Esto puede ser útil si desea incluir en todas ellas un logotipo del sitio web, un encabezado personalizado, scripts o similares.

##### «custom_footer» `[string]`
- Se inserta como HTML al final de todas las páginas del front-end. Esto puede ser útil si desea incluir en todas ellas un aviso legal, un enlace de contacto, información comercial o similares.

##### «remotes» `[string]`
- Una lista de las direcciones utilizadas por el actualizador para obtener los metadatos de los componentes. Es posible que esto deba ajustarse al actualizar a una nueva versión principal, o al adquirir una nueva fuente de actualizaciones, pero en circunstancias normales debe dejarse tal cual.

##### «enable_two_factor» `[bool]`
- Esta directiva determina si se debe usar 2FA para las cuentas del front-end.

#### «signatures» (Categoría)
Configuración para firmas, archivos de firmas, módulos, etc.

##### «shorthand» `[string]`
- Controla qué hacer con una solicitud cuando hay una coincidencia positiva con una firma que utiliza las palabras abreviadas dadas.

```
shorthand───[Bloquearlo.]─[Perfilarlo.]─[Cuando esté bloqueado, suprimir la plantilla de salida.]
├─Attacks ("Ataques")
├─Bogon ("⁰ IP bogon")
├─Cloud ("Servicio en la nube")
├─Generic ("Genérico")
├─Legal ("¹ Legal")
├─Malware ("Malware")
├─Proxy ("² Proxy")
├─Spam ("Spam")
├─Banned ("³ Prohibido")
├─BadIP ("³ IP no válida")
├─RL ("³ Tasa limitada")
├─Conflict ("³ Conflicto")
└─Other ("⁴ Otro")
```

__0.__ Si su sitio web necesita acceso a través de LAN o localhost, no bloquee esto. De lo contrario, puede bloquearlo.

__1.__ Ninguno de los archivos de firmas predefinidos usa esto, pero, aun así, se admite por si resulta útil para algunos usuarios.

__2.__ Si necesita que los usuarios puedan acceder a su sitio web a través de proxies, no bloquee esto. De lo contrario, puede bloquearlo.

__3.__ El uso directo en las firmas no se admite, pero se puede invocar por otros medios en circunstancias particulares.

__4.__ Se refiere a los casos en que las palabras abreviadas no se usan en absoluto, o no son reconocidas por CIDRAM.

__Uno por firma.__ Una firma puede invocar múltiples perfiles, pero puede usar solo una palabra abreviada. Es posible que varias palabras abreviadas sean adecuadas, pero como solo se puede usar una, procuramos usar siempre la más adecuada.

__Prioridad.__ Una opción seleccionada siempre tiene prioridad sobre una opción no seleccionada. Por ejemplo, si hay varias palabras abreviadas en juego, pero solo una de ellas está configurada como bloqueada, la solicitud seguirá bloqueada.

__Puntos finales humanos y servicios en la nube.__ Un servicio en la nube puede referirse a proveedores de alojamiento web, granjas de servidores, centros de datos u otros proveedores similares. Un punto final humano se refiere a los medios por los cuales una persona accede a Internet, por ejemplo, a través de un proveedor de servicios de Internet. Una red generalmente proporciona solo uno u otro, pero a veces puede proporcionar ambos. Procuramos no identificar nunca como servicios en la nube los posibles puntos finales humanos. Por lo tanto, un servicio en la nube puede identificarse como algo distinto si su rango es compartido por puntos finales humanos conocidos. Del mismo modo, procuramos identificar siempre como servicios en la nube aquellos cuyos rangos no son compartidos por ningún punto final humano conocido. Por lo tanto, una solicitud identificada explícitamente como un servicio en la nube probablemente no comparta su rango con ningún punto final humano conocido. Asimismo, una solicitud identificada explícitamente por ataques o riesgo de spam probablemente sí lo comparta. Sin embargo, Internet siempre está cambiando, los propósitos de las redes varían con el tiempo y los rangos se compran y venden constantemente, así que esté atento a los falsos positivos.

##### «default_tracktime» `[string]`
- La duración durante la cual se deben rastrear las direcciones IP. Predefinido = 7d0°0′0″ (1 semana).

##### «infraction_limit» `[int]`
- Número máximo de infracciones en las que puede incurrir una IP antes de ser prohibida por el rastreo de IP. Predefinido = 10.

##### «tracking_override» `[bool]`
- ¿Permitir que los módulos reemplacen las opciones de seguimiento? True = Sí [Predefinido]; False = No.

##### «conflict_response» `[int]`
- Cuando hay demasiados intentos simultáneos de acceder a los mismos recursos (por ejemplo, solicitudes simultáneas a múltiples procesos PHP en la misma máquina para los mismos recursos), algunos de esos intentos pueden fallar. En el caso poco común y poco probable de que esto afecte a los archivos de firmas o a los módulos, es posible que CIDRAM no pueda tomar una decisión efectiva sobre la solicitud. Si esto sucede, ¿debe bloquearse la solicitud y qué mensaje de estado HTTP debe enviar CIDRAM?

```
conflict_response
├─0 ("No bloquear la solicitud."): Si prefiere que las solicitudes se bloqueen solo cuando esté seguro de que
│ son maliciosas, o prefiere minimizar los falsos positivos (a costa de que
│ ocasionalmente entre tráfico no deseado), elija esta opción. Si prefiere
│ que se bloqueen las solicitudes si no está seguro de que sean benignas, o
│ prefiere un bloqueo más estricto (a costa de producir falsos positivos
│ ocasionales), elija una de las otras opciones disponibles.
├─409 ("409 Conflict (Conflicto)"): Recomendado para conflictos de recursos (por ejemplo, conflictos de fusión,
│ conflictos de acceso a archivos, etc.). No recomendado en otros contextos.
└─429 ("429 Too Many Requests (Demasiadas solicitudes)"): Recomendado para la limitación de tasa, cuando se trata de ataques DDoS, y
  para la prevención de inundaciones. No recomendado en otros contextos.
```

#### «verification» (Categoría)
Configuración para verificar de dónde se originan las solicitudes.

##### «search_engines» `[string]`
- Controles para verificar las solicitudes de los motores de búsqueda.

```
search_engines───[¿Intentar verificar?]─[¿Bloquear negativos?]─[¿Bloquear solicitudes no verificadas?]─[¿Permitir bypasses de un solo golpe?]─[¿No rastrear positivos?]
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

__¿Qué son "positivos" y "negativos"?__ Cuando se verifica la identidad presentada por una solicitud, un resultado exitoso podría describirse como "positivo" o "negativo". Cuando se confirma que la identidad presentada es la verdadera, se describe como "positivo". Cuando se confirma que la identidad presentada es falsa, se describe como "negativo". Sin embargo, un resultado fallido (por ejemplo, la verificación falló, o no se puede determinar la veracidad de la identidad presentada) no se describiría como "positivo" ni "negativo". En cambio, un resultado fallido se describiría simplemente como no verificado. Cuando no se intenta verificar la identidad presentada por una solicitud, la solicitud también se describiría como no verificada. Los términos solo tienen sentido en el contexto en el que se reconoce la identidad presentada por una solicitud y, por lo tanto, donde la verificación es posible. En los casos en que la identidad presentada no coincida con las opciones proporcionadas anteriormente, o cuando no se presente ninguna identidad, las opciones proporcionadas anteriormente se vuelven irrelevantes.

__¿Qué son los "bypasses de un solo golpe"?__ En algunos casos, una solicitud con verificación positiva aún puede bloquearse como resultado de los archivos de firmas, módulos u otras condiciones de la solicitud, y pueden ser necesarios bypasses para evitar falsos positivos. Cuando un bypass está destinado a tratar exactamente una infracción, ese bypass podría describirse como un "bypass de un solo golpe".

* Esta opción tiene un bypass correspondiente en `bypasses➡used`. Se recomienda asegurarse de que la casilla de verificación del bypass correspondiente esté marcada de la misma manera que la casilla de verificación para intentar verificar esta opción.

##### «social_media» `[string]`
- Controles para verificar las solicitudes de las plataformas de redes sociales.

```
social_media───[¿Intentar verificar?]─[¿Bloquear negativos?]─[¿Bloquear solicitudes no verificadas?]─[¿Permitir bypasses de un solo golpe?]─[¿No rastrear positivos?]
├─Embedly ("* Embedly")
├─Facebook ("** Facebook")
├─Pinterest ("* Pinterest")
├─Snapchat ("* Snapchat")
└─Twitterbot ("*!! Twitterbot")
```

__¿Qué son "positivos" y "negativos"?__ Cuando se verifica la identidad presentada por una solicitud, un resultado exitoso podría describirse como "positivo" o "negativo". Cuando se confirma que la identidad presentada es la verdadera, se describe como "positivo". Cuando se confirma que la identidad presentada es falsa, se describe como "negativo". Sin embargo, un resultado fallido (por ejemplo, la verificación falló, o no se puede determinar la veracidad de la identidad presentada) no se describiría como "positivo" ni "negativo". En cambio, un resultado fallido se describiría simplemente como no verificado. Cuando no se intenta verificar la identidad presentada por una solicitud, la solicitud también se describiría como no verificada. Los términos solo tienen sentido en el contexto en el que se reconoce la identidad presentada por una solicitud y, por lo tanto, donde la verificación es posible. En los casos en que la identidad presentada no coincida con las opciones proporcionadas anteriormente, o cuando no se presente ninguna identidad, las opciones proporcionadas anteriormente se vuelven irrelevantes.

__¿Qué son los "bypasses de un solo golpe"?__ En algunos casos, una solicitud con verificación positiva aún puede bloquearse como resultado de los archivos de firmas, módulos u otras condiciones de la solicitud, y pueden ser necesarios bypasses para evitar falsos positivos. Cuando un bypass está destinado a tratar exactamente una infracción, ese bypass podría describirse como un "bypass de un solo golpe".

* Esta opción tiene un bypass correspondiente en `bypasses➡used`. Se recomienda asegurarse de que la casilla de verificación del bypass correspondiente esté marcada de la misma manera que la casilla de verificación para intentar verificar esta opción.

** Requiere la funcionalidad de búsqueda de ASN (por ejemplo, a través del módulo BGPView, IP-API, IP2Location.io o VPNDetection).

*!! Alta probabilidad de causar falsos positivos debido a iMessage.

##### «other» `[string]`
- Controles para verificar otros tipos de solicitudes cuando sea posible.

```
other───[¿Intentar verificar?]─[¿Bloquear negativos?]─[¿Bloquear solicitudes no verificadas?]─[¿Permitir bypasses de un solo golpe?]─[¿No rastrear positivos?]
├─AdSense ("AdSense")
├─AmazonAdBot ("* AmazonAdBot")
├─ChatGPT-User ("!! ChatGPT-User")
├─GPTBot ("!! GPTBot")
├─OAI-SearchBot ("!! OAI-SearchBot")
└─UptimeRobot ("UptimeRobot")
```

__¿Qué son "positivos" y "negativos"?__ Cuando se verifica la identidad presentada por una solicitud, un resultado exitoso podría describirse como "positivo" o "negativo". Cuando se confirma que la identidad presentada es la verdadera, se describe como "positivo". Cuando se confirma que la identidad presentada es falsa, se describe como "negativo". Sin embargo, un resultado fallido (por ejemplo, la verificación falló, o no se puede determinar la veracidad de la identidad presentada) no se describiría como "positivo" ni "negativo". En cambio, un resultado fallido se describiría simplemente como no verificado. Cuando no se intenta verificar la identidad presentada por una solicitud, la solicitud también se describiría como no verificada. Los términos solo tienen sentido en el contexto en el que se reconoce la identidad presentada por una solicitud y, por lo tanto, donde la verificación es posible. En los casos en que la identidad presentada no coincida con las opciones proporcionadas anteriormente, o cuando no se presente ninguna identidad, las opciones proporcionadas anteriormente se vuelven irrelevantes.

__¿Qué son los "bypasses de un solo golpe"?__ En algunos casos, una solicitud con verificación positiva aún puede bloquearse como resultado de los archivos de firmas, módulos u otras condiciones de la solicitud, y pueden ser necesarios bypasses para evitar falsos positivos. Cuando un bypass está destinado a tratar exactamente una infracción, ese bypass podría describirse como un "bypass de un solo golpe".

* Esta opción tiene un bypass correspondiente en `bypasses➡used`. Se recomienda asegurarse de que la casilla de verificación del bypass correspondiente esté marcada de la misma manera que la casilla de verificación para intentar verificar esta opción.

!! La mayoría de los usuarios probablemente querrán que esto se bloquee, independientemente de si es real o falso. Eso se puede lograr si no se selecciona "intentar verificar" y se selecciona "bloquear solicitudes no verificadas". Sin embargo, como algunos usuarios pueden querer poder verificar dichas solicitudes (para bloquear las negativas y permitir las positivas), en lugar de bloquearlas a través de módulos, aquí se proporcionan opciones para gestionarlas.

##### «adjust» `[string]`
- Controles para ajustar otras funciones en el contexto de la verificación.

```
adjust───[Suprimir hCaptcha]─[Suprimir Friendly Captcha]─[Suprimir Cloudflare Turnstile]
├─Negatives ("Negativos que están bloqueados")
└─NonVerified ("No verificados que están bloqueados")
```

#### «captcha» (Categoría)
Configuración para CAPTCHA (proporciona una forma para que los humanos recuperen el acceso cuando están bloqueados).

##### «usemode» `[int]`
- ¿Cuándo se deben ofrecer CAPTCHA? Puede especificar aquí el comportamiento preferido para cada proveedor compatible.

```
usemode───[hCaptcha]─[Friendly Captcha]─[Cloudflare Turnstile]
├─0 (Nunca.)
├─1 (Solo cuando está bloqueada, dentro del límite de firmas y no está prohibida.)
├─2 (Solo cuando está bloqueada, marcada especialmente para su uso, dentro del límite de firmas y no está prohibida.)
├─3 (Solo cuando está dentro del límite de firmas y no está prohibida (independientemente de si está bloqueada).)
├─4 (Solo cuando no está bloqueada.)
├─5 (Solo cuando no está bloqueada, o cuando está marcada especialmente para su uso, dentro del límite de firmas y no está prohibida.)
└─6 (Solo cuando no está bloqueada, en solicitudes de páginas confidenciales.)
```

Nota: Las solicitudes incluidas en la lista blanca o verificadas y no bloqueadas nunca necesitan completar un CAPTCHA.

También tenga en cuenta: Los CAPTCHA pueden proporcionar una capa de protección útil contra bots y varios tipos de solicitudes automatizadas y maliciosas, pero no proporcionan ninguna protección contra humanos maliciosos.

Las solicitudes se pueden "marcar para su uso" a través de reglas auxiliares.

Que una solicitud se considere "sensible" lo determina <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_sensitive">`general➡sensitive`</a>.

El "límite de firmas" lo determina <a onclick="javascript:toggleconfigNav('captchaRow','captchaShowLink')" href="#config_captcha_signature_limit">`captcha➡signature_limit`</a>.

##### «nonblocked_status_code» `[int]`
- ¿Qué código de estado se debe usar al mostrar un CAPTCHA en solicitudes no bloqueadas?

```
nonblocked_status_code───[hCaptcha]─[Friendly Captcha]─[Cloudflare Turnstile]
├─200 ("200 OK"): Menos robusto, pero más fácil de usar. Es probable que las solicitudes
│ automatizadas interpreten esta respuesta como una indicación de que la
│ solicitud tuvo éxito. Recomendado para solicitudes no bloqueadas.
├─403 ("403 Forbidden (Prohibido)"): Un poco más robusto, pero un poco menos fácil de usar. Recomendado para la
│ mayoría de las circunstancias generales.
├─418 ("418 I'm a teapot (Soy una tetera)"): Hace referencia a una broma del 1 de abril (<a
│ href="https://tools.ietf.org/html/rfc2324" dir="ltr" hreflang="en-US"
│ rel="noopener noreferrer external" target="_blank">RFC 2324</a>). Es muy
│ poco probable que algún cliente, bot, navegador u otro lo entienda. Se
│ ofrece por diversión y comodidad, pero generalmente no se recomienda.
├─429 ("429 Too Many Requests (Demasiadas solicitudes)"): Recomendado para la limitación de tasa, cuando se trata de ataques DDoS, y
│ para la prevención de inundaciones. No recomendado en otros contextos.
└─451 ("451 Unavailable For Legal Reasons (No disponible por razones legales)"): Recomendado cuando se bloquea principalmente por razones legales. No
  recomendado en otros contextos.
```

##### «api» `[string]`
- ¿Qué API se debe usar?

```
api───[hCaptcha]─[Friendly Captcha]─[Cloudflare Turnstile]
├─v0 ("v0")
├─v1 ("v1")
├─Invisible ("v1 (Invisible)")
└─v2 ("v2")
```

##### «messages» `[string]`
- Mensajes que se mostrarán junto a los CAPTCHA.

```
messages───[hCaptcha]─[Friendly Captcha]─[Cloudflare Turnstile]
├─cookie_warning ("¿Mostrar advertencia sobre cookies?"): Dependiendo de las leyes de privacidad de su país o estado (por ejemplo,
│ GDPR/DSGVO en la UE, LGPD en Brasil, etc.), esto puede ser un requisito
│ legal.
└─api_message ("¿Mostrar mensaje de API?"): Instrucciones al usuario, adecuadas a la API utilizada, relativas a la
  cumplimentación del CAPTCHA.
```

##### «lockto» `[string]`
- A qué se deben vincular los CAPTCHA.

```
lockto───[hCaptcha]─[Friendly Captcha]─[Cloudflare Turnstile]
├─ip ("Vincular los CAPTCHA a la dirección IP del usuario que completa el CAPTCHA, pero no al usuario real."): Las cookies NO se utilizan para identificar a los usuarios. Cuando se
│ recupera el acceso al completar con éxito un CAPTCHA, esto se aplica a
│ cualquier persona que se conecte desde la misma dirección IP.
├─user ("Vincular los CAPTCHA al usuario que completa el CAPTCHA, pero no a su dirección IP."): Las cookies se utilizan para identificar a los usuarios. Cuando se recupera
│ el acceso al completar con éxito un CAPTCHA, esto se aplica solo al usuario
│ que completó el CAPTCHA y, mientras su cookie siga siendo válida,
│ persistirá, incluso si su dirección IP cambia.
└─both ("Vincular los CAPTCHA al usuario que completa el CAPTCHA así como a su dirección IP."): Las cookies se utilizan para identificar a los usuarios. Cuando se recupera
  el acceso al completar con éxito un CAPTCHA, esto se aplica solo al usuario
  que completó el CAPTCHA y no persistirá si su dirección IP cambia.
```

##### «hcaptcha_sitekey» `[string]`
- Si desea usar hCaptcha con CIDRAM, deberá ingresar un valor aquí. De lo contrario, puede ignorarlo.

Este valor se puede encontrar en el panel de control de su servicio de CAPTCHA.

Véase también:
- [HCaptcha Dashboard](https://dashboard.hcaptcha.com/overview)

##### «hcaptcha_secret» `[string]`
- Si desea usar hCaptcha con CIDRAM, deberá ingresar un valor aquí. De lo contrario, puede ignorarlo.

Este valor se puede encontrar en el panel de control de su servicio de CAPTCHA.

Véase también:
- [HCaptcha Dashboard](https://dashboard.hcaptcha.com/overview)

##### «friendly_sitekey» `[string]`
- Si desea usar Friendly Captcha con CIDRAM, deberá ingresar un valor aquí. De lo contrario, puede ignorarlo.

Este valor se puede encontrar en el panel de control de su servicio de CAPTCHA.

Véase también:
- [Friendly Captcha Dashboard](https://app.friendlycaptcha.eu/dashboard)

##### «friendly_apikey» `[string]`
- Si desea usar Friendly Captcha con CIDRAM, deberá ingresar un valor aquí. De lo contrario, puede ignorarlo.

Este valor se puede encontrar en el panel de control de su servicio de CAPTCHA.

Véase también:
- [Friendly Captcha Dashboard](https://app.friendlycaptcha.eu/dashboard)

##### «turnstile_sitekey» `[string]`
- Si desea usar Cloudflare Turnstile con CIDRAM, deberá ingresar un valor aquí. De lo contrario, puede ignorarlo.

Este valor se puede encontrar en el panel de control de su servicio de CAPTCHA.

Véase también:
- [Cloudflare Dashboard](https://dash.cloudflare.com/)

##### «turnstile_secret» `[string]`
- Si desea usar Cloudflare Turnstile con CIDRAM, deberá ingresar un valor aquí. De lo contrario, puede ignorarlo.

Este valor se puede encontrar en el panel de control de su servicio de CAPTCHA.

Véase también:
- [Cloudflare Dashboard](https://dash.cloudflare.com/)

##### «expiry» `[float]`
- Número de horas para recordar instancias de CAPTCHA. Predefinido = 720 (1 mes).

##### «signature_limit» `[int]`
- Número máximo de firmas permitidas antes de que se retire la oferta de CAPTCHA. Predefinido = 1.

##### «log» `[string]`
- ¿Registrar todos los intentos de CAPTCHA? En caso afirmativo, especifique el nombre que se utilizará para el archivo de registro. En caso contrario, deje esta variable en blanco.

Consejo útil: Puede adjuntar información de fecha/hora a los nombres de los archivos de registro utilizando marcadores de posición de formato de hora. Los marcadores de posición de formato de hora disponibles se muestran en <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a>.

#### «legal» (Categoría)
Configuración para requisitos legales.

##### «pseudonymise_ip_addresses» `[bool]`
- ¿Seudonimizar las direcciones IP al escribir en los archivos de registro? True = Sí [Predefinido]; False = No.

Véase también:
- [9.3.5 IP ADDRESS PSEUDONYMISATION](https://github.com/CIDRAM/Docs/blob/master/readme.en.md#935-ip-address-pseudonymisation)

##### «privacy_policy» `[string]`
- La dirección de una política de privacidad relevante que se mostrará en el pie de página de cualquier página generada. Especifique una URL, o déjelo en blanco para desactivarlo.

#### «template_data» (Categoría)
Configuración para plantillas y temas.

##### «theme» `[string]`
- El tema a utilizar para los eventos de bloqueo y las solicitudes de CAPTCHA.

```
theme
├─default ("Predefinido")
├─bluemetal ("Blue Metal")
├─fullmoon ("Full Moon")
├─moss ("Moss")
├─primer ("Primer")
├─primerdark ("Primer Dark")
├─rbi ("Red-Blue Inverted")
├─slate ("Slate")
└─…Otro
```

##### «theme_mode» `[string]`
- El modo para el tema a utilizar para los eventos de bloqueo y las solicitudes de CAPTCHA.

```
theme_mode
├─normal ("Normal")
└─inverted ("Invertido")
```

##### «magnification» `[float]`
- Ampliación de fuente. Predefinido = 1.

##### «css_url» `[string]`
- URL del archivo CSS para temas personalizados.

##### «block_event_title» `[string]`
- El título de la página que se mostrará para los eventos de bloqueo.

```
block_event_title
├─CIDRAM ("CIDRAM")
├─denied ("¡Acceso denegado!")
└─…Otro
```

##### «captcha_title» `[string]`
- El título de la página que se mostrará para las solicitudes de CAPTCHA.

```
captcha_title
├─CIDRAM ("CIDRAM")
└─…Otro
```

##### «custom_header» `[string]`
- Se inserta como HTML al principio de todas las páginas de "acceso denegado". Esto puede ser útil si desea incluir en todas ellas un logotipo del sitio web, un encabezado personalizado, scripts o similares.

##### «custom_footer» `[string]`
- Se inserta como HTML al final de todas las páginas de "acceso denegado". Esto puede ser útil si desea incluir en todas ellas un aviso legal, un enlace de contacto, información comercial o similares.

#### «rate_limiting» (Categoría)
Configuración para limitar la tasa de acceso (no recomendado para uso general).

Tenga en cuenta que, al igual que con todas las demás funciones de CIDRAM, la función de limitación de tasa de CIDRAM solo se puede aplicar a aquellas páginas y recursos a los que CIDRAM está conectado. Por lo general, eso significaría que los recursos que no sean PHP no estarían cubiertos, excepto cuando fueran atendidos explícitamente por recursos PHP conectados. Si puede usar un módulo de servidor, cPanel, o alguna otra herramienta de red para aplicar la limitación de tasa, sería mejor usar eso en lugar de la función de limitación de tasa de CIDRAM. También tenga en cuenta que un usuario decidido podría fácilmente eludir la limitación de tasa rotando su dirección IP o cambiando a un proveedor proxy o VPN que CIDRAM aún no conoce, y que la limitación de tasa puede ser muy frustrante para los usuarios legítimos. A veces puede ser necesario, pero rara vez es deseable.

##### «max_bandwidth» `[string]`
- La cantidad máxima de ancho de banda permitida dentro del período de asignación antes de habilitar los límites de tasa para solicitudes futuras. Un valor de 0 desactiva este tipo de limitación de tasa. Predefinido = 0KB.

##### «max_requests» `[int]`
- El número máximo de solicitudes permitido dentro del período de asignación antes de habilitar los límites de tasa para solicitudes futuras. Un valor de 0 desactiva este tipo de limitación de tasa. Predefinido = 0.

##### «precision_ipv4» `[int]`
- La precisión a utilizar cuando se monitorea el uso de IPv4. El valor refleja el tamaño del bloque CIDR. Establezca en 32 para obtener la mayor precisión. Predefinido = 32.

##### «precision_ipv6» `[int]`
- La precisión a utilizar cuando se monitorea el uso de IPv6. El valor refleja el tamaño del bloque CIDR. Establezca en 128 para obtener la mayor precisión. Predefinido = 128.

##### «allowance_period» `[string]`
- La duración para monitorear el uso. Predefinido = 0°0′0″.

##### «exceptions» `[string]`
- Excepciones (es decir, solicitudes que no deben limitarse). Relevante solo cuando la limitación de tasa está habilitada.

```
exceptions
├─Whitelisted ("Solicitudes en la lista blanca")
├─Verified ("Solicitudes verificadas de motores de búsqueda y redes sociales")
└─FE ("Solicitudes al front-end de CIDRAM")
```

##### «segregate» `[bool]`
- ¿Deberían segregarse o compartirse las cuotas para diferentes dominios y hosts? True = Las cuotas serán segregadas. False = Las cuotas serán compartidas [Predefinido].

#### «supplementary_cache_options» (Categoría)
Opciones de caché suplementarias. Nota: Cambiar estos valores puede provocar el cierre de sesiones.

##### «prefix» `[string]`
- El valor especificado aquí se antepondrá a las claves de todas las entradas de la caché. Predefinido = "CIDRAM_". Cuando existen varias instalaciones en el mismo servidor, esto puede ser útil para mantener sus cachés separados entre sí.

##### «enable_apcu» `[bool]`
- Especifica si se intenta utilizar APCu para el almacenamiento en caché. Predefinido = True.

##### «enable_memcached» `[bool]`
- Especifica si se intenta utilizar Memcached para el almacenamiento en caché. Predefinido = False.

##### «enable_redis» `[bool]`
- Especifica si se intenta utilizar Redis para el almacenamiento en caché. Predefinido = False.

##### «enable_pdo» `[bool]`
- Especifica si se intenta utilizar PDO para el almacenamiento en caché. Predefinido = False.

##### «memcached_host» `[string]`
- Valor del host de Memcached. Predefinido = localhost.

##### «memcached_port» `[int]`
- Valor del puerto de Memcached. Predefinido = "11211".

##### «redis_host» `[string]`
- Valor del host de Redis. Predefinido = localhost.

##### «redis_port» `[int]`
- Valor del puerto de Redis. Predefinido = "6379".

##### «redis_timeout» `[float]`
- Valor del tiempo de espera de Redis. Predefinido = "2.5".

##### «redis_database_number» `[int]`
- Número de base de datos de Redis. Predefinido = 0. Nota: No se pueden utilizar valores distintos de 0 con Redis Cluster.

##### «pdo_dsn» `[string]`
- Valor del DSN de PDO. Predefinido = "mysql:dbname=cidram;host=localhost;port=3306".

__FAQ.__ *<a href="https://github.com/CIDRAM/Docs/blob/master/readme.es.md#user-content-HOW_TO_USE_PDO" hreflang="es-ES">¿Qué es un «PDO DSN»? ¿Cómo puedo usar PDO con CIDRAM?</a>*

##### «pdo_username» `[string]`
- Nombre de usuario de PDO.

##### «pdo_password» `[string]`
- Contraseña de PDO.

#### «bypasses» (Categoría)
La configuración de los bypasses de firmas estándar.

##### «used» `[string]`
- ¿Qué bypasses se deben utilizar?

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


### 6. <a name="SECTION6"></a>FORMATO DE FIRMAS

#### 6.0 LOS FUNDAMENTOS (PARA ARCHIVOS DE FIRMA)

Todas las firmas IPv4 siguen el formato: `xxx.xxx.xxx.xxx/yy [Function] [Param]`.
- `xxx.xxx.xxx.xxx` representa el comienzo del bloque CIDR (los octetos de la dirección IP inicial del bloque).
- `yy` representa el tamaño del bloque CIDR [1-32].
- `[Function]` indica al script qué hacer con la firma (cómo debe tratarse la firma).
- `[Param]` representa cualquier información adicional que pueda necesitar `[Function]`.

Todas las firmas IPv6 siguen el formato: `xxxx:xxxx:xxxx:xxxx::xxxx/yy [Function] [Param]`.
- `xxxx:xxxx:xxxx:xxxx::xxxx` representa el comienzo del bloque CIDR (los octetos de la dirección IP inicial del bloque). Se aceptan tanto la notación completa como la abreviada (y cada una DEBE seguir las normas apropiadas y pertinentes de la notación IPv6, pero con una excepción: una dirección IPv6 no puede comenzar con una abreviatura cuando se utiliza en una firma para este script, debido a la forma en que el script reconstruye los CIDR; por ejemplo, `::1/128` debe expresarse, cuando se utiliza en una firma, como `0::1/128`, y `::0/128` como `0::/128`).
- `yy` representa el tamaño del bloque CIDR [1-128].
- `[Function]` indica al script qué hacer con la firma (cómo debe tratarse la firma).
- `[Param]` representa cualquier información adicional que pueda necesitar `[Function]`.

Los archivos de firmas para CIDRAM DEBERÍAN utilizar saltos de línea de estilo Unix (`%0A`, o `\n`). Se PUEDEN usar otros tipos o estilos de saltos de línea (por ejemplo, los saltos de línea de Windows `%0D%0A` o `\r\n`, o los de Mac `%0D` o `\r`, etc.), pero NO se prefieren. El script normalizará los saltos de línea que no sean de estilo Unix a saltos de línea de estilo Unix.

Se requiere una notación CIDR precisa y correcta; de lo contrario, el script no reconocerá las firmas. Además, todas las firmas de este script DEBEN comenzar con una dirección IP cuyo número IP se pueda dividir de manera uniforme por la división del bloque representada por el tamaño de su bloque CIDR (por ejemplo, si desea bloquear todas las IP de `10.128.0.0` a `11.127.255.255`, el script NO reconocería `10.128.0.0/8`, pero SÍ reconocería `10.128.0.0/9` y `11.0.0.0/9` utilizados juntos).

Todo lo que figure en los archivos de firmas y que el script no reconozca como firma ni como sintaxis relacionada con firmas se IGNORARÁ; por lo tanto, puede poner sin riesgo cualquier dato que desee en los archivos de firmas sin romperlos ni romper el script. Los comentarios son aceptables en los archivos de firmas y no requieren un formato especial. Se prefieren los comentarios con almohadilla al estilo de Shell, pero no es obligatorio; funcionalmente, no supone ninguna diferencia para el script que elija o no utilizar almohadillas al estilo de Shell para los comentarios, pero hacerlo ayuda a los IDE y a los editores de texto sin formato a resaltar correctamente las diversas partes de los archivos de firmas (y, por tanto, puede servir como ayuda visual durante la edición).

Los valores posibles de `[Function]` son los siguientes:
- Run
- Whitelist
- Greylist
- Deny

Si se utiliza "Run", cuando se activa la firma, el script intentará ejecutar (mediante una instrucción `require_once`) un script PHP externo, especificado por el valor de `[Param]` (el directorio de trabajo debe ser el directorio "/vault/" del script).

Ejemplo: `127.0.0.0/8 Run example.php`

Esto puede ser útil si desea ejecutar código PHP específico para determinadas direcciones IP y/o CIDR.

Si se utiliza "Whitelist", cuando se activa la firma, el script restablecerá todas las detecciones (si ha habido alguna) y detendrá la función de prueba. `[Param]` se ignora. Esta función equivale a incluir en una lista blanca una IP o un CIDR concretos, evitando que se detecten.

Ejemplo: `127.0.0.1/32 Whitelist`

Si se utiliza "Greylist", cuando se activa la firma, el script restablecerá todas las detecciones (si ha habido alguna) y pasará al siguiente archivo de firmas para continuar su procesamiento. `[Param]` se ignora.

Ejemplo: `127.0.0.1/32 Greylist`

Si se utiliza "Deny", cuando se activa la firma, suponiendo que no se haya activado ninguna firma de lista blanca para la dirección IP y/o el CIDR dados, se denegará el acceso a la página protegida. "Deny" es lo que debe utilizar para bloquear efectivamente una dirección IP y/o un CIDR. Cuando se activan firmas que utilizan "Deny", el script genera su página de "Acceso Denegado" y se cancela la solicitud a la página protegida.

El valor de `[Param]` aceptado por "Deny" se mostrará en la página de "Acceso Denegado" y se presentará al cliente/usuario como la razón indicada por la que se le deniega el acceso a la página solicitada. Puede ser una frase corta y sencilla que explique por qué ha decidido bloquearlo (cualquier cosa debería bastar, incluso un simple "No se permite el acceso a este sitio"), o una de un pequeño conjunto de palabras abreviadas que proporciona el script y que, si se utiliza, el script sustituirá por una explicación preparada de antemano de por qué se ha bloqueado al cliente/usuario.

Las explicaciones preparadas de antemano admiten L10N y el script puede traducirlas según el idioma que se especifique en la directiva `lang` de la configuración del script. Además, puede indicar al script que ignore las firmas "Deny" según el valor de su `[Param]` (si se utilizan estas palabras abreviadas) mediante las directivas especificadas por la configuración del script (cada palabra abreviada tiene una directiva correspondiente, ya sea para procesar las firmas correspondientes o para ignorarlas). Sin embargo, los valores de `[Param]` que no utilicen estas palabras abreviadas no admiten L10N y, por lo tanto, el script NO los traducirá; además, no se pueden controlar directamente mediante la configuración del script.

Las palabras abreviadas disponibles son:
- Attacks
- Bogon
- Cloud
- Generic
- Legal
- Malware
- Proxy
- Spam

#### 6.1 ETIQUETAS

##### 6.1.0 ETIQUETAS DE SECCIÓN

Si desea dividir sus firmas personalizadas en secciones individuales, puede identificar estas secciones individuales ante el script añadiendo una "etiqueta de sección" inmediatamente después de las firmas de cada sección, junto con el nombre de su sección de firmas (vea el ejemplo siguiente).

```
# Sección 1.
1.2.3.4/32 Deny Bogon
2.3.4.5/32 Deny Cloud
4.5.6.7/32 Deny Generic
5.6.7.8/32 Deny Spam
6.7.8.9/32 Deny Proxy
Tag: Sección 1
```

Para interrumpir las etiquetas de sección y asegurarse de que las etiquetas no se asignen incorrectamente a secciones de firmas anteriores en los archivos de firmas, simplemente asegúrese de que haya al menos dos saltos de línea consecutivos entre su etiqueta y la sección de firmas anterior. Las firmas sin etiquetar adoptarán por defecto "IPv4" o "IPv6" (según los tipos de firmas que se activen).

```
1.2.3.4/32 Deny Bogon
2.3.4.5/32 Deny Cloud

4.5.6.7/32 Deny Generic
5.6.7.8/32 Deny Spam
Tag: Sección 1
```

En el ejemplo anterior, `1.2.3.4/32` y `2.3.4.5/32` se etiquetarán como "IPv4", mientras que `4.5.6.7/32` y `5.6.7.8/32` se etiquetarán como "Sección 1".

La misma lógica se puede aplicar también para separar otros tipos de etiquetas.

En particular, las etiquetas de sección pueden ser muy útiles para la depuración cuando se producen falsos positivos, al proporcionar un medio fácil de determinar la fuente exacta del problema, y pueden ser muy útiles para filtrar entradas de archivos de registro cuando se visualizan archivos de registro a través de la página de registros del front-end (en la página de registros del front-end se puede hacer clic en los nombres de sección, y estos pueden usarse como criterio de filtrado). Si las etiquetas de sección se omiten para algunas firmas particulares, cuando estas firmas se desencadenan, CIDRAM utiliza el nombre del archivo de firma junto con el tipo de dirección IP bloqueada (IPv4 o IPv6) como alternativa, y por lo tanto, las etiquetas de sección son completamente opcionales. Sin embargo, pueden recomendarse en algunos casos, como cuando los archivos de firma tienen un nombre vago o cuando puede ser difícil identificar claramente la fuente de las firmas que causan el bloqueo de una solicitud.

##### 6.1.1 ETIQUETAS DE EXPIRACIÓN

Si desea que las firmas expiren después de cierto tiempo, de manera similar a las etiquetas de sección, puede utilizar una "etiqueta de expiración" para especificar cuándo dejarán de ser válidas las firmas. Las etiquetas de expiración utilizan el formato `AAAA.MM.DD` (vea el ejemplo siguiente).

```
# Sección 1.
1.2.3.4/32 Deny Generic
2.3.4.5/32 Deny Generic
Expires: 2016.12.31
```

Las firmas expiradas nunca se desencadenan.

##### 6.1.2 ETIQUETAS DE ORIGEN

Si desea especificar el país de origen para alguna firma particular, puede hacerlo usando una "etiqueta de origen". Una etiqueta de origen acepta un código "[ISO 3166-1 Alfa-2](https://es.wikipedia.org/wiki/ISO_3166-1)" correspondiente al país de origen para las firmas a las que se aplica. Estos códigos deben escribirse en mayúsculas (las minúsculas no se mostrarán correctamente). Cuando se utiliza una etiqueta de origen, se agrega a la entrada del campo de registro "Razón Bloqueado" para todas las solicitudes bloqueadas como resultado de las firmas a las que se aplica la etiqueta.

Si el componente opcional "flags CSS" está instalado, cuando se visualizan los archivos de registro a través de la página de registros del front-end, la información adjunta por las etiquetas de origen se reemplaza por la bandera del país correspondiente a esa información. Esta información, ya sea en su forma original o como bandera de país, se puede hacer clic, y cuando se hace clic en ella, filtrará las entradas de registro para mostrar otras de identificación similar (lo que permite, en la práctica, que quienes acceden a la página de registros filtren por país de origen).

Nota: Técnicamente, esto no es una forma de geolocalización, ya que no implica buscar ninguna información específica relacionada con las IP entrantes, sino que simplemente permite indicar explícitamente un país de origen para cualquier solicitud bloqueada por firmas específicas. Se permiten varias etiquetas de origen dentro de la misma sección de firmas.

Ejemplo hipotético:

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

Todas las etiquetas se pueden usar en conjunto, y todas son opcionales (vea el ejemplo siguiente).

```
# Sección Ejemplo.
1.2.3.4/32 Deny Generic
Origin: US
Tag: Sección Ejemplo
Expires: 2016.12.31
```

##### 6.1.3 ETIQUETAS DE DEFERENCIA

Cuando se instalan y usan activamente grandes cantidades de archivos de firmas, las instalaciones pueden volverse bastante complejas y es posible que haya algunas firmas que se superpongan. En estos casos, para evitar que se desencadenen varias firmas superpuestas durante los eventos de bloqueo, las etiquetas de deferencia se pueden usar para diferir secciones de firmas específicas en los casos en que se instale y utilice activamente algún otro archivo de firmas específico. Esto puede ser útil en casos en que algunas firmas se actualicen con mayor frecuencia que otras, con el fin de diferir las firmas actualizadas menos frecuentemente a favor de las firmas actualizadas con mayor frecuencia.

Las etiquetas de deferencia se usan de manera similar a otros tipos de etiquetas. El valor de la etiqueta debe coincidir con el nombre de un archivo de firmas instalado y utilizado activamente, al que se diferirá.

Ejemplo:

```
1.2.3.4/32 Deny Generic
Origin: AA
2.3.4.5/32 Deny Generic
Origin: BB
Defers to: preferred_signatures.dat
```

##### 6.1.4 ETIQUETAS DE PERFIL

Las etiquetas de perfil proporcionan un medio para mostrar información adicional en la página de prueba de IP y pueden ser aprovechadas por módulos y reglas auxiliares para un comportamiento más complejo y una toma de decisiones más precisa.

Las etiquetas de perfil se utilizan de manera similar a otros tipos de etiquetas. Los valores de las etiquetas de perfil se pueden utilizar como condición para módulos y reglas auxiliares. Las etiquetas de perfil pueden proporcionar varios valores separándolos con un punto y coma. El usuario final nunca ve los valores de las etiquetas de perfil.

Ejemplo:

```
1.2.3.4/32 Deny Generic
2.3.4.5/32 Deny Generic
Profile: Example;Just some generic stuff;Foo;Bar
Origin: BB
```

##### 6.1.5 INTERVALOS DE FECHAS PARA FIRMAS INDIVIDUALES

Las etiquetas de expiración se aplican a una sección de firmas completa. Para limitar una única firma a un intervalo de fechas, añada `from`, `until` o ambos al final de la línea de la firma.

```
# Activa desde el comienzo del 1 de enero de 2027.
1.2.3.4/32 Deny Generic from 2027.01.01

# Activa hasta el comienzo del 1 de febrero de 2027.
2.3.4.5/32 Deny Generic until 2027.02.01

# Activa solo durante enero de 2027.
4.5.6.7/32 Deny Generic from 2027.01.01 until 2027.02.01
```

- Las fechas deben usar el formato `AAAA.MM.DD` o `AAAA-MM-DD`.
- Una firma pasa a estar activa a las 00:00 de su fecha `from` y deja de estarlo a las 00:00 de su fecha `until` (la propia fecha `until` no está incluida). La zona horaria se establece mediante la directiva de configuración `general➡timezone`.
- Al usar ambas, `from` debe escribirse antes que `until`. En el orden inverso, `until` no se reconoce como límite de fecha y sigue formando parte del valor de `[Param]`.
- A partir de CIDRAM v4.2.4, los límites de fecha funcionan con o sin un valor `[Param]` (p. ej., `1.2.3.4/32 Whitelist until 2027.02.01`). En versiones anteriores se ignoran en las firmas sin un valor `[Param]`, por lo que una firma `Whitelist` o `Greylist` con fecha siempre está activa. Para esas versiones, añada cualquier palabra como valor de `[Param]` (p. ej., `1.2.3.4/32 Whitelist Temporary until 2027.02.01`).

Las reglas auxiliares también admiten límites de fecha (consulte [fechas de inicio y de expiración de las reglas auxiliares](#user-content-AUX_DATES)).

#### 6.2 YAML

##### 6.2.0 LOS FUNDAMENTOS DE YAML

Se puede utilizar una forma simplificada de marcado YAML en los archivos de firmas con el fin de definir comportamientos y configuraciones específicos para secciones de firmas individuales. Esto puede ser útil si desea que el valor de sus directivas de configuración difiera según las firmas y secciones de firmas individuales (por ejemplo, si desea proporcionar una dirección de correo electrónico para los tickets de soporte a cualquier usuario bloqueado por una firma concreta, pero no para los usuarios bloqueados por cualquier otra firma; si desea que algunas firmas específicas desencadenen una redirección de página; si desea marcar una sección de firmas para su uso con hCaptcha; si desea registrar los intentos de acceso bloqueados en archivos separados según las firmas y/o secciones de firmas individuales).

El uso del marcado YAML en los archivos de firmas es totalmente opcional (es decir, puede utilizarlo si lo desea, pero no está obligado a hacerlo), y puede aprovechar la mayoría (pero no todas) de las directivas de configuración.

Nota: La implementación del marcado YAML en CIDRAM es muy simple y limitada; está pensada para cumplir los requisitos específicos de CIDRAM de una manera que resulte familiar a quien conozca el marcado YAML, pero no sigue ni cumple las especificaciones oficiales (y por lo tanto no se comportará igual que implementaciones más completas de otros lugares, y puede no ser apropiada para otros proyectos).

En CIDRAM, los segmentos de marcado YAML se identifican ante el script mediante tres guiones ("---") y terminan junto con las secciones de firmas que acompañan, mediante dobles saltos de línea. Un segmento típico de marcado YAML dentro de una sección de firmas consta de tres guiones en una línea inmediatamente después de la lista de CIDR y de las etiquetas, seguidos de una lista bidimensional de pares clave-valor (primera dimensión, categorías de directivas de configuración; segunda dimensión, directivas de configuración) con las directivas de configuración que deben modificarse (y sus valores) siempre que se desencadene una firma dentro de esa sección de firmas (vea los ejemplos siguientes).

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

#### 6.3 AUXILIAR

##### 6.3.0 IGNORANDO LAS SECCIONES DE FIRMA

Si desea que CIDRAM ignore por completo algunas secciones específicas dentro de cualquiera de los archivos de firmas, puede utilizar el archivo `ignore.dat` para especificar qué secciones ignorar. En una línea nueva, escriba `Ignore`, seguido de un espacio, seguido del nombre de la sección que desea que CIDRAM ignore (vea el ejemplo siguiente).

```
Ignore Sección 1
```

Esto también se puede lograr utilizando la interfaz proporcionada por la página de "lista de secciones" del front-end de CIDRAM.

##### 6.3.1 REGLAS AUXILIARES

Si considera demasiado complicado escribir sus propios archivos de firmas o módulos personalizados, una alternativa más sencilla puede ser utilizar la interfaz proporcionada por la página de "reglas auxiliares" del front-end de CIDRAM. Al seleccionar las opciones apropiadas y especificar detalles sobre tipos específicos de solicitudes, puede indicar a CIDRAM cómo responder a esas solicitudes. Las "reglas auxiliares" se ejecutan después de que todos los archivos de firmas y módulos ya hayan terminado de ejecutarse.

###### 6.3.1.1 CONDICIONES DE LAS REGLAS AUXILIARES

Cada regla auxiliar puede comprobar valores de una solicitud, como su dirección IP, agente de usuario, URI, número de firmas o motivo del bloqueo. Para cada condición, elija un método de coincidencia e introduzca uno o más valores. Una condición también se puede invertir eligiendo su opción "no es igual" (≠) en lugar de su opción "es igual" (=) (con otros métodos de coincidencia, estas pueden mostrarse como ≇ y ≅, o como ≉ y ≈). En los datos de las reglas auxiliares, estas se enumeran bajo `But not if matches` y `If matches`, respectivamente.

Los métodos de coincidencia disponibles son:

- **Comparación directa de cadenas** compara directamente el valor de la condición con el valor proporcionado. También se admiten comparaciones numéricas cuando el valor proporcionado empieza por `>`, `>=`, `<` o `<=` seguido de un número. Algunos ejemplos son `>1000`, `>=100`, `<10` y `<=1`. Las comparaciones directas y numéricas son útiles para valores como `SignatureCount` e `Infractions`.
- **Comodines al estilo de Windows** usan `*` para coincidir con cero o más caracteres. Por ejemplo, `Mozilla*Firefox*` coincide con las cadenas de agente de usuario que contienen tanto el identificador Mozilla como el identificador Firefox. La coincidencia distingue entre mayúsculas y minúsculas y se aplica al valor completo. Este método no usa `?` ni otros caracteres comodín.
- **Expresiones regulares** usan patrones PHP/PCRE. El patrón debe incluir delimitadores y puede incluir modificadores, por ejemplo `/^Cloud service.*$/i`. Los grupos de captura se pueden usar en el nombre de la regla o en el motivo detallado del bloqueo mediante referencias inversas como `\1`.
- **Detectar automáticamente** detecta la sintaxis de expresión regular cuando el valor proporcionado tiene la forma de un patrón delimitado válido. De lo contrario, usa comodines al estilo de Windows si el valor contiene `*`, o comparación directa/numérica si no lo contiene. Use este método cuando es probable que los valores de una regla requieran formatos distintos, o seleccione un método de forma explícita cuando sea importante una coincidencia predecible y sin ambigüedades.

Los campos de coincidencia usan **Motivo del bloqueo** y **Motivo del bloqueo (detallado)** para distintos tipos de información:

- **Motivo del bloqueo** es el motivo breve y acumulativo que se registra en los registros. Puede incluir el nombre breve del motivo, datos del origen o del proveedor y datos de ubicación de las firmas. Por ejemplo: `Cloud service ("UK-2 Limited", L19762:F0, [AE])`.
- **Motivo del bloqueo (detallado)** es el mensaje más largo destinado a explicar el bloqueo al usuario. Puede contener texto o HTML y puede variar de un idioma o una firma a otro.

Por ejemplo, para que coincida el prefijo `Cloud service` del motivo detallado, elija **Comodines al estilo de Windows** e introduzca `Cloud service*`. Para que coincida el motivo breve solo por texto exacto, elija **Comparación directa de cadenas** e introduzca el motivo breve completo sin el `!` final, porque la interfaz puede añadir esa puntuación fuera del valor almacenado del campo.

La lógica de coincidencia determina si se activa una regla:

- **Cualquiera** (`Any`) activa la regla cuando coincide al menos una condición de `If matches`. Las condiciones de `But not if matches` excluyen la regla.
- **Todas** (`All`) requiere que coincida cada condición de `If matches` y que no coincida ninguna condición de `But not if matches`.

Una regla sin condiciones `If matches` y solo con condiciones `But not if matches` también puede funcionar como regla de exclusión con la lógica **Todas**: se activa si no coincide ninguna de las condiciones excluidas.

Por ejemplo, estos datos de regla auxiliar coinciden con una solicitud con un número elevado de firmas procedente de un perfil no estricto, y la bloquean:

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

La regla combina una condición de perfil y una condición numérica `>=3` sobre el número de firmas. Como usa la lógica **Todas**, deben coincidir ambas condiciones.

###### 6.3.1.2 <a name="AUX_DATES"></a>FECHAS DE INICIO Y DE EXPIRACIÓN DE LAS REGLAS AUXILIARES

A una regla auxiliar se le puede asignar opcionalmente una fecha de inicio, una fecha de expiración o ambas. En la página de reglas auxiliares, son los campos que indican cuándo debe comenzar la regla y cuándo debe expirar. En los datos de las reglas auxiliares, se llaman `From` y `Expiry`:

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

Al igual que con los límites de fecha de las firmas, el formato es `AAAA.MM.DD` o `AAAA-MM-DD`, y la regla está activa desde el comienzo de la fecha `From` hasta el comienzo de la fecha `Expiry`.

*`Method` establece el método de coincidencia: `RegEx` para expresiones regulares, `WinEx` para comodines al estilo de Windows o `Auto` para detectarlo automáticamente. Si se omite, se usa la comparación directa de cadenas.*

###### 6.3.1.3 GRUPOS DE CAPTURA Y REFERENCIAS INVERSAS

El texto capturado por una expresión regular se puede insertar en el nombre de la regla (que pasa a ser el motivo breve) y en el motivo detallado del bloqueo. Use `\1` para el primer grupo de captura, `\2` para el segundo, y así sucesivamente.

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

Para una solicitud con el agente de usuario `Mozilla EvilBot/2.1`, el motivo breve es `Unwanted agent EvilBot` y el motivo detallado es `Requests from EvilBot (version 2.1) aren't permitted.`.

La condición que proporciona el texto capturado depende de la lógica de coincidencia:

- **Cualquiera** (`Any`): la primera condición que coincide proporciona el texto capturado.
- **Todas** (`All`): solo la condición evaluada en último lugar proporciona el texto capturado. CIDRAM evalúa las condiciones en su propio orden fijo, no en el orden en que están escritas en la regla (p. ej., la consulta se evalúa antes que el referente, que se evalúa antes que el agente de usuario). Si la condición evaluada en último lugar no es una expresión regular con grupos de captura, las referencias inversas quedan sin sustituir.

El texto capturado procede de la solicitud y, por lo tanto, puede ser elegido por quien la envía. A partir de CIDRAM v4.2.4, los caracteres especiales de HTML del texto capturado se escapan (por lo que pueden aparecer como entidades, como `&lt;`, en los registros). Las versiones anteriores insertan el texto capturado tal cual, incluso en la página que se muestra a los usuarios bloqueados. En cualquier caso, es mejor restringir los grupos de captura a los caracteres que espera (como `[0-9.]+`), en lugar de capturar cualquier cosa (como `.+`).

###### 6.3.1.4 <a name="AUX_EMAIL"></a>NOTIFICACIONES POR CORREO ELECTRÓNICO

Una regla auxiliar puede enviarle un correo electrónico cuando se activa.

1. Instale el componente PHPMailer mediante la página de actualizaciones del front-end y complete sus directivas de configuración.
2. Complete tanto `general➡email_notification_address` como `general➡email_notification_name`. No se genera ninguna notificación si alguna de las dos está vacía.
3. En la página de reglas auxiliares, habilite para la regla la opción **Envíe una notificación de desencadenamiento a la dirección de notificación por correo electrónico configurada**. En los datos de las reglas auxiliares, esto es `Email: true`.
4. Mantenga habilitada la etapa **Procesar la cola de notificaciones de desencadenamiento por correo electrónico** en `general➡stages`.

La directiva `general➡email_notification_when` controla cuándo se envían las notificaciones:

Valor | Comportamiento
:--|:--
`Immediately` | Se envía un correo electrónico por cada solicitud que desencadena una notificación.
`After24Hours` | Las notificaciones se ponen en cola y se envían agrupadas con la primera solicitud procesada al menos 24 horas después del envío anterior.
`ManuallyOnly` | Las notificaciones se mantienen en cola hasta que se desencadenan manualmente.

*Advertencia: `Immediately` no tiene límite de frecuencia. Una regla que coincide con frecuencia puede generar un volumen muy grande de correos electrónicos. Úselo solo para reglas que se espera que coincidan raramente.*

Cada notificación incluye detalles de la solicitud, entre ellos su dirección IP completa, incluso cuando la seudonimización de direcciones IP está habilitada.

**Desencadenar manualmente las notificaciones en cola.** Las notificaciones en cola también se pueden enviar desde su propio script PHP, por ejemplo, mediante cron. Esto funciona tanto con `After24Hours` como con `ManuallyOnly`.

```PHP
<?php
require_once '/path/to/the/vault/directory/loader.php';
$CIDRAM = new \CIDRAM\CIDRAM\Core();
$CIDRAM->initialiseCache();
$CIDRAM->manuallyTrigger();
```

Antes de CIDRAM v4.2.4, `initialiseCache` debe llamarse antes que `manuallyTrigger` (las versiones posteriores lo hacen automáticamente). Si su archivo de configuración o de caché no está en su ubicación predeterminada (por ejemplo, al usar un archivo de configuración independiente para cada dominio), pase sus rutas al constructor: `new \CIDRAM\CIDRAM\Core($ConfigurationPath, $CachePath)`.

Con `ManuallyOnly`, la cola se descarta si pasan siete días sin que se añada una nueva notificación, por lo que debe programar la ejecución del script con más frecuencia que eso (p. ej., a diario):

```
0 6 * * * php /path/to/your/send-notifications.php
```

###### 6.3.1.5 WEBHOOKS

Un webhook es una URL a la que CIDRAM envía datos cuando se activa una regla, y que puede usarse para notificar el evento a otro software. En la página de reglas auxiliares, use **Añadir webhook**. En los datos de las reglas auxiliares:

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

- CIDRAM envía una solicitud `POST` que contiene información sobre la solicitud, como `ID`, `DateTime`, `IPAddr`, `UA`, `rURI`, `SignatureCount` y `WhyReason`.
- Los marcadores de posición como `{IPAddr}` o `{UA}` de la URL se sustituyen por los valores correspondientes (codificados para URL).
- Los webhooks se aplican independientemente de si la solicitud está bloqueada o no.
- La etapa **Ejecutar webhooks** debe estar habilitada en `general➡stages` (lo está de forma predeterminada).
- Los webhooks se llaman mientras se procesa la solicitud del visitante, por lo que un punto de conexión lento retrasa la respuesta. El límite de tiempo predeterminado lo establece `general➡default_timeout`.
- Los datos enviados incluyen la dirección IP completa del visitante, incluso cuando la seudonimización de direcciones IP está habilitada. Envíelos solo a puntos de conexión en los que confíe, preferiblemente mediante HTTPS, y tenga en cuenta sus obligaciones en materia de privacidad.

Las secciones de firmas también pueden definir un webhook, mediante [YAML](#user-content-SECTION6):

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

`Params` añade campos adicionales a los datos enviados, y los marcadores de posición de sus valores se sustituyen por los valores correspondientes. Requiere CIDRAM v4.2.4 o posterior (en versiones anteriores, usarlo provoca un error fatal).

##### 6.3.2 GUARDAR Y ACTIVAR ARCHIVOS DE FIRMA PERSONALIZADOS

Para CIDRAM v2 y anteriores, en la vault encontrará dos archivos: `ipv4_custom.dat.RenameMe` y `ipv6_custom.dat.RenameMe`. Puede guardar firmas personalizadas en esos archivos o, si lo prefiere, puede crear archivos nuevos para sus firmas personalizadas y nombrarlos como desee. Para CIDRAM v2 y anteriores, los archivos de firmas personalizados deben guardarse en la raíz del directorio de la vault.

Para CIDRAM v3 y posteriores, no hay archivos proporcionados previamente para firmas personalizadas, pero puede crear archivos nuevos para sus firmas personalizadas y nombrarlos como desee. Para CIDRAM v3 y posteriores, los archivos de firmas personalizados deben guardarse en el directorio "signatures" preparado de su instalación de CIDRAM.

Para "activar" los archivos de firmas personalizados, estos deben estar indicados en las directivas de configuración "ipv4" o "ipv6" de su archivo de configuración (dependiendo de si los archivos de firmas personalizados están destinados a firmas IPv4 o IPv6).

Para CIDRAM v2 y anteriores, "ipv4" e "ipv6" se encuentran en la categoría de configuración "signatures".

Para CIDRAM v3 y posteriores, "ipv4" e "ipv6" se encuentran en la categoría de configuración "components".

#### 6.4 <a name="MODULE_BASICS"></a>LOS FUNDAMENTOS (PARA MÓDULOS)

Los módulos se pueden usar para ampliar la funcionalidad de CIDRAM, realizar tareas adicionales o procesar lógica adicional.

Debido a que los módulos se escriben como archivos PHP, si está suficientemente familiarizado con la base de código de CIDRAM, puede estructurar los módulos como desee y escribir las firmas de sus módulos como quiera (dentro de lo que PHP permite).

*Nota: Si no se siente cómodo trabajando con código PHP, no se recomienda escribir sus propios módulos.*

CIDRAM brinda cierta funcionalidad que los módulos pueden usar, lo que simplifica la escritura de sus propios módulos. La información sobre esta funcionalidad se describe a continuación.

#### 6.5 FUNCIONALIDAD DEL MÓDULO

##### 6.5.0 "$this->trigger"

Las firmas de los módulos generalmente se escriben con `$this->trigger`. En la mayoría de los casos, este método será más importante que cualquier otra cosa para escribir módulos.

`$this->trigger` acepta 4 parámetros: `$Condition`, `$ReasonShort`, `$ReasonLong` (opcional), y `$DefineOptions` (opcional).

La veracidad de `$Condition` se evalúa y, si es true (verdadero), la firma se "desencadena". Si es false (falso), la firma *no* se "desencadena". `$Condition` generalmente contiene código PHP para evaluar una condición que debe causar el bloqueo de una solicitud.

`$ReasonShort` se cita en el campo "Motivo del bloqueo" cuando la firma se "desencadena".

`$ReasonLong` es un mensaje opcional que se mostrará al usuario/cliente cuando esté bloqueado, para explicar por qué se le ha bloqueado. Si se omite, se utiliza de forma predeterminada el mensaje estándar "¡Acceso Denegado!".

`$DefineOptions` es un array opcional que contiene pares clave/valor y se utiliza para definir opciones de configuración específicas para la instancia de la solicitud. Las opciones de configuración se aplicarán cuando la firma se "desencadena".

`$this->trigger` devuelve true (verdadero) cuando la firma se "desencadena" y false (falso) cuando no.

##### 6.5.1 "$this->bypass"

Los bypass de firmas generalmente se escriben con `$this->bypass`.

`$this->bypass` acepta 3 parámetros: `$Condition`, `$ReasonShort`, y `$DefineOptions` (opcional).

La veracidad de `$Condition` se evalúa y, si es true (verdadero), el bypass se "desencadena". Si es false (falso), el bypass *no* se "desencadena". `$Condition` generalmente contiene código PHP para evaluar una condición que *no* debe causar el bloqueo de una solicitud.

`$ReasonShort` se cita en el campo "Motivo del bloqueo" cuando el bypass se "desencadena".

`$DefineOptions` es un array opcional que contiene pares clave/valor y se utiliza para definir opciones de configuración específicas para la instancia de la solicitud. Las opciones de configuración se aplicarán cuando el bypass se "desencadena".

`$this->bypass` devuelve true (verdadero) cuando el bypass se "desencadena" y false (falso) cuando no.

##### 6.5.2 "$this->dnsReverse"

Esto se puede usar para obtener el nombre de host de una dirección IP. Si desea crear un módulo para bloquear nombres de host, este método podría ser útil.

Ejemplo:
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

#### 6.6 VARIABLES DE MÓDULO

Los módulos se ejecutan dentro de su propio alcance y cualquier variable definida por un módulo no será accesible para otros módulos ni para el script principal, a menos que se almacene en el array `$CIDRAM` (todo lo demás se descarta cuando finaliza la ejecución del módulo).

A continuación se enumeran algunas variables comunes que pueden ser útiles para su módulo:

Variable | Descripción
----|----
`$this->BlockInfo['DateTime']` | La fecha y hora actual.
`$this->BlockInfo['IPAddr']` | Dirección IP para la solicitud actual.
`$this->BlockInfo['IPAddrResolved']` | Si la dirección IP de la solicitud actual es una dirección 6to4, Teredo, o ISATAP, esa dirección se resuelve en su equivalente IPv4. En caso contrario, se indicará la dirección IP de la solicitud actual.
`$this->BlockInfo['ScriptIdent']` | Versión de CIDRAM.
`$this->BlockInfo['Query']` | La consulta para la solicitud actual.
`$this->BlockInfo['Referrer']` | El referente para la solicitud actual (si existe).
`$this->BlockInfo['UA']` | El agente de usuario (user agent) para la solicitud actual.
`$this->BlockInfo['UALC']` | El agente de usuario (user agent) para la solicitud actual (en minúsculas).
`$this->BlockInfo['ReasonMessage']` | El mensaje que se mostrará al usuario/cliente para la solicitud actual si está bloqueado.
`$this->BlockInfo['SignatureCount']` | El número de firmas desencadenadas para la solicitud actual.
`$this->BlockInfo['Signatures']` | Información de referencia para cualquier firma desencadenada para la solicitud actual.
`$this->BlockInfo['WhyReason']` | Información de referencia para cualquier firma desencadenada para la solicitud actual.
`$this->BlockInfo['Request_Method']` | El método de solicitud de la solicitud actual.
`$this->BlockInfo['Protocol']` | El protocolo de la solicitud actual.

#### 6.7 <a name="REPORTING"></a>INFORMES

Los módulos pueden informar sobre direcciones IP y pueden registrar "gestores de informes" para decidir qué ocurre con esos informes (p. ej., enviarlos a un servicio externo).

##### 6.7.0 ENVIAR UN INFORME

`$this->Reporter->report` acepta 3 parámetros: `$Categories` (un entero o una matriz de enteros), `$Comments` (una cadena o una matriz de cadenas) y `$IP` (la dirección IP sobre la que se informa). Los números de categoría siguen las [categorías de informe de AbuseIPDB](https://www.abuseipdb.com/categories).

Los informes sobre la misma dirección IP se combinan durante una solicitud.

##### 6.7.1 REGISTRAR UN GESTOR DE INFORMES

`$this->Reporter->addHandler` acepta un elemento invocable (callable), que recibe 2 parámetros:

- `array $Report`, que contiene `Categories` (una matriz de números de categoría), `Comments` (una única cadena que empieza por `Automated report` y la fecha y la hora) e `IP`.
- `string $DateTime`, la hora del informe en formato ISO 8601.

Este módulo de ejemplo bloquea las solicitudes de un archivo concreto, informa sobre ellas y escribe cada informe en un archivo:

```PHP
<?php
$this->Reporter->addHandler(function (array $Report, string $DateTime) {
    \file_put_contents($this->Vault . 'my-reports.log', $Report['IP'] . ' ' . $Report['Comments'] . "\n", \FILE_APPEND);
});

if ($this->trigger(\strpos($this->BlockInfo['rURI'], '/secret.sql') !== false, 'Probe')) {
    $this->Reporter->report([15, 21], ['Probe for SQL dumps detected.'], $this->BlockInfo['IPAddr']);
}
```

##### 6.7.2 CUÁNDO SE LLAMA A LOS GESTORES

Los gestores se llaman una vez por cada dirección IP sobre la que se informa, después de que los módulos y las reglas auxiliares hayan terminado de ejecutarse. Tenga en cuenta lo siguiente:

- Un informe solo se pasa a los gestores si tiene al menos una categoría y al menos un comentario.
- No se llama a ningún gestor para las solicitudes en lista blanca, cuando una regla auxiliar suprime los informes o cuando la etapa **Ejecutar informes** está deshabilitada.
- Cuando no hay ningún gestor registrado, los informes no se envían a ninguna parte. Si `logging➡report_log` está definido, los informes con comentarios se siguen registrando (marcados como fallidos).

#### 6.8 <a name="READING_IP_TRACKING"></a>LEER DATOS DE RASTREO DE IP DESDE OTRO CÓDIGO PHP

Otro código PHP puede leer los datos de rastreo de IP de CIDRAM a través de su caché (CIDRAM v4+):

```PHP
<?php
require_once '/path/to/the/vault/directory/loader.php';
$CIDRAM = new \CIDRAM\CIDRAM\Core();
$CIDRAM->initialiseCache();

// El número de infracciones de una dirección IP, o false si no se le está haciendo rastreo.
$Infractions = $CIDRAM->Cache->getEntry('Tracking-192.0.2.1');

// Todas las direcciones IP rastreadas.
$Entries = $CIDRAM->Cache->getAllEntriesWhere('~^Tracking-(?!.*-MinimumTime$)(.+)$~', '\1');
foreach ($Entries as $IPAddr => $Entry) {
    echo $IPAddr . ': ' . $Entry['Data'] . ' infractions, expires ' . date('c', $Entry['Time']) . "\n";
}
```

Una dirección IP queda prohibida cuando su número de infracciones alcanza `signatures➡infraction_limit`. Si su archivo de configuración o de caché no está en su ubicación predeterminada, pase sus rutas al constructor, tal como se describe para las [notificaciones por correo electrónico](#user-content-AUX_EMAIL).

---


### 7. <a name="SECTION7"></a>PROBLEMAS DE COMPATIBILIDAD CONOCIDOS

Se ha encontrado que los siguientes paquetes y productos son incompatibles con CIDRAM:
- __[Endurance Page Cache](https://github.com/CIDRAM/CIDRAM/issues/52)__
- __[Mix.com](https://github.com/CIDRAM/CIDRAM/issues/80)__

Los módulos se han puesto a disposición para garantizar que los siguientes paquetes y productos sean compatibles con CIDRAM:
- __[BunnyCDN](https://github.com/CIDRAM/CIDRAM/issues/56)__
- __[Quic cloud](https://wordpress.org/support/topic/quic-dot-cloud-requires-all-ips-allowed/)__

*Ver también: [Gráficos de Compatibilidad](https://maikuolan.github.io/Compatibility-Charts/).*

---


### 8. <a name="SECTION8"></a>PREGUNTAS MÁS FRECUENTES (FAQ)

- [¿Puede CIDRAM bloquear países enteros?](#user-content-BLOCK_ENTIRE_COUNTRIES)
- [¿Con qué frecuencia se actualizan las firmas?](#user-content-SIGNATURE_UPDATE_FREQUENCY)
- [¡He encontrado un problema mientras uso CIDRAM y no sé qué hacer al respecto! ¡Por favor, ayúdenme!](#user-content-ENCOUNTERED_PROBLEM_WHAT_TO_DO)
- [¡CIDRAM me ha bloqueado el acceso a un sitio web que quiero visitar! ¡Por favor, ayúdenme!](#user-content-BLOCKED_WHAT_TO_DO)
- [¡Me he bloqueado a mí mismo, o me han dejado fuera de mi propia instalación de CIDRAM! ¿Cómo puedo recuperarla?](#user-content-RECOVERY)
- [Quiero usar CIDRAM v2~v4 con una versión de PHP anterior a la 7.2; ¿puede ayudarme?](#user-content-MINIMUM_PHP_VERSION_V3)
- [¿Puedo usar una sola instalación de CIDRAM para proteger múltiples dominios?](#user-content-PROTECT_MULTIPLE_DOMAINS)
- [No quiero molestarme en instalarlo ni en conseguir que funcione con mi sitio web; ¿puedo pagarle para que lo haga todo por mí?](#user-content-PAY_YOU_TO_DO_IT)
- [¿Puedo contratarlo a usted o a cualquiera de los desarrolladores de este proyecto para trabajos privados?](#user-content-HIRE_FOR_PRIVATE_WORK)
- [Necesito modificaciones especializadas, personalizaciones, etc. ¿Puede ayudarme?](#user-content-SPECIALIST_MODIFICATIONS)
- [Soy desarrollador, diseñador de sitios web o programador. ¿Puedo aceptar u ofrecer trabajos relacionados con este proyecto?](#user-content-ACCEPT_OR_OFFER_WORK)
- [Quiero contribuir al proyecto. ¿Puedo hacerlo?](#user-content-WANT_TO_CONTRIBUTE)
- [¿Puedo usar cron para actualizar automáticamente?](#user-content-CRON_TO_UPDATE_AUTOMATICALLY)
- [¿Qué son "infracciones"?](#user-content-WHAT_ARE_INFRACTIONS)
- [¿Puede CIDRAM bloquear nombres de host?](#user-content-BLOCK_HOSTNAMES)
- [¿Qué puedo usar para "default_dns"?](#user-content-WHAT_CAN_I_USE_FOR_DEFAULT_DNS)
- [¿Puedo usar CIDRAM para proteger cosas que no sean sitios web (por ejemplo, servidores de correo electrónico, FTP, SSH, IRC, etc.)?](#user-content-PROTECT_OTHER_THINGS)
- [¿Se producirán problemas si uso CIDRAM al mismo tiempo que uso CDN o servicios de caché?](#user-content-CDN_CACHING_PROBLEMS)
- [¿CIDRAM protegerá mi sitio web de los ataques DDoS?](#user-content-DDOS_ATTACKS)
- [Cuando se activan o desactivan módulos o archivos de firmas a través de la página de actualizaciones, estos se ordenan alfanuméricamente en la configuración. ¿Puedo cambiar la forma en que se ordenan?](#user-content-CHANGE_COMPONENT_SORT_ORDER)
- [¿Qué es un "PDO DSN"? ¿Cómo puedo usar PDO con CIDRAM?](#user-content-HOW_TO_USE_PDO)
- [CIDRAM está bloqueando cronjobs; ¿Cómo arreglar esto?](#user-content-BLOCK_CRON)
- [¿Qué significan "dentro del límite de firmas" y "marcada para su uso" en el caso de los CAPTCHA?](#user-content-SIGNATURE_LIMIT_AND_MARKED)

#### <a name="BLOCK_ENTIRE_COUNTRIES"></a>¿Puede CIDRAM bloquear países enteros?

Sí. La forma más fácil de hacerlo sería instalar el módulo BGPView o el módulo IP-API y configurarlo de acuerdo con sus necesidades.

#### <a name="SIGNATURE_UPDATE_FREQUENCY"></a>¿Con qué frecuencia se actualizan las firmas?

La frecuencia de actualización varía según los archivos de firmas en cuestión. Todos los mantenedores de archivos de firmas para CIDRAM suelen intentar mantener sus firmas lo más actualizadas posible, pero como todos tenemos otros compromisos y una vida fuera del proyecto, y como ninguno de nosotros recibe remuneración por su trabajo en el proyecto, no se puede garantizar un calendario de actualización preciso. Por lo general, las firmas se actualizan cuando hay tiempo suficiente para hacerlo, y los mantenedores suelen priorizar según la necesidad y la frecuencia con la que se producen cambios entre rangos. Siempre se agradece la ayuda, si está dispuesto a ofrecerla.

#### <a name="ENCOUNTERED_PROBLEM_WHAT_TO_DO"></a>¡He encontrado un problema mientras uso CIDRAM y no sé qué hacer al respecto! ¡Por favor, ayúdenme!

- ¿Está utilizando la última versión del software? ¿Está utilizando las últimas versiones de sus archivos de firmas? Si la respuesta a cualquiera de estas dos preguntas es no, intente actualizar todo primero, y compruebe si el problema persiste. Si persiste, continúe leyendo.
- ¿Ha revisado toda la documentación? Si no, por favor, hágalo. Si el problema no puede resolverse utilizando la documentación, continúe leyendo.
- ¿Ha revisado la **[página de issues](https://github.com/CIDRAM/CIDRAM/issues)**, para ver si el problema ha sido mencionado antes? Si se ha mencionado antes, compruebe si se han proporcionado sugerencias, ideas y/o soluciones, y siga según sea necesario para tratar de resolver el problema.
- Si el problema persiste, solicite ayuda creando un nuevo issue en la página de issues.

#### <a name="BLOCKED_WHAT_TO_DO"></a>¡CIDRAM me ha bloqueado el acceso a un sitio web que quiero visitar! ¡Por favor, ayúdenme!

CIDRAM proporciona un medio para que los propietarios de sitios web bloqueen el tráfico indeseable, pero corresponde a los propietarios decidir por sí mismos cómo quieren usar CIDRAM. En el caso de falsos positivos relacionados con los archivos de firmas que normalmente se incluyen en CIDRAM, pueden hacerse correcciones; pero, para que se le desbloquee en sitios web concretos, deberá ponerse en contacto con los propietarios de esos sitios. Cuando se hacen correcciones, estos tendrán, como mínimo, que actualizar sus archivos de firmas y/o su instalación; y en otros casos (por ejemplo, cuando han modificado su instalación, han creado sus propias firmas personalizadas, etc.), la responsabilidad de resolver su problema es enteramente suya, ya que queda fuera de nuestro control.

#### <a name="RECOVERY"></a>¡Me he bloqueado a mí mismo, o me han dejado fuera de mi propia instalación de CIDRAM! ¿Cómo puedo recuperarla?

*Esta entrada es para propietarios de sitios web y administradores. Si es un visitante al que han bloqueado el acceso al sitio web de otra persona, consulte [la entrada anterior](#user-content-BLOCKED_WHAT_TO_DO).*

Elija la situación que mejor describa la suya.

__Estoy bloqueado en mi sitio web, pero todavía puedo acceder al front-end.__ El punto de entrada del front-end normalmente no está protegido (véase la sección 4.1), por lo que normalmente todavía puede iniciar sesión.
- Utilice la página "Prueba IP" para probar su dirección IP. El campo "Motivo del bloqueo" le indicará por qué se está bloqueando.
- Si su dirección IP ha sido prohibida a causa de infracciones, abra la página "Rastreo IP" y borre su entrada (véase también [¿Qué son "infracciones"?](#user-content-WHAT_ARE_INFRACTIONS)).
- En caso contrario, cree en la página "Reglas auxiliares" una regla que utilice la acción "incluir la solicitud en la lista blanca", con una condición para su dirección IP.

__Estoy bloqueado y no puedo acceder al front-end.__
- Intente acceder al front-end desde otra dirección IP (p. ej., mediante datos móviles u otra red) y continúe después como se indica arriba. Tenga en cuenta que una VPN también puede estar bloqueada.
- También puede incluir su dirección IP en la lista blanca editando archivos directamente. Cree un nuevo archivo de firmas personalizado en el directorio "signatures" que contenga una línea como `203.0.113.45/32 Whitelist` (con su propia dirección IP; para IPv6, utilice `/128`), y cítelo en la directiva `ipv4` (o `ipv6`) de la categoría `components` de su archivo de configuración (véase la sección 6.3.2).

__Estoy bloqueado en el front-end por demasiados intentos fallidos de inicio de sesión__ ("Número máximo de intentos de inicio de sesión excedido"). Tras `frontend➡max_login_attempts` intentos fallidos (predefinido = 5), CIDRAM rechaza nuevos intentos de inicio de sesión desde esa dirección IP durante al menos un día (más tiempo si ha establecido `max_login_attempts` por encima del valor predefinido).
- Puede esperar, o iniciar sesión desde otra dirección IP.
- También puede vaciar la caché. Si utiliza el almacenamiento en caché mediante archivo plano (flatfile; lo predefinido cuando no se usa otra caché), elimine el archivo `cache.dat` de su vault. Esto también descarta otros datos almacenados en caché (p. ej., estadísticas y rastreo de IP), lo cual no afecta al funcionamiento. Si utiliza APCu, Memcached, Redis o PDO, elimine de la caché correspondiente, según su configuración, las entradas que comiencen por el valor de `supplementary_cache_options➡prefix` (predefinido = `CIDRAM_`), o vacíe esa caché.

__He olvidado mi contraseña del front-end.__ Las cuentas del front-end se almacenan en su archivo de configuración, como entradas llamadas `user.` seguido del nombre de usuario, cada una con un hash de contraseña y un valor de permisos (`1` significa acceso completo). Para reemplazar una contraseña, genere un nuevo hash (p. ej., con el comando siguiente) y sustituya el valor de `password` de la entrada por el resultado. Cámbiela de nuevo cuanto antes por algo que solo usted conozca, y no deje la contraseña predeterminada.

```
php -r 'echo password_hash("su-nueva-contraseña", PASSWORD_DEFAULT), "\n";'
```

__Mi archivo de configuración falta, está dañado o fue sobrescrito (p. ej., por una actualización).__
- CIDRAM sigue funcionando con los valores predefinidos de `defaults.yml`, pero sus personalizaciones no se aplicarán y nadie podrá iniciar sesión en el front-end: por motivos de seguridad, el inicio de sesión predeterminado `admin`/`password` no se incluye en `defaults.yml`.
- Si tiene una copia de seguridad (p. ej., una exportada desde la página "Copias de seguridad"), restáurela. De lo contrario, cree en su vault un nuevo `config.yml` que contenga solo una entrada de cuenta, como se indica a continuación (sustituyendo el hash por el suyo), inicie sesión y vuelva a configurar lo que necesite:

```YAML
user.admin:
 password: "$2y$10$..."
 permissions: 1
```

- Si el propio `defaults.yml` falta o no se puede leer, CIDRAM deja de funcionar por completo y muestra "[CIDRAM] Can't read the defaults file! Can't continue until this is resolved." (solo en inglés). Restaure `defaults.yml` desde una copia nueva de la misma versión del paquete.
- Para evitar esta situación, exporte una copia de seguridad de su configuración antes de actualizar o de realizar cambios importantes.

__Pruebas desde la línea de comandos.__ Si no puede usar el front-end, todavía puede comprobar si una dirección IP está bloqueada mediante el modo CLI. Cree un script con el siguiente contenido, ejecútelo desde su terminal (p. ej., `php /path/to/script.php`) e introduzca `test` seguido de la dirección IP (no se puede acceder al modo CLI a través de un servidor web).

```PHP
<?php
require_once '/path/to/the/vault/directory/loader.php';
(new \CIDRAM\CIDRAM\FrontEnd())->cli();
```

__Como último recurso__, puede eliminar o comentar temporalmente su punto de entrada protector (p. ej., la entrada `auto_prepend_file`, o el código que llama al método "protect") para que CIDRAM deje de bloquear nada mientras soluciona el problema. Su sitio web quedará sin protección hasta que lo restaure.

Si su situación no se trata aquí, o si necesita más aclaraciones, cree una nueva issue en la **[página de issues](https://github.com/CIDRAM/CIDRAM/issues)**.
#### <a name="MINIMUM_PHP_VERSION_V3"></a>Quiero usar CIDRAM v2~v4 con una versión de PHP anterior a la 7.2; ¿puede ayudarme?

No. PHP≥7.2 es un requisito mínimo para CIDRAM v2~v4.

*Ver también: [Gráficos de Compatibilidad](https://maikuolan.github.io/Compatibility-Charts/).*

#### <a name="PROTECT_MULTIPLE_DOMAINS"></a>¿Puedo usar una sola instalación de CIDRAM para proteger múltiples dominios?

Sí. Las instalaciones de CIDRAM no están ligadas de forma natural a dominios específicos y, por lo tanto, pueden utilizarse para proteger varios dominios. En general, llamamos "instalaciones de un solo dominio" ("single-domain installations") a las instalaciones de CIDRAM que protegen un solo dominio, e "instalaciones multidominio" ("multi-domain installations") a las que protegen varios dominios y/o subdominios. Si utiliza una instalación multidominio y necesita usar distintos conjuntos de archivos de firmas para distintos dominios, o si CIDRAM debe configurarse de manera diferente según el dominio, es posible hacerlo. Después de cargar el archivo de configuración (`config.yml`), CIDRAM comprobará si existe un "archivo de sustitución de configuración" específico del dominio (o subdominio) solicitado (`el-dominio-que-se-solicita.tld.config.yml`) y, si lo encuentra, cualquier valor de configuración definido en ese archivo se utilizará para la instancia de ejecución en lugar de los definidos en el archivo de configuración. Los archivos de sustitución de configuración son idénticos al archivo de configuración y, a su discreción, pueden contener todas las directivas de configuración disponibles para CIDRAM o solo la parte que difiera de los valores definidos normalmente por el archivo de configuración. Los archivos de sustitución de configuración se nombran según el dominio al que están destinados (así, por ejemplo, si se necesita un archivo de sustitución de configuración para el dominio `https://www.some-domain.tld/`, debe llamarse `some-domain.tld.config.yml` y colocarse dentro de la vault, junto al archivo de configuración `config.yml`). El nombre del dominio de la instancia de ejecución se deriva del encabezado `HTTP_HOST` de la solicitud; "www" se ignora.

#### <a name="PAY_YOU_TO_DO_IT"></a>No quiero molestarme en instalarlo ni en conseguir que funcione con mi sitio web; ¿puedo pagarle para que lo haga todo por mí?

Quizá. Se valora caso por caso. Háganos saber lo que necesita y lo que ofrece, y le diremos si podemos ayudar.

#### <a name="HIRE_FOR_PRIVATE_WORK"></a>¿Puedo contratarlo a usted o a cualquiera de los desarrolladores de este proyecto para trabajos privados?

*Véase la respuesta anterior.*

#### <a name="SPECIALIST_MODIFICATIONS"></a>Necesito modificaciones especializadas, personalizaciones, etc. ¿Puede ayudarme?

*Véase la respuesta anterior.*

#### <a name="ACCEPT_OR_OFFER_WORK"></a>Soy desarrollador, diseñador de sitios web o programador. ¿Puedo aceptar u ofrecer trabajos relacionados con este proyecto?

Sí. Nuestra licencia no lo prohíbe.

#### <a name="WANT_TO_CONTRIBUTE"></a>Quiero contribuir al proyecto. ¿Puedo hacerlo?

Sí. Las contribuciones al proyecto son muy bienvenidas. Consulte "CONTRIBUTING.md" para obtener más información.

#### <a name="CRON_TO_UPDATE_AUTOMATICALLY"></a>¿Puedo usar cron para actualizar automáticamente?

Sí. Hay una API integrada en el front-end para interactuar con la página de actualizaciones mediante scripts externos. También hay disponible un script independiente, "[Cronable](https://github.com/Maikuolan/Cronable)", que su gestor o programador de cron puede usar para actualizar automáticamente este y otros paquetes compatibles (este script incluye su propia documentación).

#### <a name="WHAT_ARE_INFRACTIONS"></a>¿Qué son "infracciones"?

El "recuento de firmas" y las "infracciones" se relacionan con la gravedad y la cantidad de firmas desencadenadas durante una solicitud particular, ya sea debido a archivos de firmas, módulos, reglas auxiliares o de otro tipo; pero mientras que el "recuento de firmas" persiste solo para esa solicitud en particular, las "infracciones" pueden persistir en cualquier número de solicitudes, según lo determine la directiva `default_tracktime`.

Esto proporciona un mecanismo para garantizar que las solicitudes de fuentes potencialmente peligrosas puedan bloquearse en solicitudes posteriores, cuando esa fuente ya haya sido bloqueada durante una solicitud anterior por acumular un número suficiente de infracciones.

#### <a name="BLOCK_HOSTNAMES"></a>¿Puede CIDRAM bloquear nombres de host?

Sí. Esto se puede lograr creando una regla auxiliar o un módulo personalizado.

![Una regla auxiliar para bloquear nombres de host](https://raw.githubusercontent.com/CIDRAM/Docs/master/assets/auxrule_block_hostname.png)

#### <a name="WHAT_CAN_I_USE_FOR_DEFAULT_DNS"></a>¿Qué puedo usar para "default_dns"?

En general, la IP de cualquier servidor DNS confiable debería ser suficiente. Si está buscando sugerencias, [public-dns.info](https://public-dns.info/) y [OpenNIC](https://servers.opennic.org/) ofrecen amplias listas de servidores DNS conocidos y públicos. Alternativamente, vea la tabla a continuación:

IP | Operador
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

*Nota: No ofrezco ninguna garantía ni hago ninguna afirmación sobre las prácticas de privacidad, la seguridad, la eficacia ni la fiabilidad de los servicios DNS enumerados ni de ningún otro. Por favor, investigue por su cuenta antes de tomar decisiones sobre ellos.*

#### <a name="PROTECT_OTHER_THINGS"></a>¿Puedo usar CIDRAM para proteger cosas que no sean sitios web (por ejemplo, servidores de correo electrónico, FTP, SSH, IRC, etc.)?

Legalmente es posible, pero no se recomienda por razones técnicas y prácticas. Nuestra licencia no limita las tecnologías en las que se puede implementar CIDRAM, pero CIDRAM es un WAF (firewall de aplicaciones web) y siempre se ha diseñado para proteger sitios web. Como no se diseñó pensando en otras tecnologías, es improbable que sea eficaz o brinde protección fiable para ellas, es probable que la implementación sea difícil y el riesgo de falsos positivos y de detecciones omitidas es muy alto.

#### <a name="CDN_CACHING_PROBLEMS"></a>¿Se producirán problemas si uso CIDRAM al mismo tiempo que uso CDN o servicios de caché?

Posiblemente. Esto depende de la naturaleza del servicio en cuestión y de cómo lo está usando. En general, si solo está almacenando en caché activos estáticos (imágenes, CSS, etc.; cualquier cosa que generalmente no cambie con el tiempo), no debería haber ningún problema. Sin embargo, puede haber problemas si almacena en caché datos que, de otro modo, se generarían dinámicamente cuando se soliciten, o si almacena en caché los resultados de las solicitudes POST (esto haría, en esencia, que su sitio web y su entorno fueran estáticos por obligación, y es improbable que CIDRAM aporte un beneficio significativo en un entorno estático por obligación). También puede haber requisitos de configuración específicos para CIDRAM, dependiendo de qué CDN o servicio de caché está utilizando (deberá asegurarse de que CIDRAM esté configurado correctamente para el CDN o el servicio de caché específico que está utilizando). Si CIDRAM no se configura correctamente, pueden producirse falsos positivos y detecciones omitidas.

#### <a name="DDOS_ATTACKS"></a>¿CIDRAM protegerá mi sitio web de los ataques DDoS?

Respuesta corta: No.

Respuesta un poco más larga: CIDRAM ayudará a reducir el impacto que el tráfico no deseado puede tener en su sitio web (reduciendo así, en la práctica, los costos de ancho de banda de su sitio web), ayudará a reducir el impacto que el tráfico no deseado puede tener en su hardware (por ejemplo, la capacidad de su servidor para procesar y atender solicitudes), y puede ayudar a reducir otros posibles efectos negativos asociados con el tráfico no deseado. Sin embargo, hay dos cosas importantes que conviene recordar para entender esta pregunta.

En primer lugar, CIDRAM es un paquete PHP y, por lo tanto, opera en la máquina donde está instalado PHP. Esto significa que CIDRAM solo puede ver y bloquear una solicitud *después* de que el servidor ya la haya recibido. En segundo lugar, la [mitigación de DDoS](https://es.wikipedia.org/wiki/Mitigaci%C3%B3n_de_DDoS) efectiva debe filtrar las solicitudes *antes* de que lleguen al servidor al que se dirige el ataque DDoS. Idealmente, los ataques DDoS deberían ser detectados y mitigados por soluciones capaces de eliminar o redirigir el tráfico asociado con ataques, antes de que llegue al servidor objetivo en primer lugar.

Esto puede implementarse utilizando soluciones de hardware locales dedicadas y/o soluciones basadas en la nube, como servicios de mitigación DDoS dedicados, enrutamiento del DNS de un dominio a través de redes resistentes a DDoS, filtrado basado en la nube, o alguna combinación de los mismos. En cualquier caso, este tema es demasiado complejo para explicarlo exhaustivamente en un párrafo o dos, por lo que recomiendo investigar más si le interesa. Cuando se comprende bien la verdadera naturaleza de los ataques DDoS, esta respuesta cobra más sentido.

#### <a name="CHANGE_COMPONENT_SORT_ORDER"></a>Cuando se activan o desactivan módulos o archivos de firmas a través de la página de actualizaciones, estos se ordenan alfanuméricamente en la configuración. ¿Puedo cambiar la forma en que se ordenan?

Sí. Si necesita forzar la ejecución de algunos archivos en un orden específico, puede agregar datos arbitrarios antes de sus nombres en la directiva de configuración donde figuran, separados por dos puntos. Cuando la página de actualizaciones vuelva a ordenar los archivos, esos datos arbitrarios adicionales afectarán al orden, de modo que se ejecuten en el orden que desee, sin necesidad de renombrar ninguno de ellos.

Por ejemplo, suponiendo una directiva de configuración con los archivos enumerados de la siguiente manera:

```YAML
modules: |
 file1.php
 file2.php
 file3.php
 file4.php
 file5.php
```

Si quiere ejecutar `file3.php` primero, puede agregar algo como `aaa:` antes del nombre del archivo:

```YAML
modules: |
 file1.php
 file2.php
 aaa:file3.php
 file4.php
 file5.php
```

Entonces, si se activa un archivo nuevo, `file6.php`, cuando la página de actualizaciones los vuelva a ordenar, el resultado debería ser este:

```YAML
modules: |
 aaa:file3.php
 file1.php
 file2.php
 file4.php
 file5.php
 file6.php
```

Lo mismo ocurre cuando se desactiva un archivo. Por el contrario, si quiere que un archivo se ejecute al final, puede agregar algo como `zzz:` antes de su nombre. En cualquier caso, no necesitará renombrar el archivo en cuestión.

#### <a name="HOW_TO_USE_PDO"></a>¿Qué es un "PDO DSN"? ¿Cómo puedo usar PDO con CIDRAM?

«PDO» es un acrónimo de «[PHP Data Objects](https://www.php.net/manual/es/intro.pdo.php)» (objetos de datos PHP). Proporciona una interfaz para PHP para poder conectarse a algunos sistemas de bases de datos comúnmente utilizados por varias aplicaciones PHP.

«DSN» es un acrónimo de «[data source name](https://es.wikipedia.org/wiki/Data_Source_Name)» (nombre de fuente de datos). El «PDO DSN» describe a PDO cómo debe conectarse a una base de datos.

CIDRAM ofrece la opción de utilizar PDO para fines de almacenamiento en caché. Para que esto funcione correctamente, deberá configurar CIDRAM en consecuencia, habilitando PDO, crear una nueva base de datos para que CIDRAM la use (si aún no tiene en mente una base de datos para que CIDRAM la use) y crear una nueva tabla en su base de datos de acuerdo con la estructura que se describe a continuación.

Cuando una conexión de base de datos se realiza correctamente, pero la tabla necesaria no existe, intentará crearla automáticamente. Pero, este comportamiento no se ha probado exhaustivamente y no se puede garantizar el éxito.

Esto, por supuesto, solo se aplica si realmente desea que CIDRAM use PDO. Si está lo suficientemente contento de que CIDRAM use el almacenamiento en caché de archivos planos (según su configuración predeterminada), o cualquiera de las otras opciones de almacenamiento en caché proporcionadas, no tendrá que preocuparse de configurar bases de datos, tablas, etc.

La estructura que se describe a continuación usa «cidram» como nombre de la base de datos, pero puede usar el nombre que desee para su base de datos, siempre que ese mismo nombre se replique en su configuración DSN.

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

La directiva de configuración `pdo_dsn` de CIDRAM debe configurarse como se describe a continuación.

```
Dependiendo de qué controlador de base de datos se use...
├─4d (¡Advertencia: Experimental, no probado, no recomendado!)
│ │
│ │         ╔═══════╗
│ └─4D:host=localhost;charset=UTF-8
│           ╚╤══════╝
│            └El host con el que conectarse para encontrar la base de datos.
├─cubrid
│ │
│ │             ╔═══════╗      ╔═══╗        ╔═════╗
│ └─cubrid:host=localhost;port=33000;dbname=example
│               ╚╤══════╝      ╚╤══╝        ╚╤════╝
│                │              │            └El nombre de la base de datos a
│                │              │             usar.
│                │              │
│                │              └El número de puerto para conectarse al host.
│                │
│                └El host con el que conectarse para encontrar la base de
│                 datos.
├─dblib
│ │
│ │ ╔═══╗      ╔═══════╗        ╔═════╗
│ └─dblib:host=localhost;dbname=example
│   ╚╤══╝      ╚╤══════╝        ╚╤════╝
│    │          │                └El nombre de la base de datos a usar.
│    │          │
│    │          └El host con el que conectarse para encontrar la base de datos.
│    │
│    └Valores posibles: "mssql", "sybase", "dblib".
├─firebird
│ │
│ │                 ╔═══════════════════╗
│ └─firebird:dbname=/path/to/database.fdb
│                   ╚╤══════════════════╝
│                    ├Puede ser una ruta a un archivo de base de datos local.
│                    │
│                    ├Se puede conectar con un host y número de puerto.
│                    │
│                    └Debe consultar la documentación de Firebird si desea usar
│                     esto.
├─ibm
│ │
│ │         ╔═════╗
│ └─ibm:DSN=example
│           ╚╤════╝
│            └Con qué base de datos catalogada para conectarse.
├─informix
│ │
│ │              ╔═════╗
│ └─informix:DSN=example
│                ╚╤════╝
│                 └Con qué base de datos catalogada para conectarse.
├─mysql (¡Lo más recomendado!)
│ │
│ │              ╔═════╗      ╔═══════╗      ╔══╗
│ └─mysql:dbname=example;host=localhost;port=3306
│                ╚╤════╝      ╚╤══════╝      ╚╤═╝
│                 │            │              └El número de puerto para
│                 │            │               conectarse al host.
│                 │            │
│                 │            └El host con el que conectarse para encontrar la
│                 │             base de datos.
│                 │
│                 └El nombre de la base de datos a usar.
├─oci
│ │
│ │            ╔═════╗
│ └─oci:dbname=example
│              ╚╤════╝
│               ├Puede hacer referencia a la base de datos catalogada
│               │específica.
│               │
│               ├Se puede conectar con un host y número de puerto.
│               │
│               └Debe consultar la documentación de Oracle si desea usar esto.
├─odbc
│ │
│ │      ╔═════╗
│ └─odbc:example
│        ╚╤════╝
│         ├Puede hacer referencia a la base de datos catalogada específica.
│         │
│         ├Se puede conectar con un host y número de puerto.
│         │
│         └Debe consultar la documentación de ODBC/DB2 si desea usar esto.
├─pgsql
│ │
│ │            ╔═══════╗      ╔══╗        ╔═════╗
│ └─pgsql:host=localhost;port=5432;dbname=example
│              ╚╤══════╝      ╚╤═╝        ╚╤════╝
│               │              │           └El nombre de la base de datos a
│               │              │            usar.
│               │              │
│               │              └El número de puerto para conectarse al host.
│               │
│               └El host con el que conectarse para encontrar la base de datos.
├─sqlite
│ │
│ │        ╔════════╗
│ └─sqlite:example.db
│          ╚╤═══════╝
│           └La ruta al archivo de base de datos local a utilizar.
└─sqlsrv
  │
  │               ╔═══════╗ ╔══╗          ╔═════╗
  └─sqlsrv:Server=localhost,1521;Database=example
                  ╚╤══════╝ ╚╤═╝          ╚╤════╝
                   │         │             └El nombre de la base de datos a usar.
                   │         │
                   │         └El número de puerto para conectarse al host.
                   │
                   └El host con el que conectarse para encontrar la base de datos.
```

Si no está seguro de qué usar para una parte determinada de su DSN, intente primero comprobar si funciona tal como está, sin cambiar nada.

Tenga en cuenta que `pdo_username` y `pdo_password` deben coincidir con el nombre de usuario y la contraseña que eligió para su base de datos.

#### <a name="BLOCK_CRON"></a>CIDRAM está bloqueando cronjobs; ¿Cómo arreglar esto?

Si está utilizando un archivo dedicado con el fin de ejecutar cronjobs, y si ese archivo no necesita ser llamado durante las solicitudes normales del usuario (es decir, fuera del contexto de cronjobs), la forma más directa de solucionar esto sería asegurarse de que CIDRAM no se ejecute en absoluto durante sus cronjobs (es decir, no conecte CIDRAM al archivo responsable de manejar sus cronjobs).

Alternativamente, si eso no es posible, pero la dirección IP de su servidor cron es relativamente consistente y predecible, podría intentar incluir en la lista blanca la dirección IP de su servidor cron ya sea creando una firma en un archivo de firmas personalizado o creando una regla auxiliar para ello. Si la dirección IP de su servidor cron cambia regularmente y no es particularmente predecible, pero no obstante permanece dentro de la misma red particular, puede intentar añadir a su archivo `ignore.dat` el nombre de la sección de firmas que lo bloquea.

Si ha probado todas esas ideas y ninguna funcionó para usted, o si necesita ayuda para descubrir cómo hacerlo, puede crear un nuevo issue en la página de issues de CIDRAM para pedir ayuda.

#### <a name="SIGNATURE_LIMIT_AND_MARKED"></a>¿Qué significan "dentro del límite de firmas" y "marcada para su uso" en el caso de los CAPTCHA?

Estos términos aparecen en las descripciones de las opciones de `captcha➡usemode`.

Cada vez que se desencadena una firma, el "número de firmas" de la solicitud aumenta en uno (los bypasses lo reducen). Una solicitud está __dentro del límite de firmas__ cuando su número de firmas no supera `captcha➡signature_limit`. Por ejemplo, con un límite de `1`, a una solicitud bloqueada que desencadenó una firma se le puede ofrecer un CAPTCHA, pero a una solicitud bloqueada que desencadenó dos, no. Esto permite ofrecer CAPTCHA a las solicitudes que solo son ligeramente sospechosas, pero no a las solicitudes bloqueadas por varios motivos.

Una solicitud está __marcada para su uso__ con un CAPTCHA cuando algo la ha seleccionado específicamente para ese CAPTCHA, como una regla auxiliar con la opción **Marca para usar con** habilitada para ese CAPTCHA. Con `usemode` 2, a las solicitudes bloqueadas solo se les ofrece el CAPTCHA si están marcadas para su uso. Con `usemode` 5, lo mismo se aplica a las solicitudes bloqueadas, y además se ofrece el CAPTCHA a las solicitudes no bloqueadas.

---


### 9. <a name="SECTION9"></a>INFORMACIÓN LEGAL

#### 9.0 PREÁMBULO DE SECCIÓN

El propósito de esta sección de la documentación es describir posibles consideraciones legales relativas al uso y la implementación del paquete, y proporcionar cierta información básica relacionada. Esto puede ser importante para algunos usuarios como un medio para garantizar el cumplimiento de los requisitos legales que puedan existir en los países en los que operan, y algunos usuarios pueden necesitar ajustar las políticas de su sitio web de acuerdo con esta información.

Tenga en cuenta que yo (el autor del paquete) no soy abogado ni profesional jurídico cualificado de ningún tipo. Por lo tanto, no estoy legalmente cualificado para ofrecer asesoramiento jurídico. Además, en algunos casos, los requisitos legales exactos pueden variar entre diferentes países y jurisdicciones, y estos diferentes requisitos legales pueden a veces entrar en conflicto (como, por ejemplo, en el caso de países que favorecen los [derechos de privacidad](https://es.wikipedia.org/wiki/Derecho_a_la_intimidad) y el [derecho a ser olvidado](https://es.wikipedia.org/wiki/Derecho_al_olvido), frente a los países que favorecen la [retención de datos extendida](https://es.wikipedia.org/wiki/Retenci%C3%B3n_de_datos_de_telecomunicaci%C3%B3n)). Considere también que el acceso al paquete no está restringido a países o jurisdicciones específicos, y por lo tanto, es probable que la base de usuarios del paquete sea geográficamente diversa. Teniendo en cuenta estos puntos, no estoy en condiciones de decir qué significa "cumplir la ley" para todos los usuarios, en todos los aspectos. Sin embargo, espero que la información de este documento le ayude a decidir qué debe hacer para cumplir la ley en el contexto del paquete. Si tiene alguna duda o inquietud con respecto a la información aquí incluida, o si necesita ayuda y asesoramiento adicional desde una perspectiva legal, le recomiendo consultar a un profesional jurídico cualificado.

#### 9.1 RESPONSABILIDAD

Según lo establecido por la licencia del paquete, este se proporciona sin ninguna garantía. Esto incluye (pero no se limita a) toda responsabilidad. El paquete se le ofrece por comodidad, con la esperanza de que sea útil y le aporte algún beneficio. Sin embargo, usarlo o implementarlo es decisión suya. No está obligado a usarlo ni a implementarlo, pero cuando lo hace, usted es responsable de esa decisión. Ni yo ni ningún otro colaborador del paquete somos legalmente responsables de las consecuencias de las decisiones que usted tome, ya sean directas, indirectas, implícitas o de otro tipo.

#### 9.2 TERCEROS

Dependiendo de su configuración e implementación exactas, el paquete puede comunicarse y compartir información con terceros en algunos casos. Esta información puede considerarse "[información personal](https://es.wikipedia.org/wiki/Informaci%C3%B3n_personal)" (PII) en algunos contextos, en algunas jurisdicciones.

La forma en que esta información puede ser utilizada por estos terceros está sujeta a las diversas políticas establecidas por estos terceros y está fuera del alcance de esta documentación. Sin embargo, en todos estos casos se puede deshabilitar el intercambio de información con estos terceros. En todos estos casos, si decide habilitarlo, es su responsabilidad investigar cualquier inquietud que pueda tener con respecto a la privacidad, la seguridad y el uso de PII por parte de estos terceros. Si tiene alguna duda, o si no está satisfecho con la conducta de estos terceros en lo que respecta a PII, puede ser mejor desactivar el intercambio de información con estos terceros.

Por transparencia, el tipo de información compartida, y con quién, se describe a continuación.

##### 9.2.0 BÚSQUEDA DE NOMBRES DE HOST

Si usa funciones o módulos destinados a trabajar con nombres de host (como el "módulo bloqueador de hosts malos", "tor project exit nodes block module", o la "verificación de los motores de búsqueda", por ejemplo), CIDRAM necesita poder obtener el nombre de host de las solicitudes entrantes de alguna manera. Normalmente, lo hace solicitando a un servidor DNS el nombre de host de la dirección IP de las solicitudes entrantes, o pidiendo la información a través de la funcionalidad proporcionada por el sistema donde está instalado CIDRAM (esto se conoce habitualmente como "búsqueda de nombre de host"). Los servidores DNS predeterminados pertenecen al servicio [Google DNS](https://dns.google.com/) (pero esto se puede cambiar fácilmente a través de la configuración). Los servicios con los que se comunica exactamente son configurables y dependen de cómo configure el paquete. En el caso de utilizar la funcionalidad proporcionada por el sistema donde está instalado CIDRAM, deberá ponerse en contacto con el administrador de su sistema para determinar qué rutas utilizan las búsquedas de nombres de host. Las búsquedas de nombre de host se pueden evitar en CIDRAM evitando los módulos afectados o modificando la configuración del paquete de acuerdo con sus necesidades.

*Directivas de configuración relevantes:*
- `general` -> `allow_gethostbyaddr_lookup`
- `general` -> `default_dns`
- `general` -> `force_hostname_lookup`
- `verification` -> `other`
- `verification` -> `search_engines`
- `verification` -> `social_media`

##### 9.2.1 VERIFICACIÓN DEL MOTOR DE BÚSQUEDA Y REDES SOCIALES

Cuando la verificación del motor de búsqueda está habilitada, CIDRAM intenta realizar "búsquedas DNS hacia adelante" para verificar si las solicitudes que afirman tener su origen en los motores de búsqueda son auténticas. Del mismo modo, cuando la verificación de redes sociales está habilitada, CIDRAM hace lo mismo para solicitudes que aparentan proceder de redes sociales. Para hacer esto, utiliza el servicio [Google DNS](https://dns.google.com/) para intentar resolver las direcciones IP de los nombres de host de estas solicitudes entrantes (en este proceso, los nombres de host de estas solicitudes entrantes se comparten con el servicio).

*Directivas de configuración relevantes:*
- `verification` -> `other`
- `verification` -> `search_engines`
- `verification` -> `social_media`

##### 9.2.2 CAPTCHA

CIDRAM admite CAPTCHA. Estos requieren claves API para funcionar correctamente. Están deshabilitados de forma predeterminada, pero se pueden habilitar configurando las claves API necesarias. Cuando están habilitados, puede haber comunicación entre el servicio y CIDRAM o el navegador. Esto puede implicar la comunicación de información como la dirección IP del navegador, el agente de usuario, el sistema operativo y otros detalles disponibles de la solicitud.

##### 9.2.3 STOP FORUM SPAM

[Stop Forum Spam](https://www.stopforumspam.com/) es un fantástico servicio gratuito que puede ayudar a proteger foros, blogs y sitios web de los spammers. Lo hace proporcionando una base de datos de spammers conocidos y una API que se puede aprovechar para comprobar si una dirección IP, un nombre de usuario o una dirección de correo electrónico figura en su base de datos.

CIDRAM proporciona un módulo opcional que aprovecha esta API para verificar si la dirección IP de las solicitudes entrantes pertenece a un presunto spammer. Cuando el módulo está instalado y activado, las direcciones IP de las solicitudes entrantes se pueden compartir con el servicio de acuerdo con la configuración y el propósito previsto del módulo.

##### 9.2.4 ABUSEIPDB

CIDRAM proporciona módulos opcionales para bloquear direcciones IP abusivas utilizando la API de [AbuseIPDB](https://www.abuseipdb.com/). Cuando el módulo está instalado y activado, las direcciones IP de las solicitudes entrantes se pueden compartir con el servicio de acuerdo con la configuración y el propósito previsto del módulo.

##### 9.2.5 BGPVIEW, IP2LOCATION.IO, IP-API, VPNDETECTION

CIDRAM proporciona un módulo opcional para realizar búsquedas de código de país y ASN utilizando la API de [BGPView](https://bgpview.io/), la API de [IP2Location.io](https://www.ip2location.io/), la API de [IP-API](https://ip-api.com/) y la API de [VPNDetection](https://app.vpndetection.io/). Estas búsquedas proporcionan la capacidad de bloquear o incluir en la lista blanca las solicitudes en función de su ASN o país de origen. Cuando uno de ellos está instalado y activado, las direcciones IP de las solicitudes entrantes se pueden compartir con el servicio de acuerdo con la configuración y el propósito previsto del módulo.

##### 9.2.6 PROJECT HONEYPOT

CIDRAM proporciona un módulo opcional para bloquear direcciones IP abusivas utilizando la API de [Project Honeypot](https://www.projecthoneypot.org/). Cuando el módulo está instalado y activado, las direcciones IP de las solicitudes entrantes se pueden compartir con el servicio de acuerdo con la configuración y el propósito previsto del módulo.

#### 9.3 REGISTRO DE DATOS

El registro de datos es una parte importante de CIDRAM por varias razones. Puede ser difícil diagnosticar y resolver falsos positivos cuando los eventos de bloqueo que los causan no se registran. Sin registrar los eventos de bloqueo, puede ser difícil determinar con exactitud qué tan eficaz es CIDRAM en un contexto particular, dónde se encuentran sus deficiencias y qué cambios pueden requerirse en su configuración o sus firmas para que siga funcionando según lo previsto. Sin embargo, el registro de datos puede no ser deseable para todos los usuarios y sigue siendo totalmente opcional. En CIDRAM, el registro de datos está deshabilitado de forma predeterminada. Para habilitarlo, CIDRAM debe configurarse en consecuencia.

Además, la licitud del registro de datos y su alcance (por ejemplo, los tipos de información que pueden registrarse, por cuánto tiempo y en qué circunstancias) pueden variar según la jurisdicción y el contexto en que se implemente CIDRAM (por ejemplo, si opera como individuo o como entidad corporativa, y si lo hace con fines comerciales o no comerciales). Por lo tanto, puede serle útil leer atentamente esta sección.

Existen varios tipos de registro que CIDRAM puede realizar. Los diferentes tipos de registro implican diferentes tipos de información, por diferentes razones.

##### 9.3.0 EVENTOS DE BLOQUEO

El tipo principal de registro que CIDRAM puede realizar se relaciona con "eventos de bloqueo". Este tipo de registro se produce cuando CIDRAM bloquea una solicitud y puede presentarse en tres formatos diferentes:
- Archivos de registro legibles por humanos.
- Archivos de registro de estilo Apache.
- Archivos de registro serializados.

Un evento de bloqueo, registrado en un archivo de registro legible por humanos, normalmente se ve así (como un ejemplo):

```
ID: 1234
Versión del script: CIDRAM v1.6.0
Fecha/Hora: Day, dd Mon 20xx hh:ii:ss +0000
Dirección IP: x.x.x.x
Nombre de host: dns.hostname.tld
Recuento de firmas: 1
Referencias de firmas: x.x.x.x/xx
Motivo del bloqueo: Servicio en la nube ("Nombre de red", Lxx:Fx, [XX])!
Agente de usuario: Mozilla/5.0 (Windows NT 6.1; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/66.0.3359.181 Safari/537.36
URI reconstruido: https://your-site.tld/index.php
Estado CAPTCHA: Activado.
```

Ese mismo evento de bloqueo, registrado en un archivo de registro de estilo Apache, se vería así:

```
x.x.x.x - - [Day, dd Mon 20xx hh:ii:ss +0000] "GET /index.php HTTP/1.1" 200 xxxx "-" "Mozilla/5.0 (Windows NT 6.1; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/66.0.3359.181 Safari/537.36"
```

Un evento de bloqueo registrado generalmente incluye la siguiente información:
- Un número de ID que hace referencia al evento de bloqueo.
- La versión de CIDRAM actualmente en uso.
- La fecha y la hora en que ocurrió el evento de bloqueo.
- La dirección IP de la solicitud bloqueada.
- El nombre de host de la dirección IP de la solicitud bloqueada (cuando esté disponible).
- El número de firmas activadas por la solicitud.
- Referencias a las firmas activadas.
- Referencias a los motivos del evento de bloqueo y cierta información básica de depuración relacionada.
- El agente de usuario de la solicitud bloqueada (cómo se identificó la entidad solicitante a la solicitud).
- Una reconstrucción del identificador del recurso solicitado originalmente.
- El estado CAPTCHA para la solicitud actual (cuando sea relevante).

*Las directivas de configuración responsables de este tipo de registro y de cada uno de los tres formatos disponibles son:*
- `logging` -> `apache_style_log`
- `logging` -> `serialised_log`
- `logging` -> `standard_log`

Cuando estas directivas se dejan vacías, este tipo de registro permanecerá desactivado.

##### 9.3.1 REGISTROS DE CAPTCHA

Este tipo de registro se relaciona específicamente con instancias de CAPTCHA y ocurre solo cuando un usuario intenta completar una instancia de CAPTCHA.

Una entrada del registro de CAPTCHA contiene la dirección IP del usuario que intenta completar una instancia de CAPTCHA, la fecha y la hora en que se produjo el intento, y el estado de CAPTCHA. Una entrada del registro de CAPTCHA suele verse así (como un ejemplo):

```
Dirección IP: x.x.x.x - Fecha/Hora: Day, dd Mon 20xx hh:ii:ss +0000 - Estado CAPTCHA: ¡Éxito!
```

*La directiva de configuración responsable del registro de CAPTCHA es:*
- `captcha` -> `log`

##### 9.3.2 REGISTROS DE FRONT-END

Este tipo de registro se relaciona con los intentos de inicio de sesión del front-end y ocurre solo cuando un usuario intenta iniciar sesión en el front-end (suponiendo que el acceso al front-end esté habilitado).

Una entrada del registro del front-end contiene la dirección IP del usuario que intenta iniciar sesión, la fecha y la hora en que se produjo el intento, y los resultados del intento (inicio de sesión exitoso o fallido). Una entrada de registro del front-end generalmente se ve así (como un ejemplo):

```
x.x.x.x - Day, dd Mon 20xx hh:ii:ss +0000 - "admin" - Conectado.
```

*La directiva de configuración responsable del registro de inicio de sesión del front-end es:*
- `frontend` -> `frontend_log`

##### 9.3.3 ROTACIÓN DE REGISTROS

Es posible que desee purgar los registros transcurrido cierto tiempo, o que la ley se lo exija (es decir, el tiempo durante el cual se permite legalmente conservar los registros puede estar limitado por ley). Puede lograrlo incluyendo marcadores de fecha/hora en los nombres de sus archivos de registro, según lo especificado en la configuración del paquete (por ejemplo, `{yyyy}-{mm}-{dd}.log`), y luego habilitar la rotación de registros (la rotación de registros le permite realizar alguna acción en los archivos de registro cuando se exceden los límites especificados).

Por ejemplo: si se me exigiera legalmente borrar los registros después de 30 días, podría especificar `{dd}.log` en los nombres de mis archivos de registro (`{dd}` representa días), establecer el valor de `log_rotation_limit` en 30, y establecer el valor de `log_rotation_action` en `Delete`.

Por el contrario, si está obligado a conservar registros durante un período prolongado, puede no utilizar la rotación de registros o establecer el valor de `log_rotation_action` en `Archive`, para comprimir los archivos de registro, lo que reduce el espacio total en disco que ocupan.

*Directivas de configuración relevantes:*
- `logging` -> `log_rotation_action`
- `logging` -> `log_rotation_limit`

##### 9.3.4 TRUNCAMIENTO DE REGISTROS

También es posible truncar archivos de registro individuales cuando superan un tamaño determinado, si lo necesita o lo desea.

*Directivas de configuración relevantes:*
- `logging` -> `truncate`

##### 9.3.5 SEUDONIMIZACIÓN DE DIRECCIONES IP

En primer lugar, si no está familiarizado con el término, "seudonimización" se refiere al tratamiento de datos personales de tal manera que ya no puedan atribuirse a un interesado específico sin utilizar información adicional, siempre que dicha información adicional figure por separado y esté sujeta a medidas técnicas y organizativas destinadas a garantizar que los datos personales no se atribuyan a una persona física identificada o identificable.

Los siguientes recursos pueden ayudar a explicarlo con más detalle:
- [[confilegal.com] La importancia del seudonimización en el nuevo Reglamento de Protección de Datos](https://confilegal.com/20170129-la-importancia-del-seudonimizacion-en-el-nuevo-reglamento-de-proteccion-de-datos/)
- [[forlopd.es] ¿Cómo me protege la seudonimización?](https://www.forlopd.es/web/blog/index.php/seudonimizacion-y-proteccion-de-datos/)
- [[Wikipedia] Seudonimización](https://es.wikipedia.org/wiki/Seudonimizaci%C3%B3n)

En algunas circunstancias, se le puede exigir legalmente anonimizar o seudonimizar cualquier PII recopilada, tratada o almacenada. Aunque este concepto existe desde hace bastante tiempo, el GDPR/DSGVO menciona expresamente la "seudonimización" y la fomenta de manera específica.

CIDRAM puede seudonimizar las direcciones IP cuando las registra, si es algo que usted pueda necesitar o querer. Cuando CIDRAM seudonimiza las direcciones IP al registrarlas, el último octeto de las direcciones IPv4 y todo lo que sigue a la segunda parte de las direcciones IPv6 se representa con una "x" (lo que equivale, en la práctica, a redondear las direcciones IPv4 a la dirección inicial de la subred /24 en la que se incluyen, y las direcciones IPv6 a la dirección inicial de la subred /32 en la que se incluyen).

*Nota: El proceso de seudonimización de las direcciones IP en CIDRAM no afecta la función de seguimiento de las direcciones IP en CIDRAM. Si esto es un problema para usted, puede ser mejor desactivar por completo el seguimiento de IP.*

*Directivas de configuración relevantes:*
- `legal` -> `pseudonymise_ip_addresses`

##### 9.3.6 OMISIÓN DE INFORMACIÓN DE REGISTRO

Si desea ir más allá evitando que se registren por completo ciertos tipos de información, también es posible hacerlo. En la página de configuración, consulte la directiva de configuración `fields` para controlar qué campos aparecen en las entradas de registro y en la página "Acceso Denegado".

![fields](https://raw.githubusercontent.com/CIDRAM/Docs/master/assets/fields.png)

*Nota: No hay motivo para seudonimizar las direcciones IP si las omite por completo de los registros.*

*Directivas de configuración relevantes:*
- `general` -> `fields`

##### 9.3.7 ESTADÍSTICAS

Opcionalmente, CIDRAM puede rastrear estadísticas como el número total de eventos de bloqueo o de instancias de CAPTCHA ocurridos desde un momento determinado. Esta característica está deshabilitada de forma predeterminada, pero se puede habilitar a través de la configuración del paquete. Solo rastrea el número total de eventos ocurridos y no incluye ninguna información sobre eventos específicos (por lo que no debe considerarse PII).

*Directivas de configuración relevantes:*
- `general` -> `statistics`

##### 9.3.8 CIFRADO

CIDRAM no cifra su caché ni ninguna información de registro. El [cifrado](https://es.wikipedia.org/wiki/Cifrado_(criptograf%C3%ADa)) del caché y del registro podría introducirse en el futuro, pero actualmente no hay planes para ello. Si le preocupa que terceros no autorizados accedan a partes de CIDRAM que puedan contener PII o información confidencial, como su caché o registros, recomiendo no instalar CIDRAM en una ubicación de acceso público (por ejemplo, instálelo fuera del directorio `public_html` o equivalente, disponible en la mayoría de los servidores web estándar) y aplicar permisos adecuadamente restrictivos al directorio donde reside (en particular, al directorio vault). Si eso no basta para disipar sus inquietudes, configure CIDRAM de modo que los tipos de información que le preocupan no se recopilen ni se registren en primer lugar (por ejemplo, deshabilitando el registro).

#### 9.4 COOKIES

CIDRAM establece [cookies](https://es.wikipedia.org/wiki/Cookie_(inform%C3%A1tica)) en dos puntos de su base de código. En el primero, dependiendo de cómo esté configurado `lockto`, CIDRAM puede establecer una cookie para recordar cuándo un usuario ha completado un CAPTCHA. En el segundo, cuando un usuario inicia sesión en el front-end, CIDRAM establece una cookie para poder recordar al usuario en solicitudes posteriores (es decir, las cookies se usan para autenticar al usuario en una sesión).

En ambos casos, las advertencias de cookies se muestran de forma destacada (cuando sea aplicable), advirtiendo al usuario que se establecerán cookies si realiza las acciones pertinentes. Las cookies no se establecen en ningún otro punto de la base de código.

*Nota: Las API CAPTCHA "invisibles" pueden ser incompatibles con las leyes de cookies en algunas jurisdicciones, y deberían evitarse en cualquier sitio web sujeto a dichas leyes. Optar por utilizar las otras API proporcionadas, o simplemente deshabilitar CAPTCHA por completo, puede ser preferible.*

*Directivas de configuración relevantes:*
- `captcha` -> `lockto`
- `captcha` -> `api`

#### 9.5 MARKETING Y PUBLICIDAD

CIDRAM no recopila ni procesa ninguna información con fines comerciales o publicitarios, y tampoco vende ni obtiene ganancias de información recopilada o registrada. CIDRAM no es una empresa comercial, ni está relacionada con ningún interés comercial, por lo que hacer estas cosas no tendría ningún sentido. Esto ha sido así desde el comienzo del proyecto y sigue siendo así hoy en día. Además, hacer estas cosas sería contraproducente para el espíritu y el propósito previsto del proyecto en su conjunto y, mientras yo siga manteniendo el proyecto, nunca sucederá.

#### 9.6 POLÍTICA DE PRIVACIDAD

En algunas circunstancias, se le puede exigir legalmente que muestre claramente un enlace a su política de privacidad en todas las páginas y secciones de su sitio web. Esto puede ser importante como un medio para garantizar que los usuarios estén bien informados sobre sus prácticas de privacidad exactas, los tipos de información personal que recopila y cómo piensa utilizarla. Para poder incluir un enlace en la página "Acceso Denegado" de CIDRAM, se proporciona una directiva de configuración para especificar la URL de su política de privacidad.

*Nota: Se recomienda encarecidamente que su página de política de privacidad no quede detrás de la protección de CIDRAM. Si CIDRAM protege su página de política de privacidad, y un usuario bloqueado por CIDRAM hace clic en el enlace a su política de privacidad, volverá a ser bloqueado y no podrá ver su política de privacidad. Idealmente, debería enlazar a una copia estática de su política de privacidad, como una página HTML, o un archivo de texto sin formato que no esté protegido por CIDRAM.*

*Directivas de configuración relevantes:*
- `legal` -> `privacy_policy`

#### 9.7 GDPR/DSGVO

El Reglamento General de Protección de Datos (GDPR) es un reglamento de la Unión Europea, que entró en vigor el 25 de mayo de 2018. El objetivo principal de la regulación es dar control a los ciudadanos y residentes de la UE con respecto a sus propios datos personales, y unificar la regulación dentro de la UE con respecto a la privacidad y los datos personales.

El reglamento contiene disposiciones específicas relativas al procesamiento de [información de identificación personal](https://es.wikipedia.org/wiki/Informaci%C3%B3n_personal) de cualquier «sujeto de datos» (cualquier persona física identificada o identificable) de la UE o dentro de ella. Para cumplir con la regulación, las «empresas» (según lo definido por la regulación) y cualquier sistema y proceso relevante deben implementar «privacidad por diseño» como estándar, deben usar la configuración de privacidad más alta posible, deben implementar las salvaguardas necesarias para cualquier información almacenada o procesada (incluyendo, pero no limitado a, la implementación de seudonimización o anonimización completa de datos), deben declarar clara e inequívocamente los tipos de datos que recopilan, cómo los procesan, por qué motivos, por cuánto tiempo los conservan y si comparten estos datos con terceros, los tipos de datos compartidos con terceros, cómo, por qué, y así sucesivamente.

Los datos no pueden procesarse a menos que haya una base legal para hacerlo, según lo definido por la regulación. Generalmente, esto significa que para procesar los datos de un sujeto de datos de manera legal, debe hacerse de conformidad con las obligaciones legales, o solo después de que se haya obtenido el consentimiento explícito, bien informado e inequívoco del sujeto de los datos.

Debido a que algunos aspectos de la regulación pueden evolucionar en el tiempo, para evitar la propagación de información desactualizada, puede ser mejor aprender sobre la regulación desde una fuente autorizada, en lugar de simplemente incluir la información relevante aquí en la documentación del paquete (que puede quedar obsoleta con el tiempo, a medida que evolucione la regulación).

[EUR-Lex](https://eur-lex.europa.eu/) (una parte del sitio web oficial de la Unión Europea que proporciona información sobre la legislación de la UE) proporciona amplia información sobre GDPR/DSGVO, disponible en 24 idiomas diferentes (al momento de escribir esto), y disponible para su descarga en formato PDF. Recomiendo encarecidamente leer la información que proporcionan, para aprender más sobre GDPR/DSGVO:
- [REGLAMENTO (UE) 2016/679 DEL PARLAMENTO EUROPEO Y DEL CONSEJO](https://eur-lex.europa.eu/legal-content/ES/TXT/?uri=celex:32016R0679)

[Intersoft Consulting](https://www.intersoft-consulting.de/) también proporciona amplia información sobre GDPR/DSGVO, disponible en alemán e inglés, que podría ser útil para aprender más sobre GDPR/DSGVO:
- [General Data Protection Regulation (GDPR) – Final text neatly arranged](https://gdpr-info.eu/)

Alternativamente, hay una breve descripción (no oficial) de GDPR/DSGVO disponible en Wikipedia:
- [Reglamento General de Protección de Datos](https://es.wikipedia.org/wiki/Reglamento_General_de_Protecci%C3%B3n_de_Datos)

---


### 10. <a name="SECTION10"></a>ACTUALIZACIÓN DE VERSIONES PRINCIPALES ANTERIORES

#### 10.0 Actualización a CIDRAM v3

Existen diferencias significativas entre v3 y las versiones principales anteriores. Cabe destacar que la forma en que funcionan los puntos de entrada, la forma en que se estructuran los módulos y la forma en que funciona el actualizador en v3 son distintas de las de las versiones principales anteriores. Debido a estas diferencias, la mejor manera de actualizar a v3 desde versiones principales anteriores sería realizar una instalación nueva.

Si desea conservar su configuración y sus reglas auxiliares, antes de comenzar el proceso de actualización, vaya a la página de copia de seguridad del front-end. Desde allí, se pueden exportar las reglas auxiliares y de configuración. La exportación hará que se descargue un archivo. Después de actualizar a la nueva versión principal, ese archivo se puede usar para importar los datos exportados previamente a la instalación.

Debido a los cambios en la forma en que se estructuran los módulos, los módulos destinados a las versiones principales anteriores deberán reescribirse para que funcionen correctamente para v3. La migración directa no funcionará. Lo mismo ocurre con los eventos.

La forma en que se estructuran los archivos de firmas no ha cambiado, por lo que los archivos de firmas destinados a las versiones principales anteriores se pueden migrar directamente a v3 sin que se prevean problemas.

Los módulos, los archivos de firmas y los eventos tienen cada uno su propio directorio dedicado, algo nuevo desde v3 (así, en v3, cada uno iría a su directorio dedicado, en lugar de a la raíz de la vault).

Algunos de los archivos de firmas, módulos y listas de bloqueo disponibles públicamente para versiones principales anteriores han quedado obsoletos, por lo que no todo estará disponible para v3. En la mayoría de los casos, de todos modos no serán necesarios, debido a las nuevas características y funciones principales agregadas en v3.

Hay algunos cambios sutiles en la forma en que se estructuran las reglas auxiliares, y hay cambios en la configuración, pero si usa la función de importación/exportación en la página de copia de seguridad del front-end, no necesitará volver a escribir, ajustar ni recrear manualmente nada. Al importar, CIDRAM sabe qué se necesita y lo gestionará automáticamente.

Para obtener una lista de los cambios introducidos por la v3 (por ejemplo, características agregadas, características eliminadas, etc.), consulte el [registro de cambios de la v3](https://github.com/CIDRAM/CIDRAM/blob/v3/Changelog.md#v300).

#### 10.1 Actualización a CIDRAM v4 desde una versión anterior a CIDRAM v3

Consulte lo anterior: se recomienda una instalación nueva.

#### 10.2 Actualización a CIDRAM v4 desde CIDRAM v3

1. En primer lugar, vaya a la página de actualizaciones del front-end y, si hay actualizaciones disponibles, asegúrese de instalarlas todas. Esto garantiza que cualquier código escrito más recientemente que pueda ser necesario para actualizar versiones principales correctamente estará disponible para el actualizador, y también ayuda a reducir la cantidad de trabajo que el actualizador necesitará hacer cuando actualice versiones principales más adelante.

2. Vaya a la página de configuración del front-end y busque __`frontend➡remotes`__. En la lista, donde vea `/v3/`, cámbiela por `/v4/`. Haga clic en actualizar para guardar su configuración. Este cambio le indica al actualizador que seleccione la versión principal deseada cuando busque actualizaciones.

3. Vaya a la página de copia de seguridad del front-end. Seleccione exportar, marque las casillas de verificación de configuración, estadísticas y reglas auxiliares, y luego presione OK para descargar una copia de seguridad. Se han realizado algunos cambios. Por ejemplo, se ha eliminado la acción "no registrar" de las reglas auxiliares (se puede usar la opción "suprimir registro" para lograr lo mismo). Necesitará importar esta copia de seguridad nuevamente a CIDRAM después de la actualización.

4. Vaya a la página de actualizaciones del front-end. Ahora deberían aparecer las actualizaciones para la nueva versión principal. Para evitar tiempos de espera, antes de actualizar todo, primero intente actualizar solo el core CIDRAM o el front-end CIDRAM (ya que ambos son dependencias mutuas entre sí, actualizar uno debería actualizar ambos automáticamente de todos modos). Como la estructura de la página y el estilo CSS para el front-end han cambiado significativamente entre las versiones principales, el front-end puede parecer roto al principio después de la actualización; esto es normal. Vaya a cualquier otra página del front-end y presione Ctrl+F5 para intentar realizar una recarga completa (es decir, una recarga en la que el navegador obtiene una copia nueva del estilo CSS y de otros recursos en lugar de confiar en su caché). La estructura de la página y el estilo CSS deberían entonces aparecer correctamente. Si no es así, intente borrar el caché de su navegador.

5. Ahora que se han actualizado el core y el front-end, y la estructura de la página y el estilo CSS aparecen correctamente, puede actualizar todo lo demás. Vaya a la página de actualizaciones del front-end y, si ve el botón en la parte superior de la página, haga clic en actualizar todo.

6. Para asegurarse de que no persista ninguna actualización incorrecta, pasada o presente, ni haya archivos dañados en la instalación, y de que todo esté como debe, haga clic en reparar todo. Rara vez es necesario, pero es una precaución útil.

7. Vaya a la página de copia de seguridad del front-end. Seleccione importar, marque las casillas de verificación de configuración, estadísticas y reglas auxiliares, haga clic en el botón para seleccionar un archivo, localice y seleccione la copia de seguridad que descargó anteriormente, y presione OK para importar esa copia de seguridad. CIDRAM realizará automáticamente cualquier ajuste necesario para adaptarse a los cambios.

8. Ahora que ha actualizado con éxito las versiones principales, es posible que desee explorar brevemente la página de configuración del front-end debido a los cambios introducidos por la nueva versión principal (por ejemplo, para las características recientemente introducidas). Aparte de esto, ya ha completado la actualización. La nueva versión principal no introduce cambios en los archivos de firmas, módulos ni eventos, así que no tiene que preocuparse por eso al actualizar.

Para obtener una lista de los cambios introducidos por la v4 (por ejemplo, características agregadas, características eliminadas, etc.), consulte el [registro de cambios de la v4](https://github.com/CIDRAM/CIDRAM/blob/v4/Changelog.md#v400).

---


Última Actualización: 2 de Enero de 2027 (2027.01.02).

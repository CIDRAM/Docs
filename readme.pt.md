## Documentação para CIDRAM v4 (Português).

### Conteúdo
- 1. [PREÂMBULO](#user-content-SECTION1)
- 2. [COMO INSTALAR](#user-content-SECTION2)
- 3. [COMO USAR](#user-content-SECTION3)
- 4. [GESTÃO DO FRONT-END](#user-content-SECTION4)
- 5. [OPÇÕES DE CONFIGURAÇÃO](#user-content-SECTION5)
- 6. [FORMATO DE ASSINATURAS](#user-content-SECTION6)
- 7. [PROBLEMAS DE COMPATIBILIDADE CONHECIDOS](#user-content-SECTION7)
- 8. [PERGUNTAS FREQUENTES (FAQ)](#user-content-SECTION8)
- 9. [INFORMAÇÃO LEGAL](#user-content-SECTION9)
- 10. [ATUALIZANDO DE VERSÕES PRINCIPAIS ANTERIORES](#user-content-SECTION10)

*Regarding translations: My native language is English. Because this is a free and open-source hobby project which generates zero income, and translatable content is likely to change as the features and functionality supported by the project change, it doesn't make sense for me to spend money on translations. Because I'm the sole author/developer/maintainer for the project and I'm not a polyglot, any translations I produce are very likely to contain errors. Unfortunately, that isn't likely to change. If you find any such errors, your help in correcting them would be very much appreciated. Pull requests are invited and encouraged. Otherwise, if you find these errors too difficult to work with, please refer to the original English source. If a translation is incomprehensible beyond repair, let me know which, and I can delete it. If you're not sure how to create a pull request, please ask; I can help.*

---


### 1. <a name="SECTION1"></a>PREÂMBULO

CIDRAM (Classless Inter-Domain Routing Access Manager) é um script PHP projetado para proteger sites bloqueando solicitações provenientes de endereços IP considerados fontes de tráfego indesejável, incluindo (mas não se limitando a) o tráfego de endpoints não humanos, serviços em nuvem, spambots, raspadores/scrapers, etc. Ele faz isso calculando os possíveis CIDRs dos endereços IP fornecidos nas solicitações recebidas e tentando comparar esses CIDRs com seus arquivos de assinaturas (esses arquivos contêm listas de CIDRs de endereços IP considerados fontes de tráfego indesejável); se forem encontradas correspondências, as solicitações são bloqueadas.

[CIDRAM](https://cidram.github.io/) DIREITOS AUTORAIS 2016 e além GNU/GPLv2 por [Caleb M (Maikuolan)](https://github.com/Maikuolan).

Este script é um software livre; você pode redistribuí-lo e/ou modificá-lo sob os termos da GNU General Public License, conforme publicada pela Free Software Foundation; seja a versão 2 da Licença, ou (a seu critério) qualquer versão posterior. Este script é distribuído na esperança de que possa ser útil, mas SEM QUALQUER GARANTIA; sem mesmo a garantia implícita de COMERCIALIZAÇÃO ou ADEQUAÇÃO A UM DETERMINADO FIM. Consulte a GNU General Public License para obter mais detalhes, localizada no arquivo `LICENSE.txt` e também disponível em:
- <https://www.gnu.org/licenses/>.
- <https://opensource.org/licenses/>.

CIDRAM pode ser baixado gratuitamente aqui:
- [GitHub](https://github.com/CIDRAM/CIDRAM).
- [Bitbucket](https://bitbucket.org/Maikuolan/cidram).
- [Codeberg](https://codeberg.org/Maikuolan/CIDRAM).

Este documento e várias traduções dele podem ser encontrados aqui:
- [GitHub](https://github.com/CIDRAM/Docs).
- [Bitbucket](https://bitbucket.org/Maikuolan/cidram-docs).
- [Codeberg](https://codeberg.org/Maikuolan/CIDRAM-Docs).

---


### 2. <a name="SECTION2"></a>COMO INSTALAR

#### 2.0 INSTALANDO MANUALMENTE

Em primeiro lugar, você precisará de uma nova cópia do CIDRAM para trabalhar. Você pode baixar um arquivo compactado da versão mais recente do CIDRAM do repositório [CIDRAM/CIDRAM](https://github.com/CIDRAM/CIDRAM). Especificamente, você precisará de uma nova cópia do diretório "vault" (todo o resto do arquivo compactado, exceto o diretório "vault" e seu conteúdo, pode ser excluído ou desconsiderado com segurança).

Antes da v3, era necessário instalar o CIDRAM em algum lugar dentro de sua raiz pública para poder acessar o front-end do CIDRAM. No entanto, a partir da v3, isso não é necessário, e para maximizar a segurança e prevenir o acesso não autorizado ao CIDRAM e seus arquivos, é recomendado em vez disso instalar o CIDRAM *fora* de sua raiz pública. Você pode instalar o CIDRAM onde preferir, contanto que o local seja acessível pelo PHP e razoavelmente seguro. Também não é mais necessário manter o nome do diretório "vault", então você pode renomear "vault" para o nome que preferir (mas por conveniência, a documentação continuará a se referir a ele como o diretório "vault").

Quando estiver pronto, carregue o diretório "vault" para o local escolhido e certifique-se de que ele tenha as permissões necessárias para que o PHP possa gravar no diretório (dependendo do sistema em questão, às vezes você não precisará fazer nada, ou às vezes precisará definir CHMOD 755 no diretório, ou se houver problemas com 755, você pode tentar 777, mas 777 não é recomendado por ser menos seguro).

Em seguida, para que o CIDRAM possa proteger sua base de código ou CMS, você precisará criar um "ponto de entrada". Tal ponto de entrada consiste em três coisas:

1. Inclusão do arquivo "loader.php" em um ponto apropriado em sua base de código ou CMS.
2. Instanciação do núcleo (core) do CIDRAM.
3. Chamada do método "protect".

Um exemplo simples:

```PHP
<?php
require_once '/path/to/the/vault/directory/loader.php';
(new \CIDRAM\CIDRAM\Core())->protect();
```

Se você estiver usando um servidor web Apache e tiver acesso ao `php.ini`, você pode usar a diretiva `auto_prepend_file` para pré-carregar o CIDRAM sempre que qualquer solicitação PHP for feita. Nesse caso, o local mais apropriado para criar seu ponto de entrada seria em um arquivo próprio, e você faria referência a esse arquivo na diretiva `auto_prepend_file`.

Exemplo:

`auto_prepend_file = "/path/to/your/entrypoint.php"`

Ou isto no arquivo `.htaccess`:

`php_value auto_prepend_file "/path/to/your/entrypoint.php"`

Em outros casos, o local mais apropriado para criar seu ponto de entrada seria o mais cedo possível dentro de sua base de código ou CMS, para que seja sempre carregado quando alguém acessar qualquer página do seu site. Se sua base de código utiliza um "bootstrap", um bom exemplo seria no início do seu arquivo "bootstrap". Se a sua base de código tiver um arquivo central responsável por conectar ao banco de dados, outro bom exemplo seria no início desse arquivo central.

#### 2.1 INSTALANDO COM COMPOSER

[CIDRAM está registrado no Packagist](https://packagist.org/packages/cidram/cidram), portanto, se você estiver familiarizado com o Composer, pode usá-lo para instalar o CIDRAM.

`composer require cidram/cidram`

#### 2.2 INSTALANDO PARA WORDPRESS

[CIDRAM está registrado como um plugin no diretório de plugins do WordPress](https://wordpress.org/plugins/cidram/), e você pode instalar CIDRAM diretamente do painel de plugins. Você pode instalá-lo da mesma maneira que qualquer outro plugin, e nenhuma etapa adicional é necessária.

*Atenção: A atualização do CIDRAM pelo painel de plugins resulta em uma instalação limpa! Se você personalizou sua instalação (alterou a configuração, instalou módulos, etc.), essas personalizações serão perdidas ao atualizar pelo painel de plugins! Os arquivos de log também serão perdidos ao atualizar pelo painel de plugins! Para preservar os arquivos de log e as personalizações, atualize pela página de atualizações do front-end do CIDRAM.*

#### 2.3 CONFIGURAÇÃO E PERSONALIZAÇÃO

É altamente recomendável que você revise a configuração de sua nova instalação e a ajuste de acordo com suas necessidades. Você também pode querer instalar módulos adicionais e arquivos de assinaturas, criar regras auxiliares ou implementar outras personalizações para que sua instalação atenda melhor às suas necessidades. Recomendo usar o front-end para isso.

Por precaução, considere colocar seu próprio endereço IP na lista branca e exportar um backup da sua configuração antes de fazer alterações importantes. Se você alguma vez se bloquear ou ficar sem acesso, consulte [Eu me bloqueei, ou fiquei sem acesso à minha própria instalação do CIDRAM! Como posso recuperar o acesso?](#user-content-RECOVERY)

---


### 3. <a name="SECTION3"></a>COMO USAR

O CIDRAM deve bloquear automaticamente as solicitações indesejáveis ao seu site, sem necessidade de qualquer assistência manual além da instalação inicial.

Você pode personalizar a configuração e quais CIDRs são bloqueados modificando seu arquivo de configuração e/ou seus arquivos de assinaturas.

O CIDRAM pode ser atualizado manualmente ou pelo front-end. Também pode ser atualizado via Composer ou WordPress, se tiver sido originalmente instalado por esses meios.

---


### 4. <a name="SECTION4"></a>GESTÃO DO FRONT-END

#### 4.0 O QUE É O FRONT-END.

O front-end fornece uma maneira conveniente de manter, gerenciar e atualizar sua instalação do CIDRAM. Você pode visualizar, compartilhar e baixar arquivos de log pela página de logs, modificar a configuração pela página de configuração, instalar e desinstalar componentes pela página de atualizações, e fazer upload, download e modificação de arquivos no seu vault pelo gerenciador de arquivos.

#### 4.1 COMO ACESSAR O FRONT-END.

Assim como na proteção do seu site, você precisará criar um ponto de entrada para acessar o front-end. Tal ponto de entrada consiste em três coisas:

1. Inclusão do arquivo "loader.php" em um ponto apropriado em sua base de código ou CMS.
2. Instanciação do front-end do CIDRAM.
3. Chamada do método "view".

Um exemplo simples:

```PHP
<?php
require_once '/path/to/the/vault/directory/loader.php';
(new \CIDRAM\CIDRAM\FrontEnd())->view();
```

A classe "FrontEnd" estende a classe "Core", o que significa que, se você quiser, pode chamar o método "protect" antes do método "view" para impedir que tráfego potencialmente indesejado acesse o front-end. Fazer isso é totalmente opcional.

Um exemplo simples:

```PHP
<?php
require_once '/path/to/the/vault/directory/loader.php';
$CIDRAM = new \CIDRAM\CIDRAM\FrontEnd();
$CIDRAM->protect();
$CIDRAM->view();
```

O local mais apropriado para criar um ponto de entrada para o front-end é em seu próprio arquivo dedicado. Ao contrário do ponto de entrada criado anteriormente, você quer que seu ponto de entrada do front-end seja acessível apenas solicitando diretamente o arquivo específico em que ele existe; portanto, nesse caso, você não deve usar `auto_prepend_file` nem `.htaccess`.

Depois de criar seu ponto de entrada para o front-end, use seu navegador para acessá-lo. Você deverá ver uma página de login. Na página de login, digite o nome de usuário e a senha padrão (admin/password) e clique no botão de login.

Nota: Depois de fazer login pela primeira vez, a fim de impedir o acesso não autorizado ao front-end, altere imediatamente seu nome de usuário e senha! Isso é muito importante, porque é possível fazer upload de código PHP arbitrário para o seu site através do front-end.

Além disso, para uma segurança ideal, é recomendável ativar a "autenticação de dois fatores" para todas as contas do front-end (instruções fornecidas abaixo).

#### 4.2 COMO USAR O FRONT-END.

As instruções são fornecidas em cada página do front-end, para explicar a maneira correta de usá-lo e sua finalidade pretendida. Se precisar de mais explicações ou qualquer assistência especial, entre em contato com o suporte. Como alternativa, há alguns vídeos de demonstração disponíveis no YouTube.

#### 4.3 AUTENTICAÇÃO DE DOIS FATORES

É possível tornar o front-end mais seguro ativando a autenticação de dois fatores ("2FA"). Ao fazer login numa conta ativada para 2FA, um e-mail é enviado para o endereço de e-mail associado a essa conta. Este e-mail contém um "código 2FA", que o usuário deve inserir, além do nome de usuário e da senha, para fazer login usando essa conta. Isso significa que obter a senha de uma conta não seria suficiente para que um atacante fizesse login nela, já que também seria necessário ter acesso ao endereço de e-mail associado a essa conta para receber o código 2FA da sessão, tornando assim o front-end mais seguro.

Em primeiro lugar, para ativar a autenticação de dois fatores, usando a página de atualizações do front-end, instale o componente PHPMailer. O CIDRAM utiliza o PHPMailer para enviar e-mails.

Depois de instalar o PHPMailer, você precisará preencher as diretivas de configuração do PHPMailer por meio da página de configuração para CIDRAM ou do arquivo de configuração. Mais informações sobre essas diretivas de configuração estão incluídas na seção de configuração deste documento. Depois de preencher as diretivas de configuração do PHPMailer, defina `enable_two_factor` como `true`. A autenticação de dois fatores agora deve estar ativada.

Em seguida, você precisará associar um endereço de e-mail a uma conta para que o CIDRAM saiba para onde enviar códigos 2FA ao fazer login com essa conta. Para fazer isso, use o endereço de e-mail como o nome de usuário da conta (como `foo@bar.tld`), ou inclua o endereço de e-mail como parte do nome de usuário da mesma forma que você faria ao enviar um e-mail normalmente (como `Foo Bar <foo@bar.tld>`).

Nota: Proteger seu vault contra acesso não autorizado (por exemplo, reforçando as permissões de segurança e de acesso público do seu servidor) é particularmente importante aqui, pois o acesso não autorizado ao seu arquivo de configuração (que é armazenado no vault) pode expor suas configurações de SMTP (incluindo nome de usuário e senha SMTP). Você deve garantir que seu vault esteja adequadamente protegido antes de ativar a autenticação de dois fatores. Se não for possível, você deve pelo menos criar uma conta de e-mail nova e dedicada a essa finalidade, a fim de reduzir os riscos associados às configurações SMTP expostas.

---


### 5. <a name="SECTION5"></a>OPÇÕES DE CONFIGURAÇÃO

Abaixo está uma lista de diretivas encontradas no arquivo de configuração `config.yml` do CIDRAM, juntamente com uma descrição de seu propósito e função.

```
Configuração (v4)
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

#### “general” (Categoria)
Configuração geral (quaisquer diretivas de configuração básicas que não pertençam a outras categorias).

##### “stages” `[string]`
- Controles para as etapas da cadeia de execução (se ativado, se os erros são registrados, etc.).

```
stages───[Ativar esta etapa?]─[Registrar quaisquer erros gerados durante esta etapa?]─[As infrações geradas durante esta etapa devem ser contadas para o rastreamento de IP?]
├─BanCheck ("Verificar se está banido")
├─Tests ("Executar testes para os arquivos de assinaturas")
├─Modules ("Executar módulos")
├─SearchEngineVerification ("Executar a verificação de motores de busca")
├─SocialMediaVerification ("Executar a verificação de mídias sociais")
├─OtherVerification ("Executar outras verificações")
├─Aux ("Executar regras auxiliares")
├─Tracking ("Executar o rastreamento de IP")
├─RL ("Executar a limitação de taxa")
├─CAPTCHA ("Implantar CAPTCHAs (solicitações bloqueadas)")
├─Reporting ("Enviar denúncias")
├─Statistics ("Atualizar estatísticas")
├─Webhooks ("Executar webhooks")
├─TriggerNotifications ("Processar a fila de notificações de desencadeamento por e-mail")
├─PrepareFields ("Preparar campos para saída e logs")
├─Output ("Gerar saída (solicitações bloqueadas)")
├─WriteLogs ("Gravar nos logs (solicitações bloqueadas)")
├─Terminate ("Encerrar a solicitação (solicitações bloqueadas)")
├─AuxRedirect ("Redirecionar de acordo com regras auxiliares")
└─NonBlockedCAPTCHA ("Implantar CAPTCHAs (solicitações não bloqueadas)")
```

##### “fields” `[string]`
- Controles para os campos durante eventos de bloqueio (quando uma solicitação é bloqueada).

```
fields───[Este campo deve aparecer nas entradas de log?]─[Este campo deve aparecer na página "acesso negado"?]─[Omitir este campo quando estiver vazio?]
├─ID ("ID")
├─ScriptIdent ("Versão do script")
├─DateTime ("Data/Hora")
├─IPAddr ("Endereço IP")
├─IPAddrResolved ("Endereço IP (resolvido)")
├─Query ("Consulta")
├─Referrer ("Referenciador")
├─UA ("Agente do usuário")
├─UALC ("Agente do usuário (minúscula)")
├─SignatureCount ("Contagem de assinaturas")
├─Signatures ("Referência de assinaturas")
├─WhyReason ("Motivo do bloqueio")
├─ReasonMessage ("Motivo do bloqueio (detalhado)")
├─rURI ("URI reconstruído")
├─Infractions ("Infrações")
├─ASNLookup ("** Pesquisa de ASN")
├─CCLookup ("** Pesquisa de código de país")
├─Verified ("Identidade verificada")
├─Expired ("Expirado")
├─Ignored ("Ignorado")
├─Request_Method ("Método de solicitação")
├─Protocol ("Protocolo")
├─SEC_CH_UA_PLATFORM ("!! SEC_CH_UA_PLATFORM")
├─SEC_CH_UA_MOBILE ("!! SEC_CH_UA_MOBILE")
├─SEC_CH_UA ("!! SEC_CH_UA")
├─Hostname ("Nome do host")
├─CAPTCHA ("Estado do CAPTCHA")
├─Inspection ("* Inspeção de condições")
└─ClientL10NAccepted ("Resolução de idioma")
```

* Destina-se apenas à depuração de regras auxiliares. Não exibido para usuários bloqueados.

** Requer funcionalidade de pesquisa ASN (por exemplo, através do módulo BGPView, IP-API, IP2Location.io ou VPNDetection).

!! Esta é uma dica do cliente de baixa entropia. As dicas de cliente são uma tecnologia web nova e experimental que ainda não é amplamente suportada em todos os navegadores e principais clientes. *Veja também: <a href="https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Sec-CH-UA#browser_compatibility" dir="ltr" hreflang="en-US" rel="noopener noreferrer external" target="_blank">Sec-CH-UA - HTTP | MDN</a>.* Embora as dicas do cliente possam ser úteis para impressão digital, já que não são amplamente suportadas, sua presença nas solicitações não deve ser presumida nem considerada confiável (ou seja, bloquear com base na ausência é uma má ideia).

##### “timezone” `[string]`
- Isso serve para especificar o fuso horário a ser usado (por exemplo, Africa/Cairo, America/New_York, Asia/Tokyo, Australia/Perth, Europe/Berlin, Pacific/Guam, etc.). Especifique "SYSTEM" para permitir que o PHP lide com isso automaticamente.

```
timezone
├─SYSTEM ("Usar o fuso horário padrão do sistema.")
├─UTC ("UTC")
└─…Outros
```

##### “time_offset” `[int]`
- Deslocamento do fuso horário em minutos.

##### “time_format” `[string]`
- O formato de notação de data/hora utilizado pelo CIDRAM. Opções adicionais podem ser adicionadas mediante solicitação.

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
└─…Outros
```

__*Espaço reservado – Explicação – Exemplo baseado em 2024-04-30T18:27:49+08:00.*__<br />
`{yyyy}` – O ano – Por exemplo, 2024.<br />
`{yy}` – O ano abreviado – Por exemplo, 24.<br />
`{Mon}` – O nome abreviado do mês (em inglês) – Por exemplo, Apr.<br />
`{mm}` – O mês com zeros à esquerda – Por exemplo, 04.<br />
`{m}` – O mês – Por exemplo, 4.<br />
`{Day}` – O nome abreviado do dia (em inglês) – Por exemplo, Tue.<br />
`{dd}` – O dia com zeros à esquerda – Por exemplo, 30.<br />
`{d}` – O dia – Por exemplo, 30.<br />
`{hh}` – A hora com zeros à esquerda (usa o formato de 24 horas) – Por exemplo, 18.<br />
`{h}` – A hora (usa o formato de 24 horas) – Por exemplo, 18.<br />
`{ii}` – O minuto com zeros à esquerda – Por exemplo, 27.<br />
`{i}` – O minuto – Por exemplo, 27.<br />
`{ss}` – O segundo com zeros à esquerda – Por exemplo, 49.<br />
`{s}` – O segundo – Por exemplo, 49.<br />
`{tz}` – O fuso horário (sem dois pontos) – Por exemplo, +0800.<br />
`{t:z}` – O fuso horário (com dois pontos) – Por exemplo, +08:00.

##### “ipaddr” `[string]`
- Onde encontrar o endereço IP das solicitações recebidas? Útil para serviços como o Cloudflare. Padrão = REMOTE_ADDR. ATENÇÃO: Não altere isto, a menos que compreenda as consequências.

```
ipaddr
├─HTTP_INCAP_CLIENT_IP ("HTTP_INCAP_CLIENT_IP (Incapsula)")
├─HTTP_CF_CONNECTING_IP ("HTTP_CF_CONNECTING_IP (Cloudflare)")
├─CF-Connecting-IP ("CF-Connecting-IP (Cloudflare)")
├─HTTP_X_FORWARDED_FOR ("HTTP_X_FORWARDED_FOR (Cloudbric)")
├─X-Forwarded-For ("X-Forwarded-For (Squid)")
├─Forwarded ("Forwarded")
├─REMOTE_ADDR ("REMOTE_ADDR (Padrão)")
└─…Outros
```

Veja também:
- [NGINX Reverse Proxy](https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/)
- [Squid forwarded_for configuration directive](https://www.squid-cache.org/Doc/config/forwarded_for/)
- [Forwarded - HTTP \| MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Forwarded)

##### “http_response_header_code” `[int]`
- Qual mensagem de status HTTP o CIDRAM deve enviar ao bloquear solicitações?

```
http_response_header_code───[Padrão]─[Legal]─[Banido]
├─200 ("200 OK"): Menos robusto, mas mais fácil de usar. As solicitações automatizadas
│ provavelmente interpretarão essa resposta como indicação de que a
│ solicitação foi bem-sucedida. Recomendado para solicitações não
│ bloqueadas.
├─403 ("403 Forbidden (Proibido)"): Um pouco mais robusto, mas um pouco menos fácil de usar. Recomendado para a
│ maioria das circunstâncias gerais.
├─410 ("410 Gone (Desaparecido)"): Pode causar problemas ao resolver falsos positivos, pois alguns navegadores
│ armazenam em cache essa mensagem de status e não enviam solicitações
│ subsequentes, mesmo após terem sido desbloqueados. Pode ser a opção mais
│ indicada em alguns contextos, para certos tipos de tráfego.
├─418 ("418 I'm a teapot (Sou um bule)"): Faz referência a uma piada de primeiro de abril (<a
│ href="https://tools.ietf.org/html/rfc2324" dir="ltr" hreflang="en-US"
│ rel="noopener noreferrer external" target="_blank">RFC 2324</a>). É muito
│ improvável que seja compreendido por qualquer cliente, bot, navegador ou
│ outro. Fornecido para diversão e conveniência, mas geralmente não
│ recomendado.
├─451 ("451 Unavailable For Legal Reasons (Indisponível por motivos legais)"): Recomendado ao bloquear principalmente por motivos legais. Não recomendado
│ em outros contextos.
└─503 ("503 Service Unavailable (Serviço indisponível)"): Mais robusto, mas menos fácil de usar. Recomendado quando sob ataque, ou ao
  lidar com tráfego indesejado extremamente persistente.
```

__1.__ Quando o "modo silencioso" estiver em vigor, a mensagem de status HTTP definida por `general➡silent_mode_response_header_code` será usada (isso tem a maior precedência).

__2.__ Quando a entidade solicitante for banida por exceder o limite de infrações, a mensagem de status HTTP para "banido" será usada.

__3.__ Quando bloqueado devido à limitação de taxa, 429 será usado, ou quando bloqueado devido a conflitos de recursos, a mensagem de status HTTP definida por `signatures➡conflict_response` será usada (a limitação de taxa e os conflitos de recursos têm a mesma precedência neste contexto).

__4.__ Quando bloqueado devido a uma regra auxiliar que define uma "substituição do código de status HTTP", essa substituição do código de status HTTP será usada.

__5.__ Quando bloqueado por motivos legais (por exemplo, quando bloqueado devido a uma assinatura personalizada que usa a palavra abreviada "legal"), a mensagem de status HTTP para "legal" será usada.

__6.__ Para todas as outras solicitações bloqueadas, a mensagem de status HTTP para "padrão" será usada (isso tem a menor precedência).

##### “silent_mode” `[string]`
- O CIDRAM deve redirecionar silenciosamente as tentativas de acesso bloqueadas em vez de exibir a página "acesso negado"? Se sim, especifique o local para o qual redirecionar as tentativas de acesso bloqueadas. Se não, deixe esta diretiva em branco.

##### “silent_mode_response_header_code” `[int]`
- Qual mensagem de status HTTP o CIDRAM deve enviar ao redirecionar silenciosamente as tentativas de acesso bloqueadas?

```
silent_mode_response_header_code
├─301 ("301 Moved Permanently (Movido permanentemente)"): Informa ao cliente que o redirecionamento é PERMANENTE, e que o método de
│ solicitação usado para o redirecionamento PODE ser diferente do método de
│ solicitação usado na solicitação inicial.
├─302 ("302 Found (Encontrado)"): Informa ao cliente que o redirecionamento é TEMPORÁRIO, e que o método de
│ solicitação usado para o redirecionamento PODE ser diferente do método de
│ solicitação usado na solicitação inicial.
├─307 ("307 Temporary Redirect (Redirecionamento temporário)"): Informa ao cliente que o redirecionamento é TEMPORÁRIO, e que o método de
│ solicitação usado para o redirecionamento NÃO pode ser diferente do
│ método de solicitação usado para a solicitação inicial.
└─308 ("308 Permanent Redirect (Redirecionamento permanente)"): Informa ao cliente que o redirecionamento é PERMANENTE, e que o método de
  solicitação usado para o redirecionamento NÃO pode ser diferente do
  método de solicitação usado para a solicitação inicial.
```

Independentemente de como instruímos o cliente, é importante lembrar que não temos controle sobre o que o cliente escolhe fazer, e não há garantia de que o cliente honrará nossas instruções.

##### “lang” `[string]`
- Especifica o idioma padrão do CIDRAM.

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

##### “lang_override” `[bool]`
- Detectar automaticamente o idioma conforme HTTP_ACCEPT_LANGUAGE sempre que possível? True = Sim [Padrão]; False = Não.

##### “numbers” `[string]`
- Como você prefere que os números sejam exibidos? Selecione o exemplo que lhe parecer mais correto.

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
- Se desejar, você pode fornecer aqui um endereço de e-mail para ser exibido aos usuários quando forem bloqueados, para que o usem como ponto de contato para suporte caso tenham sido bloqueados por engano. AVISO: Qualquer endereço de e-mail que você fornecer aqui quase certamente será coletado por robôs de spam e scrapers. Se optar por fornecer um, é fortemente recomendável usar um endereço descartável ou um endereço para o qual receber spam não seja problema (ou seja, não use seu endereço pessoal ou comercial principal).

##### “emailaddr_display_style” `[string]`
- Como você prefere que o endereço de e-mail seja apresentado aos usuários?

```
emailaddr_display_style
├─default ("Link clicável")
└─noclick ("Texto não-clicável")
```

##### “default_dns” `[string]`
- Uma lista de servidores DNS a serem usados para pesquisas de nomes de host. ATENÇÃO: Não altere isso, a menos que compreenda as consequências.

__FAQ.__ *<a href="https://github.com/CIDRAM/Docs/blob/master/readme.pt.md#user-content-WHAT_CAN_I_USE_FOR_DEFAULT_DNS" hreflang="pt">O que posso usar para "default_dns"?</a>*

##### “default_algo” `[string]`
- Define qual algoritmo usar para todas as futuras senhas e sessões.

```
default_algo
├─PASSWORD_DEFAULT ("PASSWORD_DEFAULT")
├─PASSWORD_BCRYPT ("PASSWORD_BCRYPT")
├─PASSWORD_ARGON2I ("PASSWORD_ARGON2I")
└─PASSWORD_ARGON2ID ("PASSWORD_ARGON2ID (PHP >= 7.3.0)")
```

##### “statistics” `[string]`
- Controla quais informações estatísticas rastrear.

```
statistics───[IPv4]─[IPv6]─[Outros]
├─Blocked ("Solicitações bloqueadas")
├─Banned ("Solicitações banidas")
├─Passed ("Solicitações aprovadas")
├─ReportOK ("Solicitações denunciadas a APIs externas – OK")
└─ReportFailed ("Solicitações denunciadas a APIs externas – Falhou")
```

Nota: O rastreamento de estatísticas para regras auxiliares pode ser controlado na página de regras auxiliares.

##### “statistics_captchas” `[string]`
- Controla quais informações estatísticas rastrear para CAPTCHAs.

```
statistics_captchas───[Falhou]─[Aprovado]─[Servido]
├─HCaptcha ("hCaptcha")
├─FriendlyCaptcha ("Friendly Captcha")
└─CloudflareTurnstile ("Cloudflare Turnstile")
```

Nota: O rastreamento de estatísticas para regras auxiliares pode ser controlado na página de regras auxiliares.

##### “force_hostname_lookup” `[bool]`
- Forçar pesquisas de nome de host? True = Sim; False = Não [Padrão]. As pesquisas de nome de host normalmente são realizadas apenas quando necessário, mas podem ser forçadas para todas as solicitações. Isso pode ser útil como forma de fornecer informações mais detalhadas nos arquivos de log, mas também pode ter um efeito ligeiramente negativo sobre o desempenho.

##### “allow_gethostbyaddr_lookup” `[bool]`
- Permitir pesquisas gethostbyaddr quando o UDP não está disponível? True = Sim [Padrão]; False = Não.

Nota: As pesquisas de IPv6 podem não funcionar corretamente em alguns sistemas de 32 bits.

##### “disabled_channels” `[string]`
- Isso pode ser usado para impedir que o CIDRAM use canais específicos ao enviar solicitações (por exemplo, ao atualizar, ao buscar metadados de componentes, etc.).

```
disabled_channels
├─GitHub ("<span class="origin bgHRdBl">US</span> GitHub")
├─BitBucket ("<span class="origin bgHRdBl">US</span> BitBucket")
├─Codeberg ("<span class="origin bgVBkRd fgYlw">DE</span> Codeberg")
└─GoogleDNS ("<span class="origin bgHRdBl">US</span> GoogleDNS")
```

##### “request_proxy” `[string]`
- Se você quiser que solicitações de saída sejam enviadas por meio de um proxy, especifique esse proxy aqui. Caso contrário, deixe em branco.

##### “request_proxyauth” `[string]`
- Se estiver enviando solicitações de saída por meio de um proxy e se esse proxy exigir um nome de usuário e uma senha, especifique esse nome de usuário e senha aqui (por exemplo, `user:pass`). Caso contrário, deixe em branco.

##### “default_timeout” `[int]`
- Tempo limite padrão a usar para solicitações externas? Padrão = 12 segundos.

##### “sensitive” `[string]`
- Uma lista de caminhos a serem considerados como páginas confidenciais. Cada caminho listado será verificado em relação ao URI reconstruído quando necessário. Um caminho que começa com uma barra será tratado como um literal, e correspondido a partir do componente de caminho da solicitação em diante. Como alternativa, um caminho que começa com um caractere não alfanumérico, e termina com o mesmo caractere (ou o mesmo caractere mais um sinalizador "i" opcional) será tratado como uma expressão regular. Qualquer outro tipo de caminho será tratado como um literal, e pode corresponder a qualquer parte do URI. O fato de um caminho ser considerado uma página confidencial pode afetar o comportamento de alguns módulos, mas não tem nenhum efeito de outra forma.

##### “email_notification_address” `[string]`
- Se você optou por receber notificações do CIDRAM por e-mail, por exemplo, quando regras auxiliares específicas são desencadeadas, você pode especificar o endereço do destinatário dessas notificações aqui.

##### “email_notification_name” `[string]`
- Se você optou por receber notificações do CIDRAM por e-mail, por exemplo, quando regras auxiliares específicas são desencadeadas, você pode especificar o nome do destinatário dessas notificações aqui.

##### “email_notification_when” `[string]`
- Quando enviar notificações após serem geradas.

```
email_notification_when
├─Immediately ("Imediatamente.")
├─After24Hours ("Após 24 horas, agrupados (ou quando desencadeados manualmente, por exemplo, via cron).")
└─ManuallyOnly ("Somente quando desencadeado manualmente (por exemplo, via cron).")
```

#### “components” (Categoria)
Configuração para ativação e desativação dos componentes utilizados pelo CIDRAM. Normalmente preenchido pela página de atualizações, mas também pode ser gerenciado aqui para um controle mais preciso e para componentes personalizados não reconhecidos pela página de atualizações.

##### “ipv4” `[string]`
- Arquivos de assinaturas IPv4.

##### “ipv6” `[string]`
- Arquivos de assinaturas IPv6.

##### “modules” `[string]`
- Módulos.

##### “imports” `[string]`
- Importações. Normalmente usado para fornecer informações de configuração de um componente ao CIDRAM.

##### “events” `[string]`
- Manipuladores de eventos. Normalmente usado para modificar a maneira como o CIDRAM se comporta internamente ou para fornecer funcionalidade adicional.

#### “logging” (Categoria)
Configuração relacionada ao registro (excluindo o que se aplica a outras categorias).

##### “standard_log” `[string]`
- Um arquivo legível por humanos para registrar todas as tentativas de acesso bloqueadas. Especifique um nome de arquivo ou deixe em branco para desativar.

Dica útil: você pode anexar informações de data/hora aos nomes dos arquivos de log usando espaços reservados de formato de hora. Os espaços reservados de formato de hora disponíveis são exibidos em <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a>.

##### “apache_style_log” `[string]`
- Um arquivo no estilo Apache para registrar todas as tentativas de acesso bloqueadas. Especifique um nome de arquivo ou deixe em branco para desativar.

Dica útil: você pode anexar informações de data/hora aos nomes dos arquivos de log usando espaços reservados de formato de hora. Os espaços reservados de formato de hora disponíveis são exibidos em <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a>.

##### “serialised_log” `[string]`
- Um arquivo serializado para registrar todas as tentativas de acesso bloqueadas. Especifique um nome de arquivo ou deixe em branco para desativar.

Dica útil: você pode anexar informações de data/hora aos nomes dos arquivos de log usando espaços reservados de formato de hora. Os espaços reservados de formato de hora disponíveis são exibidos em <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a>.

##### “error_log” `[string]`
- Um arquivo para registrar erros detectados que não são fatais. Especifique um nome de arquivo ou deixe em branco para desativar.

Dica útil: você pode anexar informações de data/hora aos nomes dos arquivos de log usando espaços reservados de formato de hora. Os espaços reservados de formato de hora disponíveis são exibidos em <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a>.

##### “outbound_request_log” `[string]`
- Um arquivo para registrar os resultados de quaisquer solicitações de saída. Especifique um nome de arquivo ou deixe em branco para desativar.

Dica útil: você pode anexar informações de data/hora aos nomes dos arquivos de log usando espaços reservados de formato de hora. Os espaços reservados de formato de hora disponíveis são exibidos em <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a>.

##### “report_log” `[string]`
- Um arquivo para registrar quaisquer denúncias enviadas para APIs externas. Especifique um nome de arquivo ou deixe em branco para desativar.

Dica útil: você pode anexar informações de data/hora aos nomes dos arquivos de log usando espaços reservados de formato de hora. Os espaços reservados de formato de hora disponíveis são exibidos em <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a>.

##### “truncate” `[string]`
- Truncar arquivos de log quando atingem um determinado tamanho? O valor é o tamanho máximo, em B/KB/MB/GB/TB, que um arquivo de log pode atingir antes de ser truncado. O valor padrão de 0KB desativa o truncamento (arquivos de log podem crescer indefinidamente). Nota: Aplica-se a arquivos de log individuais! O tamanho dos arquivos de log não é considerado coletivamente.

##### “log_rotation_limit” `[int]`
- A rotação de log limita o número de arquivos de log que podem existir a qualquer momento. Quando novos arquivos de log são criados, se o número total de arquivos de log exceder o limite especificado, a ação especificada será executada. Você pode especificar o limite desejado aqui. Um valor de 0 desativará a rotação de log.

##### “log_rotation_action” `[string]`
- A rotação de log limita o número de arquivos de log que podem existir a qualquer momento. Quando novos arquivos de log são criados, se o número total de arquivos de log exceder o limite especificado, a ação especificada será executada. Você pode especificar a ação desejada aqui.

```
log_rotation_action
├─Delete ("Excluir os arquivos de log mais antigos, até que o limite não seja mais excedido.")
└─Archive ("Primeiro arquivar e depois excluir os arquivos de log mais antigos, até que o limite não seja mais excedido.")
```

##### “log_banned_ips” `[bool]`
- Incluir solicitações bloqueadas de IPs banidos nos arquivos de log? True = Sim [Padrão]; False = Não.

##### “log_sanitisation” `[bool]`
- Ao usar a página de arquivos de log do front-end para exibir dados de log, o CIDRAM sanitiza os dados de log antes de exibi-los, para proteger os usuários contra ataques XSS e outras ameaças potenciais que os dados de log podem conter. No entanto, por padrão, os dados não são sanitizados durante o registro. Isso é para assegurar que os dados de log sejam preservados com precisão, para auxiliar qualquer análise heurística ou forense que possa ser necessária no futuro. Se um usuário ler dados de log usando ferramentas externas que não realizem seu próprio processo de sanitização, ele pode ficar exposto a ataques XSS. Se necessário, você pode alterar o comportamento padrão usando esta diretiva de configuração. True = Sanitizar os dados ao registrá-los (os dados são preservados com menos precisão, mas o risco de XSS é menor). False = Não sanitizar os dados ao registrá-los (os dados são preservados com mais precisão, mas o risco de XSS é maior) [Padrão].

#### “frontend” (Categoria)
Configuração para o front-end.

##### “frontend_log” `[string]`
- Um arquivo para registrar tentativas de login no front-end. Especifique um nome de arquivo ou deixe em branco para desativar.

Dica útil: você pode anexar informações de data/hora aos nomes dos arquivos de log usando espaços reservados de formato de hora. Os espaços reservados de formato de hora disponíveis são exibidos em <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a>.

##### “signatures_update_event_log” `[string]`
- Um arquivo para registrar as atualizações de assinaturas feitas por meio do front-end. Especifique um nome de arquivo ou deixe em branco para desativar.

Dica útil: você pode anexar informações de data/hora aos nomes dos arquivos de log usando espaços reservados de formato de hora. Os espaços reservados de formato de hora disponíveis são exibidos em <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a>.

##### “max_login_attempts” `[int]`
- Número máximo de tentativas de login no front-end. Padrão = 5.

##### “theme” `[string]`
- O tema a usar no front-end.

```
theme
├─default ("Padrão")
├─bluemetal ("Blue Metal")
├─fullmoon ("Full Moon")
├─moss ("Moss")
├─primer ("Primer")
├─primerdark ("Primer Dark")
├─rbi ("Red-Blue Inverted")
├─slate ("Slate")
└─…Outros
```

##### “theme_mode” `[string]`
- O modo do tema a usar no front-end.

```
theme_mode
├─normal ("Normal")
└─inverted ("Invertido")
```

##### “magnification” `[float]`
- Ampliação da fonte. Padrão = 1.

##### “custom_header” `[string]`
- Inserido como HTML no início de todas as páginas do front-end. Isso pode ser útil se você quiser incluir um logotipo do site, cabeçalho personalizado, scripts ou algo semelhante em todas essas páginas.

##### “custom_footer” `[string]`
- Inserido como HTML na parte inferior de todas as páginas do front-end. Isso pode ser útil se você quiser incluir um aviso legal, link de contato, informações comerciais ou algo semelhante em todas essas páginas.

##### “remotes” `[string]`
- Uma lista dos endereços usados pelo atualizador para buscar metadados de componentes. Isso pode precisar ser ajustado ao atualizar para uma nova versão principal, ou ao adicionar uma nova fonte de atualizações, mas em circunstâncias normais deve ser deixado como está.

##### “enable_two_factor” `[bool]`
- Esta diretiva determina se deve usar 2FA para contas do front-end.

#### “signatures” (Categoria)
Configuração para assinaturas, arquivos de assinaturas, módulos, etc.

##### “shorthand” `[string]`
- Controla o que fazer com uma solicitação quando há uma correspondência positiva com uma assinatura que utiliza as palavras curtas fornecidas.

```
shorthand───[Bloqueá-lo.]─[Perfilá-lo.]─[Quando bloqueado, suprimir o modelo de saída.]
├─Attacks ("Ataques")
├─Bogon ("⁰ Bogon IP")
├─Cloud ("Serviço de nuvem")
├─Generic ("Genérico")
├─Legal ("¹ Legal")
├─Malware ("Malware")
├─Proxy ("² Proxy")
├─Spam ("Spam")
├─Banned ("³ Banido")
├─BadIP ("³ IP inválido")
├─RL ("³ Taxa limitada")
├─Conflict ("³ Conflito")
└─Other ("⁴ Outros")
```

__0.__ Se seu site precisar de acesso via LAN ou localhost, não bloqueie isso. Caso contrário, você pode bloquear isso.

__1.__ Nenhum dos arquivos de assinaturas padrão usa isso, mas é suportado mesmo assim, caso possa ser útil para alguns usuários.

__2.__ Se você precisar que os usuários possam acessar seu site por meio de proxies, não bloqueie isso. Caso contrário, você pode bloquear isso.

__3.__ O uso direto em assinaturas não é suportado, mas pode ser invocado por outros meios em circunstâncias específicas.

__4.__ Refere-se aos casos em que as palavras curtas não são usadas, ou não são reconhecidas pelo CIDRAM.

__Um por assinatura.__ Uma assinatura pode invocar vários perfis, mas pode usar apenas uma palavra curta. É possível que várias palavras curtas possam ser adequadas, mas como apenas uma pode ser usada, procuramos sempre usar apenas a mais adequada.

__Prioridade.__ Uma opção selecionada sempre tem prioridade sobre uma opção não selecionada. Por exemplo, se várias palavras curtas estiverem em jogo, mas apenas uma delas estiver definida como bloqueada, a solicitação ainda será bloqueada.

__Pontos finais humanos e serviços em nuvem.__ O serviço em nuvem pode se referir a provedores de hospedagem na web, farms de servidores, data centers, ou outros provedores semelhantes. Ponto final humano refere-se ao meio pelo qual um humano acessa a internet, como por meio de um provedor de serviços de internet. Uma rede geralmente fornece apenas um ou outro, mas às vezes pode fornecer ambos. Procuramos nunca identificar pontos finais humanos potenciais como serviços em nuvem. Portanto, um serviço de nuvem pode ser identificado como outra coisa se seu intervalo for compartilhado por pontos finais humanos conhecidos. Inversamente, procuramos sempre identificar serviços em nuvem, cujos intervalos não são compartilhados por nenhum ponto final humano conhecido, como serviços em nuvem. Portanto, uma solicitação identificada explicitamente como um serviço de nuvem provavelmente não compartilha seus intervalos com nenhum ponto final humano conhecido. Da mesma forma, uma solicitação identificada explicitamente por ataques ou risco de spam provavelmente os compartilha. No entanto, a internet está sempre em fluxo, os propósitos das redes mudam ao longo do tempo, e os intervalos estão sempre sendo comprados ou vendidos, portanto, esteja atento a falsos positivos.

##### “default_tracktime” `[string]`
- A duração pela qual os endereços IP devem ser rastreados. Padrão = 7d0°0′0″ (1 semana).

##### “infraction_limit” `[int]`
- Número máximo de infrações que um IP pode acumular antes de ser banido pelo rastreamento de IP. Padrão = 10.

##### “tracking_override” `[bool]`
- Permitir que os módulos substituam as opções de rastreamento? True = Sim [Padrão]; False = Não.

##### “conflict_response” `[int]`
- Quando há muitas tentativas simultâneas de acessar os mesmos recursos (por exemplo, solicitações simultâneas para vários processos PHP na mesma máquina para os mesmos recursos), algumas dessas tentativas podem falhar. No caso raro e improvável de isso afetar arquivos de assinaturas ou módulos, o CIDRAM pode ser impedido de tomar uma decisão efetiva sobre a solicitação. Nesse caso, a solicitação deve ser bloqueada e, em caso afirmativo, qual mensagem de status HTTP o CIDRAM deve enviar?

```
conflict_response
├─0 ("Não bloqueie a solicitação."): Se você preferir que as solicitações sejam bloqueadas somente quando
│ tiver certeza de que são malignas, ou preferir minimizar falsos positivos
│ (ao custo de tráfego indesejado ocasionalmente passar), escolha esta
│ opção. Se você preferir que as solicitações sejam bloqueadas caso não
│ tenha certeza de que são benignas, ou preferir um bloqueio mais rigoroso
│ (ao custo de falsos positivos ocasionais), escolha uma das outras opções
│ disponíveis.
├─409 ("409 Conflict (Conflito)"): Recomendado para conflitos de recursos (por exemplo, conflitos de mesclagem,
│ conflitos de acesso a arquivos, etc.). Não recomendado em outros contextos.
└─429 ("429 Too Many Requests (Muitas solicitações)"): Recomendado para limitação de taxa, ao lidar com ataques DDoS, e para
  prevenção de inundações. Não recomendado em outros contextos.
```

#### “verification” (Categoria)
Configuração para verificar a origem das solicitações.

##### “search_engines” `[string]`
- Controles para verificar solicitações de motores de busca.

```
search_engines───[Tentar verificar?]─[Bloquear negativos?]─[Bloquear solicitações não verificadas?]─[Permitir bypasses de acerto único?]─[Cancelar o rastreamento de positivos?]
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

__O que são "positivos" e "negativos"?__ Ao verificar a identidade apresentada por uma solicitação, um resultado bem-sucedido pode ser descrito como "positivo" ou "negativo". Quando a identidade apresentada for confirmada como sendo a verdadeira identidade, ela será descrita como "positiva". Quando a identidade apresentada for confirmada como falsificada, ela será descrita como "negativa". No entanto, um resultado malsucedido (por exemplo, falha na verificação, ou a veracidade da identidade apresentada não pode ser determinada) não seria descrito como "positivo" ou "negativo". Em vez disso, um resultado malsucedido seria descrito simplesmente como não verificado. Quando não for feita nenhuma tentativa de verificar a identidade apresentada por uma solicitação, a solicitação também será descrita como não verificada. Os termos fazem sentido apenas no contexto em que a identidade apresentada por uma solicitação é reconhecida e, portanto, onde a verificação é possível. Nos casos em que a identidade apresentada não corresponde às opções fornecidas acima, ou onde nenhuma identidade é apresentada, as opções fornecidas acima tornam-se irrelevantes.

__O que são "bypasses de acerto único"?__ Em alguns casos, uma solicitação com verificação positiva ainda pode ser bloqueada como resultado dos arquivos de assinaturas, módulos, ou outras condições da solicitação, e bypasses podem ser necessários para evitar falsos positivos. No caso em que um bypass se destina a lidar com exatamente uma infração, tal bypass pode ser descrito como um "bypass de acerto único".

* Esta opção tem um bypass correspondente em `bypasses➡used`. É recomendável que a caixa de seleção para o bypass correspondente esteja marcada da mesma forma que a caixa de seleção para tentar verificar esta opção.

##### “social_media” `[string]`
- Controles para verificar solicitações de plataformas de mídias sociais.

```
social_media───[Tentar verificar?]─[Bloquear negativos?]─[Bloquear solicitações não verificadas?]─[Permitir bypasses de acerto único?]─[Cancelar o rastreamento de positivos?]
├─Embedly ("* Embedly")
├─Facebook ("** Facebook")
├─Pinterest ("* Pinterest")
├─Snapchat ("* Snapchat")
└─Twitterbot ("*!! Twitterbot")
```

__O que são "positivos" e "negativos"?__ Ao verificar a identidade apresentada por uma solicitação, um resultado bem-sucedido pode ser descrito como "positivo" ou "negativo". Quando a identidade apresentada for confirmada como sendo a verdadeira identidade, ela será descrita como "positiva". Quando a identidade apresentada for confirmada como falsificada, ela será descrita como "negativa". No entanto, um resultado malsucedido (por exemplo, falha na verificação, ou a veracidade da identidade apresentada não pode ser determinada) não seria descrito como "positivo" ou "negativo". Em vez disso, um resultado malsucedido seria descrito simplesmente como não verificado. Quando não for feita nenhuma tentativa de verificar a identidade apresentada por uma solicitação, a solicitação também será descrita como não verificada. Os termos fazem sentido apenas no contexto em que a identidade apresentada por uma solicitação é reconhecida e, portanto, onde a verificação é possível. Nos casos em que a identidade apresentada não corresponde às opções fornecidas acima, ou onde nenhuma identidade é apresentada, as opções fornecidas acima tornam-se irrelevantes.

__O que são "bypasses de acerto único"?__ Em alguns casos, uma solicitação com verificação positiva ainda pode ser bloqueada como resultado dos arquivos de assinaturas, módulos, ou outras condições da solicitação, e bypasses podem ser necessários para evitar falsos positivos. No caso em que um bypass se destina a lidar com exatamente uma infração, tal bypass pode ser descrito como um "bypass de acerto único".

* Esta opção tem um bypass correspondente em `bypasses➡used`. É recomendável que a caixa de seleção para o bypass correspondente esteja marcada da mesma forma que a caixa de seleção para tentar verificar esta opção.

** Requer funcionalidade de pesquisa ASN (por exemplo, através do módulo BGPView, IP-API, IP2Location.io ou VPNDetection).

*!! Alta probabilidade de causar falsos positivos devido a iMessage.

##### “other” `[string]`
- Controles para verificar outros tipos de solicitações sempre que possível.

```
other───[Tentar verificar?]─[Bloquear negativos?]─[Bloquear solicitações não verificadas?]─[Permitir bypasses de acerto único?]─[Cancelar o rastreamento de positivos?]
├─AdSense ("AdSense")
├─AmazonAdBot ("* AmazonAdBot")
├─ChatGPT-User ("!! ChatGPT-User")
├─GPTBot ("!! GPTBot")
├─OAI-SearchBot ("!! OAI-SearchBot")
└─UptimeRobot ("UptimeRobot")
```

__O que são "positivos" e "negativos"?__ Ao verificar a identidade apresentada por uma solicitação, um resultado bem-sucedido pode ser descrito como "positivo" ou "negativo". Quando a identidade apresentada for confirmada como sendo a verdadeira identidade, ela será descrita como "positiva". Quando a identidade apresentada for confirmada como falsificada, ela será descrita como "negativa". No entanto, um resultado malsucedido (por exemplo, falha na verificação, ou a veracidade da identidade apresentada não pode ser determinada) não seria descrito como "positivo" ou "negativo". Em vez disso, um resultado malsucedido seria descrito simplesmente como não verificado. Quando não for feita nenhuma tentativa de verificar a identidade apresentada por uma solicitação, a solicitação também será descrita como não verificada. Os termos fazem sentido apenas no contexto em que a identidade apresentada por uma solicitação é reconhecida e, portanto, onde a verificação é possível. Nos casos em que a identidade apresentada não corresponde às opções fornecidas acima, ou onde nenhuma identidade é apresentada, as opções fornecidas acima tornam-se irrelevantes.

__O que são "bypasses de acerto único"?__ Em alguns casos, uma solicitação com verificação positiva ainda pode ser bloqueada como resultado dos arquivos de assinaturas, módulos, ou outras condições da solicitação, e bypasses podem ser necessários para evitar falsos positivos. No caso em que um bypass se destina a lidar com exatamente uma infração, tal bypass pode ser descrito como um "bypass de acerto único".

* Esta opção tem um bypass correspondente em `bypasses➡used`. É recomendável que a caixa de seleção para o bypass correspondente esteja marcada da mesma forma que a caixa de seleção para tentar verificar esta opção.

!! A maioria dos usuários provavelmente deseja que isso seja bloqueado, independentemente de ser real ou falsificado. Isso pode ser alcançado desmarcando "tentar verificar" e marcando "bloquear solicitações não verificadas". No entanto, como alguns usuários podem querer verificar tais solicitações (a fim de bloquear os negativos enquanto permitem os positivos), em vez de bloquear tais solicitações por meio de módulos, as opções para lidar com essas solicitações são fornecidas aqui.

##### “adjust” `[string]`
- Controles para ajustar outros recursos no contexto de verificação.

```
adjust───[Suprimir hCaptcha]─[Suprimir Friendly Captcha]─[Suprimir Cloudflare Turnstile]
├─Negatives ("Os negativos bloqueados")
└─NonVerified ("Os não verificados bloqueados")
```

#### “captcha” (Categoria)
Configuração para CAPTCHAs (fornece uma maneira para os humanos recuperarem o acesso quando bloqueados).

##### “usemode” `[int]`
- Quando devem ser oferecidos os CAPTCHAs? Você pode especificar o comportamento preferido para cada provedor suportado aqui.

```
usemode───[hCaptcha]─[Friendly Captcha]─[Cloudflare Turnstile]
├─0 (Nunca.)
├─1 (Somente quando bloqueado, dentro do limite de assinaturas, e não banido.)
├─2 (Somente quando bloqueado, especialmente marcado para uso, dentro do limite de assinaturas, e não banido.)
├─3 (Somente quando dentro do limite de assinaturas, e não banido (independentemente de estar bloqueado).)
├─4 (Somente quando não está bloqueado.)
├─5 (Somente quando não está bloqueado, ou quando especialmente marcado para uso, dentro do limite de assinaturas, e não banido.)
└─6 (Somente quando não está bloqueado, em solicitações de páginas confidenciais.)
```

Nota: Solicitações na lista branca ou verificadas e não bloqueadas nunca precisam completar um CAPTCHA.

Observe também: Os CAPTCHAs podem fornecer uma camada de proteção útil contra robôs e vários tipos de solicitações automatizadas e maliciosas, mas não fornecerão nenhuma proteção contra humanos maliciosos.

As solicitações podem ser "marcadas para uso" por meio de regras auxiliares.

O fato de uma solicitação ser considerada "sensível" é determinado por <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_sensitive">`general➡sensitive`</a>.

O "limite de assinaturas" é determinado por <a onclick="javascript:toggleconfigNav('captchaRow','captchaShowLink')" href="#config_captcha_signature_limit">`captcha➡signature_limit`</a>.

##### “nonblocked_status_code” `[int]`
- Qual código de status deve ser usado ao exibir CAPTCHAs para solicitações não bloqueadas?

```
nonblocked_status_code───[hCaptcha]─[Friendly Captcha]─[Cloudflare Turnstile]
├─200 ("200 OK"): Menos robusto, mas mais fácil de usar. As solicitações automatizadas
│ provavelmente interpretarão essa resposta como indicação de que a
│ solicitação foi bem-sucedida. Recomendado para solicitações não
│ bloqueadas.
├─403 ("403 Forbidden (Proibido)"): Um pouco mais robusto, mas um pouco menos fácil de usar. Recomendado para a
│ maioria das circunstâncias gerais.
├─418 ("418 I'm a teapot (Sou um bule)"): Faz referência a uma piada de primeiro de abril (<a
│ href="https://tools.ietf.org/html/rfc2324" dir="ltr" hreflang="en-US"
│ rel="noopener noreferrer external" target="_blank">RFC 2324</a>). É muito
│ improvável que seja compreendido por qualquer cliente, bot, navegador ou
│ outro. Fornecido para diversão e conveniência, mas geralmente não
│ recomendado.
├─429 ("429 Too Many Requests (Muitas solicitações)"): Recomendado para limitação de taxa, ao lidar com ataques DDoS, e para
│ prevenção de inundações. Não recomendado em outros contextos.
└─451 ("451 Unavailable For Legal Reasons (Indisponível por motivos legais)"): Recomendado ao bloquear principalmente por motivos legais. Não recomendado
  em outros contextos.
```

##### “api” `[string]`
- Qual API usar?

```
api───[hCaptcha]─[Friendly Captcha]─[Cloudflare Turnstile]
├─v0 ("v0")
├─v1 ("v1")
├─Invisible ("v1 (Invisível)")
└─v2 ("v2")
```

##### “messages” `[string]`
- Mensagens a serem exibidas junto com CAPTCHAs.

```
messages───[hCaptcha]─[Friendly Captcha]─[Cloudflare Turnstile]
├─cookie_warning ("Mostrar aviso de cookie?"): Dependendo das leis de privacidade do seu país ou estado (por exemplo,
│ GDPR/DSGVO na UE, LGPD no Brasil, etc.), isso pode ser legalmente exigido.
└─api_message ("Mostrar mensagem da API?"): Instruções ao usuário, adequadas à API utilizada, sobre como concluir o
  CAPTCHA.
```

##### “lockto” `[string]`
- A que vincular os CAPTCHAs.

```
lockto───[hCaptcha]─[Friendly Captcha]─[Cloudflare Turnstile]
├─ip ("Vincular os CAPTCHAs ao endereço IP do usuário que conclui o CAPTCHA, mas não ao usuário em si."): Os cookies NÃO são usados para identificar usuários. Quando o acesso é
│ recuperado devido à conclusão bem-sucedida de um CAPTCHA, ele se aplica a
│ qualquer pessoa que se conecte a partir do mesmo endereço IP.
├─user ("Vincular os CAPTCHAs ao usuário que conclui o CAPTCHA, mas não ao seu endereço IP."): Os cookies são usados para identificar usuários. Quando o acesso é
│ recuperado devido à conclusão bem-sucedida de um CAPTCHA, ele se aplica
│ somente ao usuário que concluiu o CAPTCHA e, enquanto seu cookie permanecer
│ válido, persistirá, mesmo que seu endereço IP seja alterado.
└─both ("Vincular os CAPTCHAs ao usuário que conclui o CAPTCHA, bem como ao seu endereço IP."): Os cookies são usados para identificar usuários. Quando o acesso é
  recuperado devido à conclusão bem-sucedida de um CAPTCHA, ele se aplica
  somente ao usuário que concluiu o CAPTCHA e não persistirá se seu
  endereço IP for alterado.
```

##### “hcaptcha_sitekey” `[string]`
- Se quiser usar o hCaptcha com o CIDRAM, você precisará inserir um valor aqui. Caso contrário, pode ignorá-lo.

Este valor pode ser encontrado no painel do seu serviço CAPTCHA.

Veja também:
- [HCaptcha Dashboard](https://dashboard.hcaptcha.com/overview)

##### “hcaptcha_secret” `[string]`
- Se quiser usar o hCaptcha com o CIDRAM, você precisará inserir um valor aqui. Caso contrário, pode ignorá-lo.

Este valor pode ser encontrado no painel do seu serviço CAPTCHA.

Veja também:
- [HCaptcha Dashboard](https://dashboard.hcaptcha.com/overview)

##### “friendly_sitekey” `[string]`
- Se quiser usar o Friendly Captcha com o CIDRAM, você precisará inserir um valor aqui. Caso contrário, pode ignorá-lo.

Este valor pode ser encontrado no painel do seu serviço CAPTCHA.

Veja também:
- [Friendly Captcha Dashboard](https://app.friendlycaptcha.eu/dashboard)

##### “friendly_apikey” `[string]`
- Se quiser usar o Friendly Captcha com o CIDRAM, você precisará inserir um valor aqui. Caso contrário, pode ignorá-lo.

Este valor pode ser encontrado no painel do seu serviço CAPTCHA.

Veja também:
- [Friendly Captcha Dashboard](https://app.friendlycaptcha.eu/dashboard)

##### “turnstile_sitekey” `[string]`
- Se quiser usar o Cloudflare Turnstile com o CIDRAM, você precisará inserir um valor aqui. Caso contrário, pode ignorá-lo.

Este valor pode ser encontrado no painel do seu serviço CAPTCHA.

Veja também:
- [Cloudflare Dashboard](https://dash.cloudflare.com/)

##### “turnstile_secret” `[string]`
- Se quiser usar o Cloudflare Turnstile com o CIDRAM, você precisará inserir um valor aqui. Caso contrário, pode ignorá-lo.

Este valor pode ser encontrado no painel do seu serviço CAPTCHA.

Veja também:
- [Cloudflare Dashboard](https://dash.cloudflare.com/)

##### “expiry” `[float]`
- Número de horas para lembrar instâncias de CAPTCHA. Padrão = 720 (1 mês).

##### “signature_limit” `[int]`
- O número máximo de assinaturas permitidas antes que o CAPTCHA seja retirado. Padrão = 1.

##### “log” `[string]`
- Registrar todas as tentativas de CAPTCHA? Se sim, especifique o nome a ser usado para o arquivo de log. Se não, deixe esta diretiva em branco.

Dica útil: você pode anexar informações de data/hora aos nomes dos arquivos de log usando espaços reservados de formato de hora. Os espaços reservados de formato de hora disponíveis são exibidos em <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a>.

#### “legal” (Categoria)
Configuração para requisitos legais.

##### “pseudonymise_ip_addresses” `[bool]`
- Pseudonimizar endereços IP ao registrar os arquivos de log? True = Sim [Padrão]; False = Não.

Veja também:
- [9.3.5 IP ADDRESS PSEUDONYMISATION](https://github.com/CIDRAM/Docs/blob/master/readme.en.md#935-ip-address-pseudonymisation)

##### “privacy_policy” `[string]`
- O endereço de uma política de privacidade relevante a exibir no rodapé de qualquer página gerada. Especifique um URL ou deixe em branco para desativar.

#### “template_data” (Categoria)
Configuração para modelos e temas.

##### “theme” `[string]`
- O tema a ser usado para eventos de bloqueio e solicitações CAPTCHA.

```
theme
├─default ("Padrão")
├─bluemetal ("Blue Metal")
├─fullmoon ("Full Moon")
├─moss ("Moss")
├─primer ("Primer")
├─primerdark ("Primer Dark")
├─rbi ("Red-Blue Inverted")
├─slate ("Slate")
└─…Outros
```

##### “theme_mode” `[string]`
- O modo para o tema a ser usado para eventos de bloqueio e solicitações CAPTCHA.

```
theme_mode
├─normal ("Normal")
└─inverted ("Invertido")
```

##### “magnification” `[float]`
- Ampliação da fonte. Padrão = 1.

##### “css_url” `[string]`
- URL de arquivo CSS para temas personalizados.

##### “block_event_title” `[string]`
- O título da página a ser exibido para eventos de bloqueio.

```
block_event_title
├─CIDRAM ("CIDRAM")
├─denied ("Acesso negado!")
└─…Outros
```

##### “captcha_title” `[string]`
- O título da página a ser exibido para solicitações CAPTCHA.

```
captcha_title
├─CIDRAM ("CIDRAM")
└─…Outros
```

##### “custom_header” `[string]`
- Inserido como HTML no início de todas as páginas de "acesso negado". Isso pode ser útil se você quiser incluir um logotipo do site, cabeçalho personalizado, scripts ou algo semelhante em todas essas páginas.

##### “custom_footer” `[string]`
- Inserido como HTML no final de todas as páginas de "acesso negado". Isso pode ser útil se você quiser incluir um aviso legal, link de contato, informações comerciais ou algo semelhante em todas essas páginas.

#### “rate_limiting” (Categoria)
Configuração para limitação de taxa (não recomendado para uso geral).

Tenha em mente que, como todas as outras funcionalidades do CIDRAM, a funcionalidade de limitação de taxa do CIDRAM só pode ser aplicada às páginas e recursos aos quais o CIDRAM está conectado. Isso tipicamente significa que recursos não PHP não seriam cobertos, exceto quando explicitamente servidos por recursos PHP conectados. Se você puder usar um módulo de servidor, cPanel, ou alguma outra ferramenta de rede para impor a limitação de taxa, seria melhor usar isso em vez da funcionalidade de limitação de taxa do CIDRAM. Tenha também em mente que um usuário determinado poderia facilmente contornar a limitação de taxa alternando seu endereço IP ou mudando para um provedor de proxy ou VPN do qual o CIDRAM ainda não tem conhecimento, e que a limitação de taxa pode ser muito frustrante para usuários legítimos. Às vezes pode ser necessário, mas raramente é desejável.

##### “max_bandwidth” `[string]`
- A quantidade máxima de largura de banda permitida dentro do período de tolerância antes de ativar a limitação de taxa para solicitações futuras. Um valor de 0 desativa esse tipo de limitação de taxa. Padrão = 0KB.

##### “max_requests” `[int]`
- O número máximo de solicitações permitido dentro do período de tolerância antes de ativar a limitação de taxa para solicitações futuras. Um valor de 0 desativa esse tipo de limitação de taxa. Padrão = 0.

##### “precision_ipv4” `[int]`
- A precisão a ser usada ao rastrear o uso do IPv4. O valor reflete o tamanho do bloco CIDR. Defina como 32 para obter a máxima precisão. Padrão = 32.

##### “precision_ipv6” `[int]`
- A precisão a ser usada ao rastrear o uso do IPv6. O valor reflete o tamanho do bloco CIDR. Defina como 128 para obter a máxima precisão. Padrão = 128.

##### “allowance_period” `[string]`
- O período durante o qual o uso é monitorado. Padrão = 0°0′0″.

##### “exceptions” `[string]`
- Exceções (ou seja, solicitações que não devem ter a taxa limitada). Relevante apenas quando a limitação de taxa está ativada.

```
exceptions
├─Whitelisted ("Solicitações na lista branca")
├─Verified ("Solicitações verificadas de motores de busca e mídias sociais")
└─FE ("Solicitações ao front-end do CIDRAM")
```

##### “segregate” `[bool]`
- As cotas para diferentes domínios e hosts devem ser segregadas ou compartilhadas? True = As cotas serão segregadas. False = As cotas serão compartilhadas [Padrão].

#### “supplementary_cache_options” (Categoria)
Opções de cache suplementares. Nota: alterar estes valores pode potencialmente terminar a sua sessão.

##### “prefix” `[string]`
- O valor especificado aqui será adicionado ao início das chaves de todas as entradas de cache. Padrão = "CIDRAM_". Quando existem várias instalações no mesmo servidor, isso pode ser útil para manter seus caches separados uns dos outros.

##### “enable_apcu” `[bool]`
- Especifica se deve tentar usar o APCu para armazenamento em cache. Padrão = True.

##### “enable_memcached” `[bool]`
- Especifica se deve tentar usar o Memcached para armazenamento em cache. Padrão = False.

##### “enable_redis” `[bool]`
- Especifica se deve tentar usar o Redis para armazenamento em cache. Padrão = False.

##### “enable_pdo” `[bool]`
- Especifica se deve tentar usar o PDO para armazenamento em cache. Padrão = False.

##### “memcached_host” `[string]`
- Valor do host do Memcached. Padrão = localhost.

##### “memcached_port” `[int]`
- Valor da porta do Memcached. Padrão = "11211".

##### “redis_host” `[string]`
- Valor do host do Redis. Padrão = localhost.

##### “redis_port” `[int]`
- Valor da porta do Redis. Padrão = "6379".

##### “redis_timeout” `[float]`
- Valor de tempo limite do Redis. Padrão = "2.5".

##### “redis_database_number” `[int]`
- Número do banco de dados Redis. Padrão = 0. Nota: não é possível usar valores diferentes de 0 com o Redis Cluster.

##### “pdo_dsn” `[string]`
- Valor DSN do PDO. Padrão = "mysql:dbname=cidram;host=localhost;port=3306".

__FAQ.__ *<a href="https://github.com/CIDRAM/Docs/blob/master/readme.pt.md#user-content-HOW_TO_USE_PDO" hreflang="pt">O que é um "PDO DSN"? Como posso usar o PDO com o CIDRAM?</a>*

##### “pdo_username” `[string]`
- O nome de usuário do PDO.

##### “pdo_password” `[string]`
- A senha do PDO.

#### “bypasses” (Categoria)
Configuração para o bypass das assinaturas padrão.

##### “used” `[string]`
- Quais bypasses devem ser usados?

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


### 6. <a name="SECTION6"></a>FORMATO DE ASSINATURAS

#### 6.0 NOÇÕES BÁSICAS (PARA ARQUIVOS DE ASSINATURAS)

Todas as assinaturas IPv4 seguem o formato: `xxx.xxx.xxx.xxx/yy [Function] [Param]`.
- `xxx.xxx.xxx.xxx` representa o início do bloco CIDR (os octetos do endereço IP inicial no bloco).
- `yy` representa o tamanho do bloco CIDR [1-32].
- `[Function]` instrui o script sobre o que fazer com a assinatura (como ela deve ser tratada).
- `[Param]` representa qualquer informação adicional que possa ser exigida por `[Function]`.

Todas as assinaturas IPv6 seguem o formato: `xxxx:xxxx:xxxx:xxxx::xxxx/yy [Function] [Param]`.
- `xxxx:xxxx:xxxx:xxxx::xxxx` representa o início do bloco CIDR (os octetos do endereço IP inicial no bloco). Notação completa e notação abreviada são aceitáveis (e cada uma DEVE seguir os padrões apropriados da notação IPv6, com uma exceção: um endereço IPv6 nunca pode começar com uma abreviação quando usado numa assinatura para este script, por causa da maneira como os CIDRs são reconstruídos pelo script; por exemplo, `::1/128` deve ser expresso, quando utilizado numa assinatura, como `0::1/128`, e `::0/128` expresso como `0::/128`).
- `yy` representa o tamanho do bloco CIDR [1-128].
- `[Function]` instrui o script sobre o que fazer com a assinatura (como ela deve ser tratada).
- `[Param]` representa qualquer informação adicional que possa ser exigida por `[Function]`.

Os arquivos de assinaturas do CIDRAM DEVEM usar quebras de linha no estilo Unix (`%0A` ou `\n`)! Outros tipos/estilos de quebras de linha (por exemplo, quebras de linha do Windows `%0D%0A` ou `\r\n`, do Mac `%0D` ou `\r`, etc.) PODEM ser usados, mas NÃO são preferidos. Quebras de linha que não sejam no estilo Unix serão normalizadas pelo script para o estilo Unix.

É necessária uma notação CIDR precisa e correta; caso contrário, o script NÃO reconhecerá as assinaturas. Além disso, todas as assinaturas CIDR deste script DEVEM começar com um endereço IP cujo número seja divisível igualmente pelo tamanho do bloco representado pelo seu tamanho de bloco CIDR (por exemplo, se você quiser bloquear todos os IPs de `10.128.0.0` a `11.127.255.255`, `10.128.0.0/8` NÃO seria reconhecido pelo script, mas `10.128.0.0/9` e `11.0.0.0/9`, usados em conjunto, SERIAM reconhecidos pelo script).

Qualquer coisa nos arquivos de assinaturas que o script não reconheça como assinatura nem como sintaxe relacionada a assinaturas será IGNORADA, o que significa que você pode colocar com segurança quaisquer dados que quiser nos arquivos de assinaturas, sem quebrá-los e sem quebrar o script. Comentários são aceitáveis nos arquivos de assinaturas, e nenhuma formatação especial é necessária para eles. Comentários com hash no estilo Shell (`#`) são preferidos, mas não obrigatórios; funcionalmente, não faz diferença para o script se você usa ou não esse estilo, mas usá-lo ajuda IDEs e editores de texto simples a destacar corretamente as várias partes dos arquivos de assinaturas (e, portanto, pode servir como auxílio visual durante a edição).

Os valores possíveis de `[Function]` são os seguintes:
- Run
- Whitelist
- Greylist
- Deny

Se "Run" for usado, quando a assinatura for desencadeada, o script tentará executar (usando uma instrução `require_once`) um script PHP externo, especificado pelo valor de `[Param]` (o diretório de trabalho deve ser o diretório do script, "/vault/").

Exemplo: `127.0.0.0/8 Run example.php`

Isso pode ser útil se você quiser executar algum código PHP específico para determinados IPs e/ou CIDRs.

Se "Whitelist" for usado, quando a assinatura for desencadeada, o script redefinirá todas as detecções (se houver alguma) e interromperá a função de teste. `[Param]` é ignorado. Esta função garante que um IP ou CIDR não será detectado.

Exemplo: `127.0.0.1/32 Whitelist`

Se "Greylist" for usado, quando a assinatura for desencadeada, o script redefinirá todas as detecções (se houver alguma) e passará para o próximo arquivo de assinaturas para continuar o processamento. `[Param]` é ignorado.

Exemplo: `127.0.0.1/32 Greylist`

Se "Deny" for usado, quando a assinatura for desencadeada, supondo que nenhuma assinatura whitelist tenha sido desencadeada para o endereço IP e/ou CIDR em questão, o acesso à página protegida será negado. "Deny" é o que você deve usar para realmente bloquear um endereço IP e/ou intervalo CIDR. Quando qualquer assinatura que use "Deny" for desencadeada, a página "Acesso negado" do script será gerada e a solicitação à página protegida será encerrada.

O valor de `[Param]` aceito por "Deny" será processado na saída da página "Acesso negado" e fornecido ao cliente/usuário como o motivo apresentado para o acesso à página solicitada ter sido negado. Pode ser uma frase curta e simples explicando por que você optou por bloqueá-lo (qualquer coisa deve bastar, até mesmo um simples "O acesso a este site não é permitido"), ou uma de um pequeno conjunto de palavras-chave fornecidas pelo script que, se usadas, serão substituídas pelo script por uma explicação preparada de antemão sobre o motivo de o cliente/usuário ter sido bloqueado.

As explicações preparadas de antemão têm suporte a L10N e podem ser traduzidas pelo script com base no idioma que você especificar na diretiva de configuração `lang`. Além disso, você pode instruir o script a ignorar assinaturas "Deny" com base no valor de `[Param]` (se estiverem usando essas palavras curtas) por meio das diretivas especificadas na configuração do script (cada palavra curta tem uma diretiva correspondente para processar ou ignorar as assinaturas correspondentes). Valores de `[Param]` que não usam essas palavras curtas, no entanto, não têm suporte a L10N e, por conseguinte, NÃO serão traduzidos pelo script; além disso, não podem ser controlados diretamente pela configuração do script.

As palavras curtas disponíveis são:
- Attacks
- Bogon
- Cloud
- Generic
- Legal
- Malware
- Proxy
- Spam

#### 6.1 ETIQUETAS

##### 6.1.0 ETIQUETAS DE SEÇÃO

Se você quiser dividir suas assinaturas personalizadas em seções individuais, pode identificar essas seções para o script adicionando uma "etiqueta de seção" imediatamente após as assinaturas de cada seção, juntamente com o nome da seção de assinaturas (veja o exemplo abaixo).

```
# Seção 1.
1.2.3.4/32 Deny Bogon
2.3.4.5/32 Deny Cloud
4.5.6.7/32 Deny Generic
5.6.7.8/32 Deny Spam
6.7.8.9/32 Deny Proxy
Tag: Seção 1
```

Para encerrar etiquetas de seção e garantir que elas não sejam atribuídas incorretamente a seções de assinaturas anteriores nos arquivos de assinaturas, basta garantir que haja pelo menos duas quebras de linha consecutivas entre a etiqueta e as seções de assinaturas anteriores. Quaisquer assinaturas não etiquetadas receberão por padrão a etiqueta "IPv4" ou "IPv6" (dependendo de quais tipos de assinaturas estão sendo desencadeadas).

```
1.2.3.4/32 Deny Bogon
2.3.4.5/32 Deny Cloud

4.5.6.7/32 Deny Generic
5.6.7.8/32 Deny Spam
Tag: Seção 1
```

No exemplo acima, `1.2.3.4/32` e `2.3.4.5/32` serão etiquetadas como "IPv4", enquanto `4.5.6.7/32` e `5.6.7.8/32` serão etiquetadas como "Seção 1".

A mesma lógica pode ser aplicada para separar também outros tipos de etiquetas.

Em particular, as etiquetas de seção podem ser muito úteis para depuração quando ocorrem falsos positivos, fornecendo um meio fácil de encontrar a fonte exata do problema, e podem ser muito úteis para filtrar entradas de arquivos de log ao visualizar arquivos de log por meio da página de logs do front-end (os nomes das seções são clicáveis através da página de logs do front-end e podem ser usados como critérios de filtragem). Se as etiquetas de seção forem omitidas para algumas assinaturas específicas, quando essas assinaturas são desencadeadas, o CIDRAM usa o nome do arquivo de assinaturas juntamente com o tipo de endereço IP bloqueado (IPv4 ou IPv6) como alternativa e, portanto, as etiquetas de seção são inteiramente opcionais. No entanto, podem ser recomendadas em alguns casos, como quando os arquivos de assinaturas têm nomes vagos ou quando pode ser difícil identificar claramente a origem das assinaturas que fazem uma solicitação ser bloqueada.

##### 6.1.1 ETIQUETAS DE EXPIRAÇÃO

Se você quiser que as assinaturas expirem depois de algum tempo, de modo semelhante às etiquetas de seção, pode usar uma "etiqueta de expiração" para especificar quando elas devem deixar de ser válidas. Etiquetas de expiração usam o formato `AAAA.MM.DD` (veja o exemplo abaixo).

```
# Seção 1.
1.2.3.4/32 Deny Generic
2.3.4.5/32 Deny Generic
Expires: 2016.12.31
```

As assinaturas expiradas nunca são desencadeadas.

##### 6.1.2 ETIQUETAS DE ORIGEM

Se você deseja especificar o país de origem para alguma assinatura específica, você pode fazer isso usando uma "etiqueta de origem". Uma etiqueta de origem aceita um código "[ISO 3166-1 alfa-2](https://pt.wikipedia.org/wiki/ISO_3166-1_alfa-2)" correspondente ao país de origem para as assinaturas às quais se aplica. Esses códigos devem ser escritos em maiúsculas (minúsculas não serão processadas corretamente). Quando uma etiqueta de origem é usada, ela é adicionada ao campo "Motivo do bloqueio" da entrada de log para quaisquer solicitações bloqueadas como resultado das assinaturas às quais a etiqueta é aplicada.

Se o componente opcional "flags CSS" estiver instalado, ao visualizar arquivos de log na página de logs do front-end, as informações anexadas pelas etiquetas de origem são substituídas pela bandeira do país correspondente a essa informação. Esta informação, seja em sua forma bruta ou como uma bandeira de país, é clicável, e quando clicada, irá filtrar as entradas de log para mostrar outras entradas com identificação semelhante (permitindo, na prática, filtrar a página de logs por país de origem).

Nota: Tecnicamente, esta não é uma forma de geolocalização, pois não envolve a pesquisa de informações específicas sobre os IPs recebidos; apenas nos permite declarar explicitamente um país de origem para quaisquer solicitações bloqueadas por assinaturas específicas. Várias etiquetas de origem são permitidas dentro da mesma seção de assinaturas.

Exemplo hipotético:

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

Todas as etiquetas podem ser usadas em conjunto e todas as etiquetas são opcionais (veja o exemplo abaixo).

```
# Seção Exemplo.
1.2.3.4/32 Deny Generic
Origin: US
Tag: Seção Exemplo
Expires: 2016.12.31
```

##### 6.1.3 ETIQUETAS DE DEFERÊNCIA

Quando um grande número de arquivos de assinaturas é instalado e usado ativamente, as instalações podem se tornar bastante complexas, e pode haver algumas assinaturas que se sobrepõem. Nestes casos, a fim de evitar que várias assinaturas sobrepostas sejam desencadeadas durante eventos de bloqueio, etiquetas de deferência podem ser usadas para diferir seções de assinatura específicas nos casos em que algum outro arquivo de assinaturas específico é instalado e usado ativamente. Isso pode ser útil nos casos em que algumas assinaturas são atualizadas com mais frequência do que outras, a fim de diferir as assinaturas atualizadas com menos frequência em favor das assinaturas atualizadas com maior frequência.

As etiquetas de deferência são usadas de forma semelhante a outros tipos de etiquetas. O valor da etiqueta deve corresponder ao arquivo de assinaturas instalado e usado ativamente ao qual a seção deve deferir.

Exemplo:

```
1.2.3.4/32 Deny Generic
Origin: AA
2.3.4.5/32 Deny Generic
Origin: BB
Defers to: preferred_signatures.dat
```

##### 6.1.4 ETIQUETAS DE PERFIL

As etiquetas de perfil fornecem um meio de exibir informações adicionais na página de teste de IP, e podem ser aproveitadas por módulos e regras auxiliares para comportamentos mais complexos e uma tomada de decisão mais refinada.

As etiquetas de perfil são usadas de maneira semelhante a outros tipos de etiquetas. Os valores das etiquetas de perfil podem ser usados como condição para módulos e regras auxiliares. As etiquetas de perfil podem fornecer vários valores, separando esses valores com ponto e vírgula. O usuário final nunca vê os valores das etiquetas de perfil.

Exemplo:

```
1.2.3.4/32 Deny Generic
2.3.4.5/32 Deny Generic
Profile: Example;Just some generic stuff;Foo;Bar
Origin: BB
```

##### 6.1.5 INTERVALOS DE DATAS PARA ASSINATURAS INDIVIDUAIS

As etiquetas de expiração aplicam-se a uma seção de assinaturas inteira. Para limitar uma única assinatura a um intervalo de datas, adicione `from`, `until` ou ambos ao final da linha da assinatura.

```
# Ativa a partir do início de 1º de janeiro de 2027.
1.2.3.4/32 Deny Generic from 2027.01.01

# Ativa até o início de 1º de fevereiro de 2027.
2.3.4.5/32 Deny Generic until 2027.02.01

# Ativa apenas durante janeiro de 2027.
4.5.6.7/32 Deny Generic from 2027.01.01 until 2027.02.01
```

- As datas devem usar o formato `AAAA.MM.DD` ou `AAAA-MM-DD`.
- Uma assinatura torna-se ativa às 00:00 da sua data `from` e deixa de estar ativa às 00:00 da sua data `until` (a própria data `until` não está incluída). O fuso horário é definido pela diretiva de configuração `general➡timezone`.
- Ao usar ambos, `from` deve ser escrito antes de `until`. Na ordem inversa, `until` não é reconhecido como limite de data e continua a fazer parte do valor de `[Param]`.
- A partir do CIDRAM v4.2.4, os limites de data funcionam com ou sem um valor `[Param]` (por exemplo, `1.2.3.4/32 Whitelist until 2027.02.01`). Nas versões anteriores, são ignorados em assinaturas sem um valor `[Param]`, de modo que uma assinatura `Whitelist` ou `Greylist` com data está sempre ativa. Para essas versões, adicione qualquer palavra como valor de `[Param]` (por exemplo, `1.2.3.4/32 Whitelist Temporary until 2027.02.01`).

As regras auxiliares também suportam limites de data (consulte [datas de início e de expiração das regras auxiliares](#user-content-AUX_DATES)).

#### 6.2 YAML

##### 6.2.0 YAML BÁSICOS

Uma forma simplificada de marcação YAML pode ser usada em arquivos de assinaturas com a finalidade de definir comportamentos e configurações específicos para seções de assinaturas individuais. Isso pode ser útil se você quiser que o valor de suas diretivas de configuração difira para assinaturas individuais e seções de assinaturas (por exemplo, se você quiser fornecer um endereço de e-mail para tickets de suporte aos usuários bloqueados por uma assinatura específica, mas não aos bloqueados por quaisquer outras assinaturas; se você quiser que algumas assinaturas específicas provoquem o redirecionamento de página; se você quiser marcar uma seção de assinaturas para uso com hCaptcha; ou se você quiser registrar tentativas de acesso bloqueadas em arquivos separados para assinaturas individuais e/ou seções de assinaturas).

O uso de marcação YAML nos arquivos de assinaturas é totalmente opcional (isto é, você pode usá-la se quiser, mas não é obrigado), e é capaz de alavancar a maioria (mas não todas) das diretivas de configuração.

Nota: A implementação de marcação YAML no CIDRAM é muito simplista e muito limitada; destina-se a atender às necessidades específicas do CIDRAM de uma maneira que tem a familiaridade da marcação YAML, mas não segue nem está em conformidade com as especificações oficiais (e, portanto, não se comporta da mesma forma que outras implementações mais completas, e pode não ser apropriada para outros projetos).

No CIDRAM, segmentos de marcação YAML são identificados para o script por três hífens ("---") e terminam, junto com as seções de assinaturas que os contêm, em quebras de linha duplas. Um segmento típico de marcação YAML dentro de uma seção de assinaturas consiste em três hífens numa linha imediatamente após a lista de CIDRs e todas as etiquetas, seguidos por uma lista bidimensional de pares chave-valor (primeira dimensão, categorias das diretivas de configuração; segunda dimensão, as diretivas de configuração) indicando quais diretivas de configuração devem ser modificadas (e para quais valores) sempre que uma assinatura nessa seção de assinaturas for desencadeada (veja os exemplos abaixo).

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

#### 6.3 RECURSOS AUXILIARES

##### 6.3.0 IGNORANDO SEÇÕES DE ASSINATURAS

Se você quiser que o CIDRAM ignore completamente algumas seções específicas dentro de qualquer um dos arquivos de assinaturas, pode usar o arquivo `ignore.dat` para especificar quais seções ignorar. Em uma nova linha, escreva `Ignore`, seguido de um espaço, seguido do nome da seção que você quer que o CIDRAM ignore (veja o exemplo abaixo).

```
Ignore Seção 1
```

Isso também pode ser alcançado usando a interface fornecida pela página "lista de seções" do front-end do CIDRAM.

##### 6.3.1 REGRAS AUXILIARES

Se você acha muito complicado escrever seus próprios arquivos de assinaturas ou módulos personalizados, uma alternativa mais simples pode ser usar a interface fornecida pela página "regras auxiliares" do front-end do CIDRAM. Ao selecionar as opções apropriadas e especificar detalhes sobre tipos específicos de solicitações, você pode instruir o CIDRAM sobre como responder a essas solicitações. "Regras auxiliares" são executadas depois que todos os arquivos de assinaturas e módulos já tiverem terminado a execução.

###### 6.3.1.1 CONDIÇÕES DAS REGRAS AUXILIARES

Cada regra auxiliar pode verificar valores de uma solicitação, como o seu endereço IP, agente de usuário, URI, contagem de assinaturas ou motivo do bloqueio. Para cada condição, escolha um método de correspondência e insira um ou mais valores. Uma condição também pode ser invertida escolhendo a sua opção "não é igual a" (≠) em vez da sua opção "é igual a" (=) (com outros métodos de correspondência, estas podem ser exibidas como ≇ e ≅, ou ≉ e ≈). Nos dados das regras auxiliares, são listadas em `But not if matches` e `If matches`, respectivamente.

Os métodos de correspondência disponíveis são:

- **Comparação direta de strings** compara diretamente o valor da condição com o valor fornecido. As comparações numéricas também são suportadas quando o valor fornecido começa com `>`, `>=`, `<` ou `<=` seguido de um número. Alguns exemplos são `>1000`, `>=100`, `<10` e `<=1`. As comparações diretas e numéricas são úteis para valores como `SignatureCount` e `Infractions`.
- **Curingas ao estilo do Windows** usam `*` para corresponder a zero ou mais caracteres. Por exemplo, `Mozilla*Firefox*` corresponde a strings de agente de usuário que contêm tanto o identificador Mozilla como o identificador Firefox. A correspondência diferencia maiúsculas de minúsculas e aplica-se ao valor inteiro. Este método não usa `?` nem outros caracteres curinga.
- **Expressões regulares** usam padrões PHP/PCRE. O padrão deve incluir delimitadores e pode incluir modificadores, por exemplo `/^Cloud service.*$/i`. Os grupos de captura podem ser usados no nome da regra ou no motivo detalhado do bloqueio através de referências retroativas como `\1`.
- **Detectar automaticamente** detecta a sintaxe de expressão regular quando o valor fornecido tem a forma de um padrão delimitado válido. Caso contrário, usa curingas ao estilo do Windows se o valor contiver `*`, ou comparação direta/numérica se não contiver. Use este método quando for provável que os valores de uma regra exijam formatos diferentes, ou selecione explicitamente um método quando for importante uma correspondência previsível e sem ambiguidades.

Os campos de correspondência usam **Motivo do bloqueio** e **Motivo do bloqueio (detalhado)** para diferentes tipos de informação:

- **Motivo do bloqueio** é o motivo curto e cumulativo registrado nos logs. Pode incluir o nome curto do motivo, dados de origem ou do provedor e dados de localização das assinaturas. Por exemplo: `Cloud service ("UK-2 Limited", L19762:F0, [AE])`.
- **Motivo do bloqueio (detalhado)** é a mensagem mais longa destinada a explicar o bloqueio ao usuário. Pode conter texto ou HTML e pode variar de um idioma ou de uma assinatura para outra.

Por exemplo, para corresponder ao prefixo `Cloud service` do motivo detalhado, escolha **Curingas ao estilo do Windows** e insira `Cloud service*`. Para corresponder ao motivo curto apenas por texto exato, escolha **Comparação direta de strings** e insira o motivo curto completo sem o `!` final, porque a interface pode adicionar essa pontuação fora do valor armazenado do campo.

A lógica de correspondência determina se uma regra é acionada:

- **Qualquer** (`Any`) aciona quando pelo menos uma condição `If matches` corresponde. As condições `But not if matches` excluem a regra.
- **Todas** (`All`) exige que cada condição `If matches` corresponda e que nenhuma condição `But not if matches` corresponda.

Uma regra sem condições `If matches` e apenas com condições `But not if matches` também pode funcionar como regra de exclusão com a lógica **Todas**: é acionada se nenhuma das condições excluídas corresponder.

Por exemplo, estes dados de regra auxiliar correspondem a uma solicitação com uma contagem elevada de assinaturas proveniente de um perfil não estrito e bloqueiam-na:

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

A regra combina uma condição de perfil e uma condição numérica `>=3` sobre a contagem de assinaturas. Como usa a lógica **Todas**, ambas as condições têm de corresponder.

###### 6.3.1.2 <a name="AUX_DATES"></a>DATAS DE INÍCIO E DE EXPIRAÇÃO DAS REGRAS AUXILIARES

A uma regra auxiliar pode opcionalmente ser atribuída uma data de início, uma data de expiração ou ambas. Na página das regras auxiliares, são os campos que indicam quando a regra deve começar e quando deve expirar. Nos dados das regras auxiliares, chamam-se `From` e `Expiry`:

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

Tal como nos limites de data das assinaturas, o formato é `AAAA.MM.DD` ou `AAAA-MM-DD`, e a regra está ativa desde o início da data `From` até o início da data `Expiry`.

*`Method` define o método de correspondência: `RegEx` para expressões regulares, `WinEx` para curingas ao estilo do Windows, ou `Auto` para detecção automática. Quando omitido, é usada a comparação direta de strings.*

###### 6.3.1.3 GRUPOS DE CAPTURA E REFERÊNCIAS RETROATIVAS

O texto capturado por uma expressão regular pode ser inserido no nome da regra (que passa a ser o motivo curto) e no motivo detalhado do bloqueio. Use `\1` para o primeiro grupo de captura, `\2` para o segundo, e assim por diante.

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

Para uma solicitação com o agente de usuário `Mozilla EvilBot/2.1`, o motivo curto é `Unwanted agent EvilBot` e o motivo detalhado é `Requests from EvilBot (version 2.1) aren't permitted.`.

A condição que fornece o texto capturado depende da lógica de correspondência:

- **Qualquer** (`Any`): a primeira condição que corresponde fornece o texto capturado.
- **Todas** (`All`): apenas a condição avaliada em último lugar fornece o texto capturado. O CIDRAM avalia as condições numa ordem fixa própria, não na ordem em que estão escritas na regra (por exemplo, a query é avaliada antes do referrer, que é avaliado antes do agente de usuário). Se a condição avaliada em último lugar não for uma expressão regular com grupos de captura, as referências retroativas não são substituídas.

O texto capturado vem da solicitação e, portanto, pode ser escolhido por quem a envia. A partir do CIDRAM v4.2.4, os caracteres especiais de HTML no texto capturado são escapados (por isso podem aparecer como entidades, como `&lt;`, nos logs). As versões anteriores inserem o texto capturado tal como está, inclusive na página exibida aos usuários bloqueados. Em qualquer dos casos, é melhor restringir os grupos de captura aos caracteres esperados (como `[0-9.]+`), em vez de capturar qualquer coisa (como `.+`).

###### 6.3.1.4 <a name="AUX_EMAIL"></a>NOTIFICAÇÕES POR E-MAIL

Uma regra auxiliar pode enviar um e-mail para você quando for acionada.

1. Instale o componente PHPMailer através da página de atualizações do front-end e preencha as suas diretivas de configuração.
2. Preencha tanto `general➡email_notification_address` como `general➡email_notification_name`. Nenhuma notificação é gerada se qualquer um deles estiver vazio.
3. Na página das regras auxiliares, ative para a regra a opção **Envie notificação de desencadeamento para o endereço de e-mail configurado para notificações**. Nos dados das regras auxiliares, isto corresponde a `Email: true`.
4. Mantenha ativada a etapa **Processar a fila de notificações de desencadeamento por e-mail** em `general➡stages`.

A diretiva `general➡email_notification_when` controla quando as notificações são enviadas:

Valor | Comportamento
:--|:--
`Immediately` | Um e-mail é enviado para cada solicitação que desencadeia uma notificação.
`After24Hours` | As notificações são colocadas em fila e enviadas agrupadas pela primeira solicitação processada pelo menos 24 horas após o envio anterior.
`ManuallyOnly` | As notificações permanecem em fila até serem desencadeadas manualmente.

*Aviso: `Immediately` não tem limite de frequência. Uma regra que corresponde com frequência pode gerar um volume muito grande de e-mails. Use-o apenas para regras que se espera que correspondam raramente.*

Cada notificação inclui detalhes da solicitação, incluindo o seu endereço IP completo, mesmo quando a pseudonimização de endereços IP está ativada.

**Desencadear manualmente as notificações em fila.** As notificações em fila também podem ser enviadas a partir do seu próprio script PHP, por exemplo, via cron. Isto funciona tanto com `After24Hours` como com `ManuallyOnly`.

```PHP
<?php
require_once '/path/to/the/vault/directory/loader.php';
$CIDRAM = new \CIDRAM\CIDRAM\Core();
$CIDRAM->initialiseCache();
$CIDRAM->manuallyTrigger();
```

Antes do CIDRAM v4.2.4, `initialiseCache` tem de ser chamado antes de `manuallyTrigger` (as versões posteriores fazem-no automaticamente). Se o seu arquivo de configuração ou de cache não estiver na localização padrão (por exemplo, ao usar um arquivo de configuração separado para cada domínio), passe os respectivos caminhos ao construtor: `new \CIDRAM\CIDRAM\Core($ConfigurationPath, $CachePath)`.

Com `ManuallyOnly`, a fila é descartada se passarem sete dias sem que uma nova notificação seja adicionada, por isso agende a execução do script com mais frequência do que isso (por exemplo, diariamente):

```
0 6 * * * php /path/to/your/send-notifications.php
```

###### 6.3.1.5 WEBHOOKS

Um webhook é uma URL para a qual o CIDRAM envia dados quando uma regra é acionada, e que pode ser usada para notificar outro software sobre o evento. Na página das regras auxiliares, use **Adicione um webhook**. Nos dados das regras auxiliares:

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

- O CIDRAM envia uma solicitação `POST` contendo informações sobre a solicitação, como `ID`, `DateTime`, `IPAddr`, `UA`, `rURI`, `SignatureCount` e `WhyReason`.
- Os marcadores de posição como `{IPAddr}` ou `{UA}` na URL são substituídos pelos valores correspondentes (codificados para URL).
- Os webhooks aplicam-se independentemente de a solicitação ser bloqueada ou não.
- A etapa **Executar webhooks** tem de estar ativada em `general➡stages` (está ativada por padrão).
- Os webhooks são chamados durante o processamento da solicitação do visitante, por isso um endpoint lento atrasa a resposta. O tempo limite padrão é definido por `general➡default_timeout`.
- Os dados enviados incluem o endereço IP completo do visitante, mesmo quando a pseudonimização de endereços IP está ativada. Envie-os apenas para endpoints em que confie, de preferência via HTTPS, e leve em conta as suas obrigações em matéria de privacidade.

As seções de assinaturas também podem definir um webhook, através de [YAML](#user-content-SECTION6):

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

`Params` adiciona campos extras aos dados enviados, e os marcadores de posição nos seus valores são substituídos pelos valores correspondentes. Requer o CIDRAM v4.2.4 ou posterior (nas versões anteriores, usá-lo causa um erro fatal).

##### 6.3.2 SALVAR E ATIVAR ARQUIVOS DE ASSINATURAS PERSONALIZADOS

Para CIDRAM v2 e anteriores, no vault, você encontrará dois arquivos: `ipv4_custom.dat.RenameMe` e `ipv6_custom.dat.RenameMe`. Você pode salvar assinaturas personalizadas nesses arquivos ou, se preferir, pode criar novos arquivos para suas assinaturas personalizadas, nomeando-os como desejar. Para CIDRAM v2 e anteriores, os arquivos de assinaturas personalizados devem ser salvos na raiz do diretório do vault.

Para CIDRAM v3 e posteriores, não existem arquivos predefinidos para assinaturas personalizadas, mas você pode criar novos arquivos para suas assinaturas personalizadas, nomeando-os como desejar. Para CIDRAM v3 e posteriores, os arquivos de assinaturas personalizados devem ser salvos no diretório "signatures" preparado na sua instalação do CIDRAM.

Para "ativar" arquivos de assinaturas personalizados, eles devem ser referenciados nas diretivas de configuração "ipv4" ou "ipv6" do seu arquivo de configuração (dependendo se os arquivos de assinaturas personalizados se destinam a assinaturas IPv4 ou IPv6).

Para CIDRAM v2 e anteriores, "ipv4" e "ipv6" são encontrados na categoria de configuração "signatures".

Para CIDRAM v3 e posteriores, "ipv4" e "ipv6" são encontrados na categoria de configuração "components".

#### 6.4 <a name="MODULE_BASICS"></a>NOÇÕES BÁSICAS (PARA MÓDULOS)

Os módulos podem ser usados para ampliar a funcionalidade do CIDRAM, executar tarefas adicionais, ou processar lógica adicional.

Como os módulos são escritos como arquivos PHP, se você estiver suficientemente familiarizado com a base de código do CIDRAM, pode estruturar seus módulos e escrever as assinaturas do módulo como quiser (dentro do que é possível com PHP).

*Nota: Se você não está confortável trabalhando com código PHP, não é recomendável escrever seus próprios módulos.*

O CIDRAM fornece algumas funcionalidades para uso pelos módulos, o que deve tornar mais simples e fácil escrever seus próprios módulos. As informações sobre essas funcionalidades são descritas abaixo.

#### 6.5 FUNCIONALIDADE DO MÓDULO

##### 6.5.0 "$this->trigger"

As assinaturas do módulo geralmente são escritas com `$this->trigger`. Na maioria dos casos, esse método será mais importante do que qualquer outra coisa com a finalidade de escrever módulos.

`$this->trigger` aceita 4 parâmetros: `$Condition`, `$ReasonShort`, `$ReasonLong` (opcional), e `$DefineOptions` (opcional).

O valor de verdade de `$Condition` é avaliado e, se for true (verdadeiro), a assinatura é "desencadeada". Se for false (falso), a assinatura *não* é "desencadeada". `$Condition` tipicamente contém código PHP para avaliar uma condição que deve fazer com que uma solicitação seja bloqueada.

`$ReasonShort` é citado no campo "Motivo do bloqueio" quando a assinatura é "desencadeada".

`$ReasonLong` é uma mensagem opcional a ser exibida ao usuário/cliente quando ele é bloqueado, para explicar por que foi bloqueado. Usa a mensagem padrão "Acesso negado" quando omitida.

`$DefineOptions` é um array opcional contendo pares de chave/valor, usada para definir opções de configuração específicas para a instância de solicitação. As opções de configuração serão aplicadas quando a assinatura é "desencadeada".

`$this->trigger` retorna true (verdadeiro) quando a assinatura é "desencadeada", e false (falso) quando não é.

##### 6.5.1 "$this->bypass"

Os bypasses de assinatura geralmente são escritos com `$this->bypass`.

`$this->bypass` aceita 3 parâmetros: `$Condition`, `$ReasonShort`, e `$DefineOptions` (opcional).

O valor de verdade de `$Condition` é avaliado e, se for true (verdadeiro), o bypass é "desencadeado". Se for false (falso), o bypass *não* é "desencadeado". `$Condition` tipicamente contém código PHP para avaliar uma condição que *não* deve fazer com que uma solicitação seja bloqueada.

`$ReasonShort` é citado no campo "Motivo do bloqueio" quando o bypass é "desencadeado".

`$DefineOptions` é um array opcional contendo pares de chave/valor, usada para definir opções de configuração específicas para a instância de solicitação. As opções de configuração serão aplicadas quando o bypass é "desencadeado".

`$this->bypass` retorna true (verdadeiro) quando o bypass é "desencadeado", e false (falso) quando não é.

##### 6.5.2 "$this->dnsReverse"

Isso pode ser usado para buscar o nome do host de um endereço IP. Se você quiser criar um módulo para bloquear nomes de host, este método pode ser útil.

Exemplo:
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

#### 6.6 VARIÁVEIS DE MÓDULO

Os módulos são executados dentro do seu próprio escopo, e quaisquer variáveis definidas por um módulo não serão acessíveis a outros módulos nem ao script pai, a menos que estejam armazenadas no array `$CIDRAM` (todo o resto é liberado após a conclusão do módulo).

Abaixo estão algumas das variáveis comuns que podem ser úteis para o seu módulo:

Variável | Descrição
----|----
`$this->BlockInfo['DateTime']` | A data e a hora atuais.
`$this->BlockInfo['IPAddr']` | O endereço IP para a solicitação atual.
`$this->BlockInfo['IPAddrResolved']` | Se o endereço IP da solicitação atual for um endereço 6to4, Teredo, ou ISATAP, esse endereço será resolvido para seu equivalente IPv4. Caso contrário, o endereço IP para a solicitação atual.
`$this->BlockInfo['ScriptIdent']` | Versão do CIDRAM.
`$this->BlockInfo['Query']` | A consulta para a solicitação atual.
`$this->BlockInfo['Referrer']` | O referrer da solicitação atual (se houver).
`$this->BlockInfo['UA']` | O agente do usuário (user agent) para a solicitação atual.
`$this->BlockInfo['UALC']` | O agente do usuário (user agent) para a solicitação atual (em minúsculas).
`$this->BlockInfo['ReasonMessage']` | A mensagem a ser exibida para o usuário/cliente da solicitação atual se eles estiverem bloqueados.
`$this->BlockInfo['SignatureCount']` | O número de assinaturas desencadeadas para a solicitação atual.
`$this->BlockInfo['Signatures']` | Informações de referência para qualquer assinatura desencadeada para a solicitação atual.
`$this->BlockInfo['WhyReason']` | Informações de referência para qualquer assinatura desencadeada para a solicitação atual.
`$this->BlockInfo['Request_Method']` | O método de solicitação para a solicitação atual.
`$this->BlockInfo['Protocol']` | O protocolo para a solicitação atual.

#### 6.7 <a name="REPORTING"></a>RELATÓRIOS

Os módulos podem reportar endereços IP e podem registrar "manipuladores de relatórios" para decidir o que acontece com esses relatórios (por exemplo, enviá-los para um serviço externo).

##### 6.7.0 ENVIAR UM RELATÓRIO

`$this->Reporter->report` aceita 3 parâmetros: `$Categories` (um inteiro ou um array de inteiros), `$Comments` (uma string ou um array de strings) e `$IP` (o endereço IP reportado). Os números de categoria seguem as [categorias de denúncia do AbuseIPDB](https://www.abuseipdb.com/categories).

Os relatórios sobre o mesmo endereço IP são combinados durante uma solicitação.

##### 6.7.1 REGISTRAR UM MANIPULADOR DE RELATÓRIOS

`$this->Reporter->addHandler` aceita um callable, que recebe 2 parâmetros:

- `array $Report`, contendo `Categories` (um array de números de categoria), `Comments` (uma única string, começando por `Automated report` seguido da data e hora) e `IP`.
- `string $DateTime`, a hora do relatório no formato ISO 8601.

Este módulo de exemplo bloqueia solicitações a um arquivo específico, reporta-as e grava cada relatório num arquivo:

```PHP
<?php
$this->Reporter->addHandler(function (array $Report, string $DateTime) {
    \file_put_contents($this->Vault . 'my-reports.log', $Report['IP'] . ' ' . $Report['Comments'] . "\n", \FILE_APPEND);
});

if ($this->trigger(\strpos($this->BlockInfo['rURI'], '/secret.sql') !== false, 'Probe')) {
    $this->Reporter->report([15, 21], ['Probe for SQL dumps detected.'], $this->BlockInfo['IPAddr']);
}
```

##### 6.7.2 QUANDO OS MANIPULADORES SÃO CHAMADOS

Os manipuladores são chamados uma vez por cada endereço IP reportado, depois de os módulos e as regras auxiliares terminarem a execução. Observe:

- Um relatório só é passado aos manipuladores se tiver pelo menos uma categoria e pelo menos um comentário.
- Nenhum manipulador é chamado para solicitações em whitelist, quando uma regra auxiliar suprime os relatórios ou quando a etapa **Enviar denúncias** está desativada.
- Quando nenhum manipulador está registrado, os relatórios não são enviados para lugar nenhum. Se `logging➡report_log` estiver definido, os relatórios com comentários continuam a ser registrados em log (marcados como com falha).

#### 6.8 <a name="READING_IP_TRACKING"></a>LER DADOS DE RASTREAMENTO DE IP A PARTIR DE OUTRO CÓDIGO PHP

Outro código PHP pode ler os dados de rastreamento de IP do CIDRAM através do seu cache (CIDRAM v4+):

```PHP
<?php
require_once '/path/to/the/vault/directory/loader.php';
$CIDRAM = new \CIDRAM\CIDRAM\Core();
$CIDRAM->initialiseCache();

// O número de infrações de um endereço IP, ou false se não estiver a ser rastreado.
$Infractions = $CIDRAM->Cache->getEntry('Tracking-192.0.2.1');

// Todos os endereços IP rastreados.
$Entries = $CIDRAM->Cache->getAllEntriesWhere('~^Tracking-(?!.*-MinimumTime$)(.+)$~', '\1');
foreach ($Entries as $IPAddr => $Entry) {
    echo $IPAddr . ': ' . $Entry['Data'] . ' infractions, expires ' . date('c', $Entry['Time']) . "\n";
}
```

Um endereço IP é banido quando o seu número de infrações atinge `signatures➡infraction_limit`. Se o seu arquivo de configuração ou de cache não estiver na localização padrão, passe os respectivos caminhos ao construtor, conforme descrito para as [notificações por e-mail](#user-content-AUX_EMAIL).

---


### 7. <a name="SECTION7"></a>PROBLEMAS DE COMPATIBILIDADE CONHECIDOS

Os seguintes pacotes e produtos foram considerados incompatíveis com o CIDRAM:
- __[Endurance Page Cache](https://github.com/CIDRAM/CIDRAM/issues/52)__
- __[Mix.com](https://github.com/CIDRAM/CIDRAM/issues/80)__

Os módulos foram disponibilizados para garantir que os seguintes pacotes e produtos sejam compatíveis com o CIDRAM:
- __[BunnyCDN](https://github.com/CIDRAM/CIDRAM/issues/56)__
- __[Quic cloud](https://wordpress.org/support/topic/quic-dot-cloud-requires-all-ips-allowed/)__

*Veja também: [Gráficos de Compatibilidade](https://maikuolan.github.io/Compatibility-Charts/).*

---


### 8. <a name="SECTION8"></a>PERGUNTAS FREQUENTES (FAQ)

- [CIDRAM pode bloquear países inteiros?](#user-content-BLOCK_ENTIRE_COUNTRIES)
- [Com que frequência as assinaturas são atualizadas?](#user-content-SIGNATURE_UPDATE_FREQUENCY)
- [Encontrei um problema ao usar o CIDRAM e não sei o que fazer! Ajude-me!](#user-content-ENCOUNTERED_PROBLEM_WHAT_TO_DO)
- [Fui bloqueado pelo CIDRAM em um site que quero visitar! Ajude-me!](#user-content-BLOCKED_WHAT_TO_DO)
- [Eu me bloqueei, ou fiquei sem acesso à minha própria instalação do CIDRAM! Como posso recuperar o acesso?](#user-content-RECOVERY)
- [Quero usar o CIDRAM v2~v4 com uma versão do PHP anterior à 7.2. Você pode ajudar?](#user-content-MINIMUM_PHP_VERSION_V3)
- [Posso usar uma única instalação do CIDRAM para proteger vários domínios?](#user-content-PROTECT_MULTIPLE_DOMAINS)
- [Não quero perder tempo instalando isto e fazendo funcionar no meu site. Posso pagar você para fazer isso por mim?](#user-content-PAY_YOU_TO_DO_IT)
- [Posso contratar você ou qualquer um dos desenvolvedores deste projeto para trabalho privado?](#user-content-HIRE_FOR_PRIVATE_WORK)
- [Preciso de modificações especializadas, personalizações, etc. Você pode ajudar?](#user-content-SPECIALIST_MODIFICATIONS)
- [Sou desenvolvedor, designer de sites ou programador. Posso aceitar ou oferecer trabalho relacionado a este projeto?](#user-content-ACCEPT_OR_OFFER_WORK)
- [Quero contribuir para o projeto. Posso fazer isso?](#user-content-WANT_TO_CONTRIBUTE)
- [Posso usar o cron para atualizar automaticamente?](#user-content-CRON_TO_UPDATE_AUTOMATICALLY)
- [O que são "infrações"?](#user-content-WHAT_ARE_INFRACTIONS)
- [O CIDRAM pode bloquear nomes de host?](#user-content-BLOCK_HOSTNAMES)
- [O que posso usar para "default_dns"?](#user-content-WHAT_CAN_I_USE_FOR_DEFAULT_DNS)
- [Posso usar o CIDRAM para proteger outras coisas além de sites (por exemplo, servidores de e-mail, FTP, SSH, IRC, etc.)?](#user-content-PROTECT_OTHER_THINGS)
- [Ocorrerão problemas se eu usar o CIDRAM junto com CDNs ou serviços de cache?](#user-content-CDN_CACHING_PROBLEMS)
- [O CIDRAM protegerá meu site contra ataques DDoS?](#user-content-DDOS_ATTACKS)
- [Quando ativo ou desativo módulos ou arquivos de assinaturas pela página de atualizações, eles são classificados em ordem alfanumérica na configuração. Posso mudar a maneira como são classificados?](#user-content-CHANGE_COMPONENT_SORT_ORDER)
- [O que é um "PDO DSN"? Como posso usar o PDO com o CIDRAM?](#user-content-HOW_TO_USE_PDO)
- [O CIDRAM está bloqueando meus cronjobs. Como posso corrigir isso?](#user-content-BLOCK_CRON)
- [O que significam "dentro do limite de assinaturas" e "marcada para uso" no caso dos CAPTCHAs?](#user-content-SIGNATURE_LIMIT_AND_MARKED)

#### <a name="BLOCK_ENTIRE_COUNTRIES"></a>CIDRAM pode bloquear países inteiros?

Sim. A maneira mais fácil de fazer isso seria instalando o módulo BGPView ou o módulo IP-API e configurando-o de acordo com suas necessidades.

#### <a name="SIGNATURE_UPDATE_FREQUENCY"></a>Com que frequência as assinaturas são atualizadas?

A frequência das atualizações varia de acordo com os arquivos de assinaturas em questão. Em geral, todos os mantenedores de arquivos de assinaturas do CIDRAM procuram manter suas assinaturas o mais atualizadas possível, mas, como todos temos outros compromissos e vidas fora do projeto, e como nenhum de nós é remunerado pelo trabalho dedicado ao projeto, não é possível garantir um cronograma de atualização preciso. Geralmente, as assinaturas são atualizadas sempre que há tempo suficiente para isso, e os mantenedores procuram priorizar com base na necessidade e na frequência com que ocorrem mudanças nos intervalos. A ajuda é sempre bem-vinda, se você estiver disposto a oferecê-la.

#### <a name="ENCOUNTERED_PROBLEM_WHAT_TO_DO"></a>Encontrei um problema ao usar o CIDRAM e não sei o que fazer! Ajude-me!

- Você está usando a versão mais recente do software? Você está usando as versões mais recentes de seus arquivos de assinaturas? Se a resposta a qualquer uma destas duas perguntas for não, tente atualizar tudo primeiro, e verifique se o problema persiste. Se persistir, continue lendo.
- Você já examinou toda a documentação? Se não, por favor, faça isso. Se o problema não puder ser resolvido usando a documentação, continue lendo.
- Você já examinou a **[página de issues](https://github.com/CIDRAM/CIDRAM/issues)**, para ver se o problema foi mencionado antes? Se já foi, verifique se foram fornecidas sugestões, ideias e/ou soluções e siga-as conforme necessário para tentar resolver o problema.
- Se o problema ainda persistir, procure ajuda criando uma nova issue na página de issues.

#### <a name="BLOCKED_WHAT_TO_DO"></a>Fui bloqueado pelo CIDRAM em um site que quero visitar! Ajude-me!

O CIDRAM fornece aos proprietários de sites um meio de bloquear tráfego indesejável, mas cabe aos proprietários dos sites decidir por si mesmos como querem usar o CIDRAM. No caso de falsos positivos relacionados aos arquivos de assinaturas normalmente incluídos no CIDRAM, podem ser feitas correções; mas, para ser desbloqueado em sites específicos, você precisará entrar em contato com os proprietários dos sites em questão. Quando correções são feitas, eles precisarão, no mínimo, atualizar seus arquivos de assinaturas e/ou sua instalação; em outros casos (por exemplo, quando modificaram sua instalação, criaram assinaturas personalizadas, etc.), a responsabilidade de resolver o problema é inteiramente deles, pois está fora do nosso controle.

#### <a name="RECOVERY"></a>Eu me bloqueei, ou fiquei sem acesso à minha própria instalação do CIDRAM! Como posso recuperar o acesso?

*Esta entrada é para proprietários de sites e administradores. Se você é um visitante que foi bloqueado no site de outra pessoa, consulte [a entrada acima](#user-content-BLOCKED_WHAT_TO_DO).*

Escolha a situação que melhor descreve a sua.

__Estou bloqueado no meu site, mas ainda consigo acessar o front-end.__ O ponto de entrada do front-end normalmente não é protegido (consulte a seção 4.1), portanto você geralmente ainda consegue fazer login.
- Use a página "Teste IP" para testar seu endereço IP. O campo "Motivo do bloqueio" mostrará por que ele está sendo bloqueado.
- Se seu endereço IP foi banido por causa de infrações, abra a página "Monitoração IP" e cancele a entrada dele (consulte também [O que são "infrações"?](#user-content-WHAT_ARE_INFRACTIONS)).
- Caso contrário, crie na página "Regras auxiliares" uma regra que use a ação "coloque a solicitação na lista branca", com uma condição para seu endereço IP.

__Estou bloqueado e não consigo acessar o front-end.__
- Tente acessar o front-end a partir de outro endereço IP (por exemplo, por dados móveis ou outra rede) e depois continue como acima. Observe que uma VPN também pode estar bloqueada.
- Como alternativa, você pode colocar seu endereço IP na lista branca editando arquivos diretamente. Crie no diretório "signatures" um novo arquivo de assinaturas personalizado contendo uma linha como `203.0.113.45/32 Whitelist` (com seu próprio endereço IP; para IPv6, use `/128`) e cite-o na diretiva `ipv4` (ou `ipv6`) da categoria `components` do seu arquivo de configuração (consulte a seção 6.3.2).

__Estou sem acesso ao front-end por causa de muitas tentativas de login malsucedidas__ ("Número máximo de tentativas de login foi excedido"). Após `frontend➡max_login_attempts` tentativas malsucedidas (padrão = 5), o CIDRAM recusa novas tentativas de login a partir desse endereço IP por pelo menos um dia (mais tempo se você definiu `max_login_attempts` acima do valor padrão).
- Você pode esperar ou fazer login a partir de outro endereço IP.
- Como alternativa, limpe o cache. Se você usa cache em arquivo simples (flatfile; o padrão quando nenhum outro cache é usado), exclua o arquivo `cache.dat` do seu vault. Isso também descarta outros dados em cache (por exemplo, estatísticas e monitoração de IP), o que não afeta o funcionamento. Se você usa APCu, Memcached, Redis ou PDO, exclua do cache em questão, conforme sua configuração, as entradas que começam com o valor de `supplementary_cache_options➡prefix` (padrão = `CIDRAM_`), ou limpe esse cache.

__Esqueci minha senha do front-end.__ As contas do front-end são armazenadas no seu arquivo de configuração, como entradas chamadas `user.` seguido do nome de usuário, cada uma contendo um hash de senha e um valor de permissões (`1` significa acesso completo). Para substituir uma senha, gere um novo hash (por exemplo, com o comando abaixo) e substitua o valor de `password` na entrada pelo resultado. Altere-a novamente o quanto antes para algo que só você conheça, e não deixe a senha padrão no lugar.

```
php -r 'echo password_hash("sua-nova-senha", PASSWORD_DEFAULT), "\n";'
```

__Meu arquivo de configuração está ausente, corrompido ou foi sobrescrito (por exemplo, por uma atualização).__
- O CIDRAM continua funcionando com os valores padrão de `defaults.yml`, mas suas personalizações não serão aplicadas e ninguém conseguirá fazer login no front-end: por motivos de segurança, o login padrão `admin`/`password` não está incluído em `defaults.yml`.
- Se você tem um backup (por exemplo, um exportado pela página "Backup"), restaure-o. Caso contrário, crie no seu vault um novo `config.yml` contendo apenas uma entrada de conta, como abaixo (substituindo o hash pelo seu), depois faça login e reconfigure conforme necessário:

```YAML
user.admin:
 password: "$2y$10$..."
 permissions: 1
```

- Se o próprio `defaults.yml` estiver ausente ou ilegível, o CIDRAM para de funcionar por completo e exibe "[CIDRAM] Can't read the defaults file! Can't continue until this is resolved." (somente em inglês). Restaure `defaults.yml` a partir de uma cópia nova da mesma versão do pacote.
- Para evitar essa situação, exporte um backup da sua configuração antes de atualizar ou fazer alterações importantes.

__Testar pela linha de comando.__ Se você não consegue usar o front-end, ainda pode verificar se um endereço IP está bloqueado usando o modo CLI. Crie um script com o conteúdo a seguir, execute-o no seu terminal (por exemplo, `php /path/to/script.php`) e digite `test` seguido do endereço IP (o modo CLI não pode ser acessado por meio de um servidor web).

```PHP
<?php
require_once '/path/to/the/vault/directory/loader.php';
(new \CIDRAM\CIDRAM\FrontEnd())->cli();
```

__Como último recurso__, você pode remover ou comentar temporariamente seu ponto de entrada protetor (por exemplo, a entrada `auto_prepend_file`, ou o código que chama o método "protect") para que o CIDRAM deixe de bloquear qualquer coisa enquanto você resolve o problema. Seu site ficará sem proteção até que você o restaure.

Se sua situação não está coberta aqui, ou se você precisa de mais esclarecimentos, crie uma nova issue na **[página de issues](https://github.com/CIDRAM/CIDRAM/issues)**.
#### <a name="MINIMUM_PHP_VERSION_V3"></a>Quero usar o CIDRAM v2~v4 com uma versão do PHP anterior à 7.2. Você pode ajudar?

Não. PHP≥7.2 é um requisito mínimo para o CIDRAM v2~v4.

*Veja também: [Gráficos de Compatibilidade](https://maikuolan.github.io/Compatibility-Charts/).*

#### <a name="PROTECT_MULTIPLE_DOMAINS"></a>Posso usar uma única instalação do CIDRAM para proteger vários domínios?

Sim. As instalações do CIDRAM não estão naturalmente vinculadas a domínios específicos e, portanto, podem ser usadas para proteger vários domínios. Geralmente, chamamos de "instalações de domínio único" as instalações do CIDRAM que protegem apenas um domínio, e de "instalações multidomínio" as que protegem vários domínios e/ou subdomínios. Se você opera uma instalação multidomínio e precisa usar conjuntos diferentes de arquivos de assinaturas para domínios diferentes, ou precisa que o CIDRAM seja configurado de forma diferente para domínios diferentes, isso é possível. Depois de carregar o arquivo de configuração (`config.yml`), o CIDRAM verifica a existência de um "arquivo de sobreposição de configuração" específico para o domínio (ou subdomínio) que está sendo solicitado (`o-domínio-que-está-sendo-solicitado.tld.config.yml`) e, se encontrar um, quaisquer valores de configuração definidos por ele serão usados na instância em execução em vez dos valores definidos pelo arquivo de configuração. Os arquivos de sobreposição de configuração são idênticos ao arquivo de configuração e, a seu critério, podem conter o conjunto completo de todas as diretivas de configuração disponíveis no CIDRAM, ou apenas a pequena parte que difere dos valores normalmente definidos pelo arquivo de configuração. Os arquivos de sobreposição de configuração são nomeados de acordo com o domínio a que se destinam (por exemplo, se você precisar de um arquivo de sobreposição de configuração para o domínio `https://www.some-domain.tld/`, ele deve ser nomeado `some-domain.tld.config.yml` e colocado no vault, ao lado do arquivo de configuração `config.yml`). O nome de domínio da instância em execução é derivado do cabeçalho `HTTP_HOST` da solicitação; "www" é ignorado.

#### <a name="PAY_YOU_TO_DO_IT"></a>Não quero perder tempo instalando isto e fazendo funcionar no meu site. Posso pagar você para fazer isso por mim?

Talvez. Isso é avaliado caso a caso. Diga-nos do que você precisa e o que está oferecendo, e avisaremos se podemos ajudar.

#### <a name="HIRE_FOR_PRIVATE_WORK"></a>Posso contratar você ou qualquer um dos desenvolvedores deste projeto para trabalho privado?

*Veja a resposta anterior.*

#### <a name="SPECIALIST_MODIFICATIONS"></a>Preciso de modificações especializadas, personalizações, etc. Você pode ajudar?

*Veja a resposta anterior.*

#### <a name="ACCEPT_OR_OFFER_WORK"></a>Sou desenvolvedor, designer de sites ou programador. Posso aceitar ou oferecer trabalho relacionado a este projeto?

Sim. Nossa licença não proíbe isso.

#### <a name="WANT_TO_CONTRIBUTE"></a>Quero contribuir para o projeto. Posso fazer isso?

Sim. As contribuições para o projeto são muito bem-vindas. Consulte "CONTRIBUTING.md" para obter mais informações.

#### <a name="CRON_TO_UPDATE_AUTOMATICALLY"></a>Posso usar o cron para atualizar automaticamente?

Sim. Uma API é integrada no front-end para interagir com a página de atualizações por meio de scripts externos. Um script separado, "[Cronable](https://github.com/Maikuolan/Cronable)", está disponível, e pode ser usado pelo seu gerenciador de cron ou agendador de cron para atualizar automaticamente este e outros pacotes suportados (este script fornece sua própria documentação).

#### <a name="WHAT_ARE_INFRACTIONS"></a>O que são "infrações"?

"Contagem de assinaturas" e "infrações" referem-se à gravidade e ao número de assinaturas acionadas durante uma solicitação específica, seja por causa de arquivos de assinaturas, módulos, regras auxiliares ou outros meios; mas, enquanto a "contagem de assinaturas" não persiste além dessa solicitação específica, as "infrações" podem persistir por qualquer número de solicitações, pelo tempo determinado por `default_tracktime`.

Isso fornece um mecanismo para garantir que solicitações de fontes potencialmente perigosas possam ser bloqueadas em solicitações posteriores da mesma fonte, quando ela já tiver sido bloqueada durante uma solicitação anterior por ter acumulado um número suficiente de infrações.

#### <a name="BLOCK_HOSTNAMES"></a>O CIDRAM pode bloquear nomes de host?

Sim. Isso pode ser feito criando uma regra auxiliar ou um módulo personalizado.

![Uma regra auxiliar para bloquear nomes de host](https://raw.githubusercontent.com/CIDRAM/Docs/master/assets/auxrule_block_hostname.png)

#### <a name="WHAT_CAN_I_USE_FOR_DEFAULT_DNS"></a>O que posso usar para "default_dns"?

Geralmente, o IP de qualquer servidor DNS confiável deve ser suficiente. Se você está procurando sugestões, [public-dns.info](https://public-dns.info/) e [OpenNIC](https://servers.opennic.org/) fornecem listas extensas de servidores DNS públicos conhecidos. Como alternativa, consulte a tabela abaixo:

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

*Nota: Não faço nenhuma declaração nem dou qualquer garantia quanto às práticas de privacidade, segurança, eficácia ou confiabilidade de quaisquer serviços de DNS, listados ou não. Faça sua própria pesquisa antes de tomar decisões sobre eles.*

#### <a name="PROTECT_OTHER_THINGS"></a>Posso usar o CIDRAM para proteger outras coisas além de sites (por exemplo, servidores de e-mail, FTP, SSH, IRC, etc.)?

Legalmente é possível, mas não é recomendado, por razões técnicas e práticas. Nossa licença não limita as tecnologias em que o CIDRAM pode ser implementado, mas o CIDRAM é um WAF (Web Application Firewall) e sempre foi concebido para proteger sites. Como não foi projetado com outras tecnologias em mente, é improvável que seja eficaz ou ofereça proteção confiável para elas, a implementação provavelmente será difícil e o risco de falsos positivos e de detecções perdidas é muito alto.

#### <a name="CDN_CACHING_PROBLEMS"></a>Ocorrerão problemas se eu usar o CIDRAM junto com CDNs ou serviços de cache?

Talvez. Isso depende da natureza do serviço em questão e de como você o utiliza. Geralmente, se você armazena em cache apenas recursos estáticos (imagens, CSS, etc.; qualquer coisa que geralmente não muda com o tempo), não deve haver problemas. No entanto, pode haver problemas se você armazenar em cache dados que normalmente seriam gerados dinamicamente sob demanda, ou se armazenar em cache os resultados de solicitações POST (isso tornaria seu site e seu ambiente essencialmente estáticos, e é improvável que o CIDRAM ofereça algum benefício significativo em um ambiente obrigatoriamente estático). Também pode haver requisitos de configuração específicos para o CIDRAM, dependendo do CDN ou serviço de cache que você está usando (você precisará garantir que o CIDRAM esteja configurado corretamente para o CDN ou serviço de cache específico). Configurar o CIDRAM incorretamente pode levar a falsos positivos e detecções perdidas significativos.

#### <a name="DDOS_ATTACKS"></a>O CIDRAM protegerá meu site contra ataques DDoS?

Resposta curta: Não.

Resposta um pouco mais longa: o CIDRAM ajuda a reduzir o impacto que o tráfego indesejado pode ter em seu site (reduzindo assim seus custos de largura de banda), a reduzir o impacto que ele pode ter em seu hardware (por exemplo, a capacidade do seu servidor de processar e atender solicitações) e pode ajudar a reduzir vários outros possíveis efeitos negativos associados ao tráfego indesejado. No entanto, há duas coisas importantes a ter em mente para entender essa questão.

Em primeiro lugar, o CIDRAM é um pacote PHP e, portanto, opera na máquina em que o PHP está instalado. Isso significa que o CIDRAM só pode ver e bloquear uma solicitação *depois* que o servidor já a recebeu. Em segundo lugar, a [mitigação de DDoS](https://pt.wikipedia.org/wiki/Mitiga%C3%A7%C3%A3o_de_ataques_DDoS) eficaz deve filtrar as solicitações *antes* que elas cheguem ao servidor alvo do ataque. Idealmente, os ataques DDoS devem ser detectados e mitigados por soluções capazes de descartar ou redirecionar o tráfego associado aos ataques antes que ele chegue ao servidor de destino.

Isso pode ser implementado usando soluções de hardware dedicadas locais e/ou soluções baseadas em nuvem, como serviços dedicados de mitigação de DDoS, roteamento de DNS de um domínio por meio de redes resistentes a DDoS, filtragem baseada em nuvem, ou uma combinação delas. Em todo caso, esse assunto é complexo demais para ser explicado em apenas um ou dois parágrafos; por isso, recomendo pesquisar mais caso ele lhe interesse. Quando a verdadeira natureza dos ataques DDoS é entendida corretamente, essa resposta fará mais sentido.

#### <a name="CHANGE_COMPONENT_SORT_ORDER"></a>Quando ativo ou desativo módulos ou arquivos de assinaturas pela página de atualizações, eles são classificados em ordem alfanumérica na configuração. Posso mudar a maneira como são classificados?

Sim. Se você precisar forçar alguns arquivos a serem executados numa ordem específica, você pode adicionar alguns dados arbitrários antes de seus nomes na diretiva de configuração, em que estão listados, separados por dois pontos. Quando a página de atualizações voltar a classificar os arquivos, esses dados arbitrários adicionados afetarão a ordem de classificação, fazendo com que eles sejam executados na ordem que você deseja, sem precisar renomear nenhum deles.

Por exemplo, considerando uma diretiva de configuração com arquivos listados da seguinte maneira:

```YAML
modules: |
 file1.php
 file2.php
 file3.php
 file4.php
 file5.php
```

Se você quiser que `file3.php` seja executado primeiro, pode adicionar algo como `aaa:` antes do nome do arquivo:

```YAML
modules: |
 file1.php
 file2.php
 aaa:file3.php
 file4.php
 file5.php
```

Então, se um novo arquivo, `file6.php`, for ativado, quando a página de atualizações voltar a classificá-los, o resultado deve ser o seguinte:

```YAML
modules: |
 aaa:file3.php
 file1.php
 file2.php
 file4.php
 file5.php
 file6.php
```

O mesmo vale quando um arquivo é desativado. Por outro lado, se você quiser que um arquivo seja executado por último, pode adicionar algo como `zzz:` antes do nome dele. Em qualquer caso, você não precisará renomear o arquivo em questão.

#### <a name="HOW_TO_USE_PDO"></a>O que é um "PDO DSN"? Como posso usar o PDO com o CIDRAM?

"PDO" é um acrônimo para "[PHP data objects](https://www.php.net/manual/pt_BR/intro.pdo.php)" (objetos de dados do PHP). Ele fornece uma interface para que o PHP possa se conectar a alguns sistemas de banco de dados comumente usados por várias aplicações PHP.

"DSN" é um acrônimo para "[data source name](https://pt.wikipedia.org/wiki/Data_source_name)" (nome da fonte de dados). O "PDO DSN" descreve ao PDO como ele deve se conectar a um banco de dados.

O CIDRAM oferece a opção de usar o PDO para fins de cache. Para que isso funcione corretamente, você precisará configurar o CIDRAM adequadamente (habilitando o PDO), criar um novo banco de dados para o CIDRAM usar (se você ainda não tiver um em mente) e criar uma nova tabela no seu banco de dados de acordo com a estrutura descrita abaixo.

Quando uma conexão com o banco de dados é bem-sucedida, mas a tabela necessária não existe, o CIDRAM tentará criá-la automaticamente. Porém, esse comportamento não foi testado extensivamente e o sucesso não pode ser garantido.

Isso, é claro, só se aplica se você realmente quiser que o CIDRAM use o PDO. Se você estiver satisfeito com o CIDRAM usando cache em arquivo simples (seu padrão) ou qualquer uma das outras opções de cache fornecidas, não precisará configurar bancos de dados, tabelas etc.

A estrutura descrita abaixo usa "cidram" como nome do banco de dados, mas você pode usar qualquer nome para o seu banco de dados, desde que o mesmo nome seja reproduzido na configuração do seu DSN.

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

A diretiva de configuração `pdo_dsn` do CIDRAM deve ser configurada conforme descrito abaixo.

```
Dependendo do driver de banco de dados usado...
├─4d (Aviso: Experimental, não testado, não recomendado!)
│ │
│ │         ╔═══════╗
│ └─4D:host=localhost;charset=UTF-8
│           ╚╤══════╝
│            └O host para conectar-se para encontrar o banco de dados.
├─cubrid
│ │
│ │             ╔═══════╗      ╔═══╗        ╔═════╗
│ └─cubrid:host=localhost;port=33000;dbname=example
│               ╚╤══════╝      ╚╤══╝        ╚╤════╝
│                │              │            └O nome do banco de dados a ser
│                │              │             usado.
│                │              │
│                │              └O número da porta com a qual se conectar ao
│                │               host.
│                │
│                └O host para conectar-se para encontrar o banco de dados.
├─dblib
│ │
│ │ ╔═══╗      ╔═══════╗        ╔═════╗
│ └─dblib:host=localhost;dbname=example
│   ╚╤══╝      ╚╤══════╝        ╚╤════╝
│    │          │                └O nome do banco de dados a ser usado.
│    │          │
│    │          └O host para conectar-se para encontrar o banco de dados.
│    │
│    └Valores possíveis: "mssql", "sybase", "dblib".
├─firebird
│ │
│ │                 ╔═══════════════════╗
│ └─firebird:dbname=/path/to/database.fdb
│                   ╚╤══════════════════╝
│                    ├Pode ser um caminho para um arquivo de banco de dados
│                    │local.
│                    │
│                    ├Pode se conectar com um host e um número de porta.
│                    │
│                    └Você deve consultar a documentação do Firebird se quiser
│                     usá-lo.
├─ibm
│ │
│ │         ╔═════╗
│ └─ibm:DSN=example
│           ╚╤════╝
│            └O banco de dados catalogado para se conectar.
├─informix
│ │
│ │              ╔═════╗
│ └─informix:DSN=example
│                ╚╤════╝
│                 └O banco de dados catalogado para se conectar.
├─mysql (Mais recomendado!)
│ │
│ │              ╔═════╗      ╔═══════╗      ╔══╗
│ └─mysql:dbname=example;host=localhost;port=3306
│                ╚╤════╝      ╚╤══════╝      ╚╤═╝
│                 │            │              └O número da porta com a qual se
│                 │            │               conectar ao host.
│                 │            │
│                 │            └O host para conectar-se para encontrar o banco
│                 │             de dados.
│                 │
│                 └O nome do banco de dados a ser usado.
├─oci
│ │
│ │            ╔═════╗
│ └─oci:dbname=example
│              ╚╤════╝
│               ├Pode se referir ao banco de dados catalogado específico.
│               │
│               ├Pode se conectar com um host e um número de porta.
│               │
│               └Você deve consultar a documentação do Oracle se quiser usá-lo.
├─odbc
│ │
│ │      ╔═════╗
│ └─odbc:example
│        ╚╤════╝
│         ├Pode se referir ao banco de dados catalogado específico.
│         │
│         ├Pode se conectar com um host e um número de porta.
│         │
│         └Você deve consultar a documentação do ODBC/DB2 se quiser usá-lo.
├─pgsql
│ │
│ │            ╔═══════╗      ╔══╗        ╔═════╗
│ └─pgsql:host=localhost;port=5432;dbname=example
│              ╚╤══════╝      ╚╤═╝        ╚╤════╝
│               │              │           └O nome do banco de dados a ser
│               │              │            usado.
│               │              │
│               │              └O número da porta com a qual se conectar ao
│               │               host.
│               │
│               └O host para conectar-se para encontrar o banco de dados.
├─sqlite
│ │
│ │        ╔════════╗
│ └─sqlite:example.db
│          ╚╤═══════╝
│           └O caminho para o arquivo de banco de dados local a ser usado.
└─sqlsrv
  │
  │               ╔═══════╗ ╔══╗          ╔═════╗
  └─sqlsrv:Server=localhost,1521;Database=example
                  ╚╤══════╝ ╚╤═╝          ╚╤════╝
                   │         │             └O nome do banco de dados a ser usado.
                   │         │
                   │         └O número da porta com a qual se conectar ao host.
                   │
                   └O host para conectar-se para encontrar o banco de dados.
```

Se você não tiver certeza sobre o que usar em uma parte específica do seu DSN, primeiro tente usá-lo como está, sem alterar nada, e verifique se funciona.

Observe que `pdo_username` e `pdo_password` devem ser iguais ao nome de usuário e à senha que você escolheu para o seu banco de dados.

#### <a name="BLOCK_CRON"></a>O CIDRAM está bloqueando meus cronjobs. Como posso corrigir isso?

Se você estiver usando um arquivo dedicado para os cronjobs, e se esse arquivo não precisar ser chamado durante solicitações normais do usuário (ou seja, fora do contexto dos cronjobs), a maneira mais direta de corrigir isso seria garantir que o CIDRAM não seja executado durante seus cronjobs (ou seja, não conecte o CIDRAM ao arquivo responsável por manipular seus cronjobs).

Como alternativa, se isso não for possível, mas o endereço IP do seu servidor cron é relativamente consistente e previsível, você pode tentar colocar na lista branca o endereço IP do seu servidor cron, criando uma assinatura de lista branca em um arquivo de assinaturas personalizado ou criando uma regra auxiliar para esse fim. Se o endereço IP do seu servidor cron muda regularmente e não é particularmente previsível, mas ainda assim permanece dentro da mesma rede, você pode tentar adicionar ao seu arquivo `ignore.dat` o nome da seção de assinaturas responsável por bloqueá-lo em primeiro lugar.

Se você tentou todas essas ideias e nenhuma delas funcionou para você, ou se precisar de ajuda para descobrir como fazer isso, você pode criar uma nova issue na página de issues do CIDRAM para solicitar ajuda.

#### <a name="SIGNATURE_LIMIT_AND_MARKED"></a>O que significam "dentro do limite de assinaturas" e "marcada para uso" no caso dos CAPTCHAs?

Esses termos aparecem nas descrições das opções de `captcha➡usemode`.

Cada vez que uma assinatura é acionada, a "contagem de assinaturas" da solicitação aumenta em um (os bypasses a reduzem). Uma solicitação está __dentro do limite de assinaturas__ quando a sua contagem de assinaturas não excede `captcha➡signature_limit`. Por exemplo, com um limite de `1`, uma solicitação bloqueada que acionou uma assinatura pode receber um CAPTCHA, mas uma solicitação bloqueada que acionou duas, não. Isso permite oferecer CAPTCHAs a solicitações apenas ligeiramente suspeitas, mas não a solicitações bloqueadas por vários motivos.

Uma solicitação está __marcada para uso__ com um CAPTCHA quando algo a selecionou especificamente para esse CAPTCHA, como uma regra auxiliar com a opção **Marcar para uso com** ativada para esse CAPTCHA. Com `usemode` 2, o CAPTCHA só é oferecido às solicitações bloqueadas se estiverem marcadas para uso. Com `usemode` 5, o mesmo se aplica às solicitações bloqueadas, e o CAPTCHA também é oferecido às não bloqueadas.

---


### 9. <a name="SECTION9"></a>INFORMAÇÕES LEGAIS

#### 9.0 PREÂMBULO DA SEÇÃO

Esta seção da documentação destina-se a descrever possíveis considerações legais em relação ao uso e implementação do pacote, e fornecer algumas informações básicas relacionadas. Isso pode ser importante para alguns usuários como um meio de garantir a conformidade com quaisquer requisitos legais que possam existir nos países nos quais eles operam, e alguns usuários podem precisar ajustar as políticas do site de acordo com essas informações.

Observe que eu (o autor do pacote) não sou advogado, nem profissional legal qualificado de qualquer tipo. Portanto, não estou legalmente qualificado para fornecer aconselhamento jurídico. Além disso, em alguns casos, exigências legais exatas podem variar entre diferentes países e jurisdições, e esses requisitos legais variados podem, às vezes, entrar em conflito (como, por exemplo, no caso de países que defendem os [direitos de privacidade](https://pt.wikipedia.org/wiki/Direito_%C3%A0_privacidade) e o [direito de ser esquecido](https://pt.wikipedia.org/wiki/Direito_ao_esquecimento), em contraste com países que favorecem a retenção prolongada de dados). Considere também que o acesso ao pacote não está restrito a países ou jurisdições específicos e, portanto, é provável que a base de usuários do pacote seja geograficamente diversa. Considerando esses pontos, não estou em posição de afirmar o que significa estar "em conformidade legal" para todos os usuários, em todos os aspectos. No entanto, espero que as informações aqui contidas o ajudem a decidir o que você deve fazer para permanecer em conformidade com a lei no contexto do pacote. Se tiver alguma dúvida ou preocupação em relação às informações aqui contidas, ou se precisar de ajuda e orientação adicionais de uma perspectiva legal, recomendo consultar um profissional jurídico qualificado.

#### 9.1 RESPONSABILIDADE

Conforme já declarado pela licença do pacote, o pacote é fornecido sem qualquer garantia. Isso inclui (mas não se limita a) qualquer responsabilidade. O pacote é fornecido a você para sua conveniência, na esperança de que seja útil e que traga algum benefício para você. No entanto, usar ou implementar o pacote é uma escolha sua. Você não é obrigado a usar ou implementar o pacote, mas, quando o faz, você é responsável por essa decisão. Nem eu nem qualquer outro colaborador do pacote somos legalmente responsáveis pelas consequências das decisões que você toma, sejam elas diretas, indiretas, implícitas ou de outra natureza.

#### 9.2 TERCEIROS

Dependendo de sua configuração e implementação exatas, o pacote pode se comunicar e compartilhar informações com terceiros em alguns casos. Essas informações podem ser consideradas "[informação pessoalmente identificável](https://pt.wikipedia.org/wiki/Informa%C3%A7%C3%A3o_pessoalmente_identific%C3%A1vel)" (PII) em alguns contextos, por algumas jurisdições.

A forma como essas informações podem ser usadas por esses terceiros está sujeita às várias políticas estabelecidas por eles e está fora do escopo desta documentação. No entanto, em todos esses casos, o compartilhamento de informações com esses terceiros pode ser desativado. Se você optar por ativá-lo, é sua responsabilidade pesquisar quaisquer preocupações que possa ter com relação à privacidade, segurança, e uso de PII por esses terceiros. Se houver alguma dúvida, ou se você estiver insatisfeito com a conduta desses terceiros em relação a PII, talvez seja melhor desativar todo o compartilhamento de informações com esses terceiros.

Para fins de transparência, os tipos de informações compartilhadas e com quem estão descritos abaixo.

##### 9.2.0 PESQUISA DE NOME DE HOST

Se você usar quaisquer funções ou módulos destinados a trabalhar com nomes de host (tais como o "módulo de bloqueio de hosts ruins", o "módulo de bloqueio de nós de saída do Tor Project" ou a "verificação de motores de busca", por exemplo), o CIDRAM precisa ser capaz de obter de alguma forma o nome do host das solicitações recebidas. Normalmente, ele faz isso solicitando a um servidor DNS o nome do host do endereço IP das solicitações recebidas, ou solicitando as informações por meio de funcionalidade fornecida pelo sistema em que o CIDRAM está instalado (isso normalmente é chamado de "pesquisa de nome de host"). Os servidores DNS definidos por padrão pertencem ao serviço [Google DNS](https://dns.google.com/) (mas isso pode ser facilmente alterado por meio da configuração). Os serviços exatos com os quais há comunicação são configuráveis e dependem de como o pacote é configurado. No caso de usar a funcionalidade fornecida pelo sistema em que o CIDRAM está instalado, você precisará entrar em contato com o administrador do sistema para determinar quais rotas as pesquisas de nome de host usam. Pesquisas de nome de host podem ser evitadas no CIDRAM evitando os módulos afetados ou modificando a configuração do pacote de acordo com suas necessidades.

*Diretivas de configuração relevantes:*
- `general` -> `allow_gethostbyaddr_lookup`
- `general` -> `default_dns`
- `general` -> `force_hostname_lookup`
- `verification` -> `other`
- `verification` -> `search_engines`
- `verification` -> `social_media`

##### 9.2.1 VERIFICAÇÃO DOS MOTORES DE BUSCA E MÍDIAS SOCIAIS

Quando a verificação dos motores de busca é ativada, o CIDRAM tenta executar pesquisas DNS diretas para verificar se as solicitações que dizem ter origem nos motores de busca são autênticas. Da mesma forma, quando a verificação de mídia social é ativada, o CIDRAM faz o mesmo para solicitações que aparentam vir de mídias sociais. Para fazer isso, ele usa o serviço [Google DNS](https://dns.google.com/) para tentar resolver os nomes de host dessas solicitações recebidas em endereços IP (nesse processo, os nomes de host dessas solicitações de entrada são compartilhados com o serviço).

*Diretivas de configuração relevantes:*
- `verification` -> `other`
- `verification` -> `search_engines`
- `verification` -> `social_media`

##### 9.2.2 CAPTCHAs

O CIDRAM oferece suporte a CAPTCHAs. Eles exigem chaves de API para funcionar corretamente. Eles estão desativados por padrão, mas podem ser ativados configurando as chaves de API necessárias. Quando ativados, pode ocorrer comunicação entre o serviço e o CIDRAM ou o navegador. Isso pode envolver a comunicação de informações como o endereço IP do navegador, o agente do usuário, o sistema operacional e outros detalhes disponíveis sobre a solicitação.

##### 9.2.3 STOP FORUM SPAM

O [Stop Forum Spam](https://www.stopforumspam.com/) é um serviço fantástico, disponível gratuitamente, que pode ajudar a proteger fóruns, blogs, e sites de spammers. Ele faz isso fornecendo um banco de dados de spammers conhecidos, e uma API que pode ser aproveitada para verificar se um endereço IP, nome de usuário, ou um endereço de e-mail está listado em seu banco de dados.

O CIDRAM fornece um módulo opcional que aproveita essa API para verificar se o endereço IP das solicitações recebidas pertence a um suposto spammer. Quando o módulo é instalado e ativado, os endereços IP das solicitações recebidas podem ser compartilhados com o serviço de acordo com a configuração e finalidade do módulo.

##### 9.2.4 ABUSEIPDB

O CIDRAM fornece um módulo opcional para bloquear endereços IP abusivos usando a API [AbuseIPDB](https://www.abuseipdb.com/). Quando o módulo é instalado e ativado, os endereços IP das solicitações recebidas podem ser compartilhados com o serviço de acordo com a configuração e finalidade do módulo.

##### 9.2.5 BGPVIEW, IP2LOCATION.IO, IP-API, VPNDETECTION

O CIDRAM fornece módulos opcionais para executar pesquisas de ASN e de código de país usando a API [BGPView](https://bgpview.io/), a API [IP2Location.io](https://www.ip2location.io/), a API [IP-API](https://ip-api.com/) e a API [VPNDetection](https://app.vpndetection.io/). Essas pesquisas fornecem a capacidade de bloquear ou colocar na lista branca com base no ASN ou no país de origem. Quando um deles está instalado e ativado, os endereços IP das solicitações recebidas podem ser compartilhados com o serviço de acordo com a configuração e finalidade do módulo.

##### 9.2.6 PROJECT HONEYPOT

O CIDRAM fornece um módulo opcional para bloquear endereços IP abusivos usando a API [Project Honeypot](https://www.projecthoneypot.org/). Quando o módulo é instalado e ativado, os endereços IP das solicitações recebidas podem ser compartilhados com o serviço de acordo com a configuração e finalidade do módulo.

#### 9.3 REGISTRO

O registro é uma parte importante do CIDRAM por vários motivos. Pode ser difícil diagnosticar e resolver falsos positivos quando os eventos de bloqueio que os causam não são registrados. Sem o registro de eventos de bloqueio, pode ser difícil determinar exatamente quão bem o CIDRAM funciona em um contexto específico, identificar onde estão suas deficiências e quais mudanças podem ser necessárias em sua configuração ou assinaturas para que ele continue funcionando como pretendido. Não obstante, o registro pode não ser desejável para todos os usuários e permanece totalmente opcional. No CIDRAM, o registro está desativado por padrão. Para ativá-lo, o CIDRAM deve ser configurado de acordo.

Além disso, a permissibilidade legal do registro e sua extensão (por exemplo, os tipos de informações que podem ser registradas, por quanto tempo e sob quais circunstâncias) podem variar, dependendo da jurisdição e do contexto em que o CIDRAM é implementado (por exemplo, se você opera como indivíduo ou como entidade corporativa, e em base comercial ou não comercial). Portanto, pode ser útil ler esta seção com atenção.

Existem vários tipos de registro que o CIDRAM pode executar. Diferentes tipos de registro envolvem diferentes tipos de informações, por diferentes razões.

##### 9.3.0 OS EVENTOS DE BLOQUEIO

O principal tipo de registro que o CIDRAM pode realizar refere-se a "eventos de bloqueio". Esse tipo de registro ocorre quando o CIDRAM bloqueia uma solicitação e pode ser fornecido em três formatos diferentes:
- Arquivos de log legíveis para humanos.
- Arquivos de log no estilo Apache.
- Arquivos de log serializados.

Um evento de bloqueio registrado em um arquivo de log legível por humanos normalmente tem este aspecto (como exemplo):

```
ID: 1234
Versão do script: CIDRAM v1.6.0
Data/Hora: Day, dd Mon 20xx hh:ii:ss +0000
Endereço IP: x.x.x.x
Nome do host: dns.hostname.tld
Contagem de assinaturas: 1
Referência de assinaturas: x.x.x.x/xx
Motivo do bloqueio: Serviço de nuvem ("Nome da rede", Lxx:Fx, [XX])!
Agente do usuário: Mozilla/5.0 (Windows NT 6.1; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/66.0.3359.181 Safari/537.36
URI reconstruído: https://your-site.tld/index.php
Estado do CAPTCHA: Ativado.
```

Esse mesmo evento de bloqueio, registrado em um arquivo de log no estilo Apache, normalmente tem este aspecto:

```
x.x.x.x - - [Day, dd Mon 20xx hh:ii:ss +0000] "GET /index.php HTTP/1.1" 200 xxxx "-" "Mozilla/5.0 (Windows NT 6.1; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/66.0.3359.181 Safari/537.36"
```

Um evento de bloqueio registrado geralmente inclui as seguintes informações:
- Um número de ID que referencia o evento de bloqueio.
- A versão do CIDRAM atualmente em uso.
- A data e hora em que o evento de bloqueio ocorreu.
- O endereço IP da solicitação bloqueada.
- O nome do host do endereço IP da solicitação bloqueada (quando disponível).
- O número de assinaturas desencadeadas pela solicitação.
- Referências às assinaturas desencadeadas.
- Referências aos motivos do evento de bloqueio e algumas informações básicas de depuração relacionadas.
- O agente do usuário da solicitação bloqueada (ou seja, como a entidade solicitante se identificou com a solicitação).
- Uma reconstrução do identificador para o recurso originalmente solicitado.
- O estado CAPTCHA para a solicitação atual (quando relevante).

*As diretivas de configuração responsáveis por esse tipo de log, e para cada um dos três formatos disponíveis, são:*
- `logging` -> `apache_style_log`
- `logging` -> `serialised_log`
- `logging` -> `standard_log`

Quando essas diretivas são deixadas vazias, esse tipo de log permanecerá desativado.

##### 9.3.1 REGISTRO DE CAPTCHA

Esse tipo de registro refere-se especificamente a instâncias de CAPTCHA, e ocorre apenas quando um usuário tenta concluir uma instância de CAPTCHA.

Uma entrada de registro CAPTCHA contém o endereço IP do usuário que está tentando concluir uma instância de CAPTCHA, a data e a hora em que a tentativa ocorreu, e o estado CAPTCHA. Uma entrada de registro CAPTCHA normalmente se parece com isso (como um exemplo):

```
Endereço IP: x.x.x.x - Data/Hora: Day, dd Mon 20xx hh:ii:ss +0000 - Estado CAPTCHA: Sucesso!
```

*A diretiva de configuração responsável pelo registro de CAPTCHA é:*
- `captcha` -> `log`

##### 9.3.2 REGISTRO DO FRONT-END

Esse tipo de registro está associado a tentativas de login no front-end, e ocorre apenas quando um usuário tenta efetuar login no front-end (supondo que o acesso ao front-end esteja ativado).

Uma entrada de registro do front-end contém o endereço IP do usuário que está tentando efetuar login, a data e a hora em que a tentativa ocorreu, e os resultados da tentativa (se teve sucesso ou não). Uma entrada de registro do front-end geralmente se parece com isso (como um exemplo):

```
x.x.x.x - Day, dd Mon 20xx hh:ii:ss +0000 - "admin" - Conectado.
```

*A diretiva de configuração responsável pelo registro do front-end é:*
- `frontend` -> `frontend_log`

##### 9.3.3 ROTAÇÃO DE REGISTRO

Você pode querer apagar os registros após certo período, ou pode ser obrigado a fazê-lo por lei (ou seja, o período pelo qual você pode manter registros legalmente pode ser limitado por lei). Você pode conseguir isso incluindo marcadores de data/hora nos nomes de seus arquivos de log conforme especificado pela sua configuração de pacote (por exemplo, `{yyyy}-{mm}-{dd}.log`) e, em seguida, ativando a rotação de registro (a rotação de registro permite que você execute alguma ação nos arquivos de log quando os limites especificados são excedidos).

Por exemplo, se eu fosse legalmente obrigado a excluir registros após 30 dias, poderia especificar `{dd}.log` nos nomes dos meus arquivos de log (`{dd}` representa dias), definir o valor de `log_rotation_limit` como 30 e, em seguida, definir o valor de `log_rotation_action` como `Delete`.

Por outro lado, se você precisar reter registros por um longo período, pode optar por não usar a rotação de registros, ou pode definir o valor de `log_rotation_action` como `Archive`, para compactar arquivos de log, reduzindo assim a quantidade total de espaço em disco que eles ocupam.

*Diretivas de configuração relevantes:*
- `logging` -> `log_rotation_action`
- `logging` -> `log_rotation_limit`

##### 9.3.4 TRUNCAMENTO DE REGISTRO

Também é possível truncar arquivos de log individuais quando eles excedem um certo tamanho, se isso for algo que você possa precisar ou desejar fazer.

*Diretivas de configuração relevantes:*
- `logging` -> `truncate`

##### 9.3.5 PSEUDONIMIZAÇÃO DE ENDEREÇOS IP

Em primeiro lugar, se você não estiver familiarizado com o termo, "pseudonimização" refere-se ao tratamento de dados pessoais de tal forma que eles não possam mais ser atribuídos a um titular de dados específico sem recorrer a informações suplementares, desde que essas informações suplementares sejam mantidas separadamente e sujeitas a medidas técnicas e organizacionais destinadas a garantir que os dados pessoais não sejam atribuídos a uma pessoa natural identificada ou identificável.

Em algumas circunstâncias, você pode ser legalmente obrigado a anonimizar ou pseudonimizar qualquer PII coletada, processada ou armazenada. Embora esse conceito exista há algum tempo, o GDPR/DSGVO menciona expressamente a "pseudonimização" e a incentiva de forma específica.

O CIDRAM é capaz de pseudonimizar endereços IP ao registrá-los, se isso for algo que você possa precisar ou desejar fazer. Quando o CIDRAM pseudonimiza endereços IP ao registrá-los, o último octeto dos endereços IPv4 e tudo o que vem após a segunda parte dos endereços IPv6 são representados por um "x" (na prática, arredondando os endereços IPv4 para o endereço inicial da sub-rede /24 em que se encontram e os endereços IPv6 para o endereço inicial da sub-rede /32 em que se encontram).

*Nota: O processo de pseudonimização de endereços IP no CIDRAM não afeta a funcionalidade de rastreamento de IP no CIDRAM. Se isso for um problema para você, talvez seja melhor desativar totalmente o rastreamento de IP.*

*Diretivas de configuração relevantes:*
- `legal` -> `pseudonymise_ip_addresses`

##### 9.3.6 OMISSÃO DE INFORMAÇÕES DE REGISTRO

Se você quiser ir além, impedindo totalmente que tipos específicos de informações sejam registrados, isso também é possível. Na página de configuração, consulte a diretiva de configuração `fields` para controlar quais campos aparecem nas entradas de log e na página "Acesso negado".

![fields](https://raw.githubusercontent.com/CIDRAM/Docs/master/assets/fields.png)

*Nota: Não há motivo para pseudonimizar endereços IP quando eles são totalmente omitidos dos registros.*

*Diretivas de configuração relevantes:*
- `general` -> `fields`

##### 9.3.7 ESTATÍSTICAS

O CIDRAM pode, opcionalmente, rastrear estatísticas como o número total de eventos de bloqueio ou de instâncias de CAPTCHA ocorridos desde um determinado momento. Esta funcionalidade está desativada por padrão, mas pode ser ativada através da configuração do pacote. Essa funcionalidade rastreia apenas o número total de eventos ocorridos e não inclui informações sobre eventos específicos (e, portanto, não deve ser considerada PII).

*Diretivas de configuração relevantes:*
- `general` -> `statistics`

##### 9.3.8 CRIPTOGRAFIA

O CIDRAM não criptografa seu cache nem qualquer informação de registro. A [criptografia](https://pt.wikipedia.org/wiki/Encripta%C3%A7%C3%A3o) de cache e registro pode ser introduzida no futuro, mas não há planos específicos para ela atualmente. Se você estiver preocupado com o acesso de terceiros não autorizados a partes do CIDRAM que possam conter PII ou informações confidenciais, como cache ou logs, recomendo que o CIDRAM não seja instalado em um local de acesso público (por exemplo, instale o CIDRAM fora do diretório `public_html` padrão ou seu equivalente disponível para a maioria dos servidores web padrão) e que permissões adequadamente restritivas sejam aplicadas ao diretório em que ele reside (em particular, para o diretório do vault). Se isso não for suficiente para resolver suas preocupações, configure o CIDRAM para que os tipos de informações que o preocupam não sejam coletados nem registrados em primeiro lugar (por exemplo, desativando o registro).

#### 9.4 COOKIES

O CIDRAM define [cookies](https://pt.wikipedia.org/wiki/Cookie_(inform%C3%A1tica)) em dois pontos em sua base de código. Em primeiro lugar, dependendo de como a diretiva `lockto` está configurada, o CIDRAM pode definir um cookie para lembrar quando um usuário concluiu um CAPTCHA. Em segundo lugar, quando um usuário efetua login com êxito no front-end, o CIDRAM define um cookie para poder lembrar o usuário em solicitações subsequentes (isto é, os cookies são usados para autenticar o usuário numa sessão de login).

Em ambos os casos, os avisos de cookie são exibidos de forma proeminente (quando aplicável), avisando o usuário de que os cookies serão definidos se ele realizar as ações relevantes. Os cookies não são definidos em nenhum outro ponto da base de código.

*Nota: As APIs CAPTCHA "invisíveis" podem ser incompatíveis com as leis de cookies em algumas jurisdições e devem ser evitadas por quaisquer sites sujeitos a essas leis. Pode ser preferível usar as outras APIs fornecidas ou simplesmente desativar o CAPTCHA por completo.*

*Diretivas de configuração relevantes:*
- `captcha` -> `lockto`
- `captcha` -> `api`

#### 9.5 MARKETING E PUBLICIDADE

O CIDRAM não coleta ou processa qualquer informação para fins de marketing ou publicidade, nem vende nem lucra com qualquer informação coletada ou registrada. O CIDRAM não é uma empresa comercial, nem está relacionada a nenhum interesse comercial, portanto, fazer essas coisas não faria sentido. Este tem sido o caso desde o início do projeto, e continua sendo o caso hoje. Além disso, fazer essas coisas seria contrário ao espírito e ao propósito do projeto como um todo e, enquanto eu continuar a mantê-lo, isso nunca acontecerá.

#### 9.6 POLÍTICA DE PRIVACIDADE

Em algumas circunstâncias, você pode ser legalmente obrigado a exibir claramente um link para sua política de privacidade em todas as páginas e seções do seu site. Isso pode ser importante como um meio de garantir que os usuários estejam bem informados sobre suas práticas de privacidade exatas, os tipos de PII que você coleta e como pretende usá-las. Para poder incluir esse link na página "Acesso negado" do CIDRAM, é fornecida uma diretiva de configuração para especificar a URL da sua política de privacidade.

*Nota: É altamente recomendável que sua página de política de privacidade não seja colocada atrás da proteção do CIDRAM. Se o CIDRAM proteger sua página de política de privacidade, e um usuário bloqueado pelo CIDRAM clicar no link para sua política de privacidade, ele será bloqueado novamente e não poderá ver sua política de privacidade. O ideal é criar um link para uma cópia estática de sua política de privacidade, como uma página HTML ou um arquivo de texto simples que não esteja protegido pelo CIDRAM.*

*Diretivas de configuração relevantes:*
- `legal` -> `privacy_policy`

#### 9.7 GDPR/DSGVO

O Regulamento Geral sobre a Proteção de Dados (GDPR) é um regulamento da União Europeia que entrou em vigor em 25 de maio de 2018. O principal objetivo do regulamento é dar aos cidadãos e residentes da UE controle sobre seus próprios dados pessoais e unificar a regulamentação dentro da UE relativa à privacidade e aos dados pessoais.

O regulamento contém disposições específicas relativas ao processamento de "[informação pessoalmente identificável](https://pt.wikipedia.org/wiki/Informa%C3%A7%C3%A3o_pessoalmente_identific%C3%A1vel)" (PII) de quaisquer "titulares de dados" (qualquer pessoa natural identificada ou identificável) provenientes ou dentro da UE. Para estar em conformidade com o regulamento, as "empresas" (conforme definido pelo regulamento) e quaisquer sistemas e processos relevantes devem implementar "[privacidade desde a concepção](https://pt.wikipedia.org/wiki/Privacidade_desde_a_concep%C3%A7%C3%A3o)" por padrão, devem usar as configurações de privacidade mais altas possíveis, devem implementar as proteções necessárias para qualquer informação armazenada ou processada (incluindo, mas não se limitando a, a implementação de pseudonimização ou anonimização completa de dados), e devem declarar de forma clara e inequívoca os tipos de dados que coletam, como os processam, por quais motivos, por quanto tempo os retêm, se compartilham esses dados com terceiros, os tipos de dados compartilhados com terceiros, como, por que e assim por diante.

Os dados não podem ser processados a menos que exista uma base legal para isso, conforme definido pelo regulamento. Geralmente, isso significa que, para processar os dados de um titular com base legal, isso deve ser feito em conformidade com obrigações legais ou somente após a obtenção do consentimento explícito, bem informado e inequívoco do titular dos dados.

Como os aspectos do regulamento podem evoluir com o tempo, para evitar a propagação de informações desatualizadas, pode ser melhor aprender sobre o regulamento a partir de uma fonte autoritativa, em vez de simplesmente incluir as informações relevantes aqui na documentação do pacote (que pode eventualmente ficar desatualizada à medida que o regulamento evolui).

[EUR-Lex](https://eur-lex.europa.eu/) (uma parte do site oficial da União Europeia que fornece informações sobre a legislação da UE) fornece informações abrangentes sobre o GDPR/DSGVO, disponíveis em 24 idiomas diferentes (no momento em que este texto foi escrito) e disponíveis para download em formato PDF. Recomendo ler as informações que eles fornecem para aprender mais sobre o GDPR/DSGVO:
- [REGULAMENTO (UE) 2016/679 DO PARLAMENTO EUROPEU E DO CONSELHO](https://eur-lex.europa.eu/legal-content/PT/TXT/?uri=celex:32016R0679)

[Intersoft Consulting](https://www.intersoft-consulting.de/) também fornece informações abrangentes sobre o GDPR/DSGVO, disponíveis em alemão e inglês, que podem ser úteis para aprender mais sobre o GDPR/DSGVO:
- [General Data Protection Regulation (GDPR) – Final text neatly arranged](https://gdpr-info.eu/)

Como alternativa, há uma breve visão geral (não autoritativa) do GDPR/DSGVO na Wikipedia:
- [Regulamento Geral sobre a Proteção de Dados](https://pt.wikipedia.org/wiki/Regulamento_Geral_sobre_a_Prote%C3%A7%C3%A3o_de_Dados)

---


### 10. <a name="SECTION10"></a>ATUALIZANDO DE VERSÕES PRINCIPAIS ANTERIORES

#### 10.0 ATUALIZANDO PARA O CIDRAM v3

Existem diferenças significativas entre a v3 e as versões principais anteriores. A maneira como os pontos de entrada funcionam, a maneira como os módulos são estruturados, e a maneira como o atualizador funciona na v3 é diferente da maneira como essas coisas funcionavam nas versões principais anteriores. Devido a essas diferenças, a melhor maneira de atualizar para a v3 a partir de versões principais anteriores é realizar uma nova instalação.

Se você deseja manter sua configuração e suas regras auxiliares, antes de iniciar o processo de atualização, acesse a página de backup do front-end. A partir daí, a configuração e as regras auxiliares podem ser exportadas. A exportação fará com que um arquivo seja baixado. Depois de atualizar para a nova versão principal, esse arquivo pode ser usado para importar os dados exportados anteriormente para a instalação.

Devido às mudanças na forma como os módulos são estruturados, os módulos destinados às versões principais anteriores precisariam ser reescritos para funcionar corretamente na v3. A migração direta não funcionará. O mesmo vale para eventos.

A forma como os arquivos de assinaturas são estruturados não mudou, portanto, os arquivos de assinaturas destinados a versões principais anteriores podem ser migrados diretamente para a v3 sem problemas previstos.

Módulos, arquivos de assinaturas, e eventos têm seus próprios diretórios dedicados, o que é uma novidade da v3 (portanto, na v3, cada um deles seria colocado em seu respectivo diretório dedicado, em vez da raiz do vault).

Alguns dos arquivos de assinaturas, módulos, e listas de bloqueio disponíveis publicamente para versões principais anteriores foram descontinuados, portanto, nem tudo estará disponível para a v3. Na maioria dos casos, eles não serão necessários de qualquer maneira, devido aos novos recursos e funcionalidades principais introduzidos pela v3.

Há algumas mudanças sutis na forma como as regras auxiliares são estruturadas, e há mudanças na configuração, mas se você usar o recurso de importação/exportação na página de backup do front-end, não precisará reescrever, ajustar, ou recriar qualquer coisa. Ao importar, o CIDRAM sabe o que é necessário e cuidará disso para você automaticamente.

Para uma lista das alterações introduzidas pela v3 (por exemplo, recursos adicionados, recursos removidos, etc.), consulte o [changelog da v3](https://github.com/CIDRAM/CIDRAM/blob/v3/Changelog.md#v300).

#### 10.1 ATUALIZANDO PARA O CIDRAM v4 DE UMA VERSÃO ANTERIOR AO CIDRAM v3

Veja acima: recomenda-se uma nova instalação.

#### 10.2 ATUALIZANDO PARA O CIDRAM v4 DO CIDRAM v3

1. Primeiro, vá para a página de atualizações do front-end e, se houver alguma atualização disponível, certifique-se de instalar todas elas. Isso garante que qualquer código escrito mais recentemente, que possa ser necessário para atualizar corretamente as versões principais, esteja disponível para o atualizador e também ajuda a reduzir a quantidade de trabalho que o atualizador precisará fazer ao atualizar as versões principais posteriormente.

2. Vá para a página de configuração do front-end e procure por __`frontend➡remotes`__. Na lista, onde você vê `/v3/`, altere-o para `/v4/`. Clique em "atualizar" para salvar sua configuração. Essa alteração informa ao atualizador qual versão principal deve ser buscada ao procurar atualizações.

3. Vá para a página de backup do front-end. Selecione "exportar", marque as caixas de seleção de configuração, estatísticas e regras auxiliares e clique em OK para baixar um backup. Houve algumas mudanças. Por exemplo, a ação "não registrar" foi removida das regras auxiliares (a opção "suprimir o registro" pode ser usada para obter o mesmo resultado). Você precisará importar esse backup de volta para o CIDRAM após a atualização.

4. Vá para a página de atualizações do front-end. As atualizações para a nova versão principal devem aparecer agora. Para evitar tempos limite, antes de atualizar tudo, tente atualizar apenas o core do CIDRAM ou o front-end do CIDRAM (como um depende do outro, atualizar um deve atualizar ambos automaticamente de qualquer forma). Como a estrutura da página e o estilo CSS do front-end mudaram significativamente entre as versões principais, o front-end pode parecer quebrado inicialmente após a atualização; isso é esperado. Vá para qualquer outra página do front-end e pressione Ctrl+F5 para tentar forçar uma atualização completa (ou seja, uma atualização em que o navegador busca uma nova cópia do estilo CSS e de outros recursos em vez de depender do cache). A estrutura da página e o estilo CSS devem então aparecer corretamente. Caso isso não aconteça, tente limpar o cache do seu navegador.

5. Agora que o core e o front-end foram atualizados, e a estrutura da página e o estilo CSS aparecem corretamente, você pode atualizar todo o resto. Vá para a página de atualizações do front-end e, se você vir o botão no topo da página, clique em "atualizar tudo".

6. Para garantir que não haja nenhuma atualização ruim, passada ou presente, ou arquivos corrompidos na instalação, e para garantir que tudo esteja como deveria, clique em "reparar tudo". Isso raramente é necessário, mas é uma precaução válida.

7. Vá para a página de backup do front-end. Selecione "importar", marque as caixas de seleção de configuração, estatísticas e regras auxiliares, clique no botão para selecionar um arquivo, localize e selecione o backup que você baixou anteriormente e clique em OK para importá-lo. O CIDRAM fará automaticamente os ajustes necessários para acomodar as alterações.

8. Agora que você atualizou as versões principais com sucesso, talvez você queira explorar brevemente a página de configuração do front-end devido às alterações introduzidas pela nova versão principal (por exemplo, para funcionalidades recém-introduzidas). Deixando isso de lado, você concluiu a atualização. A nova versão principal não introduz nenhuma alteração nos arquivos de assinaturas, módulos, ou eventos, e assim, você não precisa se preocupar com isso ao atualizar.

Para uma lista das alterações introduzidas pela v4 (por exemplo, recursos adicionados, recursos removidos, etc.), consulte o [changelog da v4](https://github.com/CIDRAM/CIDRAM/blob/v4/Changelog.md#v400).

---


Última Atualização: 2 de janeiro de 2027 (2027.01.02).

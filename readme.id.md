## Dokumentasi untuk CIDRAM v4 (Bahasa Indonesia).

### Daftar Isi
- 1. [SEPATAH KATA](#user-content-SECTION1)
- 2. [BAGAIMANA CARA MENGINSTAL](#user-content-SECTION2)
- 3. [BAGAIMANA CARA MENGGUNAKAN](#user-content-SECTION3)
- 4. [MANAJEMEN FRONT-END](#user-content-SECTION4)
- 5. [OPSI KONFIGURASI](#user-content-SECTION5)
- 6. [FORMAT TANDA TANGAN](#user-content-SECTION6)
- 7. [MASALAH KOMPATIBILITAS DIKETAHUI](#user-content-SECTION7)
- 8. [PERTANYAAN YANG SERING DIAJUKAN (FAQ)](#user-content-SECTION8)
- 9. [INFORMASI HUKUM](#user-content-SECTION9)
- 10. [MEMUTAKHIRKAN DARI VERSI UTAMA SEBELUMNYA](#user-content-SECTION10)

*Regarding translations: My native language is English. Because this is a free and open-source hobby project which generates zero income, and translatable content is likely to change as the features and functionality supported by the project change, it doesn't make sense for me to spend money on translations. Because I'm the sole author/developer/maintainer for the project and I'm not a polyglot, any translations I produce are very likely to contain errors. Unfortunately, that isn't likely to change. If you find any such errors, your help in correcting them would be very much appreciated. Pull requests are invited and encouraged. Otherwise, if you find these errors too difficult to work with, please refer to the original English source. If a translation is incomprehensible beyond repair, let me know which, and I can delete it. If you're not sure how to create a pull request, please ask; I can help.*

---


### 1. <a name="SECTION1"></a>SEPATAH KATA

CIDRAM (Classless Inter-Domain Routing Access Manager) adalah skrip PHP yang dirancang untuk melindungi situs dengan memblokir permintaan yang berasal dari alamat IP yang dianggap sumber lalu lintas yang tidak diinginkan, termasuk (tetapi tidak terbatas pada) lalu lintas dari jalur akses nonmanusia, layanan cloud, robot spam, pencakar, dll. Hal ini dilakukan dengan menghitung kisaran CIDR dari alamat IP yang dipasok dari permintaan dan mencoba untuk mencocokkan CIDR tersebut terhadap file tanda tangan (file tanda tangan berisi daftar CIDR dari alamat IP yang dianggap sumber lalu lintas yang tidak diinginkan); Jika dicocokkan, permintaan diblokir.

[CIDRAM](https://cidram.github.io/) HAK CIPTA 2016 dan di atas GNU/GPLv2 oleh [Caleb M (Maikuolan)](https://github.com/Maikuolan).

Skrip ini adalah perangkat lunak gratis; Anda dapat mendistribusikan kembali dan/atau memodifikasinya dalam batasan dari GNU General Public License, seperti dipublikasikan oleh Free Software Foundation; baik versi 2 dari License, atau (dalam opsi Anda) versi selanjutnya apa pun. Skrip ini didistribusikan dengan harapan dapat digunakan tetapi TANPA JAMINAN; tanpa walaupun garansi dari DIPERJUALBELIKAN atau KECOCOKAN UNTUK TUJUAN TERTENTU. Mohon lihat GNU General Public License untuk lebih detail, terletak di file `LICENSE.txt` dan tersedia juga dari:
- <https://www.gnu.org/licenses/>.
- <https://opensource.org/licenses/>.

CIDRAM dapat diunduh gratis dari sini:
- [GitHub](https://github.com/CIDRAM/CIDRAM).
- [Bitbucket](https://bitbucket.org/Maikuolan/cidram).
- [Codeberg](https://codeberg.org/Maikuolan/CIDRAM).

Dokumen ini dan berbagai terjemahannya dapat ditemukan di sini:
- [GitHub](https://github.com/CIDRAM/Docs).
- [Bitbucket](https://bitbucket.org/Maikuolan/cidram-docs).
- [Codeberg](https://codeberg.org/Maikuolan/CIDRAM-Docs).

---


### 2. <a name="SECTION2"></a>BAGAIMANA CARA MENGINSTAL

#### 2.0 MENGINSTAL SECARA MANUAL

Pertama, Anda memerlukan salinan CIDRAM baru. Anda dapat mengunduh arsip yang berisi CIDRAM versi terbaru dari repositori [CIDRAM/CIDRAM](https://github.com/CIDRAM/CIDRAM). Lebih spesifik, Anda memerlukan salinan direktori "vault" (semuanya dari arsip selain direktori "vault" dan isinya dapat dihapus atau diabaikan dengan aman).

Sebelum v3, Anda perlu menginstal CIDRAM di suatu tempat di dalam root publik Anda agar dapat mengakses front-end CIDRAM. Namun, dari v3 dan seterusnya, ini tidak perlu, dan untuk memaksimalkan keamanan dan untuk mencegah akses yang tidak diotorisasi ke CIDRAM dan filenya, disarankan untuk menginstal CIDRAM *di luar* root publik Anda. Tidak masalah persis di mana Anda memilih untuk menginstal CIDRAM, selama PHP dapat mengaksesnya, dan selama itu di suatu tempat yang cukup aman dan Anda puas dengan. Juga tidak perlu mempertahankan nama direktori "vault", jadi Anda dapat mengganti nama "vault" menjadi nama apa pun yang Anda inginkan (tetapi demi kenyamanan, dokumentasi akan terus merujuknya sebagai direktori "vault").

Saat Anda siap, unggah direktori "vault" ke lokasi yang Anda pilih, dan pastikan direktori tersebut memiliki izin yang diperlukan agar PHP dapat menulis ke direktori (tergantung pada sistem yang dimaksud, terkadang Anda tidak perlu melakukan apa pun, atau terkadang Anda perlu menyetel CHMOD 755 ke direktori, atau jika ada masalah dengan 755, Anda dapat mencoba 777, tetapi 777 tidak disarankan karena kurang aman).

Selanjutnya, agar CIDRAM dapat melindungi basis kode atau CMS Anda, Anda harus membuat "titik masuk". Titik masuk ini terdiri dari tiga hal:

1. Menyertakan file "loader.php" pada titik yang sesuai dalam basis kode atau CMS Anda.
2. Menginstansiasi CIDRAM core.
3. Memanggil metode "protect".

Contoh sederhana:

```PHP
<?php
require_once '/path/to/the/vault/directory/loader.php';
(new \CIDRAM\CIDRAM\Core())->protect();
```

Jika Anda menggunakan server web Apache dan memiliki akses ke `php.ini`, Anda dapat menggunakan direktif `auto_prepend_file` untuk menjalankan CIDRAM setiap kali permintaan PHP dibuat. Dalam kasus ini, tempat yang paling tepat untuk membuat titik masuk Anda adalah di filenya sendiri, dan Anda kemudian akan mengutip file ini di direktif `auto_prepend_file`.

Contoh:

`auto_prepend_file = "/path/to/your/entrypoint.php"`

Atau ini di file `.htaccess`:

`php_value auto_prepend_file "/path/to/your/entrypoint.php"`

Dalam kasus lain, tempat yang paling tepat untuk membuat titik masuk Anda adalah pada titik sedini mungkin dalam basis kode atau CMS Anda agar selalu dimuat setiap kali seseorang mengakses halaman manapun di seluruh situs web Anda. Jika basis kode Anda menggunakan "bootstrap", contoh bagus adalah di awal file "bootstrap" Anda. Jika basis kode Anda memiliki file pusat yang bertanggung jawab untuk menghubungkan ke database Anda, contoh bagus lainnya adalah di awal file pusat ini.

#### 2.1 MENGINSTAL DENGAN COMPOSER

[CIDRAM terdaftar dengan Packagist](https://packagist.org/packages/cidram/cidram). Jika Anda akrab dengan Composer, Anda dapat menggunakan Composer untuk menginstal CIDRAM.

`composer require cidram/cidram`

#### 2.2 MENGINSTAL UNTUK WORDPRESS

[CIDRAM terdaftar sebagai plugin dengan database plugin WordPress](https://wordpress.org/plugins/cidram/), dan Anda dapat menginstal CIDRAM langsung dari plugin dashboard. Anda dapat menginstalnya dengan cara yang sama seperti plugin lainnya, dan tidak ada langkah tambahan yang diperlukan.

*Peringatan: Memperbarui CIDRAM melalui dashboard plugin menghasilkan instalasi yang bersih! Jika Anda telah menyesuaikan instalasi Anda (mengubah konfigurasi, modul terinstal, dll), kustomisasi ini akan hilang saat memperbarui melalui dashboard plugin! File log juga akan hilang saat memperbarui melalui dashboard plugin! Untuk menyimpan file log dan kustomisasi, perbarui melalui halaman pembaruan front-end CIDRAM.*

#### 2.3 KONFIGURASI DAN KUSTOMISASI

Sangat disarankan bagi Anda untuk meninjau konfigurasi instalasi baru Anda agar Anda dapat menyesuaikannya sesuai dengan kebutuhan Anda. Anda mungkin juga ingin menginstal modul tambahan, file tanda tangan, membuat aturan tambahan, atau menerapkan penyesuaian lain agar instalasi Anda dapat paling sesuai dengan kebutuhan Anda. Saya sarankan menggunakan front-end untuk melakukan hal-hal ini.

Sebagai tindakan pencegahan, pertimbangkan untuk memasukkan alamat IP Anda sendiri ke daftar putih dan mengekspor cadangan konfigurasi Anda sebelum melakukan perubahan besar. Jika Anda pernah memblokir diri sendiri atau terkunci dari instalasi CIDRAM Anda sendiri, lihat [Saya memblokir diri sendiri, atau terkunci dari instalasi CIDRAM saya sendiri! Bagaimana cara saya memulihkannya?](#user-content-RECOVERY)

---


### 3. <a name="SECTION3"></a>BAGAIMANA CARA MENGGUNAKAN

CIDRAM harus secara otomatis memblokir permintaan yang tidak diinginkan ke website Anda tanpa memerlukan bantuan manual, selain dari instalasi.

Anda dapat menyesuaikan konfigurasi Anda dan menyesuaikan CIDR apa yang diblokir dengan memodifikasi file konfigurasi Anda dan/atau file tanda tangan Anda.

CIDRAM dapat diperbarui secara manual atau melalui front-end. CIDRAM juga bisa diperbarui via Composer atau WordPress, jika sudah diinstal dengan cara ini.

---


### 4. <a name="SECTION4"></a>MANAJEMEN FRONT-END

#### 4.0 APA ITU MANAJEMEN FRONT-END?

Manajemen front-end menyediakan cara yang nyaman dan mudah untuk mempertahankan, mengelola, dan memperbarui instalasi CIDRAM Anda. Anda dapat melihat, berbagi, dan mengunduh file log melalui halaman log, Anda dapat mengubah konfigurasi melalui halaman konfigurasi, Anda dapat menginstal dan meng-uninstal/menghapus komponen melalui halaman pembaruan, dan Anda dapat mengunggah, mengunduh, dan memodifikasi file dalam vault Anda melalui manajer file.

#### 4.1 BAGAIMANA CARA MENGAKSESKAN MANAJEMEN FRONT-END.

Mirip dengan bagaimana Anda perlu membuat titik masuk agar CIDRAM melindungi situs web Anda, Anda juga harus membuat titik masuk untuk mengakses front-end. Titik masuk ini terdiri dari tiga hal:

1. Menyertakan file "loader.php" pada titik yang sesuai dalam basis kode atau CMS Anda.
2. Menginstansiasi CIDRAM front-end.
3. Memanggil metode "view".

Contoh sederhana:

```PHP
<?php
require_once '/path/to/the/vault/directory/loader.php';
(new \CIDRAM\CIDRAM\FrontEnd())->view();
```

Kelas "FrontEnd" memperluas kelas "Core", yang berarti bahwa jika Anda mau, Anda dapat memanggil metode "protect" sebelum memanggil metode "view" untuk memblokir lalu lintas yang mungkin tidak diinginkan dari mengakses front-end. Melakukannya sepenuhnya opsional.

Contoh sederhana:

```PHP
<?php
require_once '/path/to/the/vault/directory/loader.php';
$CIDRAM = new \CIDRAM\CIDRAM\FrontEnd();
$CIDRAM->protect();
$CIDRAM->view();
```

Tempat paling tepat untuk membuat titik masuk untuk front-end adalah di file miliknya sendiri. Tidak seperti titik masuk yang Anda buat sebelumnya, Anda ingin titik masuk front-end Anda menjadi hanya dapat diakses melalui permintaan langsung untuk file tertentu di mana titik masuk ada, jadi dalam kasus ini, Anda tidak ingin menggunakan `auto_prepend_file` atau `.htaccess`.

Setelah membuat titik masuk front-end Anda, gunakan browser Anda untuk mengaksesnya. Anda akan melihat halaman login. Pada halaman login, masukkan nama pengguna dan kata sandi default (admin/password) dan tekan tombol login.

Catat: Setelah Anda masuk untuk pertama kalinya, untuk mencegah akses tidak sah ke manajemen front-end, Anda harus segera mengubah nama pengguna dan kata sandi Anda! Ini sangat penting, karena itu mungkin untuk mengunggah kode PHP sewenang-wenang untuk situs web Anda melalui front-end.

Juga, untuk keamanan yang optimal, memungkinkan "autentikasi dua faktor" untuk semua akun front-end sangat disarankan (petunjuk disediakan di bawah).

#### 4.2 BAGAIMANA CARA MENGGUNAKAN MANAJEMEN FRONT-END.

Instruksi disediakan pada setiap halaman dari manajemen front-end, untuk menjelaskan cara yang benar untuk menggunakannya dan tujuan yang telah ditetapkan. Jika Anda membutuhkan penjelasan lebih lanjut atau bantuan khusus, silakan hubungi dukungan, atau sebagai pilihan lain, ada beberapa video yang tersedia di YouTube yang dapat membantu dengan cara demonstrasi.

#### 4.3 AUTENTIKASI DUA FAKTOR

Anda dapat membuat front-end lebih aman dengan mengaktifkan autentikasi dua faktor ("2FA"). Saat masuk ke akun berkemampuan 2FA, email dikirim ke alamat email yang terkait dengan akun tersebut. Email ini berisi "kode 2FA", yang kemudian harus dimasukkan oleh pengguna, selain nama pengguna dan kata sandi, agar dapat masuk menggunakan akun tersebut. Ini berarti bahwa mendapatkan kata sandi akun tidak akan cukup bagi peretas atau penyerang potensial untuk dapat masuk ke akun tersebut, karena mereka juga harus sudah memiliki akses ke alamat email yang terkait dengan akun tersebut agar dapat menerima dan memanfaatkan kode 2FA yang terkait dengan sesi, sehingga membuat front-end lebih aman.

Pertama, untuk mengaktifkan autentikasi dua faktor, menggunakan halaman pembaruan front-end, instal komponen PHPMailer. CIDRAM menggunakan PHPMailer untuk mengirim email.

Setelah Anda menginstal PHPMailer, Anda harus mengisi direktif konfigurasi untuk PHPMailer melalui halaman konfigurasi CIDRAM atau file konfigurasi. Informasi lebih lanjut tentang direktif konfigurasi ini termasuk dalam bagian konfigurasi dokumen ini. Setelah Anda mengisi direktif konfigurasi PHPMailer, atur `enable_two_factor` ke `true`. Autentikasi dua faktor sekarang harus diaktifkan.

Selanjutnya, Anda harus mengaitkan alamat email dengan akun, sehingga CIDRAM tahu ke mana harus mengirim kode 2FA ketika masuk dengan akun tersebut. Untuk melakukan ini, gunakan alamat email sebagai nama pengguna untuk akun tersebut (seperti `foo@bar.tld`), atau sertakan alamat email sebagai bagian dari nama pengguna dengan cara yang sama seperti ketika mengirim email secara normal (seperti `Foo Bar <foo@bar.tld>`).

Catat: Melindungi vault Anda terhadap akses yang tidak sah (misalnya, dengan memperketat keamanan server Anda dan izin akses publik), sangat penting di sini, karena akses tidak sah ke file konfigurasi Anda (yang disimpan dalam vault Anda), dapat berisiko mengekspos konfigurasi SMTP Anda (termasuk nama pengguna dan kata sandi SMTP). Anda harus memastikan bahwa vault Anda diamankan dengan benar sebelum mengaktifkan autentikasi dua faktor. Jika Anda tidak dapat melakukan ini, setidaknya Anda harus membuat akun email baru, yang didedikasikan untuk tujuan ini, untuk mengurangi risiko yang terkait dengan konfigurasi SMTP yang diekspos.

---


### 5. <a name="SECTION5"></a>OPSI KONFIGURASI

Berikut adalah daftar variabel yang ditemukan dalam file konfigurasi CIDRAM `config.yml`, beserta deskripsi tujuan dan fungsinya.

```
Konfigurasi (v4)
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

#### “general” (Kategori)
Konfigurasi umum (konfigurasi inti apa pun yang bukan milik kategori lain).

##### “stages” `[string]`
- Kontrol untuk tahapan rantai eksekusi (apakah diaktifkan, apakah kesalahan dicatat, dll).

```
stages───[Aktifkan tahap ini?]─[Mencatat kesalahan yang dihasilkan selama tahap ini?]─[Menghitung pelanggaran yang dihasilkan selama tahap ini terhadap pelacakan IP?]
├─BanCheck ("Periksa apakah dilarang")
├─Tests ("Jalankan pengujian untuk file tanda tangan")
├─Modules ("Jalankan modul")
├─SearchEngineVerification ("Jalankan verifikasi mesin pencari")
├─SocialMediaVerification ("Jalankan verifikasi media sosial")
├─OtherVerification ("Jalankan verifikasi lainnya")
├─Aux ("Jalankan aturan tambahan")
├─Tracking ("Jalankan pelacakan IP")
├─RL ("Jalankan pembatasan laju")
├─CAPTCHA ("Terapkan CAPTCHA (permintaan yang diblokir)")
├─Reporting ("Jalankan pelaporan")
├─Statistics ("Memperbarui statistik")
├─Webhooks ("Jalankan webhook")
├─TriggerNotifications ("Memproses antrean notifikasi pemicu email")
├─PrepareFields ("Siapkan bidang untuk keluaran dan log")
├─Output ("Menghasilkan keluaran (permintaan yang diblokir)")
├─WriteLogs ("Mencatat ke log (permintaan yang diblokir)")
├─Terminate ("Hentikan permintaan (permintaan yang diblokir)")
├─AuxRedirect ("Arahkan ulang sesuai dengan aturan tambahan")
└─NonBlockedCAPTCHA ("Terapkan CAPTCHA (permintaan yang tidak diblokir)")
```

##### “fields” `[string]`
- Kontrol untuk bidang selama acara blokir (ketika permintaan diblokir).

```
fields───[Sertakan bidang ini dalam entri log?]─[Sertakan bidang ini di halaman "akses ditolak"?]─[Abaikan bidang ini saat kosong?]
├─ID ("ID")
├─ScriptIdent ("Versi skrip")
├─DateTime ("Tanggal/Waktu")
├─IPAddr ("Alamat IP")
├─IPAddrResolved ("Alamat IP (terselesaikan)")
├─Query ("Kueri")
├─Referrer ("Halaman mengacu")
├─UA ("Agen pengguna")
├─UALC ("Agen pengguna (huruf kecil)")
├─SignatureCount ("Penghitungan tanda tangan")
├─Signatures ("Referensi tanda tangan")
├─WhyReason ("Mengapa diblokir")
├─ReasonMessage ("Mengapa diblokir (terperinci)")
├─rURI ("Direkonstruksi URI")
├─Infractions ("Pelanggaran")
├─ASNLookup ("** Pencarian ASN")
├─CCLookup ("** Pencarian kode negara")
├─Verified ("Identitas terverifikasi")
├─Expired ("Kedaluwarsa")
├─Ignored ("Diabaikan")
├─Request_Method ("Metode permintaan")
├─Protocol ("Protokol")
├─SEC_CH_UA_PLATFORM ("!! SEC_CH_UA_PLATFORM")
├─SEC_CH_UA_MOBILE ("!! SEC_CH_UA_MOBILE")
├─SEC_CH_UA ("!! SEC_CH_UA")
├─Hostname ("Nama host")
├─CAPTCHA ("Status CAPTCHA")
├─Inspection ("* Pemeriksaan kondisi")
└─ClientL10NAccepted ("Resolusi bahasa")
```

* Dimaksudkan hanya untuk men-debug aturan tambahan. Tidak ditampilkan kepada pengguna yang diblokir.

** Memerlukan fungsionalitas pencarian ASN (misalnya, melalui modul BGPView, IP-API, IP2Location.io atau VPNDetection).

!! Ini adalah petunjuk klien dengan entropi rendah. Petunjuk klien adalah teknologi web eksperimental baru yang belum didukung secara luas di semua browser dan klien utama. *Lihat: <a href="https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Sec-CH-UA#browser_compatibility" dir="ltr" hreflang="en-US" rel="noopener noreferrer external" target="_blank">Sec-CH-UA - HTTP | MDN</a>.* Meskipun petunjuk klien dapat berguna untuk sidik jari, karena petunjuk tersebut tidak didukung secara luas, kehadiran petunjuk klien tersebut dalam permintaan tidak boleh diasumsikan atau diandalkan (yaitu, memblokir berdasarkan ketidakhadiran mereka adalah ide yang buruk).

##### “timezone” `[string]`
- Ini digunakan untuk menentukan zona waktu yang akan digunakan (misalnya, Africa/Cairo, America/New_York, Asia/Tokyo, Australia/Perth, Europe/Berlin, Pacific/Guam). Tentukan "SYSTEM" agar PHP menanganinya secara otomatis untuk Anda.

```
timezone
├─SYSTEM ("Gunakan zona waktu default sistem.")
├─UTC ("UTC")
└─…Lainnya
```

##### “time_offset” `[int]`
- Offset zona waktu dalam menit.

##### “time_format” `[string]`
- Format notasi tanggal/waktu yang digunakan oleh CIDRAM. Opsi tambahan dapat ditambahkan atas permintaan.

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
└─…Lainnya
```

__*Placeholder – Penjelasan – Contoh berdasarkan 2024-04-30T18:27:49+08:00.*__<br />
`{yyyy}` – Tahun – Misalnya, 2024.<br />
`{yy}` – Tahun yang disingkat – Misalnya, 24.<br />
`{Mon}` – Nama bulan yang disingkat (dalam bahasa Inggris) – Misalnya, Apr.<br />
`{mm}` – Bulan dengan angka nol di depannya – Misalnya, 04.<br />
`{m}` – Bulan – Misalnya, 4.<br />
`{Day}` – Nama hari yang disingkat (dalam bahasa Inggris) – Misalnya, Tue.<br />
`{dd}` – Hari dengan angka nol di depannya – Misalnya, 30.<br />
`{d}` – Hari – Misalnya, 30.<br />
`{hh}` – Jam dengan angka nol di depannya (menggunakan waktu 24 jam) – Misalnya, 18.<br />
`{h}` – Jam (menggunakan waktu 24 jam) – Misalnya, 18.<br />
`{ii}` – Menit dengan angka nol di depannya – Misalnya, 27.<br />
`{i}` – Menit – Misalnya, 27.<br />
`{ss}` – Detik dengan angka nol di depannya – Misalnya, 49.<br />
`{s}` – Detik – Misalnya, 49.<br />
`{tz}` – Zona waktu (tanpa titik dua) – Misalnya, +0800.<br />
`{t:z}` – Zona waktu (dengan titik dua) – Misalnya, +08:00.

##### “ipaddr” `[string]`
- Di mana alamat IP permintaan yang terhubung dapat ditemukan? Berguna untuk layanan seperti Cloudflare. Default = REMOTE_ADDR. PERINGATAN: Jangan ubah ini kecuali Anda memahami konsekuensinya.

```
ipaddr
├─HTTP_INCAP_CLIENT_IP ("HTTP_INCAP_CLIENT_IP (Incapsula)")
├─HTTP_CF_CONNECTING_IP ("HTTP_CF_CONNECTING_IP (Cloudflare)")
├─CF-Connecting-IP ("CF-Connecting-IP (Cloudflare)")
├─HTTP_X_FORWARDED_FOR ("HTTP_X_FORWARDED_FOR (Cloudbric)")
├─X-Forwarded-For ("X-Forwarded-For (Squid)")
├─Forwarded ("Forwarded")
├─REMOTE_ADDR ("REMOTE_ADDR (Default)")
└─…Lainnya
```

Lihat juga:
- [NGINX Reverse Proxy](https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/)
- [Squid forwarded_for configuration directive](https://www.squid-cache.org/Doc/config/forwarded_for/)
- [Forwarded - HTTP \| MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Forwarded)

##### “http_response_header_code” `[int]`
- Pesan status HTTP mana yang harus dikirim oleh CIDRAM ketika memblokir permintaan?

```
http_response_header_code───[Default]─[Hukum]─[Dilarang]
├─200 ("200 OK"): Paling tidak kuat, tetapi paling ramah-pengguna. Permintaan otomatis
│ kemungkinan besar akan menafsirkan respons ini sebagai indikasi bahwa
│ permintaan berhasil. Direkomendasikan untuk permintaan yang tidak diblokir.
├─403 ("403 Forbidden (Terlarang)"): Lebih kuat, tetapi kurang ramah-pengguna. Direkomendasikan untuk kebanyakan
│ keadaan umum.
├─410 ("410 Gone (Dipergi)"): Dapat menyebabkan masalah saat menyelesaikan positif palsu, karena beberapa
│ browser akan menyimpan pesan status ini di cache dan tidak mengirim
│ permintaan berikutnya, bahkan setelah tidak diblokir lagi. Mungkin yang
│ paling disukai dalam beberapa konteks, untuk jenis lalu lintas tertentu.
├─418 ("418 I'm a teapot (Saya adalah teko)"): Referensi pada lelucon April Mop (<a
│ href="https://tools.ietf.org/html/rfc2324" dir="ltr" hreflang="en-US"
│ rel="noopener noreferrer external" target="_blank">RFC 2324</a>).
│ Probabilitas rendah bahwa akan dipahami oleh klien, bot, browser, atau
│ lainnya. Disediakan untuk hiburan dan kenyamanan, tetapi umumnya tidak
│ direkomendasikan.
├─451 ("451 Unavailable For Legal Reasons (Tidak tersedia karena alasan hukum)"): Direkomendasikan saat memblokir terutama karena alasan hukum. Tidak
│ direkomendasikan dalam konteks lain.
└─503 ("503 Service Unavailable (Layanan tidak tersedia)"): Paling kuat, tetapi paling tidak ramah-pengguna. Direkomendasikan untuk saat
  diserang, atau saat berhadapan dengan lalu lintas yang tidak diinginkan yang
  sangat persisten.
```

__1.__ Jika "mode senyap" berlaku, pesan status HTTP yang ditentukan oleh `general➡silent_mode_response_header_code` akan digunakan (ini memiliki prioritas tertinggi).

__2.__ Jika entitas yang meminta telah diblokir karena melampaui batas pelanggaran, pesan status HTTP untuk "dilarang" akan digunakan.

__3.__ Jika diblokir karena pembatasan laju, 429 akan digunakan, atau jika diblokir karena konflik sumber daya, pesan status HTTP yang ditentukan oleh `signatures➡conflict_response` akan digunakan (pembatasan laju dan konflik sumber daya mempunyai prioritas yang sama dalam konteks ini).

__4.__ Jika diblokir karena aturan tambahan yang menetapkan "penggantian kode status HTTP", penggantian kode status HTTP tersebut akan digunakan.

__5.__ Jika diblokir karena alasan hukum (misalnya, jika diblokir karena tanda tangan kustom yang menggunakan kata singkatan "hukum"), pesan status HTTP untuk "hukum" akan digunakan.

__6.__ Untuk semua permintaan terblokir lainnya, pesan status HTTP untuk "default" akan digunakan (ini memiliki prioritas terendah).

##### “silent_mode” `[string]`
- Seharusnya CIDRAM diam-diam mengarahkan upaya akses yang diblokir bukannya menampilkan halaman "akses ditolak"? Jika ya, tentukan lokasi untuk mengarahkan upaya akses yang diblokir. Jika tidak, kosongkan variabel ini.

##### “silent_mode_response_header_code” `[int]`
- Pesan status HTTP mana yang harus dikirim oleh CIDRAM saat secara diam-diam mengarahkan upaya akses yang diblokir?

```
silent_mode_response_header_code
├─301 ("301 Moved Permanently (Dipindahkan Secara Permanen)"): Menginstruksikan klien bahwa pengalihan adalah PERMANEN, dan bahwa metode
│ permintaan yang digunakan untuk pengalihan MUNGKIN berbeda dari metode
│ permintaan yang digunakan untuk permintaan awal.
├─302 ("302 Found (Ditemukan)"): Menginstruksikan klien bahwa pengalihan adalah SEMENTARA, dan bahwa metode
│ permintaan yang digunakan untuk pengalihan MUNGKIN berbeda dari metode
│ permintaan yang digunakan untuk permintaan awal.
├─307 ("307 Temporary Redirect (Pengalihan Sementara)"): Menginstruksikan klien bahwa pengalihan adalah SEMENTARA, dan bahwa metode
│ permintaan yang digunakan untuk pengalihan TIDAK mungkin berbeda dari metode
│ permintaan yang digunakan untuk permintaan awal.
└─308 ("308 Permanent Redirect (Pengalihan Permanen)"): Menginstruksikan klien bahwa pengalihan adalah PERMANEN, dan bahwa metode
  permintaan yang digunakan untuk pengalihan TIDAK mungkin berbeda dari metode
  permintaan yang digunakan untuk permintaan awal.
```

Terlepas dari bagaimana kita menginstruksikan klien, penting untuk diingat bahwa pada akhirnya kita tidak memiliki kendali atas apa yang klien pilih untuk dilakukan, dan tidak ada jaminan bahwa klien akan menghormati instruksi kita.

##### “lang” `[string]`
- Tentukan bahasa default untuk CIDRAM.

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
- Lokalisasi sesuai HTTP_ACCEPT_LANGUAGE jika memungkinkan? True = Ya [Default]; False = Tidak.

##### “numbers” `[string]`
- Bagaimana Anda lebih suka angka ditampilkan? Pilih contoh yang menurut Anda paling benar.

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
- Jika Anda ingin, Anda dapat menyediakan alamat email di sini untuk diberikan kepada pengguna ketika diblokir, bagi mereka untuk menggunakan sebagai metode kontak untuk dukungan dan/atau bantuan dalam hal mereka diblokir secara keliru atau diblokir karena kesalahan. PERINGATAN: Alamat email apa pun yang Anda sediakan di sini akan pasti diperoleh oleh spambots dan scraper saat digunakan di sini, dan karena itu, jika Anda ingin memberikan alamat email di sini, sangat disarankan Anda memastikan bahwa alamat email yang Anda berikan di sini adalah alamat yang dapat dibuang dan/atau alamat yang tidak keberatan Anda terima sebagai spam (dengan kata lain, Anda mungkin tidak ingin menggunakan alamat email pribadi utama atau bisnis utama Anda).

##### “emailaddr_display_style” `[string]`
- Bagaimana Anda ingin alamat email disajikan kepada pengguna?

```
emailaddr_display_style
├─default ("Link yang dapat diklik")
└─noclick ("Teks yang tidak dapat diklik")
```

##### “default_dns” `[string]`
- Daftar server DNS yang digunakan untuk pencarian nama host. PERINGATAN: Jangan ubah ini kecuali Anda memahami konsekuensinya.

__FAQ.__ *<a href="https://github.com/CIDRAM/Docs/blob/master/readme.id.md#user-content-WHAT_CAN_I_USE_FOR_DEFAULT_DNS" hreflang="id-ID">Apa yang bisa saya gunakan untuk "default_dns"?</a>*

##### “default_algo” `[string]`
- Menentukan algoritma yang akan digunakan untuk semua kata sandi dan sesi di masa depan.

```
default_algo
├─PASSWORD_DEFAULT ("PASSWORD_DEFAULT")
├─PASSWORD_BCRYPT ("PASSWORD_BCRYPT")
├─PASSWORD_ARGON2I ("PASSWORD_ARGON2I")
└─PASSWORD_ARGON2ID ("PASSWORD_ARGON2ID (PHP >= 7.3.0)")
```

##### “statistics” `[string]`
- Mengontrol informasi statistik mana yang akan dilacak.

```
statistics───[IPv4]─[IPv6]─[Lainnya]
├─Blocked ("Permintaan diblokir")
├─Banned ("Permintaan dilarang")
├─Passed ("Permintaan berlalu")
├─ReportOK ("Permintaan dilaporkan ke API eksternal – OK")
└─ReportFailed ("Permintaan dilaporkan ke API eksternal – Gagal")
```

Catat: Apakah akan melacak statistik untuk aturan tambahan dapat dikontrol dari halaman aturan tambahan.

##### “statistics_captchas” `[string]`
- Mengontrol informasi statistik mana yang akan dilacak untuk CAPTCHA.

```
statistics_captchas───[Gagal]─[Lulus]─[Disajikan]
├─HCaptcha ("hCaptcha")
├─FriendlyCaptcha ("Friendly Captcha")
└─CloudflareTurnstile ("Cloudflare Turnstile")
```

Catat: Apakah akan melacak statistik untuk aturan tambahan dapat dikontrol dari halaman aturan tambahan.

##### “force_hostname_lookup” `[bool]`
- Paksa pemeriksaan untuk nama host? True = Ya; False = Tidak [Default]. Pemeriksaan nama host biasanya dilakukan sesuai kebutuhan, tetapi bisa dipaksakan untuk semua permintaan. Melakukan hal tersebut mungkin berguna sebagai sarana untuk memberikan informasi lebih rinci di log, tetapi mungkin juga memiliki sedikit efek negatif pada kinerja.

##### “allow_gethostbyaddr_lookup” `[bool]`
- Izinkan menggunakan gethostbyaddr saat UDP tidak tersedia? True = Ya [Default]; False = Tidak.

Catat: Pencarian IPv6 mungkin tidak bekerja dengan benar pada beberapa sistem 32-bit.

##### “disabled_channels” `[string]`
- Ini dapat digunakan untuk mencegah CIDRAM dari menggunakan saluran tertentu saat mengirim permintaan (misalnya, saat memperbarui, saat mengambil metadata komponen, dll).

```
disabled_channels
├─GitHub ("<span class="origin bgHRdBl">US</span> GitHub")
├─BitBucket ("<span class="origin bgHRdBl">US</span> BitBucket")
├─Codeberg ("<span class="origin bgVBkRd fgYlw">DE</span> Codeberg")
└─GoogleDNS ("<span class="origin bgHRdBl">US</span> GoogleDNS")
```

##### “request_proxy” `[string]`
- Jika Anda ingin permintaan keluar dikirim melalui proksi, tentukan proksi tersebut di sini. Jika tidak, biarkan kosong.

##### “request_proxyauth” `[string]`
- Jika mengirim permintaan keluar melalui proksi dan jika proksi tersebut memerlukan nama pengguna dan kata sandi, tentukan nama pengguna dan kata sandi tersebut di sini (misalnya, `user:pass`). Jika tidak, biarkan ini kosong.

##### “default_timeout” `[int]`
- Batas waktu default yang digunakan untuk permintaan eksternal? Default = 12 detik.

##### “sensitive” `[string]`
- Daftar jalur yang dianggap sebagai halaman sensitif. Setiap jalur yang terdaftar akan diperiksa terhadap URI yang direkonstruksi bila diperlukan. Jalur yang dimulai dengan garis miring ke depan akan diperlakukan sebagai literal, dan dicocokkan dari komponen jalur permintaan selanjutnya. Jika tidak, jalur yang dimulai dengan karakter non-alfanumerik, dan diakhiri dengan karakter yang sama (atau karakter yang sama ditambah tanda "i" opsional) akan diperlakukan sebagai ekspresi reguler. Jenis jalur lain apa pun akan diperlakukan sebagai literal, dan dapat dicocokkan dari bagian manapun dari URI. Apakah jalur dianggap sebagai halaman sensitif dapat memengaruhi perilaku beberapa modul, tetapi sebaliknya tidak berpengaruh apa pun.

##### “email_notification_address” `[string]`
- Jika Anda memilih untuk menerima notifikasi dari CIDRAM melalui email, misalnya, ketika aturan tambahan tertentu dipicu, Anda dapat menentukan alamat penerima untuk notifikasi tersebut di sini.

##### “email_notification_name” `[string]`
- Jika Anda memilih untuk menerima notifikasi dari CIDRAM melalui email, misalnya, ketika aturan tambahan tertentu dipicu, Anda dapat menentukan nama penerima untuk notifikasi tersebut di sini.

##### “email_notification_when” `[string]`
- Kapan harus mengirim notifikasi setelah mereka dibuat.

```
email_notification_when
├─Immediately ("Segera.")
├─After24Hours ("Setelah 24 jam, digabungkan bersama (atau ketika dipicu secara manual, misalnya, melalui cron).")
└─ManuallyOnly ("Hanya bila dipicu secara manual (misalnya, melalui cron).")
```

#### “components” (Kategori)
Konfigurasi untuk pengaktifan dan penonaktifan komponen yang digunakan oleh CIDRAM. Biasanya diisi oleh halaman pembaruan, tetapi juga dapat dikelola dari sini untuk kontrol yang lebih baik dan untuk komponen dipersonalisasi yang tidak dikenali oleh halaman pembaruan.

##### “ipv4” `[string]`
- File tanda tangan IPv4.

##### “ipv6” `[string]`
- File tanda tangan IPv6.

##### “modules” `[string]`
- Modul.

##### “imports” `[string]`
- Impor. Biasanya digunakan untuk memasok informasi konfigurasi komponen ke CIDRAM.

##### “events” `[string]`
- Penangan acara. Biasanya digunakan untuk memodifikasi cara CIDRAM berperilaku secara internal atau untuk menyediakan fungsionalitas tambahan.

#### “logging” (Kategori)
Konfigurasi yang terkait dengan pencatatan (tidak termasuk yang berlaku untuk kategori lain).

##### “standard_log” `[string]`
- File yang dapat dibaca oleh manusia untuk mencatat semua upaya akses yang diblokir. Tentukan nama file, atau biarkan kosong untuk menonaktifkan.

Kiat yang berguna: Anda dapat melampirkan informasi tanggal/waktu ke nama file log dengan menggunakan placeholder format waktu. Placeholder format waktu yang tersedia ditampilkan di <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a>.

##### “apache_style_log” `[string]`
- File yang dalam gaya Apache untuk mencatat semua upaya akses yang diblokir. Tentukan nama file, atau biarkan kosong untuk menonaktifkan.

Kiat yang berguna: Anda dapat melampirkan informasi tanggal/waktu ke nama file log dengan menggunakan placeholder format waktu. Placeholder format waktu yang tersedia ditampilkan di <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a>.

##### “serialised_log” `[string]`
- File serial untuk mencatat semua upaya akses yang diblokir. Tentukan nama file, atau biarkan kosong untuk menonaktifkan.

Kiat yang berguna: Anda dapat melampirkan informasi tanggal/waktu ke nama file log dengan menggunakan placeholder format waktu. Placeholder format waktu yang tersedia ditampilkan di <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a>.

##### “error_log” `[string]`
- File untuk mencatat kesalahan tidak fatal yang terdeteksi. Tentukan nama file, atau biarkan kosong untuk menonaktifkan.

Kiat yang berguna: Anda dapat melampirkan informasi tanggal/waktu ke nama file log dengan menggunakan placeholder format waktu. Placeholder format waktu yang tersedia ditampilkan di <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a>.

##### “outbound_request_log” `[string]`
- File untuk mencatat hasil semua permintaan keluar. Tentukan nama file, atau biarkan kosong untuk menonaktifkan.

Kiat yang berguna: Anda dapat melampirkan informasi tanggal/waktu ke nama file log dengan menggunakan placeholder format waktu. Placeholder format waktu yang tersedia ditampilkan di <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a>.

##### “report_log” `[string]`
- File untuk mencatat setiap laporan yang dikirim ke API eksternal. Tentukan nama file, atau biarkan kosong untuk menonaktifkan.

Kiat yang berguna: Anda dapat melampirkan informasi tanggal/waktu ke nama file log dengan menggunakan placeholder format waktu. Placeholder format waktu yang tersedia ditampilkan di <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a>.

##### “truncate” `[string]`
- Potong file log ketika mencapai ukuran tertentu? Nilai adalah ukuran maksimum dalam B/KB/MB/GB/TB yang dapat dicapai file log sebelum dipotong. Nilai default 0KB menonaktifkan pemotongan (file log dapat tumbuh tanpa batas). Catatan: Berlaku untuk file log individual! Ukuran file log tidak dihitung secara kolektif.

##### “log_rotation_limit” `[int]`
- Rotasi log membatasi jumlah file log yang seharusnya ada pada satu waktu. Ketika file log baru dibuat, jika jumlah total file log melebihi batas yang ditentukan, tindakan yang ditentukan akan dilakukan. Anda dapat menentukan batas yang diinginkan di sini. Nilai 0 akan menonaktifkan rotasi log.

##### “log_rotation_action” `[string]`
- Rotasi log membatasi jumlah file log yang seharusnya ada pada satu waktu. Ketika file log baru dibuat, jika jumlah total file log melebihi batas yang ditentukan, tindakan yang ditentukan akan dilakukan. Anda dapat menentukan tindakan yang diinginkan di sini.

```
log_rotation_action
├─Delete ("Hapus file log tertua hingga batasnya tidak lagi terlampaui.")
└─Archive ("Arsipkan file log tertua terlebih dahulu, lalu hapus, hingga batasnya tidak lagi terlampaui.")
```

##### “log_banned_ips” `[bool]`
- Sertakan permintaan yang diblokir dari IP yang dilarang dalam file log? True = Ya [Default]; False = Tidak.

##### “log_sanitisation” `[bool]`
- Saat menggunakan halaman log untuk melihat data log, CIDRAM mensanitasikan data log sebelum menampilkannya, untuk melindungi pengguna dari serangan XSS dan potensi ancaman lain yang bisa terkandung dalam data tersebut. Namun, secara default, data tidak disanitasikan selama pencatatan. Ini untuk memastikan bahwa data log dicatat secara akurat, untuk membantu analisis heuristik atau forensik yang mungkin diperlukan di masa depan. Namun, jika pengguna mencoba membaca data log menggunakan alat eksternal, dan jika alat eksternal itu tidak melakukan proses sanitasi sendiri, pengguna bisa terkena serangan XSS. Jika perlu, Anda dapat mengubah perilaku default menggunakan direktif konfigurasi ini. True = Mensanitasikan data saat mencatatnya (data disimpan kurang akurat, tetapi risiko XSS lebih rendah). False = Jangan mensanitasikan data saat mencatatnya (data disimpan lebih akurat, tetapi risiko XSS lebih tinggi) [Default].

#### “frontend” (Kategori)
Konfigurasi untuk front-end.

##### “frontend_log” `[string]`
- File untuk mencatat upaya masuk front-end. Tentukan nama file, atau biarkan kosong untuk menonaktifkan.

Kiat yang berguna: Anda dapat melampirkan informasi tanggal/waktu ke nama file log dengan menggunakan placeholder format waktu. Placeholder format waktu yang tersedia ditampilkan di <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a>.

##### “signatures_update_event_log” `[string]`
- File untuk mencatat ketika tanda tangan diperbarui melalui front-end. Tentukan nama file, atau biarkan kosong untuk menonaktifkan.

Kiat yang berguna: Anda dapat melampirkan informasi tanggal/waktu ke nama file log dengan menggunakan placeholder format waktu. Placeholder format waktu yang tersedia ditampilkan di <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a>.

##### “max_login_attempts” `[int]`
- Jumlah maksimum upaya masuk ke front-end. Default = 5.

##### “theme” `[string]`
- Tema yang akan digunakan untuk front-end.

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
└─…Lainnya
```

##### “theme_mode” `[string]`
- Mode untuk tema yang akan digunakan untuk front-end.

```
theme_mode
├─normal ("Normal")
└─inverted ("Terbalik")
```

##### “magnification” `[float]`
- Perbesaran font. Default = 1.

##### “custom_header” `[string]`
- Disisipkan sebagai HTML di bagian paling awal semua halaman front-end. Ini dapat berguna jika Anda ingin menyertakan logo situs web, header yang disesuaikan, skrip, atau hal serupa di semua halaman tersebut.

##### “custom_footer” `[string]`
- Disisipkan sebagai HTML di bagian paling bawah semua halaman front-end. Ini dapat berguna jika Anda ingin menyertakan pemberitahuan hukum, tautan kontak, informasi bisnis, atau hal serupa di semua halaman tersebut."

##### “remotes” `[string]`
- Daftar alamat yang digunakan oleh pembaru untuk mengambil metadata komponen. Ini mungkin perlu disesuaikan saat memutakhirkan ke versi utama baru, atau saat memperoleh sumber baru untuk pembaruan, tetapi dalam keadaan normal harus dibiarkan saja.

##### “enable_two_factor” `[bool]`
- Direktif ini menentukan apakah akan menggunakan 2FA untuk akun front-end.

#### “signatures” (Kategori)
Konfigurasi untuk tanda tangan, file tanda tangan, modul, dll.

##### “shorthand” `[string]`
- Kontrol untuk apa yang harus dilakukan dengan permintaan jika/ketika ada kecocokan yang positif dengan tanda tangan yang menggunakan kata-kata singkat yang diberikan.

```
shorthand───[Blokirkan.]─[Profilkan.]─[Saat diblokir, menekan templat keluaran.]
├─Attacks ("Serangan")
├─Bogon ("⁰ IP yang bogon")
├─Cloud ("Layanan komputasi awan")
├─Generic ("Umum")
├─Legal ("¹ Hukum")
├─Malware ("Malware")
├─Proxy ("² Proksi")
├─Spam ("Spam")
├─Banned ("³ Dilarang")
├─BadIP ("³ IP tidak valid")
├─RL ("³ Laju terbatas")
├─Conflict ("³ Konflik")
└─Other ("⁴ Lainnya")
```

__0.__ Jika situs web Anda memerlukan akses melalui LAN atau localhost, jangan blokir ini. Jika tidak memerlukannya, Anda dapat memblokir ini.

__1.__ Tidak ada file tanda tangan default yang menggunakan ini, tapi tetap didukung dalam kasus di mana mungkin berguna untuk beberapa pengguna.

__2.__ Jika Anda memerlukan pengguna untuk dapat mengakses situs web Anda melalui proksi, jangan blokir ini. Jika tidak memerlukannya, Anda dapat memblokir ini.

__3.__ Penggunaan langsung dalam tanda tangan tidak didukung, tetapi mungkin dipanggil dengan cara lain dalam keadaan tertentu.

__4.__ Mengacu pada kasus di mana kata-kata singkat tidak digunakan sama sekali, atau tidak dikenali oleh CIDRAM.

__Satu per tanda tangan.__ Tanda tangan dapat memanggil beberapa profil, tetapi hanya dapat menggunakan satu kata singkat. Ada kemungkinan bahwa beberapa kata singkat mungkin cocok, tetapi karena hanya satu dapat digunakan, kami bertujuan untuk selalu menggunakan hanya yang paling cocok.

__Prioritas.__ Opsi yang dipilih selalu diprioritaskan daripada opsi yang tidak dipilih. Misalnya, jika beberapa kata-kata singkat sedang berlaku, tetapi hanya satu yang disetel sebagai diblokir, permintaan akan tetap diblokir.

__Titik akhir manusia dan layanan komputasi awan.__ Layanan komputasi awan dapat merujuk ke penyedia hosting web, server farm, pusat data, atau sejumlah hal lainnya. Titik akhir manusia mengacu pada cara manusia mengakses internet, seperti melalui penyedia layanan internet. Jaringan biasanya menyediakan hanya satu atau lain, tetapi kadang-kadang dapat menyediakan keduanya. Kami bertujuan untuk tidak pernah mengidentifikasi titik akhir manusia potensial sebagai layanan komputasi awan. Demikian, layanan komputasi awan dapat diidentifikasi sebagai sesuatu lain jika rentangnya dibagi oleh titik akhir manusia yang dikenal. Sebaliknya, kami bertujuan untuk selalu mengidentifikasi layanan cloud, yang rentangnya tidak dibagikan oleh titik akhir manusia yang dikenal, sebagai layanan komputasi awan. Akibatnya, permintaan yang diidentifikasi eksplisit sebagai layanan komputasi awan paling mungkin tidak berbagi rentangnya dengan titik akhir manusia yang diketahui. Demikian juga, permintaan yang diidentifikasi eksplisit sebagai serangan atau spam paling mungkin membagikannya. Namun, internet selalu berubah, tujuan jaringan berubah dari waktu ke waktu, dan rentang-rentang selalu dibeli atau dijual, jadi tetaplah sadar dan waspada dalam hal positif palsu.

##### “default_tracktime” `[string]`
- Durasi selama alamat IP harus dilacak. Default = 7d0°0′0″ (1 minggu).

##### “infraction_limit” `[int]`
- Jumlah maksimum pelanggaran yang dapat dikenakan pada alamat IP sebelum dilarang oleh pelacakan IP. Default = 10.

##### “tracking_override” `[bool]`
- Izinkan modul untuk mengganti opsi pelacakan? True = Ya [Default]; False = Tidak.

##### “conflict_response” `[int]`
- Bila terdapat terlalu banyak upaya simultan untuk mengakses sumber daya yang sama (misalnya, permintaan simultan ke beberapa proses PHP pada mesin yang sama untuk sumber daya yang sama), beberapa upaya tersebut mungkin gagal. Jika hal ini memengaruhi file tanda tangan atau modul, CIDRAM mungkin tidak dapat membuat penentuan efektif mengenai permintaan tersebut. Jika ini terjadi, haruskah permintaan diblokir, dan pesan status HTTP mana yang harus dikirim CIDRAM?

```
conflict_response
├─0 ("Jangan blokir permintaan tersebut."): Jika Anda lebih suka permintaan diblokir hanya bila Anda yakin permintaan
│ tersebut jahat, atau Anda lebih suka berhati-hati terhadap positif palsu
│ (dengan risiko lalu lintas yang tidak diinginkan terkadang masuk), pilih
│ ini. Jika Anda lebih suka permintaan diblokir bila Anda tidak yakin
│ permintaan tersebut tidak berbahaya, atau Anda lebih suka bersikap waspada
│ (dengan risiko positif palsu sesekali), pilih dari opsi lain yang tersedia.
├─409 ("409 Konflik"): Direkomendasikan untuk konflik sumber daya (misalnya, konflik penggabungan,
│ konflik akses file, dll). Tidak direkomendasikan dalam konteks lain.
└─429 ("429 Too Many Requests (Terlalu Banyak Permintaan)"): Direkomendasikan untuk pembatasan laju, saat menangani serangan DDoS, dan
  untuk pencegahan banjir. Tidak direkomendasikan dalam konteks lain.
```

#### “verification” (Kategori)
Konfigurasi untuk memverifikasi dari mana permintaan berasal.

##### “search_engines” `[string]`
- Kontrol untuk memverifikasi permintaan dari mesin pencari.

```
search_engines───[Mencoba memverifikasi?]─[Blokir negatif?]─[Blokir permintaan yang tidak diverifikasi?]─[Izinkan bypass satu pelanggaran?]─[Hapus pelacakan untuk positif?]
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

__Apa itu "positif" dan "negatif"?__ Saat memverifikasi identitas yang disajikan oleh permintaan, hasil yang berhasil dapat digambarkan sebagai "positif" atau "negatif". Ketika identitas yang disajikan dikonfirmasi sebagai identitas sebenarnya, itu akan digambarkan sebagai "positif". Ketika identitas yang disajikan dikonfirmasi sebagai dipalsukan, itu akan digambarkan sebagai "negatif". Namun, hasil yang tidak berhasil (misalnya, verifikasi gagal, atau kebenaran identitas yang disajikan tidak dapat ditentukan) tidak akan digambarkan sebagai "positif" atau "negatif". Sebaliknya, hasil yang tidak berhasil akan digambarkan sebagai tidak diverifikasi. Ketika tidak ada upaya untuk memverifikasi identitas yang disajikan oleh permintaan, permintaan tersebut juga akan digambarkan sebagai tidak diverifikasi. Istilah tersebut masuk akal hanya dalam konteks di mana identitas yang disajikan oleh permintaan dikenali, dan jadi, di mana verifikasi dimungkinkan. Jika identitas yang disajikan tidak sesuai dengan opsi yang diberikan di atas, atau jika tidak ada identitas yang disajikan, opsi yang diberikan di atas menjadi tidak relevan.

__Apa itu "bypass satu pelanggaran"?__ Dalam beberapa kasus, permintaan diverifikasi secara positif mungkin masih diblokir sebagai akibat dari file tanda tangan, modul, atau kondisi permintaan lainnya, dan bypass mungkin diperlukan untuk menghindari positif palsu. Dalam kasus di mana bypass dimaksudkan untuk menangani tepat satu pelanggaran, tidak lebih dan tidak kurang, bypass seperti itu dapat digambarkan sebagai "bypass satu pelanggaran".

* Opsi ini memiliki bypass terkait di bawah `bypasses➡used`. Direkomendasikan untuk memastikan bahwa kotak centang untuk bypass terkait ditandai dengan cara yang sama seperti kotak centang untuk mencoba memverifikasi opsi ini.

##### “social_media” `[string]`
- Kontrol untuk memverifikasi permintaan dari platform media sosial.

```
social_media───[Mencoba memverifikasi?]─[Blokir negatif?]─[Blokir permintaan yang tidak diverifikasi?]─[Izinkan bypass satu pelanggaran?]─[Hapus pelacakan untuk positif?]
├─Embedly ("* Embedly")
├─Facebook ("** Facebook")
├─Pinterest ("* Pinterest")
├─Snapchat ("* Snapchat")
└─Twitterbot ("*!! Twitterbot")
```

__Apa itu "positif" dan "negatif"?__ Saat memverifikasi identitas yang disajikan oleh permintaan, hasil yang berhasil dapat digambarkan sebagai "positif" atau "negatif". Ketika identitas yang disajikan dikonfirmasi sebagai identitas sebenarnya, itu akan digambarkan sebagai "positif". Ketika identitas yang disajikan dikonfirmasi sebagai dipalsukan, itu akan digambarkan sebagai "negatif". Namun, hasil yang tidak berhasil (misalnya, verifikasi gagal, atau kebenaran identitas yang disajikan tidak dapat ditentukan) tidak akan digambarkan sebagai "positif" atau "negatif". Sebaliknya, hasil yang tidak berhasil akan digambarkan sebagai tidak diverifikasi. Ketika tidak ada upaya untuk memverifikasi identitas yang disajikan oleh permintaan, permintaan tersebut juga akan digambarkan sebagai tidak diverifikasi. Istilah tersebut masuk akal hanya dalam konteks di mana identitas yang disajikan oleh permintaan dikenali, dan jadi, di mana verifikasi dimungkinkan. Jika identitas yang disajikan tidak sesuai dengan opsi yang diberikan di atas, atau jika tidak ada identitas yang disajikan, opsi yang diberikan di atas menjadi tidak relevan.

__Apa itu "bypass satu pelanggaran"?__ Dalam beberapa kasus, permintaan diverifikasi secara positif mungkin masih diblokir sebagai akibat dari file tanda tangan, modul, atau kondisi permintaan lainnya, dan bypass mungkin diperlukan untuk menghindari positif palsu. Dalam kasus di mana bypass dimaksudkan untuk menangani tepat satu pelanggaran, tidak lebih dan tidak kurang, bypass seperti itu dapat digambarkan sebagai "bypass satu pelanggaran".

* Opsi ini memiliki bypass terkait di bawah `bypasses➡used`. Direkomendasikan untuk memastikan bahwa kotak centang untuk bypass terkait ditandai dengan cara yang sama seperti kotak centang untuk mencoba memverifikasi opsi ini.

** Memerlukan fungsionalitas pencarian ASN (misalnya, melalui modul BGPView, IP-API, IP2Location.io atau VPNDetection).

*!! Kemungkinan tinggi menyebabkan positif palsu karena iMessage.

##### “other” `[string]`
- Kontrol untuk memverifikasi jenis permintaan lain jika/bila memungkinkan.

```
other───[Mencoba memverifikasi?]─[Blokir negatif?]─[Blokir permintaan yang tidak diverifikasi?]─[Izinkan bypass satu pelanggaran?]─[Hapus pelacakan untuk positif?]
├─AdSense ("AdSense")
├─AmazonAdBot ("* AmazonAdBot")
├─ChatGPT-User ("!! ChatGPT-User")
├─GPTBot ("!! GPTBot")
├─OAI-SearchBot ("!! OAI-SearchBot")
└─UptimeRobot ("UptimeRobot")
```

__Apa itu "positif" dan "negatif"?__ Saat memverifikasi identitas yang disajikan oleh permintaan, hasil yang berhasil dapat digambarkan sebagai "positif" atau "negatif". Ketika identitas yang disajikan dikonfirmasi sebagai identitas sebenarnya, itu akan digambarkan sebagai "positif". Ketika identitas yang disajikan dikonfirmasi sebagai dipalsukan, itu akan digambarkan sebagai "negatif". Namun, hasil yang tidak berhasil (misalnya, verifikasi gagal, atau kebenaran identitas yang disajikan tidak dapat ditentukan) tidak akan digambarkan sebagai "positif" atau "negatif". Sebaliknya, hasil yang tidak berhasil akan digambarkan sebagai tidak diverifikasi. Ketika tidak ada upaya untuk memverifikasi identitas yang disajikan oleh permintaan, permintaan tersebut juga akan digambarkan sebagai tidak diverifikasi. Istilah tersebut masuk akal hanya dalam konteks di mana identitas yang disajikan oleh permintaan dikenali, dan jadi, di mana verifikasi dimungkinkan. Jika identitas yang disajikan tidak sesuai dengan opsi yang diberikan di atas, atau jika tidak ada identitas yang disajikan, opsi yang diberikan di atas menjadi tidak relevan.

__Apa itu "bypass satu pelanggaran"?__ Dalam beberapa kasus, permintaan diverifikasi secara positif mungkin masih diblokir sebagai akibat dari file tanda tangan, modul, atau kondisi permintaan lainnya, dan bypass mungkin diperlukan untuk menghindari positif palsu. Dalam kasus di mana bypass dimaksudkan untuk menangani tepat satu pelanggaran, tidak lebih dan tidak kurang, bypass seperti itu dapat digambarkan sebagai "bypass satu pelanggaran".

* Opsi ini memiliki bypass terkait di bawah `bypasses➡used`. Direkomendasikan untuk memastikan bahwa kotak centang untuk bypass terkait ditandai dengan cara yang sama seperti kotak centang untuk mencoba memverifikasi opsi ini.

!! Mayoritas pengguna mungkin ingin ini diblokir, terlepas dari apakah itu asli atau dipalsukan. Ini dapat dicapai dengan tidak memilih "mencoba memverifikasi" dan memilih "blokir permintaan yang tidak diverifikasi". Namun, karena beberapa pengguna mungkin ingin dapat memverifikasi permintaan semacam ini (untuk memblokir permintaan negatif sambil mengizinkan permintaan positif), alih-alih memblokir permintaan tersebut melalui modul, opsi untuk menangani permintaan tersebut disediakan di sini.

##### “adjust” `[string]`
- Kontrol untuk menyesuaikan fitur lain saat dalam konteks verifikasi.

```
adjust───[Menekan hCaptcha]─[Menekan Friendly Captcha]─[Menekan Cloudflare Turnstile]
├─Negatives ("Negatif yang diblokir")
└─NonVerified ("Tidak diverifikasi yang diblokir")
```

#### “captcha” (Kategori)
Konfigurasi untuk CAPTCHA (menyediakan cara bagi manusia untuk mendapatkan kembali akses ketika diblokir).

##### “usemode” `[int]`
- Kapan CAPTCHA harus ditawarkan? Anda dapat menentukan perilaku yang disukai untuk setiap penyedia yang didukung di sini.

```
usemode───[hCaptcha]─[Friendly Captcha]─[Cloudflare Turnstile]
├─0 (Tak pernah.)
├─1 (Hanya jika diblokir, dalam batas tanda tangan, dan tidak dilarang.)
├─2 (Hanya jika diblokir, ditandai khusus untuk digunakan, dalam batas tanda tangan, dan tidak dilarang.)
├─3 (Hanya jika dalam batas tanda tangan, dan tidak dilarang (terlepas dari apakah diblokir).)
├─4 (Hanya jika tidak diblokir.)
├─5 (Hanya jika tidak diblokir, atau jika ditandai khusus untuk digunakan, dalam batas tanda tangan, dan tidak dilarang.)
└─6 (Hanya jika tidak diblokir, pada permintaan halaman sensitif.)
```

Catat: Permintaan yang masuk daftar putih atau diverifikasi dan tidak diblokir tidak perlu menyelesaikan CAPTCHA.

Catat juga: CAPTCHA dapat memberikan lapisan perlindungan tambahan yang berguna terhadap bot dan berbagai jenis permintaan yang otomatis dan berbahaya, tetapi tidak akan memberikan perlindungan apa pun terhadap manusia yang berbahaya.

Permintaan dapat "ditandai untuk digunakan" melalui aturan tambahan.

Apakah suatu permintaan dianggap "sensitif" ditentukan oleh <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_sensitive">`general➡sensitive`</a>.

"Batas tanda tangan" ditentukan oleh <a onclick="javascript:toggleconfigNav('captchaRow','captchaShowLink')" href="#config_captcha_signature_limit">`captcha➡signature_limit`</a>.

##### “nonblocked_status_code” `[int]`
- Kode status mana yang harus digunakan saat menampilkan CAPTCHA ke permintaan yang tidak diblokir?

```
nonblocked_status_code───[hCaptcha]─[Friendly Captcha]─[Cloudflare Turnstile]
├─200 ("200 OK"): Paling tidak kuat, tetapi paling ramah-pengguna. Permintaan otomatis
│ kemungkinan besar akan menafsirkan respons ini sebagai indikasi bahwa
│ permintaan berhasil. Direkomendasikan untuk permintaan yang tidak diblokir.
├─403 ("403 Forbidden (Terlarang)"): Lebih kuat, tetapi kurang ramah-pengguna. Direkomendasikan untuk kebanyakan
│ keadaan umum.
├─418 ("418 I'm a teapot (Saya adalah teko)"): Referensi pada lelucon April Mop (<a
│ href="https://tools.ietf.org/html/rfc2324" dir="ltr" hreflang="en-US"
│ rel="noopener noreferrer external" target="_blank">RFC 2324</a>).
│ Probabilitas rendah bahwa akan dipahami oleh klien, bot, browser, atau
│ lainnya. Disediakan untuk hiburan dan kenyamanan, tetapi umumnya tidak
│ direkomendasikan.
├─429 ("429 Too Many Requests (Terlalu Banyak Permintaan)"): Direkomendasikan untuk pembatasan laju, saat menangani serangan DDoS, dan
│ untuk pencegahan banjir. Tidak direkomendasikan dalam konteks lain.
└─451 ("451 Unavailable For Legal Reasons (Tidak tersedia karena alasan hukum)"): Direkomendasikan saat memblokir terutama karena alasan hukum. Tidak
  direkomendasikan dalam konteks lain.
```

##### “api” `[string]`
- API mana yang akan digunakan?

```
api───[hCaptcha]─[Friendly Captcha]─[Cloudflare Turnstile]
├─v0 ("v0")
├─v1 ("v1")
├─Invisible ("v1 (Tak terlihat)")
└─v2 ("v2")
```

##### “messages” `[string]`
- Pesan untuk ditampilkan bersama CAPTCHA.

```
messages───[hCaptcha]─[Friendly Captcha]─[Cloudflare Turnstile]
├─cookie_warning ("Tampilkan peringatan cookie?"): Bergantung pada undang-undang privasi untuk negara Anda (misalnya,
│ GDPR/DSGVO di UE, LGPD di Brasil, dll), ini mungkin diwajibkan secara hukum.
└─api_message ("Tampilkan pesan API?"): Instruksi kepada pengguna, sesuai dengan API yang digunakan, mengenai
  penyelesaian CAPTCHA.
```

##### “lockto” `[string]`
- Di mana mengunci CAPTCHA.

```
lockto───[hCaptcha]─[Friendly Captcha]─[Cloudflare Turnstile]
├─ip ("Kunci CAPTCHA pada alamat IP dari pengguna yang menyelesaikan CAPTCHA, tetapi bukan pada pengguna sebenarnya."): Cookie TIDAK digunakan untuk mengidentifikasi pengguna. Jika akses diperoleh
│ kembali karena berhasil menyelesaikan CAPTCHA, akses tersebut berlaku bagi
│ siapa saja yang terhubung dari alamat IP yang sama.
├─user ("Kunci CAPTCHA untuk pengguna yang menyelesaikan CAPTCHA, tetapi bukan pada alamat IP mereka."): Cookie digunakan untuk mengidentifikasi pengguna. Jika akses diperoleh
│ kembali karena berhasil menyelesaikan CAPTCHA, akses tersebut hanya berlaku
│ bagi pengguna yang menyelesaikan CAPTCHA, dan selama cookie mereka tetap
│ valid, akses akan tetap ada, bahkan jika alamat IP mereka berubah.
└─both ("Kunci CAPTCHA pada pengguna yang menyelesaikan CAPTCHA serta alamat IP mereka."): Cookie digunakan untuk mengidentifikasi pengguna. Jika akses diperoleh
  kembali karena berhasil menyelesaikan CAPTCHA, akses tersebut hanya berlaku
  bagi pengguna yang menyelesaikan CAPTCHA, dan tidak akan bertahan jika
  alamat IP mereka berubah.
```

##### “hcaptcha_sitekey” `[string]`
- Jika Anda ingin menggunakan hCaptcha dengan CIDRAM, Anda perlu memasukkan nilai di sini. Jika tidak, Anda dapat mengabaikannya.

Nilai ini dapat ditemukan di dashboard untuk layanan CAPTCHA Anda.

Lihat juga:
- [HCaptcha Dashboard](https://dashboard.hcaptcha.com/overview)

##### “hcaptcha_secret” `[string]`
- Jika Anda ingin menggunakan hCaptcha dengan CIDRAM, Anda perlu memasukkan nilai di sini. Jika tidak, Anda dapat mengabaikannya.

Nilai ini dapat ditemukan di dashboard untuk layanan CAPTCHA Anda.

Lihat juga:
- [HCaptcha Dashboard](https://dashboard.hcaptcha.com/overview)

##### “friendly_sitekey” `[string]`
- Jika Anda ingin menggunakan Friendly Captcha dengan CIDRAM, Anda perlu memasukkan nilai di sini. Jika tidak, Anda dapat mengabaikannya.

Nilai ini dapat ditemukan di dashboard untuk layanan CAPTCHA Anda.

Lihat juga:
- [Friendly Captcha Dashboard](https://app.friendlycaptcha.eu/dashboard)

##### “friendly_apikey” `[string]`
- Jika Anda ingin menggunakan Friendly Captcha dengan CIDRAM, Anda perlu memasukkan nilai di sini. Jika tidak, Anda dapat mengabaikannya.

Nilai ini dapat ditemukan di dashboard untuk layanan CAPTCHA Anda.

Lihat juga:
- [Friendly Captcha Dashboard](https://app.friendlycaptcha.eu/dashboard)

##### “turnstile_sitekey” `[string]`
- Jika Anda ingin menggunakan Cloudflare Turnstile dengan CIDRAM, Anda perlu memasukkan nilai di sini. Jika tidak, Anda dapat mengabaikannya.

Nilai ini dapat ditemukan di dashboard untuk layanan CAPTCHA Anda.

Lihat juga:
- [Cloudflare Dashboard](https://dash.cloudflare.com/)

##### “turnstile_secret” `[string]`
- Jika Anda ingin menggunakan Cloudflare Turnstile dengan CIDRAM, Anda perlu memasukkan nilai di sini. Jika tidak, Anda dapat mengabaikannya.

Nilai ini dapat ditemukan di dashboard untuk layanan CAPTCHA Anda.

Lihat juga:
- [Cloudflare Dashboard](https://dash.cloudflare.com/)

##### “expiry” `[float]`
- Jumlah jam untuk mengingat instans CAPTCHA. Default = 720 (1 bulan).

##### “signature_limit” `[int]`
- Jumlah maksimum tanda tangan yang diperbolehkan sebelum penawaran CAPTCHA ditarik. Default = 1.

##### “log” `[string]`
- Mencatat hasil semua instans CAPTCHA? Jika ya, tentukan nama untuk digunakan untuk file pencatatan. Jika tidak, variabel ini harus kosong.

Kiat yang berguna: Anda dapat melampirkan informasi tanggal/waktu ke nama file log dengan menggunakan placeholder format waktu. Placeholder format waktu yang tersedia ditampilkan di <a onclick="javascript:toggleconfigNav('generalRow','generalShowLink')" href="#config_general_time_format">`general➡time_format`</a>.

#### “legal” (Kategori)
Konfigurasi untuk persyaratan hukum.

##### “pseudonymise_ip_addresses” `[bool]`
- Pseudonimkan alamat IP saat pencatatan? True = Ya [Default]; False = Tidak.

Lihat juga:
- [9.3.5 IP ADDRESS PSEUDONYMISATION](https://github.com/CIDRAM/Docs/blob/master/readme.en.md#935-ip-address-pseudonymisation)

##### “privacy_policy” `[string]`
- Alamat kebijakan privasi yang relevan untuk ditampilkan di footer setiap halaman yang dihasilkan. Tentukan URL, atau biarkan kosong untuk menonaktifkan.

#### “template_data” (Kategori)
Konfigurasi untuk template dan tema.

##### “theme” `[string]`
- Tema yang akan digunakan untuk acara blokir dan permintaan CAPTCHA.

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
└─…Lainnya
```

##### “theme_mode” `[string]`
- Mode untuk tema yang akan digunakan untuk acara blokir dan permintaan CAPTCHA.

```
theme_mode
├─normal ("Normal")
└─inverted ("Terbalik")
```

##### “magnification” `[float]`
- Perbesaran font. Default = 1.

##### “css_url” `[string]`
- URL file CSS untuk tema kustom.

##### “block_event_title” `[string]`
- Judul halaman yang akan ditampilkan untuk acara blokir.

```
block_event_title
├─CIDRAM ("CIDRAM")
├─denied ("Akses ditolak!")
└─…Lainnya
```

##### “captcha_title” `[string]`
- Judul halaman yang akan ditampilkan untuk permintaan CAPTCHA.

```
captcha_title
├─CIDRAM ("CIDRAM")
└─…Lainnya
```

##### “custom_header” `[string]`
- Disisipkan sebagai HTML di awal semua halaman "akses ditolak". Ini dapat berguna jika Anda ingin menyertakan logo situs web, header yang disesuaikan, skrip, atau hal serupa di semua halaman tersebut.

##### “custom_footer” `[string]`
- Disisipkan sebagai HTML di akhir semua halaman "akses ditolak". Ini dapat berguna jika Anda ingin menyertakan pemberitahuan hukum, tautan kontak, informasi bisnis, atau hal serupa di semua halaman tersebut."

#### “rate_limiting” (Kategori)
Konfigurasi untuk pembatasan laju (tidak direkomendasikan untuk penggunaan umum).

Perlu diingat bahwa seperti halnya semua fitur CIDRAM lainnya, fitur pembatasan laju CIDRAM hanya dapat diterapkan untuk halaman dan sumber daya yang terhubung dengan CIDRAM. Ini biasanya berarti bahwa sumber daya yang bukan PHP tidak akan dicakup kecuali jika secara eksplisit dilayani oleh sumber daya PHP yang terhubung. Jika Anda dapat menggunakan modul server, cPanel, atau alat jaringan lain untuk menerapkan pembatasan laju, akan lebih baik menggunakannya daripada fitur pembatasan laju CIDRAM. Perlu diingat juga bahwa pengguna yang sangat bertekad dapat dengan mudah menghindari pembatasan laju dengan memutar alamat IP mereka, atau dengan beralih ke penyedia proksi atau VPN yang belum diketahui oleh CIDRAM, dan perlu diingat bahwa pembatasan laju bisa sangat mengganggu bagi pengguna akhir. Kadang-kadang hal itu mungkin diperlukan, tetapi jarang diinginkan.

##### “max_bandwidth” `[string]`
- Jumlah maksimum bandwidth yang diizinkan dalam periode tunjangan sebelum mengaktifkan pembatasan laju untuk permintaan di masa mendatang. Nilai 0 menonaktifkan jenis pembatasan laju ini. Default = 0KB.

##### “max_requests” `[int]`
- Jumlah maksimum permintaan yang diizinkan dalam periode tunjangan sebelum mengaktifkan pembatasan laju untuk permintaan di masa mendatang. Nilai 0 menonaktifkan jenis pembatasan laju ini. Default = 0.

##### “precision_ipv4” `[int]`
- Presisi yang akan digunakan saat melacak penggunaan IPv4. Nilai mencerminkan ukuran blok CIDR. Atur ke 32 untuk presisi terbaik. Default = 32.

##### “precision_ipv6” `[int]`
- Presisi yang akan digunakan saat melacak penggunaan IPv6. Nilai mencerminkan ukuran blok CIDR. Atur ke 128 untuk presisi terbaik. Default = 128.

##### “allowance_period” `[string]`
- Durasi untuk melacak penggunaan. Default = 0°0′0″.

##### “exceptions” `[string]`
- Pengecualian (yaitu, permintaan yang seharusnya tidak dibatasi). Hanya relevan ketika pembatasan laju diaktifkan.

```
exceptions
├─Whitelisted ("Permintaan yang masuk daftar putih")
├─Verified ("Permintaan yang diverifikasi dari mesin pencari dan media sosial")
└─FE ("Permintaan ke front-end CIDRAM")
```

##### “segregate” `[bool]`
- Haruskah kuota untuk domain dan host yang berbeda dipisahkan atau dibagikan? True = Kuota akan dipisahkan. False = Kuota akan dibagikan [Default].

#### “supplementary_cache_options” (Kategori)
Opsi cache tambahan. Catatan: Mengubah nilai ini berpotensi mengeluarkan Anda dari sesi.

##### “prefix” `[string]`
- Nilai yang ditentukan di sini akan ditambahkan di awal semua kunci entri cache. Default = "CIDRAM_". Ketika ada beberapa instalasi di server yang sama, ini dapat berguna untuk menjaga cache mereka agar terpisah satu sama lain.

##### “enable_apcu” `[bool]`
- Menentukan apakah akan mencoba menggunakan APCu untuk caching. Default = True.

##### “enable_memcached” `[bool]`
- Menentukan apakah akan mencoba menggunakan Memcached untuk caching. Default = False.

##### “enable_redis” `[bool]`
- Menentukan apakah akan mencoba menggunakan Redis untuk caching. Default = False.

##### “enable_pdo” `[bool]`
- Menentukan apakah akan mencoba menggunakan PDO untuk caching. Default = False.

##### “memcached_host” `[string]`
- Nilai host Memcached. Default = localhost.

##### “memcached_port” `[int]`
- Nilai port Memcached. Default = "11211".

##### “redis_host” `[string]`
- Nilai host Redis. Default = localhost.

##### “redis_port” `[int]`
- Nilai port Redis. Default = "6379".

##### “redis_timeout” `[float]`
- Nilai batas waktu Redis. Default = "2.5".

##### “redis_database_number” `[int]`
- Nomor basis data Redis. Default = 0. Catatan: Tidak dapat menggunakan nilai selain 0 dengan Redis Cluster.

##### “pdo_dsn” `[string]`
- Nilai DSN PDO. Default = "mysql:dbname=cidram;host=localhost;port=3306".

__FAQ.__ *<a href="https://github.com/CIDRAM/Docs/blob/master/readme.id.md#user-content-HOW_TO_USE_PDO" hreflang="id-ID">Apa itu "PDO DSN"? Bagaimana saya bisa menggunakan PDO dengan CIDRAM?</a>*

##### “pdo_username” `[string]`
- Nama pengguna PDO.

##### “pdo_password” `[string]`
- Kata sandi PDO.

#### “bypasses” (Kategori)
Konfigurasi untuk bypass tanda tangan default.

##### “used” `[string]`
- Bypass mana yang harus digunakan?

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


### 6. <a name="SECTION6"></a>FORMAT TANDA TANGAN

#### 6.0 DASAR-DASAR (UNTUK FILE TANDA TANGAN)

Semua tanda tangan IPv4 mengikuti format: `xxx.xxx.xxx.xxx/yy [Function] [Param]`.
- `xxx.xxx.xxx.xxx` merupakan awal dari blok CIDR (oktet dari alamat IP pertama dalam blok).
- `yy` merupakan ukuran dari blok CIDR [1-32].
- `[Function]` menginstruksikan skrip apa yang harus dilakukan dengan tanda tangan (bagaimana tanda tangan harus dianggap).
- `[Param]` merupakan informasi tambahan apa pun yang mungkin diperlukan oleh `[Function]`.

Semua tanda tangan IPv6 mengikuti format: `xxxx:xxxx:xxxx:xxxx::xxxx/yy [Function] [Param]`.
- `xxxx:xxxx:xxxx:xxxx::xxxx` merupakan awal dari blok CIDR (oktet dari alamat IP pertama dalam blok). Notasi lengkap dan notasi disingkat keduanya diterima (dan masing-masing HARUS mengikuti standar tepat dan relevan dari notasi IPv6, tetapi dengan satu pengecualian: alamat IPv6 tidak pernah dapat dimulai dengan singkatan bila digunakan dalam tanda tangan untuk skrip ini, karena cara di mana CIDR-CIDR direkonstruksi oleh skrip ini; Sebagai contoh, `::1/128` harus diungkapkan, bila digunakan dalam tanda tangan, sebagai `0::1/128`, dan `::0/128` diungkapkan sebagai `0::/128`).
- `yy` merupakan ukuran dari blok CIDR [1-128].
- `[Function]` menginstruksikan skrip apa yang harus dilakukan dengan tanda tangan (bagaimana tanda tangan harus dianggap).
- `[Param]` merupakan informasi tambahan apa pun yang mungkin diperlukan oleh `[Function]`.

Jeda baris yang gaya Unix (`%0A`, atau `\n`) DIREKOMENDASIKAN untuk file tanda tangan dalam CIDRAM. Jenis/Gaya lain (misalnya, jeda baris yang gaya Windows `%0D%0A` atau `\r\n`, jeda baris yang gaya Mac `%0D` atau `\r`, dll) MUNGKIN digunakan, tetapi TIDAK disukai. Setiap jeda baris yang bukan gaya Unix akan dinormalisasi menjadi jeda baris gaya Unix oleh skrip ini.

Notasi CIDR tepat dan benar diperlukan; Jika tidak digunakan, skrip TIDAK akan mengenali tanda tangan. Selain itu, semua tanda tangan CIDR dari skrip ini HARUS dimulai dengan alamat IP yang nomor IP dapat membagi secara merata ke divisi blok diwakili oleh ukuran dari blok CIDR-nya (misalnya, jika Anda ingin memblokir semua IP dari `10.128.0.0` ke `11.127.255.255`, `10.128.0.0/8` akan TIDAK diakui oleh skrip ini, tetapi `10.128.0.0/9` dan `11.0.0.0/9` digunakan bersama, AKAN diakui oleh skrip ini).

Apa pun dalam file tanda tangan tidak diakui sebagai tanda tangan atau sebagai sintaks terkait tanda tangan oleh skrip ini akan DIABAIKAN, oleh karena itu berarti Anda dapat dengan aman menempatkan setiap data lain yang Anda inginkan ke dalam file tanda tangan tanpa melanggar mereka dan tanpa melanggar skrip. Komentar diterima dalam file tanda tangan, dan tidak ada format khusus yang diperlukan untuknya. Hash yang gaya Shell untuk komentar lebih disukai, tetapi tidak ditegakkan; Fungsional, tidak ada bedanya untuk skrip apakah Anda memilih menggunakan hash gaya Shell untuk komentar, tetapi menggunakan hash yang gaya Shell membantu IDE dan editor teks biasa untuk benar menyoroti berbagai bagian dari file tanda tangan (dan sebagainya, hash yang gaya Shell dapat membantu sebagai bantuan visual saat mengedit).

Kemungkinan nilai-nilai `[Function]` adalah sebagai berikut:
- Run
- Whitelist
- Greylist
- Deny

Jika "Run" digunakan, ketika tanda tangan dipicu, skrip akan mencoba untuk mengeksekusi (menggunakan pernyataan `require_once`) skrip PHP eksternal, yang ditentukan oleh nilai `[Param]` (direktori kerja harus direktori "/vault/" skrip ini).

Contoh: `127.0.0.0/8 Run example.php`

Hal ini dapat berguna jika Anda ingin mengeksekusi beberapa kode PHP yang spesifik untuk beberapa IP dan/atau CIDR tertentu.

Jika "Whitelist" digunakan, ketika tanda tangan dipicu, skrip akan mengatur ulang semua pendeteksian (jika ada) dan menghentikan fungsi pengujian. `[Param]` diabaikan. Fungsi ini setara dengan membolehkan akses untuk IP tertentu atau CIDR.

Contoh: `127.0.0.1/32 Whitelist`

Jika "Greylist" digunakan, ketika tanda tangan dipicu, skrip akan mengatur ulang semua pendeteksian (jika sudah ada setiap pendeteksian) dan melompat ke file tanda tangan berikutnya untuk melanjutkan proses. `[Param]` diabaikan.

Contoh: `127.0.0.1/32 Greylist`

Jika "Deny" digunakan, ketika tanda tangan dipicu, dengan asumsi tidak ada tanda tangan daftar putih telah memicu untuk alamat IP yang diberikan dan/atau CIDR yang diberikan, akses ke halaman yang dilindungi akan ditolak. "Deny" adalah yang ingin Anda gunakan untuk benar-benar memblokir alamat IP dan/atau CIDR. Ketika tanda tangan apa pun yang memanfaatkan "Deny" dipicu, halaman skrip "Akses Ditolak" akan dihasilkan dan permintaan untuk halaman yang dilindungi akan dihentikan.

Nilai `[Param]` yang diterima oleh "Deny" akan diurai ke output halaman "Akses Ditolak", diberikan kepada klien/pengguna sebagai alasan yang dikutip untuk akses mereka ke halaman yang diminta ditolak. Ini bisa menjadi kalimat pendek dan sederhana, menjelaskan mengapa Anda memilih untuk memblokir mereka (apa pun harus cukup, bahkan pesan sederhana "Saya tidak ingin Anda di website saya"), atau satu dari segelintir kecil kata-kata pendek disediakan oleh skrip, bahwa jika digunakan, akan digantikan oleh skrip dengan penjelasan pra-siap mengapa klien/pengguna diblokir.

Penjelasan pra-siap memiliki dukungan L10N dan dapat diterjemahkan oleh skrip berdasarkan bahasa yang Anda tentukan untuk direktif `lang` dari konfigurasi skrip. Selain itu, Anda dapat menginstruksikan skrip untuk mengabaikan tanda tangan "Deny" berdasarkan nilai `[Param]` mereka (jika mereka menggunakan kata-kata singkat) melalui direktif-direktif yang ditentukan oleh konfigurasi skrip (setiap kata singkat memiliki direktif yang sesuai untuk memproses sesuai tanda tangan atau mengabaikannya). Nilai dari `[Param]` yang tidak menggunakan kata-kata singkat, bagaimanapun, tidak memiliki dukungan L10N dan karena itu TIDAK akan diterjemahkan oleh skrip ini, dan tambahan, tidak bisa langsung dikontrol oleh konfigurasi skrip.

Kata-kata singkat yang tersedia adalah:
- Attacks
- Bogon
- Cloud
- Generic
- Legal
- Malware
- Proxy
- Spam

#### 6.1 TAG

##### 6.1.0 TAG BAGIAN

Jika Anda ingin membagi tanda tangan kustom Anda ke bagian individual, Anda dapat mengidentifikasi bagian individual untuk skrip dengan menambahkan "tag bagian" segera setelah tanda tangan dari setiap bagian, bersama dengan nama bagian tanda tangan Anda (lihat contoh di bawah ini).

```
# Bagian 1.
1.2.3.4/32 Deny Bogon
2.3.4.5/32 Deny Cloud
4.5.6.7/32 Deny Generic
5.6.7.8/32 Deny Spam
6.7.8.9/32 Deny Proxy
Tag: Bagian 1
```

Untuk mematahkan tag bagian dan untuk memastikan bahwa tag tidak salah mengidentifikasi untuk bagian tanda tangan dari sebelumnya dalam file tanda tangan, hanya memastikan bahwa setidaknya ada dua jeda baris berturut-turut antara tag Anda dan bagian tanda tangan sebelumnya Anda. Tanda tangan apa pun yang tidak di-tag akan default ke "IPv4" atau "IPv6" (tergantung pada jenis tanda tangan yang dipicu).

```
1.2.3.4/32 Deny Bogon
2.3.4.5/32 Deny Cloud

4.5.6.7/32 Deny Generic
5.6.7.8/32 Deny Spam
Tag: Bagian 1
```

Dalam contoh di atas `1.2.3.4/32` dan `2.3.4.5/32` akan di-tag sebagai "IPv4", sedangkan `4.5.6.7/32` dan `5.6.7.8/32` akan di-tag sebagai "Bagian 1".

Logika sama ini dapat diterapkan untuk memisahkan jenis tag lainnya juga.

Secara khusus, tag bagian bisa sangat berguna untuk debugging bila terjadi positif palsu, dengan menyediakan sarana mudah untuk menemukan sumber masalah yang tepat, dan bisa sangat berguna untuk menyaring entri file log saat melihat file log melalui halaman log depan (nama bagian dapat diklik melalui halaman log depan dan dapat digunakan sebagai kriteria penyaringan). Jika tag bagian diabaikan untuk beberapa tanda tangan tertentu, saat tanda tangan dipicu, CIDRAM menggunakan nama file tanda tangan beserta jenis alamat IP yang diblokir (IPv4 atau IPv6) sebagai fallback, dan demikian, tag bagian sepenuhnya opsional. Namun, tag bagian mungkin direkomendasikan dalam beberapa kasus, seperti ketika file tanda tangan diberi nama samar-samar atau bila mungkin sulit untuk secara jelas mengidentifikasi sumber tanda tangan yang menyebabkan permintaan diblokir.

##### 6.1.1 TAG KEDALUWARSA

Jika Anda ingin tanda tangan untuk berakhir setelah beberapa waktu, dengan cara yang sama untuk tag bagian, Anda dapat menggunakan "tag kedaluwarsa" untuk menentukan kapan tanda tangan harus berhenti menjadi valid. Tag kedaluwarsa menggunakan format `TTTT.BB.HH` (lihat contoh di bawah ini).

```
# Bagian 1.
1.2.3.4/32 Deny Generic
2.3.4.5/32 Deny Generic
Expires: 2016.12.31
```

Tanda tangan kedaluwarsa tidak akan pernah dipicu pada permintaan apa pun, tidak masalah apa.

##### 6.1.2 TAG ASAL

Jika Anda ingin menentukan negara asal untuk beberapa tanda tangan tertentu, Anda dapat melakukannya dengan menggunakan "tag asal". Tag asal menerima kode "[ISO 3166-1 Alpha-2](https://id.wikipedia.org/wiki/ISO_3166-1)" yang sesuai dengan negara asal untuk tanda tangan yang berlaku. Kode ini harus ditulis dalam huruf besar (huruf kecil atau huruf campuran tidak akan ditampilkan dengan benar). Saat tag asal digunakan, tag itu ditambahkan ke entri bidang log "Mengapa Diblokir" untuk setiap permintaan yang diblokir akibat tanda tangan yang diterapkan tag.

Jika komponen "flags CSS" opsional diinstal, saat melihat logfile melalui halaman log depan, informasi yang ditambahkan oleh tag asal akan diganti dengan bendera negara yang sesuai dengan informasi tersebut. Informasi ini, apakah dalam bentuk mentah atau sebagai bendera negara, dapat diklik, dan saat diklik, akan menyaring entri log dengan cara entri serupa lainnya (secara efektif membiarkan mereka mengakses halaman log untuk menyaring dengan cara negara asal).

Catat: Secara teknis, ini bukan geolokasi, karena ini tidak melibatkan pencarian informasi spesifik terkait dengan IP, tetapi hanya memungkinkan kita untuk secara eksplisit menyatakan negara asal untuk setiap permintaan yang diblokir oleh tanda tangan tertentu. Lebih dari satu tag asal diperbolehkan di bagian tanda tangan sama.

Contoh hipotetis:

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

Tag apa pun dapat digunakan bersamaan, dan semua tag bersifat opsional (lihat contoh di bawah ini).

```
# Contoh Bagian.
1.2.3.4/32 Deny Generic
Origin: US
Tag: Contoh Bagian
Expires: 2016.12.31
```

##### 6.1.3 TAG PENANGGUH

Ketika sejumlah besar file tanda tangan diinstal dan aktif digunakan, instalasi bisa menjadi sangat kompleks, dan mungkin ada beberapa tanda tangan yang tumpang tindih. Dalam kasus ini, untuk mencegah banyak tanda tangan tumpang tindih dipicu selama kejadian blokir, tag penangguh dapat digunakan untuk menangguhkan bagian tanda tangan tertentu dalam kasus di mana beberapa file tanda tangan kustom lainnya diinstal dan aktif digunakan. Ini mungkin berguna jika beberapa tanda tangan diperbarui lebih sering daripada yang lain, untuk menangguhkan tanda tangan yang kurang sering diperbarui untuk mendukung tanda tangan yang lebih sering diperbarui.

Tag penangguh digunakan serupa dengan jenis tag lainnya. Nilai tag harus cocok dengan file tanda tangan yang diinstal dan aktif digunakan untuk ditangguhkan.

Contoh:

```
1.2.3.4/32 Deny Generic
Origin: AA
2.3.4.5/32 Deny Generic
Origin: BB
Defers to: preferred_signatures.dat
```

##### 6.1.4 TAG PROFIL

Tag profil menyediakan sarana untuk menampilkan informasi tambahan di halaman pengujian IP, dan dapat dimanfaatkan oleh modul dan aturan tambahan untuk perilaku yang lebih kompleks dan pengambilan keputusan yang lebih baik.

Tag profil digunakan serupa dengan jenis tag lainnya. Nilai untuk tag profil dapat digunakan sebagai kondisi untuk modul dan aturan tambahan. Tag profil dapat memberikan beberapa nilai dengan memisahkan nilai tersebut dengan titik koma. Pengguna tidak pernah melihat nilai untuk tag profil.

Contoh:

```
1.2.3.4/32 Deny Generic
2.3.4.5/32 Deny Generic
Profile: Example;Just some generic stuff;Foo;Bar
Origin: BB
```

##### 6.1.5 RENTANG TANGGAL UNTUK MASING-MASING TANDA TANGAN

Tag kedaluwarsa berlaku untuk keseluruhan bagian tanda tangan. Untuk membatasi satu tanda tangan pada rentang tanggal tertentu, tambahkan `from`, `until`, atau keduanya di akhir baris tanda tangan.

```
# Aktif mulai awal 1 Januari 2027.
1.2.3.4/32 Deny Generic from 2027.01.01

# Aktif hingga awal 1 Februari 2027.
2.3.4.5/32 Deny Generic until 2027.02.01

# Hanya aktif selama Januari 2027.
4.5.6.7/32 Deny Generic from 2027.01.01 until 2027.02.01
```

- Tanggal harus menggunakan format `TTTT.BB.HH` atau `TTTT-BB-HH`.
- Sebuah tanda tangan mulai berlaku pada pukul 00:00 di tanggal `from`, dan berhenti berlaku pada pukul 00:00 di tanggal `until` (tanggal `until` itu sendiri tidak termasuk). Zona waktu diatur melalui direktif konfigurasi `general➡timezone`.
- Saat menggunakan keduanya, `from` harus ditulis sebelum `until`. Dalam urutan sebaliknya, `until` tidak dikenali sebagai batas tanggal, melainkan tetap menjadi bagian dari nilai `[Param]`.
- Batasan tanggal dapat berfungsi dengan atau tanpa nilai `[Param]` (misalnya, `1.2.3.4/32 Whitelist until 2027.02.01`) mulai CIDRAM v4.2.4. Pada versi-versi sebelumnya, elemen tersebut diabaikan jika terdapat pada tanda tangan yang tidak memiliki nilai `[Param]`, sehingga tanda tangan `Whitelist` atau `Greylist` yang disertai keterangan tanggal akan selalu aktif. Untuk versi-versi tersebut, tambahkan kata apa pun sebagai nilai `[Param]` (misalnya, `1.2.3.4/32 Whitelist Temporary until 2027.02.01`).

Aturan tambahan juga mendukung batasan tanggal (lihat [tanggal mulai dan tanggal berakhir aturan tambahan](#user-content-AUX_DATES)).

#### 6.2 YAML

##### 6.2.0 DASAR-DASAR YAML

Bentuk sederhana markup YAML dapat digunakan dalam file tanda tangan untuk tujuan mendefinisikan perilaku dan direktif spesifik untuk bagian tanda tangan individu. Ini mungkin berguna jika Anda ingin nilai direktif konfigurasi berbeda atas dasar tanda tangan individu dan bagian tanda tangan (sebagai contoh; jika Anda ingin memberikan alamat email untuk tiket dukungan untuk setiap pengguna diblokir oleh satu tanda tangan tertentu, tetapi tidak ingin memberikan alamat email untuk tiket dukungan untuk pengguna diblokir oleh tanda tangan lain; jika Anda ingin beberapa tanda tangan spesifik untuk memicu halaman redireksi; jika Anda ingin menandai bagian tanda tangan untuk digunakan dengan hCaptcha; jika Anda ingin mencatat upaya akses yang diblokir ke file terpisah berdasarkan tanda tangan individu dan/atau bagian tanda tangan).

Penggunaan YAML markup dalam file tanda tangan sepenuhnya opsional (yaitu, Anda dapat menggunakannya jika Anda ingin melakukannya, tetapi Anda tidak diharuskan untuk melakukannya), dan mampu memanfaatkan kebanyakan (tetapi tidak semua) direktif konfigurasi.

Catat: Implementasi markup YAML di CIDRAM sangat sederhana dan sangat terbatas; hal ini dimaksudkan untuk memenuhi kebutuhan spesifik untuk CIDRAM dengan cara yang memiliki keakraban dari YAML markup, tetapi tidak mengikuti spesifikasi resmi (dan karena itu tidak akan berperilaku sama seperti implementasi yang lebih menyeluruh di tempat lain, dan mungkin tidak sesuai untuk proyek-proyek lain di tempat lain).

Dalam CIDRAM, segmen markup YAML diidentifikasi untuk skrip oleh tiga tanda hubung ("---"), dan mengakhiri dengan mengandung bagian tanda tangan mereka oleh dua jeda baris. Segmen markup YAML dalam bagian tanda tangan terdiri dari tiga tanda hubung pada baris segera setelah daftar CIDR dan tag apa pun, diikuti dengan daftar dua dimensi dari pasangan kunci-nilai (dimensi pertama, kategori direktif konfigurasi; dimensi kedua, direktif konfigurasi) yang menunjukkan direktif konfigurasi yang harus dimodifikasi (dan nilainya) setiap kali tanda tangan dalam bagian tanda tangan tersebut dipicu (lihat contoh di bawah ini).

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

#### 6.3 INFORMASI TAMBAHAN

##### 6.3.0 MENGABAIKAN BAGIAN TANDA TANGAN

Juga, jika Anda ingin CIDRAM sama sekali mengabaikan beberapa bagian tertentu dalam salah satu file tanda tangan, Anda dapat menggunakan file `ignore.dat` untuk menentukan bagian untuk mengabaikan. Pada baris baru, tulis `Ignore`, diikuti dengan spasi, diikuti dengan nama bagian yang Anda ingin CIDRAM abaikan (lihat contoh di bawah ini).

```
Ignore Bagian 1
```

Ini juga dapat dicapai dengan menggunakan antarmuka yang disediakan oleh halaman "daftar bagian" dari front-end CIDRAM.

##### 6.3.1 ATURAN TAMBAHAN

Jika Anda merasa bahwa menulis file tanda tangan atau modul kustom Anda sendiri terlalu rumit untuk Anda, alternatif yang lebih sederhana mungkin menggunakan antarmuka yang disediakan oleh halaman "aturan tambahan" dari front-end CIDRAM. Dengan memilih opsi yang sesuai dan menentukan detail tentang jenis permintaan spesifik, Anda dapat menginstruksikan CIDRAM cara menanggapi permintaan tersebut. "Aturan tambahan" dijalankan setelah semua file tanda tangan dan modul telah selesai dijalankan.

###### 6.3.1.1 KONDISI ATURAN TAMBAHAN

Setiap aturan tambahan dapat menguji nilai dari permintaan, seperti alamat IP, agen pengguna, URI, penghitungan tanda tangan, atau alasan pemblokiran. Untuk setiap kondisi, pilih metode pencocokan dan masukkan satu atau lebih nilai. Kondisi juga dapat dibalik dengan memilih opsi "tidak sama dengan" (≠) daripada opsi "sama dengan" (=) (dengan metode pencocokan lain, ini dapat ditampilkan sebagai ≇ dan ≅, atau sebagai ≉ dan ≈). Dalam data aturan tambahan, ini masing-masing tercantum di bawah `But not if matches` dan `If matches`.

Metode pencocokan yang tersedia adalah:

- **Perbandingan string langsung** membandingkan nilai kondisi secara langsung dengan nilai yang diberikan. Perbandingan numerik juga didukung saat nilai yang diberikan dimulai dengan `>`, `>=`, `<`, atau `<=` diikuti dengan angka. Contohnya termasuk `>1000`, `>=100`, `<10`, dan `<=1`. Perbandingan langsung dan numerik berguna untuk nilai seperti `SignatureCount` dan `Infractions`.
- **Wildcard gaya Windows** menggunakan `*` untuk mencocokkan nol atau lebih karakter. Misalnya, `Mozilla*Firefox*` mencocokkan string agen pengguna yang berisi identifier Mozilla dan Firefox. Pencocokan peka huruf besar/kecil dan berlaku untuk seluruh nilai. Metode ini tidak menggunakan `?` atau karakter wildcard lainnya.
- **Ekspresi reguler** menggunakan pola PHP/PCRE. Pola harus menyertakan pembatas dan dapat menyertakan flag, misalnya `/^Cloud service.*$/i`. Grup tangkapan dapat digunakan dalam nama aturan atau alasan pemblokiran terperinci dengan referensi balik seperti `\1`.
- **Deteksi otomatis** mendeteksi sintaks ekspresi reguler saat nilai yang diberikan memiliki bentuk pola berbatas yang valid. Jika tidak, ia menggunakan wildcard gaya Windows saat nilai berisi `*`, atau perbandingan langsung/numerik saat tidak berisi. Gunakan metode ini saat nilai dari aturan kemungkinan memerlukan format berbeda, atau pilih metode secara eksplisit saat pencocokan yang dapat diprediksi dan tidak ambigu itu penting.

Bidang pencocokan menggunakan **Mengapa Diblokir** dan **Mengapa Diblokir (terperinci)** untuk jenis informasi yang berbeda:

- **Mengapa Diblokir** adalah alasan singkat dan kumulatif yang dicatat dalam log. Ini dapat menyertakan nama alasan singkat, data asal atau penyedia, dan data lokasi tanda tangan. Misalnya: `Cloud service ("UK-2 Limited", L19762:F0, [AE])`.
- **Mengapa Diblokir (terperinci)** adalah pesan yang lebih panjang yang dimaksudkan untuk menjelaskan pemblokiran kepada pengguna. Ini dapat berisi prosa atau HTML dan dapat berbeda dari satu bahasa atau tanda tangan ke bahasa atau tanda tangan lain.

Misalnya, untuk mencocokkan awalan `Cloud service` dari alasan terperinci, pilih **Wildcard gaya Windows** dan masukkan `Cloud service*`. Untuk mencocokkan alasan singkat hanya dengan teks yang tepat, pilih **Perbandingan string langsung** dan masukkan alasan singkat lengkap tanpa `!` di akhir, karena antarmuka dapat menambahkan tanda baca tersebut di luar nilai bidang yang disimpan.

Logika pencocokan menentukan apakah sebuah aturan dipicu:

- **Any** dipicu saat setidaknya satu kondisi `If matches` cocok. Kondisi `But not if matches` mengecualikan aturan.
- **All** mengharuskan setiap kondisi `If matches` cocok dan setiap kondisi `But not if matches` tidak cocok.

Aturan tanpa kondisi `If matches` dan hanya memiliki kondisi `But not if matches` juga dapat beroperasi sebagai aturan pengecualian dengan logika **All**: aturan itu dipicu jika tidak ada kondisi yang dikecualikan yang cocok.

Misalnya, data aturan tambahan ini mencocokkan permintaan dengan penghitungan tanda tangan tinggi dari profil non-ketat dan memblokirnya:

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

Aturan ini menggabungkan kondisi profil dan kondisi penghitungan tanda tangan numerik `>=3`. Karena menggunakan logika **All**, kedua kondisi harus cocok.

###### 6.3.1.2 <a name="AUX_DATES"></a>TANGGAL MULAI DAN KEDALUWARSA ATURAN TAMBAHAN

Aturan tambahan dapat secara opsional diberi tanggal mulai, tanggal kedaluwarsa, atau keduanya. Di halaman aturan tambahan, ini adalah bidang untuk kapan aturan harus mulai dan kapan harus kedaluwarsa. Dalam data aturan tambahan, keduanya bernama `From` dan `Expiry`:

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

Seperti batasan tanggal tanda tangan, formatnya adalah `YYYY.MM.DD` atau `YYYY-MM-DD`, dan aturan aktif mulai awal tanggal `From` hingga awal tanggal `Expiry`.

*`Method` mengatur metode pencocokan: `RegEx` untuk ekspresi reguler, `WinEx` untuk wildcard gaya Windows, atau `Auto` untuk mendeteksi secara otomatis. Jika dihilangkan, perbandingan string langsung yang digunakan.*

###### 6.3.1.3 GRUP TANGKAPAN DAN REFERENSI BALIK

Teks yang ditangkap oleh ekspresi reguler dapat dimasukkan ke dalam nama aturan (yang menjadi alasan singkat) dan ke dalam alasan pemblokiran terperinci. Gunakan `\1` untuk grup tangkapan pertama, `\2` untuk yang kedua, dan seterusnya.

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

Untuk permintaan dengan agen pengguna `Mozilla EvilBot/2.1`, alasan singkatnya adalah `Unwanted agent EvilBot`, dan alasan terperincinya adalah `Requests from EvilBot (version 2.1) aren't permitted.`.

Kondisi mana yang menyediakan teks yang ditangkap bergantung pada logika pencocokan:

- **Any**: Kondisi pertama yang cocok menyediakan teks yang ditangkap.
- **All**: Hanya kondisi yang dievaluasi terakhir yang menyediakan teks yang ditangkap. CIDRAM mengevaluasi kondisi dalam urutan tetapnya sendiri, bukan dalam urutan yang ditulis dalam aturan (misalnya, kueri dievaluasi sebelum perujuk, yang dievaluasi sebelum agen pengguna). Jika kondisi yang dievaluasi terakhir bukan ekspresi reguler dengan grup tangkapan, referensi balik tetap tidak diganti.

Teks yang ditangkap berasal dari permintaan, dan karena itu dapat dipilih oleh siapa pun yang mengirim permintaan. Mulai CIDRAM v4.2.4, karakter khusus HTML dalam teks yang ditangkap di-escape (sehingga dapat muncul sebagai entitas, seperti `&lt;`, di log). Versi sebelumnya menyisipkan teks yang ditangkap apa adanya, termasuk ke halaman yang ditampilkan kepada pengguna yang diblokir. Dalam kedua kasus, sebaiknya batasi grup tangkapan ke karakter yang Anda harapkan (seperti `[0-9.]+`), daripada menangkap apa saja (seperti `.+`).

###### 6.3.1.4 <a name="AUX_EMAIL"></a>NOTIFIKASI EMAIL

Aturan tambahan dapat mengirimkan email kepada Anda saat dipicu.

1. Instal komponen PHPMailer melalui halaman pembaruan front-end, dan isi direktif konfigurasinya.
2. Isi `general➡email_notification_address` dan `general➡email_notification_name`. Tidak ada notifikasi yang dihasilkan jika salah satunya kosong.
3. Di halaman aturan tambahan, aktifkan **Kirim notifikasi pemicu ke alamat notifikasi email yang dikonfigurasi** untuk aturan tersebut. Dalam data aturan tambahan, ini adalah `Email: true`.
4. Biarkan tahap **Proses antrean notifikasi pemicu email** tetap aktif di `general➡stages`.

Direktif `general➡email_notification_when` mengontrol kapan notifikasi dikirim:

Nilai | Perilaku
:--|:--
`Immediately` | Satu email dikirim untuk setiap permintaan yang memicu notifikasi.
`After24Hours` | Notifikasi diantrekan, dan dikirim bersama oleh permintaan pertama yang diproses setidaknya 24 jam setelah pengiriman sebelumnya.
`ManuallyOnly` | Notifikasi diantrekan sampai dipicu secara manual.

*Peringatan: `Immediately` tidak memiliki batas laju. Aturan yang sering cocok dapat menghasilkan volume email yang sangat besar. Gunakan hanya untuk aturan yang diperkirakan jarang cocok.*

Setiap notifikasi menyertakan detail permintaan, termasuk alamat IP lengkapnya, bahkan saat pseudonimisasi alamat IP diaktifkan.

**Memicu notifikasi yang diantrekan secara manual.** Notifikasi yang diantrekan juga dapat dikirim dari skrip PHP Anda sendiri, misalnya melalui cron. Ini berfungsi dengan `After24Hours` dan `ManuallyOnly`.

```PHP
<?php
require_once '/path/to/the/vault/directory/loader.php';
$CIDRAM = new \CIDRAM\CIDRAM\Core();
$CIDRAM->initialiseCache();
$CIDRAM->manuallyTrigger();
```

Sebelum CIDRAM v4.2.4, `initialiseCache` harus dipanggil sebelum `manuallyTrigger` (versi yang lebih baru melakukan ini secara otomatis). Jika konfigurasi atau file cache Anda tidak berada di lokasi defaultnya (misalnya, saat menggunakan file konfigurasi terpisah untuk setiap domain), berikan jalurnya ke konstruktor: `new \CIDRAM\CIDRAM\Core($ConfigurationPath, $CachePath)`.

Dengan `ManuallyOnly`, antrean dibuang jika tujuh hari berlalu tanpa notifikasi baru yang ditambahkan ke dalamnya, jadi jadwalkan skrip untuk berjalan lebih sering dari itu (misalnya, setiap hari):

```
0 6 * * * php /path/to/your/send-notifications.php
```

###### 6.3.1.5 WEBHOOK

Webhook adalah URL yang dikirimi data oleh CIDRAM saat sebuah aturan dipicu, yang dapat digunakan untuk memberi tahu perangkat lunak lain tentang peristiwa tersebut. Di halaman aturan tambahan, gunakan **Tambah webhook**. Dalam data aturan tambahan:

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

- CIDRAM mengirim permintaan `POST` yang berisi informasi tentang permintaan, seperti `ID`, `DateTime`, `IPAddr`, `UA`, `rURI`, `SignatureCount`, dan `WhyReason`.
- Placeholder seperti `{IPAddr}` atau `{UA}` di URL diganti dengan nilai yang sesuai (dienkode URL).
- Webhook berlaku apakah permintaan diblokir atau tidak.
- Tahap **Jalankan webhook** harus diaktifkan di `general➡stages` (aktif secara default).
- Webhook dipanggil saat permintaan pengunjung sedang diproses, jadi endpoint yang lambat menunda respons. Batas waktu default diatur oleh `general➡default_timeout`.
- Data yang dikirim menyertakan alamat IP lengkap pengunjung, bahkan saat pseudonimisasi alamat IP diaktifkan. Kirim hanya ke endpoint yang Anda percaya, sebaiknya melalui HTTPS, dan pertimbangkan kewajiban privasi Anda.

Bagian tanda tangan juga dapat mendefinisikan webhook, melalui [YAML](#user-content-SECTION6):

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

`Params` menambahkan bidang tambahan ke data yang dikirim, dan placeholder di nilainya diganti dengan nilai yang sesuai. Ini memerlukan CIDRAM v4.2.4 atau lebih baru (pada versi sebelumnya, menggunakannya menyebabkan kesalahan fatal).

##### 6.3.2 MENYIMPAN DAN MENGAKTIFKAN FILE TANDA TANGAN KUSTOM

Untuk CIDRAM v2 dan sebelumnya, di dalam vault, Anda akan menemukan dua file: `ipv4_custom.dat.RenameMe` dan `ipv6_custom.dat.RenameMe`. Anda dapat menyimpan tanda tangan kustom di file-file tersebut, atau, jika Anda mau, Anda dapat membuat file baru untuk tanda tangan kustom Anda, dan menamainya sesuai keinginan Anda. Untuk CIDRAM v2 dan sebelumnya, file tanda tangan kustom harus disimpan di direktori dasar vault.

Untuk CIDRAM v3 dan selanjutnya, tidak ada file yang disediakan sebelumnya untuk tanda tangan kustom, tetapi Anda juga dapat membuat file baru untuk tanda tangan kustom Anda, dengan menamainya sesuai keinginan Anda. Untuk CIDRAM v3 dan selanjutnya, file tanda tangan kustom harus disimpan di direktori "signatures" yang telah disiapkan di instalasi CIDRAM Anda.

Untuk "mengaktifkan" file tanda tangan kustom, file tersebut harus dikutip oleh direktif konfigurasi "ipv4" atau "ipv6" dalam file konfigurasi Anda (tergantung apakah file tanda tangan kustom tersebut ditujukan untuk tanda tangan IPv4 atau IPv6).

Untuk CIDRAM v2 dan sebelumnya, "ipv4" dan "ipv6" dapat ditemukan di bawah kategori konfigurasi "signatures".

Untuk CIDRAM v3 dan selanjutnya, "ipv4" dan "ipv6" dapat ditemukan di bawah kategori konfigurasi "components".

#### 6.4 <a name="MODULE_BASICS"></a>DASAR-DASAR (UNTUK MODUL)

Modul dapat digunakan untuk memperluas fungsionalitas CIDRAM, melakukan tugas tambahan, atau memproses logika tambahan.

Karena modul ditulis sebagai file PHP, jika Anda cukup mengenal basis kode CIDRAM, Anda dapat menyusun modul Anda sesuai keinginan Anda, dan menulis tanda tangan modul Anda sesuai keinginan Anda (dalam batasan untuk apa yang mungkin di PHP).

*Catat: Jika Anda tidak nyaman bekerja dengan kode PHP, menulis modul Anda sendiri tidak disarankan.*

Beberapa fungsi disediakan oleh CIDRAM yang dapat digunakan oleh modul, yang seharusnya membuatnya lebih sederhana dan mudah untuk menulis modul Anda sendiri. Informasi tentang fungsi ini dijelaskan di bawah ini.

#### 6.5 FUNGSIONALITAS MODUL

##### 6.5.0 "$this->trigger"

Tanda tangan modul biasanya ditulis dengan `$this->trigger`. Dalam kebanyakan kasus, method ini akan lebih penting daripada hal lain untuk tujuan penulisan modul.

`$this->trigger` menerima 4 parameter: `$Condition`, `$ReasonShort`, `$ReasonLong` (opsional), dan `$DefineOptions` (opsional).

Kebenaran dari `$Condition` dievaluasi, dan jika true/benar, tanda tangan "dipicu". Jika false/salah, tanda tangan *tidak* "dipicu". `$Condition` biasanya berisi kode PHP untuk mengevaluasi suatu kondisi yang harus menyebabkan permintaan diblokir.

`$ReasonShort` dikutip di bidang "Mengapa Diblokir" saat tanda tangan "dipicu".

`$ReasonLong` adalah pesan opsional yang akan ditampilkan kepada pengguna/klien saat mereka diblokir, untuk menjelaskan mengapa mereka diblokir. Default ke pesan "Akses Ditolak" standar saat dihilangkan.

`$DefineOptions` adalah array opsional yang berisi pasangan kunci/nilai, digunakan untuk menentukan opsi konfigurasi yang spesifik untuk instance permintaan. Opsi konfigurasi akan diterapkan saat tanda tangan "dipicu".

`$this->trigger` mengembalikan true/benar saat tanda tangan "dipicu", dan false/salah saat tidak.

##### 6.5.1 "$this->bypass"

Tanda tangan bypass biasanya ditulis dengan `$this->bypass`.

`$this->bypass` menerima 3 parameter: `$Condition`, `$ReasonShort`, dan `$DefineOptions` (opsional).

Kebenaran dari `$Condition` dievaluasi, dan jika true/benar, bypass "dipicu". Jika false/salah, bypass *tidak* "dipicu". `$Condition` biasanya berisi kode PHP untuk mengevaluasi suatu kondisi yang harus *tidak* menyebabkan permintaan diblokir.

`$ReasonShort` dikutip di bidang "Mengapa Diblokir" saat bypass "dipicu".

`$DefineOptions` adalah array opsional yang berisi pasangan kunci/nilai, digunakan untuk menentukan opsi konfigurasi yang spesifik untuk instance permintaan. Opsi konfigurasi akan diterapkan saat bypass "dipicu".

`$this->bypass` mengembalikan true/benar saat bypass "dipicu", dan false/salah saat tidak.

##### 6.5.2 "$this->dnsReverse"

Ini bisa digunakan untuk mengambil nama host dari alamat IP. Jika Anda ingin membuat modul untuk memblokir nama host, method ini bisa bermanfaat.

Contoh:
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

#### 6.6 MODUL VARIABEL

Modul berjalan dalam lingkup mereka sendiri, dan variabel apa pun yang ditentukan oleh modul tidak akan dapat diakses oleh modul lain, atau ke skrip utama, kecuali jika disimpan dalam array `$CIDRAM` (segala sesuatu yang lain dibuang setelah eksekusi modul selesai).

Tercantum di bawah ini adalah beberapa variabel umum yang mungkin berguna untuk modul Anda:

Variabel | Deskripsi
----|----
`$this->BlockInfo['DateTime']` | Tanggal dan waktu sekarang.
`$this->BlockInfo['IPAddr']` | Alamat IP untuk permintaan saat ini.
`$this->BlockInfo['IPAddrResolved']` | Jika alamat IP untuk permintaan saat ini adalah alamat 6to4, Teredo, atau ISATAP, alamat tersebut diselesaikan ke padanan IPv4-nya. Jika tidak, maka alamat IP untuk permintaan saat ini.
`$this->BlockInfo['ScriptIdent']` | Versi skrip CIDRAM.
`$this->BlockInfo['Query']` | "Query" untuk permintaan saat ini.
`$this->BlockInfo['Referrer']` | Perujuk untuk permintaan saat ini (jika ada).
`$this->BlockInfo['UA']` | Agen pengguna (user agent) untuk permintaan saat ini.
`$this->BlockInfo['UALC']` | Agen pengguna (user agent) untuk permintaan saat ini (di huruf kecil).
`$this->BlockInfo['ReasonMessage']` | Pesan yang akan ditampilkan ke pengguna/klien untuk permintaan saat ini jika diblokir.
`$this->BlockInfo['SignatureCount']` | Jumlah tanda tangan dipicu untuk permintaan saat ini.
`$this->BlockInfo['Signatures']` | Informasi referensi untuk tanda tangan yang dipicu untuk permintaan saat ini.
`$this->BlockInfo['WhyReason']` | Informasi referensi untuk tanda tangan yang dipicu untuk permintaan saat ini.
`$this->BlockInfo['Request_Method']` | Metode permintaan untuk permintaan saat ini.
`$this->BlockInfo['Protocol']` | Protokol untuk permintaan saat ini.

#### 6.7 <a name="REPORTING"></a>PELAPORAN

Modul dapat melaporkan alamat IP, dan dapat mendaftarkan "penangan laporan" untuk memutuskan apa yang terjadi dengan laporan tersebut (misalnya, mengirimnya ke layanan eksternal).

##### 6.7.0 MENGIRIM LAPORAN

`$this->Reporter->report` menerima 3 parameter: `$Categories` (integer atau array integer), `$Comments` (string atau array string), dan `$IP` (alamat IP yang dilaporkan). Nomor kategori mengikuti [kategori laporan AbuseIPDB](https://www.abuseipdb.com/categories).

Laporan untuk alamat IP yang sama digabungkan selama satu permintaan.

##### 6.7.1 MENDAFTARKAN PENANGAN LAPORAN

`$this->Reporter->addHandler` menerima callable, yang menerima 2 parameter:

- `array $Report`, berisi `Categories` (array nomor kategori), `Comments` (satu string, dimulai dengan `Automated report` serta tanggal dan waktu), dan `IP`.
- `string $DateTime`, waktu laporan dalam format ISO 8601.

Contoh modul ini memblokir permintaan untuk file tertentu, melaporkannya, dan menulis setiap laporan ke file:

```PHP
<?php
$this->Reporter->addHandler(function (array $Report, string $DateTime) {
    \file_put_contents($this->Vault . 'my-reports.log', $Report['IP'] . ' ' . $Report['Comments'] . "\n", \FILE_APPEND);
});

if ($this->trigger(\strpos($this->BlockInfo['rURI'], '/secret.sql') !== false, 'Probe')) {
    $this->Reporter->report([15, 21], ['Probe for SQL dumps detected.'], $this->BlockInfo['IPAddr']);
}
```

##### 6.7.2 KAPAN PENANGAN DIPANGGIL

Penangan dipanggil sekali untuk setiap alamat IP yang dilaporkan, setelah modul dan aturan tambahan selesai dijalankan. Catat:

- Laporan hanya diteruskan ke penangan jika memiliki setidaknya satu kategori dan setidaknya satu komentar.
- Tidak ada penangan yang dipanggil untuk permintaan yang masuk daftar putih, saat aturan tambahan menekan laporan, atau saat tahap **Jalankan pelaporan** dinonaktifkan.
- Saat tidak ada penangan yang terdaftar, laporan tidak dikirim ke mana pun. Jika `logging➡report_log` diatur, laporan dengan komentar tetap dicatat (ditandai sebagai gagal).

#### 6.8 <a name="READING_IP_TRACKING"></a>MEMBACA DATA PELACAKAN IP DARI KODE PHP LAIN

Kode PHP lain dapat membaca data pelacakan IP CIDRAM melalui cache-nya (CIDRAM v4+):

```PHP
<?php
require_once '/path/to/the/vault/directory/loader.php';
$CIDRAM = new \CIDRAM\CIDRAM\Core();
$CIDRAM->initialiseCache();

// The number of infractions for one IP address, or false if it isn't tracked.
$Infractions = $CIDRAM->Cache->getEntry('Tracking-192.0.2.1');

// All tracked IP addresses.
$Entries = $CIDRAM->Cache->getAllEntriesWhere('~^Tracking-(?!.*-MinimumTime$)(.+)$~', '\1');
foreach ($Entries as $IPAddr => $Entry) {
    echo $IPAddr . ': ' . $Entry['Data'] . ' infractions, expires ' . date('c', $Entry['Time']) . "\n";
}
```

Alamat IP dilarang saat jumlah pelanggarannya mencapai `signatures➡infraction_limit`. Jika konfigurasi atau file cache Anda tidak berada di lokasi defaultnya, berikan jalurnya ke konstruktor, seperti yang dijelaskan untuk [notifikasi email](#user-content-AUX_EMAIL).

---


### 7. <a name="SECTION7"></a>MASALAH KOMPATIBILITAS DIKETAHUI

Paket dan produk berikut telah ditemukan tidak bisa dioperasikan dengan CIDRAM:
- __[Endurance Page Cache](https://github.com/CIDRAM/CIDRAM/issues/52)__
- __[Mix.com](https://github.com/CIDRAM/CIDRAM/issues/80)__

Modul telah tersedia untuk memastikan bahwa paket dan produk berikut akan kompatibel dengan CIDRAM:
- __[BunnyCDN](https://github.com/CIDRAM/CIDRAM/issues/56)__
- __[Quic cloud](https://wordpress.org/support/topic/quic-dot-cloud-requires-all-ips-allowed/)__

*Lihat juga: [Bagan Kompatibilitas](https://maikuolan.github.io/Compatibility-Charts/).*

---


### 8. <a name="SECTION8"></a>PERTANYAAN YANG SERING DIAJUKAN (FAQ)

- [Dapat CIDRAM blok seluruh negara?](#user-content-BLOCK_ENTIRE_COUNTRIES)
- [Seberapa sering tanda tangan diperbarui?](#user-content-SIGNATURE_UPDATE_FREQUENCY)
- [Saya mengalami masalah ketika menggunakan CIDRAM dan saya tidak tahu apa yang harus saya lakukan! Tolong bantu!](#user-content-ENCOUNTERED_PROBLEM_WHAT_TO_DO)
- [Saya diblokir oleh CIDRAM dari situs web yang saya ingin mengunjungi! Tolong bantu!](#user-content-BLOCKED_WHAT_TO_DO)
- [Saya memblokir diri sendiri, atau terkunci dari instalasi CIDRAM saya sendiri! Bagaimana cara saya memulihkannya?](#user-content-RECOVERY)
- [Saya ingin menggunakan CIDRAM v2~v4 dengan versi PHP yang lebih tua dari 7.2; Anda dapat membantu?](#user-content-MINIMUM_PHP_VERSION_V3)
- [Dapatkah saya menggunakan satu instalasi CIDRAM untuk melindungi beberapa domain?](#user-content-PROTECT_MULTIPLE_DOMAINS)
- [Saya tidak ingin membuang waktu dengan menginstal ini dan membuatnya bekerja dengan situs web saya; Bisakah saya membayar Anda untuk melakukan semuanya untuk saya?](#user-content-PAY_YOU_TO_DO_IT)
- [Dapatkah saya mempekerjakan Anda atau pengembang proyek ini untuk pekerjaan pribadi?](#user-content-HIRE_FOR_PRIVATE_WORK)
- [Saya perlu modifikasi khusus, kustomisasi, dll; Apakah Anda bisa membantu?](#user-content-SPECIALIST_MODIFICATIONS)
- [Saya seorang pengembang, perancang situs web, atau programmer. Dapatkah saya menerima atau menawarkan pekerjaan yang berkaitan dengan proyek ini?](#user-content-ACCEPT_OR_OFFER_WORK)
- [Saya ingin berkontribusi pada proyek ini; Dapatkah saya melakukan ini?](#user-content-WANT_TO_CONTRIBUTE)
- [Dapatkah saya menggunakan cron untuk mengupdate secara otomatis?](#user-content-CRON_TO_UPDATE_AUTOMATICALLY)
- [Apa "pelanggaran"?](#user-content-WHAT_ARE_INFRACTIONS)
- [Dapatkah CIDRAM memblokir nama host?](#user-content-BLOCK_HOSTNAMES)
- [Apa yang bisa saya gunakan untuk "default_dns"?](#user-content-WHAT_CAN_I_USE_FOR_DEFAULT_DNS)
- [Dapatkah saya menggunakan CIDRAM untuk melindungi hal-hal selain daripada situs web (misalnya, server email, FTP, SSH, IRC, dll)?](#user-content-PROTECT_OTHER_THINGS)
- [Akankah masalah terjadi jika saya menggunakan CIDRAM pada saat yang sama dengan menggunakan layanan CDN atau cache?](#user-content-CDN_CACHING_PROBLEMS)
- [Akankah CIDRAM melindungi situs web saya dari serangan DDoS?](#user-content-DDOS_ATTACKS)
- [Ketika saya mengaktifkan atau menonaktifkan modul atau file tanda tangan melalui halaman pembaruan, itu memilah mereka secara alfanumerik dalam konfigurasi. Bisakah saya mengubah cara mereka disortir?](#user-content-CHANGE_COMPONENT_SORT_ORDER)
- [Apa itu "PDO DSN"? Bagaimana saya bisa menggunakan PDO dengan CIDRAM?](#user-content-HOW_TO_USE_PDO)
- [CIDRAM memblokir cronjobs; Bagaimana cara memperbaikinya?](#user-content-BLOCK_CRON)
- [Apa arti "dalam batas tanda tangan" dan "ditandai untuk digunakan" dalam konteks CAPTCHA?](#user-content-SIGNATURE_LIMIT_AND_MARKED)

#### <a name="BLOCK_ENTIRE_COUNTRIES"></a>Dapat CIDRAM blok seluruh negara?

Ya. Cara termudah untuk melakukan ini adalah dengan menginstal modul BGPView atau modul IP-API dan mengonfigurasinya sesuai dengan kebutuhan Anda.

#### <a name="SIGNATURE_UPDATE_FREQUENCY"></a>Seberapa sering tanda tangan diperbarui?

Frekuensi pembaruan bervariasi tergantung pada file tanda tangan. Semua penulis file tanda tangan CIDRAM umumnya mencoba untuk menjaga tanda tangan mereka tetap diperbarui sebanyak mungkin, tetapi karena semua dari kami memiliki komitmen lainnya, kehidupan kami di luar proyek, dan karena kami tidak dikompensasi finansial (yaitu, dibayar) untuk upaya kami pada proyek, jadwal pembaruan yang tepat tidak dapat dijamin. Umumnya, tanda tangan diperbarui ketika ada cukup waktu untuk memperbaruinya, dan umumnya, penulis mencoba untuk memprioritaskan berdasarkan kebutuhan dan frekuensi berbagai perubahan dalam rentang. Bantuan selalu dihargai jika Anda bersedia untuk menawarkan.

#### <a name="ENCOUNTERED_PROBLEM_WHAT_TO_DO"></a>Saya mengalami masalah ketika menggunakan CIDRAM dan saya tidak tahu apa yang harus saya lakukan! Tolong bantu!

- Apakah Anda menggunakan versi terbaru bagi perangkat lunak? Apakah Anda menggunakan versi terbaru bagi file tanda tangan Anda? Jika jawaban untuk salah satu dari dua pertanyaan ini adalah tidak, coba perbarui semuanya terlebih dahulu, dan memeriksa apakah masalah terus berlanjut. Jika terus berlanjut, lanjutkan membaca.
- Apakah Anda memeriksa semua dokumentasi? Jika tidak, silakan melakukannya. Jika masalah tidak dapat diselesaikan dengan menggunakan dokumentasi, lanjutkan membaca.
- Apakah Anda memeriksa **[halaman issues](https://github.com/CIDRAM/CIDRAM/issues)**, untuk melihat apakah masalah telah disebutkan sebelumnya? Jika sudah disebutkan sebelumnya, memeriksa apakah ada saran, ide, dan/atau solusi yang tersedia, dan ikuti sesuai yang diperlukan untuk mencoba untuk menyelesaikan masalah.
- Jika masalah masih berlanjut, silakan mencari bantuan dengan membuat issue baru di halaman issues.

#### <a name="BLOCKED_WHAT_TO_DO"></a>Saya diblokir oleh CIDRAM dari situs web yang saya ingin mengunjungi! Tolong bantu!

CIDRAM menyediakan sarana bagi pemilik situs web untuk memblokir lalu lintas yang tidak diinginkan, tetapi pemilik situs web bertanggung jawab untuk memutuskan bagaimana mereka ingin menggunakan CIDRAM. Dalam kasus positif palsu yang berkaitan dengan file tanda tangan yang biasanya disertakan dengan CIDRAM, koreksi dapat dibuat, tetapi dalam hal untuk tidak diblokir dari situs web tertentu, Anda harus menghubungi pemilik dari situs yang bersangkutan. Dalam kasus di mana koreksi dibuat, setidaknya, mereka harus memperbarui file tanda tangan mereka dan/atau memperbarui instalasi mereka, dan dalam kasus lain (seperti, misalnya, ketika mereka mengubah instalasi mereka, membuat tanda tangan kustom, dll), tanggung jawab untuk memecahkan masalah Anda sepenuhnya milik mereka, dan sepenuhnya di luar kendali kita.

#### <a name="RECOVERY"></a>Saya memblokir diri sendiri, atau terkunci dari instalasi CIDRAM saya sendiri! Bagaimana cara saya memulihkannya?

*Entri ini untuk pemilik dan administrator situs web. Jika Anda pengunjung yang diblokir dari situs web orang lain, lihat [entri di atas](#user-content-BLOCKED_WHAT_TO_DO) sebagai gantinya.*

Pilih situasi berikut yang paling menggambarkan keadaan Anda.

__Saya diblokir dari situs web saya, tetapi saya masih dapat mencapai front-end.__ Titik masuk front-end biasanya tidak dilindungi (lihat bagian 4.1), jadi Anda biasanya masih dapat masuk.
- Gunakan halaman "Pengujian IP" untuk menguji alamat IP Anda. Bidang "Mengapa Diblokir" akan memberi tahu Anda mengapa alamat tersebut diblokir.
- Jika alamat IP Anda dilarang karena pelanggaran, buka halaman "Pelacakan IP" dan hapus entrinya (lihat juga [Apa itu "pelanggaran"?](#user-content-WHAT_ARE_INFRACTIONS)).
- Jika tidak, buat aturan di halaman "Aturan Tambahan" yang menggunakan tindakan "Masukkan permintaan ke daftar putih", dengan kondisi untuk alamat IP Anda.

__Saya diblokir, dan saya tidak dapat mencapai front-end.__
- Coba akses front-end dari alamat IP lain (misalnya, melalui data seluler atau jaringan lain), lalu lanjutkan seperti di atas. Catat bahwa VPN mungkin juga diblokir.
- Atau, masukkan alamat IP Anda ke daftar putih dengan mengedit file secara langsung. Buat file tanda tangan kustom baru di direktori "signatures" yang berisi baris seperti `203.0.113.45/32 Whitelist` (gunakan alamat IP Anda sendiri; untuk IPv6, gunakan `/128`), dan kutip di direktif `ipv4` (atau `ipv6`) pada kategori `components` di file konfigurasi Anda (lihat bagian 6.3.2).

__Saya terkunci dari front-end karena terlalu banyak upaya login yang gagal__ ("Maximum number of login attempts exceeded"). Setelah `frontend➡max_login_attempts` upaya gagal (default = 5), CIDRAM menolak upaya login lebih lanjut dari alamat IP tersebut selama setidaknya satu hari (lebih lama jika Anda mengatur `max_login_attempts` lebih tinggi dari default).
- Anda dapat menunggu, atau masuk dari alamat IP lain.
- Atau, hapus cache. Jika Anda menggunakan cache flatfile (default saat tidak ada cache lain yang digunakan), hapus file `cache.dat` dari vault Anda. Ini juga membuang data cache lain (misalnya, statistik dan pelacakan IP), yang tidak memengaruhi fungsionalitas. Jika Anda menggunakan APCu, Memcached, Redis, atau PDO, hapus entri yang dimulai dengan nilai `supplementary_cache_options➡prefix` Anda (default = `CIDRAM_`) dari cache yang relevan, atau kosongkan cache tersebut, sesuai dengan pengaturan Anda.

__Saya lupa kata sandi front-end saya.__ Akun front-end disimpan di file konfigurasi Anda, sebagai entri bernama `user.` diikuti dengan nama pengguna, masing-masing berisi hash kata sandi dan nilai izin (`1` berarti akses penuh). Untuk mengganti kata sandi, buat hash baru (misalnya, menggunakan perintah di bawah ini), dan ganti nilai `password` di entri dengan hasilnya. Ubah lagi menjadi sesuatu yang hanya Anda ketahui secepat mungkin, dan jangan biarkan kata sandi default tetap ada.

```
php -r 'echo password_hash("your-new-password", PASSWORD_DEFAULT), "\n";'
```

__File konfigurasi saya hilang, rusak, atau terhapus (misalnya, oleh pembaruan).__
- CIDRAM terus berfungsi menggunakan nilai default dari `defaults.yml`, tetapi kustomisasi Anda tidak akan diterapkan, dan tidak ada yang dapat masuk ke front-end: untuk alasan keamanan, login default `admin`/`password` tidak disertakan dalam `defaults.yml`.
- Jika Anda memiliki cadangan (misalnya, yang diekspor dari halaman "Pencadangan"), pulihkan. Jika tidak, buat `config.yml` baru di vault yang hanya berisi entri akun, sebagai berikut (ganti hash dengan milik Anda sendiri), lalu masuk dan konfigurasikan ulang sesuai kebutuhan:

```YAML
user.admin:
 password: "$2y$10$..."
 permissions: 1
```

- Jika `defaults.yml` sendiri hilang atau tidak dapat dibaca, CIDRAM berhenti berfungsi sepenuhnya, menampilkan "[CIDRAM] Can't read the defaults file! Can't continue until this is resolved." Pulihkan `defaults.yml` dari salinan baru dari versi paket yang sama.
- Untuk menghindari situasi ini, ekspor cadangan konfigurasi Anda sebelum memperbarui atau melakukan perubahan besar.

__Menguji dari baris perintah.__ Jika Anda tidak dapat menggunakan front-end, Anda masih dapat memeriksa apakah alamat IP diblokir dengan menggunakan mode CLI. Buat skrip yang berisi berikut, jalankan dari terminal Anda (misalnya, `php /path/to/script.php`), dan masukkan `test` diikuti dengan alamat IP (mode CLI tidak dapat diakses melalui server web).

```PHP
<?php
require_once '/path/to/the/vault/directory/loader.php';
(new \CIDRAM\CIDRAM\FrontEnd())->cli();
```

__Sebagai upaya terakhir,__ Anda dapat sementara menghapus atau mengomentari titik masuk pelindung Anda (misalnya, entri `auto_prepend_file`, atau kode yang memanggil metode "protect") untuk menghentikan CIDRAM memblokir apa pun saat Anda memperbaiki masalah. Situs web Anda akan tidak dilindungi sampai Anda memulihkannya.

Jika situasi Anda tidak tercakup di sini, atau jika Anda memerlukan klarifikasi lebih lanjut, silakan buat issue baru di [halaman issues](https://github.com/CIDRAM/CIDRAM/issues).

#### <a name="MINIMUM_PHP_VERSION_V3"></a>Saya ingin menggunakan CIDRAM v2~v4 dengan versi PHP yang lebih tua dari 7.2; Anda dapat membantu?

Tidak. PHP≥7.2 adalah persyaratan minimum untuk CIDRAM v2~v4.

*Lihat juga: [Bagan Kompatibilitas](https://maikuolan.github.io/Compatibility-Charts/).*

#### <a name="PROTECT_MULTIPLE_DOMAINS"></a>Dapatkah saya menggunakan satu instalasi CIDRAM untuk melindungi beberapa domain?

Ya. Instalasi CIDRAM tidak secara alami terkunci pada domain tertentu, dan dengan demikian dapat digunakan untuk melindungi beberapa domain. Umumnya, kami mengacu pada instalasi CIDRAM yang hanya melindungi satu domain sebagai "instalasi domain tunggal" ("single-domain installations"), dan kami mengacu pada instalasi CIDRAM yang melindungi beberapa domain dan/atau sub-domain sebagai "instalasi domain beberapa" ("multi-domain installations"). Jika Anda mengoperasikan instalasi domain beberapa dan perlu menggunakan berbagai kumpulan file tanda tangan untuk berbagai domain, atau perlu CIDRAM untuk dikonfigurasi secara berbeda untuk domain berbeda, Anda bisa melakukan ini. Setelah memuat file konfigurasi (`config.yml`), CIDRAM akan memeriksa adanya "file untuk pengganti konfigurasi" spesifik untuk domain (atau sub-domain) yang diminta (`domain-yang-diminta.tld.config.yml`), dan jika ditemukan, setiap nilai konfigurasi yang ditentukan oleh file untuk pengganti konfigurasi akan digunakan untuk instance eksekusi daripada nilai konfigurasi yang ditentukan oleh file konfigurasi. File untuk pengganti konfigurasi identik dengan file konfigurasi, dan atas kebijaksanaan Anda, dapat berisi keseluruhan semua konfigurasi yang tersedia untuk CIDRAM, atau apa pun bagian kecil yang dibutuhkan yang berbeda dari nilai yang biasanya ditentukan oleh file konfigurasi. File untuk pengganti konfigurasi diberi nama sesuai dengan domain yang mereka inginkan (jadi, misalnya, jika Anda memerlukan file untuk pengganti konfigurasi untuk domain, `https://www.some-domain.tld/`, file untuk pengganti konfigurasi harus diberi nama sebagai `some-domain.tld.config.yml`, dan harus ditempatkan di dalam vault bersama file konfigurasi, `config.yml`). Nama domain untuk instance eksekusi berasal dari header permintaan `HTTP_HOST`; "www" diabaikan.

#### <a name="PAY_YOU_TO_DO_IT"></a>Saya tidak ingin membuang waktu dengan menginstal ini dan membuatnya bekerja dengan situs web saya; Bisakah saya membayar Anda untuk melakukan semuanya untuk saya?

Mungkin. Ini dipertimbangkan berdasarkan kasus per kasus. Beritahu kami apa yang Anda butuhkan, apa yang Anda tawarkan, dan kami akan memberitahu Anda jika kami dapat membantu.

#### <a name="HIRE_FOR_PRIVATE_WORK"></a>Dapatkah saya mempekerjakan Anda atau pengembang proyek ini untuk pekerjaan pribadi?

*Lihat di atas.*

#### <a name="SPECIALIST_MODIFICATIONS"></a>Saya perlu modifikasi khusus, kustomisasi, dll; Apakah Anda bisa membantu?

*Lihat di atas.*

#### <a name="ACCEPT_OR_OFFER_WORK"></a>Saya seorang pengembang, perancang situs web, atau programmer. Dapatkah saya menerima atau menawarkan pekerjaan yang berkaitan dengan proyek ini?

Ya. Lisensi kami tidak melarang hal ini.

#### <a name="WANT_TO_CONTRIBUTE"></a>Saya ingin berkontribusi pada proyek ini; Dapatkah saya melakukan ini?

Ya. Kontribusi untuk proyek ini sangat disambut baik. Silakan lihat "CONTRIBUTING.md" untuk informasi lebih lanjut.

#### <a name="CRON_TO_UPDATE_AUTOMATICALLY"></a>Dapatkah saya menggunakan cron untuk mengupdate secara otomatis?

Ya. API dibangun dalam front-end untuk berinteraksi dengan halaman pembaruan melalui skrip eksternal. Skrip terpisah, "[Cronable](https://github.com/Maikuolan/Cronable)", tersedia, dan dapat digunakan oleh cron manager atau cron scheduler untuk mengupdate paket ini dan paket didukung lainnya secara otomatis (skrip ini menyediakan dokumentasi sendiri).

#### <a name="WHAT_ARE_INFRACTIONS"></a>Apa "pelanggaran"?

"Penghitungan tanda tangan" dan "pelanggaran" keduanya berhubungan dengan tingkat keparahan dan jumlah tanda tangan yang dipicu selama permintaan tertentu, tidak peduli apakah karena file tanda tangan, modul, aturan tambahan, atau lainnya, tetapi sementara "penghitungan tanda tangan" hanya bertahan untuk permintaan tertentu itu, "pelanggaran" dapat bertahan atas sejumlah permintaan, selama ditentukan oleh `default_tracktime`.

Ini menyediakan mekanisme untuk memastikan bahwa permintaan dari sumber yang berpotensi berbahaya dapat diblokir pada permintaan berikutnya dari sumber tertentu yang telah diblokir selama permintaan sebelumnya dengan jumlah pelanggaran yang cukup.

#### <a name="BLOCK_HOSTNAMES"></a>Dapatkah CIDRAM memblokir nama host?

Ya. Ini dapat dicapai dengan membuat aturan tambahan atau modul kustom.

![Aturan tambahan untuk memblokir nama host](https://raw.githubusercontent.com/CIDRAM/Docs/master/assets/auxrule_block_hostname.png)

#### <a name="WHAT_CAN_I_USE_FOR_DEFAULT_DNS"></a>Apa yang bisa saya gunakan untuk "default_dns"?

Jika Anda mencari saran, [public-dns.info](https://public-dns.info/) dan [OpenNIC](https://servers.opennic.org/) memberikan daftar ekstensif server DNS publik yang dikenal. Atau, lihat tabel di bawah ini:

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

*Catat: Saya tidak membuat klaim atau jaminan berkenaan dengan praktik privasi, keamanan, keampuhan, atau keandalan untuk layanan DNS apa pun, apakah terdaftar atau sebaliknya. Silakan lakukan penelitian Anda sendiri ketika membuat keputusan tentang mereka.*

#### <a name="PROTECT_OTHER_THINGS"></a>Dapatkah saya menggunakan CIDRAM untuk melindungi hal-hal selain daripada situs web (misalnya, server email, FTP, SSH, IRC, dll)?

Anda dapat (dalam pengertian hukum), tetapi Anda tidak seharusnya (dalam pengertian teknis dan praktis). Lisensi kami tidak membatasi teknologi mana yang mengimplementasikan CIDRAM, tetapi CIDRAM adalah WAF (Aplikasi Web Firewall) dan selalu dimaksudkan untuk melindungi situs web. Karena itu tidak dirancang dengan teknologi lain dalam pikiran, kemungkinan besar itu tidak akan efektif atau memberikan perlindungan yang dapat diandalkan untuk teknologi lain, implementasi bisa sulit, dan risiko positif palsu dan deteksi yang terlewatkan akan sangat tinggi.

#### <a name="CDN_CACHING_PROBLEMS"></a>Akankah masalah terjadi jika saya menggunakan CIDRAM pada saat yang sama dengan menggunakan layanan CDN atau cache?

Mungkin. Ini tergantung pada sifat layanan yang dipermasalahkan, dan bagaimana Anda menggunakannya. Umumnya, jika Anda hanya menyimpan aset statis dalam cache (gambar, CSS, dll; apa pun yang umumnya tidak berubah seiring waktu), seharusnya tidak ada masalah. Namun, mungkin ada masalah, jika Anda menyimpan data dalam cache yang biasanya akan dihasilkan secara dinamis saat diminta, atau jika Anda menyimpan hasil dari permintaan POST (ini pada dasarnya akan membuat situs web Anda dan lingkungannya sebagai statis wajib, dan CIDRAM tidak akan memberikan manfaat yang berarti dalam lingkungan statis wajib). Mungkin juga ada persyaratan konfigurasi khusus untuk CIDRAM, tergantung pada layanan CDN atau cache yang Anda gunakan (Anda harus memastikan bahwa CIDRAM dikonfigurasi benar untuk layanan CDN atau cache spesifik yang Anda gunakan). Kegagalan mengonfigurasi CIDRAM dengan benar dapat menyebabkan masalah positif palsu dan deteksi yang terlewatkan.

#### <a name="DDOS_ATTACKS"></a>Akankah CIDRAM melindungi situs web saya dari serangan DDoS?

Jawaban singkat: Tidak.

Jawaban sedikit lebih panjang: CIDRAM akan membantu mengurangi dampak yang dapat disebabkan oleh lalu lintas yang tidak diinginkan di situs web Anda (sehingga mengurangi biaya bandwidth situs web Anda), akan membantu mengurangi dampak yang dapat disebabkan oleh lalu lintas yang tidak diinginkan pada perangkat keras Anda (misalnya, kemampuan server Anda untuk memproses dan melayani permintaan), dan dapat membantu mengurangi berbagai efek negatif potensial lainnya yang terkait dengan lalu lintas yang tidak diinginkan. Namun, ada dua hal penting yang harus diingat untuk memahami pertanyaan ini.

Pertama, CIDRAM adalah paket PHP, dan karena itu beroperasi di mesin tempat PHP diinstal. Ini berarti bahwa CIDRAM hanya dapat melihat dan memblokir permintaan *setelah* server telah menerimanya. Kedua, mitigasi DDoS yang efektif harus menyaring permintaan *sebelum* mereka mencapai server yang ditargetkan oleh serangan DDoS. Idealnya, serangan DDoS harus dideteksi dan dimitigasi oleh solusi yang mampu menjatuhkan atau merutekan di tempat lain lalu lintas yang terkait dengan serangan, sebelum mencapai server yang ditargetkan di tempat pertama.

Ini dapat diimplementasikan dengan menggunakan solusi perangkat keras on-premise berdedikasi, dan/atau solusi berbasis cloud seperti layanan mitigasi DDoS berdedikasi, dengan merutekan DNS domain melalui jaringan yang dapat menahan serangan DDoS, dengan pemfilteran berbasis cloud, atau dengan beberapa kombinasinya. Bagaimanapun juga, subjek ini agak terlalu kompleks untuk dijelaskan secara menyeluruh hanya dengan satu atau dua paragraf, jadi saya akan merekomendasikan melakukan penelitian lebih lanjut jika ini adalah subjek yang ingin Anda kejar. Ketika sifat serangan DDoS benar dipahami, jawaban ini akan lebih masuk akal.

#### <a name="CHANGE_COMPONENT_SORT_ORDER"></a>Ketika saya mengaktifkan atau menonaktifkan modul atau file tanda tangan melalui halaman pembaruan, itu memilah mereka secara alfanumerik dalam konfigurasi. Bisakah saya mengubah cara mereka disortir?

Ya. Jika Anda perlu memaksa beberapa file untuk dieksekusi dalam urutan tertentu, Anda dapat menambahkan beberapa data sewenang-wenang sebelum nama mereka di direktif konfigurasi di mana mereka terdaftar, dipisahkan oleh titik dua. Ketika halaman pembaruan selanjutnya mengurutkan file lagi, data tambahan ini akan mempengaruhi urutan, menyebabkan mereka secara konsekuen mengeksekusi dalam urutan yang Anda inginkan, tanpa perlu mengganti nama mereka.

Misalnya, dengan asumsi direktif konfigurasi dengan file yang tercantum sebagai berikut:

```YAML
modules: |
 file1.php
 file2.php
 file3.php
 file4.php
 file5.php
```

Jika Anda ingin `file3.php` dieksekusi terlebih dahulu, Anda bisa menambahkan sesuatu seperti `aaa:` sebelum nama file:

```YAML
modules: |
 file1.php
 file2.php
 aaa:file3.php
 file4.php
 file5.php
```

Kemudian, jika file baru, `file6.php`, diaktifkan, ketika halaman pembaruan mengurutkan semuanya lagi, itu akan berakhir seperti ini:

```YAML
modules: |
 aaa:file3.php
 file1.php
 file2.php
 file4.php
 file5.php
 file6.php
```

Situasinya sama ketika file dinonaktifkan. Sebaliknya, jika Anda ingin file dieksekusi terakhir, Anda bisa menambahkan sesuatu seperti `zzz:` sebelum nama file. Dalam hal apa pun, Anda tidak perlu mengganti nama file yang dimaksud.

#### <a name="HOW_TO_USE_PDO"></a>Apa itu "PDO DSN"? Bagaimana saya bisa menggunakan PDO dengan CIDRAM?

"PDO" adalah akronim dari "[PHP Data Objects](https://www.php.net/manual/en/intro.pdo.php)". Ini menyediakan antarmuka bagi PHP untuk dapat terhubung ke beberapa sistem database yang biasa digunakan oleh berbagai aplikasi PHP.

"DSN" adalah akronim dari "[data source name](https://en.wikipedia.org/wiki/Data_source_name)" (nama sumber data). "PDO DSN" menjelaskan kepada PDO bagaimana seharusnya terhubung ke database.

CIDRAM menyediakan opsi untuk memanfaatkan PDO untuk tujuan caching. Agar ini berfungsi sebagaimana dimaksud, Anda harus mengonfigurasi CIDRAM dengan tepat, mengaktifkan PDO, membuat basis data baru untuk digunakan oleh CIDRAM (jika Anda belum memiliki basis data untuk digunakan oleh CIDRAM), dan membuat tabel baru di database Anda sesuai dengan struktur yang dijelaskan di bawah.

Ketika koneksi basis data berhasil, tetapi tabel yang diperlukan tidak ada, akan berusaha membuatnya secara otomatis. Namun, perilaku ini belum diuji secara luas dan kesuksesan tidak dapat dijamin.

Ini, tentu saja, hanya berlaku jika Anda ingin CIDRAM menggunakan PDO. Jika Anda cukup puas dengan CIDRAM yang menggunakan caching flatfile (per konfigurasi default), atau salah satu dari berbagai opsi caching lain yang disediakan, Anda tidak perlu repot-repot menyusahkan diri Anda dengan mengatur database, tabel dan sebagainya.

Struktur yang dijelaskan di bawah menggunakan "cidram" sebagai nama basis datanya, tetapi Anda dapat menggunakan nama yang Anda inginkan untuk basis data Anda, asalkan nama yang sama direplikasi pada konfigurasi DSN Anda.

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

Direktif konfigurasi `pdo_dsn` harus dikonfigurasi seperti dijelaskan di bawah.

```
Tergantung pada driver basis data yang digunakan...
├─4d (Peringatan: Eksperimental, belum diuji, tidak direkomendasikan!)
│ │
│ │         ╔═══════╗
│ └─4D:host=localhost;charset=UTF-8
│           ╚╤══════╝
│            └Host untuk terhubung dengan untuk menemukan database.
├─cubrid
│ │
│ │             ╔═══════╗      ╔═══╗        ╔═════╗
│ └─cubrid:host=localhost;port=33000;dbname=example
│               ╚╤══════╝      ╚╤══╝        ╚╤════╝
│                │              │            └Nama basis data yang akan
│                │              │             digunakan.
│                │              │
│                │              └Nomor port yang akan dihubungkan dengan host.
│                │
│                └Host untuk terhubung dengan untuk menemukan database.
├─dblib
│ │
│ │ ╔═══╗      ╔═══════╗        ╔═════╗
│ └─dblib:host=localhost;dbname=example
│   ╚╤══╝      ╚╤══════╝        ╚╤════╝
│    │          │                └Nama basis data yang akan digunakan.
│    │          │
│    │          └Host untuk terhubung dengan untuk menemukan database.
│    │
│    └Nilai yang mungkin: "mssql", "sybase", "dblib".
├─firebird
│ │
│ │                 ╔═══════════════════╗
│ └─firebird:dbname=/path/to/database.fdb
│                   ╚╤══════════════════╝
│                    ├Dapat menjadi jalur ke file database lokal.
│                    │
│                    ├Dapat terhubung dengan nomor host dan port.
│                    │
│                    └Anda harus merujuk pada dokumentasi Firebird jika Anda
│                     ingin menggunakan ini.
├─ibm
│ │
│ │         ╔═════╗
│ └─ibm:DSN=example
│           ╚╤════╝
│            └Database yang di katalog untuk dihubungkan.
├─informix
│ │
│ │              ╔═════╗
│ └─informix:DSN=example
│                ╚╤════╝
│                 └Database yang di katalog untuk dihubungkan.
├─mysql (Paling direkomendasikan!)
│ │
│ │              ╔═════╗      ╔═══════╗      ╔══╗
│ └─mysql:dbname=example;host=localhost;port=3306
│                ╚╤════╝      ╚╤══════╝      ╚╤═╝
│                 │            │              └Nomor port yang akan dihubungkan
│                 │            │               dengan host.
│                 │            │
│                 │            └Host untuk terhubung dengan untuk menemukan
│                 │             database.
│                 │
│                 └Nama basis data yang akan digunakan.
├─oci
│ │
│ │            ╔═════╗
│ └─oci:dbname=example
│              ╚╤════╝
│               ├Dapat merujuk ke database terkatalog spesifik.
│               │
│               ├Dapat terhubung dengan nomor host dan port.
│               │
│               └Anda harus merujuk pada dokumentasi Oracle jika Anda ingin
│                menggunakan ini.
├─odbc
│ │
│ │      ╔═════╗
│ └─odbc:example
│        ╚╤════╝
│         ├Dapat merujuk ke database terkatalog spesifik.
│         │
│         ├Dapat terhubung dengan nomor host dan port.
│         │
│         └Anda harus merujuk pada dokumentasi ODBC/DB2 jika Anda ingin
│          menggunakan ini.
├─pgsql
│ │
│ │            ╔═══════╗      ╔══╗        ╔═════╗
│ └─pgsql:host=localhost;port=5432;dbname=example
│              ╚╤══════╝      ╚╤═╝        ╚╤════╝
│               │              │           └Nama basis data yang akan
│               │              │            digunakan.
│               │              │
│               │              └Nomor port yang akan dihubungkan dengan host.
│               │
│               └Host untuk terhubung dengan untuk menemukan database.
├─sqlite
│ │
│ │        ╔════════╗
│ └─sqlite:example.db
│          ╚╤═══════╝
│           └Jalur ke file database lokal untuk digunakan.
└─sqlsrv
  │
  │               ╔═══════╗ ╔══╗          ╔═════╗
  └─sqlsrv:Server=localhost,1521;Database=example
                  ╚╤══════╝ ╚╤═╝          ╚╤════╝
                   │         │             └Nama basis data yang akan digunakan.
                   │         │
                   │         └Nomor port yang akan dihubungkan dengan host.
                   │
                   └Host untuk terhubung dengan untuk menemukan database.
```

Jika Anda tidak yakin tentang apa yang harus digunakan untuk beberapa bagian tertentu dari DSN Anda, coba lihat terlebih dahulu apakah itu berfungsi sebagaimana mestinya, tanpa mengubah apa pun.

Perhatikan bahwa `pdo_username` dan `pdo_password` harus sama dengan nama pengguna dan kata sandi yang Anda pilih untuk basis data Anda.

#### <a name="BLOCK_CRON"></a>CIDRAM memblokir cronjobs; Bagaimana cara memperbaikinya?

Jika Anda menggunakan file yang berdedikasi untuk tujuan cronjobs, dan jika file ini tidak perlu dipanggil selama permintaan pengguna normal (yaitu di luar konteks cronjobs), cara paling mudah untuk memperbaikinya adalah dengan memastikan bahwa CIDRAM tidak dieksekusi sama sekali selama cronjobs Anda (yaitu, jangan menghubungkan CIDRAM ke file yang bertanggung jawab untuk menangani cronjobs Anda).

Atau, jika alamat IP server cron Anda relatif konsisten dan dapat diprediksi, Anda dapat mencoba memasukkan alamat IP server cron Anda ke daftar putih dengan membuat tanda tangan daftar putih untuknya dalam file tanda tangan kustom atau dengan membuat aturan tambahan untuk memasukkannya ke daftar putih. Jika alamat IP server cron Anda secara teratur berubah dan tidak dapat diprediksi, tapi tetap saja dari dalam jaringan tertentu yang sama, Anda bisa mencoba mendaftarkan nama bagian tanda tangan yang bertanggung jawab untuk memblokirnya di file `ignore.dat` Anda.

Jika Anda sudah mencoba semua ide ini dan tidak ada bekerja untuk Anda, atau jika Anda perlu bantuan mencari tahu cara melakukannya, Anda dapat membuat issue baru di halaman issues CIDRAM untuk meminta bantuan.

#### <a name="SIGNATURE_LIMIT_AND_MARKED"></a>Apa arti "dalam batas tanda tangan" dan "ditandai untuk digunakan" dalam konteks CAPTCHA?

Istilah-istilah ini muncul dalam deskripsi opsi `captcha➡usemode`.

Setiap kali tanda tangan dipicu, "jumlah tanda tangan" pada permintaan tersebut bertambah satu (tindakan *bypass* akan menguranginya). Sebuah permintaan dianggap __berada dalam batas tanda tangan__ jika jumlah tanda tangannya tidak melebihi `captcha➡signature_limit`. Sebagai contoh, dengan batas `1`, permintaan yang diblokir karena memicu satu tanda tangan dapat diberikan CAPTCHA, namun permintaan yang diblokir karena memicu dua tanda tangan tidak bisa. Hal ini memungkinkan CAPTCHA diberikan kepada permintaan yang hanya sedikit mencurigakan, namun tidak kepada permintaan yang diblokir karena berbagai alasan.

Sebuah permintaan __ditandai untuk digunakan__ dengan CAPTCHA apabila permintaan tersebut secara khusus telah dipilih untuk CAPTCHA tersebut; misalnya, melalui aturan tambahan yang mengaktifkan opsi **Tandai untuk digunakan dengan** untuk CAPTCHA tersebut. Dengan `usemode` 2, permintaan yang diblokir hanya akan diberikan CAPTCHA jika permintaan tersebut ditandai untuk digunakan. Dengan `usemode` 5, ketentuan yang sama berlaku untuk permintaan yang diblokir, dan permintaan yang tidak diblokir pun akan diberikan CAPTCHA.

---


### 9. <a name="SECTION9"></a>INFORMASI HUKUM

#### 9.0 PENGANTAR BAGIAN

Bagian dokumentasi ini dimaksudkan untuk menjelaskan kemungkinan pertimbangan hukum mengenai penggunaan dan implementasi paket, dan untuk memberikan beberapa informasi dasar terkait. Ini mungkin penting bagi beberapa pengguna sebagai sarana untuk memastikan kepatuhan dengan persyaratan hukum yang mungkin ada di negara tempat mereka beroperasi, dan beberapa pengguna mungkin perlu menyesuaikan kebijakan situs web mereka sesuai dengan informasi ini.

Pertama dan terutama, silakan menyadari bahwa saya (penulis paket) bukan seorang pengacara, atau profesional hukum yang berkualitas dalam bentuk apa pun. Oleh karena itu, saya secara hukum tidak memenuhi syarat untuk memberikan nasihat hukum. Juga, dalam beberapa kasus, persyaratan hukum yang tepat dapat bervariasi antara negara dan yurisdiksi yang berbeda, dan berbagai persyaratan hukum ini terkadang dapat menimbulkan konflik (seperti, misalnya, dalam kasus negara-negara yang mendukung hak privasi dan hak untuk dilupakan, versus negara-negara yang mendukung retensi data yang diperpanjang). Pertimbangkan juga bahwa akses ke paket tidak terbatas pada negara atau yurisdiksi tertentu, dan oleh karena itu, pengguna paket cenderung beragam secara geografis. Dengan mempertimbangkan poin-poin ini, saya tidak dalam posisi untuk menyatakan apa artinya "mematuhi hukum" untuk semua pengguna, dalam semua hal. Namun, saya berharap informasi di sini akan membantu Anda untuk mengambil keputusan sendiri mengenai apa yang Anda harus lakukan agar tetap mematuhi hukum dalam konteks paket. Jika Anda memiliki keraguan atau kekhawatiran mengenai informasi di sini, atau jika Anda membutuhkan bantuan dan saran tambahan dari perspektif hukum, saya merekomendasikan konsultasi dengan profesional hukum yang berkualitas.

#### 9.1 TANGGUNG JAWAB DAN KEWAJIBAN HUKUM

Seperti yang telah dinyatakan oleh lisensi paket, paket ini disediakan tanpa jaminan apa pun. Ini termasuk (tetapi tidak terbatas pada) semua lingkup kewajiban hukum. Paket ini diberikan kepada Anda untuk kenyamanan Anda, dengan harapan itu akan berguna, dan itu akan memberikan beberapa manfaat bagi Anda. Namun, apakah Anda menggunakan atau mengimplementasikan paket ini, adalah pilihan Anda sendiri. Anda tidak dipaksa untuk menggunakan atau mengimplementasikan paket ini, tetapi ketika Anda melakukannya, Anda bertanggung jawab atas keputusan itu. Saya, dan tidak ada kontributor lain untuk paket ini, tidak bertanggung jawab secara hukum atas konsekuensi keputusan yang Anda buat, terlepas dari apakah langsung, tidak langsung, tersirat, atau sebaliknya.

#### 9.2 PIHAK KETIGA

Tergantung pada konfigurasi dan implementasinya yang tepat, paket dapat berkomunikasi dan berbagi informasi dengan pihak ketiga dalam beberapa kasus. Informasi ini dapat didefinisikan sebagai "informasi identitas pribadi" (PII) dalam beberapa konteks, oleh beberapa yurisdiksi.

Bagaimana informasi ini dapat digunakan oleh pihak ketiga ini tunduk pada berbagai kebijakan yang ditetapkan oleh pihak ketiga ini, dan berada di luar ruang lingkup dokumentasi ini. Namun, dalam semua kasus tersebut, berbagi informasi dengan pihak ketiga ini dapat dinonaktifkan. Dalam semua kasus semacam itu, jika Anda memilih untuk mengaktifkannya, Anda bertanggung jawab untuk meneliti setiap kekhawatiran yang mungkin Anda miliki tentang privasi, keamanan, dan penggunaan PII oleh pihak ketiga ini. Jika ada keraguan, atau jika Anda tidak puas dengan perilaku pihak ketiga ini sehubungan dengan PII, mungkin terbaik adalah menonaktifkan semua pertukaran informasi dengan pihak ketiga ini.

Untuk tujuan transparansi, jenis informasi yang dibagikan, dan dengan siapa, dijelaskan di bawah ini.

##### 9.2.0 PENCARIAN NAMA HOST

Jika Anda menggunakan fitur atau modul yang dimaksudkan untuk bekerja dengan nama host (seperti "modul pemblokir untuk host buruk", "tor project exit nodes block module", atau "verifikasi mesin pencari", misalnya), CIDRAM harus dapat memperoleh nama host dari permintaan masuk entah bagaimana. Biasanya, ini dilakukan dengan meminta nama host dari alamat IP permintaan masuk dari server DNS, atau dengan meminta informasi melalui fungsionalitas yang disediakan oleh sistem tempat CIDRAM diinstal (ini biasanya disebut sebagai "pencarian nama host"). Server DNS yang ditentukan secara default adalah milik layanan [Google DNS](https://dns.google.com/) (tetapi ini dapat dengan mudah diubah melalui konfigurasi). Layanan yang tepat yang dihubungi dapat dikonfigurasi, dan tergantung pada cara Anda mengonfigurasi paket. Dalam kasus menggunakan fungsionalitas yang disediakan oleh sistem tempat CIDRAM diinstal, Anda harus menghubungi administrator sistem Anda untuk menentukan rute mana yang digunakan oleh pencarian nama host. Pencarian nama host dapat dicegah dalam CIDRAM dengan menghindari modul yang terpengaruh atau dengan memodifikasi konfigurasi paket sesuai dengan kebutuhan Anda.

*Direktif konfigurasi yang relevan:*
- `general` -> `allow_gethostbyaddr_lookup`
- `general` -> `default_dns`
- `general` -> `force_hostname_lookup`
- `verification` -> `other`
- `verification` -> `search_engines`
- `verification` -> `social_media`

##### 9.2.1 VERIFIKASI MESIN PENCARI DAN MEDIA SOSIAL

Ketika verifikasi mesin pencari diaktifkan, CIDRAM mencoba melakukan "pencarian DNS ke depan" untuk memverifikasi apakah permintaan yang mengaku berasal dari mesin pencari adalah asli. Juga, ketika verifikasi media sosial diaktifkan, CIDRAM melakukan hal yang sama untuk permintaan media sosial yang diduga. Untuk melakukan ini, verifikasi mesin pencari menggunakan layanan [Google DNS](https://dns.google.com/) untuk mencoba menyelesaikan alamat IP dari nama host dari permintaan masuk ini (dalam proses ini, nama host dari permintaan masuk ini dibagikan dengan layanan).

*Direktif konfigurasi yang relevan:*
- `verification` -> `other`
- `verification` -> `search_engines`
- `verification` -> `social_media`

##### 9.2.2 CAPTCHA

CIDRAM mendukung CAPTCHA. Mereka membutuhkan kunci API agar berfungsi dengan benar. Mereka dinonaktifkan secara default, tetapi dapat diaktifkan dengan mengonfigurasi kunci API yang diperlukan. Ketika diaktifkan, komunikasi dapat terjadi antara layanan dan CIDRAM atau browser. Ini mungkin melibatkan mengomunikasikan informasi seperti alamat IP browser, agen pengguna, sistem operasi, dan detail lain yang tersedia untuk permintaan tersebut.

##### 9.2.3 STOP FORUM SPAM

[Stop Forum Spam](https://www.stopforumspam.com/) adalah layanan fantastis, tersedia secara bebas yang dapat membantu melindungi forum, blog, dan situs web dari spammer. Ini dilakukan dengan menyediakan database spammer yang dikenal, dan API yang dapat dimanfaatkan untuk memeriksa apakah alamat IP, nama pengguna, atau alamat email tercantum dalam database-nya.

CIDRAM menyediakan modul opsional yang memanfaatkan API ini untuk memeriksa apakah alamat IP dari permintaan masuk milik seorang spammer yang dicurigai. Jika dan ketika modul diinstal dan diaktifkan, alamat IP dari permintaan masuk dapat dibagikan dengan layanan sesuai dengan konfigurasi dan tujuan yang dimaksudkan dari modul.

##### 9.2.4 ABUSEIPDB

CIDRAM menyediakan modul opsional untuk memblokir alamat IP yang memiliki catatan penyalahgunaan dengan menggunakan API [AbuseIPDB](https://www.abuseipdb.com/). Jika dan ketika modul diinstal dan diaktifkan, alamat IP dari permintaan masuk dapat dibagikan dengan layanan sesuai dengan konfigurasi dan tujuan yang dimaksudkan dari modul.

##### 9.2.5 BGPVIEW, IP2LOCATION.IO, IP-API, VPNDETECTION

CIDRAM menyediakan modul opsional untuk melakukan pencarian ASN dan kode negara menggunakan API [BGPView](https://bgpview.io/), API [IP2Location.io](https://www.ip2location.io/), API [IP-API](https://ip-api.com/) dan API [VPNDetection](https://app.vpndetection.io/). Pencarian ini menyediakan kemampuan untuk memblokir atau memasukkan daftar putih berdasarkan ASN atau negara asal mereka. Jika dan ketika modul diinstal dan diaktifkan, alamat IP dari permintaan masuk dapat dibagikan dengan layanan sesuai dengan konfigurasi dan tujuan yang dimaksudkan dari modul.

##### 9.2.6 PROJECT HONEYPOT

CIDRAM menyediakan modul opsional untuk memblokir alamat IP yang memiliki catatan penyalahgunaan dengan menggunakan API [Project Honeypot](https://www.projecthoneypot.org/). Jika dan ketika modul diinstal dan diaktifkan, alamat IP dari permintaan masuk dapat dibagikan dengan layanan sesuai dengan konfigurasi dan tujuan yang dimaksudkan dari modul.

#### 9.3 PENCATATAN

Pencatatan adalah bagian penting dari CIDRAM karena sejumlah alasan. Mungkin sulit untuk mendiagnosis dan menyelesaikan positif palsu ketika kejadian blokir yang menyebabkan mereka tidak dicatat. Tanpa mencatat kejadian blokir, mungkin sulit untuk memastikan secara akurat seberapa baik kinerja CIDRAM dalam konteks tertentu, dan mungkin sulit untuk menentukan di mana kekurangannya, dan perubahan apa yang mungkin diperlukan untuk konfigurasi atau tanda tangan yang sesuai, agar terus berfungsi sebagaimana dimaksud. Namun, pencatatan mungkin tidak diinginkan untuk semua pengguna, dan tetap sepenuhnya opsional. Di CIDRAM, pencatatan dinonaktifkan secara default. Untuk mengaktifkannya, CIDRAM harus dikonfigurasi dengan benar.

Juga, apakah pencatatan diizinkan secara hukum, dan sejauh diizinkan secara hukum (misalnya, jenis informasi yang dapat dicatat, untuk berapa lama, dan dalam keadaan apa), dapat bervariasi, tergantung pada yurisdiksi dan pada konteks di mana CIDRAM diimplementasikan (misalnya, apakah Anda beroperasi sebagai individu, sebagai entitas perusahaan, dan apakah secara komersial atau non-komersial). Jadi, mungkin berguna bagi Anda untuk membaca bagian ini dengan seksama.

Ada beberapa jenis pencatatan yang dapat dilakukan oleh CIDRAM. Berbagai jenis pencatatan melibatkan berbagai jenis informasi, untuk berbagai alasan.

##### 9.3.0 KEJADIAN BLOKIR

Jenis utama dari pencatatan yang dapat dilakukan oleh CIDRAM berhubungan dengan "kejadian blokir". Jenis pencatatan ini terkait dengan kapan CIDRAM memblokir permintaan, dan dapat diberikan dalam tiga format berbeda:
- File log yang dapat dibaca oleh manusia.
- File log gaya Apache.
- File log dalam format serial.

Kejadian blokir, yang dicatat ke file log yang dapat dibaca oleh manusia, biasanya terlihat seperti ini (sebagai contoh):

```
ID: 1234
Versi Skrip: CIDRAM v1.6.0
Tanggal/Waktu: Day, dd Mon 20xx hh:ii:ss +0000
Alamat IP: x.x.x.x
Nama host: dns.hostname.tld
Menghitung Tanda Tangan: 1
Tanda Tangan Referensi: x.x.x.x/xx
Mengapa Diblokir: Layanan komputasi awan ("Nama Jaringan", Lxx:Fx, [XX])!
Agen Pengguna: Mozilla/5.0 (Windows NT 6.1; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/66.0.3359.181 Safari/537.36
Direkonstruksi URI: https://your-site.tld/index.php
Status CAPTCHA: Diaktifkan.
```

Kejadian blokir yang sama ini, yang dicatat ke file log dalam gaya Apache, akan terlihat seperti ini:

```
x.x.x.x - - [Day, dd Mon 20xx hh:ii:ss +0000] "GET /index.php HTTP/1.1" 200 xxxx "-" "Mozilla/5.0 (Windows NT 6.1; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/66.0.3359.181 Safari/537.36"
```

Kejadian blokir yang dicatat biasanya mencakup informasi berikut:
- Nomor ID yang mereferensi pada kejadian blokir.
- Versi CIDRAM yang sedang digunakan.
- Tanggal dan waktu saat kejadian blokir terjadi.
- Alamat IP dari permintaan yang diblokir.
- Nama host dari alamat IP dari permintaan yang diblokir (bila tersedia).
- Jumlah tanda tangan yang dipicu oleh permintaan.
- Referensi untuk tanda tangan yang dipicu.
- Referensi ke alasan untuk kejadian blokir dan beberapa informasi debug dasar yang terkait.
- Agen pengguna dari permintaan yang diblokir (yaitu, bagaimana entitas yang meminta mengidentifikasi dirinya untuk permintaan tersebut).
- Rekonstruksi pengidentifikasi untuk sumber yang awalnya diminta.
- Status CAPTCHA untuk permintaan saat ini (bila relevan).

*Direktif konfigurasi yang bertanggung jawab untuk jenis pencatatan ini, dan untuk masing-masing dari tiga format yang tersedia, adalah:*
- `logging` -> `apache_style_log`
- `logging` -> `serialised_log`
- `logging` -> `standard_log`

Ketika direktif ini dibiarkan kosong, jenis pencatatan ini akan tetap dinonaktifkan.

##### 9.3.1 LOG CAPTCHA

Jenis pencatatan ini secara khusus berkaitan dengan instance CAPTCHA, dan hanya terjadi ketika pengguna mencoba menyelesaikan instance CAPTCHA.

Entri log CAPTCHA berisi alamat IP pengguna yang berusaha menyelesaikan instance CAPTCHA, tanggal dan waktu ketika itu terjadi, dan status CAPTCHA. Entri log CAPTCHA biasanya terlihat seperti ini (sebagai contoh):

```
Alamat IP: x.x.x.x - Tanggal/Waktu: Day, dd Mon 20xx hh:ii:ss +0000 - Status CAPTCHA: Lulus!
```

*Direktif konfigurasi yang bertanggung jawab untuk pencatatan CAPTCHA adalah:*
- `captcha` -> `log`

##### 9.3.2 LOG FRONT-END

Jenis pencatatan ini berhubungan dengan upaya masuk front-end, dan hanya terjadi ketika pengguna mencoba masuk ke front-end (dengan asumsi akses front-end diaktifkan).

Entri log untuk front-end berisi alamat IP pengguna yang mencoba masuk, tanggal dan waktu ketika itu terjadi, dan hasil dari upaya tersebut (berhasil masuk, atau gagal masuk). Entri log untuk front-end biasanya terlihat seperti ini (sebagai contoh):

```
x.x.x.x - Day, dd Mon 20xx hh:ii:ss +0000 - "admin" - Dimasuk.
```

*Direktif konfigurasi yang bertanggung jawab untuk pencatatan front-end adalah:*
- `frontend` -> `frontend_log`

##### 9.3.3 ROTASI LOG

Anda mungkin ingin membersihkan log setelah jangka waktu tertentu, atau mungkin diminta untuk melakukannya oleh hukum (yaitu, jumlah waktu yang diizinkan secara hukum bagi Anda untuk mempertahankan log mungkin dibatasi oleh hukum). Anda dapat mencapai ini dengan menyertakan penanda tanggal/waktu dalam nama-nama file log Anda sesuai dengan yang ditentukan oleh konfigurasi paket Anda (misalnya, `{yyyy}-{mm}-{dd}.log`), dan kemudian mengaktifkan rotasi log (rotasi log memungkinkan Anda untuk melakukan beberapa tindakan pada file log ketika batas yang ditentukan terlampaui).

Sebagai contoh: Jika saya secara hukum diminta untuk menghapus log setelah 30 hari, saya bisa menentukan `{dd}.log` dalam nama file log saya (`{dd}` mewakili hari), mengatur nilai `log_rotation_limit` ke 30, dan mengatur nilai `log_rotation_action` ke `Delete`.

Sebaliknya, jika Anda diminta untuk menyimpan log untuk jangka waktu yang panjang, Anda bisa memilih untuk tidak menggunakan rotasi log sama sekali, atau Anda bisa mengatur nilai `log_rotation_action` ke `Archive`, untuk mengompres file log, sehingga mengurangi jumlah total ruang disk yang mereka tempati.

*Direktif konfigurasi yang relevan:*
- `logging` -> `log_rotation_action`
- `logging` -> `log_rotation_limit`

##### 9.3.4 PEMOTONGAN LOG

Ini juga memungkinkan untuk memotong file log individu ketika mereka melebihi ukuran tertentu, jika ini adalah sesuatu yang mungkin Anda butuhkan atau ingin lakukan.

*Direktif konfigurasi yang relevan:*
- `logging` -> `truncate`

##### 9.3.5 PSEUDONIMISASI ALAMAT IP

Pertama, jika Anda tidak akrab dengan istilah ini, "pseudonimisasi" mengacu pada memproses data pribadi sedemikian rupa sehingga tidak dapat diidentifikasi ke subjek data tertentu lagi tanpa beberapa informasi tambahan, dan dengan ketentuan bahwa informasi tambahan tersebut dipelihara secara terpisah dan tunduk pada tindakan teknis dan organisasi untuk memastikan bahwa data pribadi tidak dapat diidentifikasi kepada orang alami.

Dalam beberapa keadaan, Anda mungkin diperlukan secara hukum untuk menganonimkan atau mempseudonimkan setiap PII yang dikumpulkan, diproses, atau disimpan. Meskipun konsep ini telah ada untuk beberapa waktu sekarang, GDPR/DSGVO terutama menyebutkan, dan secara khusus mendorong "pseudonimisasi".

CIDRAM mampu mempseudonimisasi alamat IP ketika melakukan pencatatan, jika ini adalah sesuatu yang mungkin Anda butuhkan atau ingin lakukan. Ketika CIDRAM mempseudonimkan alamat IP saat dicatat, oktet terakhir dari alamat IPv4, dan semuanya setelah bagian kedua dari alamat IPv6 diwakili oleh "x" (efektif membulatkan alamat IPv4 ke alamat awal dari subnet ke-24 dari faktor di mana mereka dimasukkan, dan alamat IPv6 ke alamat awal dari subnet ke-32 dari faktor di mana mereka dimasukkan).

*Catat: Proses pseudonimisasi alamat IP untuk CIDRAM tidak mempengaruhi fitur pelacakan IP untuk CIDRAM. Jika ini masalah bagi Anda, mungkin yang terbaik adalah menonaktifkan pelacakan IP sepenuhnya.*

*Direktif konfigurasi yang relevan:*
- `legal` -> `pseudonymise_ip_addresses`

##### 9.3.6 MENGHILANGKAN INFORMASI LOG

Jika Anda ingin melangkah lebih jauh dengan mencegah jenis informasi tertentu sedang dicatat sepenuhnya, ini juga mungkin dilakukan. Di halaman konfigurasi, silakan merujuk ke direktif konfigurasi `fields` untuk mengontrol bidang mana yang muncul di entri log dan di halaman "Akses Ditolak".

![fields](https://raw.githubusercontent.com/CIDRAM/Docs/master/assets/fields.png)

*Catat: Tidak ada alasan untuk menggunakan pseudonim dengan alamat IP ketika menghilangkannya dari log sepenuhnya.*

*Direktif konfigurasi yang relevan:*
- `general` -> `fields`

##### 9.3.7 STATISTIK

CIDRAM secara opsional dapat melacak statistik seperti jumlah total kejadian blokir atau instance CAPTCHA yang telah terjadi sejak beberapa titik waktu tertentu. Fitur ini dinonaktifkan secara default, tetapi dapat diaktifkan melalui konfigurasi paket. Fitur ini hanya melacak jumlah total kejadian yang terjadi, dan tidak termasuk informasi apa pun tentang kejadian tertentu (dan dengan demikian, tidak boleh dianggap sebagai PII).

*Direktif konfigurasi yang relevan:*
- `general` -> `statistics`

##### 9.3.8 ENKRIPSI

CIDRAM tidak mengenkripsi cache atau informasi log apa pun. [Enkripsi](https://id.wikipedia.org/wiki/Enkripsi) cache dan log dapat diperkenalkan di masa depan, tetapi tidak ada rencana khusus untuk itu saat ini. Jika Anda khawatir tentang pihak ketiga yang tidak sah mendapatkan akses ke front-end dari CIDRAM yang mungkin berisi PII atau informasi sensitif seperti cache atau log-nya, saya akan merekomendasikan bahwa CIDRAM tidak diinstal di lokasi yang dapat diakses publik (misalnya, instal CIDRAM di luar direktori `public_html` standar atau yang setara dengan yang tersedia untuk sebagian besar web server standar) dan bahwa perizinan restriktif yang tepat diberlakukan untuk direktori tempat ia tinggal (khususnya, untuk direktori vault). Jika itu tidak cukup untuk mengatasi masalah Anda, konfigurasikan CIDRAM sedemikian rupa sehingga jenis informasi yang menyebabkan kekhawatiran Anda tidak akan dikumpulkan atau dicatat di tempat pertama (seperti, dengan menonaktifkan pencatatan).

#### 9.4 COOKIE

CIDRAM menetapkan [cookie](https://id.wikipedia.org/wiki/Kuki_HTTP) pada dua titik dalam basis kodenya. Pertama, tergantung pada bagaimana `lockto` telah dikonfigurasi, CIDRAM dapat mengatur cookie untuk mengingat kapan pengguna telah menyelesaikan CAPTCHA. Kedua, ketika pengguna berhasil masuk ke akses front-end, CIDRAM menetapkan cookie agar dapat mengingat pengguna untuk permintaan berikutnya (yaitu, cookie digunakan untuk mengautentikasi pengguna ke sesi masuk).

Dalam kedua kasus, peringatan cookie ditampilkan dengan jelas (bila berlaku), memperingatkan pengguna bahwa cookie akan diatur jika mereka terlibat dalam tindakan yang relevan. Cookie tidak diatur dalam titik lain di basis kode.

*Catat: CAPTCHA API "tak terlihat" mungkin tidak kompatibel dengan hukum cookie di beberapa yurisdiksi, dan harus dihindari oleh situs web apa pun yang tunduk pada hukum-hukum tersebut. Memilih untuk menggunakan API lain yang disediakan, atau menonaktifkan CAPTCHA sepenuhnya, mungkin lebih disukai.*

*Direktif konfigurasi yang relevan:*
- `captcha` -> `lockto`
- `captcha` -> `api`

#### 9.5 PEMASARAN DAN PERIKLANAN

CIDRAM tidak mengumpulkan atau memproses informasi apa pun untuk tujuan pemasaran atau periklanan, dan tidak menjual atau memperoleh keuntungan dari informasi yang dikumpulkan atau dicatat. CIDRAM bukan perusahaan komersial, juga tidak terkait dengan kepentingan komersial, sehingga melakukan hal-hal ini tidak akan masuk akal. Ini telah terjadi sejak awal proyek, dan terus menjadi kasus hari ini. Juga, melakukan hal-hal ini akan menjadi kontra-produktif terhadap semangat dan tujuan yang dimaksudkan dari proyek secara keseluruhan, dan selama saya terus mempertahankan proyek, tidak akan pernah terjadi.

#### 9.6 KEBIJAKAN PRIVASI

Dalam beberapa keadaan, Anda mungkin diharuskan secara hukum untuk secara jelas menampilkan tautan ke kebijakan privasi Anda pada semua halaman dan bagian dari situs web Anda. Ini mungkin penting sebagai sarana untuk memastikan bahwa pengguna mendapat informasi yang jelas tentang praktik privasi Anda, jenis PII yang Anda kumpulkan, dan bagaimana Anda akan menggunakannya. Agar dapat menyertakan tautan di halaman "Akses Ditolak" CIDRAM, direktif konfigurasi disediakan untuk menentukan URL ke kebijakan privasi Anda.

*Catat: Sangat disarankan agar halaman kebijakan privasi Anda tidak ditempatkan di belakang perlindungan CIDRAM. Jika CIDRAM melindungi halaman kebijakan privasi Anda, dan pengguna yang diblokir oleh CIDRAM mengklik tautan ke kebijakan privasi Anda, mereka akan diblokir lagi, dan tidak akan dapat melihat kebijakan privasi Anda. Idealnya, Anda harus menautkan ke salinan statis dari kebijakan privasi Anda, seperti halaman HTML atau file teks biasa yang tidak dilindungi oleh CIDRAM.*

*Direktif konfigurasi yang relevan:*
- `legal` -> `privacy_policy`

#### 9.7 GDPR/DSGVO

Peraturan Perlindungan Data Umum (General Data Protection Regulation, GDPR) adalah peraturan dari Uni Eropa yang mulai berlaku pada 25 Mei 2018. Tujuan utama peraturan ini adalah memberikan kendali kepada warga dan penduduk Uni Eropa atas data pribadi mereka sendiri, dan menyatukan peraturan di Uni Eropa mengenai privasi dan data pribadi.

Peraturan ini berisi ketentuan khusus yang berkaitan dengan pemrosesan "[informasi pribadi yang dapat diidentifikasi](https://id.wikipedia.org/wiki/Data_pribadi)" (PII) dari setiap "subjek data" (orang alami mana pun yang teridentifikasi atau dapat diidentifikasi) yang berasal dari atau berada di dalam Uni Eropa. Untuk mematuhi peraturan ini, "perusahaan" (sebagaimana didefinisikan oleh peraturan), serta sistem dan proses yang relevan, harus menerapkan "[privasi sejak desain](https://en.wikipedia.org/wiki/Privacy_by_design)" secara default, harus menggunakan pengaturan privasi setinggi mungkin, harus menerapkan pengamanan yang diperlukan untuk setiap informasi yang disimpan atau diproses (termasuk, tetapi tidak terbatas pada, penerapan pseudonimisasi atau anonimisasi penuh atas data), serta harus menyatakan secara jelas dan tidak ambigu jenis data yang mereka kumpulkan, bagaimana mereka memprosesnya, untuk alasan apa, berapa lama mereka menyimpannya, dan apakah mereka membagikan data ini kepada pihak ketiga, jenis data yang dibagikan kepada pihak ketiga, bagaimana, mengapa, dan sebagainya.

Data tidak boleh diproses kecuali ada dasar hukum untuk melakukannya, sebagaimana didefinisikan oleh peraturan. Umumnya, ini berarti bahwa untuk memproses data subjek data atas dasar hukum, pemrosesan tersebut harus dilakukan sesuai dengan kewajiban hukum, atau hanya dilakukan setelah persetujuan yang eksplisit, terinformasi dengan baik, dan tidak ambigu diperoleh dari subjek data.

Karena aspek peraturan dapat berkembang dari waktu ke waktu, untuk menghindari penyebaran informasi yang ketinggalan zaman, mungkin lebih baik untuk mempelajari peraturan dari sumber yang berwenang, daripada hanya menyertakan informasi yang relevan di sini dalam dokumentasi paket (yang pada akhirnya bisa menjadi usang seiring berkembangnya peraturan).

[EUR-Lex](https://eur-lex.europa.eu/) (bagian dari situs resmi Uni Eropa yang menyediakan informasi tentang hukum UE) menyediakan informasi ekstensif tentang GDPR/DSGVO, tersedia dalam 24 bahasa berbeda (pada saat penulisan), dan tersedia untuk diunduh dalam format PDF. Saya menyarankan membaca informasi yang mereka sediakan untuk mempelajari lebih lanjut tentang GDPR/DSGVO:
- [PERATURAN (UE) 2016/679 PARLEMEN EROPA DAN DEWAN](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=celex:32016R0679)

[Intersoft Consulting](https://www.intersoft-consulting.de/) juga menyediakan informasi ekstensif tentang GDPR/DSGVO, tersedia dalam bahasa Jerman dan Inggris, yang dapat berguna untuk mempelajari lebih lanjut tentang GDPR/DSGVO:
- [General Data Protection Regulation (GDPR) – Final text neatly arranged](https://gdpr-info.eu/)

Atau, ada ikhtisar singkat (non-otoritatif) tentang GDPR/DSGVO yang tersedia di Wikipedia:
- [Regulasi Perlindungan Data](https://id.wikipedia.org/wiki/Regulasi_Perlindungan_Data)

---


### 10. <a name="SECTION10"></a>MEMUTAKHIRKAN DARI VERSI UTAMA SEBELUMNYA

#### 10.0 Memutakhirkan ke CIDRAM v3

Ada perbedaan yang signifikan antara v3 dan versi utama sebelumnya. Cara kerja titik masuk, cara menyusun modul, dan cara kerja pembaru untuk v3 berbeda dengan cara kerja hal-hal tersebut untuk versi utama sebelumnya. Karena perbedaan ini, cara terbaik untuk memutakhirkan ke v3 dari versi utama sebelumnya adalah dengan melakukan penginstalan baru.

Jika Anda ingin mempertahankan konfigurasi dan aturan tambahan Anda, sebelum memulai proses pemutakhiran, buka halaman pencadangan front-end. Dari sana, konfigurasi dan aturan tambahan dapat diekspor. Mengekspor akan menyebabkan file diunduh. Setelah memutakhirkan ke versi utama yang baru, file tersebut dapat digunakan untuk mengimpor data yang diekspor sebelumnya ke penginstalan baru.

Karena perubahan struktur modul, modul yang dimaksudkan untuk versi utama sebelumnya perlu ditulis ulang agar berfungsi dengan baik untuk v3. Migrasi langsung tidak akan berhasil. Hal yang sama berlaku untuk acara.

Struktur file tanda tangan tidak berubah, jadi file tanda tangan yang dimaksudkan untuk versi utama sebelumnya dapat langsung dimigrasikan ke v3 tanpa mengantisipasi masalah.

Modul, file tanda tangan, dan acara masing-masing memiliki direktori tersendiri, yang merupakan tambahan baru sejak v3 (jadi, untuk v3, mereka masing-masing akan masuk ke direktori masing-masing, bukan ke root vault).

Beberapa file tanda tangan, modul, dan daftar blokir yang tersedia untuk umum untuk versi utama sebelumnya telah dihentikan, jadi tidak semuanya akan tersedia untuk v3. Dalam kebanyakan kasus, mereka tidak akan diperlukan, karena fitur baru dan fungsionalitas ditambahkan sejak v3.

Ada beberapa perubahan halus pada struktur aturan tambahan, dan ada perubahan pada konfigurasi, tetapi jika Anda menggunakan fitur impor/ekspor di halaman pencadangan front-end, Anda tidak perlu menulis ulang, menyesuaikan, atau membuat ulang apa pun secara manual. Saat mengimpor, CIDRAM mengetahui apa yang dibutuhkan, dan akan menanganinya untuk Anda secara otomatis.

Untuk daftar perubahan yang diperkenalkan oleh v3 (misalnya, fitur yang ditambahkan, fitur yang dihapus, dll), lihat [changelog v3](https://github.com/CIDRAM/CIDRAM/blob/v3/Changelog.md#v300).

#### 10.1 Memutakhirkan ke CIDRAM v4 dari versi sebelum CIDRAM v3

Lihat di atas: Instalasi baru direkomendasikan.

#### 10.2 Memutakhirkan ke CIDRAM v4 dari CIDRAM v3

1. Pertama, buka halaman pembaruan front-end, dan jika ada pembaruan yang tersedia, pastikan untuk menginstal semuanya. Hal ini memastikan bahwa kode apa pun yang ditulis baru-baru ini yang mungkin diperlukan untuk memutakhirkan versi utama dengan benar akan tersedia bagi pembaru, dan juga membantu mengurangi jumlah pekerjaan yang perlu dilakukan pembaru saat memutakhirkan versi utama nanti.

2. Buka halaman konfigurasi front-end dan cari __`frontend➡remotes`__. Dalam daftar, di mana Anda melihat `/v3/`, ubahlah ke `/v4/`. Klik memperbarui untuk menyimpan konfigurasi Anda. Perubahan ini memberi tahu pembaru untuk menargetkan versi utama yang dituju saat mencari pembaruan.

3. Buka halaman pencadangan front-end. Pilih ekspor, centang kotak untuk konfigurasi, untuk statistik, dan untuk aturan tambahan, lalu klik OK untuk mengunduh cadangan. Ada beberapa perubahan. Misalnya, tindakan "jangan catat" telah dihapus dari aturan tambahan (opsi "menekan catatan" dapat digunakan sebagai gantinya untuk mencapai hal yang sama). Anda perlu mengimpor cadangan ini kembali ke CIDRAM setelah melakukan pemutakhiran.

4. Kembali ke halaman pembaruan front-end. Pembaruan untuk versi utama baru sekarang akan muncul. Untuk menghindari waktu habis, sebelum memperbarui semuanya, pertama-tama coba perbarui hanya core atau front-end CIDRAM (karena keduanya saling bergantung satu sama lain, memperbarui satu saja seharusnya akan memperbarui keduanya secara otomatis). Karena struktur halaman dan gaya CSS untuk front-end telah berubah secara signifikan antara versi-versi utama, mungkin awalnya tampak rusak setelah diperbarui; padahal tidak. Buka halaman front-end lain dan klik Ctrl+F5 untuk mencoba melakukan penyegaran paksa (yaitu penyegaran di mana peramban mengambil salinan baru gaya CSS dan periferal lain, dan bukan mengandalkan cache-nya). Struktur halaman dan gaya CSS kemudian akan muncul dengan benar. Jika tidak, coba bersihkan cache peramban Anda.

5. Sekarang core dan front-end telah diperbarui, dan struktur halaman serta gaya CSS tampak benar, Anda dapat memperbarui semua hal lainnya. Kembali ke halaman pembaruan front-end, dan jika Anda melihat tombol di bagian atas halaman, klik memperbarui semua.

6. Untuk memastikan tidak ada pembaruan buruk yang tersisa, masa lalu atau sekarang, atau file yang rusak dalam instalasi, dan untuk memastikan semuanya sebagaimana mestinya, klik memperbaiki semua. Sangat jarang hal ini benar-benar menjadi masalah, tetapi lebih baik bermain aman.

7. Kembali ke halaman pencadangan front-end. Pilih impor, centang kotak untuk konfigurasi, untuk statistik, dan untuk aturan tambahan, klik tombol untuk memilih file, cari dan pilih cadangan yang Anda unduh sebelumnya, dan klik OK untuk mengimpor cadangan tersebut. CIDRAM akan otomatis melakukan penyesuaian yang diperlukan untuk mengakomodasi perubahan.

8. Sekarang setelah Anda berhasil memutakhirkan versi utama, Anda mungkin ingin menjelajahi sebentar halaman konfigurasi front-end karena perubahan yang diperkenalkan oleh versi utama baru (misalnya, untuk fitur yang baru diperkenalkan). Selain ini, Anda telah menyelesaikan pemutakhiran. Versi utama yang baru tidak memperkenalkan perubahan apa pun pada file tanda tangan, modul, atau acara, jadi Anda tidak perlu mengkhawatirkan hal ini saat melakukan pemutakhiran.

Untuk daftar perubahan yang diperkenalkan oleh v4 (misalnya, fitur yang ditambahkan, fitur yang dihapus, dll), lihat [changelog v4](https://github.com/CIDRAM/CIDRAM/blob/v4/Changelog.md#v400).

---


Terakhir Diperbarui: 2 Januari 2027 (2027.01.02).

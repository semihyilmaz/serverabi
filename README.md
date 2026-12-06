<p align="center"><b>🔥 ServerAbi</b></p>
<p align="center">Rocky Linux için sade, hızlı ve güvenli sunucu kontrol paneli</p>
<p align="center"><a href="https://serverabi.com">serverabi.com</a> · <a href="https://github.com/semihyilmaz/serverabi/releases">Sürümler</a> · <a href="#english">English</a></p>

---

Bu depo ServerAbi'nin **resmi sürüm deposudur**. Derlenmiş paneller, imzalı güncelleme bildirimleri (`latest.json`) ve kurulum betiği burada yayınlanır. Kurulu her panel yeni sürümleri buradan kontrol eder.

## İçindekiler

- [ServerAbi nedir?](#serverabi-nedir)
- [Özellikler](#özellikler)
- [Gereksinimler](#gereksinimler)
- [Kurulum](#kurulum)
- [Mevcut nginx/MySQL olan sunucuya kurulum](#mevcut-nginxmysql-olan-sunucuya-kurulum)
- [İlk giriş](#ilk-giriş)
- [Lisans](#lisans)
- [Güncellemeler](#güncellemeler)
- [Yapay zekâ agent'ları (MCP)](#yapay-zekâ-agentları-mcp)
- [Portlar](#portlar)
- [Komut satırı](#komut-satırı)
- [Kaldırma](#kaldırma)
- [Destek](#destek)

## ServerAbi nedir?

ServerAbi, tek kullanıcılı sunucular için cPanel ve DirectAdmin benzeri, ama çok daha sade bir kontrol panelidir. Tek bir Go programı olarak gelir, web sunucusu olarak nginx kullanır ve Rocky Linux 9 ile 10 üzerinde çalışır. SELinux ve firewalld kapatılmaz, panel bunlarla uyumlu çalışır.

Panel iki parçadan oluşur: yetkisiz kullanıcıyla çalışan web arayüzü ve yalnızca belirli komutları kabul eden bir root ajanı. İkisi bir Unix soketi üzerinden konuşur.

## Özellikler

| Alan | Neler var |
|---|---|
| **Siteler** | Alan adı ve alt alan adı ekleme, site başına PHP sürümü, Let's Encrypt SSL, site başına nginx ayar düzenleyici (kaydetmeden önce `nginx -t`, hata olursa geri alma) |
| **PHP** | Birden çok PHP-FPM sürümü (Remi), sürüm başına eklenti kurma ve kaldırma |
| **Veritabanı** | MySQL/MariaDB veritabanı, kullanıcı ve yetki yönetimi, uzaktan erişim (localhost, belirli IP veya `%`), phpMyAdmin |
| **DNS** | PowerDNS ile bölge ve kayıt yönetimi |
| **E-posta** | Postfix ve Dovecot ile e-posta hesapları, Roundcube webmail |
| **FTP** | Pure-FTPd ile FTP hesapları |
| **Dosyalar** | Küçük dosya yöneticisi |
| **Site sahibi girişi** | İsteğe bağlı: site sahibi alan adıyla panele girer, yalnızca kendi sitesini (subdomainler, dosyalar, veritabanları, e-posta, FTP) yönetir; servisleri ve sunucu ayarlarını göremez |
| **Yedekleme** | Site başına dosya ve veritabanı yedeği; yerel `/backups` klasörüne veya S3 uyumlu depolamaya, zamanlanmış ve saklama sayılı |
| **Zamanlanmış görevler** | Cron ifadesi veya hazır seçeneklerle görevler, son çalışma durumu |
| **Panel adresi** | Panele alan adı verip Let's Encrypt sertifikası alma, otomatik yenileme |
| **Sistem** | CPU, RAM ve disk kullanımı, servis başlat/durdur/yeniden başlat, sürümler, sunucuyu yeniden başlatma, saat dilimi, NTP ve dil ayarları |
| **Terminal** | Tarayıcıdan web terminali (açmadan önce şifre tekrar sorulur) |
| **Arayüz** | Mobil uyumlu, açık/koyu/otomatik tema, Türkçe ve İngilizce (dil dosyası ekleyerek yeni dil eklenebilir) |
| **Kayıtlar** | İşlem ve giriş kayıtları |
| **Yapay zekâ (MCP)** | Claude, Cursor gibi agent'lar API anahtarıyla site açıp dosya yükleyebilir; izinler anahtar başına seçilir |

Eksik servisler (MySQL, DNS, e-posta, FTP, phpMyAdmin, Roundcube) panelden tek tıkla, ihtiyaç duyulduğunda kurulur.

## Gereksinimler

- Rocky Linux 9 veya 10 (x86_64 ya da aarch64)
- Root erişimi
- En az 1 GB RAM, 10 GB boş disk (e-posta ve MySQL ile birlikte 2 GB RAM önerilir)
- 80, 443 ve panel portunun (varsayılan 2442) dışarıdan erişilebilir olması

## Kurulum

Sunucuda root olarak şunu çalıştırın:

```sh
curl -fsSL https://github.com/semihyilmaz/serverabi/releases/latest/download/install.sh | sudo sh
```

Betik, işlemcinize uygun paneli indirir, `SHA256SUMS` ile doğrular, `/usr/local/bin/serverabi` olarak kurar ve `serverabi install` komutunu çalıştırır. Kurulum birkaç dakika sürer ve sonunda panel adresini, kullanıcı adını ve ilk şifreyi gösterir.

Kurulum ekranı varsayılan olarak İngilizcedir. Türkçe için `--lang tr` ekleyin:

```sh
curl -fsSL https://github.com/semihyilmaz/serverabi/releases/latest/download/install.sh | sudo sh -s -- --lang tr
```

Diğer kurulum seçeneklerini de aynı şekilde verebilirsiniz:

```sh
# Önce ne yapılacağını görmek için (sunucuda hiçbir şey değişmez)
curl -fsSL https://github.com/semihyilmaz/serverabi/releases/latest/download/install.sh | sudo sh -s -- --dry-run --lang tr

# Farklı panel portu ve Let's Encrypt e-postası ile
curl -fsSL https://github.com/semihyilmaz/serverabi/releases/latest/download/install.sh | sudo sh -s -- --port 2443 --email siz@ornek.com
```

<details>
<summary>Elle kurulum</summary>

```sh
ARCH=amd64   # ARM sunucularda arm64
BASE=https://github.com/semihyilmaz/serverabi/releases/latest/download
curl -fsSLO $BASE/serverabi-linux-$ARCH
curl -fsSLO $BASE/SHA256SUMS
grep " serverabi-linux-$ARCH\$" SHA256SUMS | sha256sum -c -
sudo install -m 0755 serverabi-linux-$ARCH /usr/local/bin/serverabi
sudo serverabi install --dry-run   # önizleme
sudo serverabi install
```
</details>

## Mevcut nginx/MySQL olan sunucuya kurulum

ServerAbi zaten çalışan servisleri bozmamak için tasarlandı:

- Kurulumdan önce `serverabi inventory` ve `serverabi install --dry-run` ile neyin kurulu olduğunu ve neyin değişeceğini görün.
- nginx kuruluysa yeniden kurulmaz. Mevcut `nginx.conf` dosyasına dokunulmaz; panel yalnızca kendi klasörünü (`/etc/nginx/conf.d/serverabi/`) ekler ve her değişiklikten önce `nginx -t` çalıştırır.
- MySQL/MariaDB kuruluysa yeniden kurulmaz. Panel kendine ayrı bir `serverabi_admin` hesabı açar, mevcut veritabanları ve kullanıcılar olduğu gibi kalır.
- Panelin dışında kurulmuş siteler listede salt okunur görünür; panel onların ayarlarını değiştirmez.
- 80/443 veya panel portu başka bir program tarafından kullanılıyorsa kurulum sizi uyarır.

## İlk giriş

Tarayıcıda `https://<sunucu-ip>:2442` adresini açın ve kurulumun sonunda verilen `admin` kullanıcı adı ve şifreyle giriş yapın. Panel başlangıçta kendinden imzalı sertifika kullanır, bu yüzden tarayıcı bir uyarı gösterir. İlk girişten sonra şifrenizi **Ayarlar** bölümünden değiştirin.

Bir siteye "Site sahibi panele girebilsin" seçeneğini açtıysanız, site sahibi aynı adresten kullanıcı adı olarak alan adını (örnek: `alanadi.com`) ve verdiğiniz şifreyi yazarak girer. Veritabanı ve veritabanı kullanıcısı adları sitenin sistem kullanıcısıyla başlar (örnek: `alanadicom_blog`).

## Lisans

ServerAbi sunucu başına (IP adresi) lisanslanır: **yıllık 2 $, her şey sınırsız**. Lisansı [serverabi.com](https://serverabi.com/hesap.html#satin-al) üzerinden alabilir veya yenileyebilirsiniz.

Lisans anahtarını **Ayarlar > Lisans** bölümüne girin. Panel lisansı kaydettiğiniz anda ve sonrasında 12 saatte bir kontrol eder. Lisans yoksa veya süresi dolduysa panelin üstünde bir uyarı ve yenileme bağlantısı görünür.

## Güncellemeler

Panel, yeni sürümleri bu depodaki `latest.json` dosyasından kontrol eder.

- **Panelden:** Ayarlar > Sürüm ve güncelleme. Buradan elle kontrol edebilir, güncelleyebilir veya otomatik güncellemeyi açabilirsiniz (her gece 04:30 civarı).
- **Komut satırından:** `sudo serverabi update --check` yalnızca kontrol eder, `sudo serverabi update` günceller.

Her güncellemede indirilen dosyanın sha256 özeti ve **ed25519 imzası** doğrulanır; imzası tutmayan bir dosya kurulmaz. Önceki sürüm `/usr/local/bin/serverabi.prev` olarak saklanır ve servisler birkaç saniye içinde yeniden başlar. Açık siteleriniz bu sırada çalışmaya devam eder.

Geri dönmek gerekirse:

```sh
sudo cp /usr/local/bin/serverabi.prev /usr/local/bin/serverabi
sudo systemctl restart serverabi serverabi-agent
```

### Sürüm dosyaları

Her sürümde şunlar yayınlanır:

| Dosya | Açıklama |
|---|---|
| `serverabi-linux-amd64` | x86_64 sunucular için panel |
| `serverabi-linux-arm64` | ARM sunucular için panel |
| `SHA256SUMS` | Dosyaların sha256 özetleri |
| `latest.json` | Güncelleyicinin okuduğu imzalı sürüm bildirimi |
| `install.sh` | Tek satırlık kurulum betiği |

## Yapay zekâ agent'ları (MCP)

Panel, `https://<panel-adresi>:2442/mcp` adresinde bir [MCP](https://modelcontextprotocol.io) sunucusu çalıştırır. Claude Code, Claude Desktop, Cursor gibi agent'lar buraya bağlanıp "bu klasörü example.com'a yayınla" gibi işleri sizin yerinize yapabilir: site açma, dosya yazma veya zip yükleme, PHP sürümü seçme, SSL alma, veritabanı, DNS kaydı ve e-posta hesabı oluşturma.

1. Panelde **Yapay zekâ (MCP)** sayfasından yeni bir anahtar oluşturun.
2. Anahtarın neleri yapabileceğini seçin: siteler ve dosyalar, veritabanları, DNS, e-posta. İsterseniz sadece okuma yetkisi verin, silmeye izin verin veya kullanılabileceği IP adreslerini sınırlayın.
3. Anahtar yalnızca bir kez gösterilir. Verilen komutla agent'ınıza ekleyin, örneğin Claude Code için:

```sh
claude mcp add --transport http serverabi https://panel.example.com:2442/mcp --header "Authorization: Bearer sa_..."
```

Silme işlemleri, anahtara ayrıca izin verilmedikçe yapılamaz. Agent'ın yaptığı her değişiklik işlem kayıtlarına "AI: anahtar adı" olarak düşer. Anahtarı sildiğiniz anda erişim kapanır.

Agent'ların çoğu kendinden imzalı sertifikaya güvenmez. Bu yüzden önce **Ayarlar > Panel adresi** bölümünden panele bir alan adı verin (ör. `panel.example.com`; DNS'te bu sunucuyu gösteren bir A kaydı olmalı). Panel Let's Encrypt sertifikasını kendisi alır ve süresi dolmadan yeniler.

## Portlar

| Port | Ne için |
|---|---|
| 80, 443 | Siteleriniz (nginx) |
| 2442 | Panel (`--port` ile değiştirilebilir) |
| 2096 | Roundcube webmail (kuruluysa) |
| 2097 | phpMyAdmin (kuruluysa, yalnızca panele giriş yapmış kullanıcıya açılır) |
| 53 | DNS (PowerDNS kuruluysa) |
| 25, 465, 587, 993, 995 | E-posta (kuruluysa) |
| 21 ve pasif aralık | FTP (kuruluysa) |

## Komut satırı

```
serverabi install [--port 2442] [--email adres] [--yes] [--dry-run] [--lang tr]
serverabi inventory [--json]     Sunucuda neyin kurulu olduğunu gösterir
serverabi update [--check]       Yeni sürümü indirir, doğrular ve kurar
serverabi uninstall [--purge]    Paneli kaldırır
serverabi version
```

## Kaldırma

```sh
sudo serverabi uninstall
```

Panel, ajanı ve zamanlayıcıları kaldırılır. Siteler, nginx ve PHP ayarları yerinde kalır; siteleriniz çalışmaya devam eder.

`--purge` eklerseniz ServerAbi'nin eklediği nginx ve PHP-FPM ayarları, panel ayarları ve kayıtları da silinir (bu durumda siteler artık yayınlanmaz). Her iki durumda da kurulu paketler (nginx, PHP, MySQL, DNS, e-posta, FTP), veritabanları, `/backups` ve `/home` altındaki site dosyaları **silinmez**.

## Destek

- Web sitesi ve lisans: [serverabi.com](https://serverabi.com)
- Hata bildirimi: bu depoda [Issue açın](https://github.com/semihyilmaz/serverabi/issues)

ServerAbi, Global Bulut Yazılım Teknolojileri Ltd. tarafından geliştirilir.

---

## English

ServerAbi is a simple, fast and secure single-user control panel for Rocky Linux 9 and 10, in the spirit of cPanel and DirectAdmin but much simpler. This repository holds the **official releases**: binaries, signed update manifests and the installer. Every installed panel checks this repository for updates.

**Features:** domains and subdomains with per-site PHP version and Let's Encrypt SSL, nginx config editor with `nginx -t` and rollback, multiple PHP-FPM versions and extensions, MySQL/MariaDB databases and users with remote access and phpMyAdmin, PowerDNS, Postfix and Dovecot mail with Roundcube, Pure-FTPd, file manager, optional site-owner login (the owner signs in with the domain and manages only that site), per-site backups to local disk or S3, scheduled tasks, service control and resource usage, web terminal, light and dark themes, Turkish and English UI. SELinux and firewalld stay enabled.

**Requirements:** Rocky Linux 9 or 10 (x86_64 or aarch64), root, at least 1 GB RAM (2 GB recommended with mail and MySQL).

**Install:**

```sh
curl -fsSL https://github.com/semihyilmaz/serverabi/releases/latest/download/install.sh | sudo sh
# preview only, nothing is changed:
curl -fsSL https://github.com/semihyilmaz/serverabi/releases/latest/download/install.sh | sudo sh -s -- --dry-run
```

Installer messages are in English by default (`--lang tr` for Turkish). The installer verifies the download against `SHA256SUMS`. On a server that already runs nginx or MySQL, nothing is reinstalled or overwritten: the panel adds its own nginx include directory and its own `serverabi_admin` MySQL account, and sites created outside the panel are shown read-only.

**First login:** open `https://<server-ip>:2442` and sign in as `admin` with the password printed at the end of the install. Change it under Settings.

**License:** per server (IP address), $2 per year, everything unlimited. Buy or renew at [serverabi.com](https://serverabi.com) and enter the key under Settings > License.

**Updates:** Settings > Version and updates, or `sudo serverabi update`. Each update is checked against its sha256 hash and an ed25519 signature before it is installed. The previous binary is kept as `/usr/local/bin/serverabi.prev`.

**AI agents (MCP):** the panel serves an MCP endpoint at `https://<panel>:2442/mcp`. Create an API key under AI (MCP), choose what it may do (sites and files, databases, DNS, mail; optional read-only, delete permission and IP allow list), then add it to Claude Code, Claude Desktop, Cursor or any MCP client. The agent can create sites, upload files or a zip, set the PHP version, issue SSL, and create databases, DNS records and mailboxes. Every change is logged as "AI: <key name>". Most agents reject the self-signed certificate, so first set a panel domain under Settings > Panel address (e.g. `panel.example.com` with an A record pointing to the server): the panel gets a Let's Encrypt certificate and renews it automatically.

**Ports:** 80/443 (sites), 2442 (panel), 2096 (Roundcube), 2097 (phpMyAdmin).

**Uninstall:** `sudo serverabi uninstall` removes the panel and leaves sites running. `--purge` also removes the nginx and PHP-FPM configs ServerAbi added and the panel data. Packages, databases, `/backups` and site files under `/home` are never deleted.

**Support:** [serverabi.com](https://serverabi.com) · [Issues](https://github.com/semihyilmaz/serverabi/issues)

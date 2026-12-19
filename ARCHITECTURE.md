# معماری کامل سرور VPS (`23.94.48.223` / `racknerd-cd87f4`)

این سند نقشه کامل زیرساخت، سرویس‌ها، جریان ترافیک شبکه، پورت‌ها، مصرف منابع و یافته‌های مهم امنیتی/عملیاتی این سرور را شرح می‌دهد.

---

## ۱. مشخصات کلی سرور

| پارامتر | مقدار |
|---|---|
| **IP عمومی** | `23.94.48.223/26` (Gateway: `23.94.48.193`, Broadcast: `23.94.48.255`) |
| **Hostname** | `racknerd-cd87f4` |
| **مجازی‌سازی** | KVM (RackNerd / SolusVM) |
| **سیستم‌عامل** | Ubuntu `22.04.5 LTS` (Jammy Jellyfish) |
| **کرنل** | `5.15.0-151-generic` (x86_64) |
| **پردازنده** | 1 vCPU — `Intel(R) Xeon(R) CPU E5-2680 v2 @ 2.80GHz` |
| **حافظه رم (RAM)** | `957 MiB` (حدود `408 MiB` مصرفی، `369 MiB` در دسترس) |
| **حافظه Swap** | `3.0 GiB` مجموع (`/dev/vda3` + `/swapfile2` به حجم `2 GiB`) — حدود `342 MiB` مصرفی |
| **دیسک (`/dev/vda2`)** | `24 GiB` ext4 (`13 GiB` مصرفی = `55%`، `11 GiB` آزاد) |
| **Uptime در زمان بررسی** | `477 روز و ۱۷ ساعت` (آخرین ریبوت: `2025-08-12 18:30 UTC`) |
| **تنظیمات شبکه هسته** | `net.ipv4.tcp_congestion_control = bbr`, `net.core.default_qdisc = fq`, `net.ipv4.ip_forward = 1`, IPv6 غیرفعال (`disable_ipv6 = 1`) |

---

## ۲. نمای کلی معماری و ارتباط بین سرویس‌ها

این VPS عملاً سه نقش اصلی دارد (به‌همراه یک سرویس MQTT که در گذشته فعال بوده و اکنون متوقف است):
1. **زیرساخت VPN / Proxy (`x-ui` + `Xray`)**: مدیریت پورت‌های VPN (`2053`, `2052`, `2083`, `8880`) و پنل وب روی `8443` (به‌علاوه پروکسی شدن مسیر `/OdLR/` از طریق Nginx روی `443`).
2. **پلتفرم وب BodyLab / Clubiyo (`/opt/bodylab`)**: یک معماری میکروسرویس/چندکانتینری Docker Compose شامل Backend (.NET 10)، Frontend (Angular 20 PWA)، Helper (پنل لندینگ/مدیریت)، PostgreSQL 17، Redis 7 و یک Nginx داخلی روی `127.0.0.1:8088` که پشت Nginx میزبان (`80`/`443`) قرار دارد.
3. **مدیریت دسترسی و وب‌سرور میزبان (`sshd` و `nginx`)**: سرویس SSH روی دو پورت `22` و `1372`، و Nginx میزبان به‌عنوان Reverse Proxy ورودی `80`/`443` با گواهی‌های SSL از Certbot و `acme.sh`.

```mermaid
flowchart TD
    Internet["اینترنت / کاربران"]

    subgraph Firewall["فایروال و شبکه (eth0: 23.94.48.223)"]
        UFW["UFW + iptables (INPUT DROP پیش‌فرض)"]
        DockerNAT["زنجیره DOCKER iptables (عبور مستقیم از UFW)"]
    end

    subgraph HostServices["سرویس‌های سطح میزبان (Host)"]
        SSH["sshd (Port 22, 1372)"]
        NginxHost["Nginx Host (Port 80, 443)"]
        XUI["x-ui Panel (Port 8443 HTTPS, /OdLR/)"]
        Xray["Xray-core v26.11.9"]
    end

    subgraph BodyLabStack["شبکه داکر bodylab_bodylab-net (172.18.0.0/16)"]
        BLNginx["bodylab_nginx (127.0.0.1:8088 -> 80)"]
        BLHelper["bodylab_helper (Angular SPA, 80)"]
        BLFrontend["bodylab_frontend (Angular PWA, 80)"]
        BLBackend["bodylab_backend (.NET 10 API, 0.0.0.0:8080 -> 8080)"]
        BLPostgres["bodylab_postgres (Postgres 17, 0.0.0.0:5432 -> 5432)"]
        BLRedis["bodylab_redis (Redis 7, 6379 داخلی)"]
    end

    EMQX["emqx Container (Exited - 6 ماه پیش)"]

    Internet --> UFW
    Internet --> DockerNAT

    UFW -->|"22, 1372"| SSH
    UFW -->|"80, 443"| NginxHost
    UFW -->|"8443"| XUI
    UFW -->|"2053, 2052, 2083, 8880"| Xray

    DockerNAT -->|"8080 مستقیم"| BLBackend
    DockerNAT -->|"5432 مستقیم"| BLPostgres

    XUI -->|"مدیریت و API 127.0.0.1:62789"| Xray

    NginxHost -->|"ht.gamco.ir/OdLR/"| XUI
    NginxHost -->|"clubiyo.ir & *.clubiyo.ir (80/443)"| BLNginx
    NginxHost -.->|"emqx.gamco.ir -> 127.0.0.1:18083 (قطع)"| EMQX

    BLNginx -->|"clubiyo.ir /"| BLHelper
    BLNginx -->|"*.clubiyo.ir /"| BLFrontend
    BLNginx -->|"/api/ , /uploads/ , /sitemap.xml"| BLBackend
    BLBackend --> BLPostgres
    BLBackend --> BLRedis
```

---

## ۳. نقشه جامع پورت‌های باز (Listening Ports)

| پورت | پروتکل | آدرس Listen | پروسه / سرویس | دسترسی از اینترنت | توضیح |
|---|---|---|---|---|---|
| `22` | TCP (v4/v6*) | `0.0.0.0:22` | `sshd` | بله (UFW Allow) | SSH پیش‌فرض (هدف شدید Brute-force) |
| `1372` | TCP (v4/v6*) | `0.0.0.0:1372` | `sshd` | بله (UFW Allow) | پورت دوم SSH |
| `53` | TCP/UDP | `127.0.0.53` | `systemd-resolved` | خیر (لوکال) | DNS Resolver محلی سیستم |
| `80` | TCP | `0.0.0.0:80` | `nginx` (Host) | بله (UFW Allow) | `clubiyo.ir` (پروکسی به `8088`) + ریدایرکت HTTPS برای `ht.gamco.ir` و `emqx.gamco.ir` |
| `443` | TCP | `0.0.0.0:443` | `nginx` (Host) | بله (UFW Allow) | HTTPS برای `ht.gamco.ir` (default_server)، `clubiyo.ir` و `emqx.gamco.ir` |
| `2052` | TCP | `*:2052` | `xray-linux-amd64` | بله (UFW Allow) | VMess + WebSocket (بدون TLS — `noTLSvpn`) |
| `2053` | TCP | `*:2053` | `xray-linux-amd64` | بله (UFW Allow) | VLESS + WebSocket + TLS (`TLSvpn` — ۹ کلاینت) |
| `2083` | TCP | `*:2083` | `xray-linux-amd64` | بله (UFW Allow) | VLESS + WebSocket + TLS (`TLSvpn2` — ۴ کلاینت) |
| `8880` | TCP | `*:8880` | `xray-linux-amd64` | بله (UFW Allow) | VLESS + TCP + Reality (`Reality` — `telewebion.com`) |
| `8443` | TCP | `*:8443` | `x-ui` | بله (UFW Allow) | پنل مدیریت وب `x-ui` (HTTPS با `/root/cert.crt`) |
| `62789` | TCP | `127.0.0.1:62789` | `xray-linux-amd64` | خیر (لوکال) | API داخلی Xray (`dokodemo-door`) برای پنل `x-ui` |
| `8088` | TCP | `127.0.0.1:8088` | `docker-proxy` (`bodylab_nginx`) | خیر (لوکال) | ورودی Nginx استک BodyLab از Nginx میزبان |
| `8080` | TCP | `0.0.0.0:8080` | `docker-proxy` (`bodylab_backend`) | **بله (Docker bypass UFW!)** | API بک‌اند .NET 10 (به‌صورت مستقیم روی اینترنت باز است) |
| `5432` | TCP | `0.0.0.0:5432` | `docker-proxy` (`bodylab_postgres`) | **بله (Docker bypass UFW!)** | دیتابیس PostgreSQL 17 (به‌صورت مستقیم روی اینترنت باز است!) |
| `33105..55643` | UDP (۱۵ پورت) | `*:...` | `xray-linux-amd64` | بسته در UFW ورودی | سوکت‌های UDP موقت/خروجی/مرتبط با اتصالات Xray |

*\*نکته: IPv6 در سطح کرنل غیرفعال است (`disable_ipv6=1`) اما سوکت‌های `sshd` و قوانین `UFW (v6)` همچنان تعریف شده‌اند.*

---

## ۴. خلاصه مصرف فضا و منابع کلیدی

| مسیر / منبع | حجم مصرفی | توضیح |
|---|---|---|
| `/var/log` | `2.8 GB` | شامل `2.3 GB` لاگ‌های `journald` و `153 MB` فایل `btmp.1` و `54+55 MB` فایل‌های `dmesg` |
| `/snap` | `2.7 GB` | پکیج‌های Snap (`certbot`, `lxd`, `core`, `core20`, `core24`, `snapd`) |
| `/var/lib/docker` | `1.4 GB` | ایمیج‌ها (`1.491 GB` کل منطقی) + والیوم‌ها (`547 MB`) |
| `/swapfile2` | `2.0 GB` | فایل Swap اضافی ساخته شده در ریشه `/` |
| `/usr/local/x-ui` | `68 MB` | باینری `x-ui`، `xray-linux-amd64`، `geoip.dat`، `geosite.dat` |
| `/opt` | `220 KB` | فایل‌های compose، اسکریپت‌های SQL و کانفیگ `/opt/bodylab` (حجم ایمیج‌ها در `/var/lib/docker` است) |
| `/core` | `10.2 MB` | یک فایل core dump قدیمی از تاریخ `Aug 10 2022` در مسیر `/` |

---

## ۵. یافته‌های مهم و ریسک‌های امنیتی / عملیاتی (جهت برنامه‌ریزی مراحل بعدی)

در بررسی لاگ‌ها و تنظیمات، چند مورد بسیار مهم مشاهده شد که بدون دست زدن به هیچ سرویسی فقط مستند شده‌اند تا در مراحل بعدی روی آن‌ها تصمیم‌گیری شود:

1. **باز بودن مستقیم پورت `5432` (PostgreSQL) و `8080` (Backend API) روی اینترنت**:
   - در `docker-compose.yml`، پورت‌های `"5432:5432"` و `"8080:8080"` بدون `127.0.0.1:` تعریف شده‌اند.
   - به دلیل نحوه کار Docker با `iptables` (زنجیره `DOCKER`)، ترافیک این پورت‌ها **قبل از UFW** قبول می‌شود.
   - در لاگ‌های `bodylab_postgres` حملات و اسکن‌های مداوم برای لاگین با کاربران `root`, `pgadmin`, `postgres`, `username` ثبت شده است.
2. **حملات Brute-Force شدید روی SSH (پورت `22`)**:
   - `PermitRootLogin yes` و `PasswordAuthentication yes` فعال است و `fail2ban` نصب نیست.
   - فایل `btmp.1` (تلاش‌های ناموفق لاگین) به `153 MB` و `auth.log` + `auth.log.1` به `54 MB` رسیده است.
3. **ترافیک پیش‌فرض HTTP پورت `80` در Nginx میزبان به `bodylab_helper` می‌رود**:
   - فایل `default` در `/etc/nginx/sites-enabled/` وجود ندارد؛ بنابراین `clubiyo.ir` اولین سرور پورت `80` است و درخواست‌های مستقیم با IP (`http://23.94.48.223/...`) به Angular SPA ارسال می‌شوند و کد `200` (با حجم `13292` بایت `index.html`) برمی‌گردانند.
4. **گواهی SSL سایت `clubiyo.ir` Self-Signed است**:
   - فایل `/etc/ssl/clubiyo/clubiyo.crt` با `Issuer = CN = clubiyo.ir` (احتمالاً پشت Cloudflare SSL Full) صادر شده است، در حالی که `ht.gamco.ir` و `emqx.gamco.ir` از Let's Encrypt استفاده می‌کنند.
5. **مصرف `2.3 GB` دیسک توسط `journald` و محدودیت رم (`957 MiB`)**:
   - در `/etc/systemd/journald.conf` هیچ محدودیت حجمی (`SystemMaxUse`) تنظیم نشده است.
   - سیستم با `957 MiB` رم فیزیکی هم‌زمان ۶ کانتینر Docker + `x-ui` + `xray` + `nginx` + `snapd` را نگه می‌دارد و `342 MiB` از Swap را مصرف می‌کند.
6. **پروسه معلق قدیمی و سرویس `failed`**:
   - سرویس `systemd-networkd-wait-online.service` در وضعیت `failed` است (تایم‌اوت تکراری هر روز هنگام اجرای `apt-daily` / `unattended-upgrades` به دلیل وجود `/etc/netplan/00-installer-config.yaml` با `dhcp4: true` در کنار `ifupdown` استاتیک SolusVM).
   - یک پروسه متوقف‌شده (`T` / `Z`) با عنوان `sudo systemctl status nginx` از تاریخ `Jan 01` در جدول پروسه‌ها باقی مانده است.
7. **پورت‌های اضافه باز در UFW**:
   - پورت‌های `2222`, `2096`, `2087`, `1883`, `8883` در UFW باز هستند در حالی که در حال حاضر هیچ سرویسی روی آن‌ها گوش نمی‌دهد (`emqx` از ۶ ماه پیش Exited است و روی `2222`/`2096`/`2087` سرویسی فعال نیست).
8. **عدم هم‌زمانی یا ناسازگاری سال سیستم (`2026`)**:
   - ساعت سیستم (`Thu Dec 3 11:42:28 UTC 2026`) با لاگ‌ها و گواهی‌ها هم‌خوانی دارد؛ بررسی شود که آیا تاریخ `2026` عمدی/واقعی محیط است یا خیر.

# گزارش جامع و تجمیعی تمامی لاگ‌های سرور (`23.94.48.223` / `racknerd-cd87f4`)

تاریخ و زمان استخراج: `2026-12-03 11:45 UTC` (تمام لاگ‌ها به‌صورت Read-Only خوانده شده‌اند).

---

## جدول خلاصه وضعیت لاگ‌های کل سرور

| منبع لاگ | حجم / مسیر | وضعیت فعلی | مهم‌ترین یافته در لاگ | جزئیات کامل |
|---|---|---|---|---|
| **Journald (کل سیستم)** | `2.3 GB` | ⚠️ حجیم (بدون محدودیت سقف) | خطای تایم‌اوت `systemd-networkd-wait-online` و خطاهای Brute-Force روی `sshd` | [`system-and-security-logs.md`](./system-and-security-logs.md) |
| **`auth.log` & `btmp`** | `auth.log`: 18M + `auth.log.1`: 36M / `btmp.1`: 153M + `btmp`: 9.4M | 🔴 حملات Brute-force شدید | تلاش مداوم پسورد برای `root` و کاربران جعلی روی پورت `22` (بدون fail2ban) | [`system-and-security-logs.md`](./system-and-security-logs.md) |
| **`ufw.log` / `kern.log`** | `ufw.log`: 5.6M + `ufw.log.1`: 8.8M | 🟢 فعال و مسدودکننده | مسدودسازی مداوم پورت‌اسکن‌های تصادفی روی `eth0`؛ بدون OOM killer در `dmesg` | [`system-and-security-logs.md`](./system-and-security-logs.md) |
| **`unattended-upgrades`** | `/var/log/unattended-upgrades/` | 🟢 سالم | آپدیت‌های امنیتی روزانه بدون خطا تا `2026-12-03 06:31` | [`system-and-security-logs.md`](./system-and-security-logs.md) |
| **`x-ui` / `Xray`** | `journalctl -u x-ui` (`config.log: null`) | 🟡 سالم + اسکن پورت `8443` | لاگین `Hossein72T` در `10:30`، بروزرسانی کلاینت در `10:59`؛ اسکن TLS روی `:8443` | [`vpn-xui-logs.md`](./vpn-xui-logs.md) |
| **Host `nginx`** | `/var/log/nginx/error.log`, `access.log` | 🟡 سالم + اسکن وب و خطای EMQX | اسکن `.env` توسط `env-scanner/1.0`؛ خطای `111` به `127.0.0.1:18083` برای `emqx.gamco.ir` | [`nginx-and-ssl-logs.md`](./nginx-and-ssl-logs.md) |
| **Certbot / Let's Encrypt** | `/var/log/letsencrypt/` (`7.3 MB`) | 🟢 سالم | اجرای منظم تایمر تمدید روزانه بدون خطا | [`nginx-and-ssl-logs.md`](./nginx-and-ssl-logs.md) |
| **`bodylab_postgres`** | `docker logs bodylab_postgres` | 🔴 هدف اسکن و Brute-force | پورت `5432` از اینترنت باز است؛ خطاهای مکرر لاگین ناموفق (`root`, `pgadmin`, `postgres`) | [`docker-containers-logs.md`](./docker-containers-logs.md) |
| **`bodylab_backend`** | `docker logs bodylab_backend` | 🟢 سالم | کوئری‌های نرمال EF Core + ۲ هشدار `MultipleCollectionIncludeWarning` | [`docker-containers-logs.md`](./docker-containers-logs.md) |
| **`bodylab_frontend`** | `docker logs bodylab_frontend` | 🟢 سالم | ترافیک واقعی کاربران و ربات‌های گوگل/بینگ روی ساب‌دامین `gamco.clubiyo.ir` | [`docker-containers-logs.md`](./docker-containers-logs.md) |
| **`bodylab_nginx` & `bodylab_helper`** | `docker logs bodylab_nginx`, `bodylab_helper` | 🟡 سالم + دریافت اسکن‌های HTTP IP | دریافت ترافیک اسکنرهای HTTP `:80` روی IP سرور به دلیل نبود `default_server` در Nginx میزبان | [`docker-containers-logs.md`](./docker-containers-logs.md) |
| **`bodylab_redis`** | `docker logs bodylab_redis` | 🟢 سالم | فقط هشدار `vm.overcommit_memory` هنگام استارت (`Nov 06`) | [`docker-containers-logs.md`](./docker-containers-logs.md) |
| **`emqx`** | `docker logs emqx` | ⚪ خاموش (`Exited 0`) | هشدارهای `runq_overload` و توقف تمیز با `SIGTERM` در `2026-05-27 19:04 UTC` | [`docker-containers-logs.md`](./docker-containers-logs.md) |

---

## ۱. خلاصه یکپارچه آخرین لاگ‌های کلیدی از هر بخش

### ۱.۱. خطاهای سیستمی (`journalctl -p err..emerg`)
- **تایم‌اوت شبکه**:
  `Dec 03 06:28:35 racknerd-cd87f4 systemd-networkd-wait-online[1811076]: Timeout occurred while waiting for network connectivity.`
- **اسکن و Brute-force روی `sshd`**:
  `Dec 03 04:36:42 racknerd-cd87f4 sshd[1763857]: error: maximum authentication attempts exceeded for root from 176.193.112.155 port 38498 ssh2 [preauth]`
  `Dec 03 00:20:26 racknerd-cd87f4 sshd[1656309]: error: kex_exchange_identification: client sent invalid protocol identifier "CONNECT api.ipinfo.io:443 HTTP/1.1"`

### ۱.۲. لاگ امنیت ورود (`/var/log/auth.log`)
```text
Dec  3 11:42:58 racknerd-cd87f4 sshd[1945619]: pam_unix(sshd:auth): authentication failure; logname= uid=0 euid=0 tty=ssh ruser= rhost=183.91.11.36  user=root
Dec  3 11:43:00 racknerd-cd87f4 sshd[1945619]: Failed password for root from 183.91.11.36 port 34828 ssh2
Dec  3 11:45:15 racknerd-cd87f4 sshd[1946599]: Invalid user test from 193.46.255.86 port 42746
Dec  3 11:45:36 racknerd-cd87f4 sshd[1946752]: Accepted password for root from 23.94.48.223 port 58852 ssh2
```

### ۱.۳. لاگ فایروال (`/var/log/ufw.log`)
```text
Dec  3 11:41:02 racknerd-cd87f4 kernel: [41276867.763633] [UFW BLOCK] IN=eth0 ... SRC=195.230.103.245 DST=23.94.48.223 PROTO=TCP SPT=37122 DPT=3306 ... SYN
Dec  3 11:45:09 racknerd-cd87f4 kernel: [41277114.855342] [UFW BLOCK] IN=eth0 ... SRC=45.56.79.53 DST=23.94.48.223 PROTO=TCP SPT=52570 DPT=80 ... ACK PSH
Dec  3 11:46:02 racknerd-cd87f4 kernel: [41277167.309354] [UFW BLOCK] IN=eth0 ... SRC=85.217.140.25 DST=23.94.48.223 PROTO=TCP SPT=34822 DPT=47055 ... SYN
```

### ۱.۴. لاگ سرویس VPN (`x-ui` / `Xray`)
```text
Dec 03 10:30:48 racknerd-cd87f4 x-ui[3783205]: 2026/12/03 10:30:48 INFO - Hossein72T login success,Ip Address:217.218.224.26
Dec 03 10:58:50 racknerd-cd87f4 x-ui[3783205]: 2026/12/03 10:58:50 INFO - delete disabled client,index: 3
Dec 03 10:59:00 racknerd-cd87f4 x-ui[3783205]: 2026/12/03 10:59:00 INFO - CheckClients:enable 1 and disable 0 clients
Dec 03 11:10:33 racknerd-cd87f4 x-ui[3783205]: 2026/12/03 11:10:33 http: TLS handshake error from 85.155.14.35:55132: read tcp 23.94.48.223:8443->85.155.14.35:55132: use of closed network connection
```

### ۱.۵. لاگ Host Nginx و Certbot
```text
2026/12/03 10:52:43 [crit] 3783212#3783212: *276542 SSL_do_handshake() failed (SSL: error:0A00006C:SSL routines::bad key share) while SSL handshaking, client: 65.49.1.235, server: 0.0.0.0:443
2026/12/03 11:01:41 [error] 3783212#3783212: *276600 connect() failed (111: Unknown error) while connecting to upstream, client: 172.64.200.116, server: emqx.gamco.ir, request: "GET /index.php?...", upstream: "http://127.0.0.1:18083/...", host: "emqx.gamco.ir"
2026/12/03 11:11:18 [error] 3783212#3783212: *278006 "/usr/share/nginx/html/api/index.html" is not found (2: No such file or directory), client: 85.155.14.35, server: ht.gamco.ir, request: "GET /api/ HTTP/1.1", host: "23.94.48.223"
```

### ۱.۶. لاگ کانتینرهای Docker (`BodyLab` و `EMQX`)
- **`bodylab_postgres`**:
  ```text
  2026-12-03 04:04:08.808 UTC [1645300] FATAL:  password authentication failed for user "postgres"
  2026-12-03 11:03:03.516 UTC [1663137] FATAL:  unsupported frontend protocol 0.0: server supports 3.0 to 3.0
  2026-12-03 11:05:54.427 UTC [1663268] FATAL:  unsupported frontend protocol 65363.19778: server supports 3.0 to 3.0
  ```
- **`bodylab_backend`**:
  ```text
  info: Microsoft.EntityFrameworkCore.Database.Command[20101] Executed DbCommand (10ms) ... FROM "Gyms"
  warn: Microsoft.EntityFrameworkCore.Query[20504] Compiling a query which loads related collections ... QuerySplittingBehavior.SingleQuery
  ```
- **`bodylab_redis`**:
  ```text
  1:C 06 Nov 2026 07:40:34.594 # WARNING Memory overcommit must be enabled!
  1:M 06 Nov 2026 07:40:34.629 * Ready to accept connections tcp
  ```
- **`bodylab_frontend` / `bodylab_helper` / `bodylab_nginx`**:
  - سرویس‌دهی عادی به کاربران (`gamco.clubiyo.ir`) و ربات‌های گوگل/بینگ + پاسخ `200` SPA به اسکنرهای `env-scanner/1.0` و `Infrawatch/1.0` روی پورت `80`.
- **`emqx`**:
  - آخرین لاگ مربوط به `2026-05-27T19:04:44+00:00` (خاموشی تمیز با `SIGTERM`).

---

## ۲. جمع‌بندی اولویت‌های بررسی لاگ برای مراحل بعدی

1. **بستن پورت `5432` (و در صورت عدم نیاز `8080`) از دسترسی عمومی** در `docker-compose.yml` (`127.0.0.1:5432:5432`) برای توقف کامل حملات ثبت‌شده در لاگ PostgreSQL.
2. **امن‌سازی SSH** (تغییر/بستن پورت `22` و محدود کردن به کلید یا نصب `fail2ban`) برای توقف رشد `btmp` (`153 MB`) و `auth.log` (`54 MB`).
3. **پاک‌سازی و محدودسازی `journald`** (`SystemMaxUse=200M` در `/etc/systemd/journald.conf`) برای آزاد کردن حدود `2 GB` فضا از دیسک `24 GB`.
4. **رفع خطای تکراری `systemd-networkd-wait-online`** و **تنظیم `default_server` مناسب روی پورت `80` Nginx**.
5. **تعیین تکلیف `emqx` و `emqx.gamco.ir`** (خاموش نگه داشتن دائمی و حذف VirtualHost/پورت‌ها یا راه‌اندازی مجدد).

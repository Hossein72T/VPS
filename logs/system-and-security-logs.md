# لاگ‌های سیستم، هسته و امنیت (`journald`, `auth.log`, `ufw.log`, `syslog`, `apt`)

زمان جمع‌آوری: `2026-12-03 11:45 UTC`

---

## ۱. حجم و وضعیت فایل‌های لاگ در `/var/log`

- مجموع حجم `/var/log`: **`2.8 GB`**
- حجم اشغال‌شده توسط `systemd-journald`: **`2.3 GB`** (فایل `/etc/systemd/journald.conf` بدون محدودیت `SystemMaxUse` است)
- بزرگ‌ترین فایل‌های `/var/log`:
  - `/var/log/btmp.1`: `153 MB` (لاگین‌های ناموفق تا ۳۰ نوامبر)
  - `/var/log/dmesg`: `55 MB` و `/var/log/dmesg.0`: `54 MB`
  - `/var/log/auth.log.1`: `36 MB` و `/var/log/auth.log`: `18 MB`
  - `/var/log/syslog.1`: `17 MB` و `/var/log/syslog`: `7.5 MB`
  - `/var/log/btmp`: `9.4 MB`
  - `/var/log/kern.log.1` / `ufw.log.1`: `8.8 MB` و `kern.log` / `ufw.log`: `5.6 MB`
  - `/var/log/letsencrypt/`: `7.3 MB` (صدها فایل چرخش‌یافته)

---

## ۲. لاگ خطاهای `journalctl -p err..emerg` (خلاصه و نمونه‌ها)

در ۲۰۰ خط آخر خطاهای سطح `err..emerg` در تاریخ‌های `Dec 01` تا `Dec 03` دو دسته خطا دیده می‌شود:
1. **`systemd-networkd-wait-online` Timeout** (تکرار در زمان اجرای تایمرهای شبکه/آپدیت):
   ```text
   Dec 02 03:44:36 racknerd-cd87f4 systemd-networkd-wait-online[1144420]: Timeout occurred while waiting for network connectivity.
   Dec 02 06:13:35 racknerd-cd87f4 systemd-networkd-wait-online[1205157]: Timeout occurred while waiting for network connectivity.
   Dec 02 16:34:59 racknerd-cd87f4 systemd-networkd-wait-online[1460084]: Timeout occurred while waiting for network connectivity.
   Dec 03 02:34:31 racknerd-cd87f4 systemd-networkd-wait-online[1712240]: Timeout occurred while waiting for network connectivity.
   Dec 03 06:28:35 racknerd-cd87f4 systemd-networkd-wait-online[1811076]: Timeout occurred while waiting for network connectivity.
   ```
   وضعیت سرویس:
   ```text
   × systemd-networkd-wait-online.service - Wait for Network to be Configured
      Loaded: loaded (/lib/systemd/system/systemd-networkd-wait-online.service; enabled; vendor preset: disabled)
      Active: failed (Result: exit-code) since Tue 2025-08-12 18:32:59 UTC; 1 year 3 months ago
   ```

2. **حملات و اسکن‌های روی `sshd`** (خطاهای `kex_exchange_identification`, `kex_protocol_error`, و `maximum authentication attempts exceeded`):
   ```text
   Dec 02 00:40:43 racknerd-cd87f4 sshd[1070609]: error: kex_exchange_identification: client sent invalid protocol identifier "GET / HTTP/1.1"
   Dec 02 21:12:31 racknerd-cd87f4 sshd[1577169]: error: kex_exchange_identification: client sent invalid protocol identifier "MGLNDD_23.94.48.223_22"
   Dec 03 00:20:26 racknerd-cd87f4 sshd[1656309]: error: kex_exchange_identification: client sent invalid protocol identifier "CONNECT api.ipinfo.io:443 HTTP/1.1"
   Dec 03 04:36:42 racknerd-cd87f4 sshd[1763857]: error: maximum authentication attempts exceeded for root from 176.193.112.155 port 38498 ssh2 [preauth]
   Dec 03 04:37:56 racknerd-cd87f4 sshd[1764418]: error: maximum authentication attempts exceeded for invalid user admin from 176.193.112.155 port 42268 ssh2 [preauth]
   Dec 03 04:39:00 racknerd-cd87f4 sshd[1764811]: error: maximum authentication attempts exceeded for invalid user ubuntu from 176.193.112.155 port 45286 ssh2 [preauth]
   Dec 03 04:41:48 racknerd-cd87f4 sshd[1766025]: error: maximum authentication attempts exceeded for invalid user oracle from 176.193.112.155 port 54328 ssh2 [preauth]
   ```

---

## ۳. لاگ احراز هویت (`/var/log/auth.log` — نمونه اخیر `Dec 03 11:42–11:45 UTC`)

به‌طور مداوم بات‌ها با پسوردهای تصادفی سعی در لاگین به `root` و نام‌های کاربری متداول (`test`, ...) دارند (در بازه ۳ دقیقه‌ای فوق از IPهای `199.245.176.51`, `183.91.11.36`, `203.113.105.99`, `91.187.212.130`, `193.46.255.86`, `193.47.62.153`):
```text
Dec  3 11:42:58 racknerd-cd87f4 sshd[1945619]: pam_unix(sshd:auth): authentication failure; logname= uid=0 euid=0 tty=ssh ruser= rhost=183.91.11.36  user=root
Dec  3 11:43:00 racknerd-cd87f4 sshd[1945619]: Failed password for root from 183.91.11.36 port 34828 ssh2
Dec  3 11:43:02 racknerd-cd87f4 sshd[1945617]: Failed password for root from 199.245.176.51 port 34154 ssh2
Dec  3 11:45:15 racknerd-cd87f4 sshd[1946599]: Invalid user test from 193.46.255.86 port 42746
Dec  3 11:45:36 racknerd-cd87f4 sshd[1946752]: Accepted password for root from 23.94.48.223 port 58852 ssh2
```
*(خط `Accepted password for root from 23.94.48.223` مربوط به نشست بررسی فعلی از طریق VPN خود سرور است.)*

---

## ۴. لاگ فایروال (`/var/log/ufw.log` و `/var/log/syslog`)

- UFW پورت‌اسکن‌های تصادفی اینترنتی روی `eth0` را با پیشوند `[UFW BLOCK]` مسدود و با نرخ محدود (`3/min`) لاگ می‌کند.
- بیشترین اسکن‌های مسدودشده در نمونه `11:26–11:46 UTC`:
  - اسکنرها از رنج `85.217.140.x` / `85.217.149.x` و `204.76.203.x` روی پورت‌های رندوم TCP
  - تلاش روی پورت `3306` (`195.230.103.245`)، پورت `5555` (`39.184.45.61`)، پورت `800` (`65.49.20.111`) و پورت `2052` (بسته‌های RST از `194.195.210.47`).
- در بررسی `dmesg` هیچ رخداد `OOM` / `Out of memory` ثبت نشده است.

---

## ۵. لاگ آپدیت‌های خودکار (`/var/log/unattended-upgrades/unattended-upgrades.log`)

سرویس `unattended-upgrades` بدون خطا و به‌صورت روزانه در ساعت ~`06:10–06:31 UTC` اجرا می‌شود:
```text
2026-12-01 06:09:49,176 INFO Packages that will be upgraded: ca-certificates libevent-core-2.1-7 libexpat1 libsasl2-2 libsasl2-modules libsasl2-modules-db rsync rsyslog
2026-12-01 06:12:27,027 INFO All upgrades installed
2026-12-02 06:13:48,051 INFO Packages that will be upgraded: git git-man jq libicu70 libjq1 libslang2
2026-12-02 06:15:07,722 INFO All upgrades installed
2026-12-03 06:28:51,494 INFO Packages that will be upgraded: libgpgme11 libnghttp2-14 libsasl2-2 libsasl2-modules libsasl2-modules-db libssl3 openssl rsyslog
2026-12-03 06:31:27,196 INFO All upgrades installed
```

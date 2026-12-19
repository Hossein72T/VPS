# مستندات معماری و سرویس‌های سرور VPS (`racknerd-cd87f4`)

این مخزن شامل نقشه کامل معماری، مشخصات فنی تک‌تک سرویس‌ها، تنظیمات شبکه و فایروال، و لاگ‌های سرور است.  
تمامی اطلاعات به‌صورت **کاملاً فقط‌خواندنی (Read-Only)** در تاریخ `2026-12-03` (`11:42–11:48 UTC`) جمع‌آوری شده‌اند و هیچ سرویسی تغییر یا ریستارت نشده است.

> [!NOTE]
> به دلیل میزبانی این پوشه روی GitHub (`origin: https://github.com/Hossein72T/VPS.git`)، رمزهای عبور، کلیدهای خصوصی (`privateKey`, `JWT_SECRET_KEY`, `ADMIN_API_KEY`, `VAPID_PRIVATE_KEY`) و UUIDهای کامل کلاینت‌های VPN در مستندات **سانسور (Redact)** شده‌اند.

---

## ساختار پوشه‌ها و فایل‌ها

### فایل اصلی معماری
- [`ARCHITECTURE.md`](./ARCHITECTURE.md) — نمای کلی سرور، مشخصات سخت‌افزاری، دیاگرام معماری و ارتباط بین سرویس‌ها، نقشه پورت‌ها، خلاصه دیسک/رم و نکات بحرانی امنیتی و عملیاتی.

### مستندات تفکیک‌شده سرویس‌ها (`services/`)
1. [`services/01-vpn-xui-xray.md`](./services/01-vpn-xui-xray.md) — پنل `x-ui` و هسته `Xray 26.11.9` (Inboundها، کلاینت‌ها و مصرف ترافیک، تنظیمات TLS/Reality، فایل سرویس systemd و قوانین Routing).
2. [`services/02-nginx-and-ssl.md`](./services/02-nginx-and-ssl.md) — وب‌سرور میزبان `Nginx`، دامنه‌ها (`clubiyo.ir`, `ht.gamco.ir`, `emqx.gamco.ir`)، گواهی‌های SSL (Certbot, acme.sh, گواهی self-signed کلابیو).
3. [`services/03-bodylab-docker-stack.md`](./services/03-bodylab-docker-stack.md) — استک داکر **BodyLab / Clubiyo** در مسیر `/opt/bodylab` (۶ کانتینر فعال، شبکه `bodylab_bodylab-net`، والیوم‌ها، کانفیگ داخلی Nginx و متغیرهای محیطی).
4. [`services/04-emqx-mqtt-stopped.md`](./services/04-emqx-mqtt-stopped.md) — وضعیت کانتینر متوقف‌شده `emqx` (`emqx/emqx:latest`) و رول‌های مرتبط در Nginx و UFW.
5. [`services/05-ssh-and-access.md`](./services/05-ssh-and-access.md) — سرویس `sshd` (پورت‌های `22` و `1372`)، کلید CI/CD در `authorized_keys`، کاربران و لاگین‌های اخیر.
6. [`services/06-firewall-and-network.md`](./services/06-firewall-and-network.md) — تنظیمات شبکه (`eth0`, `docker0`, `br-548c07aa3a3a`)، `sysctl` (BBR، غیرفعال‌بودن IPv6، `ip_forward`)، قوانین `UFW`، `iptables/nftables` و مسئله دور خوردن UFW توسط پورت‌های Docker.
7. [`services/07-system-cron-and-storage.md`](./services/07-system-cron-and-storage.md) — سیستم‌عامل، سخت‌افزار، پارتیشن‌بندی و Swap، سرویس‌ها و تایمرهای systemd، Snap و Cronjobها.

### مستندات لاگ‌ها (`logs/`)
- [`logs/ALL-LOGS.md`](./logs/ALL-LOGS.md) — فایل جامع و یکپارچه تمامی لاگ‌های سرور به همراه تحلیل و خلاصه خطاها.
- [`logs/system-and-security-logs.md`](./logs/system-and-security-logs.md) — لاگ‌های هسته سیستم، `journald`، `auth.log`، `ufw.log`، `syslog`، `unattended-upgrades` و سرویس خطادار `systemd-networkd-wait-online`.
- [`logs/vpn-xui-logs.md`](./logs/vpn-xui-logs.md) — لاگ‌های `x-ui` / `xray`.
- [`logs/nginx-and-ssl-logs.md`](./logs/nginx-and-ssl-logs.md) — لاگ‌های `nginx/error.log`، `nginx/access.log` و `letsencrypt`.
- [`logs/docker-containers-logs.md`](./logs/docker-containers-logs.md) — لاگ‌های هر ۷ کانتینر Docker.

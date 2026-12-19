# سرویس ۲: وب‌سرور میزبان (`Nginx`) و گواهی‌های `SSL/TLS`

---

## ۱. مشخصات کلی Nginx میزبان

| ویژگی | مقدار |
|---|---|
| **سرویس systemd** | `nginx.service` (وضعیت: `active (running)`) |
| **پروسه‌ها** | Master PID `3001840` (`root`, از `Nov 21`), Worker PID `3783212` (`www-data`, از `Nov 22`) |
| **فایل تنظیمات اصلی** | `/etc/nginx/nginx.conf` |
| **VirtualHostهای فعال (`/etc/nginx/sites-enabled/`)** | `clubiyo.ir`, `emqx-dashboard`, `ht.gamco.ir` |
| **پورت‌های Listen** | `0.0.0.0:80` و `0.0.0.0:443` |
| **لاگ‌ها** | `/var/log/nginx/access.log` و `/var/log/nginx/error.log` |

### تنظیمات سراسری (`/etc/nginx/nginx.conf`)
- `user www-data;`
- `worker_processes auto;` | `worker_connections 768;`
- `sendfile on;`, `tcp_nopush on;`, `types_hash_max_size 2048;`
- `ssl_protocols TLSv1 TLSv1.1 TLSv1.2 TLSv1.3;` و `ssl_prefer_server_ciphers on;`
- `gzip on;`
- **نکته**: فایل `/etc/nginx/conf.d/` خالی است و فایل پیش‌فرض `/etc/nginx/sites-available/default` به `sites-enabled` لینک **نشده است**.

---

## ۲. VirtualHostهای فعال در Nginx میزبان

### الف) `clubiyo.ir` (`/etc/nginx/sites-available/clubiyo.ir`)
این کانفیگ تمام ترافیک وب پلتفرم BodyLab / Clubiyo را به Nginx داخلی داکر روی `http://127.0.0.1:8088` ارسال می‌کند.

- **Server Names**: `clubiyo.ir www.clubiyo.ir *.clubiyo.ir`
- **بلوک HTTP (`listen 80`)**:
  - ریدایرکت به HTTPS **ندارد**؛ مستقیم به `http://127.0.0.1:8088` پروکسی می‌کند (معمولاً برای کارکرد پشت Cloudflare Flexible/Full یا لود بدون TLS).
  - `client_max_body_size 25m;`
  - هدرهای WebSocket (`Upgrade`, `Connection "upgrade"`) و `X-Real-IP` / `X-Forwarded-For` / `X-Forwarded-Proto` ست شده‌اند.
  - **رفتار پیش‌فرض پورت 80**: چون `default` در `sites-enabled` وجود ندارد و `clubiyo.ir` از نظر الفبایی اولین فایل است، تمام درخواست‌های HTTP روی IP سرور (`http://23.94.48.223/...`) وارد این بلوک و نهایتاً به `bodylab_helper` هدایت می‌شوند.
- **بلوک HTTPS (`listen 443 ssl`)**:
  - `ssl_certificate /etc/ssl/clubiyo/clubiyo.crt;`
  - `ssl_certificate_key /etc/ssl/clubiyo/clubiyo.key;`
  - `ssl_protocols TLSv1.2 TLSv1.3;`
  - `proxy_pass http://127.0.0.1:8088;`

### ب) `ht.gamco.ir` (`/etc/nginx/sites-available/ht.gamco.ir`)
دامنه اصلی مربوط به پنل و ارتباطات `x-ui`:
- **HTTP (`listen 80`)**: ریدایرکت `301` به `https://$host$request_uri`
- **HTTPS (`listen 443 ssl default_server`)**:
  - این سرور `default_server` برای پورت `443` است (به همین دلیل اسکنرهای IP روی `:443` به `ht.gamco.ir` می‌خورند و در نبود `location /` به `/usr/share/nginx/html` هدایت و `404` می‌شوند).
  - گواهی: `/etc/letsencrypt/live/ht.gamco.ir/fullchain.pem`
  - **مسیر پروکسی پنل `x-ui`**:
    ```nginx
    location /OdLR/ {
        proxy_pass https://127.0.0.1:8443/OdLR/;
        proxy_ssl_verify off;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
    ```

### ج) `emqx-dashboard` (`/etc/nginx/sites-available/emqx-dashboard`)
- **Server Name**: `emqx.gamco.ir`
- **HTTP (`listen 80`)**: ریدایرکت `301` به HTTPS برای `emqx.gamco.ir` (سایر حالات `return 404`)
- **HTTPS (`listen 443 ssl`)**:
  - گواهی: `/etc/letsencrypt/live/emqx.gamco.ir/fullchain.pem`
  - پروکسی به `http://127.0.0.1:18083`
  - **وضعیت فعلی**: چون کانتینر `emqx` از ۶ ماه پیش متوقف (`Exited`) است، هر درخواستی به `emqx.gamco.ir` در `error.log` خطای `connect() failed (111)` به `127.0.0.1:18083` می‌دهد و `502 Bad Gateway` برمی‌گرداند.

---

## ۳. وضعیت گواهی‌های SSL/TLS و تمدید خودکار

### الف) Certbot (Snap `certbot 5.10.0`, rev `5940`)
- تایمر تمدید: `snap.certbot.renew.timer` (روشن و فعال، روزانه دو بار اجرا می‌شود).
- گواهی‌های ثبت‌شده:
  1. **`emqx.gamco.ir`**:
     - Identifiers: `emqx.gamco.ir`, `mqtt.gamco.ir`
     - Key Type: `ECDSA`
     - انقضا: `2027-01-27 02:29:33+00:00` (معتبر: ۵۴ روز باقی‌مانده)
     - Authenticator/Installer: `nginx`
  2. **`ht.gamco.ir`**:
     - Identifiers: `ht.gamco.ir`
     - Key Type: `ECDSA`
     - انقضا: `2027-02-20 12:58:26+00:00` (معتبر: ۷۹ روز باقی‌مانده)
     - Authenticator/Installer: `nginx`

### ب) `acme.sh` و گواهی `/root/cert.crt`
- نصب‌شده در `/root/.acme.sh/` با کران‌جاب روزانه کاربر `root`:
  `0 10 * * * "/root/.acme.sh"/acme.sh --cron --home "/root/.acme.sh" > /dev/null`
- فایل `/root/cert.crt` و `/root/private.key` مورد استفاده `x-ui` و `Xray` هستند:
  - Subject: `CN = ht.gamco.ir`
  - Issuer: `C = US, O = Let's Encrypt, CN = YE2`
  - اعتبار: `Nov 22 12:58:27 2026 GMT` تا `Feb 20 12:58:26 2027 GMT` (تاریخ صدور هم‌زمان با گواهی Certbot است).

### ج) گواهی Self-Signed کلابیو (`/etc/ssl/clubiyo/clubiyo.crt`)
- Subject & Issuer: `CN = clubiyo.ir` (Self-signed ۱۰ ساله)
- SAN: `DNS:clubiyo.ir, DNS:*.clubiyo.ir, DNS:www.clubiyo.ir`
- اعتبار: `Nov 6 07:35:57 2026 GMT` تا `Nov 3 07:35:57 2036 GMT`
- دلیل طراحی: دامنه‌های `clubiyo.ir` و `*.clubiyo.ir` پشت CDN کلادفلر (`Cloudflare`) قرار دارند (مطابق IPهای Cloudflare در لاگ `bodylab_frontend`) و از حالت SSL Full (غیر Strict) استفاده می‌کنند.

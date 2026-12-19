# لاگ‌های Nginx میزبان و Certbot (Let's Encrypt)

---

## ۱. لاگ سرویس `nginx.service` در `journalctl`

سرویس Nginx بدون کرش در حال کار است؛ آخرین رویدادها مربوط به ریلود/ریستارت‌های زمان تمدید یا تنظیم گواهی‌هاست:
```text
Oct 25 08:38:06 racknerd-cd87f4 systemd[1]: Stopped / Started A high performance web server and a reverse proxy server.
Oct 28 06:23:00 racknerd-cd87f4 systemd[1]: Stopped / Started A high performance web server and a reverse proxy server.
Nov 06 07:36:40 racknerd-cd87f4 systemd[1]: Reloaded A high performance web server and a reverse proxy server.
Nov 20 06:56:47 racknerd-cd87f4 systemd[1]: Stopped / Started A high performance web server and a reverse proxy server.
Nov 21 06:25:44 racknerd-cd87f4 systemd[1]: Stopped / Started A high performance web server and a reverse proxy server.
```

---

## ۲. لاگ خطای Nginx (`/var/log/nginx/error.log`)

در ۱۵۰ خط آخر (`Dec 03 09:36` تا `11:11 UTC`) سه الگو دیده می‌شود:

1. **اسکن فایل‌های حساس توسط بات‌ها (به‌ویژه `85.155.14.35` و `93.123.109.214`)** روی `server: ht.gamco.ir` (پورت `443 default_server`):
   ```text
   2026/12/03 09:36:41 [error] 3783212#3783212: *276236 open() "/usr/share/nginx/html/.git-credentials" failed (2: No such file or directory), client: 85.155.14.35, server: ht.gamco.ir, request: "GET /.git-credentials HTTP/1.1", host: "23.94.48.223"
   2026/12/03 10:37:32 [error] 3783212#3783212: *276360 open() "/usr/share/nginx/html/docker-compose.yml" failed (2: No such file or directory), client: 93.123.109.214, server: ht.gamco.ir, request: "GET /docker-compose.yml HTTP/1.1", host: "23.94.48.223"
   2026/12/03 11:10:34 [error] 3783212#3783212: *277936 open() "/usr/share/nginx/html/webroot/.env" failed (2: No such file or directory), client: 85.155.14.35, server: ht.gamco.ir, request: "GET /webroot/.env HTTP/1.1", host: "23.94.48.223"
   ```
2. **خطای Upstream برای `emqx.gamco.ir`** (به دلیل خاموش بودن کانتینر `emqx`):
   ```text
   2026/12/03 11:01:41 [error] 3783212#3783212: *276600 connect() failed (111: Unknown error) while connecting to upstream, client: 172.64.200.116, server: emqx.gamco.ir, request: "GET /index.php?columns=id%2Cname&ctrl=frontentityselect&entity=list&join=none&offset=0&option=com_acym&perCalls=1&task=loadEntityFront HTTP/1.1", upstream: "http://127.0.0.1:18083/...", host: "emqx.gamco.ir"
   ```
3. **خطاهای `SSL_do_handshake() failed` (`bad key share`)**:
   ```text
   2026/12/03 10:52:43 [crit] 3783212#3783212: *276542 SSL_do_handshake() failed (SSL: error:0A00006C:SSL routines::bad key share) while SSL handshaking, client: 65.49.1.235, server: 0.0.0.0:443
   2026/12/03 11:11:27 [crit] 3783212#3783212: *278018 SSL_do_handshake() failed (SSL: error:0A00006C:SSL routines::bad key share) while SSL handshaking, client: 31.14.32.4, server: 0.0.0.0:443
   ```

---

## ۳. لاگ دسترسی Nginx (`/var/log/nginx/access.log`)

در ۱۰۰ خط آخر (`Dec 03 11:10–11:11 UTC`):
- اسکنر `85.155.14.35` با User-Agent `env-scanner/1.0` فایل‌های `.env*`, `config.json`, `swagger.json` را تست کرده است.
- روی پورت `443` پاسخ `404` (`162` بایت) یا `400` (`264` بایت) گرفته است.
- روی پورت `80` (با IP مستقیم، چون `clubiyo.ir` اولین VirtualHost پورت 80 است) به `bodylab_nginx` -> `bodylab_helper` رفته و Angular SPA صفحه `index.html` (`200 13292`) را برگردانده است:
  ```text
  85.155.14.35 - - [03/Dec/2026:11:10:00 +0000] "GET /llm/config.json HTTP/1.1" 200 13292 "-" "env-scanner/1.0"
  85.155.14.35 - - [03/Dec/2026:11:10:01 +0000] "GET /.env.openai HTTP/1.1" 200 13292 "-" "env-scanner/1.0"
  ```

---

## ۴. لاگ Certbot و Let's Encrypt

- سرویس `snap.certbot.renew.service` روزانه حدود ساعت‌های `04:18` و `13:50 UTC` بدون خطا اجرا می‌شود:
  ```text
  Dec 03 04:18:00 racknerd-cd87f4 systemd[1]: Starting Service for snap application certbot.renew...
  Dec 03 04:18:08 racknerd-cd87f4 systemd[1]: snap.certbot.renew.service: Deactivated successfully.
  Dec 03 04:18:08 racknerd-cd87f4 systemd[1]: Finished Service for snap application certbot.renew.
  ```
- پوشه `/var/log/letsencrypt/` شامل بیش از ۶۰۰ فایل لاگ چرخش‌یافته به حجم کل `7.3 MB` است.

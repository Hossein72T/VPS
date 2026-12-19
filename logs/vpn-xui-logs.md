# لاگ‌های سرویس VPN (`x-ui` و `Xray-core`)

منبع لاگ: `journalctl -u x-ui` (توجه: در `/usr/local/x-ui/bin/config.json` بخش `"log": null` است، بنابراین لاگ دسترسی Xray در فایل جداگانه نوشته نمی‌شود و خروجی سرویس `x-ui` در `journald` ثبت می‌گردد).

---

## ۱. رخدادهای مدیریتی و عملیاتی اخیر (`Dec 03 10:30–10:59 UTC`)

```text
Dec 03 10:30:48 racknerd-cd87f4 x-ui[3783205]: 2026/12/03 10:30:48 INFO - Hossein72T login success,Ip Address:217.218.224.26
Dec 03 10:30:48 racknerd-cd87f4 x-ui[3783205]: 2026/12/03 10:30:48 INFO - user 1 login success
Dec 03 10:58:50 racknerd-cd87f4 x-ui[3783205]: 2026/12/03 10:58:50 INFO - We got 9 members in client
Dec 03 10:58:50 racknerd-cd87f4 x-ui[3783205]: 2026/12/03 10:58:50 INFO - We got 1 members in client
Dec 03 10:58:50 racknerd-cd87f4 x-ui[3783205]: 2026/12/03 10:58:50 INFO - We got 1 members in client
Dec 03 10:58:50 racknerd-cd87f4 x-ui[3783205]: 2026/12/03 10:58:50 INFO - We got 4 members in client
Dec 03 10:58:50 racknerd-cd87f4 x-ui[3783205]: 2026/12/03 10:58:50 INFO - delete disabled client,index: 3
Dec 03 10:59:00 racknerd-cd87f4 x-ui[3783205]: 2026/12/03 10:59:00 INFO - CheckClients:enable 1 and disable 0 clients
Dec 03 10:59:00 racknerd-cd87f4 x-ui[3783205]: 2026/12/03 10:59:00 INFO - disabled 0 inbouds
Dec 03 10:59:10 racknerd-cd87f4 x-ui[3783205]: 2026/12/03 10:59:10 INFO - We got 9 members in client
Dec 03 10:59:10 racknerd-cd87f4 x-ui[3783205]: 2026/12/03 10:59:10 INFO - We got 1 members in client
Dec 03 10:59:10 racknerd-cd87f4 x-ui[3783205]: 2026/12/03 10:59:10 INFO - We got 1 members in client
Dec 03 10:59:10 racknerd-cd87f4 x-ui[3783205]: 2026/12/03 10:59:10 INFO - We got 4 members in client
```

- در ساعت `10:30:48 UTC` کاربر `Hossein72T` از IP `217.218.224.26` وارد پنل شده است.
- در ساعت `10:58:50 UTC` تغییرات کلاینت اعمال شده و پروسه `xray-linux-amd64` (PID `1926678`) در ساعت `10:59 UTC` با کانفیگ جدید بالا آمده است.

---

## ۲. خطاهای اسکن و Handshake روی پورت پنل (`8443`)

بخش عمده لاگ‌های `x-ui` مربوط به اسکنرهای اینترنتی روی پورت عمومی `8443` است:

- **اسکنر `85.155.14.35`** در ساعت‌های `09:35` و `11:09–11:10 UTC` (ده‌ها اتصال هم‌زمان TLS نیمه‌کاره):
  ```text
  2026/12/03 09:35:11 http: TLS handshake error from 85.155.14.35:46354: read tcp 23.94.48.223:8443->85.155.14.35:46354: use of closed network connection
  ...
  2026/12/03 11:10:33 http: TLS handshake error from 85.155.14.35:55132: read tcp 23.94.48.223:8443->85.155.14.35:55132: use of closed network connection
  ```
- **اسکنرهای دیگر (`66.132.172.40`, `207.154.204.0`, `65.49.1.232`)**:
  ```text
  2026/12/03 09:49:28 http: TLS handshake error from 66.132.172.40:33040: EOF
  2026/12/03 10:02:21 http: TLS handshake error from 207.154.204.0:53018: tls: first record does not look like a TLS handshake
  2026/12/03 10:52:11 http: TLS handshake error from 65.49.1.232:29006: tls: client offered only unsupported versions: []
  2026/12/03 10:52:20 http: TLS handshake error from 65.49.1.232:20470: tls: no cipher suite supported by both client and server
  ```

> [!TIP]
> از آن‌جا که پنل از طریق `https://ht.gamco.ir/OdLR/` نیز پشت Nginx در دسترس است، در صورت نیاز در مراحل بعد می‌توان پورت `8443` را در UFW بست تا پنل فقط از طریق Nginx یا تونل SSH باز باشد (فعلاً بدون تغییر است).

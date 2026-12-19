# لاگ‌های سرویس Docker و تمامی کانتینرها

---

## ۱. لاگ سرویس `docker.service` (`journalctl -u docker`)

آخرین رویدادهای مهم در `dockerd` مربوط به `Nov 06` (زمان دیپلوی و pull ایمیج‌های `bodylab` از `docker.io` و `ghcr.io/gamco1395/*` و اتصال به شبکه `bodylab_bodylab-net`) است و پس از آن خطایی گزارش نشده است.

---

## ۲. لاگ کانتینر `bodylab_postgres` (وضعیت: بسیار مهم امنیتی)

در ۱۵۰ خط آخر (`2026-12-02` تا `2026-12-03 11:05 UTC`)، حملات مستقیم و مکرر روی پورت باز `5432` برای ورود به دیتابیس ثبت شده است:
```text
2026-12-02 11:27:37.903 UTC [1602848] FATAL:  password authentication failed for user "root"
2026-12-02 11:27:37.903 UTC [1602848] DETAIL:  Role "root" does not exist.
	Connection matched file "/var/lib/postgresql/data/pg_hba.conf" line 128: "host all all all scram-sha-256"
2026-12-02 11:27:48.994 UTC [1602877] FATAL:  password authentication failed for user "username"
2026-12-02 11:27:50.089 UTC [1602878] FATAL:  password authentication failed for user "pgadmin"
2026-12-02 20:04:04.420 UTC [1624903] FATAL:  password authentication failed for user "postgres"
2026-12-03 04:04:08.808 UTC [1645300] FATAL:  password authentication failed for user "postgres"
2026-12-03 11:03:03.516 UTC [1663137] FATAL:  unsupported frontend protocol 0.0: server supports 3.0 to 3.0
2026-12-03 11:05:53.995 UTC [1663260] LOG:  invalid length of startup packet
```
> [!WARNING]
> این لاگ‌ها نشان می‌دهد پورت `5432` از بیرون اینترنت در دسترس است و به‌صورت روزانه توسط اسکنرها و بات‌های پسورد-کرک هدف قرار می‌گیرد.

---

## ۳. لاگ کانتینر `bodylab_backend` (.NET 10 + EF Core)

- کوئری‌های نرمال Entity Framework Core روی جداول `"Gyms"`, `"RefreshTokens"`, `"Users"`, `"UserRoles"` با زمان پاسخ‌دهی `2ms` تا `328ms` در حال اجرا هستند.
- دو هشدار عملکردی EF Core نیز در لاگ وجود دارد:
  ```text
  warn: Microsoft.EntityFrameworkCore.Query[20504]
        Compiling a query which loads related collections for more than one collection navigation, either via 'Include' or through projection, but no 'QuerySplittingBehavior' has been configured. By default, Entity Framework will use 'QuerySplittingBehavior.SingleQuery', which can potentially result in slow query performance.
  ```

---

## ۴. لاگ کانتینرهای `bodylab_nginx`, `bodylab_frontend` و `bodylab_helper`

- **`bodylab_frontend`**: ترافیک واقعی کاربران و خزنده‌های موتور جستجو (`Googlebot`, `bingbot`, `Reflectionbot`) برای ساب‌دامین‌هایی مانند `gamco.clubiyo.ir` از پشت Cloudflare (`X-Forwarded-For` شامل IP کاربر و نودهای Cloudflare). نمونه آخرین بازدید واقعی کاربر: `03/Dec/2026:10:50:59` از IP `217.218.224.26` روی `https://gamco.clubiyo.ir/?demo=1`.
- **`bodylab_nginx` و `bodylab_helper`**: در ساعت `11:09–11:10 UTC` امروز، ده‌ها درخواست اسکنر `env-scanner/1.0` از IP `85.155.14.35` (پروکسی‌شده از `172.18.0.1`) ثبت شده که به SPA (`200 13292`) پاسخ داده‌اند. در ساعت `11:44 UTC` نیز پروب‌های `Infrawatch/1.0` روی `/`, `/mcp`, `/sse` (`200 4598`) و `/api/mcp` (`404`) ثبت شده است.

---

## ۵. لاگ کانتینر `bodylab_redis`

از زمان استارت (`06 Nov 2026 07:40:34`) بدون خطا در حال اجراست؛ تنها یک هشدار کرنل در زمان شروع دارد:
```text
1:C 06 Nov 2026 07:40:34.594 # WARNING Memory overcommit must be enabled! Without it, a background save or replication may fail under low memory condition...
1:M 06 Nov 2026 07:40:34.621 * Running mode=standalone, port=6379.
1:M 06 Nov 2026 07:40:34.629 * Ready to accept connections tcp
```

---

## ۶. لاگ کانتینر متوقف‌شده `emqx`

آخرین لاگ‌ها مربوط به `2026-05-27` پیش از توقف سرویس:
```text
2026-05-27T19:02:59.405318+00:00 [warning] msg: alarm_is_activated, message: <<"VM is overloaded on node: 'emqx@172.17.0.2': 17">>, name: runq_overload
2026-05-27T19:03:12.408061+00:00 [warning] msg: alarm_is_deactivated, name: runq_overload
2026-05-27T19:04:42+00:00 received_terminate_signal, shutting down now.
2026-05-27T19:04:42.235935+00:00 [critical] msg: received_terminate_signal
Stop listener http:dashboard on :18083 successfully.
Listener tcp:default on 0.0.0.0:1883 stopped.
Listener ssl:default on 0.0.0.0:8883 stopped.
Listener ws:default on 0.0.0.0:8083 stopped.
Listener wss:default on 0.0.0.0:8084 stopped.
```

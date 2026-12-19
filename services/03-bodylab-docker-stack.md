# سرویس ۳: استک داکر پلتفرم BodyLab / Clubiyo (`/opt/bodylab`)

پلتفرم اصلی وب و باشگاه‌داری **BodyLab / Clubiyo** با Docker Compose در مسیر `/opt/bodylab` مستقر شده است و شامل ۶ کانتینر فعال روی یک شبکه Bridge اختصاصی است.

---

## ۱. ساختار فایل‌ها در `/opt/bodylab`

```text
/opt/bodylab/
├── .env                     # متغیرهای محیطی Production (تاریخ تغییر: Nov 6 07:42)
├── docker-compose.yml       # تعریف ۶ سرویس، ۲ والیوم و ۱ شبکه (تاریخ تغییر: Nov 9 19:21)
├── nginx/
│   ├── nginx.conf           # تنظیمات Nginx داخلی استک (6955 بایت)
│   └── certs/               # پوشه خالی
└── scripts/
    ├── full_seed.sql        # اسکریپت Seed دیتابیس (72.5 KB)
    └── seed_gamco.sql       # اسکریپت Seed باشگاه Gamco (96.1 KB)
```

---

## ۲. شبکه و والیوم‌های داکر

- **شبکه (`bodylab_bodylab-net`)**:
  - Driver: `bridge` | Interface میزبان: `br-548c07aa3a3a` (`172.18.0.1/16`)
  - آدرس‌دهی کانتینرها:
    - `bodylab_postgres`: `172.18.0.2`
    - `bodylab_redis`: `172.18.0.3`
    - `bodylab_backend`: `172.18.0.4`
    - `bodylab_frontend`: `172.18.0.5`
    - `bodylab_helper`: `172.18.0.6`
    - `bodylab_nginx`: `172.18.0.7`
- **والیوم‌های دائمی**:
  - `bodylab_postgres_data` -> `/var/lib/postgresql/data` در کانتینر Postgres
  - `bodylab_uploads_data` -> `/opt/services/sites/bodylab/uploads` در کانتینر Backend
  - والیوم بی‌نام متصل به `bodylab_redis` -> `/data`

---

## ۳. جزئیات کانتینرهای فعال (۶ کانتینر)

### ۱) `bodylab_postgres` — دیتابیس PostgreSQL 17
- **ایمیج**: `postgres:17-alpine` (`PostgreSQL 17.11`)
- **وضعیت**: `Up 3 weeks (healthy)` | **Restart Policy**: `unless-stopped`
- **پورت Host**: **`0.0.0.0:5432 -> 5432/tcp`** *(ریسک امنیتی: به صورت مستقیم روی اینترنت باز است و هدف Brute-force قرار دارد)*
- **دیتابیس و کاربر**: `POSTGRES_DB=BodyLabDB`, `POSTGRES_USER=bodylab`, `POSTGRES_PASSWORD=***REDACTED***`
- **Healthcheck**: `pg_isready -U bodylab -d BodyLabDB` هر 10 ثانیه (وضعیت: `healthy`)

### ۲) `bodylab_redis` — کش و نشست Redis 7
- **ایمیج**: `redis:7-alpine` (`Redis 7.4.12`)
- **وضعیت**: `Up 3 weeks (healthy)` | **Restart Policy**: `unless-stopped`
- **پورت Host**: اکسپوز نشده (فقط داخلی روی `6379/tcp` در `bodylab_bodylab-net`)
- **Healthcheck**: `redis-cli ping` هر 10 ثانیه (`PONG`)
- **نکته لاگ استارتاپ**: هشدار `vm.overcommit_memory` به دلیل تنظیم نبودن روی کرنل میزبان در استارتاپ لاگ شده است.

### ۳) `bodylab_backend` — هسته API (.NET 10)
- **ایمیج**: `ghcr.io/gamco1395/bodylab-backend:latest` (`.NET 10.0.14`, اجرای `dotnet BodyLab.API.dll`)
- **وضعیت**: `Up 3 weeks (healthy)` | **Restart Policy**: `unless-stopped`
- **پورت Host**: **`0.0.0.0:8080 -> 8080/tcp`** *(مستقیماً روی اینترنت هم باز است)*
- **Healthcheck**: `curl -f http://localhost:8080/health || exit 1` (هر 15 ثانیه، خروجی `Healthy`)
- **نکته پروسه**: یک پروسه `[curl] <defunct>` از `Nov 22` زیر مجموعه آن دیده می‌شود (به‌خاطر نبود `init` در کانتینر هنگام تایم‌اوت healthcheck).
- **متغیرهای محیطی کلیدی**:
  - `ASPNETCORE_ENVIRONMENT=Production`, `ASPNETCORE_URLS=http://+:8080`
  - `ConnectionStrings__DefaultConnection`: اتصال به `Host=postgres;Port=5432;Database=BodyLabDB;Username=bodylab;Password=***REDACTED***`
  - `JWT__Issuer=BodyLabAPI`, `JWT__Audience=BodyLabClient`, `JWT__ExpiryInMinutes=60`, `JWT__SecretKey=***REDACTED***`
  - `AdminApiKey=***REDACTED***`
  - `Vapid__Subject=mailto:admin@clubiyo.ir`, `Vapid__PublicKey` و `Vapid__PrivateKey` (`***REDACTED***`) برای Web Push Notifications.

### ۴) `bodylab_frontend` — اپلیکیشن PWA باشگاه‌ها (Angular 20)
- **ایمیج**: `ghcr.io/gamco1395/bodylab-frontend:latest` (`nginx:1.31.8` alpine)
- **وضعیت**: `Up 3 weeks` | **Restart Policy**: `unless-stopped`
- **پورت**: داخلی `80/tcp` (بدون پورت مستقیم روی هاست)
- **کاربرد**: رابط کاربری اختصاصی برای هر باشگاه بر اساس ساب‌دامین (مثلاً `gamco.clubiyo.ir`).

### ۵) `bodylab_helper` — لندینگ و پنل مدیریت باشگاه‌ها (Angular)
- **ایمیج**: `ghcr.io/gamco1395/bodylab-helper:latest` (`nginx:1.31.8` alpine)
- **وضعیت**: `Up 3 weeks` | **Restart Policy**: `unless-stopped`
- **پورت**: داخلی `80/tcp` (بدون پورت مستقیم روی هاست)
- **کاربرد**: پرتال معرفی و پنل مدیریت روی دامنه اصلی `clubiyo.ir`.

### ۶) `bodylab_nginx` — Reverse Proxy داخلی استک
- **ایمیج**: `nginx:alpine` (`1.31.8`)
- **وضعیت**: `Up 3 weeks` | **Restart Policy**: `unless-stopped`
- **پورت Host**: **`127.0.0.1:8088 -> 80/tcp`** (فقط روی Loopback اکسپوز شده و ترافیک را از Nginx میزبان می‌گیرد).
- **قوانین Routing در `/opt/bodylab/nginx/nginx.conf`**:
  1. **دامنه اصلی** (`clubiyo.ir`, `www.clubiyo.ir`, `body-lab.ir`, `bodylab.ir`, `localhost`, `127.0.0.1`):
     - `/robots.txt` -> `http://helper/robots.txt` (کش 1 روزه)
     - `/sitemap.xml` -> `http://backend/api/sitemap` (کش 3 ساعته)
     - `/api/` -> `http://backend` (`proxy_read_timeout 120s`, `client_max_body_size 10m`)
     - `/uploads/` -> `http://backend` (کش 30 روزه)
     - فایل‌های استاتیک (`.css`, `.js`, `.woff2`, تصاویر، ...) -> `http://helper` (کش 1 ساله)
     - `/` -> `http://helper`
  2. **ساب‌دامین‌های باشگاه‌ها** (`*.clubiyo.ir`, `*.body-lab.ir`, `*.bodylab.ir`, `*.localhost` با regex):
     - `/robots.txt` -> `http://frontend/robots.txt`
     - `/api/` -> `http://backend`
     - `/uploads/` -> `http://backend`
     - فایل‌های استاتیک (شامل `.webmanifest`) -> `http://frontend`
     - `/` -> `http://frontend`
  - **هدرهای امنیتی مشترک**: `X-Content-Type-Options: nosniff`, `Content-Security-Policy: frame-ancestors ...`, `X-XSS-Protection`, `Referrer-Policy`, و فشرده‌سازی `gzip` با سطح `6`.

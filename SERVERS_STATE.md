# وضعیت و قوانین سرورها (VPS State)

> **تاریخ آخرین بررسی:** 2026-12-29 (1405-10-08) — حدود ساعت 13:45 به وقت تهران  
> **قانون طلایی / حیاتی:**
> **هیچ تغییری که باعث از دسترس خارج شدن، خاموش شدن یا ریستارت ناخواسته سرویس‌های فعال روی این دو سرور شود مجاز نیست.**
> - روی **آروان (`37.152.181.118`)**: سایت `clubiyo.ir`، سرویس‌های `bodylab_*` و `emqx` در حال سرویس‌دهی زنده هستند.
> - روی **خارجی (`23.94.48.223`)**: کانتینر `3x-ui` (V2Ray/Xray) در حال سرویس‌دهی زنده است.
> - قبل از هرگونه تغییر روی هر سرور، وضعیت سرویس‌ها را بررسی کنید، فقط تغییر مورد تایید کاربر را انجام دهید و نتیجه را در [`CHANGES_LOG.md`](./CHANGES_LOG.md) ثبت کنید.

---

## ۱. اطلاعات اتصال (SSH)

| سرور | IP | پورت SSH | یوزر | پسورد | روش اتصال |
| --- | --- | --- | --- | --- | --- |
| **آروان (ایران)** | `37.152.181.118` | `22` | `root` | `@Yaser0247` | مستقیم |
| **خارجی (RackNerd)** | `23.94.48.223` | `1372` (و `22`) | `root` | `@Yaser0247` | از طریق پروکسی محلی `http://127.0.0.1:10809` (اتصال مستقیم TCP باز است ولی در SSH handshake قطع می‌شود) |

### اطلاعات تکمیلی از `.env.local` (سرور خارجی)
- `VPS_HTTP_PROXY`: `http://127.0.0.1:10809`
- `XUI_PANEL_URL`: `https://v2.gamco.ir:2096/X9vK/`
- `XUI_CONTAINER`: `3x-ui`
- `XUI_DB_PATH`: `/opt/3x-ui/db/x-ui.db`

> ⚠️ **هشدار امنیتی:** این فایل حاوی پسورد به صورت متنی است؛ از پوش کردن آن روی مخزن عمومی GitHub خودداری کنید.

---

## ۲. سرور آروان — `clubiyo` (`37.152.181.118`)

- **سیستم‌عامل:** Ubuntu 26.04.1 LTS (Kernel `7.0.0-30-generic`)
- **آپتایم (زمان بررسی):** 19 روز و 11 ساعت | Load: `0.64, 0.62, 0.60`
- **منابع:**
  - CPU: `1 core`
  - RAM: `831Mi / 1.9Gi` استفاده شده (`1.1Gi` در دسترس) | Swap: `483Mi / 2.0Gi`
  - دیسک (`/`): `11G / 23G` (۴۸٪ پر، `12G` آزاد)

### کانتینرهای Docker (سرویس‌های اصلی — دست نخورد!)
| نام کانتینر | ایمیج | وضعیت | پورت‌ها | مصرف RAM تقریبی |
| --- | --- | --- | --- | --- |
| `bodylab_backend` | `ghcr.io/gamco1395/bodylab-backend:latest` | Up 20h (healthy) | `8080/tcp` (داخلی) | ~167 MiB |
| `bodylab_frontend` | `ghcr.io/gamco1395/bodylab-frontend:latest` | Up 20h | `80/tcp` (داخلی) | ~2.8 MiB |
| `bodylab_helper` | `ghcr.io/gamco1395/bodylab-helper:latest` | Up 20h | `80/tcp` (داخلی) | ~2.9 MiB |
| `bodylab_nginx` | `nginx:alpine` | Up 20h | `127.0.0.1:8088->80/tcp` | ~4.9 MiB |
| `bodylab_umami` | `ghcr.io/umami-software/umami:postgresql-latest` | Up 3d (healthy) | `3000/tcp` (داخلی) | ~132 MiB |
| `bodylab_emqx` | `emqx/emqx:5.8.6` | Up 4d (healthy) | `1883`, `8883` (عمومی) و `127.0.0.1:8083`, `127.0.0.1:18083` | ~58 MiB |
| `bodylab_postgres` | `postgres:17-alpine` | Up 10d (healthy) | `5432/tcp` (داخلی) | ~39 MiB |
| `bodylab_redis` | `redis:7-alpine` | Up 2w (healthy) | `6379/tcp` (داخلی) | ~7.9 MiB |
| `bodylab_umami_db_init` | `postgres:17-alpine` | Exited (0) | — | — |

### وب‌سرور و SSL (Nginx)
- `clubiyo.ir`, `www.clubiyo.ir`, `*.clubiyo.ir` → پروکسی به `http://127.0.0.1:8088`
- `emqx.clubiyo.ir` → پروکسی به `/mqtt` (`http://127.0.0.1:8083/mqtt`) و داشبورد (`http://127.0.0.1:18083`)
- گواهی SSL: `/etc/ssl/clubiyo/clubiyo.crt`

### فایروال (UFW) و یادداشت‌ها
- UFW فعال: `OpenSSH`, `Nginx Full`, `1883/tcp` (EMQX MQTT TCP), `8883/tcp` (EMQX MQTT TLS), `38443/tcp` (Personal Xray Reality).
- **CDN سایت `clubiyo.ir`:** پشت **ArvanCloud CDN** (`185.143.233.235` / `185.143.234.235`) قرار دارد.
- **سرویس مستقل `xray-personal.service` (اضافه‌شده در 2026-12-29):** رله شخصی `Hossein72T` روی پورت `38443/tcp` (`VLESS + REALITY`, کاربر `nobody`, `MemoryMax=128M`, مصرف ~`11.7 MiB`) که بدون لمس Nginx/`clubiyo.ir` به IP تمیز کلودفلر (`162.159.135.42:8443` / `162.159.136.42:8443`) وصل می‌شود. جزئیات و لینک‌ها در [`TUNNEL_ARCHITECTURE_AND_GUIDE.md`](./TUNNEL_ARCHITECTURE_AND_GUIDE.md).
- **بکاپ وضعیت:** [`backups/2026-12-29/`](./backups/2026-12-29/)
- **DNS کلودفلر از آروان:** `v2.gamco.ir` روی DNS پیش‌فرض آروان به IPهای مسدود `188.114.99.0` / `188.114.98.0` resolve می‌شود (در رله از IPهای تمیز کلودفلر استفاده شده است).
- تنها unit در وضعیت failed: `cloud-init-hotplugd.service` (بی‌خطر).
- تلاش‌های بروت‌فورس روی پورت `22` در `journalctl` مشاهده شده (`fail2ban` نصب نیست).

---

## ۳. سرور خارجی — `racknerd-cd87f4` (`23.94.48.223`)

- **سیستم‌عامل:** Ubuntu 22.04.5 LTS (Kernel `5.15.0-204-generic`)
- **آپتایم (زمان بررسی):** 25 روز و 17 ساعت | Load: `0.02, 0.08, 0.08`
- **منابع:**
  - CPU: `1 core`
  - RAM: `346Mi / 957Mi` استفاده شده (`458Mi` در دسترس) | Swap: `221Mi / 3.0Gi`
  - دیسک (`/`): `14G / 24G` (۵۹٪ پر، `9.3G` آزاد)

### کانتینرهای Docker
| نام کانتینر | ایمیج | وضعیت فعلی | پورت‌ها | توضیح |
| --- | --- | --- | --- | --- |
| `3x-ui` | `ghcr.io/mhsanaei/3x-ui:latest` | **Up 25 hours** | `2052`, `2053`, `2082`, `2083`, `2087`, `2096`, `8443`, `8880` | **سرویس اصلی V2Ray/Xray — دست نخورد!** |
| `bodylab_redis` | `redis:7-alpine` | Up 2 weeks (healthy) | `6379/tcp` (داخلی) | باقی‌مانده از قبل از انتقال به آروان |
| `bodylab_frontend` | `ghcr.io/gamco1395/bodylab-frontend:latest` | Created | — | باقی‌مانده (غیرفعال) |
| `bodylab_helper` | `ghcr.io/gamco1395/bodylab-helper:latest` | Created | — | باقی‌مانده (غیرفعال) |
| `bodylab_backend` | `ghcr.io/gamco1395/bodylab-backend:latest` | Created | — | باقی‌مانده (غیرفعال) |
| `bodylab_nginx` | `nginx:alpine` | Created | — | باقی‌مانده (غیرفعال) |
| `emqx` | `emqx/emqx:latest` | Exited (0) 7 months ago | — | متوقف از ۷ ماه پیش |

> **نکته:** کانتینر `bodylab_postgres` که در حلقه `Restarting (1)` بود در تاریخ 2026-12-29 حذف شد (جزئیات در `CHANGES_LOG.md`).

### مسیرها و سرویس‌های مهم
- دایرکتوری 3x-ui: `/opt/3x-ui` (شامل `docker-compose.yml`, `db/`, `cert/`, `acme/`)
- پردازه‌های فعال: `/app/x-ui` و `bin/xray-linux-amd64 -c bin/config.json`
- وب‌سرور Nginx فعال: سایت‌های `v2.gamco.ir` و `emqx-dashboard`
- گواهی‌های Certbot معتبر:
  - `emqx.gamco.ir` (اعتبار تا `2027-03-28`)
  - `ht.gamco.ir` (اعتبار تا `2027-02-20`)
- کرون‌جاب: تمدید `acme.sh` هر روز ساعت `10:00`

### فایروال (UFW) و یادداشت‌ها
- UFW فعال: پورت‌های `22`, `1372`, `2222`, `80`, `443`, `2052`, `2053`, `2083`, `2087`, `2096`, `8443`, `8880`, `1883`, `8883` باز هستند (`18083` DENY).
- `sshd` روی هر دو پورت `22` و `1372` گوش می‌دهد.
- تنها unit در وضعیت failed: `systemd-networkd-wait-online.service` (بی‌خطر).
- تلاش‌های بروت‌فورس روی SSH در `journalctl` مشاهده شده است.

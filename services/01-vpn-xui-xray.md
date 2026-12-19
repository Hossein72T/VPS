# سرویس ۱: VPN و پنل مدیریت (`x-ui` + `Xray-core`)

> [!CAUTION]
> **سرویس حیاتی**: دسترسی فعلی VPN و ارتباط با سرور به این سرویس وابسته است. هیچ تغییر یا ریستارتی بدون برنامه‌ریزی دقیق نباید روی `x-ui.service` یا پورت‌های `2053`, `2052`, `2083`, `8880`, `8443` انجام شود.

---

## ۱. مشخصات کلی سرویس و پروسه‌ها

| ویژگی | مقدار |
|---|---|
| **سرویس systemd** | `x-ui.service` (وضعیت: `active (running)`) |
| **مسیر فایل سرویس** | `/etc/systemd/system/x-ui.service` |
| **مسیر باینری پنل** | `/usr/local/x-ui/x-ui` (ساخته شده در `Jul 17 2023`, حجم `24.6 MB`) |
| **مسیر هسته Xray** | `/usr/local/x-ui/bin/xray-linux-amd64` (حجم `35.4 MB`, مالک `root:root`) |
| **نسخه Xray** | `Xray 26.11.9 (Xray, Penetrates Everything.) 676eaf6 (go1.27.3 linux/amd64)` |
| **فایل کانفیگ تولیدشده Xray** | `/usr/local/x-ui/bin/config.json` |
| **فایل دیتابیس پنل** | `/etc/x-ui/x-ui.db` (SQLite، حجم `40 KB`) |
| **فایل‌های Geo** | `/usr/local/x-ui/bin/geoip.dat` (`2.95 MB`), `/usr/local/x-ui/bin/geosite.dat` (`7.76 MB`) |
| **پروسه‌های فعال** | `x-ui` (PID `3783205` از `Nov 22`) و فرزند آن `xray-linux-amd64 -c bin/config.json` (PID `1926678` از `10:59 UTC`) |
| **مصرف منابع (در لحظه بررسی)** | `x-ui`: ~`22 MB RSS` (`2.2% MEM`) — `xray`: ~`56 MB RSS` (`5.7% MEM`) |

### فایل یونیت Systemd (`/etc/systemd/system/x-ui.service`)
```ini
[Unit]
Description=x-ui Service
After=network.target
Wants=network.target

[Service]
Type=simple
WorkingDirectory=/usr/local/x-ui/
ExecStart=/usr/local/x-ui/x-ui
Restart=on-failure
RestartSec=30s
RestartPreventExitStatus=23
LimitNPROC=10000
LimitNOFILE=1000000

[Install]
WantedBy=multi-user.target
```

---

## ۲. تنظیمات پنل مدیریت (`settings` و `users` در `x-ui.db`)

- **کاربر پنل**: `id=1`, `username=Hossein72T`, `password=***REDACTED***`
- **پورت وب پنل**: `8443` (`webListen=""` یعنی روی همه اینترفیس‌ها `*:8443`)
- **مسیر پایه (Base Path)**: `/OdLR/`
- **گواهی TLS پنل**:
  - `webCertFile`: `/root/cert.crt` (گواهی Let's Encrypt برای `ht.gamco.ir` معتبر از `Nov 22 2026` تا `Feb 20 2027`)
  - `webKeyFile`: `/root/private.key`
- **Secret کلید نشست پنل**: `***REDACTED***`
- **ربات تلگرام (`tgBotEnable`)**: `false`
- **منطقه زمانی پنل (`timeLocation`)**: `Asia/Shanghai`
- **نسخه ثبت‌شده Xray**: `v26.11.9`
- **نحوه دسترسی جایگزین**: علاوه بر پورت مستقیم `:8443/OdLR/`، Nginx میزبان نیز مسیر `https://ht.gamco.ir/OdLR/` را روی پورت `443` به `https://127.0.0.1:8443/OdLR/` پروکسی می‌کند.

---

## ۳. Inboundها و ساختار Xray (`/usr/local/x-ui/bin/config.json`)

### الف) پورت API داخلی
- **Tag**: `api`
- **Listen**: `127.0.0.1:62789`
- **Protocol**: `dokodemo-door`
- **سرویس‌های فعال API**: `HandlerService`, `LoggerService`, `StatsService`

### ب) Inbound 1 — `TLSvpn` (پورت `2053`)
- **پروتکل**: `vless` | **Tag**: `inbound-2053` | **وضعیت**: فعال
- **ترافیک کل ثبت‌شده در `inbounds`**:
  - آپلود (`up`): `36,084,546,275` بایت (~`33.61 GiB`)
  - دانلود (`down`): `340,015,118,687` بایت (~`316.66 GiB`)
- **Transport / Security**:
  - `network`: `ws` (WebSocket، مسیر `/`, `acceptProxyProtocol: false`)
  - `security`: `tls`
  - `serverName`: `ht.gamco.ir`
  - `minVersion`: `1.2`, `maxVersion`: `1.3`
  - `alpn`: `["h2", "http/1.1"]`
  - `certificates`: `/root/cert.crt`, `/root/private.key`, `ocspStapling: 36000`
- **Sniffing**: فعال (`http`, `tls`, `quic`)
- **کلاینت‌های فعال در `config.json` (۹ کلاینت)**:
  1. `hosseinTLS` (`id`: `c492c9d4-****-****-****-****3cf1f730849d`, `fingerprint`: `chrome`, محدودیت حجم: نامحدود)
  2. `FaezehTLS` (`id`: `ba210602-****-****-****-****44781be448ee`, نامحدود)
  3. `AliMah` (`id`: `bf3ef5fe-****-****-****-****a1629333ac0b`, محدودیت: `100 GiB`)
  4. `HomeTLS` (`id`: `4aaf3972-****-****-****-****3dae1b2bf8de`, نامحدود)
  5. `Ahmad` (`id`: `c88dd2c7-****-****-****-****5bc367a1b68a`, محدودیت: `100 GiB`)
  6. `Navid` (`id`: `26bd6101-****-****-****-****528b27cc928e`, محدودیت: `50 GiB`)
  7. `MohammadReza` (`id`: `9718db1c-****-****-****-****6bb29b52202c`, محدودیت: `50 GiB`)
  8. `Alikhan` (`id`: `dc60ff54-****-****-****-****1ccdc2c6ae6e`, محدودیت: `50 GiB`)
  9. `MSG` (`id`: `e3045791-****-****-****-****4aebc260ed4e`, محدودیت: `100 GiB`)

### ج) Inbound 2 — `noTLSvpn` (پورت `2052`)
- **پروتکل**: `vmess` | **Tag**: `inbound-2052` | **وضعیت**: فعال
- **ترافیک کل**: `up`: `24,427` بایت، `down`: `126,514` بایت
- **Transport / Security**: `ws` (مسیر `/`)، `security`: `none`
- **Sniffing**: فعال (`http`, `tls`, `quic`)
- **کلاینت فعال (۱ کلاینت)**:
  - `hosseinNoTLS` (`id`: `a105ca69-****-****-****-****cb1f5c901d84`, `alterId: 0`)

### د) Inbound 3 — `Reality` (پورت `8880`)
- **پروتکل**: `vless` | **Tag**: `inbound-8880` | **وضعیت**: فعال
- **ترافیک کل**: `up: 0`, `down: 0`
- **Transport / Security**:
  - `network`: `tcp` (`header.type: none`)
  - `security`: `reality`
  - `dest`: `telewebion.com:443`
  - `serverNames`: `["telewebion.com"]`
  - `publicKey`: `Z3ZGnAOdKkzJ07gR_7_0k9_iTTFP6paDOrqx1rN2LU4`
  - `privateKey`: `***REDACTED***`
  - `shortIds`: `["", "43", "5aa5", "dbc029", "90c3233f"]`
- **Sniffing**: فعال (`http`, `tls`, `quic`)
- **کلاینت فعال (۱ کلاینت)**:
  - `hosseinR` (`id`: `b60509dd-****-****-****-****5e8e9757ed57`, `flow`: `xtls-rprx-vision`, `fingerprint`: `chrome`)

### هـ) Inbound 4 — `TLSvpn2` (پورت `2083`)
- **پروتکل**: `vless` | **Tag**: `inbound-2083` | **وضعیت**: فعال
- **ترافیک کل**:
  - `up`: `20,975,864,177` بایت (~`19.54 GiB`)
  - `down`: `105,766,011,842` بایت (~`98.50 GiB`)
- **Transport / Security**: دقیقاً مشابه پورت `2053` (`ws` مسیر `/` + TLS با `ht.gamco.ir` و گواهی `/root/cert.crt`)
- **Sniffing**: فعال (`http`, `tls`, `quic`)
- **کلاینت‌های فعال در `config.json` (۴ کلاینت)**:
  1. `Samin.SH` (`id`: `dbdcf323-****-****-****-****1d15069f88f9`, محدودیت: `50 GiB`)
  2. `Hiro-Bayat` (`id`: `67384004-****-****-****-****994e7309c3de`, محدودیت: `50 GiB`)
  3. `AR-Bagheri` (`id`: `9c5c1166-****-****-****-****124fc0acdbeb`, محدودیت: `50 GiB`)
  4. `Arshia-J` (`id`: `0ef9a338-****-****-****-****a47e19338dce`, محدودیت: `100 GiB`)

---

## ۴. آمار مصرف کلاینت‌ها در جدول `client_infos` (دیتابیس `x-ui.db`)

| ID | Inbound | Email | وضعیت (`enable`) | آپلود (GiB) | دانلود (GiB) | سقف حجم (GiB) |
|---:|---|---|---:|---:|---:|---:|
| 6 | 1 (2053) | `hosseinTLS` | 1 | 14.19 | 68.15 | نامحدود |
| 7 | 1 (2053) | `FaezehTLS` | 1 | 2.70 | 44.23 | نامحدود |
| 12 | 1 (2053) | `Navid` | 1 | 0.94 | 12.83 | 50 |
| 13 | 1 (2053) | `MohammadReza` | 1 | 3.96 | 35.61 | 50 |
| 16 | 1 (2053) | `AliMah` | 1 | 5.22 | 77.80 | 100 |
| 17 | 1 (2053) | `MSG` | 1 | 6.30 | 77.07 | 100 |
| 10 | 2 (2052) | `hosseinNoTLS` | 1 | 0.00 | 0.00 | نامحدود |
| 18 | 4 (2083) | `Samin.SH` | 1 | 0.39 | 9.62 | 50 |
| 22 | 4 (2083) | `Hiro-Bayat` | 1 | 1.18 | 14.93 | 50 |
| 24 | 4 (2083) | `AR-Bagheri` | 1 | 15.21 | 26.51 | 50 |
| 25 | 4 (2083) | `Arshia-J` | 1 | 2.70 | 47.30 | 100 |
| 23 | 4 (2083) | `Samira-M` | **0 (غیرفعال)** | 0 | 0 | 25 (دارای expiry) |
| سایرین | 1, 3, 4 | رکوردهای تاریخی/بی‌مصرف (`hossein.taghiloo72@gmail.com`, `FaeghehTLS`, `AmirM`, `Ajalli_test1`, `S.Afsharchi`, `kian`, ...) | 1 | 0 | 0 | متنوع |

*(نکته: در تاریخ `Dec 03 10:58:50` در لاگ `x-ui` دیده می‌شود که یک کلاینت غیرفعال به index 3 حذف و سرویس مجدداً کانفیگ شده است.)*

---

## ۵. قوانین Routing، Outbounds و Policy در Xray

- **Outbounds**:
  1. پیش‌فرض: `freedom` (ارسال مستقیم ترافیک به اینترنت)
  2. `blocked`: `blackhole`
- **قوانین Routing**:
  - `inboundTag: ["api"]` -> `outboundTag: "api"`
  - `ip: ["geoip:private"]` -> `outboundTag: "blocked"` (جلوگیری از دسترسی کلاینت‌های VPN به شبکه‌های خصوصی داخلی)
  - `protocol: ["bittorrent"]` -> `outboundTag: "blocked"` (مسدودسازی تورنت)
- **Policy Level 0**:
  - `handshake: 10`, `connIdle: 100`, `uplinkOnly: 2`, `downlinkOnly: 3`, `bufferSize: 10240`
  - `statsUserUplink: true`, `statsUserDownlink: true`, `statsInboundDownlink: true`, `statsInboundUplink: true`
- **زنجیره فایروال مرتبط**: در جدول `filter` از `iptables`/`nftables` یک زنجیره `xui-block-chain` به `INPUT` متصل شده که در حال حاضر خالی است.

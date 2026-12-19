# سرویس ۶: شبکه، کرنل (`sysctl`) و فایروال (`UFW` / `iptables` / `nftables`)

---

## ۱. اینترفیس‌ها و مسیریابی شبکه

| اینترفیس | وضعیت | آدرس IP | کاربرد |
|---|---|---|---|
| `lo` | UNKNOWN | `127.0.0.1/8` | Loopback |
| `eth0` (`enp0s3` / `ens3`) | `UP` | `23.94.48.223/26` | کارت شبکه اصلی متصل به اینترنت (`qdisc fq`, `mtu 1500`) |
| `docker0` | `DOWN` (`NO-CARRIER`) | `172.17.0.1/16` | بریج پیش‌فرض داکر (مورد استفاده `emqx` خاموش) |
| `br-548c07aa3a3a` | `UP` | `172.18.0.1/16` | بریج اختصاصی `bodylab_bodylab-net` (۶ اینترفیس `veth*` متصل) |

- **Default Gateway**: `23.94.48.193 dev eth0 onlink`
- **DNS سرورها (`/etc/resolv.conf`)**: `8.8.8.8` و `8.8.4.4` (تنظیم‌شده توسط SolusVM) و `systemd-resolved` روی `127.0.0.53:53`.
- **تضاد پیکربندی شبکه در بوت**:
  - فایل `/etc/network/interfaces` (تنظیم‌شده توسط SolusVM) `eth0` را به‌صورت Static با `ifup@eth0` بالا می‌آورد.
  - هم‌زمان فایل `/etc/netplan/00-installer-config.yaml` (باقیمانده از نصب `subiquity`) برای `ens3` تنظیم `dhcp4: true` دارد؛ که باعث می‌شود `systemd-networkd-wait-online.service` در بوت و هنگام آپدیت‌ها به تایم‌اوت و وضعیت `failed` بخورد.

---

## ۲. پارامترهای شبکه در کرنل (`sysctl`)

```ini
# /etc/sysctl.conf و /etc/sysctl.d/99-sysctl.conf
net.ipv6.conf.all.disable_ipv6 = 1
net.ipv6.conf.default.disable_ipv6 = 1
net.ipv6.conf.lo.disable_ipv6 = 1
net.core.default_qdisc = fq
net.ipv4.tcp_congestion_control = bbr
```
همچنین:
- `net.ipv4.ip_forward = 1` (فعال برای Docker و روتینگ)
- `net.ipv4.conf.all.rp_filter = 2` (Loose Reverse Path Filtering)

---

## ۳. قوانین فایروال (`UFW` و `iptables/nftables`)

### الف) وضعیت UFW
- **وضعیت**: `active` | **Logging**: `on (low)` (لاگ در `/var/log/ufw.log`)
- **سیاست پیش‌فرض**: `deny (incoming)`, `allow (outgoing)`, `deny (routed)`

**پورت‌های مجاز (`ALLOW IN` برای IPv4 و IPv6 از `Anywhere`)**:
| پورت | وضعیت در UFW | کاربرد واقعی فعلی |
|---|---|---|
| `22` / `22/tcp` | ALLOW | SSH (پورت اصلی) |
| `1372` / `1372/tcp` | ALLOW | SSH (پورت دوم) |
| `2222` / `2222/tcp` | ALLOW | **بدون سرویس فعال** (باقیمانده قدیمی) |
| `80` | ALLOW | Nginx Host (HTTP) |
| `443` | ALLOW | Nginx Host (HTTPS) |
| `2052` / `2052/tcp` | ALLOW | Xray (`noTLSvpn` VMess WS) |
| `2053` / `2053/tcp` | ALLOW | Xray (`TLSvpn` VLESS WS+TLS) |
| `2083` | ALLOW | Xray (`TLSvpn2` VLESS WS+TLS) |
| `8880` / `8880/tcp` | ALLOW | Xray (`Reality` VLESS TCP+Reality) |
| `8443` / `8443/tcp` | ALLOW | پنل `x-ui` HTTPS |
| `2087` / `2087/tcp` | ALLOW | **بدون سرویس فعال** (پورت متداول پنل/VPN قبلی) |
| `2096` | ALLOW | **بدون سرویس فعال** |
| `1883/tcp` | ALLOW | پورت MQTT ساده (مربوط به `emqx` خاموش) |
| `8883` | ALLOW | پورت MQTT SSL (مربوط به `emqx` خاموش) |
| `18083` | **DENY IN** | داشبورد `emqx` (بسته از بیرون، فقط پشت Nginx) |

### ب) تعامل Docker با UFW (نکته بسیار مهم امنیتی)
در خروجی `iptables -t nat` و `iptables` (جدول `ip filter` در `nft`):
- زنجیره `FORWARD` پیش‌فرض `DROP` است، اما پیش از قوانین `ufw-*` از `DOCKER-USER` و `DOCKER-FORWARD` عبور می‌کند.
- داکر برای کانتینرهایی که روی `0.0.0.0` پابلیش شده‌اند قوانین `DNAT` و `ACCEPT` ساخته است:
  - `5432` -> `172.18.0.2:5432` (`bodylab_postgres`) — **کاملاً باز روی اینترنت، UFW نمی‌تواند آن را ببندد!**
  - `8080` -> `172.18.0.4:8080` (`bodylab_backend`) — **کاملاً باز روی اینترنت، UFW نمی‌تواند آن را ببندد!**
  - `8088` -> فقط روی `127.0.0.1` بایند شده (`bodylab_nginx`) — امن و فقط داخلی.
- در جدول `INPUT` نیز قبل از زنجیره‌های UFW، زنجیره `xui-block-chain` قرار دارد (فعلاً بدون قانون).

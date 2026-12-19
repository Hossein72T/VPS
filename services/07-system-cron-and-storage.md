# سرویس ۷: سیستم‌عامل، سخت‌افزار، Swap، تایمرها و فضای دیسک

---

## ۱. سیستم‌عامل و کرنل

- **توزیع**: `Ubuntu 22.04.5 LTS` (Jammy Jellyfish)
- **کرنل**: `5.15.0-151-generic #161-Ubuntu SMP`
- **تعداد ریبوت‌های ثبت‌شده**: از `Jul 7 2024` تاکنون فقط ۲ ریبوت ثبت شده که آخرین آن `Tue Aug 12 2025 18:30 UTC` بوده است (`477 روز` پایداری بدون ریبوت).
- **آپدیت‌های خودکار**: `unattended-upgrades.service` فعال است و روزانه بسته‌های امنیتی را آپدیت می‌کند (آخرین آپدیت: `2026-12-03 06:31` شامل `libssl3`, `openssl`, `rsyslog`, `libnghttp2-14`, `libsasl2-*`).

---

## ۲. حافظه و دیسک (`/etc/fstab` و `lsblk`)

- **دیسک اصلی**: `/dev/vda2` (`24 GiB`, `ext4`, مصرف `13 GiB` = `55%`، آزاد `10.2–11 GiB`).
- **پارتیشن‌های Swap**:
  1. `/dev/vda3` (`~1 GiB` پارتیشن Swap)
  2. `/swapfile2` (`2.0 GiB` فایل Swap ایجاد شده در `Nov 6` هم‌زمان با راه‌اندازی BodyLab)
  - مجموع Swap: `3.0 GiB` (مصرف فعلی: `342 MiB`).
- **فایل‌های حجیم یا خاص در سیستم**:
  - `/var/log`: `2.8 GB` (عمدتاً `2.3 GB` مربوط به `journald` و `153 MB` مربوط به `btmp.1`)
  - `/snap`: `2.7 GB` (`certbot`, `lxd`, `core`, `core20`, `core24`, `snapd`)
  - `/var/lib/docker`: `1.4 GB`
  - `/core`: `10.2 MB` (core dump قدیمی از `Aug 10 2022`)

---

## ۳. سرویس‌ها و تایمرهای Systemd

### سرویس‌های اصلی فعال (`active running`)
- `x-ui.service` (پنل و هسته Xray)
- `nginx.service` (وب‌سرور میزبان)
- `docker.service` و `containerd.service` (موتور کانتینر)
- `ssh.service` (SSH سرور)
- `cron.service`, `rsyslog.service`, `systemd-journald.service`, `systemd-networkd.service`, `systemd-resolved.service`, `systemd-timesyncd.service`, `snapd.service`, `unattended-upgrades.service`, `multipathd.service`, `fwupd.service`, `packagekit.service`, `udisks2.service`, `upower.service`, `polkit.service`, `dbus.service`.

### سرویس در وضعیت `failed`
- `systemd-networkd-wait-online.service`: از زمان بوت (`Aug 12 2025`) در وضعیت `failed (exit-code)` است و هر بار حین `apt-daily` / `unattended-upgrades` پس از تایم‌اوت خطا لاگ می‌کند.

### تایمرهای فعال (`systemctl list-timers`)
- `snap.certbot.renew.timer`: اجرای دوره‌ای تمدید SSL
- `apt-daily.timer` و `apt-daily-upgrade.timer`: بررسی و نصب خودکار آپدیت‌های امنیتی
- `logrotate.timer`: چرخش لاگ‌های سیستم (ساعت `00:00 UTC`)
- `dpkg-db-backup.timer`, `man-db.timer`, `fstrim.timer`, `e2scrub_all.timer`, `fwupd-refresh.timer`, `systemd-tmpfiles-clean.timer`, `motd-news.timer`, `update-notifier-*`.

---

## ۴. Cronjobها

- **Crontab کاربر `root`**:
  ```cron
  0 10 * * * "/root/.acme.sh"/acme.sh --cron --home "/root/.acme.sh" > /dev/null
  ```
- **`/etc/crontab` و `/etc/cron.d/`**: موارد استاندارد اوبونتو (`anacron`, `e2scrub_all`, `apt-compat`, `logrotate`, `dpkg`, `apport`, `man-db`).

---

## ۵. پکیج‌های Snap نصب‌شده

| نام | نسخه | Revision | توضیح |
|---|---|---|---|
| `certbot` | `5.10.0` | `5940` | مدیریت گواهی Let's Encrypt |
| `lxd` | `4.0.16-98f2cf5` | `41478` | نصب است ولی سرویس `snap.lxd.daemon` غیرفعال (`inactive`) است |
| `core`, `core20`, `core24`, `snapd` | — | — | هسته‌های پایه Snap (نسخه‌های قبلی هم mount هستند که بخشی از فضای `2.7 GB` را اشغال کرده‌اند) |

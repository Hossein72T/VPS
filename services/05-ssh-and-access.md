# سرویس ۵: دسترسی SSH، کاربران و امنیت ورود

---

## ۱. مشخصات سرویس `ssh.service`

| ویژگی | مقدار |
|---|---|
| **سرویس systemd** | `ssh.service` (`sshd.service` symlink) — وضعیت: `active (running)` |
| **پروسه اصلی** | `/usr/sbin/sshd -D` (PID `137007`, از `Oct 25`) |
| **فایل تنظیمات** | `/etc/ssh/sshd_config` (`Include /etc/ssh/sshd_config.d/*.conf`) |
| **پورت‌های Listen** | `0.0.0.0:22`, `[::]:22`, `0.0.0.0:1372`, `[::]:1372` |

### تنظیمات فعال در `/etc/ssh/sshd_config`
```text
Port 22
Port 1372
PermitRootLogin yes
ChallengeResponseAuthentication no
UsePAM yes
X11Forwarding yes
PrintMotd no
AcceptEnv LANG LC_*
Subsystem sftp /usr/lib/openssh/sftp-server
PasswordAuthentication yes
```

---

## ۲. کاربران و کلیدهای SSH

- **کاربران دارای Shell / UID خاص**:
  - `root` (`UID=0`, `/root`, `/bin/bash`)
  - `nobody` (`UID=65534`, `/nonexistent`, `/usr/sbin/nologin`)
- **فایل `/root/.ssh/authorized_keys`**:
  - شامل **۱ کلید عمومی**: `ssh-ed25519` با کامنت `bodylab-ci-cd` (برای استقرار خودکار CI/CD پروژه BodyLab).
- **پوشه `/etc/sudoers.d/`**: فقط فایل پیش‌فرض `README`.
- **نشست فعال روی کنسول مجازی**:
  - یک لاگین `root` روی `tty1` از تاریخ `Sep 2 09:27` همچنان باز است (`-bash`).

---

## ۳. وضعیت امنیتی و حملات Brute-Force

- **ابزارهای محافظتی (مثل `fail2ban`)**: نصب **نیست**.
- **باز بودن پورت‌ها**: هم پورت `22` و هم پورت `1372` (و همچنین پورت `2222` در UFW) بدون محدودیت IP باز هستند.
- **حجم بالای تلاش‌های ناموفق ورود**:
  - فایل `/var/log/btmp.1` (رکورد تلاش‌های ناموفق لاگین تا ۳۰ نوامبر): **`153 MB`**
  - فایل `/var/log/btmp` (از ابتدای دسامبر تا امروز): **`9.4 MB`**
  - فایل‌های `/var/log/auth.log.1` (`36 MB`) و `/var/log/auth.log` (`18 MB`) پر از تلاش‌های مستمر بات‌ها روی پورت `22` برای کاربران `root`, `admin`, `ubuntu`, `test`, `oracle`, `postgres` و ... است.
- **آخرین لاگین‌های موفق اخیر (`last -n 20`)**:
  - `217.218.224.26` (`Jul 25`, `Jun 14`, `May 30`)
  - `83.120.165.170` (`May 27`)
  - `91.108.242.196` (`May 23`)
  - `46.164.94.51` (`May 18`), `46.51.123.43` (`May 17`)
  - و اتصال از طریق VPN روی خود IP سرور `23.94.48.223` (`Dec 03`).

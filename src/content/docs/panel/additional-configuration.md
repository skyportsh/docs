---
title: Additional Configuration
description: Set up systemd services, environment tuning, and maintenance commands.
---

:::note
If you used the automatic installer, all three services are already created and running. This page is for manual installations and reference.
:::

## Systemd services

The panel needs two long-running services plus the scheduler timer in production:

### Web server

Create `/etc/systemd/system/skyport-panel.service`:

```ini
[Unit]
Description=Skyport Panel
After=network-online.target mysql.service mariadb.service postgresql.service
Wants=network-online.target

[Service]
User=www-data
Group=www-data
WorkingDirectory=/var/www/skyport
ExecStart=/var/www/skyport/skyport-panel serve --host 127.0.0.1 --port 8000
Restart=always
RestartSec=5
TimeoutStopSec=30
NoNewPrivileges=true
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```

### Queue worker

Create `/etc/systemd/system/skyport-queue.service` so background jobs such as server transfer source cleanup (`CleanupTransferSource`) and queued emails are processed:

```ini
[Unit]
Description=Skyport Panel queue worker
After=network-online.target mysql.service mariadb.service postgresql.service skyport-panel.service
Wants=network-online.target

[Service]
User=www-data
Group=www-data
WorkingDirectory=/var/www/skyport
ExecStart=/var/www/skyport/skyport-panel queue:work --sleep=3
Restart=always
RestartSec=5
TimeoutStopSec=60
NoNewPrivileges=true
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```

### Scheduler

Create `/etc/systemd/system/skyport-scheduler.service` and `/etc/systemd/system/skyport-scheduler.timer`:

```ini
[Unit]
Description=Skyport Panel scheduler
After=network-online.target skyport-panel.service

[Service]
Type=oneshot
User=www-data
Group=www-data
WorkingDirectory=/var/www/skyport
ExecStart=/var/www/skyport/skyport-panel schedule:run
NoNewPrivileges=true
PrivateTmp=true
```

```ini
[Unit]
Description=Run the Skyport Panel scheduler every minute

[Timer]
OnCalendar=*-*-* *:*:00
AccuracySec=1s

[Install]
WantedBy=timers.target
```

### Enable and start

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now skyport-panel.service skyport-queue.service skyport-scheduler.timer
```

## Environment reference

A complete production `.env` with all important values:

```dotenv
APP_NAME=Skyport
APP_ENV=production
APP_DEBUG=false
APP_URL=https://panel.example.com

DB_CONNECTION=sqlite

SESSION_DRIVER=database
QUEUE_CONNECTION=database
CACHE_STORE=database

TRUSTED_PROXIES=*
ASSET_URL=https://panel.example.com

LOG_CHANNEL=stack
LOG_STACK=single
LOG_LEVEL=warn
LOG_DAILY_DAYS=14
```

### Using MySQL instead of SQLite

```dotenv
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=skyport
DB_USERNAME=skyport
DB_PASSWORD=your-password
```

### Using Redis for cache/sessions/queues

If you want better performance on high-traffic panels, install Redis and set:

```dotenv
CACHE_STORE=redis
SESSION_DRIVER=redis
QUEUE_CONNECTION=redis

REDIS_HOST=127.0.0.1
REDIS_PORT=6379
```

## Panel commands

Run these commands from `/var/www/skyport` as the panel service user.

```bash
./skyport-panel user:create
./skyport-panel environment:setup --help
./skyport-panel queue:work --help
```

## Logging

Service logs:

```bash
journalctl -u skyport-panel -f
journalctl -u skyport-queue -f
```

Application logs are written as daily files under `/var/www/skyport/storage/logs/laravel.<date>.log` (`LOG_CHANNEL=stack` with `LOG_STACK=single` maps to `daily` on the Rust panel).

- Keep `LOG_LEVEL=warn` (or `error`) in production; `LOG_LEVEL=debug` logs every `sqlx::query` statement and can quickly consume hundreds of megabytes per day.
- `LOG_DAILY_DAYS=14` (default `14`, `0` to keep all files) controls how many daily log files are retained.

The updater preserves your existing `.env`. After a PHP upgrade, check `LOG_LEVEL` and any `RUST_LOG` override, then restart both `skyport-panel` and `skyport-queue`. Drain pending PHP jobs before upgrading because the Rust worker expects Rust job payloads.

For a separate file collected from stdout, you can use `/etc/logrotate.d/skyport` with the collector's actual path. Leave the dated application files to the built-in retention policy.

```text
/var/log/skyport/console.log {
    daily
    maxsize 100M
    rotate 14
    compress
    delaycompress
    missingok
    notifempty
    copytruncate
}
```

Watch the latest log file:

```bash
tail -f /var/www/skyport/storage/logs/laravel.*.log
```

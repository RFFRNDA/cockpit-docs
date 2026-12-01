# Menjalankan Aplikasi Lokal

Setelah *dependency* dan `.env` siap, ikuti langkah berikut untuk menjalankan server pengembangan Cockpit di mesin lokal (**Windows**, **Linux**, maupun **macOS**).

## 1. Migrasi Database (Mode Preview SQLite)

Untuk menjalankan Cockpit di lokal tanpa menyiapkan PostgreSQL, gunakan `ship_monitor.settings_sqlite_preview` (sudah menyetel `DEBUG = True` dan `db.sqlite3` dengan `transaction_mode: IMMEDIATE`):

=== "Windows (PowerShell)"
    ```powershell
    uv run python manage.py migrate --settings=ship_monitor.settings_sqlite_preview
    ```

=== "Linux / macOS (Bash/Zsh)"
    ```bash
    DJANGO_SETTINGS_MODULE=ship_monitor.settings_sqlite_preview uv run python manage.py migrate
    ```

## 2. Buat Akun Superuser (Opsional)

=== "Windows (PowerShell)"
    ```powershell
    uv run python manage.py createsuperuser --settings=ship_monitor.settings_sqlite_preview
    ```

=== "Linux / macOS (Bash/Zsh)"
    ```bash
    DJANGO_SETTINGS_MODULE=ship_monitor.settings_sqlite_preview uv run python manage.py createsuperuser
    ```

## 3. Jalankan Development Server

=== "Windows (PowerShell)"
    ```powershell
    uv run python manage.py runserver 127.0.0.1:8000 --settings=ship_monitor.settings_sqlite_preview
    ```

=== "Linux / macOS (Bash/Zsh)"
    ```bash
    DJANGO_SETTINGS_MODULE=ship_monitor.settings_sqlite_preview uv run python manage.py runserver 127.0.0.1:8000
    ```

Buka browser di `http://127.0.0.1:8000/`.

## 4. Menjalankan Automated Test

Sesuai aturan di `CLAUDE.md`, *automated test* di Cockpit dijalankan menggunakan **SQLite** (bukan PostgreSQL langsung) dan tanpa akses jaringan eksternal:

```bash
uv run python manage.py test
```

!!! info "Lingkungan CI"
    Di GitLab CI (`.gitlab-ci.yml`), setiap *job* tes membuat database sementara di PostgreSQL 16 pada runner `staging` dan memasang grup dependensi `test` (`tblib` untuk `--parallel`). Di lokal, pastikan `uv sync` sudah dijalankan agar semua dependensi `dev` dan `test` tersedia.

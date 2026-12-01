# Panduan Deployment

Cockpit memiliki dua jalur *deployment* aktif yang tercatat di repository: **On-Premise / Staging via GitLab CI** dan **Containerized via Docker**.

!!! warning "Catatan Legacy (`install.md`)"
    Panduan VPS Hostinger di `install.md` sudah **tidak berlaku lagi** sejak 3 September 2026. Produksi Cockpit sekarang berjalan di VM internal PT PAL pada domain **`cockpit.pal.co.id`**.

## 1. Alur CI/CD GitLab (`.gitlab-ci.yml`)

Pipeline di GitLab dibagi menjadi 4 *stage*: `gate` → `test` → `deploy` → `review`.

| Target | Branch | Runner Tag | Penjelasan |
|---|---|---|---|
| **Staging** | `dev` | `staging` | Berjalan di `VM-Repo` (`pt-pal-staging`), dikontrol oleh variabel `GITLAB_DEPLOY_STAGING`. |
| **Production (On-Premise)** | `prod` | `onprem` | Berjalan di VM internal menggunakan **protected runner** (hanya menerima pipeline dari *protected branch* `prod`), dikontrol oleh variabel `GITLAB_DEPLOY`. |

### Gerbang `source-branch` pada `prod`

Pipeline `prod` memiliki *gate* `source-branch` yang memverifikasi bahwa seluruh *commit* yang masuk ke `prod` **sudah ada di `dev` terlebih dahulu**.

- **Diterima:** Merge commit (`--no-ff`) atau *fast-forward* dari `dev` ke `prod`.
- **Ditolak:** *Squash merge* atau *rebase* saat merge ke `prod`, karena mengubah SHA *commit* sehingga tidak lagi terdeteksi sebagai bagian dari riwayat `dev`.

## 2. Deployment On-Premise (`install-onprem.md`)

VM On-Premise berada di belakang firewall perusahaan dan **tidak membuka port SSH ke internet**. Karena itu:

1. **GitLab Runner** dipasang di dalam VM dan melakukan *polling* keluar ke GitLab internal.
2. Stack di VM terdiri dari **Nginx** (reverse proxy + TLS) → **Gunicorn** (Unix socket) → **Django (`ship_monitor`)** + **PostgreSQL lokal**.
3. Pastikan variabel `.env` berikut terisi saat menggunakan HTTPS di balik Nginx:
   - `ALLOWED_HOSTS=cockpit.pal.co.id`
   - `CSRF_TRUSTED_ORIGINS=https://cockpit.pal.co.id`
   - `USE_X_FORWARDED_PROTO=1`

Untuk panduan setup VM dari nol hingga HTTPS, lihat berkas `install-onprem.md` di repository Cockpit.

## 3. Deployment dengan Docker (`README.docker.md`)

Repository menyediakan `Dockerfile` (*multi-stage build* dengan `uv` + Tailwind CSS) dan `docker-compose.yml` (Web + PostgreSQL 17 + Nginx opsional).

### Quick Start Docker Compose

1. Buat `.env` di root proyek:
   ```env
   SECRET_KEY=ganti-dengan-string-acak-panjang
   ALLOWED_HOSTS=localhost,127.0.0.1
   DATABASE_PASSWORD=password-db-yang-kuat
   ```
2. Build dan jalankan container:
   ```bash
   docker compose up -d --build
   ```
3. Buat *superuser*:
   ```bash
   docker compose exec web python manage.py createsuperuser
   ```

Saat container menyala, `docker-entrypoint.sh` otomatis menjalankan `collectstatic` → `migrate` (kecuali `AUTO_MIGRATE=0`) → `gunicorn` dengan `ship_monitor/settings_docker.py`.

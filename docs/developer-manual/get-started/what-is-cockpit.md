# Apa itu Cockpit?

**Cockpit** adalah aplikasi web berbasis Django yang digunakan di **PT PAL** untuk memantau progres pembangunan kapal, manajemen keuangan proyek, rantai pasok (*supply chain*), sumber daya manusia (*HCM*), hingga konsolidasi laporan eksekutif (*Board of Directors* / CEO). 

Nama proyek di repository: `pal-monitor`
Direktori konfigurasi utama Django: `ship_monitor`

## Tech Stack Utama

Sistem ini dibangun menggunakan:

| Komponen | Teknologi / Versi | Keterangan |
|---|---|---|
| **Bahasa & Runtime** | Python `>= 3.14` | Dikelola menggunakan `uv` (`uv.lock`) |
| **Web Framework** | Django `6.0.4` | Menggunakan `django-cotton`, `django-auditlog`, `django-otp` |
| **Frontend / Styling** | Tailwind CSS `3.4.x` + DaisyUI `4.12.x` | Dikompilasi lokal (via `pytailwindcss` atau Node.js) dan disajikan oleh WhiteNoise |
| **Database Utama** | PostgreSQL | Produksi & staging memakai PostgreSQL; lokal/testing mendukung SQLite |
| **Analytics / Warehouse** | ClickHouse (`clickhouse-connect`) | Sinkronisasi & ETL data analitik |
| **AI, Search & OCR** | `fastembed`, `onnxruntime`, `rapidocr` | Pencarian semantik lokal (`doc_repository`) & OCR lokal (`ship_monitor.doc_fill`) tanpa mengirim teks ke layanan eksternal |
| **App Server & Proxy** | Gunicorn + WhiteNoise + Nginx | Untuk deployment On-Premise maupun Docker |
| **CI/CD & Repo** | GitLab internal (`192.168.70.69`) | Pipeline gate, test, dan auto-deploy ke staging & on-premise |

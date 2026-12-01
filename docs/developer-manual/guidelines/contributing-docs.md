# Panduan Kontribusi Dokumentasi

Dokumentasi ini bersifat terbuka untuk seluruh anggota tim melalui repository GitHub terpisah menggunakan **MkDocs** (`mkdocs-material` + `mkdocs-autorefs`).

## 1. Mengedit Halaman via GitHub ("Edit this page")

Setiap halaman memiliki ikon pensil (**Edit this page**) di pojok kanan atas.

1. Klik ikon **Edit this page** pada halaman yang ingin diperbarui.
2. Kamu akan diarahkan langsung ke editor berkas `.md` terkait di GitHub.
3. Lakukan perubahan, lalu ajukan **Pull Request** ke branch `main`.

!!! note "Konfigurasi Link GitHub"
    URL repository diatur di `mkdocs.yml` pada bagian `repo_url` dan `edit_uri`. Jika URL repository GitHub dokumentasi berubah, cukup perbarui dua baris tersebut di `mkdocs.yml`.

## 2. Menjalankan Preview Dokumentasi Secara Lokal

Di folder `cockpit-docs/`:

```bash
# Install dependency dokumentasi (sekali saja)
uv sync

# Jalankan server preview lokal dengan live-reload (port 8001 agar tidak bentrok dengan Cockpit di 8000)
uv run mkdocs serve -a 127.0.0.1:8001
```

Lalu buka `http://127.0.0.1:8001` di browser.

Untuk memvalidasi bahwa seluruh link dan struktur build bersih tanpa error:

```bash
uv run mkdocs build --strict
```

## 3. Cara Membuat Cross-Link ke Scripting API

Agar dokumentasi terhubung seperti dokumentasi Unity (misalnya saat menyebut modul `monitoring` atau `pinishi`, teks tersebut bisa diklik menuju halaman referensinya), gunakan tautan Markdown relatif menuju folder `docs/reference/`:

```markdown
Lihat modul [`monitoring`](../../reference/monitoring/index.md) atau [`ship_monitor`](../../reference/ship_monitor/index.md).
```

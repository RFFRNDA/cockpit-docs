# Panduan Kontribusi Dokumentasi

Terima kasih telah membantu menyempurnakan dokumentasi ini!

## Ruang Lingkup Kontribusi
- **Boleh diedit:** Semua berkas Markdown di dalam `docs/` untuk **User Manual** (misalnya `docs/index.md`, `docs/getting-started.md`, dan panduan fitur lainnya).
- **Jangan diedit manual:** Isi folder `docs/reference/` (jika sudah ada) dihasilkan secara otomatis dari sistem utama dan akan ditimpa pada pembaruan berkala.

## Cara Mengusulkan Perubahan Cepat (Lewat Browser)
1. Buka halaman dokumentasi atau buka berkas `.md` terkait di repository ini.
2. Gunakan tombol **Edit** untuk melakukan perubahan teks Markdown.
3. Ajukan sebagai **Pull Request / Merge Request** ke branch utama.

## Cara Preview Lokal di Komputer (Windows PowerShell)
Pastikan Python sudah terpasang, lalu jalankan:

```powershell
python -m venv .venv
.\.venv\Scripts\pip.exe install -r requirements.txt
.\.venv\Scripts\python.exe -m mkdocs build --strict
if ($LASTEXITCODE -eq 0) {
    .\.venv\Scripts\python.exe -m mkdocs serve
}
```

Buka `http://127.0.0.1:8000` di browser untuk melihat tampilan dokumentasi secara langsung.

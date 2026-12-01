# Aturan Penulisan Kode

Halaman ini merangkum standar teknis yang berlaku di repository Cockpit berdasarkan `CLAUDE.md`, `pyproject.toml`, dan `.gitlab-ci.yml`.

## 1. Linting & Analisis Statis

- **Pylint (`.pylintrc`):** Terpasang melalui grup dependensi `lint`/`dev` (`pylint`, `pylint-django`).
- **Ruff (CI):** Pipeline GitLab menjalankan `uvx ruff` pada *job* `undefined-names` untuk memastikan tidak ada nama/variabel yang tidak terdefinisi.

## 2. Gerbang Desain & OOP

Sebelum menambah *field*, *model*, *method*, atau konfigurasi modul baru:

- Jalankan pemeriksaan desain/OOP (`.claude/commands/oop-check.md`) untuk memastikan data dan *method* ditempatkan pada objek yang tepat (*"data ini sifat siapa"*).
- Perubahan kode produksi ditinjau berdasarkan prinsip **SOLID**, kohesi, dan pola yang sudah dipakai di modul terkait (`.claude/commands/design-review.md`).

## 3. Penandaan Utang Teknis (`DEBT:` & `HOLD:`)

- **`DEBT:`** — Digunakan untuk menandai jalan pintas atau utang teknis secara eksplisit di komentar kode agar tidak terlupakan.
- **`HOLD:`** — Digunakan untuk fitur yang sengaja ditahan oleh pihak berwenang, dengan format:
  ```python
  # HOLD: <what is not built>. <who held it, by role, and when>. <what lifts the hold>.
  ```

## 4. Aturan Penulisan Automated Test

Berdasarkan `CLAUDE.md`:

- **Database Tes:** Jalankan tes menggunakan **SQLite**, bukan PostgreSQL langsung.
- **Tanpa Jaringan:** Semua tes harus bisa berjalan *offline* tanpa koneksi internet/layanan eksternal.
- **Batas Jumlah Tes:** Terdapat batas jumlah tes (500 tes); tes baru yang ditambahkan harus bernilai tinggi dan menangkap bug spesifik, bukan duplikasi atau *assertion* teks UI yang rapuh.

## 5. Standar Bahasa & Komentar

- Dokumentasi untuk pembaca umum dan laporan ditulis dalam **Bahasa Indonesia** yang jelas dan lugas (`md_files/prosa-indonesia.md`).
- *Docstring* dan komentar kode menjelaskan **"mengapa"** (*why*) atau kontrak penting (seperti catatan versi di `pyproject.toml`), bukan mengulang apa yang sudah jelas tertulis di baris kode.

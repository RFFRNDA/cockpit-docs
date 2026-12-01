# Handoff & Panduan Setup: `cockpit-docs` (Open-Collaborator Documentation Repo)

> **Catatan:** Berkas ini disusun sebagai dokumen konteks dan panduan setup agar pemahaman arsitektur dokumentasi terbawa utuh ke folder/repository `cockpit-docs`. Simpan berkas ini selama proses setup/drafting, atau hapus sebelum rilis publik jika tidak ingin ikut terlihat di repository terbuka.

---

## 1. Tujuan & Konsep Arsitektur (Opsi 1B — Static Export)

Repository **`cockpit-docs`** adalah repository **khusus dokumentasi** yang terpisah dari repository aplikasi utama (ERP), dirancang agar **siapa saja (*open collaborator*) dapat mengedit dan menambah panduan**, dengan batasan keamanan berikut:

1. **Zero ERP Code / Zero Secrets:**
   - Kontributor di `cockpit-docs` **tidak boleh melihat dan tidak perlu memiliki** source code aplikasi ERP, konfigurasi database, `.env`, atau `requirements.txt` milik aplikasi ERP.
   - Tidak ada folder kode Python/Django, tidak ada `docs_django_setup.py`, dan tidak ada plugin `mkdocstrings` di `cockpit-docs`.
2. **Aliran Satu Arah (`ERP -> cockpit-docs`):**
   - **User Manual (`docs/` di luar `docs/reference/`):** dikelola dan ditulis secara manual oleh manusia/kontributor lewat Pull Request.
   - **Scripting API (`docs/reference/`):** dihasilkan otomatis di repo privat ERP melalui **static export** (`.md` statis murni tanpa directive `:::` dan tanpa menyertakan body/isi kode sumber implementasi) lalu dikirim ke `cockpit-docs`.
   - Kontributor **dilarang mengedit manual** isi folder `docs/reference/` karena folder tersebut menjadi milik sinkronisasi otomatis dari repo ERP.
3. **Prinsip Kepenulisan:**
   - Halaman **User Manual** diisi/diedit secara manual oleh penulis & kontributor (bukan narasi karangan AI kecuali diminta secara eksplisit).
   - Halaman **Scripting API** bersifat murni hasil ekstraksi kode (`show_source: false`, hanya menampilkan signature, tipe/parameter, pewarisan kelas, tabel ringkasan, dan docstring yang ada di kode).
4. **Build Ringan di `cockpit-docs`:**
   - Karena semua file di `cockpit-docs` adalah Markdown statis + CSS, kontributor hanya membutuhkan Python dengan `mkdocs` dan `mkdocs-material` untuk menjalankan preview lokal maupun build website.

---

## 2. Target Struktur Folder `cockpit-docs`

```text
cockpit-docs/
├── mkdocs.yml                  # Konfigurasi MkDocs ringan (tanpa mkdocstrings & hook ERP)
├── requirements.txt            # Hanya mkdocs & mkdocs-material
├── .gitignore                  # Mengabaikan site/, .venv/, __pycache__/
├── README.md                   # Penjelasan singkat repo dokumentasi
├── CONTRIBUTING.md             # Panduan kontributor (cara edit, preview, dan PR)
├── .github/
│   └── CODEOWNERS              # Melindungi mkdocs.yml dan docs/reference/ agar wajib review maintainer
└── docs/
    ├── index.md                # Beranda User Manual (manual oleh penulis/kontributor)
    ├── getting-started.md      # Getting Started (manual oleh penulis/kontributor)
    ├── stylesheets/
    │   └── extra.css           # Layout 3-kolom & styling tabel/signature ala portal referensi modern
    └── reference/              # (Ditambahkan setelah static export .md dari repo ERP dijalankan)
        ├── index.md
        └── ...
```

---

## 3. Daftar Yang Boleh vs Dilarang Disalin dari Folder ERP

### BOLEH & PERLU disalin ke `cockpit-docs`
| Dari Folder ERP | Ke Folder `cockpit-docs` | Keterangan |
| :--- | :--- | :--- |
| `docs/index.md` | `docs/index.md` | Skeleton halaman beranda User Manual |
| `docs/getting-started.md` | `docs/getting-started.md` | Skeleton Getting Started |
| `docs/stylesheets/extra.css` | `docs/stylesheets/extra.css` | CSS layout lebar 3-kolom & styling tabel |
| *(berkas ini)* | `HANDOFF_COCKPIT_DOCS.md` | Panduan setup & konteks awal repo docs |

### DILARANG disalin ke `cockpit-docs`
- Seluruh folder kode Django/Python aplikasi ERP (model, view, service, settings, dsb.)
- `docs_django_setup.py`
- `requirements.txt` milik ERP
- `.env`, `.venv/`, `site/`, maupun database/katalog lokal
- `docs/reference/*.md` versi mentah yang masih berisi directive `:::` (karena `mkdocstrings` tidak dipasang di `cockpit-docs` — tunggu hasil **static export `.md` murni** tanpa body kode).
- `mkdocs.yml` mentah dari ERP tanpa penyesuaian (harus memakai versi ringan pada Bagian 4 di bawah).

---

## 4. Template File Siap Pakai untuk `cockpit-docs`

### A. `mkdocs.yml` (Versi Ringan untuk Tahap Drafting)
> Saat `docs/reference/` hasil static export `.md` sudah siap nanti, cukup buka komentar bagian `Scripting API:` di `nav:` dan pastikan link filenya sesuai.

```yaml
site_name: PAL Cockpit Docs
site_description: Dokumentasi pengguna dan referensi portal PAL Cockpit.
# Isi repo_url & edit_uri dengan URL repository cockpit-docs setelah dibuat:
# repo_url: https://github.com/<org-atau-user>/cockpit-docs
# edit_uri: edit/main/docs/

theme:
  name: material
  language: id
  palette:
    - scheme: default
      primary: black
      accent: indigo
      toggle:
        icon: material/brightness-7
        name: Ganti ke mode gelap
    - scheme: slate
      primary: black
      accent: indigo
      toggle:
        icon: material/brightness-4
        name: Ganti ke mode terang
  features:
    - navigation.tabs
    - navigation.tabs.sticky
    - navigation.sections
    - navigation.top
    - toc.follow
    - search.suggest
    - search.highlight
    - content.code.copy
    - content.action.edit

extra_css:
  - stylesheets/extra.css

plugins:
  - search

markdown_extensions:
  - admonition
  - pymdownx.details
  - toc:
      permalink: true
  - pymdownx.highlight:
      anchor_linenums: true
  - pymdownx.superfences

nav:
  - User Manual:
      - Beranda: index.md
      - Getting Started: getting-started.md
  # Aktifkan bagian ini setelah folder docs/reference/ berisi hasil static export (.md):
  # - Scripting API:
  #     - Ringkasan: reference/index.md
```

---

### B. `requirements.txt` (Khusus Dokumentasi)
```text
mkdocs==1.6.1
mkdocs-material==9.8.2
```

---

### C. `.gitignore`
```text
site/
.venv/
__pycache__/
```

---

### D. `CONTRIBUTING.md`
```markdown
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
```

---

### E. `.github/CODEOWNERS` (Opsional — untuk GitHub)
```text
# Semua perubahan konfigurasi utama dan folder hasil static export wajib review maintainer
/mkdocs.yml          @<username-maintainer>
/docs/reference/     @<username-maintainer>
```

---

## 5. Checklist Keamanan Sebelum Membuka Repo ke Publik / Kolaborator
1. Pastikan branch utama (`main`) memiliki aturan **Branch Protection**: setiap perubahan wajib melalui Pull Request + minimal 1 persetujuan maintainer.
2. Saat nanti menyambungkan static export dari repo ERP ke `docs/reference/`:
   - Pastikan tidak ada isi body fungsi/query SQL/logika internal ERP yang ikut tercetak (`show_source: false`).
   - Pastikan tidak ada nilai konfigurasi, URL internal, atau kredensial yang terbawa di nilai default atribut atau docstring.
   - Tanyakan ke penanggung jawab apakah seluruh daftar modul di `reference/` boleh dibuka ke kontributor umum, atau hanya modul publik tertentu saja.
3. Pastikan `.venv/` dan `site/` tidak pernah ikut terunggah ke repository.

# Instalasi Dependency & Environment

Halaman ini mencatat langkah instalasi *dependency* setelah repository Cockpit selesai di-*clone* pada **Windows**, **Linux**, maupun **macOS**.

## 1. Instalasi Dependency Python (`uv sync`)

Cockpit menggunakan **`uv`** dan `uv.lock` untuk mengelola virtual environment (`.venv`) dan *dependency* Python `>= 3.14`.

Jalankan perintah berikut di root folder `cockpit/`:

```bash
uv sync
```

Proses ini akan:

1. Menggunakan atau mengunduh interpreter **CPython 3.14**.
2. Membuat virtual environment di `.venv/`.
3. Menginstal seluruh *dependency* produksi dan grup `dev` (termasuk `pylint`, `django-seed`, `faker`, `graphifyy`, dan `pytailwindcss`).

### Opsi Tambahan: Client `vmllm`

Jika kamu perlu menjalankan `manage.py periksa_llm` (yang memakai paket internal `vmllm` dari GitLab `192.168.70.69`), tambahkan *extra* `vmllm`:

```bash
uv sync --extra vmllm
```

!!! note "Kenapa `vmllm` dibuat opsional?"
    Berdasarkan `pyproject.toml`, `vmllm` dipisahkan ke `[project.optional-dependencies]` agar `uv sync` tetap berhasil di mesin yang tidak memiliki akses ke GitLab internal saat instalasi.

## 2. Build Tailwind CSS

Cockpit mengompilasi CSS Tailwind secara lokal (`static/css/tailwind.css`, `static/css/tailwind-admin.css`, dan `static/css/daisyui.css`) alih-alih menggunakan Play CDN di browser.

=== "Windows (PowerShell)"
    **Tanpa Node.js (via `pytailwindcss` dari `uv sync`):**
    ```powershell
    .\build-css.ps1 --no-node
    ```
    **Dengan Node.js (membangun juga `daisyui.css`):**
    ```powershell
    npm ci
    .\build-css.ps1 --node
    ```

=== "Linux"
    **Tanpa Node.js (via `pytailwindcss` dari `uv sync`):**
    ```bash
    ./build-css.sh --no-node
    ```
    **Dengan Node.js (membangun juga `daisyui.css`):**
    ```bash
    npm ci
    ./build-css.sh
    ```

=== "macOS"
    **Tanpa Node.js (via `pytailwindcss` dari `uv sync`):**
    ```bash
    ./build-css.sh --no-node
    ```
    **Dengan Node.js (membangun juga `daisyui.css`):**
    ```bash
    npm ci
    ./build-css.sh
    ```

!!! info "Catatan `daisyui.css`"
    Jalur `--no-node` mengompilasi `tailwind.css` dan `tailwind-admin.css`, sedangkan `daisyui.css` membutuhkan `node_modules/daisyui` dari `npm ci` (dipakai oleh 9 halaman `import_monitoring`). Skrip `build-css` otomatis membaca versi Tailwind dari `package-lock.json` agar tetap di v3.4.x.

## 3. Konfigurasi `.env`

Buat file `.env` di root `cockpit/` (file ini *gitignored* dan dipakai bersama oleh seluruh *worktree* lewat symlink `./newfeat.sh`).

```env
SECRET_KEY=ganti-dengan-string-acak-lokal
DJANGO_DEBUG=1
ALLOWED_HOSTS=localhost,127.0.0.1

# Opsi A: PostgreSQL (sama seperti staging/produksi)
DATABASE_NAME=pal_monitor
DATABASE_USER=postgres
DATABASE_PASSWORD=password-kamu
DATABASE_HOST=127.0.0.1
DATABASE_PORT=5432

# Opsi B: Atau gunakan satu DATABASE_URL
# DATABASE_URL=postgresql://user:password@127.0.0.1:5432/pal_monitor
```

!!! tip "Generate `SECRET_KEY` cepat"
    ```bash
    uv run python -c "import secrets; print(secrets.token_urlsafe(50))"
    ```

## 4. Pasang Git Hooks (Opsional untuk Developer)

Folder `.git/hooks/` tidak ikut ter-track oleh Git. Untuk memasang *hook* Graphify (`post-merge` dan aturan *base branch*) di clone barumu:

=== "Windows (Git Bash)"
    ```bash
    ./git-hooks/pasang.sh
    ```

=== "Linux / macOS"
    ```bash
    ./git-hooks/pasang.sh
    ```

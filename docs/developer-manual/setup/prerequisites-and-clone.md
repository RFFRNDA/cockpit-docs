# Prasyarat & Clone Repository

Halaman ini mendokumentasikan kebutuhan sistem untuk **Windows**, **Linux**, dan **macOS**, serta langkah *clone* repository Cockpit.

## 1. Prasyarat Sistem

| Kebutuhan | Versi / Catatan | Wajib? |
|---|---|---|
| **Git** | Versi terbaru | Ya |
| **uv** | Package & Python version manager (`0.12.1`+) | Ya |
| **Python** | `>= 3.14` (dapat diunduh otomatis oleh `uv` jika belum ada di sistem) | Ya |
| **Akses Jaringan Internal** | Terhubung ke jaringan / VPN PT PAL untuk mengakses `192.168.70.69` | Ya |
| **Node.js** | `24.16.0` (hanya jika menjalankan `npm ci` / `npm run test:js`; build CSS bisa jalan tanpa Node via `pytailwindcss`) | Opsional |
| **Docker** | Docker Desktop / Docker Engine (jika ingin menjalankan stack Docker + PostgreSQL lokal) | Opsional |

### Instalasi Git & `uv` per OS

=== "Windows (PowerShell)"
    ```powershell
    # Install Git & uv menggunakan winget (atau installer resmi masing-masing)
    winget install Git.Git
    powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
    ```
    Jika `python` bawaan masih versi lama (misalnya Python 3.10), `uv` otomatis mendeteksi atau mengunduh **CPython 3.14** saat `uv sync` dijalankan.  
    *(Untuk menjalankan skrip `.sh` seperti `./newfeat.sh` dan `./git-hooks/pasang.sh`, gunakan **Git Bash** bawaan Git for Windows.)*

=== "Linux (Ubuntu / Debian)"
    ```bash
    sudo apt update && sudo apt install -y git curl
    curl -LsSf https://astral.sh/uv/install.sh | sh
    ```
    Setelah instalasi, buka ulang terminal atau jalankan `source ~/.local/bin/env` agar `uv` terbaca di `PATH`.

=== "macOS"
    ```bash
    # Pastikan Homebrew sudah terpasang
    brew install git uv
    ```
    Atau install `uv` langsung via skrip resmi:
    ```bash
    curl -LsSf https://astral.sh/uv/install.sh | sh
    ```

## 2. Clone Repository dari GitLab Internal

Repository Cockpit berada di GitLab staging internal PT PAL. Pastikan kamu terhubung ke jaringan internal dan memiliki kredensial GitLab yang aktif.

```bash
git clone http://192.168.70.69/pt-pal/cockpit.git cockpit
cd cockpit
```

Setelah proses *clone* selesai:

1. Secara default, *branch* yang aktif adalah `prod` (mengikuti `origin/HEAD -> origin/prod`).
2. Cek seluruh *branch* yang tersedia:
   ```bash
   git branch -a
   ```
3. **Jangan langsung bekerja di `prod` atau `dev`.** Sebelum melakukan perubahan kode apa pun, ikuti panduan di [Struktur Branch & Worktree](../guidelines/branches-and-worktree.md) untuk mengatur *base branch* (`dev-<nama>`) dan membuat *worktree* fitur dengan `./newfeat.sh`.

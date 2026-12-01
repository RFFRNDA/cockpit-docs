# Struktur Branch & Worktree

Aturan pengelolaan *branch* di Cockpit dirancang agar banyak fitur bisa dikerjakan secara paralel tanpa saling menimpa *working tree* atau merusak *branch* integrasi bersama.

## 1. Branch yang Ada di Repository

Dari hasil inspeksi `git branch -a` pada repository Cockpit, struktur *branch* terbagi menjadi:

| Pola Branch | Fungsi | Aturan |
|---|---|---|
| `prod` | Branch produksi (`cockpit.pal.co.id`) | **Hanya menerima merge dari `dev`**. Tidak boleh push/commit langsung. |
| `dev` | Branch integrasi staging | **Hanya menerima Pull/Merge Request** dari `dev-<nama>`. Jangan merge atau push langsung ke `dev`. |
| `dev-<nama>` | Branch induk milik masing-masing developer (contoh: `dev-bram`, `dev-fikri`, `dev-heru`, `dev-nadya`, `dev-zaky`) | Tempat fitur dicabang dan di-merge balik sebelum diajukan PR/MR ke `dev`. |
| `feat/<nama>` | Branch fitur baru | Dibuat lokal menggunakan `./newfeat.sh`. |
| `fix/<nama>` | Branch perbaikan bug | Dibuat lokal menggunakan `./newfeat.sh`. |
| `chore/<nama>`, `ci/<nama>`, `docs/<nama>`, `refactor/<nama>` | Branch pemeliharaan, CI, dokumentasi, atau refactor | Mengikuti daftar `VALID_TYPES` di `newfeat.sh`. |

## 2. Mengatur Branch Induk Lokal

Setiap *clone* lokal menyimpan nama *branch* induknya di konfigurasi Git:

```bash
# Cek branch induk saat ini
git config --get palmonitor.basebranch

# Atur branch induk milikmu (misalnya dev-rafif)
git config palmonitor.basebranch dev-<nama>
```

Remote default adalah `origin` (dapat diubah via `git config palmonitor.remote <nama-remote>`).

## 3. Aturan Wajib: Satu Fitur, Satu Worktree (`./newfeat.sh`)

**Dilarang mengedit kode fitur langsung di *branch* induk.** Gunakan skrip `./newfeat.sh` (bukan `git worktree add` manual) karena skrip ini otomatis membuat *symlink* `.venv`, `.env`, `node_modules`, dan `.claude/settings.local.json` ke *worktree* baru.

```bash
# Membuat worktree + branch baru
./newfeat.sh feat/nama-fitur
# atau bentuk dua argumen:
./newfeat.sh fix nama-bug

# Melihat daftar worktree aktif
./newfeat.sh --list

# Merge ke branch induk dan membersihkan worktree
./newfeat.sh --merge feat/nama-fitur

# Menghapus worktree tanpa merge
./newfeat.sh --remove feat/nama-fitur
```

Tipe *branch* yang diizinkan oleh `newfeat.sh`:
`feat`, `fix`, `chore`, `docs`, `refactor`, `perf`, `test`, `build`, `ci`, `style`, `revert`.

!!! warning "Perhatian Setelah Menjalankan `./newfeat.sh`"
    Setelah membuat *worktree*, posisi terminalmu masih berada di folder repo utama. Pastikan `cd` ke folder *worktree* terlebih dahulu sebelum menjalankan `manage.py`, tes, atau `git commit`.

## 4. Antrean Merge Lokal (`merge-queue.sh`)

Jika ada beberapa sesi yang bekerja di *clone* yang sama, proses merge ke *branch* induk harus mengantre agar tidak saling menimpa:

1. Daftarkan antrean dari dalam *worktree* fitur:
   ```bash
   .claude/hooks/merge-queue.sh enqueue "ringkasan fiturnya"
   ```
2. Jika posisi antrean bukan `1`, tunggu giliran.
3. Saat giliran tiba, lakukan `git fetch origin`, merge *branch* induk ke *branch* fitur untuk menyelesaikan konflik, lalu jalankan `./newfeat.sh --merge <branch>`.

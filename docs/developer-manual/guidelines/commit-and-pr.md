# Aturan Commit & Pull Request

Cockpit menerapkan **Conventional Commits** yang terintegrasi dengan skrip pelaporan otomatis (`daily-log.py`) dan pipeline GitLab CI.

## 1. Format Judul Commit

Gunakan format:

```text
<tipe>(<scope>): <ringkasan singkat>
```

Contoh nyata dari riwayat `git log` di repository Cockpit:

- `feat(doc_repository): meaning search without pgvector, so the library searches by meaning on the production database`
- `fix(agile): a finished card has a closed GitLab issue, and the board of GitLab shows the Closed list as its Done column`
- `refactor(ap): simplify proposal summary and allocation details`
- `chore(sync): ...`

Tipe yang umum dipakai: `feat`, `fix`, `refactor`, `chore`, `docs`, `perf`, `test`, `build`, `ci`, `style`, `revert`.  
`<scope>` biasanya diisi nama *Django app* atau modul yang disentuh (misalnya `ap`, `doc_repository`, `agile`, `project_finance`, `ship_monitor`).

## 2. Aturan Badan Pesan Commit (Body)

Berdasarkan `CLAUDE.md` bagian *"Pesan commit: dua kalimat pertama badan memuat yang mengena"*:

1. **Dua kalimat pertama** pada badan *commit* dibaca oleh `daily-log.py bahan` (dipotong pada kalimat terakhir yang selesai dalam 240 karakter).
2. Dua kalimat pertama harus menjelaskan:
   - **Apa yang berubah bagi pengguna**, dan
   - **Kenapa perubahan itu dilakukan**.
3. Detail implementasi, daftar file, dan catatan teknis diletakkan di paragraf berikutnya.
4. Untuk *commit* yang hanya menyentuh *hook*, dokumen, atau tes (yang tidak dicetak ke *daily log*), satu kalimat alasan sudah cukup.

## 3. Alur Merge Request / Pull Request

```mermaid
flowchart LR
    A["feat/* / fix/* (Worktree Lokal)"] -->|"./newfeat.sh --merge"| B["dev-<nama> (Branch Induk Developer)"]
    B -->|"Push & Buka MR/PR"| C["dev (Staging)"]
    C -->|"Merge Commit / Fast-Forward (NO Squash/Rebase)"| D["prod (Produksi)"]
```

- **Lokal (`feat/*` → `dev-<nama>`):** Dikerjakan di *worktree* via `./newfeat.sh`, lalu digabung ke `dev-<nama>` menggunakan `./newfeat.sh --merge`.
- **Integrasi (`dev-<nama>` → `dev`):** Push `dev-<nama>` ke remote, lalu buka Merge Request / Pull Request ke `dev`.
- **Rilis (`dev` → `prod`):** Harus menggunakan *merge commit* atau *fast-forward* (bukan *squash* atau *rebase*) agar lolos pemeriksaan job `source-branch` di `.gitlab-ci.yml`.
- **Izin Push:** Setiap satu kali `git push` memerlukan konfirmasi/izin tersendiri — jangan langsung *push* tanpa persetujuan.

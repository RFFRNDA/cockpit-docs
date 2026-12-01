# Methods (TaskRegisterCreateView)

| Method | Description |
| :--- | :--- |
| [adds_milestone](adds_milestone.md) | Opened from the Milestones tab's Add button, which sends `?is_milestone=1`. |
| [get_context_data](get_context_data.md) | Menambahkan judul halaman ('Tambah Milestone' atau 'Tambah Task Register') serta `extra_js` pengecekan nomor task ke konteks template. |
| [get_initial](get_initial.md) | Menetapkan nilai awal `is_milestone=True` apabila dibuka dari tombol tambah milestone. |
| [get_success_url](get_success_url.md) | Mengarahkan langsung ke milestone baru di tab Milestones bila dibuat dari tombol tambah milestone, atau mengikuti URL induk. |
| [tab_tujuan_aktif](tab_tujuan_aktif.md) | Mengembalikan tab `'milestones&milestone=<id>'` untuk milestone baru, `'milestones'` saat menambah milestone, atau `tab_tujuan`. |

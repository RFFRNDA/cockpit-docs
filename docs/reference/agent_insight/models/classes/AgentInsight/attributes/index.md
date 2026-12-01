# Attributes (AgentInsight)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [app_label](app_label.md) | - | Label aplikasi asal agent yang menerbitkan insight. |
| [body](body.md) | - | Muatan data JSON insight spesifik sesuai struktur masing-masing agent. |
| [created_at](created_at.md) | - | Waktu pembuatan insight di layanan Agent Monitoring. |
| [cursor](cursor.md) | - | Nilai kursor unik dari feed handoff yang sekaligus menjadi identitas baris insight. |
| [kesehatan](kesehatan.md) | - | Warna yang sudah diputuskan di seberang, kalau agent-nya mengirimnya. |
| [model_name](model_name.md) | - | Nama model LLM yang digunakan oleh agent untuk menyusun insight. |
| [provider](provider.md) | - | Nama penyedia layanan LLM yang menjalankan agent. |
| [pulled_at](pulled_at.md) | - | Waktu saat baris insight disalin ke database Cockpit. |
| [report_type](report_type.md) | - | Jenis laporan insight dengan nilai bawaan 'analysis'. |
| [summary](summary.md) | - | Ringkasan teks utama dari insight agent. |
| [target](target.md) | - | Pengenal target insight seperti kode proyek atau konstanta TARGET_ALL. |
| [TARGET_ALL](TARGET_ALL.md) | - | Konstanta nilai target untuk agent yang menulis satu baris insight mencakup seluruh proyek atau gudang. |
| [target_name](target_name.md) | - | Nama lengkap target insight yang diterima dari feed. |

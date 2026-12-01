# AgentInsight

Satu insight tentang satu target, pada satu waktu.

## Definition

- **Type:** Class
- **Namespace:** `agent_insight.models`
- **Bases:** `models.Model`

```python
class AgentInsight
```

## Remarks

Amplopnya (app_label, target, summary, provider, waktu) sama untuk semua
agent selamanya. `body` bentuknya milik agent yang menulisnya: agent SCM
mengirim kesehatan, resume 4M+1, temuan, rekomendasi, dan perubahan sejak
laporan sebelumnya; agent berikutnya boleh mengirim bentuk lain tanpa
mengubah tabel ini.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [app_label](attributes/app_label.md) | Label aplikasi asal agent yang menerbitkan insight. |
| [body](attributes/body.md) | Muatan data JSON insight spesifik sesuai struktur masing-masing agent. |
| [created_at](attributes/created_at.md) | Waktu pembuatan insight di layanan Agent Monitoring. |
| [cursor](attributes/cursor.md) | Nilai kursor unik dari feed handoff yang sekaligus menjadi identitas baris insight. |
| [kesehatan](attributes/kesehatan.md) | Warna yang sudah diputuskan di seberang, kalau agent-nya mengirimnya. |
| [model_name](attributes/model_name.md) | Nama model LLM yang digunakan oleh agent untuk menyusun insight. |
| [provider](attributes/provider.md) | Nama penyedia layanan LLM yang menjalankan agent. |
| [pulled_at](attributes/pulled_at.md) | Waktu saat baris insight disalin ke database Cockpit. |
| [report_type](attributes/report_type.md) | Jenis laporan insight dengan nilai bawaan 'analysis'. |
| [summary](attributes/summary.md) | Ringkasan teks utama dari insight agent. |
| [target](attributes/target.md) | Pengenal target insight seperti kode proyek atau konstanta TARGET_ALL. |
| [TARGET_ALL](attributes/TARGET_ALL.md) | Konstanta nilai target untuk agent yang menulis satu baris insight mencakup seluruh proyek atau gudang. |
| [target_name](attributes/target_name.md) | Nama lengkap target insight yang diterima dari feed. |

## Methods

| Method | Description |
| :--- | :--- |
| [as_of](methods/as_of.md) | The row one agent wrote at `moment`, as another agent quotes it (target None: any target); None when no row was written then, an older one being another reading. A minute's slack each side: the two sides write the same moment with their own precision. |
| [riwayat](methods/riwayat.md) | Insight sebelumnya untuk target yang sama, terbaru dulu. |
| [terbaru](methods/terbaru.md) | One agent's latest row for `target` (None: any target, as `as_of`), written at or before `before` when given: the highest cursor, for the reason `terbaru_per_target` gives. None before the first one. |
| [terbaru_per_target](methods/terbaru_per_target.md) | Keadaan sekarang: satu baris terbaru per (app_label, target). |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi metadata AgentInsight dengan urutan terbaru lebih dulu serta index pada (app_label, target, -created_at). |

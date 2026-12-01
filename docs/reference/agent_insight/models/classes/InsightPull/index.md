# InsightPull

Satu kali penarikan, berhasil maupun gagal.

## Definition

- **Type:** Class
- **Namespace:** `agent_insight.models`
- **Bases:** `models.Model`

```python
class InsightPull
```

## Remarks

Ada dua alasan tabel ini bukan kemewahan.

Pertama, **kursor tidak bisa diturunkan dari `AgentInsight`.** Baris yang
ditolak feed (laporannya sudah kena retensi di seberang) tetap memajukan
kursor tanpa meninggalkan insight; kalau kursornya dibaca dari `max(cursor)`
tabel insight, baris itu ditarik ulang tiap setengah jam selamanya.

Kedua, cron yang tidak jalan dan cron yang jalan lalu tidak menemukan apa-apa
terbaca sama di tabel insight: dua-duanya nol baris baru. Di sini keduanya
beda -- yang satu tidak punya baris sama sekali.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [ended_at](attributes/ended_at.md) | Waktu selesainya proses penarikan insight. |
| [error](attributes/error.md) | Pesan kesalahan apabila proses penarikan insight gagal. |
| [excluded](attributes/excluded.md) | Jumlah baris dari feed yang dilewati karena ditandai tidak lengkap. |
| [fetched](attributes/fetched.md) | Jumlah total baris insight yang diambil dari feed pada satu kali penarikan. |
| [from_cursor](attributes/from_cursor.md) | Nilai kursor awal saat penarikan feed dimulai. |
| [GAGAL](attributes/GAGAL.md) | Konstanta nilai status yang menandakan proses penarikan insight gagal. |
| [SELESAI](attributes/SELESAI.md) | Konstanta nilai status yang menandakan proses penarikan insight tuntas. |
| [source_reason](attributes/source_reason.md) | Alasan status kelayakan sumber feed yang dikirim oleh endpoint status handoff. |
| [source_usable](attributes/source_usable.md) | Penanda dari endpoint status handoff apakah data insight di sumber layak ditampilkan. |
| [started_at](attributes/started_at.md) | Waktu dimulainya proses penarikan insight. |
| [STATUS](attributes/STATUS.md) | Daftar pilihan status penarikan insight untuk field status. |
| [status](attributes/status_2.md) | Status akhir proses penarikan insight ('selesai' atau 'gagal'). |
| [stored](attributes/stored.md) | Jumlah baris insight baru yang berhasil disimpan ke database Cockpit. |
| [to_cursor](attributes/to_cursor.md) | Nilai kursor akhir yang dicapai pada penarikan feed. |

## Methods

| Method | Description |
| :--- | :--- |
| [kursor_terakhir](methods/kursor_terakhir.md) | Kursor tertinggi yang pernah tuntas ditarik. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi metadata InsightPull dengan urutan bawaan terbaru lebih dulu berdasarkan started_at. |

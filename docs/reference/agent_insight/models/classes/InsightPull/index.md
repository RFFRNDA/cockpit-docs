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
| [ended_at](attributes/ended_at.md) | - |
| [error](attributes/error.md) | - |
| [excluded](attributes/excluded.md) | - |
| [fetched](attributes/fetched.md) | - |
| [from_cursor](attributes/from_cursor.md) | - |
| [GAGAL](attributes/GAGAL.md) | - |
| [SELESAI](attributes/SELESAI.md) | - |
| [source_reason](attributes/source_reason.md) | - |
| [source_usable](attributes/source_usable.md) | - |
| [started_at](attributes/started_at.md) | - |
| [STATUS](attributes/STATUS.md) | - |
| [status](attributes/status_2.md) | - |
| [stored](attributes/stored.md) | - |
| [to_cursor](attributes/to_cursor.md) | - |

## Methods

| Method | Description |
| :--- | :--- |
| [kursor_terakhir](methods/kursor_terakhir.md) | Kursor tertinggi yang pernah tuntas ditarik. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |

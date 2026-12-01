# CardEvidence

A post of proof of work on a card, with the files it carries; a reply points at the post it answers.

## Definition

- **Type:** Class
- **Namespace:** `agile.kanban.models`
- **Bases:** `models.Model`

```python
class CardEvidence
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [author](attributes/author.md) | Relasi ke pengguna yang menulis pos bukti kerja atau balasan. |
| [body](attributes/body.md) | Isi teks keterangan bukti kerja atau balasan. |
| [created_at](attributes/created_at.md) | Waktu pembuatan pos bukti kerja yang diisi otomatis. |
| [issue](attributes/issue.md) | Relasi ke Issue Kanban tempat bukti kerja ditulis. |
| [mentor](attributes/mentor.md) | Relasi opsional ke pengguna mentor yang dimintai bantuan pada pos ini. |
| [reply_to](attributes/reply_to.md) | Relasi opsional ke pos CardEvidence utama jika entri ini merupakan balasan. |

## Methods

| Method | Description |
| :--- | :--- |
| [waiting_for_help](methods/waiting_for_help.md) | The posts that ask a mentor for help and have no answer yet: the one rule, for the board mark and the panel. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi metadata model untuk mengurutkan pos bukti berdasarkan created_at dan id. |

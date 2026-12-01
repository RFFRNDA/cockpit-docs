# CardAttachment

A file on a card: a screenshot, a document, a log.

## Definition

- **Type:** Class
- **Namespace:** `agile.kanban.models`
- **Bases:** `models.Model`

```python
class CardAttachment
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [created_at](attributes/created_at.md) | Waktu pengunggahan lampiran yang diisi otomatis saat dibuat. |
| [evidence](attributes/evidence.md) | Relasi opsional ke pos CardEvidence jika lampiran diunggah bersama bukti kerja. |
| [file](attributes/file.md) | Berkas lampiran card yang disimpan pada folder agile_card_attachments dengan validator dokumen bukti. |
| [filename](attributes/filename.md) | Properti yang mengembalikan nama berkas dasar dari path file lampiran. |
| [issue](attributes/issue.md) | Relasi ke Issue Kanban pemilik lampiran. |
| [kind](attributes/kind.md) | How the card shows it right away: an image, a web page (in an isolated frame) or a link. |
| [uploaded_by](attributes/uploaded_by.md) | Relasi ke pengguna yang mengunggah lampiran. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi metadata model untuk mengurutkan lampiran berdasarkan created_at dan id. |

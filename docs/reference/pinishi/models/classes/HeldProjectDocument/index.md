# HeldProjectDocument

A file sent over WhatsApp that waits for its sender to say which project, material or issue it is for.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.models`
- **Bases:** `models.Model`

```python
class HeldProjectDocument
```

## Remarks

Kept apart from the project's documents until then: nothing reaches a Documents tab unanswered. The file goes
with its row (`signals`); a document or a Diskusi message it becomes keeps a copy under its own folder.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [created_at](attributes/created_at.md) | Waktu penyimpanan sementara berkas yang diisi otomatis saat baris dibuat. |
| [file](attributes/file.md) | Berkas yang dikirim lewat WhatsApp dan disimpan sementara di folder `pinishi_wa_documents/`. |
| [filing](attributes/filing.md) | FK ke sesi pertanyaan `HeldDocumentFiling` yang menampung berkas ini. |
| [summary](attributes/summary.md) | Keterangan atau caption WhatsApp yang menyertai berkas. |
| [wa_message_id](attributes/wa_message_id.md) | ID unik pesan WhatsApp asal berkas. |

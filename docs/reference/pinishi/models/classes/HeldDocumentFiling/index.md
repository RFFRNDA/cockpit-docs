# HeldDocumentFiling

The question a sender is answering about the files they sent to the Document Agent: where do these go.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.models`
- **Bases:** `models.Model`

```python
class HeldDocumentFiling
```

## Remarks

One row per sender and WhatsApp chat (the constraint is what makes "the newest question wins"), read back only
for the same sender in the same chat. It holds the answers so far; the files wait in `HeldProjectDocument`.
A row is dropped after `secretary.sessions.GAP` of silence, and its files with it (`signals`).

## Attributes

| Attribute | Description |
| :--- | :--- |
| [author](attributes/author.md) | FK ke akun pengguna pengirim berkas melalui WhatsApp. |
| [chat_id](attributes/chat_id.md) | ID ruang obrolan WhatsApp sesuai penamaan `secretary.ChatSession.chat_id`. |
| [kind](attributes/kind.md) | Jenis target penempatan dokumen yang dipilih pengirim (`MATERIAL` atau `ISSUE`). |
| [obstacle](attributes/obstacle.md) | FK opsional ke `Obstacle` tujuan apabila dokumen ditujukan untuk suatu isu. |
| [options](attributes/options.md) | Daftar JSON berisi opsi berurutan (ID atau kode tahap) yang terakhir ditawarkan kepada pengirim. |
| [process_type](attributes/process_type.md) | Tahap pengadaan `BusinessProcess` opsional yang dipilih untuk dokumen batch material. |
| [project](attributes/project.md) | FK opsional ke `Project` yang dipilih untuk penempatan dokumen. |
| [purchasing_plan](attributes/purchasing_plan.md) | FK opsional ke `PurchasingPlan` tujuan apabila dokumen ditujukan untuk batch material. |
| [question](attributes/question.md) | Teks pertanyaan terakhir yang dikirimkan kepada pengirim agar dapat diulang jika jawaban tidak sesuai opsi. |
| [step](attributes/step.md) | Langkah alur tanya jawab saat ini berdasarkan pilihan `HeldDocumentFiling.Step`. |
| [target](attributes/target.md) | The batch or the issue chosen, by its kind; None before the choice or once it is deleted. |
| [updated_at](attributes/updated_at.md) | Waktu pembaruan terakhir yang diperbarui otomatis setiap kali pengirim menjawab. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Kind` | Pilihan `TextChoices` untuk jenis tujuan dokumen tertahan, yaitu batch material atau isu obstacle. |
| `Meta` | Konfigurasi `Meta` yang membatasi satu sesi pengisian per `(author, chat_id)` dan maksimal satu target antara `purchasing_plan` atau `obstacle`. |
| `Step` | Pilihan `TextChoices` untuk tahapan alur tanya jawab penempatan dokumen (`purpose`, `project`, `kind`, `target`, `confirm`). |

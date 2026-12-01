# ObstacleDocument

Supporting document for one issue: a vendor letter, a damage photo, minutes.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.models`
- **Bases:** `FileNamesMixin`, `models.Model`

```python
class ObstacleDocument
```

## Remarks

Not a `MaterialDocument`: an issue need not name a batch, and the evidence
for an issue belongs to the issue, not to whichever batch it mentions.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [created_at](attributes/created_at.md) | Waktu unggah dokumen yang diisi otomatis saat baris dibuat. |
| [file](attributes/file.md) | Berkas dokumen pendukung isu yang diunggah ke folder `pinishi_obstacle_documents/`. |
| [obstacle](attributes/obstacle.md) | FK ke `Obstacle` yang memiliki dokumen pendukung ini. |
| [summary](attributes/summary.md) | Keterangan atau ringkasan dokumen pendukung isu. |
| [uploaded_by](attributes/uploaded_by.md) | FK opsional ke akun pengguna pengunggah dokumen. |
| [wa_message_id](attributes/wa_message_id.md) | ID unik pesan WhatsApp asal dokumen, atau NULL jika diunggah langsung di Cockpit. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi `Meta` yang mengurutkan dokumen kendala dari yang paling baru dibuat. |

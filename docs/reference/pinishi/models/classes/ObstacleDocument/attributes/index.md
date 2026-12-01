# Attributes (ObstacleDocument)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [created_at](created_at.md) | - | Waktu unggah dokumen yang diisi otomatis saat baris dibuat. |
| [file](file.md) | - | Berkas dokumen pendukung isu yang diunggah ke folder `pinishi_obstacle_documents/`. |
| [obstacle](obstacle.md) | - | FK ke `Obstacle` yang memiliki dokumen pendukung ini. |
| [summary](summary.md) | - | Keterangan atau ringkasan dokumen pendukung isu. |
| [uploaded_by](uploaded_by.md) | - | FK opsional ke akun pengguna pengunggah dokumen. |
| [wa_message_id](wa_message_id.md) | - | ID unik pesan WhatsApp asal dokumen, atau NULL jika diunggah langsung di Cockpit. |

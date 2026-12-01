# Attributes (MaterialDocument)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [created_at](created_at.md) | - | Waktu unggah dokumen yang diisi otomatis saat baris dibuat. |
| [file](file.md) | - | Berkas dokumen material yang diunggah ke folder `pinishi_material_documents/` dengan validasi dokumen proyek. |
| [process_type](process_type.md) | - | Tahap `BusinessProcess` opsional tempat dokumen material ini diarsipkan. |
| [project](project.md) | - | Properti yang mengembalikan objek `Project` pemilik batch `purchasing_plan`. |
| [purchasing_plan](purchasing_plan.md) | - | FK ke batch `PurchasingPlan` yang memiliki dokumen ini. |
| [summary](summary.md) | - | Ringkasan atau keterangan teks dokumen material. |
| [updated_at](updated_at.md) | - | Waktu pembaruan terakhir dokumen yang diisi otomatis saat disimpan. |
| [uploaded_by](uploaded_by.md) | - | FK opsional ke akun pengguna yang mengunggah dokumen. |
| [wa_message_id](wa_message_id.md) | - | ID unik pesan WhatsApp asal dokumen, atau NULL jika diunggah langsung di Cockpit. |

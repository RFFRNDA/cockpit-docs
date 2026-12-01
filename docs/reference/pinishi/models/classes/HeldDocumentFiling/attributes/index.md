# Attributes (HeldDocumentFiling)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [author](author.md) | - | FK ke akun pengguna pengirim berkas melalui WhatsApp. |
| [chat_id](chat_id.md) | - | ID ruang obrolan WhatsApp sesuai penamaan `secretary.ChatSession.chat_id`. |
| [kind](kind.md) | - | Jenis target penempatan dokumen yang dipilih pengirim (`MATERIAL` atau `ISSUE`). |
| [obstacle](obstacle.md) | - | FK opsional ke `Obstacle` tujuan apabila dokumen ditujukan untuk suatu isu. |
| [options](options.md) | - | Daftar JSON berisi opsi berurutan (ID atau kode tahap) yang terakhir ditawarkan kepada pengirim. |
| [process_type](process_type.md) | - | Tahap pengadaan `BusinessProcess` opsional yang dipilih untuk dokumen batch material. |
| [project](project.md) | - | FK opsional ke `Project` yang dipilih untuk penempatan dokumen. |
| [purchasing_plan](purchasing_plan.md) | - | FK opsional ke `PurchasingPlan` tujuan apabila dokumen ditujukan untuk batch material. |
| [question](question.md) | - | Teks pertanyaan terakhir yang dikirimkan kepada pengirim agar dapat diulang jika jawaban tidak sesuai opsi. |
| [step](step.md) | - | Langkah alur tanya jawab saat ini berdasarkan pilihan `HeldDocumentFiling.Step`. |
| [target](target.md) | - | The batch or the issue chosen, by its kind; None before the choice or once it is deleted. |
| [updated_at](updated_at.md) | - | Waktu pembaruan terakhir yang diperbarui otomatis setiap kali pengirim menjawab. |

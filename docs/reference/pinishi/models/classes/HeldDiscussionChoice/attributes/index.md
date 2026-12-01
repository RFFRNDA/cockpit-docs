# Attributes (HeldDiscussionChoice)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [held](held.md) | - | FK ke pesan diskusi WhatsApp yang ditahan (`HeldDiscussionMessage`). |
| [own](own.md) | - | Penanda boolean apakah proyek pilihan ini termasuk daftar proyek milik pengirim. |
| [position](position.md) | - | Nomor urut pilihan proyek yang ditawarkan kepada pengirim pesan. |
| [project](project.md) | - | FK ke `Project` yang ditawarkan pada posisi pilihan ini. |
| [reply_to](reply_to.md) | - | FK opsional ke `ProjectDiscussionMessage` notifikasi yang sedang dibalas oleh pesan tertahan ini. |

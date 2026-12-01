# Attributes (HeldDiscussionMessage)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [author](author.md) | - | FK ke akun pengguna pengirim pesan WhatsApp. |
| [chat_id](chat_id.md) | - | ID ruang obrolan WhatsApp sesuai penamaan `secretary.ChatSession.chat_id`. |
| [created_at](created_at.md) | - | Waktu diterimanya pesan yang diindeks dan diisi otomatis saat baris dibuat. |
| [file](file.md) | - | Lampiran berkas opsional dari pesan WhatsApp yang disimpan di folder `pinishi_discussion/`. |
| [message](message.md) | - | Isi teks pesan WhatsApp yang ditahan. |
| [wa_message_id](wa_message_id.md) | - | ID unik pesan WhatsApp untuk mencegah penyimpanan ganda. |

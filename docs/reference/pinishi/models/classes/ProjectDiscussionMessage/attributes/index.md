# Attributes (ProjectDiscussionMessage)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [ATTACHED](ATTACHED.md) | - | Format teks penanda lampiran ('Lampiran {kinds}') saat pesan dikutip. |
| [author](author.md) | - | FK opsional ke akun pengguna penulis pesan diskusi. |
| [created_at](created_at.md) | - | Waktu pengiriman pesan yang diisi otomatis saat baris dibuat. |
| [edited_at](edited_at.md) | - | Waktu terakhir pesan disunting, atau NULL bila belum pernah diedit. |
| [message](message.md) | - | Isi teks pesan diskusi yang boleh kosong apabila disertai lampiran. |
| [needs_text](needs_text.md) | - | A message must say something unless it carries a file, as a picture or voice note is sent. |
| [project](project.md) | - | FK ke `Project` pemilik utas diskusi. |
| [reply_to](reply_to.md) | - | FK opsional ke pesan diskusi lain yang sedang dibalas. |
| [SNIPPET](SNIPPET.md) | - | Panjang maksimum karakter (120) untuk potongan teks kutipan pesan. |
| [snippet](snippet_2.md) | - | Properti yang merangkai ringkasan singkat teks pesan beserta label lampirannya untuk kutipan atau notifikasi. |
| [wa_message_id](wa_message_id.md) | - | ID unik pesan WhatsApp asal postingan, atau NULL jika dikirim dari Cockpit. |

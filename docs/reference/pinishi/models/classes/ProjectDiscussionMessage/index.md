# ProjectDiscussionMessage

Pesan obrolan tim di kartu Diskusi tab Overview, satu utas per project.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.models`
- **Bases:** `models.Model`

```python
class ProjectDiscussionMessage
```

## Remarks

Penulis disimpan sebagai FK: sisi bubble ditentukan dari penulisnya, dan
username yang berganti tidak boleh memindahkan pesan lama ke sisi orang lain.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [ATTACHED](attributes/ATTACHED.md) | Format teks penanda lampiran ('Lampiran {kinds}') saat pesan dikutip. |
| [author](attributes/author.md) | FK opsional ke akun pengguna penulis pesan diskusi. |
| [created_at](attributes/created_at.md) | Waktu pengiriman pesan yang diisi otomatis saat baris dibuat. |
| [edited_at](attributes/edited_at.md) | Waktu terakhir pesan disunting, atau NULL bila belum pernah diedit. |
| [message](attributes/message.md) | Isi teks pesan diskusi yang boleh kosong apabila disertai lampiran. |
| [needs_text](attributes/needs_text.md) | A message must say something unless it carries a file, as a picture or voice note is sent. |
| [project](attributes/project.md) | FK ke `Project` pemilik utas diskusi. |
| [reply_to](attributes/reply_to.md) | FK opsional ke pesan diskusi lain yang sedang dibalas. |
| [SNIPPET](attributes/SNIPPET.md) | Panjang maksimum karakter (120) untuk potongan teks kutipan pesan. |
| [snippet](attributes/snippet_2.md) | Properti yang merangkai ringkasan singkat teks pesan beserta label lampirannya untuk kutipan atau notifikasi. |
| [wa_message_id](attributes/wa_message_id.md) | ID unik pesan WhatsApp asal postingan, atau NULL jika dikirim dari Cockpit. |

# HeldDiscussionMessage

A WhatsApp message the Diskusi Agent holds until its sender says which project it is for.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.models`
- **Bases:** `models.Model`

```python
class HeldDiscussionMessage
```

## Remarks

One row per held WhatsApp message, read back only for the same sender in the same chat, so one person's
"ya" never releases another's. Past `discussion_agent.HOLD_FOR` a row loses its file, and goes when its
sender writes again and is told it was not sent. A file goes with its row (`signals`).

## Attributes

| Attribute | Description |
| :--- | :--- |
| [author](attributes/author.md) | FK ke akun pengguna pengirim pesan WhatsApp. |
| [chat_id](attributes/chat_id.md) | ID ruang obrolan WhatsApp sesuai penamaan `secretary.ChatSession.chat_id`. |
| [created_at](attributes/created_at.md) | Waktu diterimanya pesan yang diindeks dan diisi otomatis saat baris dibuat. |
| [file](attributes/file.md) | Lampiran berkas opsional dari pesan WhatsApp yang disimpan di folder `pinishi_discussion/`. |
| [message](attributes/message.md) | Isi teks pesan WhatsApp yang ditahan. |
| [wa_message_id](attributes/wa_message_id.md) | ID unik pesan WhatsApp untuk mencegah penyimpanan ganda. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi `Meta` yang menambahkan indeks database pada kolom `author` dan `chat_id`. |

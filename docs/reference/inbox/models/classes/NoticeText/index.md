# NoticeText

What an admin wrote for one notice (`inbox.notices.Notice`), in place of the words the code has.

## Definition

- **Type:** Class
- **Namespace:** `inbox.models`
- **Bases:** `models.Model`

```python
class NoticeText
```

## Remarks

A blank field says what the code says. The row of a notice is made when the admin list is opened, so every notice
declared is there to edit; a row whose key no sender declares any more is ignored. `key` is the key the sender
declared. What may be typed is checked by the admin form (`inbox.admin`), and `inbox.notices.in_force` leaves unused
whatever it could not fill in.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [body](attributes/body.md) | Teks isi notifikasi pengganti yang ditulis admin, atau string kosong bila memakai teks bawaan kode. |
| [key](attributes/key.md) | Kunci unik identifikasi notifikasi sepanjang maksimal 100 karakter sesuai deklarasi pengirim. |
| [title](attributes/title.md) | Teks judul notifikasi pengganti yang ditulis admin, atau string kosong bila memakai judul bawaan kode. |

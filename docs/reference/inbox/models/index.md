# inbox.models

Kotak masuk bersama: satu pemberitahuan untuk satu orang.

## Definition

- **Type:** Module
- **Module:** Inbox
- **Namespace:** `inbox.models`

## Remarks

App ini tidak tahu siapa pengirimnya. App lain memanggil `inbox.api.kirim` dengan
judul, pesan, dan tujuan yang sudah jadi; `inbox` tidak mengimpor satu pun app
pengirim, jadi panahnya satu arah dan app ini bisa dipakai pengirim berikutnya
tanpa disentuh.

In-app, and WhatsApp for whoever has a number and has not switched the kind off
(`inbox.api.kirim`, `WhatsAppOptOut`); no email. The
reason is an answer already given to the pentest report (*host header
injection* rests on this application sending no email);`ship_monitor.tests.test_pentest_claims` guards it. The WhatsApp link is built
from `COCKPIT_PUBLIC_URL`, never from a request's host. Adding email is a
review of that answer with the repo owner, not work in this app.

## Classes

| Class | Description |
| :--- | :--- |
| [NoticeText](classes/NoticeText/index.md) | What an admin wrote for one notice (`inbox.notices.Notice`), in place of the words the code has. |
| [Notification](classes/Notification/index.md) | Satu pemberitahuan untuk satu penerima. |
| [WhatsAppOptOut](classes/WhatsAppOptOut/index.md) | One kind of notice (`inbox.kinds`) one person does not want texted to their WhatsApp. |

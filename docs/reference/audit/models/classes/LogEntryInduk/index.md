# LogEntryInduk

Satu induk dari satu baris audit log: objek yang "memuat" objek yang berubah.

## Definition

- **Type:** Class
- **Namespace:** `audit.models`
- **Bases:** `models.Model`

```python
class LogEntryInduk
```

## Remarks

Baris log milik `auditlog` dan tidak bisa ditambahi kolom tanpa mengubah
tabel pihak ketiga, jadi hubungannya ke induk tinggal di tabel sendiri: satu
baris per (baris log, induk). Induknya transitif -- log sebuah cucu punya
baris untuk anaknya dan untuk kakeknya sekaligus -- sehingga membaca riwayat
satu objek tetap satu filter. Aturan siapa yang jadi induk dan cara
mengisinya di :mod:`audit.induk`.

Induk ditunjuk dengan ``(content_type, object_pk)``, bukan FK, karena
induknya bisa sudah dihapus sementara baris log-nya harus tetap terhubung
ke sana -- persis alasan `auditlog` sendiri menyimpan ``object_pk`` sebagai
teks.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [content_type](attributes/content_type.md) | Relasi ForeignKey ke ContentType yang mengidentifikasi tipe model objek induk. |
| [log_entry](attributes/log_entry.md) | Relasi ForeignKey ke baris auditlog.LogEntry yang ditautkan dengan objek induknya. |
| [object_pk](attributes/object_pk.md) | Nilai primary key objek induk yang disimpan sebagai teks agar tetap terhubung meskipun objek induknya sudah dihapus. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi metadata model LogEntryInduk berupa unique constraint (log_entry, content_type, object_pk) dan indeks (content_type, object_pk). |

# Attributes (ErpPartner)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [name](name.md) | - | Nama partner ERP (`res_partner`) yang disinkronkan dan disimpan untuk tampilan. |
| [objects](objects.md) | - | Manager bawaan `ErpPartner` yang menggunakan `GuardedQuerySet`. |
| [source_id](source_id.md) | - | ID unik record `res_partner` pada sistem ERP. |
| [synced_at](synced_at.md) | - | Timestamp pembaruan terakhir data partner ini oleh proses sync. |
| [tax_number](tax_number.md) | - | Nomor NPWP partner hasil pembersihan (15 atau 16 digit), atau string kosong bila tidak valid. |

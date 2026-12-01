# Attributes (ErpAccount)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [code](code.md) | - | CharField kode akun buku besar dari chart of accounts ERP. |
| [display_name](display_name.md) | - | The name with long digit runs (bank account numbers) cut to their last four, for screens and alerts. |
| [erp_id](erp_id.md) | - | BigIntegerField unik ID akun pada chart of accounts ERP. |
| [group](group.md) | - | CharField opsional kelompok akun ERP (`ACCOUNT_GROUPS`). |
| [name](name.md) | - | CharField nama akun buku besar dari ERP. |
| [named_closed](named_closed.md) | - | The name says closed while ERP still holds the account active: worth a word before it is ticked. |
| [retired](retired.md) | - | BooleanField penanda apakah akun sudah dinonaktifkan atau hilang dari sinkronisasi ERP. |
| [sensitive](sensitive.md) | - | BooleanField penanda akun sensitif yang dicentang peninjau dan dipertahankan lintas sinkronisasi. |
| [synced_at](synced_at.md) | - | DateTimeField waktu sinkronisasi terakhir baris akun dari ERP. |

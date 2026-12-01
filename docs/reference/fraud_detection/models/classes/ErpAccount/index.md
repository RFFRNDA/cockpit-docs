# ErpAccount

One account of ERP's chart of accounts, synced; `sensitive` is ours and survives every sync.

## Definition

- **Type:** Class
- **Namespace:** `fraud_detection.models`
- **Bases:** `models.Model`

```python
class ErpAccount
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [code](attributes/code.md) | CharField kode akun buku besar dari chart of accounts ERP. |
| [display_name](attributes/display_name.md) | The name with long digit runs (bank account numbers) cut to their last four, for screens and alerts. |
| [erp_id](attributes/erp_id.md) | BigIntegerField unik ID akun pada chart of accounts ERP. |
| [group](attributes/group.md) | CharField opsional kelompok akun ERP (`ACCOUNT_GROUPS`). |
| [name](attributes/name.md) | CharField nama akun buku besar dari ERP. |
| [named_closed](attributes/named_closed.md) | The name says closed while ERP still holds the account active: worth a word before it is ticked. |
| [retired](attributes/retired.md) | BooleanField penanda apakah akun sudah dinonaktifkan atau hilang dari sinkronisasi ERP. |
| [sensitive](attributes/sensitive.md) | BooleanField penanda akun sensitif yang dicentang peninjau dan dipertahankan lintas sinkronisasi. |
| [synced_at](attributes/synced_at.md) | DateTimeField waktu sinkronisasi terakhir baris akun dari ERP. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi urutan default berdasarkan `code` dan `erp_id`. |

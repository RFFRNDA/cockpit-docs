# WhatsAppOptOut

One kind of notice (`inbox.kinds`) one person does not want texted to their WhatsApp.

## Definition

- **Type:** Class
- **Namespace:** `inbox.models`
- **Bases:** `models.Model`

```python
class WhatsAppOptOut
```

## Remarks

A kind is on until a row says otherwise, so the table holds only what people switched off. `kind` is the key a
sender declared; a row whose kind no sender declares any more is ignored, and nothing is lost by leaving it.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [kind](attributes/kind.md) | Kunci jenis notifikasi sepanjang maksimal 100 karakter yang dimatikan pengiriman WhatsApp-nya oleh pengguna. |
| [user](attributes/user.md) | Relasi ForeignKey ke user yang menonaktifkan pengiriman WhatsApp untuk jenis notifikasi tersebut. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Menetapkan UniqueConstraint pada pasangan user dan kind dengan nama inbox_whatsapp_optout_once. |

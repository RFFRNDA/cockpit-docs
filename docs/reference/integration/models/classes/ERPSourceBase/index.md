# ERPSourceBase

Fields every origin marker shares: `source_table`, `source_id`, `synced_at`.

## Definition

- **Type:** Class
- **Namespace:** `integration.models`
- **Bases:** `models.Model`

```python
class ERPSourceBase
```

## Remarks

One marker table per target model rather than one generic table, so each
marker has a typed FK to its target. Only what the markers share lives
here: the source table, the row id there, and when the marker was written.
The target's FK and the marker's unique key are declared by each marker.

Baris model target yang **tidak** punya penanda adalah baris yang diisi
manusia -- lewat CSV, admin, atau form -- dan ETL tidak pernah boleh
menyentuhnya. Itulah pertanyaan yang tidak bisa dijawab `update_or_create`
biasa, dan alasan tabel penanda ini ada terpisah dari kolomnya sendiri.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [objects](attributes/objects.md) | Manager model berbasis GuardedQuerySet untuk membatasi akses baca baris hasil Sync ERP. |
| [source_id](attributes/source_id.md) | Primary key baris pada tabel sumber ERP bertipe BigIntegerField. |
| [source_table](attributes/source_table.md) | Nama tabel sumber pada ERP sepanjang maksimal 100 karakter tempat asal baris berasal. |
| [synced_at](attributes/synced_at.md) | Waktu Sync penanda asal baris ERP yang diperbarui otomatis setiap kali disimpan. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Menandai ERPSourceBase sebagai model abstract Django agar tidak membuat tabel tersendiri. |

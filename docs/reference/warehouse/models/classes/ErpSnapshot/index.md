# ErpSnapshot

One ERP read the Warehouse pages share.

## Definition

- **Type:** Class
- **Namespace:** `warehouse.models`
- **Bases:** `models.Model`

```python
class ErpSnapshot
```

## Remarks

`refresh_warehouse_snapshot` writes the row from cron, and the pages read it, so a visitor does not wait for
ERP. One row per key; `payload` is the whole read, encoded by `warehouse.snapshot_store`.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [key](attributes/key.md) | Kunci string unik pengidentifikasi snapshot bacaan ERP pada modul Warehouse. |
| [payload](attributes/payload.md) | Data JSON berisi hasil pembacaan snapshot ERP yang dikodekan oleh `warehouse.snapshot_store`. |
| [read_at](attributes/read_at.md) | Timestamp waktu pengambilan snapshot ERP dari sumbernya. |

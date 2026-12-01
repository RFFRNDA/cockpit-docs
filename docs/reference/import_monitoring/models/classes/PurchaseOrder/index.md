# PurchaseOrder

Purchase Order Monitoring Model (Module 2).

## Definition

- **Type:** Class
- **Namespace:** `import_monitoring.models`
- **Bases:** `models.Model`

```python
class PurchaseOrder
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [incoterm](attributes/incoterm.md) | Kode incoterm pengiriman kargo internasional sesuai `INCOTERM_CHOICES`. |
| [INCOTERM_CHOICES](attributes/INCOTERM_CHOICES.md) | Daftar pilihan incoterm pengiriman barang internasional untuk PO impor. |
| [material](attributes/material.md) | Nama material atau komponen pada Purchase Order impor. |
| [po](attributes/po.md) | Kode atau nomor unik Purchase Order. |
| [priority](attributes/priority.md) | Tingkat prioritas PO sesuai `PRIORITY_CHOICES` dengan bawaan `'Normal'`. |
| [PRIORITY_CHOICES](attributes/PRIORITY_CHOICES.md) | Daftar pilihan tingkat prioritas PO antara `'Critical'`, `'High'`, dan `'Normal'`. |
| [qty](attributes/qty.md) | Jumlah unit material yang dipesan pada PO. |
| [stage](attributes/stage.md) | Name of the stage the PO is at. |
| [stage_index](attributes/stage_index.md) | Indeks posisi tahapan workflow PO saat ini pada rentang 0 sampai `LAST_STAGE`. |
| [supplier](attributes/supplier.md) | Relasi ForeignKey ke `Supplier` penyedia PO ini. |
| [vessel](attributes/vessel.md) | Nama kapal pengangkut atau keterangan kargo pengiriman. |

## Methods

| Method | Description |
| :--- | :--- |
| [calculate_status](methods/calculate_status.md) | The logistics status, read from the schedules each time (planned vs actual dates); it is not stored. If any stage has actual_date > planned_date, or is overdue (planned_date < today without actual_date), it is 'Delayed'. If any pending stage has planned_date == today, it is 'Potentially Delayed'. Otherwise, it is 'On Time'. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |

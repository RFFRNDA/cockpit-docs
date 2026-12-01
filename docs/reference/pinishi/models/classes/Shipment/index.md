# Shipment

Satu pengiriman dari sebuah batch material.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.models`
- **Bases:** `models.Model`

```python
class Shipment
```

## Remarks

Ada batch yang datang sekali dan ada yang dicicil, dan yang dicicil tidak
bisa dinyatakan oleh satu kolom tanggal: "Shipment 1 tiba September,
Shipment 2 masih rencana" butuh dua tanggal rencana dan dua tanggal tiba.

This is the only place an arrival is recorded: a batch delivered at once
has one shipment. The batch's own `actual_end` column answered the same
question for batches without rows here and was dropped in 0053.

Yang TIDAK bisa dijawab tabel ini: berapa banyak barang yang sudah datang.
Tidak ada kolom kuantitas di mana pun, jadi "1 dari 2" berarti satu
pengiriman dari dua, bukan separuh volumenya.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [actual_date](attributes/actual_date.md) | Tanggal aktual kedatangan pengiriman material di galangan PT PAL. |
| [chain_percent](attributes/chain_percent.md) | Properti yang menghitung persentase posisi progres rantai tahap pengiriman ini. |
| [has_arrived](attributes/has_arrived.md) | Properti boolean yang bernilai benar apabila `actual_date` sudah terisi. |
| [is_overdue](attributes/is_overdue.md) | Properti boolean yang menandakan pengiriman melewati tanggal pakai dan belum tiba. |
| [note](attributes/note.md) | Catatan tambahan opsional mengenai pengiriman ini. |
| [planned_date](attributes/planned_date.md) | Tanggal rencana perkiraan kedatangan (`ETA PAL`) pengiriman. |
| [procurement_path](attributes/procurement_path.md) | Properti yang memanggil `purchasing_plan.shipment_path(self)` untuk merangkai status seluruh tahap pengiriman ini. |
| [project_id](attributes/project_id.md) | Properti yang mengembalikan `project_id` dari `purchasing_plan` induknya. |
| [purchasing_plan](attributes/purchasing_plan.md) | FK ke batch `PurchasingPlan` yang memiliki pengiriman ini. |
| [seq](attributes/seq.md) | Nomor urut pengiriman di dalam satu batch material. |
| [stage_now](attributes/stage_now.md) | Properti yang mengembalikan label tahap `BusinessProcess` yang sedang berjalan pada pengiriman ini. |
| [use_label](attributes/use_label.md) | How the line under a batch target and the AI comparison name this shipment's own use date. |
| [used_date](attributes/used_date.md) | Properti yang mengembalikan `used_target_date` pengiriman, atau `sequence_used_target_date` milik batch bila kosong. |
| [used_target_date](attributes/used_target_date.md) | Tanggal target pemakaian khusus untuk pengiriman ini secara opsional. |

## Methods

| Method | Description |
| :--- | :--- |
| [days_late](methods/days_late.md) | Days `used_date` is behind `today` while the goods have not arrived, else 0. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi `Meta` yang mengurutkan pengiriman menurut `seq` dan mewajibkan keunikan pasangan `purchasing_plan` dan `seq`. |

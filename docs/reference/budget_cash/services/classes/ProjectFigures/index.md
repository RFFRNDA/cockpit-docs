# ProjectFigures

Dataclass agregat seluruh angka biaya, anggaran, kelompok WBS, dan kebutuhan material satu proyek.

## Definition

- **Type:** Class
- **Namespace:** `budget_cash.services`

```python
class ProjectFigures(groups: list[WbsGroup], project_bucket: AccountRow | None, rows: list[AccountRow], last_sync: object = None)
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [actual](attributes/actual.md) | Total realisasi biaya seluruh akun kontrol proyek dalam IDR. |
| [adjustments](attributes/adjustments.md) | Total nilai penyesuaian anggaran (`addition_idr + switched_idr`) dari seluruh baris IPP beranggaran. |
| [budgeted](attributes/budgeted.md) | Property daftar `AccountRow` yang berasal dari baris IPP resmi (non-unallocated). |
| [cb](attributes/cb.md) | Total current budget seluruh baris IPP beranggaran proyek dalam IDR. |
| [committed](attributes/committed.md) | Total komitmen PO seluruh akun kontrol proyek termasuk wadah unallocated dalam IDR. |
| [eac](attributes/eac.md) | Total batas bawah EAC seluruh baris IPP beranggaran dalam IDR. |
| [etc](attributes/etc.md) | Total Estimate to Complete seluruh baris IPP beranggaran dalam IDR. |
| [etc_from_forecast](attributes/etc_from_forecast.md) | Jumlah baris IPP beranggaran yang menggunakan nilai ramalan akhir material. |
| [etc_months](attributes/etc_months.md) | The cost to end of the project by month, earliest first and the unscheduled last. |
| [forecast_over](attributes/forecast_over.md) | Daftar `AccountRow` beranggaran yang ramalan akhir materialnya melampaui anggaran. |
| [groups](attributes/groups.md) | Daftar `WbsGroup` yang mengelompokkan baris IPP dan wadah `unallocated_wbs` per WBS. |
| [headroom](attributes/headroom.md) | Total sisa anggaran (`headroom`) seluruh baris IPP beranggaran dalam IDR. |
| [ipp](attributes/ipp.md) | Total anggaran dasar IPP seluruh baris beranggaran proyek dalam IDR. |
| [last_sync](attributes/last_sync.md) | Timestamp `synced_at` terbaru di antara akun kontrol proyek, atau `None`. |
| [material_cb](attributes/material_cb.md) | Total current budget baris-baris IPP yang memiliki rincian kebutuhan material. |
| [material_headroom](attributes/material_headroom.md) | Total sisa anggaran (`headroom`) baris-baris IPP yang memiliki rincian kebutuhan material. |
| [material_line_count](attributes/material_line_count.md) | Jumlah total baris `MaterialNeed` pada seluruh akun kontrol proyek. |
| [material_planned_t](attributes/material_planned_t.md) | Total berat rencana seluruh kebutuhan material proyek dalam satuan ton. |
| [material_rows](attributes/material_rows.md) | Daftar `AccountRow` proyek yang memiliki data kebutuhan material. |
| [material_short_t](attributes/material_short_t.md) | Total kekurangan berat material proyek yang belum dipesan dalam satuan ton. |
| [material_unfilled](attributes/material_unfilled.md) | Jumlah baris material proyek yang masih memiliki sisa kuantitas belum dipesan (`short_qty > 0`). |
| [materials_weighed](attributes/materials_weighed.md) | Property boolean yang bernilai `True` jika seluruh baris material proyek memiliki data berat kg. |
| [next_orders](attributes/next_orders.md) | Every material still short, PO due soonest first: overdue ones lead by being earliest, undated ones close. |
| [order_now](attributes/order_now.md) | Daftar pasangan `(AccountRow, MaterialNeed)` yang memiliki anjuran pesan sekarang (`ORDER_NOW`). |
| [overcommitted](attributes/overcommitted.md) | Daftar `AccountRow` beranggaran yang komitmennya melampaui anggaran. |
| [plan_columns](attributes/plan_columns.md) | January of this year to December of next, each year closed by its total. |
| [planned_by_month](attributes/planned_by_month.md) | Agregat nilai rencana kebutuhan material per bulan dari seluruh grup WBS proyek. |
| [planned_total](attributes/planned_total.md) | Total nilai rupiah rencana kebutuhan material proyek di seluruh periode. |
| [project_bucket](attributes/project_bucket.md) | Baris `AccountRow` untuk wadah `unallocated_project`, atau `None` jika tidak ada. |
| [received_in_full](attributes/received_in_full.md) | Jumlah baris material proyek yang sudah diterima penuh (`RECEIVED_FULL`). |
| [rows](attributes/rows.md) | Daftar seluruh `AccountRow` milik proyek termasuk wadah unallocated. |
| [stages](attributes/stages.md) | `unreceived` split by the step each is at, in the order the steps happen, so the steps add up to the list. |
| [unallocated_committed](attributes/unallocated_committed.md) | Total nilai komitmen pada wadah unallocated (proyek dan WBS) dalam IDR. |
| [unallocated_pct](attributes/unallocated_pct.md) | Persentase komitmen unallocated terhadap total komitmen proyek. |
| [unreceived](attributes/unreceived.md) | Every material not yet all received, soonest due first: overdue ones lead by being earliest, undated ones close. |
| [vac](attributes/vac.md) | Variance at Completion proyek yang dihitung dari selisih `cb - eac`. |
| [without_materials](attributes/without_materials.md) | Daftar `AccountRow` beranggaran yang tidak memiliki catatan kebutuhan material. |

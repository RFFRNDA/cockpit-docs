# Attributes (ProjectFigures)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [actual](actual.md) | - | Total realisasi biaya seluruh akun kontrol proyek dalam IDR. |
| [adjustments](adjustments.md) | - | Total nilai penyesuaian anggaran (`addition_idr + switched_idr`) dari seluruh baris IPP beranggaran. |
| [budgeted](budgeted.md) | - | Property daftar `AccountRow` yang berasal dari baris IPP resmi (non-unallocated). |
| [cb](cb.md) | - | Total current budget seluruh baris IPP beranggaran proyek dalam IDR. |
| [committed](committed.md) | - | Total komitmen PO seluruh akun kontrol proyek termasuk wadah unallocated dalam IDR. |
| [eac](eac.md) | - | Total batas bawah EAC seluruh baris IPP beranggaran dalam IDR. |
| [etc](etc.md) | - | Total Estimate to Complete seluruh baris IPP beranggaran dalam IDR. |
| [etc_from_forecast](etc_from_forecast.md) | - | Jumlah baris IPP beranggaran yang menggunakan nilai ramalan akhir material. |
| [etc_months](etc_months.md) | `list[tuple[date \| None, Decimal]]` | The cost to end of the project by month, earliest first and the unscheduled last. |
| [forecast_over](forecast_over.md) | - | Daftar `AccountRow` beranggaran yang ramalan akhir materialnya melampaui anggaran. |
| [groups](groups.md) | `list[WbsGroup]` | Daftar `WbsGroup` yang mengelompokkan baris IPP dan wadah `unallocated_wbs` per WBS. |
| [headroom](headroom.md) | - | Total sisa anggaran (`headroom`) seluruh baris IPP beranggaran dalam IDR. |
| [ipp](ipp.md) | - | Total anggaran dasar IPP seluruh baris beranggaran proyek dalam IDR. |
| [last_sync](last_sync.md) | `object` | Timestamp `synced_at` terbaru di antara akun kontrol proyek, atau `None`. |
| [material_cb](material_cb.md) | - | Total current budget baris-baris IPP yang memiliki rincian kebutuhan material. |
| [material_headroom](material_headroom.md) | - | Total sisa anggaran (`headroom`) baris-baris IPP yang memiliki rincian kebutuhan material. |
| [material_line_count](material_line_count.md) | - | Jumlah total baris `MaterialNeed` pada seluruh akun kontrol proyek. |
| [material_planned_t](material_planned_t.md) | - | Total berat rencana seluruh kebutuhan material proyek dalam satuan ton. |
| [material_rows](material_rows.md) | - | Daftar `AccountRow` proyek yang memiliki data kebutuhan material. |
| [material_short_t](material_short_t.md) | - | Total kekurangan berat material proyek yang belum dipesan dalam satuan ton. |
| [material_unfilled](material_unfilled.md) | - | Jumlah baris material proyek yang masih memiliki sisa kuantitas belum dipesan (`short_qty > 0`). |
| [materials_weighed](materials_weighed.md) | - | Property boolean yang bernilai `True` jika seluruh baris material proyek memiliki data berat kg. |
| [next_orders](next_orders.md) | - | Every material still short, PO due soonest first: overdue ones lead by being earliest, undated ones close. |
| [order_now](order_now.md) | - | Daftar pasangan `(AccountRow, MaterialNeed)` yang memiliki anjuran pesan sekarang (`ORDER_NOW`). |
| [overcommitted](overcommitted.md) | - | Daftar `AccountRow` beranggaran yang komitmennya melampaui anggaran. |
| [plan_columns](plan_columns.md) | `list[PlanColumn]` | January of this year to December of next, each year closed by its total. |
| [planned_by_month](planned_by_month.md) | - | Agregat nilai rencana kebutuhan material per bulan dari seluruh grup WBS proyek. |
| [planned_total](planned_total.md) | - | Total nilai rupiah rencana kebutuhan material proyek di seluruh periode. |
| [project_bucket](project_bucket.md) | `AccountRow \| None` | Baris `AccountRow` untuk wadah `unallocated_project`, atau `None` jika tidak ada. |
| [received_in_full](received_in_full.md) | - | Jumlah baris material proyek yang sudah diterima penuh (`RECEIVED_FULL`). |
| [rows](rows.md) | `list[AccountRow]` | Daftar seluruh `AccountRow` milik proyek termasuk wadah unallocated. |
| [stages](stages.md) | `list[StageGroup]` | `unreceived` split by the step each is at, in the order the steps happen, so the steps add up to the list. |
| [unallocated_committed](unallocated_committed.md) | - | Total nilai komitmen pada wadah unallocated (proyek dan WBS) dalam IDR. |
| [unallocated_pct](unallocated_pct.md) | - | Persentase komitmen unallocated terhadap total komitmen proyek. |
| [unreceived](unreceived.md) | - | Every material not yet all received, soonest due first: overdue ones lead by being earliest, undated ones close. |
| [vac](vac.md) | - | Variance at Completion proyek yang dihitung dari selisih `cb - eac`. |
| [without_materials](without_materials.md) | - | Daftar `AccountRow` beranggaran yang tidak memiliki catatan kebutuhan material. |

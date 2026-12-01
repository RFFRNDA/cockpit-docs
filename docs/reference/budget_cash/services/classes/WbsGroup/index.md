# WbsGroup

Dataclass pengelompokan baris `AccountRow` berdasarkan satu node WBS beserta agregat anggaran dan progresnya.

## Definition

- **Type:** Class
- **Namespace:** `budget_cash.services`

```python
class WbsGroup(code: str, name: str, rows: list[AccountRow] = list(), node: object = None)
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [actual](attributes/actual.md) | Total realisasi biaya seluruh baris dalam kelompok WBS ini dalam IDR. |
| [cb](attributes/cb.md) | Total current budget baris IPP beranggaran dalam kelompok WBS ini dalam IDR. |
| [code](attributes/code.md) | Kode WBS kelompok atau ID fallback jika node WBS belum tersinkronisasi. |
| [committed](attributes/committed.md) | Total komitmen PO seluruh baris dalam kelompok WBS ini dalam IDR. |
| [eac](attributes/eac.md) | Total batas bawah EAC baris IPP beranggaran dalam kelompok WBS ini dalam IDR. |
| [earned](attributes/earned.md) | The current budget times the WBS progress: the value of the work done so far. |
| [etc](attributes/etc.md) | Total Estimate to Complete baris IPP beranggaran dalam kelompok WBS ini dalam IDR. |
| [has_actuals](attributes/has_actuals.md) | Property boolean yang bernilai `True` jika `node` memiliki minimal satu nilai aktual, jam kerja, atau progres. |
| [headroom](attributes/headroom.md) | Total sisa anggaran (`headroom`) baris IPP beranggaran dalam kelompok WBS ini dalam IDR. |
| [line_count](attributes/line_count.md) | Jumlah baris IPP resmi (non-unallocated) di dalam kelompok WBS ini. |
| [material_cb](attributes/material_cb.md) | Total current budget baris-baris material di dalam kelompok WBS ini. |
| [material_rows](attributes/material_rows.md) | Daftar `AccountRow` dalam kelompok WBS ini yang memiliki data kebutuhan material. |
| [name](attributes/name.md) | Nama pekerjaan WBS atau penanda jika node WBS belum dimuat. |
| [needs_attention](attributes/needs_attention.md) | Property boolean yang bernilai `True` jika ada baris yang overcommitted atau berstatus unallocated. |
| [node](attributes/node.md) | Objek `WBSNode` hasil sinkronisasi untuk kelompok ini, atau `None` jika belum ada. |
| [planned_by_month](attributes/planned_by_month.md) | Agregat nilai rencana kebutuhan material per bulan untuk seluruh baris material di kelompok WBS ini. |
| [planned_total](attributes/planned_total.md) | Total nilai rupiah rencana kebutuhan material pada kelompok WBS ini. |
| [rows](attributes/rows.md) | Daftar objek `AccountRow` yang termasuk dalam kelompok WBS ini. |

## Methods

| Method | Description |
| :--- | :--- |
| [etc_by_month](methods/etc_by_month.md) | Menggabungkan sebaran `etc` bulanan dari seluruh `AccountRow` dalam kelompok WBS ini. |

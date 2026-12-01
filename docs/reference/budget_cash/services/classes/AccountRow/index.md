# AccountRow

Dataclass ringkasan anggaran, komitmen, realisasi, headroom, EAC, dan data material untuk satu `ControlAccount`.

## Definition

- **Type:** Class
- **Namespace:** `budget_cash.services`

```python
class AccountRow(account: ControlAccount, committed: Decimal, actual: Decimal, cb: Decimal | None = None, headroom: Decimal | None = None, eac: Decimal | None = None, materials: object = None)
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [account](attributes/account.md) | Instance `ControlAccount` yang diwakili oleh baris ringkasan ini. |
| [actual](attributes/actual.md) | Total realisasi biaya (vendor bill ter-posting) dalam IDR untuk akun kontrol ini. |
| [cb](attributes/cb.md) | Current budget baris IPP dalam IDR, atau `None` untuk wadah unallocated. |
| [committed](attributes/committed.md) | Total komitmen PO yang disetujui dalam IDR untuk akun kontrol ini. |
| [eac](attributes/eac.md) | Batas bawah Estimate at Completion dalam IDR, atau `None` untuk wadah unallocated. |
| [etc](attributes/etc.md) | Cost to end: what the line is still expected to cost, on top of what was billed. |
| [forecast](attributes/forecast.md) | Property yang mengembalikan ramalan biaya akhir material dari `materials.forecast`, atau `None` jika tidak ada data material. |
| [forecast_over](attributes/forecast_over.md) | Property boolean yang bernilai `True` jika selisih ramalan material melampaui anggaran (`forecast_gap > 0`). |
| [headroom](attributes/headroom.md) | Sisa anggaran (`cb - committed`) dalam IDR, atau `None` untuk wadah unallocated. |
| [materials](attributes/materials.md) | Objek `MaterialPicture` milik akun kontrol ini bila memiliki data MTO, atau `None`. |
| [overcommitted](attributes/overcommitted.md) | Property boolean yang bernilai `True` jika nilai `headroom` negatif. |

## Methods

| Method | Description |
| :--- | :--- |
| [etc_by_month](methods/etc_by_month.md) | `etc` spread evenly over the months its WBS node is scheduled, from this month on; None holds the unscheduled. |

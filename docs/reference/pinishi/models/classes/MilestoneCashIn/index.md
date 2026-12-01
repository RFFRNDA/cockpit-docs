# MilestoneCashIn

Cash-in plan and actual of one milestone, typed in on the Milestones tab.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.models`
- **Bases:** `models.Model`

```python
class MilestoneCashIn
```

## Remarks

A table of its own, 1:1 with the milestone, not columns on `TaskRegister`:
most schedule rows are not milestones and carry no money. Typed by hand
until the termin data kept in IM4 / Cash In is linked; the tab reads only
this table, so that link can replace the typing without touching the page.
Totals are summed per currency, never across.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [actual_amount](attributes/actual_amount.md) | Nominal realisasi cash-in aktual dari milestone (`Cash-in actual`). |
| [Currency](attributes/Currency.md) | Referensi ke kelas enum `Currency` untuk pilihan mata uang. |
| [currency](attributes/currency_2.md) | Kode mata uang (`IDR`, `USD`, atau `EUR`) untuk nilai `plan_amount` dan `actual_amount`. |
| [milestone](attributes/milestone.md) | Relasi `OneToOneField` ke baris milestone pada `TaskRegister`. |
| [plan_amount](attributes/plan_amount.md) | Nominal rencana cash-in milestone (`Cash-in plan`). |

## Methods

| Method | Description |
| :--- | :--- |
| [clean](methods/clean.md) | Memvalidasi bahwa cash-in hanya dapat diisi untuk baris `TaskRegister` yang bertanda `is_milestone`. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi `Meta` dengan constraint bahwa `plan_amount` dan `actual_amount` tidak boleh bernilai negatif. |

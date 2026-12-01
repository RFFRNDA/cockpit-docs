# SCurveData

One month of a project's planned S-curve.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.models`
- **Bases:** `models.Model`

```python
class SCurveData
```

## Remarks

The month is a date (the first of the month), not a label: labels held no
year, so a project crossing a year had two "Mei" rows and readers picked
whichever came last. Rows migration 0052 could not date (label unreadable,
or a project with no start date) keep `period` empty and are left out of
every reading.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [cost_progress](attributes/cost_progress.md) | Nilai progres rencana biaya dalam persen. |
| [label](attributes/label.md) | Properti yang memformat `period` menjadi label bulan dan tahun singkat (mis. 'Mei 2026'), atau '-' jika kosong. |
| [period](attributes/period.md) | Tanggal hari pertama bulan untuk titik periode S-curve. |
| [project](attributes/project.md) | FK opsional ke `Project` pemilik data S-curve. |
| [work_progress](attributes/work_progress.md) | Nilai progres rencana pekerjaan dalam persen. |

## Methods

| Method | Description |
| :--- | :--- |
| [save](methods/save.md) | Menormalkan tanggal `period` ke hari ke-1 di bulan yang sama sebelum menyimpan baris. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi `Meta` yang mengurutkan data S-curve menurut `period` serta membatasi keunikan `(project, period)` dan tanggal pada hari pertama bulan. |

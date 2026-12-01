# BankSnapshot

A snapshot of what a bank says as of a day, written by a person from the list Treasury received from it (an upload or a paste, never worked out by code): its facility (left out when whoever wrote it does not know it), the day it holds, and who wrote it and when.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `models.Model`

```python
class BankSnapshot
```

## Remarks

Two lists of one facility on one day are allowed; the newest (`as_of`, then `id`) stands, as with `FacilityLimit`.
A subclass names its lines by a reverse relation called `lines`, which `standing_on` reads: a list with no line
says nothing, so it neither stands nor replaces an older one.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [as_of](attributes/as_of.md) | Tanggal posisi berlakunya data laporan bank pada snapshot ini. |
| [entered_at](attributes/entered_at.md) | Timestamp saat baris snapshot bank ini dicatat ke sistem. |
| [entered_by](attributes/entered_by.md) | Relasi opsional ke akun pengguna yang mengunggah atau memasukkan snapshot bank ini. |
| [facility](attributes/facility.md) | Relasi opsional ke `finance.Facility` pemilik snapshot, atau null jika pengunggah tidak mengisinya. |
| [facility_label](attributes/facility_label.md) | The facility's label (name and currency), or the words for a list written by someone who did not give one. |
| [KIND](attributes/KIND.md) | Nama jenis daftar bank yang diisi oleh subclass untuk format tampilan `__str__`. |
| [writer](attributes/writer.md) | Who wrote it, as a name; empty once that account is gone. |

## Methods

| Method | Description |
| :--- | :--- |
| [standing_on](methods/standing_on.md) | The list that stands for each facility on `day` (today): its newest dated no later than `day`, the latest`as_of` and on that day the highest `id`. A facility whose lists are all dated after `day` has none yet. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi model abstrak `BankSnapshot` dengan urutan bawaan terbaru berdasarkan `-as_of` dan `-id`. |

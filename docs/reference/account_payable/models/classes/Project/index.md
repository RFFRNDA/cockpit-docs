# Project

Identitas tipis satu kode proyek, dipakai sebagai target link ETL AP.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `models.Model`

```python
class Project
```

## Remarks

Bentuknya meniru `finance.Project`: cuma `code` (identitas) dan`name` (keterangan bebas, boleh kosong). Sengaja tidak FK ke`finance.CenterData` -- `CenterData` mencakup lebih dari sekadar proyek
(juga pos anggaran dan sumber dana), dan `account_payable` butuh kamus
proyeknya sendiri karena sumbernya bisa macam-macam: ETL AP, entri manual,
atau sinkron dari model proyek app lain di kemudian hari.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [code](attributes/code.md) | Kode unik identifikasi proyek pada kamus proyek `account_payable`. |
| [name](attributes/name.md) | Nama atau keterangan proyek yang bersifat opsional. |
| [objects](attributes/objects.md) | Manager bawaan `Project` yang menggunakan `GuardedQuerySet`. |

# wbs_sync

Halaman penarikan WBS dari ERP: tombol, pilihannya, dan keadaan run-nya.

## Definition

- **Type:** Function
- **Namespace:** `project_finance.views`

```python
def wbs_sync(request)
```

## Remarks

Halaman sendiri, bukan kartu di halaman bagan, dan itu keputusan sadar.
Halaman bagan dibuka orang untuk **membaca**; kontrol yang menulis ulang
seluruh tabel WBS tidak pantas berdiri satu kartu dari angka yang sedang
dibaca. Bentuk yang sama sudah dipakai finance: halaman cash schedule-nya
bersih, tombol sync-nya duduk di halaman import.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |

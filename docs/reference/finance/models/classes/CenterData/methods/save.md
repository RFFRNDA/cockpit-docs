# save

Simpan dengan ``code`` dalam bentuk kanonik.

## Definition

- **Type:** Method
- **Namespace:** `finance.models`
- **Class:** `CenterData`

```python
def save(*args, **kwargs)
```

## Remarks

`unique` di kolom itu tidak membedakan besar-kecil huruf sendiri, jadi
tanpa penormalan ini satu kode yang diketik huruf besar lewat admin
berdiri sebagai center kedua di sebelah yang dibuat ETL huruf kecil --
persis keadaan yang constraint-nya dipasang untuk mencegah.

**Tidak cukup sendirian**, dan itu memang disengaja: `bulk_create` di`cashflow_load` tidak memanggil `save`, jadi jalur ETL menormalkan
sendiri lewat `center_key` sebelum barisnya dirakit. Yang dijaga di sini
jalur yang lewat instance -- form, admin, dan shell.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `args` | - | `()` |
| `kwargs` | - | `{}` |

# filter_vocabulary

Kosakata yang dipakai dropdown di template.

## Definition

- **Type:** Function
- **Namespace:** `scm.views`

```python
def filter_vocabulary(*, with_currency_filter=False)
```

## Remarks

Semuanya dibaca dari satu tempat di Python supaya tidak bisa berbeda dari
yang dipakai model dan validator. ``currency_filter_options`` sengaja tidak
memakai ``CURRENCIES``: yang menyaring harus memuat setiap mata uang yang
benar-benar ada di tabel, termasuk yang masuk lewat import di luar daftar.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `with_currency_filter` | - | `False` |

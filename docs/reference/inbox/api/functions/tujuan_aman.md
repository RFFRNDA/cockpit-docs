# tujuan_aman

True kalau `url` kosong atau path di situs ini.

## Definition

- **Type:** Function
- **Namespace:** `inbox.api`

```python
def tujuan_aman(url)
```

## Remarks

Pemberitahuan diikuti dengan redirect ke `url`, jadi nilai yang menunjuk host
lain (`//host`, `https://host`, `javascript:`) membuat kotak masuk jadi
pintu pengalihan ke situs luar. Hanya path yang diawali satu `/` yang lolos.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `url` | - | - |

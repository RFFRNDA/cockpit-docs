# log_table_spec

Deklarasi tabel audit log.

## Definition

- **Type:** Function
- **Namespace:** `audit.views`

```python
def log_table_spec()
```

## Remarks

Kolom `changes` menolak filternya sendiri dengan ``filter=None``. Ia`JSONField` yang isinya berbeda bentuk untuk tiap model -- tidak ada kotak
search maupun chip yang bisa menyaringnya dengan cara yang berarti, dan
yang ditebak `autodetect` untuk field yang tidak dikenalnya adalah kotak`icontains` atas teks JSON mentahnya. Kotak itu akan mencari ``"role":
["dept_head"`` dan bukan "role", jadi ia menjanjikan pencarian yang tidak
dipegangnya.

Lima kolom sisanya tidak menyebut filter apa pun dan tidak perlu:`timestamp` jadi dua kotak tanggal, `actor` dan `content_type` jadi chip
berisi nilai yang benar-benar dipakai barisnya, `action` jadi chip dari`choices`-nya, dan `object_repr` jadi kotak search. Semuanya tebakan`autodetect` dari field di ujung lookup-nya -- 06 §3.

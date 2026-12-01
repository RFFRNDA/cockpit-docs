# tujuan_setelah_login

`tujuan` kalau ia masih halaman di host ini, kalau tidak halaman depan.

## Definition

- **Type:** Method
- **Namespace:** `ship_monitor.views`
- **Class:** `LandingView`

```python
def tujuan_setelah_login(tujuan)
```

## Remarks

`next` di sini nilai kiriman klien seperti `next` di halaman login mana
pun, jadi ia disaring dengan saringan yang sama — duduk perkaranya di
ship_monitor/redirects.py. Tanpa itu halaman login ini jadi open
redirect yang tautannya berdomain aplikasi sendiri.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `tujuan` | - | - |

# terbitkan_jadwal

Cetak baris-baris pembayaran untuk order ini.

## Definition

- **Type:** Method
- **Namespace:** `shipfund.models`
- **Class:** `Order`

```python
def terbitkan_jadwal()
```

## Remarks

Dipanggil eksplisit, bukan dari `save()`: menerbitkan jadwal adalah
kejadian tersendiri yang ingin terlihat di kode pemanggilnya, dan`save()` yang diam-diam membuat sembilan baris lain bikin seed dan test
sulit dibaca.

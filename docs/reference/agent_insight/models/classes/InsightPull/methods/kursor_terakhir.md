# kursor_terakhir

Kursor tertinggi yang pernah tuntas ditarik.

## Definition

- **Type:** Method
- **Namespace:** `agent_insight.models`
- **Class:** `InsightPull`

```python
def kursor_terakhir() -> int
```

## Remarks

Nol kalau belum pernah ada penarikan yang selesai, dan nol itu memang
artinya "tarik dari awal". Baris `gagal` sengaja tidak ikut dihitung:
penarikan yang putus di tengah halaman tidak boleh memajukan kursor,
atau baris yang belum sempat disimpan terlewat diam-diam.

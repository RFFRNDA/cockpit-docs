# wbs_flame

Flame chart anggaran per WBS: lebar sebanding nominal, bukan durasi.

## Definition

- **Type:** Function
- **Namespace:** `project_finance.views`

```python
def wbs_flame(request, project_id=None)
```

## Remarks

Seluruh halaman dirender server, dan itu keputusan bukan kelalaian. Zoom ke
sebuah cabang adalah tautan biasa (`?root=<id>`), bukan permintaan yang
datang belakangan -- jadi tidak ada permukaan yang isinya menyusul, dan
aturan pemuatan lazy (`md_files/design/07-pemuatan-lazy.md`) tidak punya
apa pun untuk diatur di sini. Payload-nya tetap terbatas karena yang dikirim
cuma yang tergambar: `build_flame` memotong di `KEDALAMAN_BAWAAN` level dan
menggabungkan slot yang lebih sempit dari satu piksel.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
| `project_id` | - | `None` |

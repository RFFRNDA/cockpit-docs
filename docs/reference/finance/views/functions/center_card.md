# center_card

Kartu daftar center utuh, diambil halamannya lewat htmx.

## Definition

- **Type:** Function
- **Namespace:** `finance.views`

```python
def center_card(request)
```

## Remarks

Dipanggil saat pemilih cakupan di kepala tabel dipindahkan. Yang dikirim
balik kartunya, bukan region tabel seperti :func:`center_rows`: berpindah
cakupan mengganti angka ringkasan, hidden input `main` di panel filter, dan
kontrol cakupannya sendiri -- ketiganya di luar region tabel, dan yang
tertinggal di antaranya akan bercerita tentang cakupan yang sudah tidak di
layar.

Markupnya sama persis dengan yang dirender halaman, karena keduanya merender
berkas yang sama (``finance/_center_card.html``).

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |

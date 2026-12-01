# download_center_log_excel

Entri kas satu center, kedua sisi sekaligus, sebagai Excel.

## Definition

- **Type:** Function
- **Namespace:** `finance.views`

```python
def download_center_log_excel(request, pk)
```

## Remarks

"Download Excel" mengirim URL polos dan mendapat seluruh entri center ini
dari kedua sisi. "Download Filtered" mengirim querystring kedua panel
filter tabel log (`used_*` dan `funded_*`), dan berkasnya jadi union dari
baris yang lolos filter tiap sisi -- sisi yang tidak disaring tetap
menyumbang seluruh barisnya, karena `BoundTable.filtered` jatuh balik ke
queryset dasarnya saat tidak ada filter aktif di sisi itu. Ini otomatis
benar untuk "cuma satu sisi difilter" tanpa cabang khusus.

Jalur tanpa filter memakai satu query OR alih-alih membentuk dan
menyatukan dua `BoundTable`: hasilnya sama (union dua queryset dasar yang
saling lepas sisi cost/revenue-nya persis populasi OR ini), tapi jalur ini
yang paling sering dipakai -- setiap kunjungan "Download Excel" polos --
jadi ia tidak perlu membayar dua query dan dedupe Python untuk kasus biasa.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
| `pk` | - | - |

# download_matrix_excel

Matrix yang sedang tampil, sebagai .xlsx.

## Definition

- **Type:** Function
- **Namespace:** `finance.views`

```python
def download_matrix_excel(request)
```

## Remarks

Perakit workbooknya dipakai bersama perintah ``export_matrix_excel`` dan
membaca konteks yang sama dengan halaman, jadi berkas yang terunduh tidak
bisa berbeda dari tabel tempat tombolnya diklik -- termasuk filternya, yang
ikut lewat query string persis seperti pada tautan PDF.

Berbeda dari PDF yang membulatkan ke milyar demi muat di selembar A4, di
sini angkanya utuh dalam rupiah dan tersimpan sebagai number, jadi masih
bisa dijumlah dan dipivot ulang di Excel.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |

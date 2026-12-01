# displayed_code

Kode center dalam bentuk yang dibaca orang: huruf besar.

## Definition

- **Type:** Function
- **Namespace:** `finance.models`

```python
def displayed_code(code)
```

## Remarks

Kode diketik huruf besar di ERP, tapi yang tersimpan di sini bentuk
kanoniknya: `cashflow_rules.center_key` menurunkan semuanya jadi huruf kecil
supaya satu kode yang datang dari empat jalur impor tidak melahirkan empat
center. Bentuk itu kunci pencocokan -- dan sejak identitas center pindah ke
kolom ``code``, ia juga yang dijaga `unique` -- bukan bentuk yang dibaca.
Huruf besarnya dikembalikan di sini.

Satu tempat untuk semua permukaan, dan itu maksudnya. Sebelumnya tiap
halaman menegakkan sendiri lewat ``text-transform`` di CSS, jadi yang tidak
lewat CSS tetap tampil huruf kecil: kode di baris matriks dan di kepala
grupnya, teks tooltip kepala kolom, label panel combobox, header kolom
Excel, dan header kolom PDF.

Yang dinaikkan cuma kodenya. Nama center diketik bebas dan tidak ikut.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `code` | - | - |

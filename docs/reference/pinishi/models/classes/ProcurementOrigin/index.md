# ProcurementOrigin

Asal pengadaan sebuah batch material: dalam negeri atau diimpor.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.models`
- **Bases:** `models.TextChoices`

```python
class ProcurementOrigin
```

## Remarks

Beda dari instrumen pembayaran (DP/LC/SKBDN/TT di PurchasingActivity):
instrumen menyebut caranya dibayar -- LC hampir selalu untuk impor, tapi
itu kebiasaan, bukan aturan. Field ini eksplisit disaring dan ditampilkan
sendiri, tidak ditebak dari instrumen yang dipilih di stage pembayaran.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [IMPORT](attributes/IMPORT.md) | Pilihan asal pengadaan impor (`Impor`). |
| [LOCAL](attributes/LOCAL.md) | Pilihan asal pengadaan dalam negeri (`Lokal`). |

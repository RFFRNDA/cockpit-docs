# PaymentInstrument

Cara membayar.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.models`
- **Bases:** `models.TextChoices`

```python
class PaymentInstrument
```

## Remarks

Berpilihan, bukan teks bebas, supaya "SKBDN", "Proses SKBDN", dan "skbdn"
tidak jadi tiga hal berbeda yang tidak bisa disaring maupun dihitung.
Menambah instrumen baru nanti cuma AlterField choices, no-op di Postgres.

Satu aktivitas boleh memakai lebih dari satu instrumen sekaligus --
lihat `PaymentTerm` untuk kasus itu.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [DP](attributes/DP.md) | Pilihan instrumen pembayaran Down Payment (DP). |
| [LC](attributes/LC.md) | Pilihan instrumen pembayaran Letter of Credit (LC). |
| [SKBDN](attributes/SKBDN.md) | Pilihan instrumen pembayaran SKBDN. |
| [TT](attributes/TT.md) | Pilihan instrumen pembayaran Telegraphic Transfer (TT). |

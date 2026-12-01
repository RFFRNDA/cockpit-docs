# WalletEntry

One movement of an investor's wallet; the balance is the sum of the rows.

## Definition

- **Type:** Class
- **Namespace:** `investment_portfolio.models`
- **Bases:** `models.Model`

```python
class WalletEntry
```

## Remarks

Amounts are signed (credit positive) and in the investor's`wallet_currency`. The wallet used to be one stored number that views
moved with float arithmetic, with no history behind it.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [ADJUSTMENT](attributes/ADJUSTMENT.md) | Konstanta string `'ADJUSTMENT'` untuk baris mutasi penyesuaian saldo wallet. |
| [amount](attributes/amount.md) | Nominal mutasi wallet bertanda (positif untuk kredit, negatif untuk debit) dalam `wallet_currency` investor. |
| [created_at](attributes/created_at.md) | Timestamp waktu pembuatan baris mutasi wallet secara otomatis. |
| [DEPOSIT](attributes/DEPOSIT.md) | Konstanta string `'DEPOSIT'` untuk baris mutasi setoran dana ke wallet. |
| [INVESTMENT](attributes/INVESTMENT.md) | Konstanta string `'INVESTMENT'` untuk baris mutasi debit akibat investasi. |
| [investment](attributes/investment_2.md) | Relasi OneToOne opsional ke `Investment` terkait yang wajib terisi hanya saat `kind` bernilai `'INVESTMENT'` dengan proteksi PROTECT. |
| [investor](attributes/investor.md) | Relasi ForeignKey ke `Investor` pemilik wallet dengan proteksi PROTECT. |
| [kind](attributes/kind.md) | Jenis mutasi wallet berdasarkan `KIND_CHOICES`. |
| [KIND_CHOICES](attributes/KIND_CHOICES.md) | Daftar pilihan jenis mutasi wallet (`OPENING`, `DEPOSIT`, `INVESTMENT`, `ADJUSTMENT`). |
| [OPENING](attributes/OPENING.md) | Konstanta string `'OPENING'` untuk baris mutasi saldo awal wallet. |

## Methods

| Method | Description |
| :--- | :--- |
| [debit_for](methods/debit_for.md) | Take `investment` out of its investor's wallet, converted on the investment date. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Metadata Django model `WalletEntry` yang menetapkan constraint database atas keterkaitan `investment` dengan `kind` serta tanda nominal per jenis mutasi. |

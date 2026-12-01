# PaymentInstrument

TT, LC, SKBDN, ... The list is still growing, so a lookup table rather than choices. Rows are created on first use (`named`), never by migration.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `models.Model`

```python
class PaymentInstrument
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [LC_SKBDN](attributes/LC_SKBDN.md) | Tuple nama instrumen perbankan (`'LC'`, `'SKBDN'`) yang dikelola pada halaman register instrumen. |
| [name](attributes/name.md) | Nama unik instrumen pembayaran dalam ejaan kanonik huruf kapital. |
| [TT](attributes/TT.md) | Konstanta string `'TT'` untuk instrumen pembayaran telegraphic transfer. |

## Methods

| Method | Description |
| :--- | :--- |
| [canonical](methods/canonical.md) | The one spelling of an instrument's name: punctuation dropped, words spaced once, upper case (`L/C` is `LC`). |
| [named](methods/named.md) | Method kelas untuk mencari atau membuat `PaymentInstrument` dari ejaan kanonik nama instrumen. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi model `PaymentInstrument` yang mengurutkan daftar instrumen berdasarkan `name`. |

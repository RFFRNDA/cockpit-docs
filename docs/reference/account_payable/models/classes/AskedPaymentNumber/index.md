# AskedPaymentNumber

A payment number a sync run for numbers read from ERP and loaded, remembered for `WINDOW`.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `models.Model`

```python
class AskedPaymentNumber
```

## Remarks

A number the sync never files (a transfer, a bank fee) comes back unfound on every paste of a list that holds it,
and asking again each time would start a sync per paste. The run writes the row after it has loaded, so a run that
failed or was cut off leaves its numbers free to ask again. Every worker reads this table, which a cache held by
one process does not give. `record` deletes the rows past the window, so the table holds an hour at most.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [asked_at](attributes/asked_at.md) | Timestamp terakhir kali nomor pembayaran ini diminta dari ERP oleh proses sync. |
| [NUMBER_LENGTH](attributes/NUMBER_LENGTH.md) | Panjang maksimum karakter nomor pembayaran yang diambil dari panjang field `ErpPayment.number_payment`. |
| [number_payment](attributes/number_payment.md) | Nomor pembayaran ERP unik yang telah dicari ke ERP selama jendela waktu `WINDOW`. |
| [WINDOW](attributes/WINDOW.md) | Durasi retensi penyimpanan nomor pembayaran (`1` jam) sebelum boleh ditanyakan kembali ke ERP. |

## Methods

| Method | Description |
| :--- | :--- |
| [asked_within_window](methods/asked_within_window.md) | The set of `numbers` a run read from ERP less than `WINDOW` ago. |
| [record](methods/record.md) | Note that a run read `numbers` from ERP now, and drop the rows that have left the window. |

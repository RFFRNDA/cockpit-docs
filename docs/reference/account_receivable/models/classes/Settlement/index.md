# Settlement

One ERP partial reconcile as it touches one receivable line.

## Definition

- **Type:** Class
- **Namespace:** `account_receivable.models`
- **Bases:** `models.Model`

```python
class Settlement
```

## Remarks

A credit note used against an invoice is one partial touching two tracked lines, so it is two rows here, one per
line. `amount` is signed from the line's side (+ on its debit side, - on its credit side), which makes a line's
remaining `balance - sum(amount)` on an invoice and on a credit note alike, as ERP computes it.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [amount](attributes/amount.md) | DecimalField nilai penyelesaian dalam IDR yang bertanda sesuai sisi baris piutang. |
| [counterpart_date](attributes/counterpart_date.md) | DateField opsional tanggal dokumen lawan yang merekonsiliasi baris piutang. |
| [counterpart_number](attributes/counterpart_number.md) | CharField opsional nomor dokumen lawan pada rekonsiliasi. |
| [date](attributes/date.md) | DateField tanggal terbaru dari kedua baris yang menjadi tanggal berlakunya penyelesaian. |
| [kind](attributes/kind.md) | CharField pilihan `Settlement.Kind` untuk jenis sumber penyelesaian atau pelunasan. |
| [line](attributes/line.md) | ForeignKey (`CASCADE`) ke `ReceivableLine` yang terkena rekonsiliasi ini. |
| [objects](attributes/objects.md) | Manager default `Settlement` berbasis `GuardedQuerySet`. |
| [reconcile_id](attributes/reconcile_id.md) | IntegerField opsional ID rekonsiliasi parsial di ERP (null bila pelunasan tanpa padanan). |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Kind` | Kelas `TextChoices` jenis transaksi penyelesaian piutang (`PAYMENT`, `BANK`, `CREDIT_NOTE`, `INVOICE`, `EXCHANGE`, `OTHER`, `UNMATCHED`). |
| `Meta` | Konfigurasi urutan berdasarkan `date` dan `reconcile_id` serta unique constraint pada pasangan `reconcile_id` dan `line`. |

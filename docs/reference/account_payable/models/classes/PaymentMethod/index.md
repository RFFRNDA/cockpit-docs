# PaymentMethod

How an LC or SKBDN is paid: out of the company's cash, or by drawing on a facility (`FacilityPayment`).

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `models.Model`

```python
class PaymentMethod
```

## Remarks

One row per AP, written when Treasury picks it as the document goes into a payment proposal, and the row is the
choice: one with a `FacilityPayment` draws on that facility, one without is paid out of cash, and no row is a
document nobody has chosen for yet, which cannot enter a proposal. A payable settled by TT has no row, since it is
paid out of cash by definition. It is the plan, not the drawing: the bank opens the document later
(`InstrumentTerms`), and nothing here subtracts anything from the limit of a facility.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [ap_entry](attributes/ap_entry.md) | Relasi one-to-one ke `APEntry` dokumen LC atau SKBDN yang metode pembayarannya dipilih. |
| [facility](attributes/facility.md) | The facility drawn on; None for cash. |

## Methods

| Method | Description |
| :--- | :--- |
| [choose](methods/choose.md) | Record that `entry`, an LC or SKBDN, is paid out of cash (`facility` None) or by drawing on `facility`. |
| [describe](methods/describe.md) | How `entry` is paid as a table and the log say it: 'Cash', the facility's name, or '' when nobody chose. |
| [value_of](methods/value_of.md) | How `entry` is paid as the add-to-proposal dialog's choice carries it: '' when nobody chose, 'cash', or the facility's id. |

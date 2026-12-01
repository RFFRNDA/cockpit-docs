# ErpPayment

One ERP payment document (`account_payment`, treasury's O15) behind an AP.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `models.Model`

```python
class ErpPayment
```

## Remarks

Treasury pays part of a payment by creating a new one for the part paid (a
termin, with its own `number_payment`, posted soon after) while the
original stays a draft and shrinks to the remainder. All stay one payable,
so an AP holds every piece here and its `amount` is their sum. State,
voucher, kind and number describe the piece, not the payable, which is why
they live here.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [also_pays](attributes/also_pays.md) | - |
| [amount](attributes/amount.md) | - |
| [badge](attributes/badge.md) | `(label, tone)` of this payment's state for the pages; tone '' is neutral. |
| [check_no](attributes/check_no.md) | - |
| [entry](attributes/entry.md) | - |
| [erp_changed_at](attributes/erp_changed_at.md) | - |
| [installment](attributes/installment.md) | - |
| [installment_link](attributes/installment_link.md) | - |
| [is_paid](attributes/is_paid.md) | - |
| [joined_via](attributes/joined_via.md) | - |
| [kind](attributes/kind.md) | - |
| [misjoined_since](attributes/misjoined_since.md) | - |
| [number_payment](attributes/number_payment.md) | - |
| [objects](attributes/objects.md) | - |
| [partner](attributes/partner.md) | - |
| [payment_date](attributes/payment_date.md) | - |
| [payment_id](attributes/payment_id.md) | - |
| [posted_on](attributes/posted_on.md) | - |
| [reissue_of](attributes/reissue_of.md) | - |
| [rules_digest](attributes/rules_digest.md) | - |
| [state](attributes/state.md) | - |
| [vendor_code](attributes/vendor_code.md) | - |
| [voucher_no](attributes/voucher_no.md) | - |

## Methods

| Method | Description |
| :--- | :--- |
| [amount_idr_from](methods/amount_idr_from.md) | `amount` in IDR at the AP's own day (`APEntry.amount_idr_from`), so a payment of the whole AP matches its figure. |
| [badge_for](methods/badge_for.md) | `badge` of a state value, for totals grouped by state that hold no payment. |
| [clean](methods/clean.md) | The installment paid is one of this payment's own AP. |
| [link_installment](methods/link_installment.md) | Point `installment` at a free installment of this AP with exactly this amount, unless treasury decided by hand. |
| [link_to_installment](methods/link_to_installment.md) | Treasury ties this payment to `installment` of the same AP, whatever the two amounts are. |
| [stands_out_in](methods/stands_out_in.md) | Whether this payment's state is worth a badge on a line of a proposal in `batch_status`. |
| [treasury_kept](methods/treasury_kept.md) | `{ERP id: KEPT_*}` for the `payments` Treasury made something of, which the sync keeps where they are. |
| [unlink_installment](methods/unlink_installment.md) | Treasury lets go of the installment this payment pays; allowed for a dead payment too, which frees its installment. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |

# Methods (ErpPayment)

| Method | Description |
| :--- | :--- |
| [amount_idr_from](amount_idr_from.md) | `amount` in IDR at the AP's own day (`APEntry.amount_idr_from`), so a payment of the whole AP matches its figure. |
| [badge_for](badge_for.md) | `badge` of a state value, for totals grouped by state that hold no payment. |
| [clean](clean.md) | The installment paid is one of this payment's own AP. |
| [link_installment](link_installment.md) | Point `installment` at a free installment of this AP with exactly this amount, unless treasury decided by hand. |
| [link_to_installment](link_to_installment.md) | Treasury ties this payment to `installment` of the same AP, whatever the two amounts are. |
| [stands_out_in](stands_out_in.md) | Whether this payment's state is worth a badge on a line of a proposal in `batch_status`. |
| [treasury_kept](treasury_kept.md) | `{ERP id: KEPT_*}` for the `payments` Treasury made something of, which the sync keeps where they are. |
| [unlink_installment](unlink_installment.md) | Treasury lets go of the installment this payment pays; allowed for a dead payment too, which frees its installment. |

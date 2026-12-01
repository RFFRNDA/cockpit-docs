# Methods (InstallmentPool)

| Method | Description |
| :--- | :--- |
| [assume_empty](assume_empty.md) | APs made since: they have no installment and no payment to read. |
| [cover](cover.md) | Read the installments of these APs and every ERP payment that belongs to one of them or realizes one of them. |
| [ensure](ensure.md) | Cover `entry_id` if it was not asked for, so a payment of an AP nobody named still gets the right answer. |
| [external](external.md) | A live payment other than the run's holds `installment_id` in the database: the match must not give it away. |
| [first_free](first_free.md) | The first installment of the AP of `payment`, in picking order, of its amount that no other live payment realizes. |
| [follow](follow.md) | Record whether `payment` is live now, for one whose state moved. |
| [installment](installment.md) | The `Installment` with this pk, with `mirrored`; read alone when a tie reaches outside the APs covered. |
| [reconcile](reconcile.md) | Whether the tie `stored` now in the database is not the one the run last read or wrote for `payment`. |
| [restore](restore.md) | `payment` goes back to the tie `stored` in the database, which is what stays for it: the run does not write its own. |
| [stored](stored.md) | Put into `payment` the tie stored for it: it was read some time ago, and treasury may have tied or let go since. |
| [sync](sync.md) | Record the tie `payment` holds now and whether it is live, for a payment matched or filed here. |
| [unavailable](unavailable.md) | Whether the installment `payment` was matched to cannot be written for it: deleted, or someone else's now. |
| [vanish](vanish.md) | `installment_id` was deleted since it was read: it is offered to nobody. |
| [written](written.md) | The tie of `payment` is stored now, as the run holds it. |

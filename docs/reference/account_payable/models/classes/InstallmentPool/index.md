# InstallmentPool

What `ErpPayment.link_installment` chooses among, read once for some APs and kept in step with the matches made.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`

```python
class InstallmentPool(entry_ids=())
```

## Remarks

A run matches payments one after the other and each sees what the ones before it took or gave up. Read from the
database that is a flush, a read of the payment and a read of the free installments per payment; held here it is
a few statements per set of APs. The rule is the one `_free_installments` writes in SQL: an installment is free for
a payment when no live ERP payment but that one realizes it (by `installment` or `also_pays`), and the free ones
come in the order the match picks them. Payments are named by their ERP id, which a payment not stored yet has too.

The caller says what it changed: `sync` for a payment it matched or filed, `follow` for one whose state moved.
It says what it stored too (`written`), and shows each tie it is about to store against the database
(`reconcile`), so a tie someone else made meanwhile stays.

## Methods

| Method | Description |
| :--- | :--- |
| [assume_empty](methods/assume_empty.md) | APs made since: they have no installment and no payment to read. |
| [cover](methods/cover.md) | Read the installments of these APs and every ERP payment that belongs to one of them or realizes one of them. |
| [ensure](methods/ensure.md) | Cover `entry_id` if it was not asked for, so a payment of an AP nobody named still gets the right answer. |
| [external](methods/external.md) | A live payment other than the run's holds `installment_id` in the database: the match must not give it away. |
| [first_free](methods/first_free.md) | The first installment of the AP of `payment`, in picking order, of its amount that no other live payment realizes. |
| [follow](methods/follow.md) | Record whether `payment` is live now, for one whose state moved. |
| [installment](methods/installment.md) | The `Installment` with this pk, with `mirrored`; read alone when a tie reaches outside the APs covered. |
| [reconcile](methods/reconcile.md) | Whether the tie `stored` now in the database is not the one the run last read or wrote for `payment`. |
| [restore](methods/restore.md) | `payment` goes back to the tie `stored` in the database, which is what stays for it: the run does not write its own. |
| [stored](methods/stored.md) | Put into `payment` the tie stored for it: it was read some time ago, and treasury may have tied or let go since. |
| [sync](methods/sync.md) | Record the tie `payment` holds now and whether it is live, for a payment matched or filed here. |
| [unavailable](methods/unavailable.md) | Whether the installment `payment` was matched to cannot be written for it: deleted, or someone else's now. |
| [vanish](methods/vanish.md) | `installment_id` was deleted since it was read: it is offered to nobody. |
| [written](methods/written.md) | The tie of `payment` is stored now, as the run holds it. |

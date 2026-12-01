# payment_batch_import

Treasury's weekly list of payment numbers, pasted or uploaded.

## Definition

- **Type:** Function
- **Namespace:** `account_payable.views`

```python
def payment_batch_import(request)
```

## Remarks

Payments posted in ERP become a recorded batch, the others go into the draft the page picked, else the newest
one (a new one when none is open), and a list with both makes both (see `services.batch_import`). What cannot be added (a transfer that pays
no supplier, a payment ERP cancelled, a payable with no room for an installment) does not hold the rest back: the
page stays open and lists it with the reason. A payment already in a proposal is left out and the message links that
proposal, so sending a list again, or one that overlaps an earlier list, only adds what is new. A posted payment
on a line of a draft is the exception: the line leaves the draft and the payment is recorded.
A number the app does not hold starts the ERP sync (`_ask_erp_for`); the page keeps those numbers in its box and
sends them again by itself when the sync has ended, at most `MAX_RESUMES` times.
A picked draft that is not a draft any more imports nothing; the numbers of the list, pasted or in the file, come
back in the box for another pick (`_read_picker`).
The two forms of the page post to this view; `numbers` tells the pasted one apart.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |

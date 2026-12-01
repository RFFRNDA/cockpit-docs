# with_payment_preview

Annotate `erp_payment_count` and `first_payment_number`, and load the first `PAYMENT_PREVIEW` payments into `first_payments`.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `APEntryQuerySet`

```python
def with_payment_preview(shown=PAYMENT_PREVIEW)
```

## Remarks

A row that writes two numbers and a "+N more" need not read all of an AP's payments, and
a page of 25 APs with 300 each would. Read through `APEntry.payment_preview` and`APEntry.short_label`; the first number is its own column because the two loaded payments
may both have none while a later one does, which is the number `APEntry.label` starts with.
`shown` is what a page that writes fewer numbers passes to `PaymentPreview.capped`: then only the
payments the cap keeps are loaded, `shown` of them, or all of them when that is one more.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `shown` | - | `PAYMENT_PREVIEW` |

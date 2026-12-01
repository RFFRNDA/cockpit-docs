# with_payment_kind

Annotate `payment_kind`: the ending of vendor code its ERP payments carry, one of `PAYMENT_KINDS`.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `APEntryQuerySet`

```python
def with_payment_kind()
```

## Remarks

'AD' or 'AS' when every marked payment ends so, 'both' when the AP holds one of each, '' when none does
(`VendorErpCode.mark`; Treasury reads AD as usually goods and AS as usually services). Worked out from all
payments of the AP, not the few a row writes (`with_payment_preview`). Asked again of a queryset that already
carries it, it adds nothing: a second one would put its four `EXISTS` in the query twice.

# ap_erp_payments_page

The ERP payments of one AP as a page of its own, for a browser that runs no scripts.

## Definition

- **Type:** Function
- **Namespace:** `account_payable.views`

```python
def ap_erp_payments_page(request, pk)
```

## Remarks

The AP's detail page only asks for its block by script, so it links here from a `<noscript>`. The table's filter
and page links come back to this address; with scripts on, a page number still swaps only the table.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
| `pk` | - | - |

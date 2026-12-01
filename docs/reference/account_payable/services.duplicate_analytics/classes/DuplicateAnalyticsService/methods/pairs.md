# pairs

Every `DuplicatePair`, same-document pairs first; one query.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.services.duplicate_analytics`
- **Class:** `DuplicateAnalyticsService`

```python
def pairs()
```

## Remarks

Only APs with a document number and a vendor are compared. Each group pairs its oldest AP with
each of the others; a pair the document rule already holds is not repeated by the vendor rule.

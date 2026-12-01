# GLEntryQuerySet

QuerySet khusus `GLEntry` untuk menganotasi kolom turunan saldo (`debit - credit`).

## Definition

- **Type:** Class
- **Namespace:** `gl_analytics.models`
- **Bases:** `models.QuerySet`

```python
class GLEntryQuerySet
```

## Methods

| Method | Description |
| :--- | :--- |
| [with_balance](methods/with_balance.md) | Annotate `balance`, debit less credit, the one place a query computes it; a page sorts on it too. |

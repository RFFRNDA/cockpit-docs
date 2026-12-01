# InvestmentProjectQuerySet

QuerySet khusus untuk `InvestmentProject` yang menyediakan anotasi total pendanaan dan filter berdasarkan `funding_stage`.

## Definition

- **Type:** Class
- **Namespace:** `investment_marketplace.models`
- **Bases:** `models.QuerySet`

```python
class InvestmentProjectQuerySet
```

## Methods

| Method | Description |
| :--- | :--- |
| [in_funding_stage](methods/in_funding_stage.md) | Campaigns whose `funding_stage` is `stage`, in the one query that lists them. |
| [with_funding](methods/with_funding.md) | Annotate the total that `funding_received` reads, one query for a list. |

# in_funding_stage

Campaigns whose `funding_stage` is `stage`, in the one query that lists them.

## Definition

- **Type:** Method
- **Namespace:** `investment_marketplace.models`
- **Class:** `InvestmentProjectQuerySet`

```python
def in_funding_stage(stage)
```

## Remarks

The FUNDED rule of `InvestmentProject.funding_stage` is written again here in SQL;`test_query_debt` pins the two to the same answer for every stage.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `stage` | - | - |

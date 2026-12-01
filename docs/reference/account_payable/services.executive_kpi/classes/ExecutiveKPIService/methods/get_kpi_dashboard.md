# get_kpi_dashboard

Complete KPI dashboard, from two queries whatever the number of APs.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.services.executive_kpi`
- **Class:** `ExecutiveKPIService`

```python
def get_kpi_dashboard()
```

## Remarks

One groups the APs by payment status and currency and the rest is summed here; the other counts
the distinct vendors, the one figure that cannot be summed from groups.

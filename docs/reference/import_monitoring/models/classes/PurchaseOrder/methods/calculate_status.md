# calculate_status

The logistics status, read from the schedules each time (planned vs actual dates); it is not stored. If any stage has actual_date > planned_date, or is overdue (planned_date < today without actual_date), it is 'Delayed'. If any pending stage has planned_date == today, it is 'Potentially Delayed'. Otherwise, it is 'On Time'.

## Definition

- **Type:** Method
- **Namespace:** `import_monitoring.models`
- **Class:** `PurchaseOrder`

```python
def calculate_status()
```

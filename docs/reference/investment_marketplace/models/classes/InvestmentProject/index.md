# InvestmentProject

A funding campaign for one purchase order.

## Definition

- **Type:** Class
- **Namespace:** `investment_marketplace.models`
- **Bases:** `models.Model`

```python
class InvestmentProject
```

## Remarks

`status` holds only the workflow step someone chose. "Fully funded" is not
stored: it is `funding_stage`, read from the investments and the funding
adjustments, because a stored total and a stored FUNDED drifted from the
rows they summarised.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [campaign_period](attributes/campaign_period.md) | - |
| [component](attributes/component.md) | - |
| [created_at](attributes/created_at.md) | - |
| [currency](attributes/currency.md) | - |
| [CURRENCY_CHOICES](attributes/CURRENCY_CHOICES.md) | - |
| [currency_symbol](attributes/currency_symbol.md) | - |
| [description](attributes/description.md) | - |
| [end_date](attributes/end_date.md) | - |
| [FUNDED](attributes/FUNDED.md) | - |
| [FUNDED_LABEL](attributes/FUNDED_LABEL.md) | - |
| [funding_received](attributes/funding_received.md) | Investments plus funding adjustments, rounds included. |
| [funding_stage](attributes/funding_stage.md) | `status`, except an ACTIVE campaign whose funding reaches the target reads FUNDED. |
| [funding_target](attributes/funding_target.md) | - |
| [goods_receipt_status](attributes/goods_receipt_status.md) | - |
| [invoice_status](attributes/invoice_status.md) | - |
| [lead_time](attributes/lead_time.md) | - |
| [minimum_ticket](attributes/minimum_ticket.md) | - |
| [objects](attributes/objects.md) | - |
| [payment_status](attributes/payment_status.md) | - |
| [po_amount](attributes/po_amount.md) | - |
| [progress_percentage](attributes/progress_percentage.md) | - |
| [project](attributes/project.md) | - |
| [project_name](attributes/project_name.md) | - |
| [purchase_order](attributes/purchase_order.md) | - |
| [risk_level](attributes/risk_level.md) | - |
| [RISK_LEVELS](attributes/RISK_LEVELS.md) | - |
| [roi_estimation](attributes/roi_estimation.md) | - |
| [shipment_status](attributes/shipment_status.md) | - |
| [start_date](attributes/start_date.md) | - |
| [status](attributes/status.md) | - |
| [STATUS_CHOICES](attributes/STATUS_CHOICES.md) | - |
| [target_arrival_date](attributes/target_arrival_date.md) | - |
| [title](attributes/title.md) | - |
| [updated_at](attributes/updated_at.md) | - |
| [vendor](attributes/vendor.md) | - |

## Methods

| Method | Description |
| :--- | :--- |
| [clean](methods/clean.md) | - |
| [get_funding_stage_display](methods/get_funding_stage_display.md) | - |
| [save](methods/save.md) | - |

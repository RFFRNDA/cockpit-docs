# DocumentRead

A document as its rows say it: the cells of its block, the stages of every row of it, and where it first stands.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.services.facility_usage_import`

```python
class DocumentRead(number: str, product: str, beneficiary: str, project_code: str, amount: Decimal | None, issued_on: datetime.date | None, expires_on: datetime.date | None, note: str, upas_status: str, where: tuple, stages: list = list())
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [amount](attributes/amount.md) | - |
| [beneficiary](attributes/beneficiary.md) | - |
| [expires_on](attributes/expires_on.md) | - |
| [issued_on](attributes/issued_on.md) | - |
| [key](attributes/key.md) | - |
| [note](attributes/note.md) | - |
| [number](attributes/number.md) | - |
| [product](attributes/product.md) | - |
| [project_code](attributes/project_code.md) | - |
| [SAME](attributes/SAME.md) | - |
| [stages](attributes/stages.md) | - |
| [upas_status](attributes/upas_status.md) | - |
| [where](attributes/where.md) | - |

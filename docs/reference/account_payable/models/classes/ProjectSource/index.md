# ProjectSource

The ERP `project_project` row this `Project` was made from by the AP ETL.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `ERPSourceBase`

```python
class ProjectSource
```

## Remarks

What it guards is that the `Project` came from ETL at all. Markers written
while the ETL read only the first Reference segment point at a payment
instead (`source_table` `account_move`, `source_id` the payment id): that
key broke once one payment could make two projects, since both markers
would claim the same source row.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [project](attributes/project.md) | Relasi one-to-one ke `Project` yang dihasilkan oleh ETL AP dari baris proyek ERP. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi model `ProjectSource` yang menjamin keunikan pasangan `source_table` dan `source_id`. |

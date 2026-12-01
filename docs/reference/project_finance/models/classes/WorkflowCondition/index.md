# WorkflowCondition

Model ekspresi kondisi validasi dan pesan kesalahan yang melekat pada suatu `WorkflowTransition`.

## Definition

- **Type:** Class
- **Namespace:** `project_finance.models`
- **Bases:** `models.Model`

```python
class WorkflowCondition
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [error_message](attributes/error_message.md) | CharField pesan kesalahan yang ditampilkan apabila ekspresi kondisi tidak terpenuhi. |
| [expression](attributes/expression.md) | CharField ekspresi kondisi yang dievaluasi pada transisi workflow. |
| [transition](attributes/transition.md) | ForeignKey (`CASCADE`) ke `WorkflowTransition` pemilik syarat kondisi ini. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi unique constraint pada pasangan `transition` dan `expression`. |

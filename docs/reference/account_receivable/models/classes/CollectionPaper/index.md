# CollectionPaper

One billing paper the customer has for a document, and the day it reached that point.

## Definition

- **Type:** Class
- **Namespace:** `account_receivable.models`
- **Bases:** `models.Model`

```python
class CollectionPaper
```

## Remarks

A row per paper, so a paper is added to `PAPERS` without a migration, and one that needs a number or a file of
its own takes a column here. `paper` is a key of `PAPERS`, checked by the form as `FlagReview.rule` is.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [collection](attributes/collection.md) | - |
| [happened_on](attributes/happened_on.md) | - |
| [objects](attributes/objects.md) | - |
| [paper](attributes/paper.md) | - |
| [PAPERS](attributes/PAPERS.md) | - |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |

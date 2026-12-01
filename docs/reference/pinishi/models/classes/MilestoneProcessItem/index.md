# MilestoneProcessItem

A line under a process: a detail (an attached PO, a document) or an approval step to tick off.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.models`
- **Bases:** `models.Model`

```python
class MilestoneProcessItem
```

## Remarks

One table for both, told apart by `kind`: they are the same shape and are
edited the same way on the page; only approval steps use `done`.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [done](attributes/done.md) | - |
| [kind](attributes/kind.md) | - |
| [process](attributes/process.md) | - |
| [seq](attributes/seq.md) | - |
| [text](attributes/text.md) | - |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Kind` | - |
| `Meta` | - |

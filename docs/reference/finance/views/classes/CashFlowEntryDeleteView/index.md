# CashFlowEntryDeleteView

Class-based `DeleteView` untuk menghapus `CashFlowEntry` dengan pengalihan kembali ke `next` atau tab Timeline.

## Definition

- **Type:** Class
- **Namespace:** `finance.views`
- **Bases:** `ReturnToTimeline`, `DeleteView`

```python
class CashFlowEntryDeleteView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [model](attributes/model.md) | Model Django target yang dihapus oleh `CashFlowEntryDeleteView` (`CashFlowEntry`). |
| [template_name](attributes/template_name.md) | Path template konfirmasi penghapusan untuk `CashFlowEntryDeleteView` (`'finance/generic_confirm_delete.html'`). |

## Methods

| Method | Description |
| :--- | :--- |
| [get_success_url](methods/get_success_url.md) | Mengembalikan URL tujuan dari parameter `next` yang valid atau fallback ke `super().get_success_url()`. |

# CashFlowEntryUpdateView

Class-based `UpdateView` untuk menyunting `CashFlowEntry` memakai `CashFlowEntryForm` lalu kembali ke tab Timeline.

## Definition

- **Type:** Class
- **Namespace:** `finance.views`
- **Bases:** `ReturnToTimeline`, `UpdateView`

```python
class CashFlowEntryUpdateView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [form_class](attributes/form_class.md) | Kelas form `CashFlowEntryForm` yang dipakai untuk menyunting entri. |
| [model](attributes/model.md) | Model Django target yang disunting oleh `CashFlowEntryUpdateView` (`CashFlowEntry`). |
| [template_name](attributes/template_name.md) | Path template formulir generik untuk `CashFlowEntryUpdateView` (`'finance/generic_form.html'`). |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menambahkan judul halaman `'Ubah Cash Flow Entry'` ke dalam konteks template. |

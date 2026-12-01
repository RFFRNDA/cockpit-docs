# BodCommentDeleteView

Delete a comment, back to the page its row form was on, else its project.

## Definition

- **Type:** Class
- **Namespace:** `localization.views`
- **Bases:** `PulangKeProjectTerkait`, `DeleteView`

```python
class BodCommentDeleteView
```

## Remarks

Never from `Referer`: the confirmation page posts to its own address, so`Referer` would name a page that answers 404 once the comment is gone. See
md_files/design/13-tujuan-sesudah-simpan.md §3.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [model](attributes/model.md) | Model target yang dihapus, yaitu `BodComment`. |
| [template_name](attributes/template_name.md) | Template konfirmasi hapus generik ('localization/generic_confirm_delete.html'). |

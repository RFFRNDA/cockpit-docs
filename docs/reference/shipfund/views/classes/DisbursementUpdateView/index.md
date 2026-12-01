# DisbursementUpdateView

Correct a disbursement request the admin has not approved yet.

## Definition

- **Type:** Class
- **Namespace:** `shipfund.views`
- **Bases:** `ButuhIzin`, `UpdateView`

```python
class DisbursementUpdateView
```

## Remarks

Counterpart of `DisbursementCreateView`: same roles, same form. Open while`Disbursement.boleh_diubah` holds (still `DIAJUKAN`, or `DITOLAK` and being
corrected). Saving a `DITOLAK` request resubmits it.

It saves with an UPDATE conditioned on the status, not `form.save()`: the
admin can approve between this page loading and being posted, and a plain`save()` would turn that `DISETUJUI` back into `DIAJUKAN` with an amount
the admin never read.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [form_class](attributes/form_class.md) | - |
| [izin](attributes/izin.md) | - |
| [model](attributes/model.md) | - |
| [queryset](attributes/queryset.md) | - |
| [template_name](attributes/template_name.md) | - |

## Methods

| Method | Description |
| :--- | :--- |
| [form_valid](methods/form_valid.md) | - |
| [get](methods/get.md) | - |
| [get_context_data](methods/get_context_data.md) | - |
| [get_form_kwargs](methods/get_form_kwargs.md) | - |
| [get_success_url](methods/get_success_url.md) | - |
| [post](methods/post.md) | - |

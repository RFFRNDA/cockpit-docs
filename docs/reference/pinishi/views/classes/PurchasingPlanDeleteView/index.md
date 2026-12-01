# PurchasingPlanDeleteView

View berbasis kelas untuk menghapus batch rencana pengadaan (`PurchasingPlan`).

## Definition

- **Type:** Class
- **Namespace:** `pinishi.views`
- **Bases:** `PulangKeProjectTerkait`, `DeleteView`

```python
class PurchasingPlanDeleteView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [model](attributes/model.md) | Model target yang dihapus, yaitu `PurchasingPlan`. |
| [tab_tujuan](attributes/tab_tujuan.md) | Tab dashboard tujuan setelah penghapusan ('materials'). |
| [template_name](attributes/template_name.md) | Template konfirmasi hapus generik ('pinishi/generic_confirm_delete.html'). |

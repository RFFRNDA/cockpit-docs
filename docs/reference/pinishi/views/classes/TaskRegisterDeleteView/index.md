# TaskRegisterDeleteView

View berbasis kelas untuk menghapus baris `TaskRegister`.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.views`
- **Bases:** `PulangKeProjectTerkait`, `DeleteView`

```python
class TaskRegisterDeleteView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [model](attributes/model.md) | Model target yang dihapus, yaitu `TaskRegister`. |
| [tab_tujuan](attributes/tab_tujuan.md) | Tab dashboard tujuan setelah penghapusan ('schedule'). |
| [template_name](attributes/template_name.md) | Template konfirmasi hapus generik ('pinishi/generic_confirm_delete.html'). |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menambahkan `delete_note` pada konteks template bila milestone memiliki proses atau cash-in yang ikut terhapus CASCADE. |

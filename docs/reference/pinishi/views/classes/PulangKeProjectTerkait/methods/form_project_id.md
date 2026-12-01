# form_project_id

Project milik record yang sedang dikerjakan halaman ini.

## Definition

- **Type:** Method
- **Namespace:** `pinishi.views`
- **Class:** `PulangKeProjectTerkait`

```python
def form_project_id()
```

## Remarks

Selama objeknya ada, dari objeknya; pada `UpdateView` dan `DeleteView`
objek itu sudah terisi saat halaman dirender. `CreateView` belum punya
objek, dan di situ sumbernya cuma `?project_id=` yang dibawa tautan
Tambah di dashboard. Parameter yang tidak dikirim atau tidak berupa
angka dianggap tidak ada.

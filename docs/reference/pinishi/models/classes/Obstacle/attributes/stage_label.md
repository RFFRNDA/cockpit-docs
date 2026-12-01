# stage_label

Nama tahap yang terbaca orang, atau None kalau tahapnya tidak diisi.

## Definition

- **Type:** Attribute
- **Namespace:** `pinishi.models`
- **Class:** `Obstacle`

## Remarks

`get_process_type_display()` memulangkan string kosong untuk nilai
kosong, dan string kosong di template tidak bisa dibedakan dari tahap
bernama kosong oleh `{% if %}`. Yang dipulangkan di sini None, supaya
template memilih antara menggambar tag tahap atau tidak sama sekali.

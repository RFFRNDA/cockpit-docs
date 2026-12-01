# Pic

A named party that can own an issue and is neither an account nor a `BatchOwner` team.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.models`
- **Bases:** `NamedLookup`

```python
class Pic
```

## Remarks

People with an account own an issue through `Obstacle.pic_user` (so a
renamed account keeps its issues), and the batch owner divisions through`Obstacle.pic_team`, so one division is not also a row here.

## Methods

| Method | Description |
| :--- | :--- |
| [clean](methods/clean.md) | Menolak nama PIC yang sama dengan pilihan divisi `BatchOwner` agar divisi dipilih lewat `Obstacle.pic_team`. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi `Meta` yang mewarisi `NamedLookup.Meta` dan menetapkan `verbose_name` menjadi 'PIC'. |

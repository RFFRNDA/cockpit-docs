# MoMAgenda

Model butir agenda 5W1H (what, why, who, when, how, how_much) di dalam satu MoM.

## Definition

- **Type:** Class
- **Namespace:** `marketing.models`
- **Bases:** `models.Model`

```python
class MoMAgenda
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [how](attributes/how.md) | Penjelasan cara pelaksanaan butir agenda rapat. |
| [how_much](attributes/how_much.md) | Besaran biaya atau kebutuhan sumber daya pada butir agenda rapat. |
| [mom](attributes/mom.md) | Relasi ForeignKey ke catatan MoM induk. |
| [what](attributes/what.md) | Topik atau pokok pembahasan pada butir agenda rapat. |
| [when](attributes/when.md) | Tanggal tenggat atau pelaksanaan opsional untuk butir agenda rapat. |
| [who](attributes/who.md) | Penanggung jawab (PIC) butir agenda rapat. |
| [why](attributes/why.md) | Alasan atau latar belakang butir agenda rapat. |

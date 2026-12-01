# MilestoneProcessItem

A line under a process: a detail (an attached PO, a document) or an approval step to tick off.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.models`
- **Bases:** `models.Model`

```python
class MilestoneProcessItem
```

## Remarks

One table for both, told apart by `kind`: they are the same shape and are
edited the same way on the page; only approval steps use `done`.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [done](attributes/done.md) | Penanda boolean apakah item bertipe `APPROVAL` sudah dicentang selesai. |
| [kind](attributes/kind.md) | Jenis item pada langkah milestone berdasarkan `MilestoneProcessItem.Kind`. |
| [process](attributes/process.md) | FK ke `MilestoneProcess` induk tempat item ini berada. |
| [seq](attributes/seq.md) | Nomor urut tampilan item di dalam proses milestone. |
| [text](attributes/text.md) | Teks uraian rincian atau langkah approval. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Kind` | Pilihan `TextChoices` untuk jenis baris item proses milestone (`Rincian` atau `Approval`). |
| `Meta` | Konfigurasi `Meta` yang mengurutkan item proses menurut `seq` lalu `pk`. |

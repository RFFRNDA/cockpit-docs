# CashFlowEntryOverride

Keputusan manusia yang menimpa satu kolom hasil ETL, ditempel ulang tiap run.

## Definition

- **Type:** Class
- **Namespace:** `finance.models`
- **Bases:** `models.Model`

```python
class CashFlowEntryOverride
```

## Remarks

Sebagian baris hasil ETL mendarat di center pengganti karena kolom sumber di
ERP tidak menjawab pertanyaan yang diajukan kolom tujuannya. Pemegang
prosesnya sering tahu jawabannya per baris, dan sebelum tabel ini tidak ada
tempat menaruhnya: mengetiknya ke entri hilang pada rerun berikutnya karena`revenue_centre` termasuk kolom yang ditimpa ETL, sedangkan mengubah aturan
pemetaan menggeser seluruh baris sekaligus.

**Kuncinya baris sumber, bukan `CashFlowEntry`.** Entri boleh dihapus dan
dibuat ulang -- `--prune` melakukannya, dan pergantian `split_count` juga --
sedangkan baris ERP yang jadi asalnya tetap. Kunci yang sama persis dengan`CashFlowEntrySource` supaya keduanya menunjuk hal yang sama tanpa
penerjemahan, termasuk untuk pecahan.

**Bukan "kunci baris ini dari ETL".** Yang ditimpa satu kolom, bukan
barisnya: nominal, tanggal, dan status tetap mengikuti ERP, karena di sana
ERP memang sumber yang benar dan koreksi manusia tidak menjadikannya usang.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [base_revenue_centre_code](attributes/base_revenue_centre_code.md) | CharField kode revenue center hasil perhitungan ETL saat override dibuat sebagai merge base. |
| [created_at](attributes/created_at.md) | DateTimeField (`auto_now_add=True`) waktu dibuatnya keputusan override. |
| [decided_by](attributes/decided_by.md) | CharField opsional nama pihak yang menetapkan keputusan override. |
| [reason](attributes/reason.md) | CharField opsional alasan penimpaan revenue center hasil ETL. |
| [revenue_centre](attributes/revenue_centre.md) | ForeignKey (`PROTECT`) ke `CenterData` sebagai revenue center pengganti yang ditetapkan manusia. |
| [source_id](attributes/source_id.md) | BigIntegerField primary key baris pada tabel sumber eksternal. |
| [source_table](attributes/source_table.md) | CharField nama tabel asal pada sistem sumber eksternal. |
| [split_index](attributes/split_index.md) | PositiveSmallIntegerField indeks pecahan entri dari satu baris sumber (default `0`). |
| [updated_at](attributes/updated_at.md) | DateTimeField (`auto_now=True`) waktu pembaruan terakhir baris override. |

## Methods

| Method | Description |
| :--- | :--- |
| [applies_to](methods/applies_to.md) | Apakah koreksi ini masih berlaku untuk hasil ETL sekarang. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi unique constraint pada kombinasi `source_table`, `source_id`, dan `split_index`. |

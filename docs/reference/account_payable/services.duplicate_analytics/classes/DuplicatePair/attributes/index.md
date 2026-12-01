# Attributes (DuplicatePair)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [confidence](confidence.md) | - | Properti yang mengembalikan tingkat keyakinan numerik dari `CONFIDENCE` sesuai `rule` pasangan. |
| [entry1](entry1.md) | `int` | ID `APEntry` tertua dalam grup duplikat yang menjadi pembanding awal. |
| [entry2](entry2.md) | `int` | ID `APEntry` lain dalam grup yang terindikasi sebagai duplikat dari `entry1`. |
| [rule](rule.md) | `str` | Kode aturan pencocokan (`SAME_DOCUMENT` atau `SAME_VENDOR_AMOUNT`) yang menemukan pasangan. |

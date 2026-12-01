# lunas_penuh

Tiap baris jadwal order ini sudah dibayar?

## Definition

- **Type:** Attribute
- **Namespace:** `shipfund.models`
- **Class:** `Order`

## Remarks

Ditanyakan ke jadwalnya, bukan dibaca dari `status`: kolom itu justru
yang disetel dari jawaban ini, dan pertanyaan yang menjawab dirinya
sendiri tidak menahan apa-apa. Order tanpa satu pun baris jadwal
dijawab False -- ia belum pernah menerima setoran, jadi tidak ada yang
lunas.

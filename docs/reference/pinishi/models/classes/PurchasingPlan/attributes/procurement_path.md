# procurement_path

Seluruh tahap pengadaan, berikut mana yang sudah punya catatan.

## Definition

- **Type:** Attribute
- **Namespace:** `pinishi.models`
- **Class:** `PurchasingPlan`

## Remarks

Seluruh tahap dipulangkan, bukan hanya yang terisi. Menampilkan yang
terisi saja membuat rantainya tidak pernah terlihat utuh: pembaca tidak
bisa membedakan tahap yang dilewati dari tahap yang belum sampai, dan
material yang belum disentuh sama sekali tidak menampilkan apa pun.

Satu tahap boleh punya lebih dari satu aktivitas, misalnya satu per
pengiriman. `catatan` aktivitas yang pertama dicatat, dan tahapnya baru`selesai` kalau semua aktivitasnya selesai. Dulu `selesai` dibaca dari
satu aktivitas yang kebetulan terbaca pertama, sehingga Shipment ETD bisa
terbaca tuntas saat pengiriman kedua belum berangkat.

Batch yang punya daftar pengiriman mengikuti pengiriman yang **paling
lambat** (lihat `shipment_path`): batch belum dianggap sampai selama
masih ada sisa yang belum menyusul.

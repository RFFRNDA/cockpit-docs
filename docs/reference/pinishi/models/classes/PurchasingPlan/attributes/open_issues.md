# open_issues

Isu register yang menunjuk batch ini dan belum ditutup.

## Definition

- **Type:** Attribute
- **Namespace:** `pinishi.models`
- **Class:** `PurchasingPlan`

## Remarks

Dibedakan dari `stage_issues`, yang membaca kolom kendala pada aktivitas
tahap. Kolom itu catatan: ia tidak punya PIC selain penulisnya dan tidak
punya cara dinyatakan selesai, jadi yang tergambar darinya tidak pernah
bisa disebut daftar isu terbuka. Yang di sini punya keduanya.

Memakai `all()` alih-alih `filter()` supaya `prefetch_related` di view
terpakai; memfilter di database membuang cache prefetch dan
mengembalikan satu query per batch.

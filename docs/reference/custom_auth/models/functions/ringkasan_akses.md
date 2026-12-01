# ringkasan_akses

Akses `user` ke tiap modul, beserta asal jawabannya.

## Definition

- **Type:** Function
- **Namespace:** `custom_auth.models`

```python
def ringkasan_akses(user)
```

## Remarks

Satu baris per app yang terbuka, ditambah baris untuk app yang **jatah
role-nya dibatalkan** sebuah `deny`. Yang terakhir itu justru yang paling
perlu terlihat: pencabutan tidak meninggalkan jejak apa pun di layar --
modulnya cuma hilang -- jadi tanpa barisnya sendiri, satu-satunya cara
mengetahui kenapa seseorang kehilangan akses adalah membaca daftar
penyesuaiannya satu per satu.

App yang memang tidak pernah terbuka untuk orang ini tidak disebut sama
sekali.

Sengaja tinggal di sini, bukan di `admin.py`: jawabannya harus datang dari`can()` yang sama dengan yang dipakai `AppAccessMiddleware`. Ringkasan yang
dihitung dengan cara sendiri akan berpisah dari yang ditegakkan, dan layar
yang menjanjikan akses yang ternyata ditolak lebih menyesatkan daripada
tidak ada layar sama sekali.
`asal` disusun dengan menanyakan ulang jatah role-nya saja, lalu
membandingkannya dengan jawaban akhir. Itu satu-satunya cara menyebut "dari
role" versus "dari penyesuaian" tanpa menyalin logika resolusinya ke sini --
dan salinan logika resolusi persis yang paling berbahaya untuk dibiarkan
berpisah.
`asal` and `label` are screen text; `origin` and `editable` carry the same
answer for code, so nothing has to compare the wording.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `user` | - | - |

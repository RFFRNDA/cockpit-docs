# FormIsuTersempit

Menyiapkan form isu dari layar tempat tombolnya ditekan.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.views`

```python
class FormIsuTersempit
```

## Remarks

Dua hal disiapkan: dropdown batch dipersempit ke project yang sedang dibuka,
dan batch berikut tahapnya diisikan lebih dulu kalau tautannya membawa
keduanya. Kartu batch di panel material sudah tahu keduanya, jadi menuntut
orang memilih ulang di form cuma menyalin apa yang sudah di layar.

Bersandar pada query string di sini tidak menyentuh larangan di
md_files/design/13-tujuan-sesudah-simpan.md §3: yang dilarang di sana tujuan
**sesudah simpan**, sedangkan yang disiapkan di sini isi form sebelum
disimpan. Nilai yang salah kiriman tidak lolos jadi data, karena`Obstacle.clean()` memeriksa ulang batchnya pada apa yang dikirim.

## Methods

| Method | Description |
| :--- | :--- |
| [get_form_kwargs](methods/get_form_kwargs.md) | Menyuntikkan argumen `project` dari `project_form()` ke kwargs form isu. |
| [get_initial](methods/get_initial.md) | Mengisi nilai awal `project`, `purchasing_plan` (dari `?plan_id=`), dan `process_type` (dari `?stage=` yang valid) pada form isu. |
| [project_form](methods/project_form.md) | Mengambil objek `Project` dari instance isu yang sedang diedit atau dari query parameter `?project_id=`. |

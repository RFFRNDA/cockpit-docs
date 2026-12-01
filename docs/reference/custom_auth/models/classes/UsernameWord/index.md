# UsernameWord

A word of usernames that is not a person's name: a post (`kadiv`), a unit (`sc`), an abbreviation (`adm`).

## Definition

- **Type:** Class
- **Namespace:** `custom_auth.models`
- **Bases:** `models.Model`

```python
class UsernameWord
```

## Remarks

Read only when someone has no full name, to make their username readable (`clean_username`). A username read
wrongly is fixed with a row here, not by editing the account.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [before_name](attributes/before_name.md) | Penanda apakah kata jabatan atau unit di awal username ini dihilangkan saat diikuti kata nama orang. |
| [word](attributes/word.md) | Kata token unik berhuruf kecil sebagaimana muncul di dalam username untuk dikenali clean_username. |
| [written](attributes/written.md) | Bentuk penulisan baku kata tersebut saat ditampilkan di layar oleh clean_username. |

## Methods

| Method | Description |
| :--- | :--- |
| [save](methods/save.md) | Menormalisasi word dengan memangkas spasi dan mengubahnya ke huruf kecil sebelum menyimpan baris UsernameWord. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi metadata model UsernameWord untuk mengurutkan kata berdasarkan word. |

# Tile

One box of the figure strip, drawn by the shared health tile (design doc 18 §3).

## Definition

- **Type:** Class
- **Namespace:** `budget_cash.views`

```python
class Tile(key: str, label: str, value: str, sub: str, state: str, basis: str, href: str)
```

## Remarks

`href` in place of an in-page anchor, because only the active tab's panel is rendered.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [basis](attributes/basis.md) | Teks penjelasan rumus atau sumber angka kotak KPI yang ditampilkan sebagai tooltip. |
| [has_bar](attributes/has_bar.md) | Penanda boolean atribut kelas bahwa tile ini tidak menampilkan progress bar (`False`). |
| [href](attributes/href.md) | Tautan URL tujuan (beserta query tab dan anchor bagian) saat tile KPI diklik. |
| [key](attributes/key.md) | Kunci pengenal unik tile pada strip kesehatan proyek. |
| [label](attributes/label.md) | Judul label kotak KPI yang dibaca pengguna. |
| [state](attributes/state.md) | Kode status kesehatan tile (`GOOD`, `WARN`, `BAD`, `INFO`, atau `EMPTY`). |
| [state_label](attributes/state_label.md) | Property yang menerjemahkan `state` menjadi label bahasa Indonesia melalui `STATE_LABELS`. |
| [sub](attributes/sub.md) | Teks ringkasan sekunder di bawah angka utama kotak KPI. |
| [value](attributes/value.md) | Nilai utama terformat yang ditampilkan pada kotak KPI. |

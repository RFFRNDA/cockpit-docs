# discussion_context

50 pesan terbaru (terbaru dulu; template membaliknya lewat `flex-col-reverse` supaya area gulir terbuka di pesan terbaru), plus jumlah yang tidak ikut.

## Definition

- **Type:** Function
- **Namespace:** `marketing.views`

```python
def discussion_context(project)
```

## Remarks

Kartunya sedang tidak dipasang di dashboard (keputusan user 23 Sep 2026);
model, URL, dan view dibiarkan supaya memasangnya lagi cukup di template.

ponytail: tanpa polling seperti pinishi; pesan baru terlihat saat halaman
dimuat ulang. Tambahkan polling kalau tim perlu chat real-time.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `project` | - | - |

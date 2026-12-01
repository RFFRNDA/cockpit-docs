# DuplicatePair

`entry2` looks like a copy of `entry1`, the oldest AP of its group, by `rule`.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.services.duplicate_analytics`
- **Bases:** `NamedTuple`

```python
class DuplicatePair
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [confidence](attributes/confidence.md) | Properti yang mengembalikan tingkat keyakinan numerik dari `CONFIDENCE` sesuai `rule` pasangan. |
| [entry1](attributes/entry1.md) | ID `APEntry` tertua dalam grup duplikat yang menjadi pembanding awal. |
| [entry2](attributes/entry2.md) | ID `APEntry` lain dalam grup yang terindikasi sebagai duplikat dari `entry1`. |
| [rule](attributes/rule.md) | Kode aturan pencocokan (`SAME_DOCUMENT` atau `SAME_VENDOR_AMOUNT`) yang menemukan pasangan. |

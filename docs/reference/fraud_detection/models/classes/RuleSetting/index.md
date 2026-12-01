# RuleSetting

What a reviewer set for one rule: on or off, and its numbers. A rule with no row runs on its defaults.

## Definition

- **Type:** Class
- **Namespace:** `fraud_detection.models`
- **Bases:** `models.Model`

```python
class RuleSetting
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [enabled](attributes/enabled.md) | BooleanField penanda apakah aturan deteksi aktif dijalankan saat pemindaian (default `True`). |
| [params](attributes/params.md) | JSONField kamus parameter konfigurasi aturan yang menimpa nilai bawaan. |
| [rule_key](attributes/rule_key.md) | CharField unik kunci aturan deteksi yang pengaturannya disimpan. |

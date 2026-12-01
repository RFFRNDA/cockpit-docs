# ComponentType

The part of the ship a work group buys for, finer than the SWBS group IM4 records: IM4 keeps no component type for a work group anywhere (checked across its tables 3 Nov 2026), so it is read off the work group's name.

## Definition

- **Type:** Class
- **Namespace:** `scm.models`
- **Bases:** `models.TextChoices`

```python
class ComponentType
```

## Remarks

Main engine and transmission are apart because their lead times are what SCM plans a ship around.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [AUXILIARY](attributes/AUXILIARY.md) | Nilai pilihan `ComponentType` untuk komponen sistem bantu permesinan. |
| [DECK](attributes/DECK.md) | Nilai pilihan `ComponentType` untuk peralatan geladak dan alat angkat. |
| [ELECTRICAL](attributes/ELECTRICAL.md) | Nilai pilihan `ComponentType` untuk pembangkit dan distribusi listrik. |
| [HULL](attributes/HULL.md) | Nilai pilihan `ComponentType` untuk lambung dan material struktur kapal. |
| [MAIN_ENGINE](attributes/MAIN_ENGINE.md) | Nilai pilihan `ComponentType` untuk mesin penggerak utama kapal. |
| [NAVIGATION](attributes/NAVIGATION.md) | Nilai pilihan `ComponentType` untuk peralatan navigasi dan komunikasi. |
| [OTHER](attributes/OTHER.md) | Nilai pilihan `ComponentType` untuk kategori komponen lain di luar kelompok utama. |
| [OUTFITTING](attributes/OUTFITTING.md) | Nilai pilihan `ComponentType` untuk material outfitting dan akomodasi. |
| [PIPING](attributes/PIPING.md) | Nilai pilihan `ComponentType` untuk pipa, katup, dan fitting. |
| [PROPULSION](attributes/PROPULSION.md) | Nilai pilihan `ComponentType` untuk sistem transmisi dan propulsor. |
| [WEAPONS](attributes/WEAPONS.md) | Nilai pilihan `ComponentType` untuk persenjataan dan sistem misi. |

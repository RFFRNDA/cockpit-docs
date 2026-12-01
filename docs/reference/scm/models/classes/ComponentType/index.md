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
| [AUXILIARY](attributes/AUXILIARY.md) | - |
| [DECK](attributes/DECK.md) | - |
| [ELECTRICAL](attributes/ELECTRICAL.md) | - |
| [HULL](attributes/HULL.md) | - |
| [MAIN_ENGINE](attributes/MAIN_ENGINE.md) | - |
| [NAVIGATION](attributes/NAVIGATION.md) | - |
| [OTHER](attributes/OTHER.md) | - |
| [OUTFITTING](attributes/OUTFITTING.md) | - |
| [PIPING](attributes/PIPING.md) | - |
| [PROPULSION](attributes/PROPULSION.md) | - |
| [WEAPONS](attributes/WEAPONS.md) | - |

# Pic

A named party that can own an issue and is neither an account nor a `BatchOwner` team.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.models`
- **Bases:** `NamedLookup`

```python
class Pic
```

## Remarks

People with an account own an issue through `Obstacle.pic_user` (so a
renamed account keeps its issues), and the batch owner divisions through`Obstacle.pic_team`, so one division is not also a row here.

## Methods

| Method | Description |
| :--- | :--- |
| [clean](methods/clean.md) | - |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |

# WorkGroupClass

The lead-time class and component type of every work group bearing this name, in any project.

## Definition

- **Type:** Class
- **Namespace:** `scm.models`
- **Bases:** `models.Model`

```python
class WorkGroupClass
```

## Remarks

Keyed by name, not by work group, so a class outlives the ETL that replaces
the work groups, and a name met again on the next ship is classed already.`source` covers both answers: SCM confirms a name's class and component together.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [component](attributes/component.md) | - |
| [confirmed](attributes/confirmed.md) | - |
| [key](attributes/key.md) | - |
| [lead_class](attributes/lead_class.md) | - |
| [name](attributes/name.md) | - |
| [objects](attributes/objects.md) | - |
| [source](attributes/source.md) | - |
| [SOURCE_CHOICES](attributes/SOURCE_CHOICES.md) | - |
| [SOURCE_LLM](attributes/SOURCE_LLM.md) | - |
| [SOURCE_SCM](attributes/SOURCE_SCM.md) | - |
| [updated_at](attributes/updated_at.md) | - |

## Methods

| Method | Description |
| :--- | :--- |
| [confirm](methods/confirm.md) | SCM's answer for this name; a proposal never overwrites it afterwards. |
| [key_of](methods/key_of.md) | Case, spacing and punctuation dropped: the ERP writes "Batch 2" and "Batch-2" for one work group. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |

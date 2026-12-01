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
| [component](attributes/component.md) | Jenis komponen kapal sesuai `ComponentType` untuk nama work group ini. |
| [confirmed](attributes/confirmed.md) | Properti boolean yang bernilai True jika `source` sama dengan `SOURCE_SCM`. |
| [key](attributes/key.md) | Kunci ternormalisasi unik hasil `key_of(name)` sebagai identitas nama work group. |
| [lead_class](attributes/lead_class.md) | Kelas lead time dari `LeadClass` yang ditetapkan untuk nama work group ini. |
| [name](attributes/name.md) | Nama work group asli saat pertama kali dicatat. |
| [objects](attributes/objects.md) | Manager model berbasis `GuardedQuerySet` untuk kueri `WorkGroupClass`. |
| [source](attributes/source.md) | Asal klasifikasi aktif saat ini sesuai `SOURCE_CHOICES`. |
| [SOURCE_CHOICES](attributes/SOURCE_CHOICES.md) | Daftar pilihan asal klasifikasi work group antara usulan LLM dan pengesahan SCM. |
| [SOURCE_LLM](attributes/SOURCE_LLM.md) | Konstanta nilai sumber `'llm'` untuk klasifikasi usulan model bahasa. |
| [SOURCE_SCM](attributes/SOURCE_SCM.md) | Konstanta nilai sumber `'scm'` untuk klasifikasi yang disahkan SCM. |
| [updated_at](attributes/updated_at.md) | Timestamp pembaruan terakhir klasifikasi nama work group. |

## Methods

| Method | Description |
| :--- | :--- |
| [confirm](methods/confirm.md) | SCM's answer for this name; a proposal never overwrites it afterwards. |
| [key_of](methods/key_of.md) | Case, spacing and punctuation dropped: the ERP writes "Batch 2" and "Batch-2" for one work group. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |

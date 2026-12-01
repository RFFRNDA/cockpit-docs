# Attributes (WorkGroupClass)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [component](component.md) | - | Jenis komponen kapal sesuai `ComponentType` untuk nama work group ini. |
| [confirmed](confirmed.md) | `bool` | Properti boolean yang bernilai True jika `source` sama dengan `SOURCE_SCM`. |
| [key](key.md) | - | Kunci ternormalisasi unik hasil `key_of(name)` sebagai identitas nama work group. |
| [lead_class](lead_class.md) | - | Kelas lead time dari `LeadClass` yang ditetapkan untuk nama work group ini. |
| [name](name.md) | - | Nama work group asli saat pertama kali dicatat. |
| [objects](objects.md) | - | Manager model berbasis `GuardedQuerySet` untuk kueri `WorkGroupClass`. |
| [source](source.md) | - | Asal klasifikasi aktif saat ini sesuai `SOURCE_CHOICES`. |
| [SOURCE_CHOICES](SOURCE_CHOICES.md) | - | Daftar pilihan asal klasifikasi work group antara usulan LLM dan pengesahan SCM. |
| [SOURCE_LLM](SOURCE_LLM.md) | - | Konstanta nilai sumber `'llm'` untuk klasifikasi usulan model bahasa. |
| [SOURCE_SCM](SOURCE_SCM.md) | - | Konstanta nilai sumber `'scm'` untuk klasifikasi yang disahkan SCM. |
| [updated_at](updated_at.md) | - | Timestamp pembaruan terakhir klasifikasi nama work group. |

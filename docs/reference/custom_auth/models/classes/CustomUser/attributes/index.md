# Attributes (CustomUser)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [audit_prefetch](audit_prefetch.md) | - | Tuple relasi ('roles',) yang di-prefetch untuk get_additional_data sebelum penghapusan akun oleh audit.batch. |
| [department](department.md) | - | Keterangan deskriptif departemen asal pengguna pada struktur organisasi. |
| [directorate](directorate.md) | - | Keterangan deskriptif direktorat asal pengguna pada struktur organisasi. |
| [division](division.md) | - | Keterangan deskriptif divisi asal pengguna pada struktur organisasi. |
| [greeting_name](greeting_name.md) | - | How the landing addresses this person: "CEO Mr Djenod". The most senior post their roles give, their salutation, and their full name, or their username read as a name when none is filled. A part that is empty is left out: no post for a role that is none, no Mr or Ms unless declared. |
| [objects](objects.md) | - | Manager default CustomUser yang menggunakan CustomUserManager. |
| [role_ids](role_ids.md) | - | Primary keys of this person's roles, read with the rest of their access: no query of its own. |
| [role_label](role_label.md) | - | Names of this person's roles, for the screen: a label, never a condition. |
| [roles](roles.md) | - | Relasi ManyToMany ke Role yang menjadi sumber paket izin RBAC bawaan pengguna. |
| [salutation](salutation.md) | - | Gelar sapaan pengguna (Mr atau Ms) yang ditetapkan administrator untuk pembentukan greeting_name. |
| [whatsapp_number](whatsapp_number.md) | - | Nomor WhatsApp pribadi pengguna dalam format '62...' yang divalidasi dengan WHATSAPP_NUMBER untuk pengiriman notifikasi. |

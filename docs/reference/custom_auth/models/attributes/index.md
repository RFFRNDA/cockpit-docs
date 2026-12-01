# Attributes (custom_auth.models)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [ACCESS_CHUNK](ACCESS_CHUNK.md) | - | Ukuran batch (50 pengguna) yang dibaca sekaligus oleh CustomUserManager.holders_any saat melakukan preload_access. |
| [ACTION_ADD](ACTION_ADD.md) | - | Konstanta string 'add' yang merepresentasikan aksi penambahan data pada baris izin RBAC. |
| [ACTION_CHANGE](ACTION_CHANGE.md) | - | Konstanta string 'change' yang merepresentasikan aksi pengubahan data pada baris izin RBAC. |
| [ACTION_CHOICES](ACTION_CHOICES.md) | - | Daftar tuple pilihan aksi RBAC (view, add, change, delete, edit) untuk field PermissionLine.action. |
| [ACTION_DELETE](ACTION_DELETE.md) | - | Konstanta string 'delete' yang merepresentasikan aksi penghapusan data pada baris izin RBAC. |
| [ACTION_EDIT](ACTION_EDIT.md) | - | Konstanta string 'edit' yang merepresentasikan seluruh aksi tulis pada baris izin RBAC. |
| [ACTION_RANK](ACTION_RANK.md) | - | Pemetaan peringkat numerik aksi RBAC untuk evaluasi allow, di mana edit setara dengan delete pada peringkat 4. |
| [ACTION_VIEW](ACTION_VIEW.md) | - | Konstanta string 'view' yang merepresentasikan aksi baca pada baris izin RBAC. |
| [DENY_RANK](DENY_RANK.md) | - | Pemetaan peringkat numerik aksi RBAC untuk evaluasi deny, di mana deny edit menutup mulai dari tingkat add ke atas. |
| [EFFECT_ALLOW](EFFECT_ALLOW.md) | - | Konstanta string 'allow' untuk baris izin RBAC yang membuka akses. |
| [EFFECT_CHOICES](EFFECT_CHOICES.md) | - | Daftar tuple pilihan efek baris izin (allow dan deny) untuk field PermissionLine.effect. |
| [EFFECT_DENY](EFFECT_DENY.md) | - | Konstanta string 'deny' untuk baris izin RBAC yang menutup akses. |
| [FOLDS_AS_SCOPES](FOLDS_AS_SCOPES.md) | - | Tuple kode role lama (ap_bod) yang saat digabung oleh Role.follow_rename hanya memindahkan scope tanpa membawa level modul. |
| [JATAH_ALLOW_KEYS](JATAH_ALLOW_KEYS.md) | - | Pemetaan kunci daftar legacy allow pada ROLE_MODULE_ACCESS_OVERRIDES (readonly_apps, add_apps, change_apps) ke aksi RBAC terkait. |
| [JATAH_DENY_KEYS](JATAH_DENY_KEYS.md) | - | Pemetaan kunci daftar legacy deny pada ROLE_MODULE_ACCESS_OVERRIDES ke aksi penolakan RBAC yang bersesuaian. |
| [LEVEL_CHOICES](LEVEL_CHOICES.md) | - | Daftar tuple pilihan tingkat akses efektif pada matriks RBAC dari none hingga edit (Delete). |
| [LEVEL_NONE](LEVEL_NONE.md) | - | Konstanta string 'none' yang menandakan tidak adanya akses pada evaluasi level modul. |
| [LEVEL_RANK](LEVEL_RANK.md) | - | Pemetaan peringkat numerik setiap nilai LEVEL_CHOICES (0 untuk none hingga 4 untuk edit) guna perbandingan tingkat akses. |
| [MODULES](MODULES.md) | - | Tuple daftar nama modul aplikasi yang ditawarkan pada antarmuka Access Control dan dijaga AppAccessMiddleware. |
| [NARROWING_DENY](NARROWING_DENY.md) | - | Pemetaan level target ke aksi deny yang digunakan untuk menyempitkan level warisan agar berhenti pada level tersebut. |
| [RENAMED_ROLES](RENAMED_ROLES.md) | - | Pemetaan kode role lama ke tuple (kode_baru, label_lama) yang dipakai current_role_code dan Role.follow_rename. |
| [RINGKAS_LEVEL](RINGKAS_LEVEL.md) | - | Pemetaan konstanta level akses ke teks ringkas tampilan layar yang dipakai oleh ringkasan_akses. |
| [role_duplicated](role_duplicated.md) | - | Django Signal yang dikirim oleh Role.duplicate_from dengan argumen source dan target agar aplikasi lain menyalin data terkait role tersebut. |
| [role_merged](role_merged.md) | - | Django Signal yang dikirim oleh Role.merge_into sebelum menghapus source agar data milik aplikasi lain dipindahkan ke target. |
| [WHATSAPP_NUMBER](WHATSAPP_NUMBER.md) | - | Pola regex terkompilasi untuk memvalidasi nomor WhatsApp Indonesia dalam format internasional tanpa '+' (62...). |
| [WILDCARD](WILDCARD.md) | - | Konstanta string '*' yang merepresentasikan kunci akses wildcard untuk seluruh modul dan scope. |

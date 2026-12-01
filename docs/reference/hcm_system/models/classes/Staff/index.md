# Staff

Model profil karyawan HCM beserta nomor induk, divisi, departemen, akun pengguna, dan relasi ke atasan.

## Definition

- **Type:** Class
- **Namespace:** `hcm_system.models`
- **Bases:** `models.Model`

```python
class Staff
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [department](attributes/department.md) | Nama departemen tempat karyawan bertugas. |
| [division](attributes/division.md) | Nama divisi tempat karyawan bertugas. |
| [employee_id](attributes/employee_id.md) | Nomor induk atau ID unik karyawan. |
| [name](attributes/name.md) | Nama lengkap karyawan. |
| [superordinate](attributes/superordinate.md) | Relasi ForeignKey rekursif opsional ke Staff atasan langsung. |
| [user](attributes/user.md) | Relasi OneToOne opsional ke model user autentikasi Django. |

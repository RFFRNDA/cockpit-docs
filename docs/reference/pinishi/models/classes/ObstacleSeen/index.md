# ObstacleSeen

When a user last opened a project's Obstacles tab, per user and project.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.models`
- **Bases:** `models.Model`

```python
class ObstacleSeen
```

## Remarks

Per user so one person opening the tab does not clear the badge for others.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [project](attributes/project.md) | FK ke `Project` yang tab Obstacles-nya dibuka. |
| [seen_at](attributes/seen_at.md) | Waktu terakhir pengguna membuka tab Obstacles pada proyek terkait. |
| [user](attributes/user.md) | FK ke akun pengguna yang membuka tab Obstacles. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi `Meta` dengan constraint keunikan untuk setiap pasangan `user` dan `project`. |

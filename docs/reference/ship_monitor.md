# ship_monitor

## `ship_monitor.models`

Admin-editable adjustments to the landing navigation registry, and the visits its band ranks.

Lives next to `ship_monitor/landing_nav.py` on purpose: `TREE` stays the only
place a node is defined, and a row here can only adjust one of its nodes or
point at one.

### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `NavNodeOverride` | One admin adjustment to one static node or group of `landing_nav.TREE`. |
| `PageVisit` | How often one person opened one page on one day: what the "Quick Access" band ranks. |
| `QuickAccessPin` | One node of `landing_nav.TREE` offered in the "Quick Access" band to everyone who holds one role, at an order. |

| Function | Ringkasan |
| :--- | :--- |
| `carry_pins_to_merged_role` | The holders of a merged role keep its pins: they go to `target`, the lower order winning where it pins the node too. |
| `copy_pins_to_duplicated_role` | A role made by Duplicate starts with the pins of the role it copies. |
| `override_key_choices` | Keys of the nodes an override may address, read from `TREE` on demand. |
| `pinnable_key_choices` | Keys of the nodes a band may pin: the static nodes that open a page. A group opens none, and a node with no |

### `class ship_monitor.models.NavNodeOverride`

```python
class NavNodeOverride
```

**Bases:** `models.Model`

One admin adjustment to one static node or group of `landing_nav.TREE`.

Every field left blank keeps the value written in `TREE`, so a row only
stores what the admin actually changed. A key that later disappears from
`TREE` is ignored at render time rather than raising.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `desc` | - | - |
| `hidden` | - | - |
| `key` | - | - |
| `position` | - | - |
| `title` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `clean` | - |

##### `clean`

```python
def clean()
```

### `class ship_monitor.models.PageVisit`

```python
class PageVisit
```

**Bases:** `models.Model`

How often one person opened one page on one day: what the "Quick Access" band ranks.

One row per day rather than a running total, so the ranking reads a window (`pagevisit.VISIT_WINDOW_DAYS`) and
days past it can be deleted. `path` carries the object a page shows (`/account-payable/entries/12/`), never the
query string. `title` is the page's own `<title>` at the last visit, a label only.

Not registered in the admin: it is one person's browsing record, read only by the band on their own landing.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `count` | - | - |
| `day` | - | - |
| `path` | - | - |
| `title` | - | - |
| `user` | - | - |

### `class ship_monitor.models.QuickAccessPin`

```python
class QuickAccessPin
```

**Bases:** `models.Model`

One node of `landing_nav.TREE` offered in the "Quick Access" band to everyone who holds one role, at an order.

The band shows a person's most visited pages first (`PageVisit`); pins fill what is left, so a new account or one
with few visits still gets a band. A person sees the pins of every role they hold and of the roles above them, as
`can()` reads them: a node pinned twice shows once, at the lower order. A key that later disappears from `TREE` is
ignored at render time rather than raising, as for `NavNodeOverride`.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `key` | - | - |
| `position` | - | - |
| `role` | - | - |

### `ship_monitor.models.carry_pins_to_merged_role`

```python
def ship_monitor.models.carry_pins_to_merged_role(sender, source, target, **kwargs)
```

The holders of a merged role keep its pins: they go to `target`, the lower order winning where it pins the node too.

Connected to `custom_auth.models.role_merged` in `ShipMonitorConfig.ready`, which `Role.merge_into` sends before the
role is deleted, so the rows do not go with it.

### `ship_monitor.models.copy_pins_to_duplicated_role`

```python
def ship_monitor.models.copy_pins_to_duplicated_role(sender, source, target, **kwargs)
```

A role made by Duplicate starts with the pins of the role it copies.

Connected to `custom_auth.models.role_duplicated` in `ShipMonitorConfig.ready`.

### `ship_monitor.models.override_key_choices`

```python
def ship_monitor.models.override_key_choices()
```

Keys of the nodes an override may address, read from `TREE` on demand.

A callable so the list follows `TREE` without a migration each time a node
is added. Imported lazily because `landing_nav` imports this module.

### `ship_monitor.models.pinnable_key_choices`

```python
def ship_monitor.models.pinnable_key_choices()
```

Keys of the nodes a band may pin: the static nodes that open a page. A group opens none, and a node with no
`url_name` draws no card, so neither is offered.

## `ship_monitor.views`

### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `LandingView` | Halaman depan, yang untuk pengunjung tanpa sesi adalah halaman login. |

| Function | Ringkasan |
| :--- | :--- |
| `forget_visit` | Remove one page from the person's own "Quick Access" band, as a browser's most-visited tile is removed. |
| `nav_answer` | The answer card for `q` (`ship_monitor/intent.py` `answer_card`), as HTML to put under the intent bar. |
| `nav_branch` | Sepotong isi satu cabang mindmap, sebagai <li> yang siap ditempelkan. |
| `nav_intent` | What the landing's intent bar shows for `q`: pages, projects, and visited pages, as JSON. |
| `nav_remark` | The module Secretary's reading of the answer card's rows, as JSON `{name, paragraphs}`. |
| `server_error` | The 500 page, carrying the request id and nothing else about the fault. |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `logger` | - | - |

### `class ship_monitor.views.LandingView`

```python
class LandingView
```

**Bases:** `TemplateView`

Halaman depan, yang untuk pengunjung tanpa sesi adalah halaman login.

Form username/password dan tombol IM4 SSO ada di sini, bukan di `/admin/`,
dan `settings.LOGIN_URL` menunjuk ke sini. Karena itu view ini yang harus
tahu cara memulangkan orang ke halaman yang tadi dibukanya: yang
mengirimnya ke sini `AppAccessMiddleware` atau `serve_media`, dan keduanya
sudah menuliskan halaman itu di parameter `next`.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `canvas` | - | - |
| `template_name` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get` | - |
| `get_context_data` | - |
| `post` | - |
| `tujuan_setelah_login` | `tujuan` kalau ia masih halaman di host ini, kalau tidak halaman depan. |

##### `get`

```python
def get(request, *args, **kwargs)
```

##### `get_context_data`

```python
def get_context_data(**kwargs)
```

##### `post`

```python
def post(request, *args, **kwargs)
```

##### `tujuan_setelah_login`

```python
def tujuan_setelah_login(tujuan)
```

`tujuan` kalau ia masih halaman di host ini, kalau tidak halaman depan.

`next` di sini nilai kiriman klien seperti `next` di halaman login mana
pun, jadi ia disaring dengan saringan yang sama — duduk perkaranya di
ship_monitor/redirects.py. Tanpa itu halaman login ini jadi open
redirect yang tautannya berdomain aplikasi sendiri.

### `ship_monitor.views.forget_visit`

```python
def ship_monitor.views.forget_visit(request)
```

Remove one page from the person's own "Quick Access" band, as a browser's most-visited tile is removed.

Deletes their visits to that page, so it returns only if they keep opening it.

### `ship_monitor.views.nav_answer`

```python
def ship_monitor.views.nav_answer(request)
```

The answer card for `q` (`ship_monitor/intent.py` `answer_card`), as HTML to put under the intent bar.

`project` is the project the person picked from the card's choices. A sentence no Secretary the person may read
answers gets a 404, so the bar falls back to the pages.

### `ship_monitor.views.nav_branch`

```python
def ship_monitor.views.nav_branch(request, key)
```

Sepotong isi satu cabang mindmap, sebagai <li> yang siap ditempelkan.

### `ship_monitor.views.nav_intent`

```python
def ship_monitor.views.nav_intent(request)
```

What the landing's intent bar shows for `q`: pages, projects, and visited pages, as JSON.

`enter=1` is sent when the person pressed Enter, and only then may the model be asked (`ship_monitor/intent.py`).

### `ship_monitor.views.nav_remark`

```python
def ship_monitor.views.nav_remark(request)
```

The module Secretary's reading of the answer card's rows, as JSON `{name, paragraphs}`.

Asked after the card is drawn, since the model takes seconds; empty `paragraphs` when no model answered.

### `ship_monitor.views.server_error`

```python
def ship_monitor.views.server_error(request, template_name='500.html')
```

The 500 page, carrying the request id and nothing else about the fault.

Django's own handler renders the template with no context at all, so the
page has no way to name the failure it belongs to. That leaves a reporter
with a screenshot that matches every other 500 ever served, and the person
reading the journal with no way to tell which traceback is the one.

Rendered without the request on purpose: context processors run queries and
touch the session, and this view is reached precisely when something in
that direction has already broken.

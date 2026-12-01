# token_manager

## `token_manager.models`

### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `Token` | Model to store API tokens for external services |

### `class token_manager.models.Token`

```python
class Token
```

**Bases:** `models.Model`

Model to store API tokens for external services

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `created_at` | - | - |
| `is_active` | - | - |
| `service_name` | - | - |
| `token_value` | - | - |
| `updated_at` | - | - |
| `user` | - | - |

## `token_manager.services`

### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `TokenManagerService` | Per-user tokens (API keys, model names, endpoints) kept in the Token table |

### `class token_manager.services.TokenManagerService`

```python
class TokenManagerService
```

Per-user tokens (API keys, model names, endpoints) kept in the Token table

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `delete_token` | Delete token from database |
| `get_token` | Get token from database |
| `get_tokens` | Get the tokens of `user` for several services in one read: `{service_name: Token}` |
| `save_token` | Create or update a user's token for a service |

##### `delete_token`

```python
def delete_token(user, service_name)
```

Delete token from database

##### `get_token`

```python
def get_token(user, service_name)
```

Get token from database

##### `get_tokens`

```python
def get_tokens(user, service_names)
```

Get the tokens of `user` for several services in one read: `{service_name: Token}`

##### `save_token`

```python
def save_token(user, service_name, token_value)
```

Create or update a user's token for a service

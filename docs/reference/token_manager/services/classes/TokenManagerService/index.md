# TokenManagerService

Per-user tokens (API keys, model names, endpoints) kept in the Token table

## Definition

- **Type:** Class
- **Namespace:** `token_manager.services`

```python
class TokenManagerService
```

## Methods

| Method | Description |
| :--- | :--- |
| [delete_token](methods/delete_token.md) | Delete token from database |
| [get_token](methods/get_token.md) | Get token from database |
| [get_tokens](methods/get_tokens.md) | Get the tokens of `user` for several services in one read: `{service_name: Token}` |
| [save_token](methods/save_token.md) | Create or update a user's token for a service |

# localization.services.telegram_service

Deprecated location.

## Definition

- **Type:** Module
- **Module:** Localization
- **Namespace:** `localization.services.telegram_service`

## Remarks

This module has moved to `ai_core/services/telegram_service.py` so it can be
shared by every app's agent, not just `localization` (see
AI_AGENT_TARGET_ARCHITECTURE.md and the marketing agent rollout). Kept here
as a thin re-export shim -- the file itself can't be deleted from this
session without explicit confirmation, so this avoids two divergent copies
of the same logic. Prefer importing from `ai_core.services.telegram_service`
directly in new code; this shim can be deleted manually once nothing else
references it.

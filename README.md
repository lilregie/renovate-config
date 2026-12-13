# renovate-config

Shared Renovate preset for lilregie repos. Extend it from a repo's `renovate.json`:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>lilregie/renovate-config"]
}
```

Validate changes with `mise run check` (needs Docker).

# Audiences API

Use audiences to target experiments and personalization campaigns with saved visitor rules. UXON includes system audiences and custom audiences.

## Core Commands

- `audiences.list`: list system and custom audiences for a sub-account.
- `audiences.get`: inspect one audience and its rules.
- `audiences.create`: create a custom audience.
- `audiences.update`: update a custom audience.
- `audiences.delete`: delete a custom audience.

## Agent Flow

1. Run `audiences.list` before assigning an `audienceId`.
2. Reuse an existing system or custom audience when it matches the request.
3. Create a custom audience only when no suitable saved audience exists.
4. Pass the returned `id` to `experiments.create_and_launch`, `experiments.update`, `personalization.create_and_launch`, `personalization.create`, or `personalization.update`.

## Example: List Audiences

```json
{
  "command": "audiences.list",
  "input": {
    "siteId": "site_uuid",
    "type": "all"
  }
}
```

## Example: Create A Custom Audience

```json
{
  "command": "audiences.create",
  "input": {
    "siteId": "site_uuid",
    "name": "Paid search visitors",
    "description": "Visitors from Google paid search campaigns.",
    "rules": {
      "conditions": [
        { "field": "utm_source", "operator": "equals", "value": "google" },
        { "field": "utm_medium", "operator": "equals", "value": "cpc" }
      ]
    }
  }
}
```

## Guardrails

- System audiences use IDs like `system:all-visitors` when returned by `audiences.list`.
- Do not delete or update system audiences.
- UXON snapshots audience rules into experiments and personalization experiences when saved. Later audience edits do not silently update existing campaigns.
- Re-apply `audienceId` through the campaign update command if an existing campaign should intentionally use the latest audience rules.

## Related Files

- [Experiments](experiments.md)
- [Personalization](personalization.md)

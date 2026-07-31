# Page Groups API

Use Page groups to define reusable multi-page URL scopes for personalization campaigns.

## Core Commands

- `page_groups.list`: list saved Page groups for a sub-account.
- `page_groups.get`: inspect one Page group.
- `page_groups.create`: create a reusable Page group.
- `page_groups.update`: update a Page group.
- `page_groups.delete`: delete a Page group.

## Agent Flow

1. Run `page_groups.list` before creating a duplicate group.
2. Reuse a matching Page group when one exists.
3. Create a Page group when the user defines a reusable URL scope.
4. Use the returned `pageGroupId` in personalization `pageScope` with `source: "page_group"`.

## Example: Create A Page Group

```json
{
  "command": "page_groups.create",
  "input": {
    "siteId": "site_uuid",
    "name": "Pricing pages",
    "description": "All pricing and plan URLs.",
    "defaultPreviewUrl": "https://www.example.com/pricing",
    "rules": {
      "conditions": [
        { "type": "include", "operator": "contains", "value": "/pricing" }
      ]
    }
  }
}
```

## Guardrails

- Page group rules require at least one `include` condition.
- `defaultPreviewUrl` is recommended so page-editor and preview workflows know which URL to open first.
- Do not create one-off Page groups when a direct `uxon`, `external`, or `url_patterns` page scope is enough.
- Deleting a Page group does not mean existing campaigns should be assumed safe; inspect active personalization campaigns first.

## Related Files

- [Personalization](personalization.md)

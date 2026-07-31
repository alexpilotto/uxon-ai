# Personalization API

Use personalization when the team wants different visitors to see different page experiences. Common examples include paid-search visitors seeing campaign-specific copy, returning visitors seeing a stronger CTA, or industry-specific traffic seeing more relevant proof.

UXON personalization campaigns can target a UXON page, external URL, Multi-page scope, or saved Page group. Agents can create redirect personalization through API/MCP wrappers. When a campaign needs visual Page editor changes, create a draft and complete the edit flow in UXON before launch.

## Core Commands

- `personalization.list`: list personalization campaigns for a sub-account.
- `personalization.get`: inspect one campaign, including page scope, experiences, audiences, goals, and settings.
- `personalization.create`: create a draft personalization campaign.
- `personalization.create_and_launch`: create and launch a redirect personalization campaign in one command.
- `personalization.update`: update draft setup, page scope, experiences, goals, and redirect parameter behavior.
- `personalization.set_status`: move a personalization campaign through `Draft`, `Running`, `Paused`, or `Ended`.

## Recommended Launch Flow

1. Resolve `siteId` with `subaccounts.list` if needed.
2. Resolve page scope:
   - `landing_pages.list` / `landing_pages.get` for UXON pages.
   - Direct URL for external pages.
   - `page_groups.list` / `page_groups.create` for reusable Multi-page targeting.
3. Resolve audiences with `audiences.list` or create custom audiences with `audiences.create`.
4. Resolve goals with `goals.list` or `goals.create` if measuring selected conversions.
5. Use `personalization.create_and_launch` for redirect experiences.
6. Use `personalization.create` for edit-original experiences that need Page editor changes before launch.
7. Read back with `personalization.get`.

For MCP, use tool `personalization_create_and_launch` with the same fields, plus `confirm: true` after user approval and a stable `idempotencyKey`.

## Example: Create And Launch Redirect Personalization

```json
{
  "command": "personalization.create_and_launch",
  "input": {
    "siteId": "site_uuid",
    "idempotencyKey": "paid-search-homepage-2026-07-31-001",
    "nickname": "Paid search homepage message",
    "pageScope": {
      "source": "external",
      "pageUrl": "https://www.example.com/"
    },
    "experiences": [
      {
        "name": "Paid search message",
        "experienceType": "redirect",
        "sourceType": "external",
        "pageUrl": "https://www.example.com/paid-search-homepage",
        "audienceId": "system:paid-search"
      }
    ],
    "selectedGoals": [
      { "id": "lead_goal_uuid", "name": "Lead" }
    ],
    "measureImpactEnabled": true,
    "originalComparisonPercentage": 5,
    "preserveRedirectParams": true
  }
}
```

## Example: Multi-Page Personalization With A Page Group

```json
{
  "command": "personalization.create_and_launch",
  "input": {
    "siteId": "site_uuid",
    "idempotencyKey": "pricing-smb-message-2026-07-31-001",
    "nickname": "SMB pricing message",
    "pageScope": {
      "source": "page_group",
      "pageGroupId": "page_group_uuid"
    },
    "experiences": [
      {
        "name": "SMB pricing page",
        "experienceType": "redirect",
        "sourceType": "external",
        "pageUrl": "https://www.example.com/pricing-smb",
        "audienceId": "audience_uuid"
      }
    ]
  }
}
```

## Guardrails

- `personalization.create_and_launch` is redirect-only. Do not use it for `edit_original_page`; create a draft and use the page-editor flow first.
- Each active experience must be complete before launch.
- `pageScope.source` supports `uxon`, `external`, `url_patterns`, and `page_group`. Use Multi-page wording for users; `url_patterns` is the API field name.
- Experience `audienceId` can be a saved audience UUID or `system:<key>`.
- Sending `experiences` to `personalization.update` replaces the experience list.
- Use `preserveRedirectParams: true` for redirects unless the user says otherwise.

## Related Files

- [Audiences](audiences.md)
- [Page groups](page-groups.md)
- [Reports](reports.md)

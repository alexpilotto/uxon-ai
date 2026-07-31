# Set Up External-Page Experiments

UXON can run experiments where one or both sides are external pages. External-page experiments require the UXON pixel on every external page that participates in assignment or conversion tracking. The earlier the pixel loads, the cleaner the assignment and attribution behavior.

Source Help Center article: [Set up external-page experiments in UXON AI](https://docs.uxon.ai/en/articles/15440025-set-up-external-page-experiments-in-uxon-ai)

## When You Need This

Use this setup when the experiment includes:

- UXON page vs external page.
- External page vs external page.
- URL-pattern target vs external page.

## External Page Requirements

Install the UXON pixel on:

- The external control URL.
- The external variant URL.
- External conversion pages, such as thank-you pages, checkout pages, booking confirmation pages, or custom conversion pages.

If the pixel is missing from one of those pages, UXON may not be able to assign the visitor, persist the correct variant, record exposure, or attribute conversion correctly.

## API Command

```json
{
  "command": "experiments.create_and_launch",
  "input": {
    "siteId": "site_uuid",
    "idempotencyKey": "external-page-test-2026-07-31-001",
    "nickname": "External Page Test",
    "selectedGoals": [
      { "id": "lead_goal_uuid", "name": "Lead" }
    ],
    "control": {
      "name": "Current page",
      "source": "external",
      "pageUrl": "https://www.example.com/control",
      "trafficWeight": 50
    },
    "variants": [
      {
        "name": "Variant page",
        "experienceType": "redirect",
        "sourceType": "external",
        "pageUrl": "https://www.example.com/variant",
        "trafficWeight": 50
      }
    ],
    "preserveRedirectParams": true
  }
}
```

Use `experiments.create` plus `experiments.set_status` only for draft or legacy flows. For MCP, call `experiments_create_and_launch` with `confirm: true` after approval.

## Before Launch Checklist

- Control and variant URLs match the live URLs visitors will see.
- UXON pixel is installed on every external experiment page.
- UXON pixel is installed where conversion happens.
- External domains are approved for tracking.
- Conversion event is configured and can be tested.
- Traffic filters match the campaign audience.
- Traffic weights total `100`.

## Related Files

- [Experiments API](../../skills/experiments.md)
- [Cross-domain experiment runbook](../../runbooks/cross-domain-experiment.md)

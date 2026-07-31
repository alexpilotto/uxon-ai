# A/B Testing And Experiments API

Use experiments when the team wants to compare versions and measure which one performs better. UXON experiments can test UXON landing page variants, existing website pages, external URLs, and multi-page targets.

Modern agents should use `experiments.create_and_launch` for complete redirect-based launches and reserve `experiments.create` plus `experiments.set_status` for drafts, legacy A/B-only integrations, or edit-original flows that need Page editor work before launch.

## Core Commands

- `experiments.list`: list experiments for one sub-account with live all-time pixel totals.
- `experiments.get`: get setup, status, selected goals, saved audience snapshot, targeting, stored `experiences[]`, and live totals.
- `experiments.create`: create a draft experiment.
- `experiments.create_and_launch`: create and launch a modern A/B/n redirect experiment in one command.
- `experiments.update`: update mutable experiment settings.
- `experiments.set_status`: move an experiment to `Draft`, `Running`, `Paused`, or `Ended`.
- `reports.experiment.details`: read KPI and experience-level decision context.
- `reports.experiment.chart`: read chart-ready time series keyed by experiment experience.
- `reports.experiment.channels`: read channel performance with `metrics[]` and `comparisons[]` per experience.

## Recommended Launch Flow

1. Resolve `siteId` with `subaccounts.list` if needed.
2. Resolve goals with `goals.list` or `goals.create`.
3. Resolve UXON landing page and variant IDs with `landing_pages.list` plus `landing_pages.get` or `reports.landing_page.details`.
4. Resolve audiences with `audiences.list` if targeting a saved audience.
5. Call `experiments.create_and_launch` with a stable `idempotencyKey`.
6. Read back with `experiments.get` if needed.
7. Monitor with `reports.experiment.details`, `reports.experiment.chart`, and `reports.experiment.channels`.

For MCP, use tool `experiments_create_and_launch` with the same fields, plus `confirm: true` after user approval and a stable `idempotencyKey`.

## Create And Launch A UXON Page Experiment

```json
{
  "command": "experiments.create_and_launch",
  "input": {
    "siteId": "site_uuid",
    "idempotencyKey": "homepage-headline-2026-07-31-001",
    "nickname": "Homepage headline A/B/n",
    "selectedGoals": [
      { "id": "lead_goal_uuid", "name": "Lead" }
    ],
    "control": {
      "name": "Control",
      "source": "uxon",
      "landingPageId": "lp_uuid",
      "landingPageVariantId": "lpv_control_uuid",
      "trafficWeight": 50
    },
    "variants": [
      {
        "name": "Variant B",
        "experienceType": "redirect",
        "sourceType": "uxon",
        "landingPageId": "lp_uuid",
        "landingPageVariantId": "lpv_variant_uuid",
        "trafficWeight": 50
      }
    ]
  }
}
```

## Create And Launch An External URL Experiment

```json
{
  "command": "experiments.create_and_launch",
  "input": {
    "siteId": "site_uuid",
    "idempotencyKey": "checkout-hero-2026-07-31-001",
    "nickname": "Checkout hero test",
    "selectedGoals": [
      { "id": "purchase_goal_uuid", "name": "Purchase" }
    ],
    "control": {
      "name": "Current checkout",
      "source": "external",
      "pageUrl": "https://www.example.com/checkout-a",
      "trafficWeight": 50
    },
    "variants": [
      {
        "name": "New checkout",
        "experienceType": "redirect",
        "sourceType": "external",
        "pageUrl": "https://www.example.com/checkout-b",
        "trafficWeight": 50
      }
    ],
    "preserveRedirectParams": true
  }
}
```

## Guardrails

- `control` plus all `variants[]` traffic weights must total `100`.
- `variants[]` supports up to four redirect variants.
- `experiments.create_and_launch` is redirect-only. Do not use it for `edit_original_page`; create a draft and use the page-editor flow first.
- Use Multi-page language for users. Some API fields may still use `url_patterns`.
- Never guess UXON landing page variant IDs.
- Use `audiences.list` before assigning `audienceId`; UXON snapshots audience rules when the campaign is saved.
- `system:<key>` audience IDs are valid when returned by `audiences.list`.
- Bounce cannot be combined with another goal.
- `preserveRedirectParams` defaults to `true`.

## Reports

Modern experiment reports are experience-level:

- `reports.experiment.details` returns `data.experienceReport.experiences[]`.
- `reports.experiment.chart` returns `data.series[]`; each metric row has `bucket` plus one key per series entry.
- `reports.experiment.channels` returns row-level `metrics[]` and `comparisons[]`.

Legacy fields such as `controlSessions` and `variantSessions` may still be present for simple A/B summaries, but agents should use `series`, `metrics`, and `comparisons` for A/B/n.

## Related Files

- [Audiences](audiences.md)
- [Goals](goals.md)
- [Reports](reports.md)
- [Launch experiment runbook](../runbooks/launch-ab-test.md)
- [Cross-domain experiment runbook](../runbooks/cross-domain-experiment.md)

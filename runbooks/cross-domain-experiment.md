# Run A Cross-Domain A/B/n Experiment

Run a cross-domain experiment when the team wants to compare UXON pages, existing website pages, product pages, checkout pages, or other external URLs inside one UXON experiment.

## Inputs To Collect

- `siteId`
- Primary conversion goal
- Control URL or UXON control page
- One to four redirect variants
- Experiment nickname
- Whether query parameters should be preserved
- Optional saved visitor targeting
- Stable `idempotencyKey`

## Command Sequence

### 1. Resolve Goals

```json
{
  "command": "goals.list",
  "input": {
    "siteId": "site_uuid"
  }
}
```

### 2. Resolve Audience If Needed

```json
{
  "command": "audiences.list",
  "input": {
    "siteId": "site_uuid"
  }
}
```

### 3. Create And Launch

```json
{
  "command": "experiments.create_and_launch",
  "input": {
    "siteId": "site_uuid",
    "idempotencyKey": "checkout-hero-2026-07-31-001",
    "nickname": "Checkout Hero Test",
    "selectedGoals": [
      { "id": "lead_goal_uuid", "name": "Lead" }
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
    "preserveRedirectParams": true,
    "testTrigger": "entry",
    "visitorType": "all-visitors",
    "deviceType": "all-devices"
  }
}
```

For MCP, call `experiments_create_and_launch` with the same fields plus `confirm: true` after operator approval.

### 4. Monitor Channel Results

```json
{
  "command": "reports.experiment.channels",
  "input": {
    "siteId": "site_uuid",
    "experimentId": "exp_uuid",
    "dateRange": "last-30-days",
    "conversionGoalId": "all"
  }
}
```

Use `data.series[]`, `data.rows[].metrics[]`, and `data.rows[].comparisons[]` for A/B/n channel analysis.

## Done Criteria

- External control and variant URLs are valid.
- UXON pixel is present on external pages and conversion pages.
- Operator confirmed launch.
- Experiment is running.
- Reporting command is ready for follow-up.

## Notes

- Cross-domain tests require the UXON pixel on external pages.
- Use saved audiences for visitor targeting when possible.
- Use Page groups or Multi-page targeting when the control applies across more than one URL.
- Keep `preserveRedirectParams` enabled when campaign attribution matters.

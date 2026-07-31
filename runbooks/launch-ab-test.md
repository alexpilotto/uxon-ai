# Launch An A/B/n Test With UXON Pages

Launch an experiment between UXON landing page variants by resolving goals, pages, variants, then calling `experiments.create_and_launch`.

## Inputs To Collect

- `siteId`
- Primary conversion goal
- Control landing page and variant
- One to four redirect variants
- Experiment nickname
- Traffic weights that total `100`
- Optional audience, traffic filters, device filters, or geo filters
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

### 2. Resolve Landing Pages

```json
{
  "command": "landing_pages.list",
  "input": {
    "siteId": "site_uuid"
  }
}
```

### 3. Resolve Variant IDs

```json
{
  "command": "reports.landing_page.details",
  "input": {
    "siteId": "site_uuid",
    "landingPageId": "lp_uuid"
  }
}
```

### 4. Resolve Audience If Needed

```json
{
  "command": "audiences.list",
  "input": {
    "siteId": "site_uuid"
  }
}
```

### 5. Create And Launch

```json
{
  "command": "experiments.create_and_launch",
  "input": {
    "siteId": "site_uuid",
    "idempotencyKey": "headline-test-2026-07-31-001",
    "nickname": "Headline Test",
    "selectedGoals": [
      { "id": "lead_goal_uuid", "name": "Lead" }
    ],
    "control": {
      "name": "Control",
      "source": "uxon",
      "landingPageId": "lp_control_uuid",
      "landingPageVariantId": "lpv_control_uuid",
      "trafficWeight": 50
    },
    "variants": [
      {
        "name": "Variant B",
        "experienceType": "redirect",
        "sourceType": "uxon",
        "landingPageId": "lp_variant_uuid",
        "landingPageVariantId": "lpv_variant_uuid",
        "trafficWeight": 50
      }
    ],
    "audienceId": "system:all-visitors",
    "preserveRedirectParams": true
  }
}
```

For MCP, call `experiments_create_and_launch` with the same fields plus `confirm: true` after operator approval.

### 6. Monitor Results

```json
{
  "command": "experiments.get",
  "input": {
    "siteId": "site_uuid",
    "experimentId": "exp_uuid"
  }
}
```

```json
{
  "command": "reports.experiment.details",
  "input": {
    "siteId": "site_uuid",
    "experimentId": "exp_uuid",
    "conversionGoalId": "all"
  }
}
```

Use `data.experienceReport` for decision context. Use `reports.experiment.chart` and `reports.experiment.channels` when you need trends or source-specific breakdowns.

## Done Criteria

- Experiment exists in UXON.
- Experiment status is `Running`.
- Selected goals are attached.
- Traffic weights total `100`.
- First reporting check is scheduled.

## Guardrails

- `experiments.create_and_launch` supports redirect variants only.
- Use `experiments.create` for edit-original drafts that require page-editor changes before launch.
- Never guess landing page variant IDs.

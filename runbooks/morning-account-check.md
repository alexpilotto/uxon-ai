# Morning Account Check

Run a morning account check to summarize what is live, what is running, and which landing pages, experiments, personalization campaigns, domains, or tracking setups need attention.

## Goal

Produce a short per-client summary covering live pages, running experiments, running personalization, sessions, conversions, and obvious follow-up actions.

## Command Sequence

### 1. Pull Account Health

```json
{
  "command": "reports.account_health",
  "input": {
    "dateRange": "last-30-days",
    "maxSites": 20
  }
}
```

Use `data.accountHealth.sites[]` as the first-pass summary. Use returned `nextCommands` for deeper drill-downs.

### 2. Drill Into Accounts That Need Detail

Landing page detail:

```json
{
  "command": "reports.landing_pages.summary",
  "input": {
    "siteId": "site_uuid",
    "dateRange": "last-30-days"
  }
}
```

Experiment detail:

```json
{
  "command": "reports.experiment.details",
  "input": {
    "siteId": "site_uuid",
    "experimentId": "exp_uuid",
    "dateRange": "last-30-days",
    "conversionGoalId": "all"
  }
}
```

Personalization setup detail:

```json
{
  "command": "personalization.get",
  "input": {
    "siteId": "site_uuid",
    "personalizationId": "personalization_uuid"
  }
}
```

## Output Format

For each client:

- Live landing pages
- Draft landing pages
- Running experiments
- Running personalization campaigns
- Sessions
- Conversions
- Revenue, if configured
- Attention items
- One recommended next check

## Done Criteria

- Every accessible sub-account has a summary or is intentionally skipped by `maxSites`.
- Missing tracking, stalled launches, domain issues, or underperforming campaigns are flagged.
- No write commands are run during this read-only check.

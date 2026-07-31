# Weekly Optimization Cycle

Run a weekly optimization cycle by combining account health, landing page reports, experiment results, personalization impact, form performance, channel breakdowns, calls, and revenue attribution.

## Goal

Identify what to scale, fix, pause, personalize, test, or follow up based on UXON performance data.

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

### 2. Pull Landing Page Channel Reports

```json
{
  "command": "reports.landing_page.channels",
  "input": {
    "siteId": "site_uuid",
    "landingPageId": "lp_uuid",
    "dateRange": "last-30-days"
  }
}
```

### 3. Pull Experiment Details

```json
{
  "command": "reports.experiment.details",
  "input": {
    "siteId": "site_uuid",
    "experimentId": "exp_uuid",
    "conversionGoalId": "all",
    "dateRange": "last-30-days"
  }
}
```

Use `data.experienceReport.experiences[]` for baseline-vs-experience analysis.

### 4. Pull Experiment Channel Reports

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

### 5. Inspect Personalization Campaigns

```json
{
  "command": "personalization.list",
  "input": {
    "siteId": "site_uuid"
  }
}
```

```json
{
  "command": "personalization.get",
  "input": {
    "siteId": "site_uuid",
    "personalizationId": "personalization_uuid"
  }
}
```

## Analysis Pattern

Summarize:

- Best-performing page, variant, or experience.
- Weakest channel or segment.
- Any experiment with enough signal to review.
- Any personalization campaign with impact data, missing setup, or no comparison data yet.
- Any form, lead-quality, call, or revenue signal that changes the recommendation.
- Any page with declining trend.
- Next recommended test, personalization change, form improvement, or tracking fix.

## Done Criteria

- Recommendations are tied to report data.
- High-impact changes are framed for operator approval.
- Follow-up tasks are specific enough to run next week.

# CRO Reports API

Pull CRO performance data from agents and automations. UXON reports cover account health, landing page performance, experiment results, personalization impact, channel attribution, contacts, calls, and revenue where configured.

## Account Health

- `reports.account_health`: practical account snapshot across landing pages, experiments, personalization, domains, tracking, and attention items.

Use this first for broad account checks. It returns `data.accountHealth.sites[]` plus `nextCommands` for deeper drill-downs.

```json
{
  "command": "reports.account_health",
  "input": {
    "dateRange": "last-30-days",
    "maxSites": 20
  }
}
```

## Landing Page Reports

- `reports.landing_pages.summary`: current landing page inventory plus date-range pixel sessions, conversions, unique conversions, and revenue.
- `reports.landing_page.details`: detailed landing page record and variants.
- `reports.landing_page.variant_metrics`: variant-level metrics.
- `reports.landing_page.trends`: time-series landing page metrics.
- `reports.landing_page.channels`: channel attribution view for one landing page.

## Experiment Reports

- `reports.experiments.summary`: aggregate experiment totals.
- `reports.experiment.details`: experiment setup, KPI totals, and experience-level decision context.
- `reports.experiment.chart`: chart-ready time series keyed by experiment experience.
- `reports.experiment.channels`: channel-level performance with per-experience metrics and comparisons.

Experiment report output is experience-level:

- Details: use `data.experienceReport.experiences[]`, `baselineExperienceId`, `comparisonExperienceIds`, `decisionStatus`, `decisionConfidence`, `lift`, and `decision`.
- Chart: use `data.series[]`; each `sessions[]`, `goals[]`, `revenue[]`, and `conversionRate[]` row has `bucket` plus one key per series entry.
- Channels: use `data.series[]`, `data.rows[].metrics[]`, and `data.rows[].comparisons[]`.

Legacy fields such as `controlSessions` and `variantSessions` may appear for simple A/B compatibility. Do not rely on only those fields for A/B/n.

## Personalization Reports

Personalization reporting should be interpreted around whether impact measurement is enabled.

- If impact measurement is enabled, compare personalized traffic against the original comparison group.
- If impact measurement is not enabled, report performance normally and use `N/A` for lift, confidence, or decision fields.
- If a campaign has too little data, say it is still collecting data instead of inventing a winner.

Use personalization reporting alongside landing page, channel, contact, call, and revenue reports to understand whether the personalized journey is improving business outcomes.

## Contact Reports

- `reports.contacts.list`: list contacts with filters and pagination.
- `reports.contacts.detail`: fetch one contact profile and latest submission detail.

## Date Range And Timezone

Report commands default to the last 30 days when no date range is provided.

Supported `dateRange` presets: `today`, `yesterday`, `last-3-days`, `last-7-days`, `last-14-days`, `last-30-days`, `last-90-days`, `last-365-days`, and `custom`.

For custom windows, send `dateRange: "custom"` with `from` and `to` as ISO-8601 strings.

`timezone` should be a valid IANA timezone, such as `UTC`, `Australia/Brisbane`, `America/New_York`, or `Europe/London`. If omitted, UXON uses the sub-account reporting timezone, then `UTC`.

## Example: Experiment Details

```json
{
  "command": "reports.experiment.details",
  "input": {
    "siteId": "site_uuid",
    "experimentId": "exp_uuid",
    "conversionGoalId": "all",
    "dateRange": "last-30-days",
    "timezone": "Australia/Brisbane"
  }
}
```

## Agent Reporting Pattern

1. Use `reports.account_health` first for broad account checks.
2. Pull details for the page, experiment, personalization campaign, form, or channel that needs review.
3. Pull channel reports to find source-specific differences.
4. Summarize what changed, what is trustworthy, and what should be tested, personalized, or fixed next.

## Related Files

- [Morning account check](../runbooks/morning-account-check.md)
- [Weekly optimization](../runbooks/weekly-optimization.md)
- [Pull report example](../examples/curl/pull-report.sh)

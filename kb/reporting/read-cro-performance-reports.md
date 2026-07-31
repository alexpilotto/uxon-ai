# Read CRO Performance Reports From An Agent

UXON reporting commands let an agent summarize account health, landing page performance, experiment results, personalization setup, channel attribution, trends, contacts, and revenue where configured. A good reporting workflow starts with `reports.account_health`, drills into page or experiment details, then checks channel-level performance before recommending the next action.

## Recommended Report Flow

1. Run `reports.account_health` to get the first-pass account summary.
2. Use returned `nextCommands` for accounts that need detail.
3. Run detail reports for the page or experiment under review.
4. Run channel reports to find source-specific changes.
5. Use `personalization.get` for running personalization setup detail until dedicated personalization report commands exist.

## Useful Commands

```json
{
  "command": "reports.account_health",
  "input": {
    "dateRange": "last-30-days",
    "maxSites": 20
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

Experiment report commands are experience-level. Use `data.experienceReport.experiences[]` from details and `data.series[]` from chart/channels for A/B/n reporting.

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

## Agent Output Pattern

The agent should report:

- What changed.
- Which page, experiment, variant, or channel is involved.
- Which metric supports the observation.
- Whether the data is directional or strong enough to act on.
- The next recommended check or action.

## Related Files

- [Reports API](../../skills/reports.md)
- [Morning account check](../../runbooks/morning-account-check.md)
- [Weekly optimization cycle](../../runbooks/weekly-optimization.md)

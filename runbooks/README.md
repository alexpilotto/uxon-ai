# UXON Runbooks

UXON runbooks are step-by-step workflows for AI agents and operators who manage landing pages, experiments, personalization, forms, tracking, and reporting across client accounts.

Each runbook assumes the agent has access to UXON through the API command endpoint or Claude MCP connector.

## Runbook Index

- [Onboard a new client](onboard-new-client.md)
- [Launch an A/B/n test](launch-ab-test.md)
- [Launch a personalization campaign](launch-personalization-campaign.md)
- [Run a cross-domain experiment](cross-domain-experiment.md)
- [Morning account check](morning-account-check.md)
- [Weekly optimization cycle](weekly-optimization.md)
- [API/MCP production smoke test](api-mcp-production-smoke-test.md)

## Shared Safety Rules

- Resolve IDs before write commands.
- Confirm before publishing pages.
- Confirm before starting, pausing, or ending experiments or personalization campaigns.
- Confirm before changing tracking or domains.
- Use stable `idempotencyKey` values for create-and-launch wrappers.
- Read back changed resources after write commands.
- Use reports to close the loop after traffic starts.

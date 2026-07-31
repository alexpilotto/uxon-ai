# Launch A Personalization Campaign

Launch a personalization campaign when the team wants a specific visitor group to see a more relevant page experience. This API/MCP runbook covers personalization experiences that redirect visitors to a different page.

Use draft setup and the UXON Page editor when the personalization needs visual edits to the original page instead of a redirect.

## Inputs To Collect

- `siteId`
- Campaign name
- Page to personalize, or reusable Multi-page targeting
- Visitor group that should see the personalized experience
- Redirect destination for each experience
- Optional conversion goal
- Whether impact measurement should compare against the original page
- Stable `idempotencyKey`

## Command Sequence

### 1. Resolve The Sub-Account

```json
{
  "command": "subaccounts.list",
  "input": {}
}
```

### 2. Resolve Visitor Targeting

```json
{
  "command": "audiences.list",
  "input": {
    "siteId": "site_uuid"
  }
}
```

Create a custom audience only when no existing system or custom audience matches the request.

### 3. Resolve Multi-Page Targeting If Needed

```json
{
  "command": "page_groups.list",
  "input": {
    "siteId": "site_uuid"
  }
}
```

Use a direct UXON page or external URL when the campaign applies to one page. Use a Page group when the same campaign should apply across multiple matching URLs.

### 4. Resolve Goals If Measuring Impact

```json
{
  "command": "goals.list",
  "input": {
    "siteId": "site_uuid"
  }
}
```

### 5. Create And Launch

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

For MCP, call `personalization_create_and_launch` with the same fields plus `confirm: true` after operator approval.

### 6. Read Back The Campaign

```json
{
  "command": "personalization.get",
  "input": {
    "siteId": "site_uuid",
    "personalizationId": "personalization_uuid"
  }
}
```

## Done Criteria

- Campaign exists in UXON.
- Campaign status is `Running`.
- Page targeting is correct.
- Each experience has a visitor group and destination.
- Impact measurement is enabled only when the team wants original-vs-personalized comparison.
- First reporting follow-up is scheduled.

## Guardrails

- `personalization.create_and_launch` is for redirect experiences.
- Use draft setup and the Page editor for edit-original experiences.
- Use `preserveRedirectParams: true` unless the user says otherwise.
- Do not create duplicate audiences or Page groups when an existing one matches.
- Do not claim lift or confidence until enough comparison data exists.

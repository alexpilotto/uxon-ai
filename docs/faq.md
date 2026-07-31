# UXON FAQ For Claude Skills, Developers, And AI Agents

This FAQ answers technical questions about using UXON as a Claude skills-style playbook, API, and MCP execution layer for landing pages, A/B testing, split testing, attribution, and AI-driven marketing workflows.

## Is UXON a Claude skills repository?

Yes. This repository includes a public [SKILLS.md](../SKILLS.md) agent playbook, capability-specific skill guides, MCP examples, API examples, and Help Center exports. Use the [latest live SKILLS page](https://uxon.ai/api/skills) when you need the current command contract.

## Can Claude Code create landing pages with UXON?

Yes. UXON provides API commands and MCP workflows that let agents create blank landing page drafts, submit UXON AI landing page briefs, update page metadata, upload custom code variants, and publish pages after review. A typical custom-code workflow is to generate a static page bundle with Claude Code, Codex, Cursor, or v0, then upload the built ZIP through `landing_pages.code_variant.upload`.

## Is there an MCP server for A/B testing?

Yes. UXON exposes an MCP endpoint at `https://uxon.ai/api/mcp`. The MCP tool layer includes experiment workflows and command-backed tools for creating experiments, updating experiment settings, changing experiment status, and reading experiment reports.

## How do I run a cross-domain A/B experiment?

Use `experiments.create_and_launch` for complete redirect-based external URL experiments. Set `control.source` to `external`, use redirect `variants[]`, include `pageUrl` values, and send a stable `idempotencyKey`. Use `experiments.create` plus `experiments.set_status` only for draft or legacy flows.

## Can UXON test a landing page against an existing website page?

Yes. UXON experiments can compare UXON-hosted pages against existing website pages or other external URLs when the account and tracking setup support that experiment type.

## Does UXON support URL-pattern experiments?

Yes. `experiments.create` and `experiments.create_and_launch` support URL-pattern setup. URL patterns are useful when the control scope should match existing URL rules instead of a single landing page ID.

## Does UXON support audiences and personalization?

Yes. Agents can use `audiences.*` for saved targeting rules, `page_groups.*` for reusable multi-page scopes, and `personalization.*` for targeted redirect personalization campaigns.

## Does UXON support first-party conversion tracking?

Yes. UXON tracks visits, sources, pages, variants, conversion events, contacts, and revenue context through its attribution layer. Reporting commands can return landing page summaries, variant metrics, channel breakdowns, experiment charts, contact records, and revenue-related metrics where configured.

## Can UXON configure GTM, GA4, and Meta tracking?

Yes. Use `tracking.setup`. In GTM mode, UXON installs managed GTM snippets and clears direct GA4/Meta IDs to prevent duplicate firing. In direct mode, UXON disables managed GTM scripts for the selected domain and saves direct GA4 and/or Meta IDs.

## Can an AI agent pull CRO reports from UXON?

Yes. Agents can use `reports.account_health` for broad checks, then drill into commands such as `reports.landing_pages.summary`, `reports.landing_page.channels`, `reports.experiment.details`, `reports.experiment.chart`, and `reports.experiment.channels`. Experiment reports include experience-level fields for A/B/n.

## Can I automate agency client onboarding with UXON?

Yes. UXON supports sub-account creation, branding workflows, tracking setup, domain setup, landing page creation, and reporting checks. The MCP workflow `onboarding_first_client_setup` is designed for guided first-client setup in chat.

## What is an agentic CRO workflow?

An agentic CRO workflow is when an AI agent helps run the conversion optimization loop: discovering account state, pulling performance reports, creating page drafts, launching experiments after confirmation, checking results, and recommending the next optimization step.

## Does this repository contain the UXON app source code?

No. This repository documents the public UXON API, MCP connector, command patterns, examples, and runbooks. UXON itself is a hosted platform.

## Where should I start?

Start with [QUICKSTART.md](../QUICKSTART.md), then read the [latest live SKILLS page](https://uxon.ai/api/skills) for the current command catalogue and [what-is-uxon.md](what-is-uxon.md) for the platform overview. The repository [SKILLS.md](../SKILLS.md) is a readable snapshot.

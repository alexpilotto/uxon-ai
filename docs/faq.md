# UXON FAQ For Agents, Developers, And Performance Teams

This FAQ explains how UXON supports post-click marketing workflows: landing pages, experiments, personalization, multi-step forms, revenue attribution, call tracking, and agent/API execution.

## Is UXON a Claude skills repository?

Yes. This repository includes a public [SKILLS.md](../SKILLS.md) agent playbook, capability-specific skill guides, MCP examples, API examples, and Help Center exports. Use the [latest live SKILLS page](https://uxon.ai/api/skills) when you need the current command contract.

## Can Claude Code create landing pages with UXON?

Yes. UXON provides API commands and MCP workflows that let agents create blank landing page drafts, submit UXON AI landing page briefs, update page metadata, upload custom code variants, and publish pages after review. A typical custom-code workflow is to generate a static page bundle with Claude Code, Codex, Cursor, or v0, then upload the built ZIP through `landing_pages.code_variant.upload`.

## What is the difference between landing pages, experiments, and personalization?

Landing pages are pages you build and publish in UXON.

Experiments compare different versions so teams can measure what performs better. Use experiments when the main question is, "Which version wins?"

Personalization shows different experiences to different visitors. Use personalization when the main question is, "What should this visitor see?"

## Is there an MCP server for experiments?

Yes. UXON exposes an MCP endpoint at `https://uxon.ai/api/mcp`. The MCP tool layer includes workflows and command-backed tools for creating experiments, updating settings, changing status, and reading reports.

## How do I run a cross-domain A/B experiment?

Use `experiments.create_and_launch` for complete redirect-based external URL experiments. Set `control.source` to `external`, use redirect `variants[]`, include `pageUrl` values, and send a stable `idempotencyKey`. Use `experiments.create` plus `experiments.set_status` only for draft or legacy flows.

## Can UXON test a landing page against an existing website page?

Yes. UXON experiments can compare UXON-hosted pages against existing website pages or other external URLs when the account and tracking setup support that experiment type.

## Does UXON support multi-page experiments?

Yes. UXON supports multi-page targeting when the test should run across more than one URL. In API payloads, some commands may still use names such as `url_patterns`, but the product concept is Multi-page.

## Does UXON support audiences and personalization?

Yes. UXON supports saved visitor groups, reusable multi-page targeting, and personalization campaigns. Agents can use `audiences.*`, `page_groups.*`, and `personalization.*` to prepare and manage these workflows.

## Can UXON personalize existing website pages?

Yes, when the page and tracking setup support it. Personalization can be used to show different experiences to visitors based on campaign source, audience, page group, or other saved targeting rules. Agent wrappers may support redirect personalization first; visual page edits should be created through draft setup and the Page editor when required.

## Does UXON support multi-step forms and lead scoring?

Yes. UXON includes multi-step forms for lead capture, submissions, contacts, routing, and lead-quality workflows. Forms can be used with landing pages and reporting so teams can measure lead volume and quality, not just page visits.

## Does UXON support first-party conversion tracking?

Yes. UXON tracks visits, sources, pages, variants, conversion events, contacts, calls, and revenue context through its attribution layer. Reporting commands can return landing page summaries, variant metrics, channel breakdowns, experiment charts, contact records, call activity, and revenue-related metrics where configured.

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

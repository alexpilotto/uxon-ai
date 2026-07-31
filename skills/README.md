# UXON Agent Skill Guides

UXON skill guides split the public API and MCP command surface by workflow so Claude, Claude Code, developers, and AI agents can retrieve the exact actions they need.

Use these files alongside the root [SKILLS.md](../SKILLS.md), which contains the full public Claude skill / agent command playbook.

## Capability Index

- [Landing pages](landing-pages.md): create blank pages, submit AI briefs, poll generation, manage variants, publish pages, upload custom code variants, and read page reports.
- [Branding](branding.md): inspect branding readiness and adjust color variables, brand colors, logo URLs, font variables, custom font URL imports, palette name, and brand voice.
- [Experiments](experiments.md): create, inspect, update, launch, pause, and report on A/B/n experiments across UXON pages, existing website pages, external URLs, and multi-page targets.
- [Personalization](personalization.md): create and manage targeted website personalization campaigns for different visitor groups and traffic sources.
- [Audiences](audiences.md): list, create, and manage saved visitor groups used by experiments and personalization.
- [Page groups](page-groups.md): define reusable Multi-page targeting for experiments and personalization.
- [Conversion tracking](conversion-tracking.md): configure GTM or direct GA4/Meta setup with duplicate-loading guardrails.
- [Domains](domains.md): list, add, and connect domains for landing page publishing and tracking.
- [Goals](goals.md): list, create, and update conversion goals for reporting and experiments.
- [Reports](reports.md): pull landing page, experiment, channel, trend, contact, and revenue performance.
- [Contacts](contacts.md): retrieve contact records and source context.
- [Knowledge base](knowledge-base.md): search and fetch UXON Help Center articles from agents.

## Agent Rule

Resolve IDs before write commands. Most UXON write commands need `siteId`; experiments often need landing page variant IDs, goals, and optional visitor targeting resolved before launch.

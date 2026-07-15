# Copilot Space setup notes

GitHub Copilot Spaces are created in the GitHub.com UI, not as source-controlled files. This note documents the intended presenter setup for a Blue Horizon platform space grounded on this repository.

## Goal

Create a Copilot Space named **Blue Horizon Engineering Platform** that uses this repository as durable grounding for architecture, standards, custom agents, prompts, and the demo ecosystem narrative.

## Suggested grounding sources

Add this repository as the primary source:

- `mitmartin/bluehorizon-platform`

If the sibling repositories exist during a demo, add them as additional sources:

- `mitmartin/bluehorizon-excursions-api`
- `mitmartin/bluehorizon-concierge-agent`
- `mitmartin/bluehorizon-legacy-booking`

## Suggested Space description

> Blue Horizon Cruise Line's engineering platform brain: architecture, ADRs, Copilot instructions, custom agents, prompts, MCP configuration, and ecosystem guidance for the excursions API, concierge agent, and legacy booking modernization demo.

## Setup steps on GitHub.com

1. Open GitHub.com and navigate to Copilot Spaces.
2. Create a new Space named **Blue Horizon Engineering Platform**.
3. Add `mitmartin/bluehorizon-platform` as a grounding source.
4. If available, add the three sibling repositories as additional grounding sources.
5. Paste the suggested description.
6. Add starter questions:
   - "What is the Blue Horizon repository ecosystem?"
   - "How should Copilot behave in this organization?"
   - "Draft an ADR for a new guest-service integration pattern."
   - "Which repository owns changes for shore excursion availability?"
   - "What review concerns matter for the concierge agent?"
7. Save the Space and test it with presenter questions before the demo.

## Presenter talking points

- The Space is grounded in versioned engineering knowledge, not a one-off prompt.
- The platform repo makes AI guidance reviewable through pull requests.
- Custom agents and prompt files complement the Space: Spaces answer questions and ground context; agents and prompts perform repeatable work.
- MCP extends the loop by bringing approved live context from GitHub and, later, M365/WorkIQ sources.

---
name: generate-adr
description: Generate a Blue Horizon architecture decision record from options and trade-offs.
argument-hint: "Decision topic, context, options, and preferred direction"
agent: solution-architect
tools: ["read", "search"]
---

Generate an Architecture Decision Record using the style in [docs/adr](../../docs/adr).

The ADR must include:

- Title
- Status
- Date
- Context
- Decision
- Consequences
- Alternatives considered

Keep it concise but decision-grade. Tie the decision to the Blue Horizon ecosystem and call out implications for guest data, booking integrity, operational reliability, and Copilot-assisted delivery where relevant.

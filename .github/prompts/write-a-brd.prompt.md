---
name: write-a-brd
description: Turn stakeholder notes into a Blue Horizon business requirements document.
argument-hint: "Paste stakeholder notes or describe the feature"
agent: solution-architect
tools: ["read", "search"]
---

Create a Business Requirements Document for the requested Blue Horizon capability.

Use the guidance in [copilot-instructions.md](../copilot-instructions.md) and the ecosystem overview in [architecture.md](../../docs/architecture.md).

Include:

1. Executive summary
2. Business problem
3. Goals and non-goals
4. Stakeholders and personas
5. Current-state context
6. Future-state experience
7. Functional requirements
8. Non-functional requirements
9. Data classification and security considerations
10. Acceptance criteria
11. Risks, assumptions, dependencies
12. Open questions

Make the output realistic for a cruise line. Be explicit about whether the change belongs in `bluehorizon-platform`, `bluehorizon-excursions-api`, `bluehorizon-concierge-agent`, or `bluehorizon-legacy-booking`.

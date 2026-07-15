# ADR 0003: Build the guest concierge as an agentic application

- **Status**: Accepted
- **Date**: 2026-07-14

## Context

Guests expect personalized help before and during a sailing: itinerary questions, port-of-call guidance, excursion discovery, stateroom information, policy explanations, and escalation to human support. Traditional FAQ search is not enough when answers depend on booking context, voyage details, port timing, eligibility, and operational changes.

AI assistance can improve the experience, but it must not take unsafe actions or expose sensitive guest data.

## Decision

Blue Horizon will build `bluehorizon-concierge-agent` as an agentic application grounded in approved data sources and limited to approved tools. The agent may recommend, summarize, and prepare actions, but irreversible operations such as booking changes, cancellations, payments, refunds, identity updates, or manifest-affecting changes require deterministic policy checks and human or explicit guest confirmation.

The platform repository will provide shared Copilot instructions, review guidance, and architecture decisions for the agentic approach.

## Consequences

- The concierge can provide richer, context-aware assistance than static FAQ search.
- Tool boundaries, audit logs, evaluations, and prompt-injection defenses become core engineering requirements.
- Teams must maintain test coverage for grounding quality, tool choice, refusal behavior, and escalation paths.
- Product owners must define which actions are recommendation-only, confirmation-required, or prohibited.

## Alternatives considered

- **Static FAQ bot**: safer and simpler but insufficient for personalized voyage and excursion assistance.
- **Fully autonomous booking agent**: rejected because guest-impacting actions require strict controls and auditability.
- **Human-only support**: reliable but does not scale to common voyage and excursion questions.

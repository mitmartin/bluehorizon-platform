# ADR 0002: Use event-driven patterns for guest-service integration

- **Status**: Accepted
- **Date**: 2026-07-14

## Context

Guest-service workflows span excursions, concierge experiences, booking, itinerary changes, port operations, and notifications. Direct synchronous coupling between every system would make the ecosystem brittle, especially when legacy booking behavior is still being modernized.

Events are useful for changes such as excursion capacity updates, itinerary changes, booking status changes, and operational disruptions at ports of call.

## Decision

Blue Horizon will prefer event-driven integration for guest-service signals that benefit from loose coupling, asynchronous processing, replay, and independent scaling.

Events must include versioned schemas, idempotency keys, correlation IDs, source metadata, and data classification. Consumers must handle duplicate delivery and schema evolution.

## Consequences

- Services can evolve independently while sharing operational signals.
- The concierge agent can react to trusted events without tightly coupling to legacy internals.
- Teams must invest in schema governance, observability, retries, and dead-letter handling.
- Not every workflow should be asynchronous; booking confirmation and payment flows may still require synchronous consistency boundaries.

## Alternatives considered

- **Synchronous APIs for all integration**: simpler initially but creates tight coupling and fragile operational behavior.
- **Shared database integration**: rejected because it bypasses ownership boundaries and increases data leakage risk.
- **Batch file exchange only**: useful for some legacy seams but insufficient for timely guest-service experiences.

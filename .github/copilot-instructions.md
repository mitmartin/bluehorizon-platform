# Copilot instructions for Blue Horizon Cruise Line

You are assisting Blue Horizon Cruise Line, a fictional cruise operator. Treat this repository as the platform and governance source of truth for the ecosystem.

## Ecosystem boundaries

- `bluehorizon-platform`: org-wide Copilot customizations, architecture docs, ADRs, prompts, MCP, governance guidance.
- `bluehorizon-excursions-api`: brownfield service for shore excursion catalog, availability, pricing, reservations, and port-of-call operations.
- `bluehorizon-concierge-agent`: greenfield agentic app for guest itinerary, voyage, stateroom, and excursion assistance.
- `bluehorizon-legacy-booking`: legacy .NET booking system targeted for modernization.

Do not assume these repositories are physically nested. When working in one repository, reference the others only through documented interfaces unless the user explicitly provides them.

## Technology stack

Prefer these defaults unless local files prove otherwise:

- TypeScript and Node.js for services, APIs, orchestration, and developer tooling.
- Python for data processing, AI evaluation, retrieval experiments, and operational analytics.
- .NET for the legacy booking estate and modernization bridge code.
- Bicep and `azd` for Azure infrastructure definitions, but do not deploy infrastructure unless explicitly requested.
- GitHub Actions for CI, quality gates, security checks, release validation, and environment promotion.
- Markdown ADRs, BRDs, and architecture docs for durable decisions.

## Coding conventions

- Prefer small, cohesive modules with explicit types and clear ownership boundaries.
- Use domain names consistently: voyage, sailing, port of call, shore excursion, stateroom, guest, booking, manifest.
- Keep API contracts stable and versioned. Avoid breaking changes without migration guidance.
- Use dependency injection or clear composition roots for services that call external systems.
- Keep business rules near domain services, not hidden inside controllers, UI handlers, or workflow glue.
- Make time zones explicit. Cruise operations cross ports and regions; never rely on ambiguous local time.
- Avoid magic strings for voyage status, booking status, excursion status, loyalty tier, or guest eligibility.
- Document non-obvious trade-offs in ADRs instead of burying them in comments.

## TypeScript / Node guidance

- Use strict TypeScript settings when possible.
- Model request/response contracts with explicit interfaces or schemas.
- Validate all inputs at service boundaries.
- Prefer async/await with structured error handling.
- Return domain-specific errors that can be mapped to safe API responses.
- Do not log payment data, government identifiers, credentials, tokens, or full guest manifests.

## Python guidance

- Use type hints for public functions and data structures.
- Keep notebooks or ad hoc analysis separate from production modules.
- Prefer deterministic evaluation scripts for AI experiments.
- Store prompts, evaluation criteria, and test fixtures in version control when they influence product behavior.

## .NET modernization guidance

- Characterize behavior with tests before refactoring legacy booking code.
- Strangle legacy capabilities behind APIs or events instead of rewriting everything at once.
- Preserve booking invariants: guest identity, stateroom assignment, itinerary, payments, cancellation policy, and manifest readiness.
- Make modernization plans incremental and reversible.

## Security posture

- Treat guest, booking, payment, identity, loyalty, and manifest data as sensitive.
- Follow least privilege for service credentials, GitHub tokens, Azure identities, and MCP tools.
- Never hardcode secrets. Use GitHub Actions secrets, environment variables, managed identity, or approved secret stores.
- Validate and sanitize all external inputs: API requests, webhook payloads, agent tool outputs, uploaded documents, and legacy integration messages.
- Prefer allow-lists over block-lists for tool execution and data access.
- Include auditability for changes that affect bookings, manifests, payments, staterooms, eligibility, or guest communications.
- For AI features, separate grounding data from generated responses and cite sources when possible.
- Human approval is required for irreversible actions: booking changes, cancellations, payments, refunds, identity updates, or guest manifest submission.

## Testing expectations

- Add or update tests with every behavior change.
- Prefer targeted tests first, then broader suites when risk warrants it.
- For APIs, cover success paths, validation failures, authorization failures, idempotency, and integration boundaries.
- For event-driven flows, test event schema compatibility, retry behavior, duplicate delivery, and dead-letter handling.
- For agentic apps, test tool selection, prompt safety, grounding quality, refusal behavior, and handoff to humans.
- For legacy modernization, add characterization tests before refactoring.
- CI should run linting, unit tests, relevant integration tests, dependency scanning, and secret scanning.

## Pull request expectations

- Explain the user or business outcome, not just the code change.
- Link to issues, ADRs, or BRDs when relevant.
- Include validation evidence: tests run, screenshots, sample requests, or generated artifacts.
- Call out data classification, security, operational, and rollout impacts.
- Keep PRs small enough to review; split unrelated changes.

## Cruise-domain glossary

- **Voyage**: A cruise product sold to guests, usually associated with ship, itinerary, dates, and ports.
- **Sailing**: A specific departure instance of a voyage.
- **Port of call**: A destination stop during a sailing.
- **Shore excursion**: A bookable guest activity at or near a port of call.
- **Stateroom**: A guest cabin assigned for a sailing.
- **Guest**: A passenger or customer interacting with Blue Horizon.
- **Booking**: A reservation tying guests to a sailing, stateroom, packages, payments, and policies.
- **Manifest**: The operational and regulatory list of guests and crew for a sailing.

When generating code, docs, tests, or reviews, use this glossary to avoid generic travel terminology that conflicts with cruise operations.

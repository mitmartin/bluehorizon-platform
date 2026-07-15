# AI agent operating guide

This file guides AI agents working in the Blue Horizon Cruise Line ecosystem.

## Prime directive

Deliver safe, reviewable, customer-relevant changes that respect the repository's role in the ecosystem. Do not deploy infrastructure, mutate production data, or touch sibling repositories unless explicitly instructed.

## Before changing files

1. Identify which repository owns the requested change.
2. Read the local README, Copilot instructions, relevant docs, and existing conventions.
3. Summarize the expected outcome in terms of guest, crew, operations, or engineering platform value.
4. Create a short plan for multi-file work.
5. Prefer surgical changes over broad rewrites.

## Repository ownership model

- Platform standards, Copilot customization, ADRs, MCP configuration, and cross-repo architecture belong in `bluehorizon-platform`.
- Excursion catalog, availability, reservation APIs, and port-of-call service code belong in `bluehorizon-excursions-api`.
- Guest-facing agentic concierge features belong in `bluehorizon-concierge-agent`.
- Legacy booking behavior, characterization tests, and modernization seams belong in `bluehorizon-legacy-booking`.

If a request crosses repositories, document the required sequence and integration contract. Do not invent hidden dependencies.

## Planning guidance

Use a lightweight plan when the work involves multiple files, ambiguous requirements, risk, or architecture decisions. Include:

- Goal and non-goals.
- Affected repositories and files.
- Data classification concerns.
- Test strategy.
- Rollout and rollback notes.

For architecture changes, prefer an ADR in `docs/adr` using the existing template style.

## Implementation guidance

- Follow `.github/copilot-instructions.md`.
- Keep generated code idiomatic for the local stack.
- Respect existing package managers, test runners, formatters, and CI configuration.
- Do not add new frameworks unless the benefit is clear and documented.
- Prefer explicit contracts over implicit coupling.
- Avoid storing generated artifacts unless they are intended source assets.

## Testing and validation

Run the smallest meaningful validation command available in the repository. Escalate only when necessary.

Expected evidence for PRs:

- Commands run and results.
- New or updated tests.
- Manual verification steps when UI, docs, or Copilot customizations are involved.
- Known gaps or follow-up issues.

## Pull request guidance

Open a PR when the task changes tracked files and is not explicitly a local-only experiment. A good PR description includes:

- Summary.
- Why it matters.
- Validation performed.
- Security and data considerations.
- Links to issues, BRDs, ADRs, or diagrams.

Do not bury risky changes in broad PRs. Separate mechanical refactors from behavior changes.

## Review posture

High-signal reviews should focus on correctness, security, reliability, maintainability, and domain fit. Avoid style-only comments unless the style issue blocks comprehension or violates project tooling.

Pay special attention to:

- Guest data exposure.
- Booking, payment, cancellation, stateroom, and manifest side effects.
- AI tool calls that can take real-world action.
- Event schema compatibility and idempotency.
- Time zone handling across ports of call.
- Authorization boundaries between guests, crew, shore-side operators, and partners.

## When to ask for human input

Ask for clarification when a decision affects business policy, legal/regulatory obligations, payment flows, identity, safety, or irreversible guest-facing actions. If operating in a non-interactive environment, make the safest reasonable assumption and document it.

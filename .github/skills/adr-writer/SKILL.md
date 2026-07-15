---
name: adr-writer
description: Use when a decision needs to be captured as an Architecture Decision Record (ADR). Creates a properly numbered, structured ADR in docs/adr/ using the Blue Horizon template.
---

# ADR Writer

Use this skill whenever the user makes or discusses an architecture or engineering decision that should be recorded durably — for example, "write an ADR for choosing Container Apps over AKS," or "capture this decision as an ADR."

## When to use
- The user asks to create, write, or capture an ADR / architecture decision.
- A conversation has settled a non-obvious technical trade-off worth recording.

## Steps
1. Find the next ADR number: list `docs/adr/`, take the highest `NNNN-*.md` prefix, and add 1 (zero-padded to 4 digits).
2. Derive a short, kebab-case slug from the decision title (e.g., `use-container-apps-for-concierge`).
3. Copy the template at [templates/adr-template.md](./templates/adr-template.md) to `docs/adr/NNNN-<slug>.md`.
4. Fill every section. Keep **Context** factual, **Decision** in active voice ("We will…"), and list at least two real **Alternatives considered** with why they were rejected.
5. Set **Status** to `Proposed` unless the user says it's accepted; set **Date** to today.
6. If the decision affects a sibling repo (`bluehorizon-excursions-api`, `bluehorizon-concierge-agent`, `bluehorizon-legacy-booking`), note the integration impact in **Consequences**.

## Conventions
- Match the existing ADR style in `docs/adr/` (see `0001-adopt-github-as-the-platform.md`).
- Use the cruise-domain glossary terms from `.github/copilot-instructions.md` (voyage, sailing, port of call, shore excursion, stateroom, guest, booking, manifest).
- One decision per ADR. Link related ADRs by number.
- Do not invent facts; if context is missing, add it under **Open questions** rather than guessing.

## Output
A single new file `docs/adr/NNNN-<slug>.md`, ready to open in a PR. Report the path and a one-line summary of the decision.

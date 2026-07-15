---
name: cruise-domain-reviewer
description: Use to review code, docs, or API contracts for correct Blue Horizon cruise-domain terminology and naming. Flags generic travel terms and inconsistent status/entity naming, and suggests the right domain term.
---

# Cruise Domain Reviewer

Use this skill when the user asks to review naming, terminology, or domain modeling — for example, "check this handler for domain naming," "does this use our cruise vocabulary correctly?", or during a PR review of models/APIs.

## When to use
- Reviewing new models, routes, DTOs, DB columns, event names, or docs.
- Onboarding code that uses generic travel terms ("trip", "cabin", "passenger", "tour") where a precise domain term exists.

## The glossary (authoritative)
| Use this | Not this |
|---|---|
| **voyage** (a cruise product) | trip, cruise package |
| **sailing** (a specific departure of a voyage) | departure, instance |
| **port of call** (a destination stop) | stop, destination, location |
| **shore excursion** (bookable activity at a port) | tour, activity, excursion (bare) |
| **stateroom** (guest cabin) | cabin, room |
| **guest** (passenger/customer) | passenger, customer, user (in domain code) |
| **booking** (reservation) | reservation, order |
| **manifest** (regulatory guest/crew list) | passenger list, roster |

## Steps
1. Scan the target files for domain nouns and status enums.
2. Flag each generic term with: the location, the term found, the correct domain term, and a one-line rationale.
3. Check status/enum values are explicit constants (no magic strings) for voyage status, booking status, excursion status, loyalty tier, guest eligibility.
4. Check that time values are unambiguous — cruise operations cross ports/regions, so flag any ambiguous local time (prefer explicit UTC or port-local with offset).
5. Summarize as a short, prioritized list. Do not rewrite code unless asked; propose the change.

## Output
A concise review: **must-fix** (wrong/ambiguous domain terms, magic status strings, ambiguous time) then **nice-to-have** (consistency). Reference file paths and line numbers. Keep it high-signal — skip cosmetic issues.

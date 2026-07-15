# Blue Horizon ecosystem architecture

This document describes how the Blue Horizon Cruise Line demo repositories work together as a realistic engineering ecosystem.

## System view

Blue Horizon uses GitHub as the collaboration, delivery, and AI customization platform. The `bluehorizon-platform` repository acts as the organizational brain: it defines Copilot instructions, custom agents, prompts, MCP configuration, architecture decisions, and common engineering language.

The sibling application repositories demonstrate different modernization and AI-assisted engineering scenarios:

- `bluehorizon-excursions-api`: a brownfield service for shore-excursion catalog and reservation workflows.
- `bluehorizon-concierge-agent`: a greenfield agentic guest concierge that helps guests reason over voyages, staterooms, ports of call, and shore excursions.
- `bluehorizon-legacy-booking`: a legacy .NET booking system where modernization must be incremental and safe.

```mermaid
flowchart LR
    subgraph Platform[bluehorizon-platform]
        Instructions[Copilot instructions]
        Agents[Custom agents]
        Prompts[Reusable prompts]
        MCP[MCP configuration]
        ADRs[Architecture docs and ADRs]
        Space[Copilot Space grounding]
    end

    subgraph Apps[Application repositories]
        Excursions[bluehorizon-excursions-api<br/>Brownfield shore-excursion service]
        Concierge[bluehorizon-concierge-agent<br/>Greenfield agentic concierge]
        Legacy[bluehorizon-legacy-booking<br/>Legacy .NET booking]
    end

    subgraph Signals[Enterprise signals]
        Issues[GitHub issues and PRs]
        Telemetry[Operational telemetry]
        WorkIQ[Email, Teams, SharePoint context<br/>via future WorkIQ/M365 MCP]
        Reviews[Architecture and security reviews]
    end

    Instructions --> Excursions
    Instructions --> Concierge
    Instructions --> Legacy
    Agents --> Excursions
    Agents --> Concierge
    Agents --> Legacy
    Prompts --> ADRs
    MCP --> Issues
    MCP -. future grounding .-> WorkIQ
    Space --> Platform
    Issues --> Platform
    Telemetry --> Platform
    Reviews --> Platform
    Excursions <--> Concierge
    Concierge <--> Legacy
    Legacy -. modernization events .-> Excursions
```

## Repository responsibilities

### bluehorizon-platform

Owns cross-cutting governance:

- Copilot customization and instructions.
- Custom agent definitions.
- Reusable prompt files.
- MCP server configuration examples.
- Architecture overview and ADRs.
- Copilot Space setup notes.

### bluehorizon-excursions-api

Owns shore-excursion service capabilities:

- Catalog by voyage, sailing, and port of call.
- Excursion availability, capacity, eligibility, pricing, and booking references.
- APIs consumed by guest-facing and crew-facing experiences.
- Integration events for itinerary and guest-notification workflows.

### bluehorizon-concierge-agent

Owns agentic guest assistance:

- Retrieval over voyage, stateroom, excursion, and policy content.
- Tool calls into approved APIs such as excursions and booking-status services.
- Safe escalation to humans for irreversible actions.
- Evaluation of answer quality, tool selection, grounding, and refusal behavior.

### bluehorizon-legacy-booking

Owns legacy booking modernization:

- Existing booking and stateroom assignment behavior.
- Characterization tests and modernization seams.
- Incremental APIs/events that reduce direct coupling to legacy screens or databases.
- Migration plans for capabilities that can move to modern services.

## Interaction patterns

### API integration

The concierge agent should call the excursions API through documented contracts for search, availability, and reservation-intent workflows. The agent should not query excursion databases directly.

### Event-driven integration

Operational changes such as excursion capacity updates, itinerary changes, port disruptions, and booking status changes should be represented as events where loose coupling improves resilience.

Recommended event characteristics:

- Versioned schema.
- Idempotency key.
- Correlation ID.
- Source repository/service.
- Data classification metadata.
- Retry and dead-letter handling.

### Legacy modernization

Legacy booking modernization should follow a strangler pattern:

1. Characterize current behavior with tests.
2. Expose stable APIs or publish events around high-value seams.
3. Move new experiences to modern services when safe.
4. Retire legacy paths only after telemetry and reconciliation prove parity.

## Agentic DevOps loop

1. **Sense**: Gather signals from GitHub, operations, stakeholders, and future M365/WorkIQ grounding.
2. **Plan**: Use prompt files and the solution architect custom agent to produce BRDs, ADRs, and implementation plans.
3. **Build**: Use Copilot coding assistance in the appropriate application repository.
4. **Verify**: Run tests, CI, code review, security scanning, and agent evaluation.
5. **Operate**: Feed production lessons back into issues, ADRs, prompts, and instructions.

This loop is deliberately documented in the platform repository so the organization can improve its AI-assisted engineering system over time.

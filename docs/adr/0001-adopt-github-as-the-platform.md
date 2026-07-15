# ADR 0001: Adopt GitHub as the engineering platform

- **Status**: Accepted
- **Date**: 2026-07-14

## Context

Blue Horizon needs a cohesive platform for source control, pull requests, security scanning, CI/CD, documentation, and AI-assisted development. Teams previously used Azure DevOps-style work tracking and build patterns, but the demo ecosystem needs to show an integrated GitHub-native developer experience.

The platform must support brownfield service improvement, greenfield agentic development, and legacy modernization while keeping architecture decisions and Copilot customizations visible.

## Decision

Blue Horizon will use GitHub as the primary engineering platform for the demo ecosystem. Repository-level and organization-level practices will be captured in `bluehorizon-platform`, including Copilot instructions, custom agents, prompt files, MCP configuration, architecture docs, and ADRs.

GitHub Actions will be the default automation mechanism for CI, validation, security checks, and release workflows.

## Consequences

- Developers and AI agents have one consistent collaboration surface.
- Copilot customization becomes versioned and reviewable.
- Architecture decisions can be linked directly to issues, PRs, and implementation repositories.
- Migration from Azure DevOps concepts must be explained for teams familiar with pipelines, boards, and repos in ADO.

## Alternatives considered

- **Keep each team on separate tooling**: rejected because it weakens the platform demo and makes AI customization inconsistent.
- **Use GitHub only for source control**: rejected because the value is strongest when code, CI, security, docs, and Copilot customization are connected.
- **Centralize all code in one monorepo**: rejected for the demo because separate repositories better show brownfield, greenfield, and legacy modernization scenarios.

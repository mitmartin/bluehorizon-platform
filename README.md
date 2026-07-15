# Blue Horizon Cruise Line Platform

Blue Horizon Cruise Line is a fictional cruise operator used to demonstrate how a modern engineering organization can use GitHub as its source of truth for platform architecture, AI-assisted delivery, and software governance.

This repository is the **org brain / ecosystem hub** for the Blue Horizon engineering platform. It contains shared GitHub Copilot customizations, reusable prompts, custom agent profiles, MCP configuration, architecture decisions, and guidance that should shape work across the demo ecosystem.

> Demo note: Blue Horizon is intentionally generic and not branded for any real cruise line. The patterns in this repository are reusable for cruise, travel, hospitality, and other customer-facing service organizations.

## Repository ecosystem

| Repository | Role | Primary stack | Demo purpose |
| --- | --- | --- | --- |
| [`bluehorizon-platform`](https://github.com/mitmartin/bluehorizon-platform) | Platform brain and governance hub | Markdown, GitHub configuration, Copilot customizations | Shows how an organization captures architecture, standards, custom agents, prompts, MCP, and Copilot Space grounding in one place. |
| `bluehorizon-excursions-api` | Brownfield shore-excursion service | TypeScript, Node.js, REST APIs, relational data | Demonstrates code understanding, test generation, secure refactoring, API modernization, and PR review on an existing service. |
| `bluehorizon-concierge-agent` | Greenfield agentic guest concierge | TypeScript/Python, agent orchestration, retrieval, tools | Demonstrates building an AI-powered guest-service assistant that reasons over bookings, voyages, ports of call, and excursions. |
| `bluehorizon-legacy-booking` | Legacy booking modernization candidate | .NET, SQL, batch jobs, legacy UI | Demonstrates migration planning, test characterization, incremental modernization, and target architecture alignment. |

## How we customize GitHub Copilot across the org

Blue Horizon treats Copilot customization as an engineering platform capability, not as individual prompt craft. This repository provides shared context that Copilot can use consistently across IDEs, pull requests, CLI workflows, and cloud agents.

### 1. Repository and organization instructions

- [`.github/copilot-instructions.md`](.github/copilot-instructions.md) defines durable engineering guidance: technology choices, testing expectations, security posture, naming conventions, domain vocabulary, and architectural guardrails.
- [`AGENTS.md`](AGENTS.md) gives AI agents operational rules for planning, making changes, opening PRs, and respecting the ecosystem boundaries.
- These instructions reduce repeated explanation and help Copilot produce code and documentation that already fits the Blue Horizon context.

### 2. Custom agents

Custom agent profiles live in [`.github/agents`](.github/agents):

- `solution-architect.agent.md` helps interview stakeholders, discover non-functional requirements, produce BRDs, propose architecture, and write ADRs.
- `code-reviewer.agent.md` performs high-signal reviews for TypeScript/Node, Python, .NET, Bicep/azd, GitHub Actions, and secure cruise-domain workflows.

These agents are intentionally opinionated. They encode how Blue Horizon expects AI assistance to behave in architecture and quality gates.

### 3. Reusable prompt files

Reusable slash-command prompts live in [`.github/prompts`](.github/prompts):

- `write-a-brd.prompt.md` turns stakeholder notes into a crisp business requirements document.
- `generate-adr.prompt.md` converts architecture options and trade-offs into a standard ADR.

Prompt files make repeatable work portable. A presenter can invoke them from VS Code Chat or use them as examples for organization-wide prompt libraries.

### 4. MCP context

The workspace MCP configuration is in [`.vscode/mcp.json`](.vscode/mcp.json). It registers the GitHub MCP server so Copilot can retrieve repository and issue context through approved tools.

It also includes a disabled placeholder for a future **WorkIQ / Microsoft 365** MCP server. In a real enterprise environment, that server could pull grounding context from email, Teams, calendar, and SharePoint artifacts such as stakeholder threads, architecture review notes, and release-readiness conversations.

### 5. Private marketplace and extension governance

Blue Horizon would curate approved Copilot extensions, MCP servers, and developer tools through a private marketplace model:

- Approved: GitHub MCP, security scanning, API design, cloud architecture, test generation, and internal knowledge MCP servers.
- Requires review: tools that access production data, customer information, booking manifests, payments, or identity systems.
- Not approved: untrusted public MCP servers, tools requiring unmanaged secrets, or tools that send sensitive data outside approved tenants.

## Agentic DevOps loop

Blue Horizon's agentic DevOps loop is intentionally simple:

1. **Sense**: Pull signals from GitHub issues, incidents, customer feedback, backlog items, telemetry, and stakeholder notes.
2. **Plan**: Use Copilot custom agents and prompt files to turn signals into BRDs, ADRs, implementation plans, and acceptance criteria.
3. **Build**: Use Copilot coding assistance in the relevant application repository while following platform instructions from this hub.
4. **Verify**: Run local tests, CI, security checks, review agents, and pull-request policies.
5. **Operate**: Feed learnings from production and support back into issues, docs, prompts, and architecture decisions.

See [docs/architecture.md](docs/architecture.md) for the ecosystem overview and Mermaid diagram.

## Presenter flow

1. Open this repository to show the platform brain: README, instructions, agents, prompts, MCP config, and ADRs.
2. Explain that sibling application repositories inherit the same operating model.
3. Create or open a Copilot Space grounded on this repository (see [NOTES-copilot-space.md](NOTES-copilot-space.md)).
4. Ask Copilot questions such as:
   - "What standards should the excursions API follow?"
   - "Draft an ADR for adopting event-driven guest notifications."
   - "Which repo should I change for a new concierge itinerary feature?"
5. Move to a sibling repo and demonstrate implementation, review, and modernization work.

## License

This demo content is licensed under the [MIT License](LICENSE).

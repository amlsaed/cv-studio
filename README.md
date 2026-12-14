# CV Studio

CV Studio is a production-quality, responsive, AI-powered CV Maker. Its local CV creation, editing, preview, and PDF export experience remains usable without AI, Redis, or an external provider.

This repository currently contains reconstructed project documentation and engineering instructions. No Next.js application, dependencies, AI provider, Redis integration, or application source has been initialized.

## Authoritative Documentation

- [Product and scope specification](specs.txt)
- [Architecture](docs/architecture.md)
- [Architectural decisions](docs/decisions.md)
- [Historical MVP implementation plan](docs/implementation-plan.md)
- [AI requirements](docs/ai/requirements.md)
- [AI architecture](docs/ai/architecture.md)
- [AI architectural decisions](docs/ai/architectural-decisions.md)
- [Project instructions](AGENTS.md)

## Current Status

Day 1 Tasks 1 and 2 are complete: AI foundations were documented and Google Gemini was selected as the initial provider. Day 1 Task 3 and all application implementation remain pending developer approval.

## Development Rules

Use Bun when the application is eventually bootstrapped. Do not select dependency versions, implement an AI vertical slice, or change pending decisions without explicit approval. Follow the phase gates in [docs/implementation-plan.md](docs/implementation-plan.md).

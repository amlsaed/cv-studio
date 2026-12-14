# CV Studio Copilot Instructions

Treat [AGENTS.md](../AGENTS.md) as the primary project instruction document. Use [specs.txt](../specs.txt), [architecture](../docs/architecture.md), [MVP decisions](../docs/decisions.md), [implementation plan](../docs/implementation-plan.md), [AI requirements](../docs/ai/requirements.md), [AI architecture](../docs/ai/architecture.md), and [AI decisions](../docs/ai/architectural-decisions.md) as the authoritative sources.

The current repository is documentation-only. Do not initialize Next.js, install dependencies, create application source, implement AI or Redis, or resolve pending decisions without explicit approval.

Follow the approved stack and feature-based architecture. Use strict TypeScript, Server Components by default, typed Zustand state separated into CV data/settings/UI state, React Hook Form and Zod, registry-driven templates, and one `@react-pdf/renderer` document for preview and download. Reuse existing domain types and schemas rather than creating duplicate types.

For AI work, preserve the provider-independent injected `AIProvider`, server-only credentials, minimized consented inputs, strict Zod validation, typed versioned prompts, adapter isolation, explicit acceptance before CV mutation, and Redis boundaries. Redis may contain only operational rate-limit and counter state. Keep AI failures independent from local editing and export.

Follow the historical six-phase plan and phase gates. Ask before beginning a new phase, selecting versions or pending technologies, resolving open requirements, transmitting real candidate data, or creating AI-specific skills. Distinguish proposed architecture from implemented functionality and report only tests that actually ran.

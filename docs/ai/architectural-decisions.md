# AI Architectural Decisions

## AI-ADR-001: Product vision

Status: Approved. Extend CV Studio into an AI-powered CV Maker, not a general career platform.

## AI-ADR-002: First AI feature

Status: Approved. Implement the Professional Summary Generator first. Require explicit human acceptance before modifying CV state.

## AI-ADR-003: Server-side architecture

Status: Approved. Use Next.js Route Handlers, independent server-only feature services, and no separate NestJS backend. No authentication or candidate-profile database at this stage. Preserve localStorage and non-AI functionality. Keep credentials server-side.

## AI-ADR-004: Provider abstraction

Status: Approved. Use a provider-independent, dependency-injected `AIProvider`. Isolate provider SDKs in adapters, start with one real adapter, and provide deterministic mocks. Provider-specific types do not leak across boundaries.

## AI-ADR-005: AI content integrity

Status: Approved. Ground output in user input, prohibit invented facts, require human review and acceptance, and document unavoidable hallucination risk.

## AI-ADR-006: Prompt management

Status: Approved. Keep typed, feature-specific, Git-versioned prompts separate from handlers and business logic. Enforce measurable output constraints in application code.

## AI-ADR-007: Structured output

Status: Approved. Use provider-supported structured output where available. Validate every response with Zod, infer types where appropriate, reject invalid output, and never apply invalid output to CV state. Schema validity does not prove factual accuracy.

## AI-ADR-008: Privacy and consent

Status: Approved. Use minimized feature inputs, explicit transmission review and consent, strict server validation, allow-listed fields, no raw sensitive logging, and provider policy review before real data transmission.

## AI-ADR-009: Cost protection

Status: Approved. Every AI endpoint requires distributed rate limiting, input/output token limits, request timeouts, and global usage/budget protection. Exact limits, reservation, and reconciliation remain pending. Do not expose paid endpoints before protections are tested.

## AI-ADR-010: Redis infrastructure

Status: Approved. Introduce Redis from the first AI implementation phase only for distributed rate limiting and shared operational counters. Require atomic operations and expiration. Hosting, client, algorithm, and failure policy remain pending. Fixed Window Counter and Lua scripting are not approved assumptions.

## AI-ADR-011: Partial supersession of MVP constraints

Status: Approved. MVP remains local-only except for approved server AI endpoints, consented external AI transmission, and Redis operational counters. The editor, templates, local persistence, preview, and export must work without AI, Redis, or provider availability.

## AI-ADR-012: Initial AI provider

Status: Approved. Google Gemini is the first provider. Use the provider abstraction, fictional data during experiments, and no real candidate data before privacy, retention, billing, and deployment review. Initial response is non-streaming. Exact model, SDK, API configuration, region, and production policies remain pending. `@google/genai` and Gemini Developer API are proposed options, not final decisions.

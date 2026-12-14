# CV Studio Project Instructions

## Authority and Status

Read [specs.txt](specs.txt), [architecture](docs/architecture.md), [MVP decisions](docs/decisions.md), [implementation plan](docs/implementation-plan.md), [AI requirements](docs/ai/requirements.md), [AI architecture](docs/ai/architecture.md), and [AI decisions](docs/ai/architectural-decisions.md) before making changes. These documents distinguish approved decisions, proposed architecture, pending decisions, and implemented functionality. Do not claim proposed work is implemented.

The project is currently documentation-only. Do not initialize Next.js, install dependencies, create application source, implement `AIProvider`, implement Redis, or create AI-specific skills without explicit approval.

## Engineering Rules

- Use the approved stack: Next.js App Router, React, strict TypeScript, Tailwind CSS, shadcn/ui, Lucide React, Zustand, React Hook Form, Zod, `@react-pdf/renderer`, Bun, localStorage, Vitest or an approved compatible unit framework, and Playwright.
- Inspect compatibility and propose dependency versions before bootstrap; never select versions independently.
- Follow the feature-based architecture. Reuse domain types and schemas; do not create duplicate models.
- Use Server Components by default. Client Components are limited to required interactivity, browser APIs, hydration, and browser-dependent PDF preview.
- Keep `CVData`, `CVSettings`, and editor UI state separate. Use typed Zustand actions, versioned localStorage envelopes, safe hydration, migrations, and destructive-action confirmation.
- Keep templates registry-driven and behind a common contract. Never add template-name branching to core features.
- Use the same `@react-pdf/renderer` document for preview and download. Do not use screenshots, HTML-to-image, or browser print dialogs.
- Preserve local CV editing and PDF export when AI, Redis, or providers fail.

## AI and Security Rules

- Route Handlers own HTTP only; services own AI business logic; adapters own provider SDKs; prompts are typed and versioned separately.
- Use the provider-independent injected `AIProvider`. Gemini is approved as the first provider, but exact model and SDK configuration remain pending.
- Never expose credentials through `NEXT_PUBLIC_` variables. Use server-only import guards for sensitive modules.
- Send only minimized, feature-specific, consented input. Do not log raw CV data, sensitive prompts, generated personal content, or raw provider responses.
- Validate all requests and structured output with Zod, reject unexpected or invalid data, and mutate CV state only after explicit human acceptance.
- Redis is only for distributed rate limiting and shared operational counters. Never store CV data or generated content. Do not assume an algorithm, client, hosting, or failure policy has been approved.
- AI endpoints require rate limits, token limits, timeouts, and global budget protection before paid/public exposure. Exact limits remain pending.

## Workflow and Gates

Work in small increments. Inspect actual repository conventions before implementation. Follow the six historical MVP phases in [docs/implementation-plan.md](docs/implementation-plan.md); do not silently insert the unapproved AI vertical slice. Ask for explicit approval before starting a new phase, resolving a pending architectural decision, adding dependencies, transmitting real candidate data, or creating AI-specific skills.

Report tests accurately. Do not state that tests pass unless they were executed. Explain new AI engineering concepts only when they become relevant.

## Required Testing

Plan unit coverage for schemas, stores, persistence/migrations, template registry, visibility, AI validation, structured output, mock providers, services, and operational limits. Plan Playwright coverage for critical editing, responsive layouts, template selection, PDF download and text verification, AI consent, acceptance/rejection, and recoverable errors.

## Skills

Project skills are located at `.opencode/skills/<skill-name>/SKILL.md`. Use them only after reading their required documentation and confirming prerequisites. They must follow the architecture and must not invent duplicate types.

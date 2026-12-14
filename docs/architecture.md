# CV Studio Architecture

## Status

This is the approved MVP architecture plus the target additive AI architecture. It describes boundaries, not implemented functionality.

## Application Architecture

Use Next.js App Router with Server Components by default. Use Client Components only for interactivity, browser APIs, state hydration, and browser-dependent PDF preview. The original MVP is local-first and must continue to work without AI, Redis, or provider availability.

Use a feature-based structure:

```text
src/
├── app/
│   ├── layout.tsx
│   ├── page.tsx
│   └── builder/page.tsx
├── components/
│   ├── ui/
│   └── layout/
├── features/
│   ├── cv-builder/{components,constants,hooks,schemas,sections,store,types,utils}/
│   ├── cv-templates/{classic,shared}/
│   │   ├── registry.ts
│   │   └── types.ts
│   └── pdf-export/{components,services}/
└── lib/
```

Separate `CVData`, `CVSettings`, and editor UI state. Persist an envelope containing a version, data, and settings in versioned localStorage. Forms use React Hook Form and Zod. Zustand actions are typed and are the only path for accepted content to mutate CV state.

## Templates and PDF

Templates implement a common contract and are registered centrally. Only complete templates are selectable. Adding a template must not add conditions to the editor, store, PDF export service, or core domain logic.

PDF export uses `@react-pdf/renderer`, A4 pages, searchable/selectable text, pagination, links, appropriate margins, embedded fonts where needed, and safe candidate-name filenames. Preview and download share one document component. Preview regeneration is debounced and browser-dependent behavior stays behind a client boundary.

## Visual and Quality Constraints

Use primary `#4F46E5`, background `#F8FAFC`, surface `#FFFFFF`, primary text `#0F172A`, secondary text `#64748B`, border `#E2E8F0`, 8px radius, and Inter or a system font. Preserve keyboard access, labels, contrast, inline validation, loading states, and recoverable errors.

## AI Additive Architecture

```text
src/
├── app/api/ai/professional-summary/route.ts
├── features/ai/
│   ├── components/
│   ├── schemas/
│   ├── types/
│   └── server/{providers, prompts, services, security, limits}/
└── lib/server/redis/
```

Route Handlers own HTTP concerns only. Services own AI business logic. Provider adapters own SDK calls. Typed prompts are versioned separately. Shared contracts must not import server-only dependencies. Sensitive server modules must use a server-only import guard. Credentials are server-only and never use `NEXT_PUBLIC_` variables. Redis stores only distributed rate-limit state and shared operational counters, never CV or generated content.

The logical request lifecycle is documented in [AI architecture](ai/architecture.md). Exact security ordering and budget accounting remain pending.

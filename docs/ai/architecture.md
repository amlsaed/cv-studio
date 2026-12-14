# AI Architecture

## Target Modules

```text
src/
├── app/api/ai/professional-summary/route.ts
├── features/ai/
│   ├── components/
│   ├── schemas/
│   ├── types/
│   └── server/
│       ├── providers/{ai-provider.ts,adapters/}
│       ├── prompts/
│       ├── services/
│       ├── security/
│       └── limits/
└── lib/server/redis/
```

This is a proposed target architecture, not implemented source.

## Boundaries

- Route Handlers own HTTP parsing, response mapping, and status codes. They do not contain SDK calls, prompt text, Redis details, or CV mutation.
- Feature services own AI business logic and call an injected provider-independent `AIProvider`.
- Provider adapters isolate Gemini SDK types and external communication.
- Each feature has a separate typed, Git-versioned prompt definition.
- Shared schemas and types do not import server-only dependencies.
- Server-sensitive modules use a server-only import guard. Client Components never import them.
- Credentials stay on the server and never use `NEXT_PUBLIC_` variables.
- Redis is limited to distributed rate limiting and shared operational counters, with atomic operations and appropriate expiration. It never stores CV data, candidate profiles, prompts, generated content, or embeddings.

## Request Lifecycle

1. The user requests generation.
2. The client constructs minimized feature input.
3. The user reviews the proposed information and consents.
4. The client calls the Route Handler.
5. The server validates request and consent.
6. The server enforces rate, input, and budget limits.
7. The service prepares a versioned prompt.
8. The injected provider is invoked.
9. The Gemini adapter applies timeout and output limits.
10. The response is parsed and validated with Zod.
11. Applicable content-integrity checks run.
12. Future approved operational accounting runs.
13. A validated suggestion or normalized error returns.
14. The user reviews the suggestion.
15. Existing typed store actions mutate CV state only after acceptance.

The ordering of security checks and budget accounting mechanism is still pending. AI failures are isolated from local CV editing and PDF export.

## Provider Abstraction

The `AIProvider` interface is provider-independent and injected into services. One real Gemini adapter is planned initially, with deterministic mock providers for tests. Provider SDK types must not leak into services, shared types, or client code.

# AI Requirements

## First Feature

The first AI feature is the Professional Summary Generator. The user supplies relevant CV information, reviews the exact proposed transmission, gives explicit consent, and receives a non-streaming suggestion. The suggestion remains separate from CV state until the user explicitly accepts it. Rejection, timeout, provider failure, rate limiting, Redis failure, and invalid output must not mutate CV state or block local editing and PDF export.

The system must not invent achievements, qualifications, employment history, skills, or experience. Hallucination risk cannot be completely eliminated; every suggestion requires human review.

## Privacy and Consent

Never transmit the entire CV. Construct minimized, feature-specific input on the client, exclude unnecessary PII, show the exact information proposed for transmission, include relevant free-text fields in review, and require explicit consent. Validate strictly on the server, reject unexpected fields, and allow-list fields before provider calls.

Do not log raw CV data, sensitive prompts, generated personal content, or raw provider responses. Review provider privacy, retention, deletion, billing, and deployment policies before real candidate data is transmitted. Development experiments use fictional data only.

## Operational Requirements

Every paid AI endpoint requires distributed rate limiting, input and output token limits, request timeouts, and global usage/budget protection. Exact values, budget reservation, and reconciliation are pending. Paid endpoints must not be public before protections are implemented and tested.

## Explicitly Out of Scope

No AI experience enhancement, CV analysis, job description analysis, streaming, embeddings, vector databases, RAG, tool calling, agents, or MCP without separate approval. No AI-specific implementation has started.

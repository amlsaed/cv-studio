# create-feature

## Description
Create a feature within CV Studio's feature-based architecture without duplicating domain models or crossing server/client boundaries.

## When to Use
Use for an approved feature that does not fit the narrower CV section, template, state, PDF, UI, testing, or review workflows.

## Required Documentation
Read `AGENTS.md`, `specs.txt`, `docs/architecture.md`, `docs/decisions.md`, and the relevant implementation-plan phase. For AI work, also read `docs/ai/requirements.md`, `docs/ai/architecture.md`, and `docs/ai/architectural-decisions.md`.

## Inputs and Prerequisites
Approved feature scope, target phase, affected domain types/schemas, existing repository conventions, and explicit approval for new dependencies or pending decisions.

## Workflow
1. Inspect the repository and identify existing types, schemas, stores, components, and tests.
2. Define the smallest feature boundary and reuse existing contracts.
3. Place code under the appropriate `src/features/<feature>` area.
4. Keep Server Components default and isolate client behavior.
5. Add validation, recoverable errors, accessibility, and focused tests.
6. Verify only the approved phase and report actual test results.

## Constraints
Use strict TypeScript, typed actions, Zod at runtime boundaries, and no template-name branching. AI route handlers own HTTP only; services, adapters, prompts, and Redis retain their documented boundaries. Do not mutate CV state from suggestions without explicit acceptance.

## Validation and Testing
Run the relevant formatter, type check, unit tests, and Playwright tests when configured. Test success, validation failure, loading, recovery, accessibility, and persistence effects as applicable.

## Acceptance Criteria
The feature is isolated, documented by its tests, reuses approved types, preserves local functionality, and passes the relevant checks actually executed.

## Developer Approval Required
New dependencies, new architecture, pending decision resolution, real candidate data transmission, phase changes, or AI-specific skills.

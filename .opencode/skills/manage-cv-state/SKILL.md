# manage-cv-state

## Description
Implement or modify typed Zustand state, persistence, hydration, migrations, and destructive-action safeguards.

## When to Use
Use for CV data, CV settings, editor UI state, localStorage, reset, replacement, or migration work.

## Required Documentation
Read `AGENTS.md`, `specs.txt`, `docs/architecture.md`, `docs/decisions.md`, and Phase 1 or 3 of `docs/implementation-plan.md`. Inspect existing types, schemas, stores, and persistence code.

## Inputs and Prerequisites
Approved state change, existing domain types, schema version, migration policy, action contract, and confirmation UX.

## Workflow
1. Map the change to CVData, CVSettings, or UI state.
2. Reuse or extend existing types and Zod schemas.
3. Add typed actions with stable-ID and immutable update behavior.
4. Update versioned persistence and safe migration paths.
5. Protect reset and destructive replacement with confirmation.
6. Test hydration, malformed storage, old versions, and non-overwrite behavior.

## Constraints
Never mix UI state into persisted CV data/settings. Never silently overwrite existing saved data. Do not store AI secrets or server-only data in localStorage. Accepted AI suggestions must use existing typed actions.

## Validation and Testing
Test CRUD, reordering, visibility, reset confirmation, malformed envelopes, migrations, hydration timing, persistence failures, and sample-data behavior.

## Acceptance Criteria
State remains separated, typed, versioned, safely hydrated, migration-tested, and recoverable.

## Developer Approval Required
Persistence schema changes, migration policy changes, destructive behavior changes, or new storage mechanisms.

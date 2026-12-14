# generate-tests

## Description
Create focused unit and Playwright tests for approved CV Studio behavior.

## When to Use
Use whenever a feature, schema, store action, template, export path, or recoverable error is implemented or changed.

## Required Documentation
Read `AGENTS.md`, `specs.txt`, `docs/architecture.md`, the relevant implementation phase, and existing test conventions. For AI tests, also read `docs/ai/` documents.

## Inputs and Prerequisites
Approved behavior, public contracts, test framework configuration, deterministic fictional data, and known environment limitations.

## Workflow
1. Inspect existing tests and avoid duplicating coverage.
2. Test behavior at the smallest useful boundary.
3. Cover valid, invalid, destructive, loading, failure, and recovery paths.
4. Add Playwright tests for critical user journeys and responsive behavior.
5. Run tests and report exact commands and outcomes.

## Constraints
Do not test implementation details unnecessarily. Never use real candidate data or secrets. AI mocks must be deterministic; invalid AI output must never mutate CV state.

## Validation and Testing
Required coverage includes schemas, stores, migrations, registry, visibility, AI validation, structured output, mocks/services, limits, editing, responsiveness, template selection, PDF text/download, consent, acceptance/rejection, and recoverable errors as applicable.

## Acceptance Criteria
Tests are deterministic, focused, readable, aligned with approved behavior, and their actual execution status is reported.

## Developer Approval Required
Changing test frameworks, adding external services, altering release gates, or introducing real provider calls.

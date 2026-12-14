# code-review

## Description
Review CV Studio changes for correctness, regressions, security, architecture compliance, and missing tests.

## When to Use
Use before approval of a feature, phase, dependency change, or architectural change.

## Required Documentation
Read `AGENTS.md`, `specs.txt`, `docs/architecture.md`, `docs/decisions.md`, `docs/implementation-plan.md`, and relevant AI documents. Inspect the complete diff and repository conventions.

## Inputs and Prerequisites
Change set, stated scope, tests run, target phase, and any pending-decision impact.

## Workflow
1. Establish scope and identify unrelated changes.
2. Check domain/type/schema reuse and state separation.
3. Check server/client boundaries, secrets, consent, validation, and failure isolation.
4. Check template and PDF contracts, accessibility, responsive behavior, persistence safety, and tests.
5. Report findings first, ordered by severity, with file and line references.

## Constraints
Treat proposed architecture as unimplemented. Flag invented decisions, duplicate models, raw sensitive logging, `NEXT_PUBLIC_` credentials, invalid CV mutation, destructive overwrite, template branching, and claims unsupported by executed tests.

## Validation and Testing
Run only appropriate non-destructive checks when requested or available. Verify test claims against command output and identify residual gaps.

## Acceptance Criteria
Findings are actionable and prioritized, assumptions are explicit, and no approval is implied for pending decisions.

## Developer Approval Required
Any fix that changes scope, resolves a pending decision, changes dependencies, transmits real data, or modifies historical ADRs.

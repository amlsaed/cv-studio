# create-cv-template

## Description
Create a complete CV template behind the common registry-driven template contract.

## When to Use
Use for Classic or a separately approved additional template.

## Required Documentation
Read `AGENTS.md`, `specs.txt`, `docs/architecture.md`, `docs/decisions.md`, and Phase 4 of `docs/implementation-plan.md`. Inspect the existing registry and contract before changes.

## Inputs and Prerequisites
Approved visual direction, complete section coverage, shared template contract, sample data, customization settings, and responsive/PDF expectations.

## Workflow
1. Inspect the contract, registry, shared primitives, and tests.
2. Implement the template in its own feature directory.
3. Render all applicable sections through shared domain data.
4. Register only when complete and selectable.
5. Verify editor, preview, export, links, pagination, and mobile behavior.
6. Add contract, registry, visual, and PDF-oriented tests.

## Constraints
Never add template-name branches to core features, stores, or PDF services. Classic is single-column, ATS-friendly, searchable, and professional. Preserve selectable text and accessibility.

## Validation and Testing
Test registry discovery, completeness, selection, all section data, customization, empty states, hyperlinks, pagination, and PDF text extraction where configured.

## Acceptance Criteria
The template satisfies the contract, is complete before selection, does not alter core branching, and passes executed tests.

## Developer Approval Required
Contract changes, new customization settings, a new template, dependency changes, or deviations from Classic requirements.

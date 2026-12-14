# create-cv-section

## Description
Add or extend a CV section using the shared CV domain, form, validation, visibility, and repeatable-item conventions.

## When to Use
Use for one of the approved eight sections or an explicitly approved section addition.

## Required Documentation
Read `AGENTS.md`, `specs.txt`, `docs/architecture.md`, `docs/decisions.md`, and the applicable phase in `docs/implementation-plan.md`. Inspect existing section conventions before editing.

## Inputs and Prerequisites
Approved field definitions, domain types, Zod schema, form behavior, stable-ID policy, visibility/reordering rules, and destructive-action confirmation requirements.

## Workflow
1. Confirm the section and every field are approved; do not infer pending fields.
2. Reuse shared types, schemas, controls, and store actions.
3. Implement CRUD with stable IDs for repeatable items.
4. Add applicable reordering, visibility, validation, and confirmation behavior.
5. Support keyboard access, labels, inline errors, empty states, and mobile layouts.
6. Add focused unit and end-to-end coverage.

## Constraints
Keep CV data, settings, and UI state separate. Do not put persistence, template, or PDF-specific conditions in a section. Never silently replace saved data or destructive content.

## Validation and Testing
Test valid and invalid fields, add/update/delete/reorder, visibility, cancel paths, confirmation, hydration, and responsive interaction as applicable.

## Acceptance Criteria
The section uses approved fields, shared schemas and actions, stable identifiers, accessible forms, recoverable errors, and passing executed tests.

## Developer Approval Required
Undefined field semantics, new section types, changes to persistence shape, or changes to the historical phase order.

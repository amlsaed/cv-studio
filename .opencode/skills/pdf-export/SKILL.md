# pdf-export

## Description
Implement or improve the shared `@react-pdf/renderer` document used for browser preview and PDF download.

## When to Use
Use for Phase 5 PDF preview, customization, pagination, filenames, links, and export behavior.

## Required Documentation
Read `AGENTS.md`, `specs.txt`, `docs/architecture.md`, `docs/decisions.md`, and Phase 5 of `docs/implementation-plan.md`. Inspect the template contract and current document before editing.

## Inputs and Prerequisites
Complete selectable template, approved CV data/settings, A4/margin requirements, filename policy, browser boundary, and test tooling.

## Workflow
1. Confirm preview and download share one document component.
2. Render searchable/selectable text, links, styles, and pagination.
3. Add safe candidate-name filename normalization.
4. Keep browser-dependent preview in a Client Component and debounce expensive regeneration.
5. Test download and extracted text against fictional sample data.

## Constraints
Do not use screenshots, HTML-to-image, or browser print dialogs. Do not put template-name branching in the export service. Preserve usable local editing if preview or export fails.

## Validation and Testing
Run type checks, unit tests, Playwright download checks, PDF text extraction, A4/page-count checks, links, filenames, and error recovery when tools exist.

## Acceptance Criteria
One document powers preview/download, output is searchable and selectable, pagination and links work, filenames are safe, and executed PDF tests pass.

## Developer Approval Required
PDF library/dependency changes, document contract changes, font licensing decisions, or alternate export mechanisms.

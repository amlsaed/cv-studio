# Historical MVP Implementation Plan

This six-phase sequence is preserved exactly as the original MVP plan. It is a target plan, not evidence that implementation has started.

## Phase 1: Bootstrap and Domain Foundation

Bootstrap the approved stack after inspecting compatibility and proposing dependency versions. Define domain types, schemas, store boundaries, persistence envelope and migrations, sample data, and focused unit tests.

Gate: developer approval of proposed versions, domain shapes, and Phase 1 results.

## Phase 2: Shell and Responsive Layout

Build the landing page, builder layout, desktop navigation, responsive Edit/Preview/Templates navigation, and layout tests.

Gate: developer review of responsive behavior and accessibility baseline.

## Phase 3: Forms and CV Sections

Implement forms, the eight sections, repeatable-section CRUD, stable IDs, applicable visibility and reordering, validation, confirmations, and end-to-end flows. Do not invent pending field definitions without approval.

Gate: developer approval of unresolved field decisions and section behavior.

## Phase 4: Templates

Define the common template contract, implement the complete Classic template, add the registry, selection behavior, and registry/template tests.

Gate: developer approval of template output and extension boundary.

## Phase 5: PDF Preview and Export

Implement the shared `@react-pdf/renderer` document, browser preview, customization, debounced regeneration, safe filenames, download, and PDF text/export tests.

Gate: developer approval of PDF fidelity and verified text extraction.

## Phase 6: Accessibility, Complete Testing, and Documentation

Complete keyboard and screen-reader checks, unit and Playwright coverage, responsive checks, error states, and documentation updates.

Gate: explicit release approval based on actual test results.

## AI sequencing note

A minimal AI vertical slice before the full CV editor has been proposed for learning but is not approved. Do not insert it into this historical plan or implement it without a separate approval. AI-specific skills are also deferred until Day 1 Task 3 is approved.

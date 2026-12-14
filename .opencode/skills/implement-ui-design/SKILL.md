# implement-ui-design

## Description
Implement an approved CV Studio UI while preserving the established visual system, responsive behavior, accessibility, and architecture.

## When to Use
Use for landing, builder shell, controls, dialogs, responsive navigation, and approved visual refinements.

## Required Documentation
Read `AGENTS.md`, `specs.txt`, `docs/architecture.md`, and the relevant implementation phase. Inspect existing components and styling conventions before editing.

## Inputs and Prerequisites
Approved screen or interaction, responsive requirements, content, accessibility expectations, and existing design tokens/components.

## Workflow
1. Inspect the current UI and reuse shared components.
2. Implement the smallest accessible structure with Server Components by default.
3. Add client boundaries only for required interaction or browser APIs.
4. Cover desktop and mobile without horizontal page scrolling.
5. Add loading, empty, validation, and recoverable error states.
6. Verify with browser tests and screenshots when available.

## Constraints
Use the approved palette, 8px radius, Inter/system font, accessible contrast, labeled controls, keyboard navigation, and no UI-only duplicate domain models. Preserve mobile Edit, Preview, and Templates navigation.

## Validation and Testing
Run type checks and relevant unit/Playwright tests. Check keyboard focus, labels, responsive widths, no horizontal overflow, loading states, and error recovery.

## Acceptance Criteria
The UI matches approved behavior, works on desktop and mobile, is accessible, and has verified executed checks.

## Developer Approval Required
New design-system dependencies, changed visual tokens, new interaction patterns, or scope beyond the approved phase.

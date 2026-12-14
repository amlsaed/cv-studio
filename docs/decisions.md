# Historical MVP Decisions

These decisions reconstruct the approved historical MVP record. AI additions partially supersede only the constraints explicitly identified by AI-ADR-011.

## ADR-001: Client-only architecture

Status: Approved historical decision. The original MVP is local-only and persists CV work in the browser. Partial supersession: AI Route Handlers and server-side AI services are approved exceptions; the editor remains independently local.

## ADR-002: Separate CV data, settings, and UI state

Status: Approved. Candidate content (`CVData`), template/customization (`CVSettings`), and transient editor UI state are separate typed concerns and stores/actions.

## ADR-003: Registry-driven template architecture

Status: Approved. Templates implement a common contract and are selected through a registry. Core features must not contain template-specific conditions.

## ADR-004: One PDF component for preview and download

Status: Approved. Browser preview and downloaded PDF use the same `@react-pdf/renderer` document component.

## ADR-005: Versioned localStorage persistence

Status: Approved. Persist a versioned envelope containing data and settings. Hydrate safely, support migrations, and never silently overwrite existing saved data.

## ADR-006: Server Components by default

Status: Approved. Use Server Components by default and Client Components only for required interactivity, browser APIs, hydration, or browser-dependent PDF preview.

## ADR-007: Explicit unresolved requirements

Status: Approved. Do not invent undefined fields or operational decisions. Record unresolved requirements and obtain approval before resolving them.

## ADR-008: Fictional data and destructive-action confirmation

Status: Approved. Use realistic fictional Senior Software Engineer sample data during development. Confirm reset and destructive replacement actions.

## ADR-009: Phase-gated implementation

Status: Approved. Implement the historical six-phase MVP sequence incrementally. Do not begin a later phase without explicit approval.

## Historical versus current status

The original six-phase plan remains authoritative for the MVP. AI-ADR-012 selects Google Gemini as the first provider, but exact model, SDK configuration, region, and production data policies are not selected. A minimal AI vertical slice before the full editor has been proposed for learning and is not approved.

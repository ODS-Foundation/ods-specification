# DESIGN-MEMO-005 — Canonical Name Correction: "Open Decision Standard"

**Status:** FINAL (Steward-approved 2026-07-19)
**Date:** 2026-07-19
**Author:** Council
**Steward:** David Julian Rizo López
**Relates to:** DESIGN-MEMO-002 (Version Reconciliation & Roadmap Restructure; Steward-approved 2026-06-17)

## 1. Context

The repository has been internally inconsistent about its own name. Ten files
spelled out "Operational Decision Standard"; one file
(`examples/quickstart/README.md`) used "Open Decision Standard (ODS / ORPI)".

The Steward reviewed the naming collision risk — IBM Operational Decision
Manager (ODM) is an established, actively-marketed Business Rule Management
System operating in the same problem domain (decision governance, audit
trails, policy automation) — against the "Open X Standard" convention used by
comparable open, community-governed specifications (OpenAPI, Open Container
Initiative, Open Banking). Decision: "Open Decision Standard" is canonical.
This memo reconciles documentation to that decision. No specification
semantics change.

## 2. Findings (source-grounded @ commit c32f4231, pre-dating this session's L1 edits)

**Already reconciled this session (L1, uncommitted — non-normative, no memo
required per CLAUDE.md):**
- `ARCHITECTURE.md`, `COMPATIBILITY.md`, `CONTRIBUTING.md`, `GOVERNANCE.md`,
  `RATIONALE.md`, `README.md`, `rfcs/README.md` — 7 files, 7 occurrences,
  "Operational Decision Standard" → "Open Decision Standard".

**Pending — normative, gated by this memo:**
- `SPECIFICATION.md` — 2 occurrences (H1 title; Abstract opening sentence).
- `CHANGELOG.md` — 1 occurrence (opening sentence).

**Explicitly out of scope — immutable record, NOT edited:**
- `adr/ADR-0001-core-profiles-separation.md` — contains a quoted historical
  reference to "Operational Decision Standard," describing the name in use at
  the time of that decision. Per `adr/README.md` and ARCHITECTURE.md
  Invariant 1, Accepted ADRs are immutable. A correction here would require a
  superseding ADR, not an edit to the accepted record.

**Already correct, no action:**
- `examples/quickstart/README.md` — already reads "Open Decision Standard
  (ODS / ORPI)".

## 3. Decision

**D1 — Canonical name.** "Open Decision Standard" is the canonical full name
across all ODS documentation and normative artifacts. "Operational Decision
Standard" is deprecated terminology, retained only inside immutable
historical records (ADR-0001).

**D2 — Acronym unaffected.** ODS remains the acronym. No change to repo slug,
package identifiers, or URLs (`ods-specification`, `ods-foundation`).

## 4. Scope of edits (this memo)

Edited under this memo: `SPECIFICATION.md` (title line + Abstract sentence),
`CHANGELOG.md` (opening sentence).
NOT edited under this memo: `adr/ADR-0001` (immutable); the 7 non-normative
files (already reconciled at L1, outside the memo gate).

## 5. Out of scope

Any specification semantics, schema fields, conformance levels, or version
numbering. This is a name correction only.

## 6. Implementation

Single `rfc/` branch (suggested: `rfc/canonical-name-correction`). Commits and
merge commit carry `Council-Authorized: ORPI-2026-07-19`. This memo satisfies
the normative-file gate for `SPECIFICATION.md` and `CHANGELOG.md`. The memo
gate is respected, not suspended.

Implementation complete: `SPECIFICATION.md` (title line + Abstract sentence) and
`CHANGELOG.md` (opening sentence) now read "Open Decision Standard." Changes are
uncommitted on the working tree, pending branch creation and Council-authorized
commit/merge (L2) by the Steward.

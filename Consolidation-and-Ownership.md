# Consolidation and ownership

**Decision:** Klinik is the sole active clinical-application codebase (2.9.1rc1). Pathos supplies independently governed, read-only candidate medical knowledge. Current technical identifiers are `klinik` and `KLINIK_*`; the business API remains 0.2.0. No clinical or deployment qualification is implied.

## Ownership

| Owner / boundary | Responsibility |
| --- | --- |
| Klinik | Private observations and episodes, fictional models, operational receipts, application authorization, local review and user interaction. |
| Pathos | Candidate medical knowledge, source evidence and provenance. Klinik reads candidate references without modifying them. |
| Kristal / native bridge candidates | Independent source namespaces and pinned artifacts; registration, approved crosswalks, accepted assertions and admission follow the relevant authority. |
| Framework, Authoring Kit, Integration Pack | Pinned external tools for native authoring and derived read validation. A generated view is not admission or authorization. |
| Konstellation | Visual engine and presentation. It does not own private state or perform clinical inference. |
| Hospital Ops | Versioned documentary process maps; no automated operational or clinical policy follows from these documents alone. |
| LevelUpDiag | Independent exact-input software diagnostics; no clinical, publication or retirement authority. |

## Transferred and retained capabilities

- Retained the original Klinik fictional pruning engine, episode constellation, private Pathos candidate adapter and documentary navigation.
- Transferred synthetic engineering release lifecycle, content storage and contribution review; retained the original business API functions and contracts.
- Transferred source projection, exact lookup, native synthetic read, bilingual fixture, handoff review and corpus bridge tooling. Use already-built read-only inputs rather than automatically rebuilding medical references.
- Transferred reconciliation and claim-expiry controls; authorization, idempotency and receipts remain decisive. A task completion or ambiguous external response is not a result or confirmed booking.
- Adopted Studio presentation from Facet, preserving Klinik's existing interfaces and Konstellation. Browser qualification remains separate.
- Use the active Klinik namespace and separately verified reference paths. No clinical store or immutable native receipt is rewritten by a documentation change.

## Verification

Revalidate the exact source, dependency lock, local authorization, isolated synthetic application tests, and independently generated native receipts before deployment. Source data and private stores are outside the wiki. Do not alter pinned artifacts to match a label.

Source: local Klinik snapshot, 20 December 2026, `docs/CONSOLIDATION.md`.

[Home](Home) · [Architecture](Architecture) · [Roadmap](Roadmap)

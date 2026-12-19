# Consolidation and ownership

**Decision:** Klinik is the successor and sole active clinical-application codebase. The consolidated 2.9.0rc1 candidate retained Klinik's name, launcher, cumulative overlay, Pathos adapter and Konstellation while integrating engineering capabilities from earlier MediKristal 2.5–2.9 development lines. The current candidate is **2.9.1rc1**.

This is a source consolidation. It is not a database migration, a clinical release, a new identity authority, a publication or a license decision. The technical namespace `medikristal`, environment variable names, URNs and legacy API 0.2.0 remain compatible identifiers. Historical repositories and source artifacts remain evidence, not a second product to maintain or material to delete.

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
- Kept historical source identifiers and migration history. No real patient store was migrated.

## Retiring the legacy application safely

Do not remove the legacy application, data roots, archives or Git history merely because Klinik is now the active codebase. The owner must:

1. Verify native bridge receipts and all historical source generations and original archives.
2. Complete independent qualification of the isolated current candidate.
3. Reconcile local Klinik edits and existing Git history with the qualified source.
4. Move references only through an approved, non-destructive data-location migration. Verify unchanged bytes; update locators separately and preserve pinned receipts. Update dependent tools such as Pathos, Hospital Ops and LevelUpDiag.
5. Prove an independent Klinik environment starts and operates without legacy executable or data locations.
6. Preserve verified backups of original repository and wiki histories, uncommitted content, data, local configuration and evidence.
7. Obtain the owner's decision before archive/retirement. Permanent deletion requires separate authorization.

See [Release and qualification](Release-and-Qualification) for the current test and coverage gates. This documentation update changes no repository, reference store, database or local deployment.

Sources: [consolidation decision](https://github.com/Rejean-McCormick/Klinik/blob/9af4b7cb22976651043b9ddfc995663341147e2a/docs/CONSOLIDATION.md) · [qualification corrections](https://github.com/Rejean-McCormick/Klinik/blob/9af4b7cb22976651043b9ddfc995663341147e2a/docs/QUALIFICATION_2_9_1.md)

[Home](Home) · [Architecture](Architecture) · [Roadmap](Roadmap)

# Architecture

**Current source: Klinik 2.9.1rc1, December 2026.** Klinik is the single active application after source consolidation; the historical `medikristal` technical namespace is retained. The application is modular, not a distributed clinical diagnostic platform. See [Consolidation and ownership](Consolidation-and-Ownership) and [Release and qualification](Release-and-Qualification).

## Design purpose

Klinik combines semantic knowledge management, cumulative hypothesis exploration, structured episodic work and transparent evidence presentation. Its offline engineering core does not depend on an LLM, Internet connection or external provider. A model must not read prices or appointment availability to change disease probability; operational planning uses those values separately. Unknown, contradictory, insufficient and unassessed states are first-class outcomes.

The intended clinical pathway is to collect structured observations with minimal identity exposure, compare possibilities and informative investigations, route authorized work, incorporate distinct results, and prepare an explainable review. Real disease models, protocols, external effects, clinical authority and deployment remain separate qualification work.

## Data and reasoning lanes

```mermaid
flowchart TD
    F[Six-condition fictional reference] --> P[Pure cumulative projection]
    O[Fictional observation snapshot] --> P
    P --> K[Konstellation: synthetic view]
    A[Private pinned Pathos candidate evidence] --> D[Read-only documentary adapter]
    D --> W[Documentary workshop]
    W --> V[Konstellation: evidence navigation]
    I[Read-only medical source index and projection] --> S[Studio: reference and attribution]
    B[Five native candidate bridge receipts] --> S
    N[Pinned synthetic native workspace and receipt] --> S
    S --> R[Local technical review and synthetic release lifecycle]
    E[Fictional episode and intake] --> Q[Authorized simulated operations]
    Q --> T[Task receipt, distinct result, decision and verified outcome]
```

The arrows depict retained source-defined engineering paths, not a live diagnostic pipeline. **No** arrow from private Pathos evidence, the source index or a native candidate graph to clinical inference is enabled by their availability. The synthetic overlay does not persist patient data. The legacy episode store is distinct from the isolated overlay. The Studio uses the existing v1 business release operations; it does not create a competing canon.

## Boundaries and owners

| Component | Source-defined responsibility |
| --- | --- |
| Klinik / episode | Private observations, versioned operational records, authorization, idempotent commands and receipts; simulations only in local demo. |
| Synthetic core | Immutable reference, explicit observation states and pure recalculation. Exclusion rules, priors and likelihood ratios are fictional. |
| Pathos `MedicalKnowledgePort` | Structured reference keys, explicit states, immutable owner-controlled candidate releases; read-only, no uploaded or persisted patient data. |
| `PackReadAdapter` | Separate pinned v11 derived rehearsal read; no registration, admission, publication or identity merge. |
| Corpus bridge / Studio | Read-only source and attribution views; local technical review and synthetic content only. Native reader checks pinned receipt and exact fixture. |
| Konstellation | Visual projection and source traces; no clinical authority. |
| Local or authenticated host | Enforce access, tenant boundary and mode. External effects require explicit authorization; unavailable adapters must fail clearly. |

Only accepted `exactMatch` mappings establish approved external identity alignment where applicable. Equal numbers, lexical matches, candidate QID alignments or overlapping source annotations do not. Private observations must never enter a public knowledge graph or a corpus cache. Pathos's source profiles remain distinct; Studio's candidate bridge data is a separate reference lane.

## Source landmarks

| Location | Role |
| --- | --- |
| `backend/medikristal/pathology_overlay.py`, `pathology_reference.py` | Synthetic core compilation and projection. |
| `backend/medikristal/pathos_adapter.py`, `pathos_workshop.py`, `pathos_workshop_host.py` | Pinned Pathos read port, bounded exploration and gated host. |
| `backend/medikristal/pathos_catalog.py`, `pathos_families.py` | Documentary lookup and classification navigation. |
| `backend/medikristal/episodes.py`, `episode_rules.py`, `episode_constellation.py` | Separate episode workflow and visual reachable-outcome projection. |
| `backend/medikristal/studio.py`, `reference_projection.py`, `reference_review.py` | Studio router, direct reference projection, technical review and handoff. |
| `backend/medikristal/kristal_reader.py`, `corpus_bridges.py`, `native_candidate.py` | Pinned native read, bridge receipts and candidate artifact support. |
| `frontend/pathology-demo.*`, `frontend/studio.*`, `frontend/konstellation-layout.mjs` | Local views and orbital renderer. |
| `scripts/demo/run_local.py` | Isolated loopback host; explicit optional read-only inputs. |
| `contracts/`, `tests/`, `tools/` | Stable business contracts, synthetic tests and qualification tooling. |

## Principles

- Pure core: no external I/O during hypothesis projection and no mutation of reference data.
- Validate the complete synthetic reference before use, including inactive rules. The compiled cache is bounded (up to four contents; the historical synthetic package limit is 8 MiB); do not confuse it with a patient cache.
- Distinguish order request, acknowledged/authorized work, task completion, result, decision and verified outcome. Uncertain partner effects require reconciliation.
- Preserve exact provenance, source versions, access controls and explicit unavailable states. Avoid new services or graph infrastructure without a measured requirement and architecture decision.
- Preserve legacy package names, URNs and contract identifiers; no unplanned schema or patient database migration.
- Use a synthetic local environment. A real medical reference is documentary evidence, not a clinical inference engine.

Sources: [original Klinik architecture](https://github.com/Rejean-McCormick/Klinik/blob/9af4b7cb22976651043b9ddfc995663341147e2a/docs/KLINIK.md) · [Pathos integration](https://github.com/Rejean-McCormick/Klinik/blob/9af4b7cb22976651043b9ddfc995663341147e2a/docs/PATHOS_INTEGRATION.md) · [consolidation decision](https://github.com/Rejean-McCormick/Klinik/blob/9af4b7cb22976651043b9ddfc995663341147e2a/docs/CONSOLIDATION.md)

[Home](Home) · [Studio and semantic reference data](Studio-and-Reference-Data) · [API and data contracts](API-and-Data-Contracts)

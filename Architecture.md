# Architecture

## Two reasoning paths, two evidence levels

The local fictional overlay and the opt-in Pathos documentary workshop are separate consumers. The Pathos adapter keeps source profiles distinct: only accepted `exactMatch` mappings authorize external identity alignment, not equal numeric IDs or a QID proposal. Candidate source assertions and private patient observations must never be mixed into a public graph.

| Boundary | Current engineering rule |
|---|---|
| Reference release | Immutable owner-controlled directory; hash pins and read-only database access |
| MedicalKnowledgePort | Structured source keys and explicit present/absent/unknown states, not identifiers or free-text patient notes |
| Candidate evaluation | Retains candidates, zero exclusions, null posteriors; missing evidence remains unknown |
| PackReadAdapter | Separate pinned read-view; derived rehearsal only, no admission |
| Host | Explicit opt-in, authentication and tenant separation; no upload or persistence by the adapter |

A documentary focus is not a diagnosis. Clinical inference, calibrated probabilities, formal exclusion and clinical authorization remain separately qualified work. See [Pathos Private Evidence Workshop](Pathos-Private-Evidence-Workshop) and [Konstellation Workspace](Konstellation-Workspace). The target modular architecture below is not proof that all its modules or external adapters are deployed.

### Snapshot code landmarks (static review)

- `backend/medikristal/pathos_adapter.py` — `PathosUnavailable`, `sha256`, `verify`, `readonly`
- `backend/medikristal/pathos_workshop.py` — `WorkshopRequest`, `ExploreRequest`, `SearchRequest`, `project_evidence`
- `backend/medikristal/pathos_workshop_host.py` — `headers`, `domain_error`, `invalid_request`, `home`
- `backend/medikristal/pathology_overlay.py` — `Rule`, `Condition`, `Reference`, `compile_reference`
- `tests/test_pathos_adapter_overlay.py` — `ContractTests`, `MedicalTests`, `PackTests`
- `tests/test_pathos_workshop.py` — `real_port`, `enabled`, `test_disabled`, `test_access_controls`

Owner documentation: `docs/02-architecture.md`, `docs/PATHOS_INTEGRATION.md`. Test files are present in the snapshot; their execution was not repeated for this wiki review.

> **December 7, 2026 update:** Klinik now includes opt-in private Pathos candidate read and documentary workshop paths in addition to the six-condition fictional overlay. None is clinical authorization. See [Pathos Private Evidence Workshop](Pathos-Private-Evidence-Workshop). Dated evidence below retains its original scope.

Klinik separates reference knowledge, patient-specific state, inference and visualization. The current implementation is a modular application, not a distributed diagnostic platform.

```mermaid
flowchart TD
    R[Pathos public release - planned] -. Separate opt-in candidate read .-> A[Reference boundary]
    S[Bundled synthetic JSON] --> A
    A --> C[Immutable compiled reference]
    O[Local observation snapshot] --> P[Pure pruning core]
    C --> P
    P --> V[Projection and explanations]
    T[Display threshold] --> P
    V --> K[Konstellation layout and workspace]
    O -. Persistent clinical integration planned .-> D[Private domain records]
```

Dashed links represent target integration, not delivered behavior.

## Module map

| File or directory | Responsibility |
| --- | --- |
| `backend/medikristal/pathology_overlay.py` | Reference validation, immutable compiled model, pure projection |
| `backend/medikristal/pathology_reference.py` | Bounded synthetic JSON loading, digest and compilation cache |
| `backend/medikristal/app.py` | FastAPI setup and local demonstration boundary |
| `backend/medikristal/episode_constellation.py` | Separate reachable-outcomes projection of legacy workflows |
| `frontend/pathology-demo.*` | Cumulative demonstration workspace |
| `frontend/konstellation-layout.mjs` | Reused orbital layout module |
| `examples/pathology-synthetic.json` | Fictional source fixture |
| `backend/medikristal/_assets/` | Packaged runtime copies of frontend and contracts |
| `contracts/` | Legacy API/schema definitions |
| `backend/alembic/`, `deploy/` | Legacy database migrations and Compose services |
| `tests/`, `tools/` | Application tests and delivery validation |

## Design decisions

- Keep the core pure: projection performs no external I/O and does not mutate its reference.
- Validate the whole reference, including rules not currently active.
- Read exact reference bytes for each load, with an 8 MiB synthetic-package limit; cache up to four compiled contents. The cache does not store observations or projection results.
- Aggregate branches in a single pass rather than repeatedly scanning all conditions.
- Preserve old package names, URNs, `MEDIKRISTAL_*` settings and routes to avoid an unplanned contract or data migration.
- Keep the local demonstration isolated from clinical persistence. The existing case and episode subsystem is not the new pathology overlay store.
- Avoid adding microservices, Redis, message queues or sharding without a measured requirement.

Source: `docs/KLINIK.md`, `docs/KLINIK_OPTIMISATION.md`, the core and adapter modules.

[Home](Home) · [API and Data Contracts](API-and-Data-Contracts)

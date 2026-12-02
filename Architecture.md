# Architecture

Klinik separates reference knowledge, patient-specific state, inference and visualization. The current implementation is a modular application, not a distributed diagnostic platform.

```mermaid
flowchart TD
    R[Public Kristal Pathologie - planned] -. Native adapter to build .-> A[Reference boundary]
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

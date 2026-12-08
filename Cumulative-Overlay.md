# Cumulative overlay

## Backend lineage — byte comparison of the two supplied snapshots (V11)

Under `backend/medikristal/`, the two repos share 24 Python module paths: 18 identical byte-for-byte, six divergent (`app.py`, `episode_casefile.py`, `episode_routing.py`, `episode_rules.py`, `episodes.py`, `intake.py`). Klinik additionally contains nine modules (`episode_constellation.py`, `pathology_overlay.py`, `pathology_reference.py`, `pathos_adapter.py`, `pathos_catalog.py`, `pathos_families.py`, `pathos_workshop.py`, `pathos_workshop_host.py`, `reported_symptoms.py`); there is no MediKristal-only Python module in that scoped directory. This is a source inventory, not a migration or compatibility certification. Shared package names do not imply interchangeable app/API schemas, stores or clinical authority. Preserve owner-specific snapshots and verify payloads and migrations before any reuse. No patient data or clinical decision was examined.

An overlay is a projection-specific set of observations applied to an unchanged reference. In the current demonstration, it is a fictional snapshot, not a patient record.

## Observation states

| State | Interpretation |
| --- | --- |
| `present` | Explicit active observation |
| `absent` | Explicit active negative observation |
| `unknown` | No active evidence contributed |
| `not_assessed` | No active evidence contributed |

Only `present` and `absent` activate rules. Unknown and not-assessed are not interpreted as absent.

## Revision cycle

```mermaid
flowchart LR
    A[Reference version] --> D[Recompute projection]
    B[Active snapshot] --> D
    D --> E[Ranked rows and branch states]
    E --> F[Review explanations]
    F --> G[Add or correct observation]
    G --> B
```

The frontend retains up to 100 observation revisions in memory, supports undo/redo and recomputes from the active snapshot. Threshold changes affect filtering but do not create a new observation revision. Reset restores unknown observations and the default threshold of 1%. Reloading discards the in-memory history. No durable patient audit is created.

Each projection includes condition status, marginal probability or null, critical flag, visibility, formal-exclusion evidence, missing rules, dependency conflicts and applied likelihood-ratio sources. An excluded possibility can return when its supporting observation is corrected. The reference remains unchanged.

## Target persistence

A later integration should connect the overlay to versioned domain observations, enforce authorization, retain audit and correction history and record the reference version used. This is not the behavior of the current isolated demonstration endpoint.

Source: `frontend/pathology-demo.js`, `backend/medikristal/pathology_overlay.py`.

[Home](Home) · [Diagnostic Pruning](Diagnostic-Pruning)

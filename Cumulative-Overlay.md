# Cumulative overlay

> **Current 2.9.1rc1 boundary:** the pure fictional overlay is retained independently of the synthetic persistent episode workflow and the opt-in private Pathos documentary projection. A durable episode record is not a durable clinical pathology overlay. No real patient use is authorized.

## Current projection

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

## Contrast with the episode workflow and target persistence

The consolidated candidate retains the separate synthetic episode interfaces for intake, versioned observations, orders, task receipts, distinct results, decisions and verified outcomes. A result correction requires renewed review. These operations do not connect the isolated pathology overlay to an actual patient database, and the documentary workshop keeps its observation states ephemeral. The legacy v1 business release lifecycle is likewise separate from the embedded episode protocol.

A later integration should connect the overlay to versioned domain observations, enforce authorization, retain audit and correction history and record the reference version used. This is not the behavior of the current isolated demonstration endpoint.

Source: `frontend/pathology-demo.js`, `backend/klinik/pathology_overlay.py`.

[Home](Home) · [Diagnostic pruning](Diagnostic-Pruning) · [Architecture](Architecture)

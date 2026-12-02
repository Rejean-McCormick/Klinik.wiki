# Roadmap

This roadmap summarizes the delivered source scope and documented next steps. It is not a release schedule or commitment to clinical readiness.

| Capability | Status |
| --- | --- |
| Synthetic logical and probabilistic pruning | Implemented |
| Reference compilation and bounded cache | Implemented for synthetic JSON |
| Branch aggregation and threshold filter | Implemented |
| Orbital workspace and local undo/redo | Implemented; browser qualification pending |
| Legacy intake and episodes | Retained |
| Native Kristal Pathologie adapter | Planned |
| Persistent private pathology overlay | Planned |
| Hierarchical large-corpus projection | Planned |
| Validated probabilistic and clinical models | Not qualified |
| Discriminating investigation selection | Planned |
| Ranked preliminary diagnosis with abstention | Target clinical design |
| Docker/PostgreSQL and interactive browser qualification | Incomplete |
| Clinical, security and regulatory qualification | Incomplete |

## Proposed sequence

### 1. Establish the external reference boundary

Qualify the public Kristal Pathologie format, stable identifiers, coverage, release metadata and licensing. Build a native adapter with explicit validation and no implicit changes to public knowledge.

### 2. Integrate durable observations

Connect the pure projection core to versioned observations and corrections under the application's authorization and audit model. Bind each evaluation to a reference release.

### 3. Scale the visual projection

Use progressively loaded hierarchical aggregates rather than displaying tens of thousands of individual SVG nodes. Measure reference load, inference, API payload and rendering independently.

### 4. Qualify diagnostic inference

Use documented evidence and appropriate statistical models; assess clinical exclusion semantics, calibration and uncertainty, and develop a justified selection policy for further information. Support abstention rather than forcing a preliminary diagnosis when evidence is inadequate.

### 5. Complete independent qualification

Perform deployment, concurrency, browser, security, privacy and clinical validation before any authorized real-world use.

The first three workstreams are engineering objectives; none authorizes clinical use on its own. No delivery date is asserted.

Source: `docs/KLINIK.md`, `docs/KLINIK_OPTIMISATION.md`, `docs/FINAL_SYSTEM_ENGINEERING_BOUNDARY.md`.

[Home](Home)

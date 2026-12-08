# Klinik

> **December 7, 2026 snapshot update.** Klinik now includes opt-in private Pathos candidate read and documentary workshop paths in addition to the six-condition fictional overlay. None is clinical authorization.

- [Pathos Private Evidence Workshop](Pathos-Private-Evidence-Workshop)

**Clinical reasoning through cumulative hypothesis pruning.**

Klinik is an engineering prototype for progressively reducing diagnostic uncertainty. It combines an immutable pathology reference, cumulative observations, explicit logical exclusions, probabilistic inference and an orbital visualization powered by the Konstellation layout engine.

> **Engineering use only.** Klinik is not clinically validated or authorized for patient care. The current pathology workspace uses six fictional conditions and does not connect to real patient records or the public Kristal Pathologie reference.

## The approach

Rather than requiring a separate decision tree for every disease, Klinik is designed to start from a shared universe of conditions and project the remaining possibilities as evidence accumulates. Formal exclusions, low statistical probabilities and missing knowledge are distinct states. Changing a display threshold does not change the evidence or the calculated probabilities.

| Component | Responsibility |
| --- | --- |
| Kristal Pathologie | External public knowledge reference; planned native integration |
| Klinik | Observation handling, cumulative overlay and pruning |
| Konstellation | Orbital layout of the projected possibilities |

## Start here

- [Getting Started](Getting-Started) — run the fictional demonstration.
- [Diagnostic Pruning](Diagnostic-Pruning) — logical and probabilistic semantics.
- [Architecture](Architecture) — boundaries, modules and data flow.
- [Kristal Pathologie](Kristal-Pathologie) — public reference integration.
- [Cumulative Overlay](Cumulative-Overlay) — observation states and revisions.
- [Konstellation Workspace](Konstellation-Workspace) — visual interaction.
- [API and Data Contracts](API-and-Data-Contracts) — developer reference.
- [Development and Testing](Development-and-Testing) — workflow and benchmarks.
- [Safety and Governance](Safety-and-Governance) — limitations and release gates.
- [Roadmap](Roadmap) — implemented, planned and unqualified capabilities.

## Baseline

This wiki describes the Klinik English Edition derived from MediKristal 2.4. Runtime version `2.4.0`, internal `medikristal` identifiers and legacy contracts remain unchanged. The wiki is an English guide to the source snapshot, not a new clinical specification or a deployment qualification.
